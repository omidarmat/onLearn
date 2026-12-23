# SSH

In order to interact with your Gitlab or Github repo via SSH key you fist need to generate an SSK key. Then you can copy the content of the key and add it as an SSH key to your Gitlab or Github account. Here is the steps you should follow:

## 1. Generate a new key

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

When prompted for a file path, just hit Enter to use the default (`~/.ssh/id_ed25519`), then confirm overwriting the old one.

## 2. Add it to the SSH agent

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

## 3. Copy the new public key

```bash
cat ~/.ssh/id_ed25519.pub
```

## 4. Update GitHub

- Go to GitHub → Settings → SSH and GPG keys
- Delete the old key
- Click "New SSH key", paste the new public key, save

## 5. Update GitLab

- Go to GitLab → Preferences → SSH Keys
- Delete the old key
- Add the new public key, save

## 6. Test both connections

```bash
ssh -T git@github.com
ssh -T git@gitlab.com
```

Both should greet you by username.

---

One thing to keep in mind: if you use this key anywhere else (other servers, services), you'll need to update those too before the old key stops working.

# Managing remotes in a repo

To remove a remote origin from your repo:

```
git remote remove <remote-name>
```

# Ignoring already-tracked items

When you are trying to ignore some folders or files that are already tracked by git, you canno simply add them to the `.gitignore` file. You should also remove them from Git's cache:

```
git rm -r --cached <folder-name>/
git rm --cached <file-name>
```

Then commit the change:

```
git commit -m 'stop tracking files'
```

Then you can push your changes to the remote.

# Part 1 — Advanced Git

## 1. Understanding Git's internal model

Before learning advanced commands, it is important to understand three areas in which Git keeps track of your project.

### 1.1 The three main areas

Git maintains three important areas:

| Area                       | Purpose                                                       |
| -------------------------- | ------------------------------------------------------------- |
| Working directory          | Your actual project files where you write and modify code.    |
| Staging area (index)       | Changes you have selected to be included in your next commit. |
| Repository (local history) | Your committed snapshots and their history.                   |

Consider this workflow:

```bash
# Modify a file
vim src/components/Header.tsx

# Stage the changes
git add src/components/Header.tsx

# Commit the staged changes
git commit -m "Add responsive header"
```

The progression is:

```text
Working Directory
       |
       | git add
       v
  Staging Area
       |
       | git commit
       v
 Local Repository
```

There is also a fourth important concept: the remote repository.

A remote repository is another copy of the Git repository, usually hosted on GitHub.

Your local repository and the remote repository have independent histories until you synchronize them.

### 1.2 What exactly is a commit?

A commit is a snapshot of your project at a particular point in time.

Each commit contains information such as:

- A unique SHA identifier.
- The author and committer.
- A timestamp.
- A commit message.
- A reference to its parent commit or commits.
- A reference to the project tree representing its contents.

For example:

```bash
git log --oneline
```

Possible output:

```text
a8f3c21 Add authentication middleware
c9d2e10 Implement user registration
f1b8a32 Initialize project
```

Each commit represents a point in your project's history.

Git branches are essentially movable references to commits. `HEAD` identifies what you currently have checked out, usually through a branch.

Understanding these concepts makes the advanced commands much easier to understand.

---

## 2. git fetch vs git pull

These commands are both used to retrieve changes from a remote repository, but they have an important difference.

### 2.1 git fetch

`git fetch` downloads new commits, branches, tags, and other relevant references from a remote repository without integrating those changes into your current branch.

Syntax:

```bash
git fetch <remote>
```

For example:

```bash
git fetch origin
```

Suppose you and your teammate are working on the same project.

Your local history:

```text
A --- B --- C
          ^
         main
```

Your teammate pushes two new commits:

```text
A --- B --- C --- D --- E
          ^
         main
```

After executing:

```bash
git fetch origin
```

Your local repository knows about commits D and E, but your local `main` branch remains at C.

The resulting situation is:

```text
A --- B --- C --- D --- E
          ^           ^
         main    origin/main
```

Here:

- `main` is your local branch.
- `origin/main` is your local representation of the remote `main` branch.

This representation is called a **remote-tracking branch**.

You can inspect the difference:

```bash
git log --oneline main..origin/main
```

This shows commits available on the remote-tracking branch that are not in your local branch.

You can also inspect the changes themselves:

```bash
git diff main origin/main
```

### 2.2 When should you use fetch?

Use `fetch` when you want to inspect remote changes before integrating them.

For example:

You are working on a feature branch, and your teammate has been working on `main`.

Before deciding how to incorporate their changes, execute:

```bash
git fetch origin

git log --oneline HEAD..origin/main

git diff HEAD origin/main
```

Now you can understand what has changed remotely without modifying your current branch.

This is particularly useful in larger development teams where you don't necessarily want to integrate every remote change immediately.

### 2.3 git pull

`git pull` retrieves remote changes and integrates them into your current branch.

Conceptually:

```bash
git pull
```

is equivalent to:

```bash
git fetch
git merge
```

However, Git also supports configuring `pull` to use rebase instead of merge.

For example:

```bash
git pull --rebase origin main
```

This performs:

1. Fetch the latest remote changes.
2. Rebase your current branch on top of the fetched branch.

### 2.4 A practical example

Suppose you are working on a feature branch:

```text
A --- B --- C
          \
           D --- E
                ^
             feature
```

Meanwhile, your teammate has pushed a new commit to `main`:

```text
A --- B --- C --- F
          \
           D --- E
                ^
             feature
```

You want to incorporate F into your feature branch.

Using merge:

```bash
git fetch origin
git merge origin/main
```

Using rebase:

```bash
git fetch origin
git rebase origin/main
```

We'll examine the differences between these approaches later.

### 2.5 Useful variations

```bash
# Fetch a particular remote
git fetch origin

# Fetch all configured remotes
git fetch --all

# Fetch and remove obsolete remote-tracking references
git fetch --all --prune

# Pull using merge
git pull --no-rebase

# Pull using rebase
git pull --rebase

# Pull only if a fast-forward is possible
git pull --ff-only
```

**My recommendation:** Develop the habit of using `git fetch` before integrating changes when you want to inspect what your teammates have pushed. Use `git pull` when you are comfortable with your configured integration strategy.

---

## 3. git reset vs git restore

These two commands are often confusing because both can undo changes.

However, they primarily operate on different parts of Git's internal model.

- `git reset` can move your current branch reference to another commit and can also manipulate the staging area.
- `git restore` restores file contents in the working directory or staging area.

### 3.1 git restore

Let's say you have modified a file:

```text
src/services/userService.ts
```

You haven't staged or committed the modification.

You decide that you don't want those changes anymore.

Execute:

```bash
git restore src/services/userService.ts
```

Git restores the file from the index (normally the last staged version).

If the file hasn't been staged, this effectively restores its content from the current commit.

**Important:** This discards the unstaged modifications to that file.

#### Unstaging a file

Suppose you have executed:

```bash
git add src/services/userService.ts
```

But now you decide that you don't want this file included in your next commit.

Execute:

```bash
git restore --staged src/services/userService.ts
```

This removes the file from the staging area but preserves your modifications in the working directory.

In other words:

Before:

```text
Working Directory: Modified
Staging Area: Modified
```

