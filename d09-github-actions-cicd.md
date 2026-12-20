# .gitignore, YAML, and GitHub Actions — Automating the Pipeline

## `.gitignore` — Telling Git What Not to Track

Not every file in a project belongs in version control. Dependencies downloaded by a package manager, compiled output, log files, editor settings, and above all files containing passwords or API keys should never end up in a repository. A `.gitignore` file is a plain text file, placed in the repository, that lists patterns of files and folders Git should pretend do not exist.

A typical one for a Node.js project:

```
# dependencies
node_modules/

# build output
dist/
build/

# secrets and local configuration
.env
*.pem

# logs
*.log
npm-debug.log*

# operating system and editor clutter
.DS_Store
.vscode/
```

Reading the syntax:

| Pattern | Meaning |
|---|---|
| `# text` | A comment |
| `*.log` | Any file ending in `.log`, in any folder (`*` is a wildcard) |
| `node_modules/` | A directory (the trailing slash means folders only), including everything inside it |
| `/config.json` | Only the `config.json` at the repository root, not one in a subfolder |
| `!keep.log` | An exception: do not ignore this file even though an earlier pattern matched it |
| `**/temp` | A `temp` folder at any depth |

Once the file exists, `git status` stops listing matching files as untracked, and `git add .` skips them.

Several details are worth knowing:

- **It only affects untracked files.** If a file was already committed, adding it to `.gitignore` does nothing, because Git is already tracking it. The fix is to remove it from tracking without deleting it from disk: `git rm --cached .env`, then commit.
- **It protects against accidents, not leaks that already happened.** A secret committed once stays in the history even after being ignored. That secret must be revoked and replaced. This is the reason CI pipelines read credentials from GitHub Secrets (covered below) rather than from files in the repository.
- **Debugging a pattern:** `git check-ignore -v <file>` prints which rule, in which file, is causing the file to be ignored.
- **Starting points:** the `github/gitignore` repository on GitHub holds ready-made templates for nearly every language and framework, and GitHub offers them when creating a new repository.
- **Scope:** a `.gitignore` can sit in any folder and applies to that folder and below. Rules meant for every repository on one machine (editor files, OS files) can go in a global file configured with `git config --global core.excludesfile ~/.gitignore_global`.

The `.gitignore` committed in the class repository is the same idea applied to a project with a frontend and two backends.

---

## YAML — The Language Pipelines Are Written In

GitHub Actions workflows, Docker Compose files, Kubernetes manifests, and Ansible playbooks all share one thing: they are written in **YAML** ("YAML Ain't Markup Language"). It is a format for writing structured data that people can read and edit comfortably, which is why it became the default for configuration in DevOps tooling. Learning it once pays off for the rest of the course.

YAML expresses three things: key-value pairs, lists, and nesting. Structure comes from **indentation**.

```yaml
name: Build Pipeline          # a key with a text value
retries: 3                    # a number
enabled: true                 # a boolean

branches:                     # a list: each item starts with "- "
  - main
  - dev

job:                          # nesting: indented keys belong to the parent
  runs-on: ubuntu-latest
  steps:
    - name: Say hello         # a list item that is itself a set of keys
      run: echo "Hello"
```

The same structure written as JSON, for comparison:

```json
{
  "name": "Build Pipeline",
  "retries": 3,
  "enabled": true,
  "branches": ["main", "dev"],
  "job": {
    "runs-on": "ubuntu-latest",
    "steps": [{ "name": "Say hello", "run": "echo \"Hello\"" }]
  }
}
```

The two are equivalent; YAML simply drops the braces, brackets, and most of the quotes.

Rules that cause most of the errors beginners hit:

- **Indent with spaces, never tabs.** Two spaces per level is the convention. Mixed or inconsistent indentation changes the meaning of the file or breaks it.
- **A space is required after the colon** (`key: value`, not `key:value`).
- **A dash starts a list item**, and items in the same list must line up vertically.
- **Multi-line text** uses a block marker. `|` keeps line breaks exactly as written, which is what lets a `run:` step contain several shell commands. `>` folds the lines into one.
  ```yaml
  run: |
    npm install
    npm test
  ```
