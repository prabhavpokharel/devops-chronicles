# Building a CI/CD Pipeline from Scratch — Matrix Builds, Environments, and Manual Triggers

This guide is meant to be followed in order, typing every command yourself. It starts with an empty folder and ends with a pipeline that tests code across several Python versions, waits for human approval, and can be started by hand. Each part ends with a checkpoint describing what you should see before moving on.

**What gets built**

```
push to main
    │
    ▼
TEST  ── Python 3.10 ┐
         Python 3.11 ├─ run in parallel (matrix)
         Python 3.12 ┘
    │  all three must pass
    ▼
BUILD ── build a Docker image, push it to Docker Hub
    │
    ▼
DEPLOY TO STAGING ── deploy to a staging server
    │
    ▼
MANUAL APPROVAL ── a required reviewer approves in GitHub Environments
    │
    ▼
PRODUCTION ── started by hand through workflow_dispatch, choosing "production"
```

Parts 1 to 7 build and practice everything up to the approval gate. Part 8 describes the Docker, SSH, and production stages. Part 9 is an advanced reference to read later.

**Before starting, you need**

- The Ubuntu Server VM running, reachable from the Windows terminal (Day 8): `ssh username@127.0.0.1 -p 2222`
- A GitHub account with the VM's SSH key added to it (Day 8)
- About an hour

Every command below is typed **inside the Ubuntu VM** unless it says otherwise.

---

## Part 1: Create the Application and Its Tests

A pipeline needs something to build and test. The application is deliberately tiny, so that the pipeline is the thing being learned.

### Step 1.1: Install the tools

```bash
sudo apt update
sudo apt install git python3 python3-pip python3-venv -y
```

Confirm each one installed:

```bash
git --version
python3 --version
pip3 --version
```

Each prints a version number. What they are for:

| Tool | Purpose |
|---|---|
| Git | Tracks changes to the project |
| Python 3 | Runs the application |
| pip | Installs Python packages |
| venv | Creates an isolated Python environment for one project |

### Step 1.2: Create the project folder

```bash
mkdir full-cicd-project
cd full-cicd-project
mkdir tests
```

### Step 1.3: Write the application

```bash
nano app.py
```

Type or paste:

```python
def welcome():
    return "Welcome to our CI/CD Pipeline!"


def add_numbers(a, b):
    return a + b


if __name__ == "__main__":
    print(welcome())
    print("2 + 3 =", add_numbers(2, 3))
```

Save in nano with `Ctrl+O`, `Enter`, then `Ctrl+X`. Run it:

```bash
python3 app.py
```
```
Welcome to our CI/CD Pipeline!
2 + 3 = 5
```

The `if __name__ == "__main__":` block runs only when the file is executed directly, not when another file imports it. That is what lets the tests import the two functions without triggering the printing.

### Step 1.4: Write the tests

```bash
nano tests/test_app.py
```

```python
from app import welcome, add_numbers


def test_welcome():
    assert welcome() == "Welcome to our CI/CD Pipeline!"


def test_add_numbers():
    assert add_numbers(2, 3) == 5


def test_add_negative_numbers():
    assert add_numbers(-2, -3) == -5
```

**pytest**, the testing tool, finds files named `test_*.py` and runs every function whose name starts with `test_`. A test passes if its `assert` statements are true and fails if one is false.

### Step 1.5: List the dependencies

```bash
nano requirements.txt
```

The file contains one line:

```
pytest
```

The CI machine will read this same file to install the same dependencies.

### Step 1.6: Create a virtual environment and run the tests

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

A **virtual environment** is an isolated folder of Python packages belonging to one project, so its dependencies cannot clash with other projects or the system Python. After `source venv/bin/activate`, the prompt starts with `(venv)`. (`deactivate` leaves it.)

Now run the tests:

```bash
python -m pytest -v
```
```
tests/test_app.py::test_welcome PASSED                                   [ 33%]
tests/test_app.py::test_add_numbers PASSED                               [ 66%]
tests/test_app.py::test_add_negative_numbers PASSED                      [100%]

============================== 3 passed in 0.02s ===============================
```