After:

```text
Working Directory: Modified
Staging Area: Original
```

This is a very useful command when you accidentally stage files that you don't want to commit.

#### Restoring a file from a particular commit

You can also restore a file from another commit:

```bash
git restore --source=<commit> src/services/userService.ts
```

For example:

```bash
git restore --source=HEAD~2 src/services/userService.ts
```

This restores the specified file's contents from two commits before HEAD into your working directory.

It does not move your current branch or erase commit history.

### 3.2 git reset

`git reset` has several behaviors depending on the options you provide.

Its most important use case is moving the current branch backward in commit history.

Suppose your history looks like this:

```text
A --- B --- C --- D
                ^
               HEAD
```

You realize that commits C and D should not have been created.

You can execute:

```bash
git reset <commit>
```

But the result depends on the reset mode.

#### A. --soft

```bash
git reset --soft HEAD~1
```

This moves your current branch back by one commit while preserving the changes introduced by that commit in the staging area.

Example:

Before:

```text
A --- B --- C
          ^
         HEAD
```

After:

```text
A --- B
     ^
    HEAD
```

The changes from C remain staged.

This is useful when:

- You want to undo your latest commit.
- You want to modify its contents.
- You want to create a different commit message.
- You accidentally committed before finishing your work.

Example:

```bash
git reset --soft HEAD~1

git commit -m "Implement user authentication"
```

You effectively recreate the last commit.

#### B. --mixed

```bash
git reset --mixed HEAD~1
```

This is the default behavior of `git reset` when no mode is specified.

It:

1. Moves the current branch backward.
2. Resets the staging area.
3. Preserves your modifications in the working directory.

Example:

```bash
git reset HEAD~1
```

This is useful when you want to undo a commit but keep the changes so you can select which files to stage again.

#### C. --hard

```bash
git reset --hard HEAD~1
```

<Important>Be careful with this command.</Important>

It:

1. Moves the current branch backward.
2. Resets the staging area.
3. Replaces tracked working-directory files with the selected commit's contents.

This discards tracked changes that are not present in the target commit.

For example, if you have committed something incorrectly and want to completely return to the previous commit:

```bash
git reset --hard HEAD~1
```

Do not use this command casually. Uncommitted work can be lost.

It does not normally remove untracked files; `git clean` is a separate command for that purpose.

### 3.3 Comparison table

| Command                 | Moves branch? | Changes staging area? | Changes working files? |
| ----------------------- | ------------- | --------------------- | ---------------------- |
| `restore file`          | No            | No                    | Yes                    |
| `restore --staged file` | No            | Yes                   | No                     |
| `reset --soft`          | Yes           | No                    | No                     |
| `reset --mixed`         | Yes           | Yes                   | No                     |
| `reset --hard`          | Yes           | Yes                   | Yes                    |

### 3.4 Real-world scenarios

| Situation                                                    | Recommended command         |
| ------------------------------------------------------------ | --------------------------- |
| Accidentally modified a file                                 | `git restore file`          |
| Accidentally staged a file                                   | `git restore --staged file` |
| Want to undo last commit but keep changes staged             | `git reset --soft HEAD~1`   |
| Want to undo last commit and unstage changes                 | `git reset HEAD~1`          |
| Want to discard local tracked changes and return to a commit | `git reset --hard HEAD`     |

**A useful rule:** Use `restore` primarily for file-level changes. Use `reset` when you need to change the staging state or move your branch's position in history.

---

## 4. git merge vs git rebase

This is one of the most important topics in collaborative Git development.

Both commands integrate changes from one branch into another, but they produce different commit histories.

Let's explore them using a realistic example.

### 4.1 The scenario

You are working on a feature branch called `feature/authentication`.

Your teammate is working on `main`.

Initially:

```text
A --- B --- C
          ^
         main
```

You create your feature branch:

```bash
git switch -c feature/authentication
```

You make two commits:

```text
A --- B --- C
          \
           D --- E
                ^
       feature/authentication
```

Meanwhile, your teammate adds a new commit to `main`:

```text
A --- B --- C --- F
          \
           D --- E
```

Now you want to incorporate F into your feature branch.

There are two common approaches.

### 4.2 git merge

First, switch to your feature branch:

```bash
git switch feature/authentication
```

Then merge `main`:

```bash
git merge main
```

If you are working with the remote branch, you might instead use:

```bash
git fetch origin
git merge origin/main
```

Git creates a merge commit if a fast-forward is not possible and a merge commit is needed.

The history becomes:

```text
A --- B --- C --- F
          \       \
           D --- E --- M
                       ^
                    feature
```

Here M is the merge commit.

It has two parents:

- The previous feature branch commit.
- The commit being merged from `main`.

#### Advantages of merge

- Preserves the original history of both branches.
- Does not rewrite existing commits.
- Is generally safe for branches shared by multiple developers.
- Clearly records when branches were integrated.

#### Disadvantages

- Can create many merge commits.
- Long-running feature branches can develop complicated histories.
- The commit history can become less linear.

### 4.3 git rebase

Instead of merging, you can rebase your feature branch onto the latest `main`.

```bash
git switch feature/authentication

git rebase main
```

Conceptually, Git takes your commits D and E and replays their changes on top of F.

The resulting history becomes:

```text
A --- B --- C --- F --- D' --- E'
                            ^
                         feature
```

Notice that D and E have become D' and E'.

Why?

Because Git creates new commits when replaying the changes. Their contents may be equivalent to the original commits, but their commit identities are different.

This is called **rewriting history**.

#### Advantages of rebase

- Creates a linear commit history.
- Avoids unnecessary merge commits.
- Makes the sequence of changes easier to follow.
- Useful for updating feature branches before submitting pull requests.

#### Disadvantages of rebase

- Rewrites commit history.
- Can create complicated conflict-resolution situations.
- Dangerous when applied carelessly to branches other developers are already using.

### 4.4 What happens when there are conflicts?

Imagine that both you and your teammate modify the same section of:

```text
src/services/authService.ts
```

Git might not be able to automatically integrate the changes.

With merge:

```bash
git merge origin/main
```

Git reports a conflict.

You inspect the file, resolve the conflicting code, and then:

```bash
git add src/services/authService.ts

git commit
```

With rebase:

```bash
git rebase origin/main
```

After resolving the conflict:

```bash
git add src/services/authService.ts

git rebase --continue
```

If you decide that you don't want to continue:

```bash
git rebase --abort
```

For a merge:

```bash
git merge --abort
```

### 4.5 Merge vs rebase: comparison

| Characteristic             | Merge                      | Rebase                               |
| -------------------------- | -------------------------- | ------------------------------------ |
| Rewrites history           | No                         | Yes                                  |
| Preserves branch structure | Yes                        | No, flattens the integrated sequence |
| Creates merge commits      | Sometimes                  | No, in ordinary rebase               |
| Produces linear history    | Not necessarily            | Usually                              |
| Safe for shared branches   | Generally                  | Only with coordination               |
| Common use case            | Integrating completed work | Updating a private feature branch    |

### 4.6 My recommended approach

For a two-person or small development team, I recommend the following:

**Use rebase to update your own feature branch:**

```bash
git fetch origin

git switch feature/my-feature

git rebase origin/main
```

