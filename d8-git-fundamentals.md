# Git — Version Control from the Ground Up

## Before Git: Reaching the VM from the Windows Terminal

Today involves a lot of copying and pasting: SSH keys, repository URLs, commit hashes. The VirtualBox console window is a poor place to do that, because it has no proper clipboard integration with Windows. The fix is to stop working inside that window and connect to the VM from the Windows terminal over SSH instead. The VirtualBox console is only needed for this one-time setup.

### On the VM (in the VirtualBox console)

1. Start the Ubuntu Server VM in VirtualBox.
2. Log in with the Ubuntu username and password created during installation.
3. Refresh the package index:
   ```bash
   sudo apt update
   ```
4. Install the SSH server:
   ```bash
   sudo apt install openssh-server -y
   ```
   If "Install OpenSSH server" was ticked during the Ubuntu installation, it is already present and this command simply reports that nothing needed doing.
5. Confirm the service is running:
   ```bash
   sudo systemctl status ssh
   ```
   Look for `active (running)`. If it is not running, `sudo systemctl enable --now ssh` starts it immediately and makes it start on every boot (the same start-plus-enable pair used for Nginx, combined into one command).

### Finding the VM's IP address

Every network connection to the VM needs its address, and the VM can report it directly. In the VirtualBox console, run:

```bash
ip a
```
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:ab:cd:ef brd ff:ff:ff:ff:ff:ff
    inet 10.0.2.15/24 metric 100 brd 10.0.2.255 scope global dynamic enp0s3
    inet6 fe80::a00:27ff:feab:cdef/64 scope link
```

The output is divided into one block per network interface. Reading it:

- **`lo`** is the loopback interface, the machine talking to itself (`127.0.0.1`, covered in the networking notes). It is always there and can be ignored when looking for the VM's address.
- **`enp0s3`** is the VM's actual network card. The name varies by setup (`enp0s8` and `eth0` are also common), but it is the interface whose state reads `UP` and which is not `lo`.
- **`inet 10.0.2.15/24`** is the IPv4 address. The `/24` after it is the subnet mask written in shorthand, meaning the first 24 bits identify the network (the same as `255.255.255.0`). The address itself is everything before the slash.
- **`link/ether`** is the card's MAC address, a hardware identifier that is not needed here.
- **`inet6`** is the IPv6 address, which can be ignored for now.

Two shorter alternatives print only what is needed:

```bash
ip -4 -br a        # one line per interface, IPv4 only
hostname -I        # just the addresses, nothing else
```

If no `inet` line appears under the network card, the VM has no address, which usually means the adapter is disabled in VirtualBox's network settings or the VM was started before the settings were changed. Reboot the VM and check again.

### Making the VM reachable from Windows

A running SSH server is only half of it. By default, VirtualBox attaches the VM to a **NAT** network, which hides it behind a private address. Running `ip a` inside the VM shows something like `10.0.2.15`, and that address only exists inside VirtualBox's private network. Typing `ssh username@10.0.2.15` from Windows will simply time out. There are two ways to fix this.

**Option A: Port forwarding (keeps NAT, recommended).** VirtualBox listens on a port of the Windows machine and passes whatever arrives there to the VM's SSH port.

1. In VirtualBox, open the VM's **Settings, Network, Adapter 1, Advanced, Port Forwarding**.
2. Add a rule: Name `SSH`, Protocol `TCP`, Host Port `2222`, Guest Port `22`. Leave both IP fields empty.
3. Click OK.

From now on, Windows port 2222 leads to the VM's port 22. This works on any network, because the address it relies on (`127.0.0.1`, the Windows machine itself) never changes.

**Option B: Bridged Adapter.** The VM joins the real network as if it were another computer.

1. Open **Settings, Network, Adapter 1** and set **Attached to** to **Bridged Adapter**, selecting the Windows machine's active network adapter (Wi-Fi or Ethernet).
2. Reboot the VM and run `ip a` to read its new address, something like `192.168.1.x`.

The drawbacks: the address can change whenever the router reassigns it, and some campus or public Wi-Fi networks block devices from talking to each other, which makes bridged mode fail.

### Connecting from Windows

Open Windows Terminal or PowerShell. Windows 10 and 11 include an SSH client, so nothing needs installing.

With port forwarding (Option A):
```bash
ssh username@127.0.0.1 -p 2222
```

With a bridged adapter (Option B):
```bash
ssh username@<vm-ip-address>
```

The first connection asks whether to trust the server's fingerprint; answer `yes`, then enter the Ubuntu password. Copying in Windows and right-click pasting in this terminal now works normally.

### Confirming where you are: `uname -a`

Once connected, the terminal window is running on Windows, but every command executes on Ubuntu. That distinction is easy to lose track of, and a quick check settles it:

```bash
uname -a
```
```
Linux ubuntu-server 6.8.0-31-generic #31-Ubuntu SMP PREEMPT_DYNAMIC x86_64 x86_64 x86_64 GNU/Linux
```

- If the output starts with `Linux` and shows Ubuntu-related details, the session is inside the Ubuntu VM.
- A Git Bash window on Windows reports a Windows-flavored environment instead (the name starts with `MINGW64_NT`).

The shell prompt (`username@ubuntu-server:~$`) shows the same thing at a glance, since it contains the VM's hostname. Typing `exit` ends the SSH session and returns to the local Windows prompt.

### Optional: a shortcut for the connection

Typing the full command every time gets old. With Option A, an entry in the SSH config file on Windows (`C:\Users\<you>\.ssh\config`) reduces it to one word:

```
Host ubuntu-vm
    HostName 127.0.0.1
    Port 2222
    User username