### Why the command is `python -m pytest`, not `pytest`

Running plain `pytest -v` in this layout fails with `ModuleNotFoundError: No module named 'app'`, even though `app.py` is right there. Python finds modules by searching the folders listed in `sys.path`. Plain `pytest` puts the folder containing the *test file* (`tests/`) on that list, and `app.py` is one level above it. `python -m pytest` runs pytest as a module of the current interpreter, which also adds the **current working directory** to the list, so the project root becomes importable.

Permanent fixes exist: a `pytest.ini` file containing `[pytest]` and `pythonpath = .`, or an empty `conftest.py` in the project root. For now, the habit to keep is running tools through the interpreter you intend (`python -m ...`), so that your machine and the CI machine behave the same.

**Checkpoint 1:** `python -m pytest -v` shows `3 passed`.

---

## Part 2: Put the Project on GitHub

GitHub Actions can only watch a repository that lives on GitHub.

### Step 2.1: Tell Git who you are

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --list
```

Use the email address attached to your GitHub account.

### Step 2.2: Tell Git what to ignore

```bash
nano .gitignore
```

```
# Python virtual environment
venv/

# Python cache
__pycache__/
*.py[cod]

# Pytest cache
.pytest_cache/

# Secrets
.env
```

The `venv/` folder holds installed packages specific to this machine and must not be uploaded. GitHub's runner builds its own environment from `requirements.txt`.

### Step 2.3: Create the repository and the first commit

```bash
git init
git branch -M main
git add .
git status
```

`git status` should list `.gitignore`, `app.py`, `requirements.txt`, and `tests/test_app.py` as new files, and must **not** list `venv/`. Then:

```bash
git commit -m "Initial commit: Python application and tests"
git log --oneline
```

`git log --oneline` shows one line: a short commit ID and the message.

### Step 2.4: Create the GitHub repository

In the browser, open `github.com/new` and fill in:

| Setting | Value |
|---|---|
| Repository name | `full-cicd-project` |
| Description | A Python project demonstrating a complete CI/CD pipeline |
| Visibility | Public (free Actions minutes, as in the Day 9 notes) |
| Add a README / .gitignore / license | Leave all unchecked, since the project already has its own files |

Click **Create repository**.

### Step 2.5: Connect and push

Back in the VM, using the SSH form of the URL (the key from Day 8):

```bash
git remote add origin git@github.com:YOUR_GITHUB_USERNAME/full-cicd-project.git
git remote -v
git push -u origin main
```

`git remote -v` shows `origin` with a fetch and a push address. The `-u` on the first push links local `main` to `origin/main`, so from now on a plain `git push` is enough.

**Checkpoint 2:** refresh the repository page on GitHub and see `app.py`, `requirements.txt`, `.gitignore`, and the `tests` folder, and no `venv`.

---

## Part 3: Your First Workflow (One Python Version)

Start with the simplest working workflow, then add to it.

### Step 3.1: Create the workflow file

GitHub looks for workflows in exactly one place: `.github/workflows/` (lowercase, with the leading dot).

```bash
mkdir -p .github/workflows
nano .github/workflows/ci.yml
```

```yaml
name: Python CI Pipeline

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run tests
        run: python -m pytest -v