**Use pull requests to integrate completed feature branches into main:**

On GitHub, you can choose between:

- Merge commit.
- Squash and merge.
- Rebase and merge.

These are GitHub pull request merge strategies, and they have slightly different effects on commit history.

For most small teams, squash and merge is a particularly practical choice because it combines the feature branch's commits into one commit on `main`.

**Golden rule:** Avoid rebasing commits that have already been pushed to a branch other developers are using, unless everyone involved understands and coordinates the history rewrite.

---

## 5. git checkout and its different use cases

`git checkout` is an older, multifunctional Git command.

It has historically been used for several different operations:

1. Switching branches.
2. Creating and switching to branches.
3. Checking out specific commits.
4. Restoring files from previous commits.

Modern Git provides more specialized commands:

- `git switch` for branch operations.
- `git restore` for restoring files.

However, understanding `checkout` is still important because you will encounter it frequently in existing projects and tutorials.

### 5.1 Switching branches

```bash
git checkout main
```

This switches your working directory to the `main` branch.

The modern equivalent:

```bash
git switch main
```

### 5.2 Creating and switching to a new branch

```bash
git checkout -b feature/user-profile
```

This creates a branch and switches to it.

Modern equivalent:

```bash
git switch -c feature/user-profile
```

### 5.3 Checking out a specific commit

You can inspect your project at a particular commit:

```bash
git checkout a8f3c21
```

This places you in a state called **detached HEAD**.

Normally, HEAD points to a branch:

```text
main -> A -> B -> C
                   ^
                  HEAD
```

But when you check out a specific commit:

```text
A -> B -> C -> D
          ^
         HEAD
```

HEAD points directly to a commit instead of a branch.

This is useful when:

- You want to inspect an old version of your project.
- You want to reproduce a bug that existed in a previous release.
- You want to compare the behavior of different commits.

Be careful when making commits in detached HEAD state: those commits are not automatically attached to a branch.

If you want to continue development from that commit, create a branch:

```bash
git switch -c investigation/old-bug
```

### 5.4 Checking out a remote branch

Suppose your teammate has pushed a branch called:

```text
feature/payment
```

You can retrieve its information:

```bash
git fetch origin
```

Then create a local tracking branch:

```bash
git switch --track origin/feature/payment
```

Or use the older syntax:

```bash
git checkout -b feature/payment origin/feature/payment
```

### 5.5 Restoring a file from a previous commit

Older Git syntax:

```bash
git checkout HEAD~1 -- src/components/Header.tsx
```

Modern equivalent:

```bash
git restore --source=HEAD~1 src/components/Header.tsx
```

The modern command is clearer because it separates branch switching from file restoration.

### 5.6 Summary

| Old syntax                    | Modern alternative                 |
| ----------------------------- | ---------------------------------- |
| `git checkout main`           | `git switch main`                  |
| `git checkout -b feature/x`   | `git switch -c feature/x`          |
| `git checkout commit-sha`     | `git switch --detach commit-sha`   |
| `git checkout commit -- file` | `git restore --source=commit file` |

My recommendation is to learn `switch` and `restore` for new development, but understand `checkout` because it remains widely used.

---

## 6. git revert and alternatives

`git revert` is particularly important when working with shared repositories.

It allows you to undo the effects of an existing commit without deleting that commit from history.

### 6.1 How revert works

Suppose your project's history looks like this:

```text
A --- B --- C --- D
```

Commit D introduces a bug.

You want to undo its changes.

Execute:

```bash
git revert D
```

Git creates a new commit that applies the inverse of D's changes.

The resulting history:

```text
A --- B --- C --- D --- E
                         ^
                        HEAD
```

E is the revert commit.

The original commit D still exists.

This is fundamentally different from `git reset`, which can move the branch backward and make commits disappear from the current branch history.

### 6.2 Practical example

Suppose a teammate merges a feature that causes problems in production.

You identify the problematic commit:

```bash
git log --oneline
```

You decide to revert it:

```bash
git revert <commit-sha>
```

If the revert applies cleanly, Git creates the new commit.

You can push it:

```bash
git push origin main
```

This is especially useful for shared branches because you don't need to rewrite the existing history.

### 6.3 Reverting multiple commits

Revert a particular commit:

```bash
git revert abc123
```

Revert several commits individually:

```bash
git revert abc123 def456
```

Revert a range:

```bash
git revert OLD_COMMIT..NEW_COMMIT
```

The range excludes `OLD_COMMIT` and includes `NEW_COMMIT`.

For a range, Git may open an interactive sequence; use `--no-commit` if you want to apply the inverse changes without immediately creating a commit for each one.

### 6.4 Reverting a merge commit

Suppose you merged a feature branch:

```bash
git merge feature/payment
```

This creates a merge commit.

If you want to revert that merge:

```bash
git revert -m 1 <merge-commit-sha>
```

The `-m 1` argument specifies the first parent as the mainline.

This tells Git which side of the merge should be considered the baseline.

This is important because reverting a merge commit is more complicated than reverting an ordinary commit.

### 6.5 Revert vs reset vs restore

| Command       | Main purpose                                         | Changes commit history?                   |
| ------------- | ---------------------------------------------------- | ----------------------------------------- |
| `git revert`  | Creates a new commit that reverses an earlier commit | Adds a commit; preserves existing history |
| `git reset`   | Moves branch position and/or resets the index        | Can rewrite current branch history        |
| `git restore` | Restores file contents                               | No                                        |

### 6.6 When should you use each?

Consider these situations:

**Situation A: You made a bad local commit and haven't shared it.**

```bash
git reset --soft HEAD~1
```

You want to edit the commit.

**Situation B: You pushed a bad commit to a shared branch.**

```bash
git revert <commit-sha>
```

You want to undo its effects without rewriting shared history.

**Situation C: You modified a file and want to discard your local changes.**

```bash
git restore <file>
```

You want to restore the file from the index.

### 6.7 Other alternatives

Depending on the situation, you can also use:

- `git commit --amend`: Modify the most recent commit, generally when it hasn't been shared.
- `git reset`: Move your branch backward.
- `git restore`: Restore files.
- `git reflog`: Find previous positions of HEAD and recover from many accidental Git operations.

A particularly useful recovery command is:

```bash
git reflog
```

It shows a local record of recent changes to HEAD.

For example, if you accidentally execute:

```bash
git reset --hard HEAD~2
```

You may be able to recover the previous commit by locating it in the reflog:

```bash
git reflog

git reset --hard <previous-commit-sha>
```

Do this before Git's relevant objects become unavailable through garbage collection.

---

## 7. Best practices for Git-based co-development

Now let's move from individual commands to a practical collaborative workflow.

Imagine two developers working on a Next.js application:

- Developer A: Authentication and user management.
- Developer B: Dashboard and reporting.

Both developers contribute to the same GitHub repository.

### 7.1 Adopt a feature-branch workflow

Avoid having both developers work directly on `main`.

A practical branch structure:

```text
main
  |
  |---- feature/authentication
  |
  |---- feature/dashboard
  |
  |---- fix/login-validation
  |
  |---- feature/user-settings
```

The main branch should contain code that has passed the team's integration and review process.

Create a feature branch:

```bash
git switch main

git pull --ff-only origin main

git switch -c feature/authentication
```