```

After that, `ssh ubuntu-vm` is all it takes.

One gotcha: if the VM is ever rebuilt, SSH refuses to connect with a `REMOTE HOST IDENTIFICATION HAS CHANGED` warning, because the new VM has a different host key than the one remembered. Clear the stale entry and reconnect:

```bash
ssh-keygen -R "[127.0.0.1]:2222"
```

Git itself is usually preinstalled on Ubuntu Server. Confirm with `git --version`, and install it if missing:

```bash
sudo apt install git
```

---

## Git, GitHub, GitLab, Bitbucket — Four Names, Two Different Things

These get used as if they were interchangeable. They are not.

**Git** is a tool. It runs on your own machine and tracks the history of changes to files in a project. It works entirely offline, needs no account, and has no website.

**GitHub, GitLab, and Bitbucket** are hosting platforms. They store Git repositories on a server so that a team can share them, and they add collaboration features on top: pull requests, issue tracking, access control, automation.

| | GitHub | GitLab | Bitbucket |
|---|---|---|---|
| Owned by | Microsoft | GitLab Inc. | Atlassian |
| Known for | The largest community and open source hosting | Built-in CI/CD pipelines, and can be self-hosted on a company's own servers | Tight integration with Jira and other Atlassian tools |
| Typical use | Open source, startups, portfolios | Companies that want one platform for code and pipelines, or that must host internally | Teams already living inside the Atlassian ecosystem |

All three speak Git. A repository can be moved between them with no loss of history, because the history belongs to Git, not to the platform.

---

## Where Git Keeps Everything: `.git`

Running `git init` inside a folder creates a hidden directory called `.git`. Every piece of history, every branch, and every setting for that repository lives inside it. The project files outside it are just the current working copy.

```
.git/
├── HEAD         # points at the branch (or commit) currently checked out
├── config       # settings for this repository, including remotes
├── hooks/       # scripts that can run automatically on events like commit
├── index        # the staging area
├── objects/     # the actual content: files, directory trees, commits
├── refs/        # branches and tags, stored as pointers to commits
└── logs/        # the data behind git reflog
```

Two consequences follow from this. First, deleting the `.git` folder deletes the entire history and leaves behind ordinary, untracked files. Second, copying a project folder together with its `.git` folder copies the whole repository, history included.

Inside `objects/`, Git stores four kinds of things: **blobs** (file contents), **trees** (directory listings pointing to blobs), **commits** (a snapshot plus metadata), and **tags**. Everything is addressed by its hash.

---

## Local Repository vs Remote Repository

A **local repository** is the copy on your own machine, the `.git` folder described above. Commits made here are private until shared.

A **remote repository** is a copy hosted somewhere else, typically on GitHub. By convention, the main remote is named `origin`.

Moving work between the two uses four commands:

| Command | Direction | What it does |
|---|---|---|
| `git clone <url>` | Remote to local | Copies an entire remote repository, history included, onto your machine, and sets up `origin` automatically |
| `git push` | Local to remote | Uploads your new commits |
| `git fetch` | Remote to local | Downloads new commits from the remote but does not change your working files |
| `git pull` | Remote to local | Fetches, then immediately merges the new commits into your current branch (`fetch` + `merge`) |

---

## What a Commit ID Is

Every commit gets a **commit ID**, also called a commit hash: a 40-character hexadecimal string such as `a1b2c3d4e5f67890abcdef1234567890abcdef12`. It is a SHA-1 checksum calculated from everything that defines the commit:

- the snapshot of the project (the tree)
- the parent commit's ID
- the author and committer, with timestamps
- the commit message

Change any one of those and the ID changes completely. Day-to-day, the first 7 characters are enough to refer to a commit (`git show a1b2c3d`).

**If the same commit exists in four places, does it have the same ID? Yes, if it is genuinely the same commit.** When a commit is pushed, pulled, or cloned, Git copies the object byte for byte, so every copy carries the identical hash. This is exactly how Git recognizes that two repositories already share a piece of history: the IDs match.

The distinction that trips people up is between the same commit and the same changes. If two people independently make an identical edit, they produce two different commits with different IDs, because the timestamps, authors, and parents differ. The same applies to operations that rewrite history, such as `rebase` and `cherry-pick`: they create new commits containing the same changes but with new parents, and therefore new IDs.

---

## Why Pulling Matters to Every Collaborator

Nothing in Git updates a teammate's repository automatically. When one person pushes to GitHub, the others' local copies stay exactly as they were until they pull.

This has real consequences:

- A collaborator who does not pull keeps working from an outdated base. Their changes will eventually collide with work already pushed.
- If they try to push without having pulled, Git rejects the push, because their history does not contain commits that exist on the remote. Pulling first is how they bring those commits in.
- The longer someone waits between pulls, the larger and harder the eventual merge conflicts become.

The habit that prevents most of these problems is simple: pull before starting work, and pull again before pushing.

---

## GitOps

**GitOps** extends the idea of version control from application code to infrastructure. The principle is that a Git repository is the single source of truth for what the system should look like. Server configuration, Kubernetes manifests, and pipeline definitions are all written as files and stored in Git.

Changes are never made directly on the running system. They are made by committing to the repository, usually through a pull request that a teammate reviews. An automated agent (Argo CD and Flux are the common ones for Kubernetes) watches the repository and continuously reconciles the live environment to match whatever Git says it should be.

The payoff connects directly to the Day 1 themes: every change has an author, a timestamp, and a reviewer; rolling back a bad change is a `git revert` rather than a scramble; and the "works on my machine" problem shrinks, because the environment is defined in code rather than in someone's memory. This is also why Git is the foundation for everything that follows in the course: Jenkins pipelines, Dockerfiles, Ansible playbooks, and Kubernetes YAML all live in Git repositories.

---

## The Three Areas, and Reading Every `git status`

Before walking through commands, one model explains almost everything Git does. Files move through three areas:

```
Working directory  ──git add──▶  Staging area  ──git commit──▶  Repository
(files as you edit them)         (what the next                  (permanent history
                                  commit will contain)            in .git)