```

Reading it from the top (the vocabulary is in the Day 9 notes):

- `on: push: branches: [main]` is the trigger: run whenever commits are pushed to `main`.
- `jobs: test:` defines one job named `test`. `runs-on: ubuntu-latest` asks GitHub for a fresh Linux machine for it.
- Each step runs in order on that machine. `actions/checkout` downloads the repository (the machine starts empty), `actions/setup-python` installs the requested Python, and the last two steps do what you did by hand in Part 1.

### Step 3.2: Commit, push, and watch it run

```bash
git add .github/workflows/ci.yml
git commit -m "Add GitHub Actions CI pipeline"
git push
```

In the browser: repository, **Actions** tab, open the newest run of **Python CI Pipeline**, click the `test` job, and expand each step to read its log.

**Checkpoint 3:** the run ends with a green check mark. If it is red, open the failed step; the error message is in its log. The most common causes are a YAML indentation mistake (the message names the line) or a file in the wrong folder (the Actions tab would be empty).

---

## Part 4: Turn It into a Matrix Build

You now have a workflow that tests on one Python version. Real projects are used on several, and a **matrix** tests them all without copy-pasting the job.

### Step 4.1: Edit the workflow

```bash
nano .github/workflows/ci.yml
```

Replace the contents with:

```yaml
name: Python CI Pipeline

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  test:
    name: Test with Python ${{ matrix.python-version }}
    runs-on: ubuntu-latest

    strategy:
      matrix:
        python-version: ["3.10", "3.11", "3.12"]

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run tests
        run: python -m pytest -v
```

Three things changed: a `pull_request` trigger was added, a `strategy.matrix` block lists three versions, and the hard-coded `"3.12"` became `${{ matrix.python-version }}`.

### How a matrix works

GitHub creates **one independent job per value**, each on its own runner. Inside each job, `${{ matrix.python-version }}` holds that job's value. The `name:` line uses the same expression, which is why the Actions tab shows "Test with Python 3.10", "Test with Python 3.11", and "Test with Python 3.12" instead of three identical entries.

```
        ┌─ Python 3.10: install, test ─┐
trigger ├─ Python 3.11: install, test ─┼─ all must pass
        └─ Python 3.12: install, test ─┘
```

Details that matter:

- **Quote the versions.** Written bare, YAML reads `3.10` as the number 3.1, and the job would install the wrong Python.
- **`fail-fast` is on by default:** when one matrix job fails, GitHub cancels the rest. Setting `fail-fast: false` under `strategy:` lets all of them finish, which shows exactly which versions break.
- **`max-parallel`** caps how many matrix jobs run at once.
- **Several dimensions multiply.** Adding `os: [ubuntu-latest, windows-latest]` next to three Python versions creates 6 jobs, one per combination (the ceiling is 256).
- **`include` and `exclude`** add or remove a particular combination from the grid.
- **`cache: pip`** as an extra option under `setup-python` reuses downloaded packages between runs.

### Step 4.2: Push and observe

```bash
git add .github/workflows/ci.yml
git commit -m "Run tests in a Python version matrix"
git push
```

Open the new run in the Actions tab.

**Checkpoint 4:** the run shows three jobs, started at the same moment, each with its own log and its own check mark. That is parallelism, which Part 5 explains.

---

## Part 5: Parallel Jobs and the Order of Jobs

The three matrix jobs started together because **jobs in a workflow run at the same time by default**. Every job gets its own fresh machine, so two jobs with no relationship start together and finish independently. Three 2-minute jobs side by side take 2 minutes, not 6. The costs are that every job repeats its own setup and uses its own runner minutes, and the number of jobs allowed at once is capped by the plan (20 on GitHub Free).

Order is added only where needed, with `needs:`, which makes a job wait for another to succeed. If the job it waits for fails, the waiting job is skipped.

### Practice: add a job that waits for all three

Add this under the `test` job in `ci.yml`, indented to sit at the same level as `test:`:

```yaml
  report:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "All Python versions passed"
```

Commit and push as before. In the Actions tab the run graph now shows the three test jobs on the left and `report` on the right, linked.

This is the pattern every pipeline is made of:

- **Fan-out:** one stage splits into several parallel jobs (the three Python versions).
- **Fan-in:** a later job waits for all of them (`report` starts only after every test job passes). In the final pipeline, the Docker build takes this place.

One more control, for later: `concurrency:` stops two runs from overlapping, such as cancelling an older run when a newer commit arrives:

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```

**Checkpoint 5:** the graph shows `report` running only after all three test jobs are green.

---