Work on the feature and commit your changes.

```bash
git add .

git commit -m "Implement authentication flow"
```

Push the branch:

```bash
git push -u origin feature/authentication
```

The `-u` option sets the upstream branch, making future pushes and pulls easier.

### 7.2 Use meaningful branch names

A practical naming convention:

| Type          | Example                  |
| ------------- | ------------------------ |
| Feature       | `feature/user-profile`   |
| Bug fix       | `fix/login-validation`   |
| Refactoring   | `refactor/auth-service`  |
| Documentation | `docs/api-documentation` |
| Hotfix        | `hotfix/payment-error`   |

A branch name should communicate its purpose.

### 7.3 Use meaningful commit messages

Avoid messages like:

```text
update
fix
changes
test
```

Prefer:

```text
feat: implement user registration
fix: handle expired authentication tokens
refactor: extract payment validation logic
docs: update API documentation
test: add authentication service tests
```

This convention is called Conventional Commits.

Common prefixes:

- `feat`: New functionality.
- `fix`: Bug fix.
- `refactor`: Code restructuring.
- `docs`: Documentation changes.
- `test`: Tests.
- `chore`: Maintenance tasks.

### 7.4 Synchronize your branch regularly

Suppose you are working on:

```text
feature/authentication
```

Your teammate has merged new changes into `main`.

You should periodically update your feature branch.

```bash
git fetch origin

git switch feature/authentication

git rebase origin/main
```

This helps you detect integration problems before your feature is ready for review.

For a branch that is already shared with your teammate, coordinate before rebasing because rebasing rewrites commit identities.

### 7.5 Use Pull Requests

A Pull Request (PR) is a GitHub mechanism for proposing that one branch's changes be integrated into another.

Typical process:

1. Create a feature branch.
2. Implement your changes.
3. Commit your changes.
4. Push your branch.
5. Open a PR targeting `main`.
6. Your teammate reviews the code.
7. Automated checks run.
8. Resolve requested changes.
9. Merge the PR.

A PR is much more than a mechanism for merging branches.

It provides:

- Code review.
- Discussion about specific lines of code.
- Automated testing.
- Build verification.
- Change tracking.
- A record of why a particular change was introduced.

### 7.6 Protect your main branch

In GitHub repository settings, configure branch protection or the equivalent ruleset.

Useful rules include:

- Require pull requests before merging.
- Require at least one approval.
- Require successful CI checks.
- Require conversations to be resolved.
- Restrict direct pushes to `main`, where appropriate.

For a two-person team, requiring one approval from the other developer is a sensible starting point.

### 7.7 Avoid committing unnecessary files

For a Node.js/Next.js project, a `.gitignore` might contain:

```gitignore
node_modules/
.next/
out/
dist/
build/

.env
.env.local
.env.production

*.log

.DS_Store
```

However, remember that some environment templates should be committed:

```text
.env.example
```

This file documents the environment variables required by the project without exposing actual credentials.

Never commit:

- Database passwords.
- API secrets.
- Private keys.
- Production credentials.
- Personal access tokens.

If a secret has been committed, removing it in a later commit does not erase it from Git history. Treat it as compromised, rotate it, and clean history if necessary.

### 7.8 Useful commands for daily collaboration

```bash
# Check the current state
git status

# See branches
git branch

# See local and remote-tracking branches
git branch -a

# See configured remotes
git remote -v

# Fetch remote updates
git fetch --all --prune

# Update the current branch
git pull

# See recent commits
git log --oneline --graph --all

# See changes not yet staged
git diff

# See staged changes
git diff --staged

# See changes between branches
git diff main...feature/my-feature

# See the current branch's upstream
git branch -vv

# Push current branch
git push

# Delete a merged local branch
git branch -d feature/my-feature

# Delete a remote branch
git push origin --delete feature/my-feature
```

### 7.9 A recommended workflow for your team

Here is a workflow I would recommend adopting:

```text
             GitHub
                |
                |
          main branch
                |
        +-------+-------+
        |               |
   Developer A      Developer B
        |               |
   feature/auth    feature/dashboard
        |               |
      Commit          Commit
        |               |
      Push             Push
        |               |
        v               v
       Pull Request   Pull Request
        |               |
        +-------+-------+
                |
          Code Review
                |
          Automated Tests
                |
              Merge
                |
              main
```

In practice:

```bash
# 1. Start with the latest main
git switch main
git pull --ff-only origin main

# 2. Create a feature branch
git switch -c feature/my-feature

# 3. Develop and commit
git add .
git commit -m "feat: implement my feature"

# 4. Push the branch
git push -u origin feature/my-feature

# 5. Open a Pull Request on GitHub

# 6. After review and merge, clean up
git switch main
git pull --ff-only origin main
git branch -d feature/my-feature
```

One final recommendation: keep feature branches relatively short-lived. The longer two developers work independently, the greater the chance that their changes will conflict.

---

## 8. Git submodules

Git submodules are a mechanism that allows you to include one Git repository inside another Git repository.

This is particularly useful when a project depends on another independently maintained Git repository.

### 8.1 Understanding the problem submodules solve

Imagine you are developing a large application:

```text
my-application/
├── frontend/
├── backend/
├── shared-components/
└── documentation/
```

Suppose `shared-components` is a separate project with its own Git repository.

You want:

- The shared-components project to maintain its own commit history.
- Developers to be able to work on it independently.
- Your main application to reference a particular version of it.
- Changes to the shared repository to be manageable separately.

One approach would be to copy its files into your project.

However, copying files creates problems:

- You lose the independent Git history.
- Updating the shared code becomes manual.
- Changes can become difficult to synchronize.
- Multiple projects might end up using different copies.

Git submodules solve this problem.

### 8.2 What is a submodule?

A submodule is a reference to a particular commit in another Git repository.

Your main repository doesn't directly contain the complete history of the submodule.

Instead, it records:

1. The repository URL.
2. The path where the submodule lives.
3. The exact commit that the parent repository expects.

For example:

```text
my-application/
├── frontend/
├── backend/
├── shared-components/  <-- Submodule
└── .gitmodules
```

The `shared-components` directory is itself a Git repository.

### 8.3 Adding a submodule

Suppose your shared components repository is hosted at:

```text
https://github.com/company/shared-components.git
```

From your main project directory:

```bash
git submodule add https://github.com/company/shared-components.git shared-components
```

Git will:

- Clone the external repository into `shared-components`.
- Create a `.gitmodules` file.
- Register the submodule in the parent repository's index.

Your `.gitmodules` file will look similar to:

```ini
[submodule "shared-components"]
    path = shared-components
    url = https://github.com/company/shared-components.git
```

Now inspect your repository:

```bash
git status
```

You should see something similar to:

```text
new file: .gitmodules
new file: shared-components
```

The submodule appears as a special Git entry rather than an ordinary collection of tracked files.

Commit these changes:

```bash
git add .gitmodules shared-components

git commit -m "chore: add shared components submodule"
```

Push the parent repository:

```bash
git push origin main
```

### 8.4 How does the parent repository track the submodule?

This is a particularly important detail.

Suppose the shared-components repository has the following history:

```text
A --- B --- C --- D
```

Your main application references commit C.