- **Quote anything ambiguous.** Strings containing `:`, `#`, or starting with special characters need quotes, and a version like `node-version: '22.0.0'` is quoted so it stays text.
- `#` starts a comment.

When a workflow fails with "Invalid workflow file," the cause is almost always a YAML indentation or syntax mistake, and the error message gives a line number.

---

## Where GitHub Actions Fits

Day 1 introduced the DevOps cycle: code, build, test, release, deploy, monitor, repeat. Doing those steps by hand is exactly the "manual everything" problem DevOps set out to remove. **CI/CD** is the automation of the middle of that cycle:

- **Continuous Integration (CI):** every change pushed to the repository is automatically built and tested, so that integration problems surface within minutes instead of weeks.
- **Continuous Delivery/Deployment (CD):** a change that passes those checks is automatically packaged and released, or deployed, without a person running commands.

**GitHub Actions** is GitHub's built-in CI/CD and automation platform. It watches for events in a repository (a push, a pull request, a schedule, a manual click) and responds by running a defined set of steps on a temporary machine that GitHub provides. Its significance is that automation lives next to the code: the pipeline definition is a YAML file in the same repository, versioned, reviewed, and branched like everything else (the GitOps idea from the Git notes), and it needs no separate server to install or maintain.

It is not limited to CI/CD. Anything that should happen automatically in response to something happening in a repository can be an Actions workflow.

---

## The Vocabulary

| Term | Meaning |
|---|---|
| **Workflow** | One automated process, defined in one YAML file inside `.github/workflows/`. A repository can have many. |
| **Event / trigger** | The thing that starts a workflow, declared under `on:`. Examples: `push`, `pull_request`, `schedule` (cron), `workflow_dispatch` (manual button), `release`. |
| **Job** | A group of steps that run together on the same machine. Jobs in a workflow run in parallel by default, unless one declares that it depends on another with `needs:`. |
| **Step** | A single task inside a job: either a shell command (`run:`) or a reusable action (`uses:`). Steps in a job run in order and share the machine's filesystem. |
| **Runner** | The machine that executes a job. `runs-on: ubuntu-latest` requests a GitHub-hosted Linux virtual machine, created fresh for the job and destroyed afterward. Teams can also register their own machines as **self-hosted runners**. |
| **Action** | A reusable, packaged unit of automation that a step can call with `uses:`, such as `actions/checkout@v4`. Written once, used by anyone. |
| **`with:`** | The inputs passed to an action (its parameters). |
| **`env:`** | Environment variables. Can be set for the whole workflow, one job, or one step; the narrowest scope wins. |
| **Secrets** | Encrypted values stored in repository settings (Settings, Secrets and variables, Actions) and read with `${{ secrets.NAME }}`. GitHub masks them in logs. Used for passwords, tokens, and webhook URLs. |
| **Variables** | Non-secret configuration values stored in the same settings page and read with `${{ vars.NAME }}`. |
| **Context / expression** | The `${{ ... }}` syntax, which evaluates a value at run time. Contexts include `github` (information about the event), `secrets`, `vars`, `env`, `steps`, and `needs`. |
| **`if:`** | A condition controlling whether a job or step runs, e.g. `if: github.event_name == 'pull_request'`. |
| **`needs:`** | Makes a job wait for other jobs to succeed first, which defines the pipeline's order. |
| **`id:` and outputs** | A step with an `id` can publish values that later steps read as `steps.<id>.outputs.<name>`. |
| **Artifact** | A file produced by a run (a build, a test report) that can be saved and downloaded afterward. |
| **Cache** | Saved files, usually downloaded dependencies, reused between runs to speed them up. |
| **Matrix** | A way to run the same job across several combinations, such as three Node versions on two operating systems. |
| **Composite action** | A custom action made by bundling several steps into a folder with an `action.yml` file, kept in the same repository. |
| **Reusable workflow** | A whole workflow that other workflows call, to avoid repeating the same pipeline in many repositories. |

---

## Writing Workflows: By Hand, or Found Somewhere?

Both, and in practice most real workflows are a mix.