```

The **staging area** (also called the index) is a holding zone. It lets you choose exactly which changes go into the next commit, rather than committing everything at once. `git status` simply reports where each file currently sits.

### Step 1: Create a repository

```bash
mkdir myproject && cd myproject
git init
```
```
Initialized empty Git repository in /home/username/myproject/.git/
```
This created the `.git` folder. Depending on the Git version, a hint about the default branch name may follow. To set it once for all future repositories:

```bash
git config --global init.defaultBranch main
```

### Step 2: Status of an empty repository

```bash
git status
```
```
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

- `On branch main` — the branch currently checked out.
- `No commits yet` — the history is empty. This line disappears after the first commit.
- `nothing to commit` — no files exist for Git to look at.

### Step 3: Create a file

```bash
echo "Hello World" > file1.txt
git status
```
```
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	file1.txt

nothing added to commit but untracked files present (use "git add" to track)
```

`echo "Hello World" > file1.txt` writes the text into a new file (the `>` redirects output into the file, overwriting anything already there).

- **Untracked files** — the file exists in the folder, but Git has never been told to watch it. It is not part of any history.
- The parenthetical hint names the command that moves it forward: `git add`.

### Step 4: Stage the file

```bash
git add file1.txt
git status
```
```
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   file1.txt
```

- **Changes to be committed** — the file is now in the staging area. The next commit will include it.
- `new file:` — Git is reporting that this file did not exist in the previous commit.
- The hint `git rm --cached <file>` shows how to take it back out of staging.