Later, the shared-components repository advances to D.

Your parent repository will still reference C until you explicitly update the submodule reference.

This is intentional.

It means your application has a predictable dependency version.

You can think of a submodule as a Git-managed dependency pinned to a specific commit.

### 8.5 Cloning a project containing submodules

Suppose another developer clones your main repository:

```bash
git clone https://github.com/company/my-application.git
```

The parent repository is cloned, but the submodule contents might not be initialized.

To clone everything in one operation:

```bash
git clone --recurse-submodules https://github.com/company/my-application.git
```

If the repository has already been cloned:

```bash
git submodule update --init --recursive
```

These commands initialize the submodules and check out the commits recorded by the parent repository.

### 8.6 Updating a submodule

Suppose your teammate has pushed new commits to `shared-components`.

You want to update the submodule to the latest commit on its configured remote branch.

Execute:

```bash
git submodule update --remote shared-components
```

This fetches the submodule's remote changes and updates the checked-out submodule commit according to its configured branch.

Afterward:

```bash
git status
```

The parent repository should report that the submodule reference has changed.

You must commit this change in the parent repository:

```bash
git add shared-components

git commit -m "chore: update shared components"
```

The parent repository now references the new submodule commit.

**Important:** Updating a submodule changes the reference in the parent repository. It does not automatically publish any unpushed changes inside the submodule itself.

### 8.7 Working inside a submodule

You can enter the submodule directory:

```bash
cd shared-components
```

You are now inside a separate Git repository.

You can execute normal Git commands:

```bash
git status

git switch -c feature/new-button

git add .

git commit -m "feat: add reusable button"

git push -u origin feature/new-button
```

You can even create branches, merge changes, resolve conflicts, and manage its history independently.

After committing and pushing your changes, return to the parent repository:

```bash
cd ..
```

The parent repository will detect that the submodule now points to a different commit.

To record this updated reference:

```bash
git add shared-components

git commit -m "chore: update shared components reference"
```

This is the normal workflow for independently developing a submodule.

### 8.8 Configuring a submodule's tracking branch

You can configure the submodule to follow a particular branch.

For example:

```ini
[submodule "shared-components"]
    path = shared-components
    url = https://github.com/company/shared-components.git
    branch = main
```

You can configure this using:

```bash
git config -f .gitmodules submodule.shared-components.branch main
```

Commit the modified `.gitmodules` file:

```bash
git add .gitmodules
git commit -m "chore: configure submodule tracking branch"
```

Then:

```bash
git submodule update --remote shared-components
```

will use the configured branch to determine which commit to check out.

Remember that the parent repository still records an exact commit, not a floating branch reference.

### 8.9 Removing a submodule

Removing a submodule requires a few steps.

First:

```bash
git submodule deinit -f shared-components
```

Then:

```bash
git rm -f shared-components
```

Remove the corresponding submodule entry from `.gitmodules` if it remains.

Finally:

```bash
git add .gitmodules

git commit -m "chore: remove shared components submodule"
```

### 8.10 Common submodule commands

| Command                                   | Purpose                                   |
| ----------------------------------------- | ----------------------------------------- |
| `git submodule add URL PATH`              | Add a submodule                           |
| `git clone --recurse-submodules URL`      | Clone a repository and its submodules     |
| `git submodule init`                      | Initialize registered submodules          |
| `git submodule update --init --recursive` | Initialize and check out recorded commits |
| `git submodule update --remote`           | Update to the configured remote branch    |
| `git submodule status`                    | Display submodule commit information      |
| `git submodule foreach 'git status'`      | Execute a command inside each submodule   |
| `git submodule deinit PATH`               | Deinitialize a submodule                  |

### 8.11 Are submodules always the best choice?

No.

Submodules are useful when you need to maintain a dependency as an independently version-controlled Git repository.

However, they introduce additional complexity:

- Developers must initialize and update submodules.
- Parent and child repositories have separate histories.
- Submodule commits must be pushed before the parent repository references them.
- CI/CD workflows must initialize submodules.
- Permissions to access private submodules must be configured.

For JavaScript and TypeScript projects, consider these alternatives:

| Approach            | Best use case                                                               |
| ------------------- | --------------------------------------------------------------------------- |
| npm packages        | Reusable JavaScript/TypeScript libraries                                    |
| Git submodules      | External repositories that need to remain independently version-controlled  |
| Monorepo            | Multiple related packages or applications maintained together               |
| Git subtree         | Incorporating another repository's code while keeping its history available |
| Copying source code | Small, stable pieces of code that do not need independent development       |

For example, if you are developing a reusable React component library, publishing it as an npm package is often more convenient than using a submodule.

If you have multiple related applications that share code and need coordinated development, a monorepo using tools such as Turborepo or Nx may be a better architectural choice.

# Part 2 - Github Actions

## 9. Introduction to GitHub Actions

GitHub Actions is one of the most useful features of GitHub for professional software development.

It is an automation and CI/CD platform that allows you to execute predefined tasks automatically when certain events happen in your repository.

For example, imagine you are developing a Next.js application.

Every time you push code to GitHub, you might want to:

1. Install the project dependencies.
2. Run ESLint.
3. Run TypeScript checks.
4. Run automated tests.
5. Build the application.
6. Deploy it to a production server if everything succeeds.

You could perform these steps manually, but GitHub Actions allows you to automate the entire process.

### 9.1 What does CI/CD mean?

Before going further, let's understand two important terms.

**CI — Continuous Integration**

Continuous Integration is a development practice in which developers frequently integrate their code into a shared repository.

Automated processes verify that new changes do not break the existing application.

For example:

```text
Developer pushes code
        |
        v
GitHub receives changes
        |
        v
Install dependencies
        |
        v
Run ESLint
        |
        v
Run tests
        |
        v
Build application
        |
        v
Report success or failure
```

This is a CI pipeline.

Instead of discovering problems after merging changes into the main branch, your team can discover them when a pull request is opened.

**CD — Continuous Delivery / Continuous Deployment**

These two terms are related but have slightly different meanings.

- Continuous Delivery: Software is automatically built, tested, and prepared for release, but production deployment may require manual approval.
- Continuous Deployment: Every change that passes the required checks can automatically be deployed to production.

For example:

```text
Developer pushes code
        |
        v
Automated tests
        |
        v
Build application
        |
        v
Deploy to staging
        |
        v
Manual approval
        |
        v
Deploy to production
```

GitHub Actions supports both approaches.

### 9.2 The architecture of GitHub Actions

There are five important concepts you need to understand.

#### A. Workflow

A workflow is an automated process defined in a YAML file.

Workflow files must be placed inside:

```text
.github/workflows/
```

For example:

```text
my-project/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── deploy.yml
│       └── tests.yml
├── src/
├── package.json
└── ...
```

You can have multiple workflows in one repository.

Each workflow can have a different responsibility.

#### B. Event

An event is something that triggers a workflow.

Examples include:

- Someone pushes code.
- Someone opens a pull request.
- Someone merges a pull request.
- Someone creates a release.
- Someone opens an issue.
- A scheduled time arrives.
- Someone manually triggers a workflow.

For example:

```yaml
on:
  push:
    branches:
      - main
```

This tells GitHub to execute the workflow when a push happens to `main`.