1. **The skeleton is written by hand.** The triggers, the job layout, the order of steps, and the project-specific commands (`npm test`, `docker build ...`) are the author's own YAML.
2. **The heavy lifting is borrowed.** Instead of writing shell scripts to check out code, install Node, log in to Docker Hub, or deploy to AWS, a step calls a ready-made action with `uses:`. These live on the GitHub Marketplace.
3. **Starter templates exist.** The repository's Actions tab offers suggested workflows for the detected language (Node, Python, Docker, and so on) as a starting file to edit.
4. **Repeated logic can be extracted.** The class repository does this with its own composite actions under `.github/actions/`, so the same lint check is written once and called three times.

---

## The GitHub Marketplace

The **GitHub Marketplace** (`github.com/marketplace`) is the public catalog of actions, filterable by category, that any workflow can use. Using one takes a single line:

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: '22'
```

The part before the `@` is `owner/repository`; the part after is a **version**: a tag like `v4`, a branch, or a full commit hash. Actions published by `actions/` are maintained by GitHub itself, and other publishers may carry a "verified creator" badge.

Because an action is code that runs inside the pipeline with access to its secrets, third-party actions deserve scrutiny: check who maintains them, read what they do, and prefer pinning to a specific version, or even a full commit hash, rather than a moving tag. This is a real concern, not a theoretical one; popular actions have been compromised before, with credentials leaked from the workflows that used them.

### What can actually be done with it

| Task | Typical real-world use |
|---|---|
| Run tests and linters | Block a pull request when tests fail or code style is violated |
| Build artifacts | Compile a frontend, build a Java jar, package a Python wheel |
| Build and push container images | `docker build`, then push to Docker Hub, GitHub Container Registry, or AWS ECR |
| Deploy | Push to AWS (EC2, ECS, S3), Azure, Google Cloud, a Kubernetes cluster, GitHub Pages, or a plain server over SSH |
| Infrastructure as code | Run `terraform plan` on every pull request and `apply` on merge |
| Security scanning | CodeQL, Semgrep, Trivy for container images, dependency audits |
| Notifications | Post build results or new pull requests to Slack, Teams, or email |
| Release automation | Generate changelogs and version tags, publish packages to npm or PyPI |
| Repository housekeeping | Auto-label pull requests, close stale issues, greet first-time contributors |
| Scheduled jobs | Nightly backups, weekly dependency checks, cron-style reports |
| Dependency updates | Dependabot raises pull requests when libraries have new versions |

The class repository demonstrates five of these in one file: commit message linting, code linting and security checks, Slack notification, Docker image building, and pushing to Docker Hub.

---

## What Is Free, and What Is Restricted

**Public repositories:** standard GitHub-hosted runners are free, with no minute cap. This is why open source projects and learning repositories can run pipelines at no cost.

**Private repositories:** each account gets a monthly allowance of included usage, which resets at the start of each billing cycle:

| Plan | Included minutes (standard Linux runners) | Artifact storage |
|---|---|---|
| GitHub Free | 2,000 | 500 MB |
| GitHub Pro | 3,000 | 1 GB |
| GitHub Team | 3,000 | 2 GB |
| GitHub Enterprise Cloud | 50,000 | 50 GB |

Two points need care when reading these numbers:

- GitHub changed how the allowance is expressed in late 2026: it is now a shared dollar-based pool (about $12 per month on Free and $18 on Pro and Team), which works out to the same 2,000 or 3,000 minutes at the standard Linux rate of roughly $0.006 per minute. Rates and allowances have been revised several times in 2026, so the billing page in GitHub's documentation is the authority.
- Minutes are not all equal. Windows and macOS runners cost more per minute than Linux, so they use up the allowance faster. Larger runners (more CPU and memory) are billed separately and are never free on public repositories.

Hard limits that apply regardless of plan:

- A single job can run for at most **6 hours**, and a workflow run for at most **35 days**.
- A matrix can generate at most **256 jobs** in one run.
- Concurrent job limits depend on the plan (on GitHub Free, 20 jobs at once, with a smaller limit for macOS).
- Cache storage is limited to **10 GB per repository**, and artifacts count against the plan's storage allowance.
- Scheduled (cron) workflows in a public repository are automatically disabled after 60 days without repository activity.
- Workflows triggered by pull requests from **forks** do not receive repository secrets, as a security measure.

Self-hosted runners (a machine the team runs itself) avoid per-minute charges for compute, but GitHub has announced and adjusted a per-minute platform charge for them in private repositories during 2026, so that is worth checking before building a pipeline around one.

---

## GitHub Actions vs Jenkins

They solve the same problem, running automated build, test, and deployment pipelines, but they are built differently.

| | GitHub Actions | Jenkins |
|---|---|---|
| **Where it runs** | A hosted service built into GitHub; nothing to install | Software installed and operated on the team's own server |
| **Pipeline file** | YAML in `.github/workflows/` | A `Jenkinsfile`, written in Groovy-based syntax |
| **Machines that run jobs** | GitHub-hosted runners (created on demand) or self-hosted ones | Agents (nodes) that the team sets up and maintains |
| **Reusable building blocks** | Actions from the Marketplace | Plugins, installed into the Jenkins server |
| **Secrets** | Repository or organization secrets | The Jenkins credentials store |
| **Setup effort** | Add a YAML file and push | Install, configure, secure, and update the server and plugins |
| **Cost** | Free tier, then per-minute billing | The software is free; the servers and maintenance time are the cost |
| **Flexibility** | Strong, tied to GitHub's events and ecosystem | Very high; works with any source control and can be heavily customized |
| **Typical fit** | Projects already hosted on GitHub; fast setup | Large or legacy environments, strict on-premises requirements, heavily customized pipelines |

The concepts map almost one to one, which makes the second tool easy once the first is understood:

| GitHub Actions | Jenkins |
|---|---|
| Workflow | Pipeline |
| Job | Stage |
| Step | Step |
| Runner | Agent / node |
| Action | Plugin |
| `on:` trigger | Webhook / SCM polling trigger |
| Secrets | Credentials |

Jenkins is covered later in the course, and this table is the quickest bridge between the two.

---

## Reading a Real Workflow: `Blog-CICD`

The class repository (`madhu094/Blog-CICD`) is a monorepo with three services (`frontend`, `backend1`, `backend2`) and holds a workflow at `.github/workflows/main.yaml`. The folder name must be lowercase `.github`, exactly; Linux paths are case-sensitive and GitHub only looks in that location.

### The top of the file

```yaml
name: GitHub Actions For CI (DEV)
run-name: ${{ github.actor }} is running a GitHub Actions workflow for CI
```
`name` is the label shown in the Actions tab. `run-name` is the title of each individual run, and uses the `github` context: `github.actor` is the username that triggered it.

```yaml
on:
  pull_request:
    branches: [ "dev" ]
  push:
    branches: [ "dev" ]