### Step 5: Commit

```bash
git commit -m "File1 added"
```
```
[main (root-commit) a1b2c3d] File1 added
 1 file changed, 1 insertion(+)
 create mode 100644 file1.txt
```

Reading it piece by piece:

- `main` — the branch the commit landed on.
- `(root-commit)` — this is the very first commit in the repository. Later commits omit this label.
- `a1b2c3d` — the short commit ID.
- `File1 added` — the message given with `-m`.
- `1 file changed, 1 insertion(+)` — a summary of lines added or removed.
- `create mode 100644` — the file was created with standard permissions (the same `rw-r--r--` numeric notation from the `chmod` notes: 6 for the owner, 4 and 4 for group and others).

If this command fails with `Author identity unknown`, Git does not yet know who you are. That is what the next step is for.

```bash
git status
```
```
On branch main
nothing to commit, working tree clean
```
**Working tree clean** means every tracked file matches the last commit exactly. This is the state to return to after every piece of work.

### Step 6: Who is committing — `git config`

Every commit records an author. Git takes that from its configuration:

```bash
git config user.name
```
This prints the configured name, or prints nothing at all if none is set. To set both values once for every repository on this machine:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Configuration exists at three levels, and the narrower level wins:

| Level | Flag | Stored in | Applies to |
|---|---|---|---|
| System | `--system` | `/etc/gitconfig` | Every user on the machine |
| Global | `--global` | `~/.gitconfig` | Every repository for the current user |
| Local | `--local` (default) | `.git/config` | Only the current repository |

`git config --list` shows everything currently in effect. Use the same email as the GitHub account, or the commits will not be linked to your profile.

### Step 7: Read the history

```bash
git log
```
```
commit a1b2c3d4e5f67890abcdef1234567890abcdef12 (HEAD -> main)
Author: Your Name <you@example.com>
Date:   Mon Jan 5 10:22:31 2026 +0545

    File1 added
```

- `commit <40-character hash>` — the full commit ID.
- `(HEAD -> main)` — `HEAD` is Git's marker for "where you are now," and here it is sitting on the tip of `main`.
- `Author` and `Date` — taken from the config above and the system clock.
- The indented text is the commit message.

Useful variations: `git log --oneline` (one line per commit), `git log --oneline --graph --all` (a text drawing of all branches).

### Step 8: Modify the file and see exactly what changed

```bash
echo "Hello World1" > file1.txt
git status
```
```
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   file1.txt

no changes added to commit (use "git add" and/or "git commit -a")
```

- **Changes not staged for commit** — Git is tracking this file and sees it differs from the last commit, but the change has not been staged.
- `modified:` — an existing file was altered.
- `git restore file1.txt` would throw the change away and restore the committed version.

```bash
git diff
```
```
diff --git a/file1.txt b/file1.txt
index 980a0d5..3b18e51 100644
--- a/file1.txt
+++ b/file1.txt
@@ -1 +1 @@
-Hello World
+Hello World1
```