## Part 6: Triggering a Workflow by Hand with `workflow_dispatch`

Every trigger so far reacted to something. `workflow_dispatch` is the trigger a person fires deliberately, which suits things that should never happen automatically, such as deploying to production. It adds a **Run workflow** button to the Actions tab.

### The rule to know first

GitHub shows the Run workflow button only for a workflow file that exists on the repository's **default branch** (`main`). So the practice sequence is: write the file on a branch, merge it into `main`, then run it.

### Step 6.1: Create a branch and a minimal manual workflow

```bash
git switch -c learn-workflow-dispatch
git branch
```

The `*` marks the current branch. Create the file:

```bash
nano .github/workflows/manual-deploy.yml
```

```yaml
name: Manual Deployment

on:
  workflow_dispatch:

jobs:
  deploy:
    name: Demonstration Deployment
    runs-on: ubuntu-latest

    steps:
      - name: Display deployment message
        run: echo "Hello! This workflow was triggered manually."

      - name: Display repository information
        run: |
          echo "Repository: ${{ github.repository }}"
          echo "Branch: ${{ github.ref_name }}"
          echo "Triggered by: ${{ github.actor }}"
```

`github.repository`, `github.ref_name`, and `github.actor` are values GitHub supplies about the run: the repository, the branch, and the user who started it.

### Step 6.2: Push the branch and merge it through a pull request

```bash
git add .github/workflows/manual-deploy.yml
git commit -m "Add manually triggered deployment workflow"
git push -u origin learn-workflow-dispatch
```

In the browser, GitHub offers a **Compare & pull request** button for the new branch. Open the pull request into `main`, click **Create pull request**, then **Merge pull request**, then **Confirm merge**.

### Step 6.3: Run it

Open the Actions tab, select **Manual Deployment** in the left list, click **Run workflow**, keep `main` selected, and click the green button. Open the run and expand both steps.

```
Hello! This workflow was triggered manually.
Repository: your-username/full-cicd-project
Branch: main
Triggered by: your-username
```

### Step 6.4: Add inputs

A manual trigger can ask for values first. Back in the VM:

```bash
git switch main
git pull
git switch learn-workflow-dispatch
git merge main
nano .github/workflows/manual-deploy.yml
```

(Updating the branch from `main` first keeps it from drifting behind.) Replace the file with:

```yaml
name: Manual Deployment

on:
  workflow_dispatch:
    inputs:
      deploy_type:
        description: 'Type of deployment'
        required: true
        type: choice
        options:
          - release
          - build
      artifact_version:
        description: 'Artifact version (e.g., v1.2.3)'
        required: true
        type: string

jobs:
  deploy:
    name: Demonstration Deployment
    runs-on: ubuntu-latest

    steps:
      - name: Display deployment message
        run: echo "Hello! This workflow was triggered manually."

      - name: Display deployment inputs
        run: |
          echo "Deployment type: ${{ inputs.deploy_type }}"
          echo "Artifact version: ${{ inputs.artifact_version }}"

      - name: Display repository information
        run: |
          echo "Repository: ${{ github.repository }}"
          echo "Branch: ${{ github.ref_name }}"
          echo "Triggered by: ${{ github.actor }}"
```

The input types available:

| Type | Form control | Example value |
|---|---|---|
| `string` | Text box | `v1.2.3` |
| `choice` | Drop-down of fixed options | `build`, `release` |
| `boolean` | Checkbox | `true` |
| `number` | Number field | `3` |
| `environment` | Drop-down of the repository's environments | `production` |

Inside the workflow an input is read as `${{ inputs.deploy_type }}`. The older form, `${{ github.event.inputs.deploy_type }}`, also works and appears in many examples, but it delivers every value as text, while `inputs.` keeps booleans and numbers as real booleans and numbers. Prefer `inputs.`.

Commit, push, and merge through another pull request as in Step 6.2:

```bash
git add .github/workflows/manual-deploy.yml
git commit -m "Add workflow dispatch inputs"
git push
```