```
The triggers. The workflow starts when someone opens or updates a **pull request targeting `dev`**, or when commits are **pushed to `dev`** (which includes a pull request being merged into it). A push to any other branch does nothing.

```yaml
env:
  DOCKERHUB_USERNAME: ${{ secrets.DOCKERHUB_USERNAME }}
  DOCKERHUB_PASSWORD: ${{ secrets.DOCKERHUB_PASSWORD }}
  GITHUB_TOKEN: ${{ secrets.PAT_GITHUB }}
  PAGES_REPO: madhuSudanSharma1/blog-page
  PAGES_TOKEN: ${{ secrets.PAGES_TOKEN }}
```
Workflow-level environment variables, available to every job. Most are pulled from Secrets: Docker Hub credentials, a GitHub personal access token, and a token for publishing to a separate GitHub Pages repository. `PAGES_REPO` is a plain, non-secret value.

### The jobs and how they depend on each other

```
commitlint (PRs only) ───────────┐
                                 ├──▶ notify-slack-pr (PRs only)
lint-all-services ───────────────┤
        │                        └──▶ notify-slack-push (pushes only)
        ├──▶ build-and-push-frontend (pushes only)
        └──▶ build-and-push-backends (pushes only)
```

`needs:` creates this order. Linting must pass before anything is notified or built. The two `if: github.event_name == ...` conditions split the workflow by event: pull requests run the commit message check and the PR notification; pushes run the push notification and the Docker builds. A job whose `if` is false is skipped.

### Job by job

**`commitlint`** (pull requests only) enforces **Conventional Commits**, a message format where each commit begins with a type:

```
feat: add comment form          (accepted)
fix: correct login redirect     (accepted)
docs: update setup guide        (accepted)
added some stuff                (rejected)
```

Its steps: check out the code with `fetch-depth: 0` (the full history, needed so Git can compare against the base branch); install Node 22; install the `commitlint` tool with npm; write a one-line config file with `echo "..." > commitlint.config.js` (the redirect from the shell notes); and then run:

```bash
git log origin/${{ github.base_ref }}..HEAD --pretty=format:"%s" | npx commitlint
```
`git log A..B` lists the commits in `B` that are not in `A`, so this selects exactly the commits the pull request adds. `--pretty=format:"%s"` prints only each commit's subject line, and the pipe hands those lines to `commitlint`, which fails the job if any breaks the format. In a pull request event, `github.base_ref` is the branch being merged into (here, `dev`).

**`lint-all-services`** runs on every trigger. After checkout it calls the same local action three times:

```yaml
- name: Run frontend lint & security
  uses: ./.github/actions/lint-and-security-checks
  with:
    directory: frontend