| Line | Meaning |
|---|---|
| `diff --git a/file1.txt b/file1.txt` | The comparison is between the `a` version (old) and the `b` version (new) of this file |
| `index 980a0d5..3b18e51 100644` | The short hashes of the old and new file contents, plus the file mode (hashes will differ on your machine) |
| `--- a/file1.txt` / `+++ b/file1.txt` | Old file marked with `---`, new file with `+++` |
| `@@ -1 +1 @@` | The hunk header: starting at line 1 in the old file (`-1`) and line 1 in the new file (`+1`) |
| `-Hello World` | A line removed (shown in red) |
| `+Hello World1` | A line added (shown in green) |

`git diff` compares the working directory against the staging area. Once a file is staged, `git diff` shows nothing for it. To see what is staged and about to be committed, use `git diff --staged`.

### Every `git status` state at a glance

| Message | Meaning | Typical next step |
|---|---|---|
| `Untracked files` | File exists, Git has never seen it | `git add` |
| `Changes to be committed` | File is staged | `git commit` |
| `Changes not staged for commit` | Tracked file was modified but not staged | `git add` |
| `nothing to commit, working tree clean` | Everything matches the last commit | Carry on working |
| `Your branch is ahead of 'origin/main' by N commits` | Local commits not yet pushed | `git push` |
| `Your branch is behind 'origin/main' by N commits` | Remote has commits you lack | `git pull` |
| `Your branch and 'origin/main' have diverged` | Both sides have commits the other lacks | `git pull`, then resolve if needed |
| `Unmerged paths` | A merge conflict is waiting to be resolved | Edit the files, `git add`, `git commit` |

---

## Connecting the Ubuntu Server to GitHub with SSH

GitHub needs to know that the machine pushing code is really you. SSH keys solve this without typing a password or token on every push. A key pair has two halves: a **private key** that never leaves the VM, and a **public key** that is handed to GitHub. GitHub can verify the private key's owner using only the public half.

**1. Generate the key pair on the VM**
```bash
ssh-keygen -t ed25519 -C "you@example.com"
```
Accept the default file location. A passphrase is optional but recommended. This creates `~/.ssh/id_ed25519` (private) and `~/.ssh/id_ed25519.pub` (public).

**2. Print the public key**
```bash
cat ~/.ssh/id_ed25519.pub
```
Copy the entire line, starting with `ssh-ed25519`. This is the step where the SSH-from-Windows setup pays off: select, copy, and paste works normally.

**3. Add it to GitHub**
On GitHub: Settings, then SSH and GPG keys, then New SSH key. Give it a recognizable title (such as `ubuntu-vm`), paste the key, and save.

**4. Test the connection**
```bash
ssh -T git@github.com
```
The first time, SSH asks whether to trust GitHub's host fingerprint; answer `yes`. A working setup replies:
```
Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
```
The "does not provide shell access" part is normal. It means authentication worked.

**5. Use SSH URLs for repositories**
```bash
git remote add origin git@github.com:<username>/<repo>.git
git push -u origin main
```
`git remote add origin <url>` registers the remote under the name `origin`. The `-u` flag on the first push links the local `main` to `origin/main`, so later `git push` and `git pull` need no arguments. For an existing repository, `git clone git@github.com:<username>/<repo>.git` sets all this up automatically.

Always use the SSH form of the URL (`git@github.com:...`), not the HTTPS form, or Git will go back to asking for credentials.

---

## Branching

A **branch** is a lightweight, movable pointer to a commit. Creating one does not copy any files; it just creates a new label. This is why branching in Git is nearly instant and why it is used constantly.

`HEAD` marks which branch is currently checked out. A commit made now moves that branch's pointer forward.

```bash
git branch                 # list branches, current one marked with *
git checkout -b feat-A     # create a branch called feat-A and switch to it
git switch main            # switch back to main
git branch -d feat-A       # delete a branch that has been merged
```

`git checkout -b feat-A` is shorthand for creating the branch and switching to it in one step. The newer equivalent is `git switch -c feat-A`; both are common, and the older `checkout` form is still what most documentation and teammates use.

### Branching in daily practice

The standard working rhythm in most teams:

1. `git switch main` and `git pull`, to start from the latest code.
2. `git checkout -b feat-login`, a new branch for one piece of work.
3. Make small, focused commits on that branch.
4. `git push -u origin feat-login`, to publish it.
5. Open a **pull request** on GitHub. Teammates review the changes and automated checks run.
6. Merge into `main` once approved, then delete the branch.