### Step 6.5: Run it with inputs

In the Actions tab, select **Manual Deployment** and click **Run workflow**. Two fields now appear. Run it twice:

| Run | Deploy type | Artifact version | Expected log line |
|---|---|---|---|
| 1 | `build` | `v1.2.3` | `Deployment type: build` / `Artifact version: v1.2.3` |
| 2 | `release` | `v2.0.0` | `Deployment type: release` / `Artifact version: v2.0.0` |

Nothing is deployed yet; the point is seeing values enter the workflow. Once the file is on `main`, a feature branch can also be tested by choosing that branch in the dropdown, which runs the version of the file on that branch.

Starting it without the browser also works, which makes manual workflows callable from scripts:

```bash
gh workflow run manual-deploy.yml --ref main -f deploy_type=build -f artifact_version=v1.2.3
```

(`gh` is the GitHub command-line tool; the REST API offers the same through a `dispatches` endpoint.)

**Checkpoint 6:** two manual runs exist, and each log shows the values you typed.

---

## Part 7: Environments and Manual Approval

### What an environment is

An **environment** is a separate place where the application runs, so changes are proven somewhere safe before real users depend on them.

| Environment | Purpose | Who sees it |
|---|---|---|
| Development | Developers try changes as they write them; breakage is expected | Developers |
| Testing / QA | Automated and manual testing against a shared, stable build | QA, developers |
| Staging | A near-copy of production for a last check of exactly what is about to ship | The team, stakeholders |
| Production | The live system | Real users |

Each environment normally has its own servers, database, and credentials, so a mistake in staging costs nothing and a staging password cannot unlock production. A release moves through them in order. This is the "break less" payoff from Day 1 in practice.

GitHub models this with **Environments**. An environment such as `staging` is a named target a job can declare, and it carries its own rules:

| Feature | What it does |
|---|---|
| Required reviewers | The job pauses until a named person approves it in the GitHub interface |
| Wait timer | Delays the job by a set number of minutes |
| Deployment branches | Restricts which branches may deploy there (for example, only `main` to production) |
| Environment secrets and variables | Available only to jobs that declare that environment, and override repository-level ones of the same name |

Environments with protection rules are available for public repositories on every plan; private repositories need a paid plan.

### Step 7.1: Create the `staging` environment

In the repository: **Settings**, **Environments**, **New environment**. Name it `staging` and click **Configure environment**. Tick **Required reviewers**, search for your own username, add it, and click **Save protection rules**. (In a one-person repository, leave "Prevent self-review" unticked, or nobody could approve.)

### Step 7.2: A practice workflow that uses it

Use a harmless job so that the approval mechanics can be seen without any servers. On `main`:

```bash
git switch main
git pull
nano .github/workflows/environment-demo.yml
```

```yaml
name: Environment Demo

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building..."

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - run: echo "Deploying to staging"
```

The only new line is `environment: staging`. Commit and push:

```bash
git add .github/workflows/environment-demo.yml
git commit -m "Add environment approval demo"
git push
```

### Step 7.3: Approve it

In the Actions tab, open the **Environment Demo** run. `build` completes, and `deploy-staging` stops with the status **Waiting** and a **Review deployments** button. Click it, tick `staging`, and click **Approve and deploy**. The job then runs.

**Checkpoint 7:** you saw a job pause, approved it yourself, and watched it continue. This is exactly the gate the final pipeline puts in front of a deployment. Delete `environment-demo.yml` afterwards if you do not want it triggering on every push to `main`.

---

## Part 8: The Remaining Pipeline Stages

Parts 3 to 7 gave you every mechanism the full pipeline uses. What remains is combining them with Docker and a real server.

| Stage | What it does | Pieces already learned |
|---|---|---|
| Test | The matrix build | Parts 3 and 4 |
| Build | Builds a Docker image and pushes it to Docker Hub | `needs: test`, secrets |
| Deploy to staging | Pulls the new image on the staging server and restarts it | `needs: build`, `environment: staging`, SSH using secrets |
| Approval | A reviewer approves before staging proceeds | Part 7 |
| Production | Deploys the same image, only when a person asks | `workflow_dispatch` with an environment input, `environment: production` |