```
`uses: ./.github/actions/...` points to a **composite action** stored in the repository itself, a folder with an `action.yml` describing its steps. The `with:` block passes the service folder as an input, so one definition checks all three services. The checkout step must come first, because a local action can only be used after the repository's files exist on the runner. The final step just prints a success message, and is reached only if every earlier step passed.

**`notify-slack-pr`** and **`notify-slack-push`** call a local `slack` action. The webhook URL arrives through a secret placed in the job's `env`. The message is a JSON string using Slack's formatting, where `<url|text>` becomes a clickable link, and the pull request's link comes from `github.event.pull_request.html_url`.

**`build-and-push-frontend`** and **`build-and-push-backends`** build Docker images and push them to Docker Hub, but only for services that actually changed. The sequence in each:

1. Check out the code with full history (`fetch-depth: 0`).
2. Call the local `has-changed` action with `dir: frontend`. It gives the step an `id` (`check_frontend`) so its result can be read later as `steps.check_frontend.outputs.changed`.
3. **Set Docker image tag**, only `if: steps.check_frontend.outputs.changed == 'true'` (outputs are always text, hence the quotes around `'true'`). This step is a shell script:
   ```bash
   if [[ "${GITHUB_REF}" =~ ^refs/tags/ ]]; then
     VERSION=${GITHUB_REF#refs/tags/}
     echo "tag=${VERSION}" >> $GITHUB_OUTPUT
   else
     SHORT_SHA=$(echo "${GITHUB_SHA}" | cut -c1-6)
     echo "tag=dev-${SHORT_SHA}" >> $GITHUB_OUTPUT
   fi
   ```
   It decides the image's tag. If the run is for a Git tag, the tag name (with the `refs/tags/` prefix stripped by `${GITHUB_REF#refs/tags/}`) becomes the version; otherwise the tag is `dev-` plus the first six characters of the commit hash (`cut -c1-6`), such as `dev-a1b2c3`. Writing `tag=...` to the file `$GITHUB_OUTPUT` is how a step publishes an output. The syntax is the same `$(...)` and `${...}` from the shell scripting notes.
4. Call the local `build-and-push` action with the service name, the tag read from `steps.set.outputs.tag`, and flags `package_artifact` and `dev` that are inputs defined by that action.

The backends job does the same for two services, and its tagging step runs if either one changed. Building only what changed is the key idea of the file: in a monorepo, editing the frontend should not rebuild both backends. It saves runner minutes and time.

### Things worth noticing in this workflow

- **`github.base_ref` is empty on a push.** It only exists for pull request events, so the push notification, which prints `to ${{ github.base_ref }} branch`, shows a blank branch name. `github.ref_name` holds the branch for pushes and would fix it.
- **The tag branch of the tagging script never runs here.** The workflow only triggers on pushes to branches, so `GITHUB_REF` never starts with `refs/tags/`. That logic is useful only if the same script is shared with a workflow that also triggers on tags (adding `tags:` under `push:`).
- **Some comments disagree with the triggers.** "Runs on every thing PR or push to any branch" is written above jobs in a workflow that triggers only for `dev`.
- **Every job receives every secret.** Workflow-level `env:` exposes the Docker and Pages credentials even to jobs that only lint. Scoping each secret to the job or step that needs it limits the damage if a third-party action misbehaves.
- **Mixed action versions.** `commitlint` uses `actions/checkout@v3` while every other job uses `v4`. Keeping them aligned avoids surprises.

---

## How to Use and Run It

A workflow is not executed manually the way a script is. It is **installed** by committing the file, and GitHub runs it whenever its trigger fires.

### What must exist first

1. **The file in the right place**: `.github/workflows/main.yaml` (lowercase `.github`, `.yaml` or `.yml`), committed to the repository.
2. **The local actions** the workflow calls, under `.github/actions/` (`lint-and-security-checks`, `slack`, `has-changed`, `build-and-push`). If they are missing, the jobs that use them fail immediately.
3. **The branch the triggers name**: `dev` must exist.
4. **The secrets**, added in the repository under Settings, Secrets and variables, Actions: `DOCKERHUB_USERNAME`, `DOCKERHUB_PASSWORD`, `PAT_GITHUB`, `PAGES_TOKEN`, and `SLACK_WEBHOOK_URL`. A missing secret does not stop the run; it expands to an empty string, and the step that needed it fails with a login or authentication error.
5. **The service folders** (`frontend`, `backend1`, `backend2`) with the files the checks and Docker builds expect.

### Triggering it

```bash
# 1. Push to dev: triggers the "push" side (lint, Slack push notice, Docker builds)
git switch -c dev
git push -u origin dev

# 2. Open a pull request: triggers the "pull_request" side
git switch -c feat/add-comments
# ...edit files...
git add .
git commit -m "feat: add comment form"     # must follow Conventional Commits
git push -u origin feat/add-comments
# on GitHub: open a pull request from feat/add-comments into dev

# 3. Merge the pull request: this is a push to dev, so the build-and-push jobs run
```

A push to `feat/add-comments` on its own starts nothing, because the workflow only listens to `dev`. Opening the pull request starts the commit check, linting, and the Slack notice. Merging it starts linting, the push notice, and image builds for whichever services changed.

### Watching it run

Open the repository's **Actions** tab, select the run, then a job, then a step to read its log. Each job appears as a node in a graph that mirrors the `needs:` diagram above. On a pull request, the same jobs appear at the bottom as status checks, and branch protection can require them to pass before merging. A failed job turns red, and every job that depends on it is skipped. **Re-run failed jobs** is available from the run page.

### Practicing with a smaller workflow first

Before debugging the full pipeline, a minimal workflow confirms that the whole mechanism works. Saved as `.github/workflows/hello.yaml`:

```yaml
name: Hello Actions
on:
  push:
  workflow_dispatch:        # adds a manual "Run workflow" button in the Actions tab

jobs:
  hello:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Say hello
        run: |
          echo "Triggered by ${{ github.actor }}"
          uname -a
          ls -la
```

After pushing it, the run appears in the Actions tab within seconds. The `uname -a` output shows the Linux virtual machine GitHub created for the job. `workflow_dispatch:` is the trigger to add to any workflow that should also be runnable by hand.

### Testing before pushing

Every test of a workflow normally costs a commit. The open source tool **`act`** runs workflows locally in Docker containers to shorten that loop, though it does not reproduce everything GitHub does, particularly secrets and some hosted-runner details.

### When it fails

| Symptom | Likely cause |
|---|---|
| "Invalid workflow file" | YAML indentation or syntax error; the message names the line |
| Workflow never starts | File is not in `.github/workflows/`, folder name has the wrong case, or the push was to a branch not listed under `on:` |
| `Can't find 'action.yml'` | A `uses: ./.github/actions/...` step ran before `actions/checkout`, or the action's folder is missing |
| Docker login or push fails | `DOCKERHUB_USERNAME` or `DOCKERHUB_PASSWORD` secret missing or wrong |
| Commitlint fails | A commit message in the pull request does not follow `type: description` |
| Downstream jobs show as skipped | A job listed in `needs:` failed, or its `if:` was false |
| Secrets empty on a pull request from a fork | GitHub withholds secrets from fork pull requests by design |

For more detail from a failing run, setting a repository secret named `ACTIONS_STEP_DEBUG` to `true` turns on verbose logging for the next run.