The point of this routine is isolation. `main` always holds working code, and half-finished experiments stay on their own branches where they cannot break anyone else.

Branch names usually carry a prefix describing the work: `feat/` for features, `fix/` for bug fixes, `hotfix/` for urgent production fixes, `docs/` for documentation.

### Trunk-based development

Teams differ in how they use branches, and **trunk-based development** is one of the two main approaches. The "trunk" is the main branch, like the trunk of a tree.

In this model:
- There is one long-lived branch, `main`, and everyone integrates into it constantly, at least daily.
- Any other branch is short-lived, living for hours or a day or two before being merged.
- Unfinished work reaches `main` hidden behind **feature flags** (a switch in code that keeps the feature off until it is ready), rather than waiting on a long-lived branch.
- It depends heavily on automated tests and CI, since `main` changes all the time and must stay releasable.

The alternative is **Git Flow**, which keeps several long-lived branches (`develop`, `release`, `hotfix`) alongside `main`. It suits software shipped in scheduled versions, but long-lived branches drift apart and make merges painful.

Trunk-based development ties directly to the Day 1 DORA metrics. Small, frequent merges raise **deployment frequency** and shorten **lead time for changes**, and small changes are easier to reverse, which improves **time to recovery**. That is why it is the model most DevOps teams aim for.

---

## `git reflog` — The Safety Net

`git log` shows the history of commits on a branch. `git reflog` shows something different: a chronological record of every place `HEAD` has pointed, including commits that are no longer on any branch.

```bash
git reflog
```
```
a1b2c3d (HEAD -> feat-A) HEAD@{0}: commit: Add login form
f4e5d6c HEAD@{1}: checkout: moving from main to feat-A
f4e5d6c HEAD@{2}: commit: Update README
```

This matters when something goes wrong. After an accidental `git reset --hard` or a deleted branch, the commits seem gone, but the reflog still remembers them:

```bash
git reflog                              # find the hash from before the mistake
git checkout -b rescued <hash>          # put a branch back on that commit
```

Two limits to remember: the reflog is local only (it is never pushed or shared), and its entries expire after a while (about 90 days for reachable commits, 30 for unreachable ones). It is the first place to look whenever it feels like work has been lost.

---

## Merge Strategies

Merging combines the work of one branch into another. Git has several ways of doing it, and the right one depends on how the branches relate and what history the team wants to keep.

**Fast-forward merge.** If `main` has not moved since the feature branch was created, there is nothing to reconcile. Git just slides the `main` pointer forward to the branch's latest commit. No new commit is created, and the history stays a straight line.

```
Before:   main
            ↓
          A ── B ── C ── D      (feat-A)

After:    A ── B ── C ── D      (main and feat-A both here)
```

**Three-way merge (merge commit).** If both branches have new commits, the histories have diverged. Git finds their common ancestor, compares both sides against it, and creates a new **merge commit** with two parents that ties them together. This is Git's default whenever fast-forward is not possible, and `git merge --no-ff` forces it even when fast-forward would work, which preserves the record that a branch existed.

```
          C ── D            (feat-A)
         /       \
A ── B ──── E ──── M        (main, M = merge commit)
```

**Squash merge.** Takes every commit on the feature branch and compresses them into a single new commit on the target branch. The branch's messy intermediate history ("wip", "fix typo", "fix again") disappears, leaving one clean commit per feature. The cost is that the individual commits are lost from `main`.

**Rebase.** Instead of merging, `git rebase main` (run from the feature branch) replays the branch's commits on top of the latest `main`, as if the work had started from there all along. The result is a perfectly linear history with no merge commits. Because the commits are replayed, they receive new IDs, which means the golden rule applies: **never rebase commits that others have already pulled**, as it rewrites shared history.

| Strategy | History shape | Keeps individual commits | Rewrites commit IDs | Typical use |
|---|---|---|---|---|
| Fast-forward | Linear | Yes | No | Simple, non-diverged branches |
| Merge commit | Branches visible | Yes | No | Preserving the full record of how work happened |
| Squash | Linear | No, collapsed into one | New commit created | Keeping `main` tidy, one commit per feature |
| Rebase | Linear | Yes | Yes | Cleaning up a personal branch before merging |