### The five secrets

Stored under Settings, Secrets and variables, Actions, and read as `${{ secrets.NAME }}`:

| Secret | Purpose |
|---|---|
| Docker Hub username | Identifies the account that owns the image |
| Docker Hub token | An access token created in Docker Hub, used instead of the password and revocable on its own |
| Deployment host | The address of the server to deploy to |
| Deployment user | The account on that server to log in as |
| SSH private key | Proves to the server that the pipeline is allowed in |

The SSH key should be a **dedicated key pair** made only for deployment (`ssh-keygen -t ed25519`), not the personal key from Day 8. The public half goes in the deployment user's `~/.ssh/authorized_keys` on the server (with `~/.ssh` at mode 700 and the file at 600), and the private half becomes the GitHub secret. If it ever leaks, that one key is removed from the server and nothing else is affected.

### Can GitHub reach the VM?

This is the practical catch in using the Ubuntu VM as the deployment server. GitHub-hosted runners run on the public internet. The VM, in VirtualBox NAT mode, sits behind a private address (reachable from Windows only through the `localhost:2222` forwarding rule), and no machine on the internet can open a connection to it. An SSH deploy step pointed at the VM will time out.

The realistic options:

- **Deploy to a server that is reachable from the internet,** such as a small cloud VM (AWS EC2, for instance). This is also closest to real deployments.
- **Use a tunnel or private network,** such as Cloudflare Tunnel or Tailscale, to give the VM an address the runner can reach.
- **Run a self-hosted runner on the VM itself.** The runner makes only outbound connections to GitHub, so nothing needs to be exposed, and the deploy commands run locally on the VM with no SSH step.

Forwarding a router port straight to the VM's SSH would also work, but exposes SSH to the whole internet and is the riskiest choice.

---

## Part 9: Advanced Reference — A Real Manual Deployment to AWS with Terraform

Read this after Terraform and AWS have been covered in the course; following it hands-on needs an AWS account and an IAM role configured for GitHub. It shows how everything above looks in a production-style workflow: a manually triggered deploy with two inputs that downloads a packaged build and applies it with Terraform.

### Steering the run with `if:`

The `deploy_type` input chooses the behavior:

| Input | Package comes from | Terraform workspace |
|---|---|---|
| `build` | A **workflow artifact** from an earlier run | `dev` |
| `release` | A **GitHub Release** asset for the given tag | `prod` |

Two download steps carry `if: github.event.inputs.deploy_type == 'build'` and `== 'release'`, so only the matching one runs and the other is skipped. A later shell `if` sets `WORKSPACE=prod` or `dev` from the same input.

An **artifact** is a file saved by a workflow run and kept for a limited time (90 days by default). A **release** asset is attached to a tagged release and stays until deleted. Day-to-day builds use artifacts for dev; versioned releases are the durable packages that reach production.

### Logging in to AWS without stored keys: OIDC

```yaml
    permissions:
      id-token: write
      contents: read
    steps:
      - name: Configure AWS Credentials with OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          aws-region: us-east-1
```

The old way to let a pipeline use AWS was to store an access key and secret as GitHub secrets. Those are long-lived, and if they leak, anyone can use them until someone notices. **OIDC (OpenID Connect)** removes the stored key. The runner asks GitHub for a short-lived signed token stating which repository and branch the job belongs to. AWS is configured to trust GitHub as an identity provider and to let a specific IAM role be assumed only by tokens from that repository. The action trades the token for temporary AWS credentials that expire soon after the job.

`permissions: id-token: write` lets the job request that token, and `contents: read` still lets it read the repository. Declaring a `permissions:` block sets every unlisted permission to none, which is the principle of least privilege.

### Downloading the package