Another example:

```yaml
on:
  pull_request:
    branches:
      - main
```

This triggers the workflow when a pull request targets `main`.

#### C. Job

A job is a collection of steps executed together on a runner.

A workflow can contain multiple jobs.

For example:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Run tests
        run: npm test

  build:
    runs-on: ubuntu-latest
    steps:
      - name: Build application
        run: npm run build
```

By default, jobs can execute in parallel.

You can make one job depend on another using `needs`:

```yaml
jobs:
  test:
    ...

  build:
    needs: test
    ...
```

Now the build job waits for the test job to complete successfully.

#### D. Step

A step is an individual task inside a job.

A step can either:

- Execute a shell command using `run`.
- Execute a reusable action using `uses`.

For example:

```yaml
steps:
  - name: Install dependencies
    run: npm ci

  - name: Run tests
    run: npm test
```

#### E. Runner

A runner is the machine that executes your workflow jobs.

GitHub provides hosted runners with operating systems such as:

- Ubuntu Linux.
- Windows.
- macOS.

For example:

```yaml
runs-on: ubuntu-latest
```

This instructs GitHub to execute the job on an Ubuntu runner.

Each GitHub-hosted job gets a fresh runner environment.

You can also configure your own self-hosted runners on your own servers or infrastructure.

### 9.3 Understanding Actions

There is another concept worth distinguishing from workflows and steps: an Action.

An Action is a reusable unit of functionality that can be used inside a workflow.

For example, instead of writing shell commands to clone your repository or configure Node.js, you can use existing actions.

Some commonly used actions include:

| Action                      | Purpose                      |
| --------------------------- | ---------------------------- |
| `actions/checkout`          | Checks out your repository   |
| `actions/setup-node`        | Installs/configures Node.js  |
| `actions/setup-go`          | Configures Go                |
| `actions/upload-artifact`   | Uploads workflow artifacts   |
| `actions/download-artifact` | Downloads workflow artifacts |

Actions can be created by GitHub, third-party developers, or your own team.

You can discover them through the GitHub Marketplace.

---

## 10. Building your first GitHub Actions workflow

Let's implement a real CI pipeline for a React/Next.js project.

Imagine your project contains:

```text
my-next-app/
├── src/
├── public/
├── package.json
├── package-lock.json
├── tsconfig.json
├── eslint.config.mjs
└── .github/
    └── workflows/
```

You want to run the following tasks whenever someone pushes code or opens a PR targeting `main`:

- Install Node.js.
- Install dependencies.
- Run ESLint.
- Run TypeScript checks.
- Build the project.

### 10.1 Create the workflow file

Create:

```text
.github/workflows/ci.yml
```

Add:

```yaml
name: Next.js CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      # Get the source code
      - name: Checkout repository
        uses: actions/checkout@v4

      # Configure Node.js
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm

      # Install dependencies
      - name: Install dependencies
        run: npm ci

      # Run lint
      - name: Run ESLint
        run: npm run lint

      # TypeScript checks
      - name: Run TypeScript checks
        run: npx tsc --noEmit

      # Build the application
      - name: Build application
        run: npm run build
```

The action versions here are illustrative major-version references. For production workflows, consider pinning third-party actions to verified full commit SHAs.

Also ensure the scripts in your `package.json` exist. If your project uses a different linting or type-checking setup, adjust the commands accordingly.

### 10.2 Understanding the workflow

Let's examine the YAML structure.

**Workflow name:**

```yaml
name: Next.js CI
```

This is the name displayed in GitHub's Actions interface.

**Triggers:**

```yaml
on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main
```

The workflow runs when:

- Someone pushes directly to `main`.
- Someone opens or updates a pull request targeting `main`.

**Permissions:**

```yaml
permissions:
  contents: read
```

This grants the workflow read access to repository contents.

It's good practice to grant only the permissions your workflow needs.

**Runner:**

```yaml
runs-on: ubuntu-latest
```

The job executes on a GitHub-hosted Ubuntu machine.

**Checkout action:**

```yaml
- uses: actions/checkout@v4
```

The runner starts with a fresh environment. This action checks out your repository so the workflow can access its files.

**Node.js setup:**

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 24
    cache: npm
```

This configures Node.js and enables npm dependency caching.

**Dependency installation:**

```yaml
- run: npm ci
```

`npm ci` installs dependencies based on the lockfile.

It is generally preferable to `npm install` in CI environments because it performs a clean, reproducible installation and expects a compatible lockfile.

**Build:**

```yaml
- run: npm run build
```

This executes your project's build script.

If any step fails, the job normally stops and is marked as failed.

### 10.3 Pushing the workflow to GitHub

Commit your workflow:

```bash
git add .github/workflows/ci.yml

git commit -m "ci: add Next.js GitHub Actions workflow"

git push origin main
```

Go to your GitHub repository and open the **Actions** tab.

You should see the workflow execution.

You can inspect:

- Workflow runs.
- Job status.
- Individual steps.
- Execution logs.
- Failure messages.
- Execution duration.

This is extremely useful when a build works on your local machine but fails in a clean CI environment.

---

## 11. More advanced GitHub Actions concepts

Once you understand the basics, several features become particularly valuable.

### 11.1 Environment variables

You can define environment variables at the workflow, job, or step level.

Example:

```yaml
env:
  NODE_ENV: production

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Display environment
        run: echo "$NODE_ENV"
```

You can also define them in the GitHub repository settings.

These are useful for configuring applications without hardcoding environment-specific values.

### 11.2 GitHub Secrets

Suppose you want to deploy your application to a cloud server.

You might need:

- SSH private key.
- Server hostname.
- Server username.
- API token.

You should not hardcode these values in workflow files.

Instead, create repository or environment secrets.

Navigate to:

```text
Repository
  -> Settings
  -> Secrets and variables
  -> Actions
```

Create secrets such as:

```text
SERVER_HOST
SERVER_USERNAME
SSH_PRIVATE_KEY
```

Then access them inside your workflow:

```yaml
steps:
  - name: Deploy application
    env:
      SERVER_HOST: ${{ secrets.SERVER_HOST }}
      SERVER_USERNAME: ${{ secrets.SERVER_USERNAME }}
    run: |
      echo "Deploying to $SERVER_HOST"
      echo "Deploying as $SERVER_USERNAME"
```

Avoid printing secrets in logs.

Also remember that secrets have restrictions on which workflow events can access them. For example, secrets are not normally passed to workflows triggered by pull requests from forks.

### 11.3 Artifacts

An artifact is a file or collection of files produced by a workflow that you want to preserve or share between jobs.

Imagine your CI workflow builds an application.

You might want to upload the generated build output so another job can download it and deploy it.

Example:

```yaml
- name: Build
  run: npm run build

- name: Upload build output
  uses: actions/upload-artifact@v4
  with:
    name: build-output
    path: .next/
```

Another job can download it:

```yaml
- name: Download build output
  uses: actions/download-artifact@v4
  with:
    name: build-output
    path: .next/
```

Artifacts are useful for:

- Build outputs.
- Test reports.
- Screenshots.
- Logs.
- Generated documentation.
- Deployment packages.

An artifact is different from a cache: artifacts preserve workflow outputs, while caches primarily accelerate subsequent runs by reusing reusable files.