GitHub exposes three of these directly on a pull request: **Create a merge commit**, **Squash and merge**, and **Rebase and merge**.

Separately from the above, `git merge -s <strategy>` selects the underlying algorithm for combining content. The default, `ort`, handles nearly everything. Others (`ours`, `octopus`) exist for specialized cases and rarely come up in everyday work.

### When a merge conflict happens

If both branches changed the same lines, Git cannot decide which version wins and stops:

```
CONFLICT (content): Merge conflict in file1.txt
Automatic merge failed; fix conflicts and then commit the result.
```

Inside the file, Git marks both versions:

```
<<<<<<< HEAD
Hello from main
=======
Hello from feat-A
>>>>>>> feat-A
```

Everything between `<<<<<<<` and `=======` is the current branch's version; everything between `=======` and `>>>>>>>` is the incoming branch's. Resolving it means editing the file to the desired final content, removing the three marker lines, and then:

```bash
git add file1.txt
git commit
```

---

## When Local and Remote Disagree

This is the situation behind the earlier point about pulling. A teammate pushes a commit to GitHub; meanwhile, you commit locally without knowing. Now the two histories have diverged, and a push is refused:

```bash
git push
```
```
To github.com:username/repo.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'github.com:username/repo.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
```

`rejected ... (fetch first)` is Git protecting the remote: accepting the push would overwrite the teammate's commit. The safe way to diagnose is to look before changing anything:

```bash
git fetch
git status
```
```
On branch main
Your branch and 'origin/main' have diverged,
and have 1 and 1 different commits each, respectively.
  (use "git pull" if you want to integrate the remote branch with yours)
```

`git fetch` downloads the remote's new commits into `origin/main` without touching your working files, so it is always safe. `git status` then reports the relationship: **ahead** (you have unpushed commits), **behind** (the remote has commits you lack), or **diverged** (both).

**Case 1: behind only.** Nothing local conflicts, so the pull is a fast-forward:
```bash
git pull
```
```
From github.com:username/repo
   a1b2c3d..e4f5a6b  main       -> origin/main
Updating a1b2c3d..e4f5a6b
Fast-forward
 file2.txt | 1 +
 1 file changed, 1 insertion(+)
```
`Fast-forward` confirms that Git simply moved the pointer forward.

**Case 2: diverged.** `git pull` fetches and then merges, creating a merge commit (and opening an editor for its message). If the two sides touched different files or different lines, Git combines them automatically. If they touched the same lines, a conflict appears and gets resolved exactly as described above. After resolving, `git push` goes through.

**Case 3: diverged, but a linear history is preferred.**
```bash
git pull --rebase
```
This replays your local commits on top of the fetched ones instead of creating a merge commit.

The routine that avoids most of this pain: `git pull` at the start of work, small frequent commits, and `git pull` again just before `git push`.

---

## Command Reference

| Command | Purpose |
|---|---|
| `git init` | Create a new repository in the current folder |
| `git clone <url>` | Copy a remote repository locally |
| `git status` | Show the state of working directory and staging area |
| `git add <file>` / `git add .` | Stage a file / stage all changes |
| `git commit -m "msg"` | Save the staged changes as a commit |
| `git diff` / `git diff --staged` | Show unstaged / staged changes |
| `git log --oneline --graph --all` | Compact history of all branches |
| `git branch` / `git switch <name>` | List branches / change branch |
| `git checkout -b <name>` | Create and switch to a new branch |
| `git merge <branch>` | Merge a branch into the current one |
| `git fetch` | Download remote commits without merging |
| `git pull` / `git pull --rebase` | Fetch and merge / fetch and rebase |
| `git push` / `git push -u origin <branch>` | Upload commits / upload and set tracking |
| `git remote -v` | Show configured remotes |
| `git reflog` | Show where `HEAD` has been, for recovering lost work |
| `git restore <file>` | Discard uncommitted changes in a file |
| `git config --list` | Show all active configuration |