Both download steps call GitHub's REST API with `curl`, send a token in an `Authorization: Bearer` header, and use `jq` (a command-line JSON processor) to pick the right item:

```bash
artifact_id=$(echo "$response" | jq -r --arg NAME "$ARTIFACT_NAME" \
  '.artifacts[] | select(.name == $NAME) | .id')

if [[ -z "$artifact_id" || "$artifact_id" == "null" ]]; then
  echo "Artifact not found!"
  exit 1
fi
```

The `jq` line reads the list of artifacts, keeps the one whose name matches, and extracts its numeric ID. The guard uses `-z` (empty string test, from the scripting notes) and `exit 1` to fail the step, and therefore the job, if nothing was found. The release script also begins with `set -euo pipefail`, which stops the script at the first error (`-e`), treats unset variables as errors (`-u`), and fails a pipeline if any stage in it fails (`pipefail`). That line is good practice for any non-trivial script in a pipeline.

### Terraform in the pipeline

```bash
terraform init
terraform workspace select prod     # or: terraform workspace new prod
terraform plan -no-color -out=tfplan
terraform apply -auto-approve tfplan
```

- `init` downloads providers and connects to the state backend.
- **Workspaces** keep a separate state per environment (`dev`, `prod`) within the same Terraform code. The workflow selects the workspace if it exists and creates it otherwise.
- `plan -out=tfplan` computes the changes and saves that exact plan to a file, and `apply tfplan` executes that saved plan and nothing else, so what was planned is precisely what is applied.
- `-auto-approve` skips Terraform's interactive confirmation, which a pipeline needs because nobody is there to type "yes". It is also why this command is dangerous: it changes real infrastructure with no confirmation.

Every run starts on a fresh runner that is destroyed afterwards, so Terraform's state cannot live there. It has to be stored in a remote backend (an S3 bucket, for instance), or the next run would not know what already exists.

### Things worth noticing in this workflow

- **An input that does not exist is printed.** The debug step echoes `github.event.inputs.run_id`, but only `deploy_type` and `artifact_version` are declared, so it always prints blank.
- **Input values are pasted directly into shell scripts.** `${{ github.event.inputs.artifact_version }}` is substituted into the script text before the shell runs, so a crafted value could inject commands. The safer habit is to pass it through `env:` and refer to `"$VERSION"` in the script. The download steps already use `env:`; the debug, unzip, and workspace steps do not.
- **The artifact listing is paginated.** The API returns 30 artifacts per page by default, from all runs, so the wanted one may not appear. Adding `?name=...&per_page=100` to the request, or using the official `actions/download-artifact` action, avoids missing it.
- **A personal access token is used where the built-in token may do.** `PAT_GITHUB` is a long-lived credential. Adding `actions: read` to the `permissions:` block would let the automatic `${{ github.token }}` read artifacts in the same repository instead.
- **Production applies with no human checkpoint.** Declaring `environment: production` with required reviewers on the deploy job would put the approval gate from Part 7 in front of `terraform apply`.

---

## When Something Goes Wrong

| Symptom | Likely cause |
|---|---|
| The Actions tab shows no workflows | The file is not in `.github/workflows/` (check the lowercase `.github`), or was not pushed |
| "Invalid workflow file" | YAML indentation or syntax error; the message names the line |
| The Run workflow button is missing | The workflow file is not on the default branch yet; merge it into `main` |
| A matrix job installs the wrong Python | The version was not quoted: `3.10` must be `"3.10"` |
| `ModuleNotFoundError: No module named 'app'` | Run `python -m pytest`, not `pytest` |
| `git push` fails with `Permission denied (publickey)` | The VM's SSH key is not added to GitHub, or the remote uses an HTTPS address instead of the SSH one |
| A job sits at "Waiting" forever | It uses an environment with required reviewers; open the run and click Review deployments |
| Downstream jobs are skipped | A job in `needs:` failed |
| Nothing happens on a pull request from a fork | GitHub withholds secrets from fork pull requests by design |