### 11.4 Dependency caching

Installing dependencies repeatedly can consume considerable time.

GitHub Actions supports caching to improve performance.

For example:

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 24
    cache: npm
```

This configures npm caching based on the dependency lockfile.

Caching is particularly useful for large JavaScript projects.

### 11.5 Conditional execution

You can execute a step only under specific conditions.

For example:

```yaml
- name: Deploy to production
  if: github.ref == 'refs/heads/main'
  run: echo "Deploying production"
```

You can also use expressions such as:

```yaml
if: success()
```

```yaml
if: failure()
```

```yaml
if: always()
```

These allow you to control how workflows behave when previous steps succeed or fail.

### 11.6 Scheduled workflows

You can schedule workflows using cron expressions.

For example:

```yaml
name: Daily Maintenance

on:
  schedule:
    - cron: "0 3 * * *"

jobs:
  maintenance:
    runs-on: ubuntu-latest

    steps:
      - name: Run maintenance
        run: echo "Running daily maintenance"
```

This executes the workflow every day at 03:00 UTC.

Note that scheduled workflows use UTC and can be delayed during periods of high GitHub Actions load.

### 11.7 Manual execution

You can allow a workflow to be started manually:

```yaml
on:
  workflow_dispatch:
```

This makes it possible to execute deployment or maintenance workflows directly from GitHub's interface.

### 11.8 Job dependencies and parallel execution

Consider a project where you want to test your application against multiple Node.js versions.

You can use a matrix:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [22, 24]

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - run: npm ci

      - run: npm test
```

GitHub creates separate executions for each Node.js version.

This is called a matrix strategy.

It is useful for testing compatibility across:

- Multiple Node.js versions.
- Different operating systems.
- Different browser versions.
- Multiple database versions.

---

## 12. A real-world CI/CD pipeline for a web application

Let's combine what we've learned.

Suppose you have a Next.js application deployed on a cloud server using Docker Compose.

You want the following behavior:

**For pull requests:**

1. Check out the code.
2. Install dependencies.
3. Run linting.
4. Run tests.
5. Build the application.

**After merging into main:**

1. Run the same checks.
2. Connect to your deployment infrastructure.
3. Deploy the new version.

A possible architecture:

```text
Developer
   |
   v
Push feature branch
   |
   v
Open Pull Request
   |
   v
GitHub Actions
   |
   +--> Install dependencies
   |
   +--> Run lint
   |
   +--> Run tests
   |
   +--> Build
   |
   v
Checks pass
   |
   v
Code review
   |
   v
Merge into main
   |
   v
Deployment workflow
   |
   v
Connect to deployment server
   |
   v
Pull latest application code
   |
   v
Build/restart Docker containers
   |
   v
Production application updated
```

For your own deployment setup, you could use SSH to connect to the server and execute a deployment script.

For example, conceptually:

```yaml
- name: Deploy to server
  env:
    SERVER_HOST: ${{ secrets.SERVER_HOST }}
    SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
  run: |
    # Configure SSH securely
    # Connect to the deployment server
    # Execute the deployment script
```

I would recommend keeping the actual deployment logic in a separate script on the server or in your repository rather than putting a large collection of shell commands directly into the workflow.

Also, be careful with deployment concurrency: you generally don't want two deployments modifying the same production environment simultaneously.

### 12.1 Important security practices

GitHub Actions workflows execute code, so they should be treated as part of your application's security boundary.

Follow these practices:

1. Never commit secrets into workflow files.
2. Use GitHub Secrets or environment secrets.
3. Give workflows the minimum required permissions.
4. Review third-party actions before using them.
5. Prefer pinning third-party actions to verified full commit SHAs.
6. Avoid executing untrusted pull-request code with privileged credentials.
7. Use protected environments and approval requirements for sensitive deployments.
8. Be especially careful with `pull_request_target`, which can execute in a privileged context.

For production applications, also consider separating CI and deployment workflows so that testing code from an external pull request cannot accidentally access production credentials.

# Part 3 - Github pages

## 13. Introduction to GitHub Pages

GitHub Pages is a hosting service provided by GitHub that allows you to publish websites directly from GitHub repositories.

It is particularly useful for hosting:

- Personal portfolios.
- Developer blogs.
- Project documentation.
- Landing pages.
- Static websites.
- Documentation generated by static site generators.
- Frontend applications that can be built into static files.

The important distinction is that GitHub Pages is primarily a **static website hosting service**.

It does not provide a general-purpose backend runtime.

### 13.1 What is a static website?

A static website consists of files that can be served directly to visitors.

For example:

```text
my-website/
├── index.html
├── about.html
├── contact.html
├── styles.css
├── script.js
└── images/
    └── logo.png
```

A web server simply returns these files when visitors request them.

There is no need to execute server-side application code to generate the HTML for every request.

This is different from a traditional dynamic application:

```text
Browser
   |
   v
Web Server
   |
   v
Backend Application
   |
   v
Database
   |
   v
Generate HTML
   |
   v
Browser
```

GitHub Pages is designed for the static-file side of this distinction.

### 13.2 Can you host React and Next.js applications?

Yes, with some important limitations.

**React applications**

A React application built using Vite can be hosted on GitHub Pages because the production build generates static HTML, CSS, and JavaScript files.

For example:

```bash
npm run build
```

Vite typically generates:

```text
dist/
├── index.html
├── assets/
│   ├── index-xxxx.js
│   └── index-xxxx.css
└── ...
```

These files can be published through GitHub Pages.

The application can still communicate with an external backend through HTTP requests.

For example:

```text
GitHub Pages
    |
    v
React application
    |
    | HTTPS requests
    v
External API
    |
    v
Node.js / Go / .NET backend
```

**Next.js applications**

Next.js also supports static export.

For example, in `next.config.ts`:

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "export",
};

export default nextConfig;
```

Then:

```bash
npm run build
```

Next.js generates an `out/` directory containing static output.

You can publish that directory using GitHub Pages.

However, static export means you cannot rely on Next.js server functionality that requires a running Next.js server.

For example, the following features are not supported as server-side features in a static export:

- Next.js API routes and Route Handlers.
- Server Actions.
- Dynamic server-side rendering at request time.
- Middleware.
- Server-side request processing.
- Default Next.js image optimization requiring the Next.js server.

You need to use compatible alternatives, external APIs, or build-time generation.

This distinction is especially important when deciding whether GitHub Pages is appropriate for a production Next.js application.

---

## 14. How GitHub Pages works

There are two main ways to publish a website.

### 14.1 Publishing from a branch

You can configure GitHub Pages to publish files from a particular branch and directory.

For example:

```text
Repository
   |
   v
main branch
   |
   v
/docs directory
   |
   v
GitHub Pages
   |
   v
Published website
```

Alternatively, you can use a dedicated branch called `gh-pages`.

For example:

```text
main
  |
  | Source code

gh-pages
  |
  | Generated static website
```

You can configure GitHub Pages to publish from the `gh-pages` branch.

This approach is straightforward for simple static websites.

### 14.2 Publishing using GitHub Actions

This is the more flexible and generally preferable approach for modern frontend projects.

Instead of manually maintaining a publishing branch, GitHub Actions can:

1. Check out your source code.
2. Install dependencies.
3. Build your application.
4. Upload the generated static files.
5. Publish them through GitHub Pages.

For example:

```text
Developer pushes code
        |
        v
GitHub Actions starts
        |
        v
Install dependencies
        |
        v
Build React application
        |
        v
Generate dist/
        |
        v
Upload deployment artifact
        |
        v
Deploy to GitHub Pages
        |
        v
Website becomes available
```

This approach is particularly useful for React, Vite, Next.js static exports, and documentation projects.

---

## 15. Deploying a Vite React application to GitHub Pages

Let's implement this practically.

Suppose you have a React application created with Vite.

### 15.1 Prepare the application

Your project might look like this:

```text
my-react-app/
├── public/
├── src/
├── index.html
├── package.json
├── package-lock.json
├── vite.config.ts
└── ...
```

First, push the project to GitHub.

For example:

```bash
git init

git add .

git commit -m "chore: initialize React application"

git branch -M main

git remote add origin https://github.com/username/my-react-app.git

git push -u origin main
```

### 15.2 Configure Vite's base path

Suppose your repository is named:

```text
my-react-app
```

Your default GitHub Pages URL will look like:

```text
https://username.github.io/my-react-app/
```

Notice that your application is hosted inside a subdirectory rather than at the root of the domain.

Vite needs to know this base path so that generated asset URLs are correct.

Update `vite.config.ts`:

```typescript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  base: "/my-react-app/",
});
```

For a repository site, the base path should generally match the repository name.

If you are deploying to a custom domain or a user/organization site, the configuration can be different.

### 15.3 Create the GitHub Actions workflow

Create:

```text
.github/workflows/deploy.yml
```

Add:

```yaml
name: Deploy React App to GitHub Pages

on:
  push:
    branches:
      - main

  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build application
        run: npm run build

      - name: Upload Pages artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./dist

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    runs-on: ubuntu-latest

    needs: build

    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

This workflow uses GitHub's Pages deployment mechanism.

As with the previous examples, check the current recommended action versions before adopting them in a production repository.

### 15.4 Understanding the workflow

There are two jobs:

```yaml
jobs:
  build: ...

  deploy: ...
```

The first job builds your application.

The second job deploys the generated files.

Notice:

```yaml
needs: build
```

This means the deployment job cannot start until the build job succeeds.

Also:

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

These permissions allow the workflow to:

- Read repository contents.
- Publish a GitHub Pages deployment.
- Obtain the identity token needed by the deployment mechanism.

The following step uploads the generated static website:

```yaml
- name: Upload Pages artifact
  uses: actions/upload-pages-artifact@v3
  with:
    path: ./dist
```

And this step publishes it:

```yaml
- name: Deploy to GitHub Pages
  uses: actions/deploy-pages@v4
```

The `dist` directory is Vite's default production output directory.

If your build tool generates another directory, change the artifact path accordingly.

### 15.5 Enable GitHub Pages

After pushing the workflow:

```bash
git add .github/workflows/deploy.yml vite.config.ts

git commit -m "ci: configure GitHub Pages deployment"

git push origin main
```

Go to:

```text
GitHub Repository
    -> Settings
    -> Pages
```

Under **Build and deployment**, select:

```text
Source: GitHub Actions
```

Your workflow should now be able to deploy the application.

Go to the Actions tab to inspect the execution.

Once deployment succeeds, your website should be available at:

```text
https://username.github.io/my-react-app/
```

Replace `username` and `my-react-app` with your actual GitHub username and repository name.

---

## 16. Deploying a Next.js static export to GitHub Pages

The same general workflow can be used for Next.js, but there are a few additional configuration details.

### 16.1 Configure static export

In `next.config.ts`:

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "export",
};

export default nextConfig;
```

If you are using a repository URL such as:

```text
https://username.github.io/my-next-app/
```

you may also need:

```typescript
const nextConfig: NextConfig = {
  output: "export",
  basePath: "/my-next-app",
};
```

If you use `next/image`, configure a compatible image loader or use unoptimized images:

```typescript
const nextConfig: NextConfig = {
  output: "export",
  basePath: "/my-next-app",
  images: {
    unoptimized: true,
  },
};
```

Adjust these settings based on whether you're using a repository site, an organization site, or a custom domain.

### 16.2 Create the deployment workflow

Create:

```text
.github/workflows/deploy.yml
```

The workflow is almost identical to the Vite example:

```yaml
name: Deploy Next.js to GitHub Pages

on:
  push:
    branches:
      - main

  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build static export
        run: npm run build

      - name: Upload Pages artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./out

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    runs-on: ubuntu-latest

    needs: build

    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

The main difference is:

```yaml
path: ./out
```

Next.js static export generates the `out` directory.

### 16.3 Important Next.js limitations

Before deploying a Next.js application to GitHub Pages, carefully inspect the application's architecture.

If your application relies on:

- Server Components that fetch data at request time.
- Dynamic routes requiring server-side resolution.
- API endpoints.
- Server Actions.
- Middleware.
- Runtime authentication logic.
- Server-side database access.

You need to reconsider the architecture.

Some routes can be generated statically at build time, but anything requiring a live Next.js server will not work as a server-side feature on GitHub Pages.

For example, a statically generated Next.js blog can work perfectly well, while a full-stack Next.js application that communicates with PostgreSQL through server-side code cannot simply be deployed to GitHub Pages.

You could still host the frontend on GitHub Pages and communicate with a separately deployed backend.

---

## 17. Custom domains and HTTPS

GitHub Pages also supports custom domains.

For example, instead of:

```text
https://username.github.io/my-website/
```

you could use:

```text
https://www.example.com/
```

The general process is:

1. Configure your custom domain in the repository's Pages settings.
2. Configure the required DNS records at your domain registrar or DNS provider.
3. Wait for DNS propagation.
4. Enable HTTPS in GitHub Pages settings when available.

GitHub supports DNS configurations such as:

- CNAME records for subdomains.
- A/AAAA records for apex domains, using GitHub's published IP addresses.

A custom domain is particularly useful for portfolios, documentation sites, and company landing pages.

---

## 18. GitHub Pages limitations and alternatives

GitHub Pages is excellent for static hosting, but it is important to understand where it fits in the larger web development ecosystem.

| Requirement                | GitHub Pages  |
| -------------------------- | ------------- |
| Static HTML/CSS/JS         | Supported     |
| React SPA                  | Supported     |
| Vite applications          | Supported     |
| Next.js static export      | Supported     |
| Static documentation       | Supported     |
| Server-side Node.js        | Not supported |
| Express API                | Not supported |
| PostgreSQL database        | Not provided  |
| Next.js SSR                | Not supported |
| Server-side authentication | Not provided  |

If you want to host a complete full-stack application, consider platforms such as:

- Vercel.
- Netlify.
- Cloudflare Pages and Workers.
- Render.
- Railway.
- Your own VPS or cloud server.

These platforms offer different combinations of static hosting, serverless functions, application runtimes, and backend hosting.

For example, a practical architecture could be:

```text
                 Frontend
                    |
                    v
             GitHub Pages
                    |
                    |
               HTTPS API
                    |
                    v
             Express / Go API
                    |
                    v
               PostgreSQL
```

This separates static frontend hosting from backend application hosting.
