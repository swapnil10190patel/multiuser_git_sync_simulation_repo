# multiuser_git_sync_simulation_repo


Part A – One-Time Initial Setup (Both Laptops)

This is done once only.



| Step                               | Command                                                                                 | Purpose                                            | Expected Result               | Optional Recommendation                                         |
| ---------------------------------- | --------------------------------------------------------------------------------------- | -------------------------------------------------- | ----------------------------- | --------------------------------------------------------------- |
| Clone repository                   | `git clone https://github.com/swapnil10190patel/multiuser_git_sync_simulation_repo.git` | Download the repository to the laptop.             | Local repository created.     | Clone into `C:\GitProjects\multiuser_git_sync_simulation_repo`. |
| Configure username                 | `git config --local user.name "User A"`                                                 | Record who made each commit.                       | Commits show correct author.  | Keep local config instead of global.                            |
| Configure email                    | `git config --local user.email "usera@example.com"`                                     | Associate commits with the correct GitHub account. | Commits are linked to GitHub. | Use the same email as GitHub.                                   |
| Verify remote                      | `git remote -v`                                                                         | Ensure pushes go to the correct repository.        | Origin URL displayed.         | Verify before first push.                                       |
| Configure GitHub branch protection | GitHub Settings                                                                         | Prevent accidental changes to `main`.              | Protected branch.             | Require PR approval and disable force pushes.                   |

Part B – User 1 (Daily Developer)

This user integrates work every day.

| Step | Git Command                                             | Purpose                                                             | Expected Result              | Optional Recommendation                                      |
| ---- | ------------------------------------------------------- | ------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------ |
| 1    | `git checkout main`                                     | Switch to the stable branch.                                        | On latest local main.        | Use `git switch main` if using modern Git.                   |
| 2    | `git pull --ff-only origin main`                        | Download latest work from GitHub without unnecessary merge commits. | Local main is current.       | Safer than a regular `git pull`.                             |
| 3    | `git checkout -b feat/A-login`                          | Create an isolated feature branch.                                  | New branch created.          | Use descriptive branch names.                                |
| 4    | Edit code                                               | Implement the feature.                                              | Files modified.              | Commit every logical change.                                 |
| 5    | `git add .`                                             | Stage changes.                                                      | Files ready to commit.       | Stage specific files instead of `.` when possible.           |
| 6    | `git commit -m "Add login validation"`                  | Save work locally.                                                  | New commit created.          | Write meaningful commit messages.                            |
| 7    | `git fetch origin`                                      | Check whether someone updated the remote repository.                | Remote references updated.   | Better than pulling immediately.                             |
| 8    | `git rebase origin/main` *(or `git merge origin/main`)* | Bring your branch up to date before opening a PR.                   | Branch contains latest work. | Merge is simpler for beginners; rebase keeps history linear. |
| 9    | Resolve conflicts *(if prompted)*                       | Integrate both developers' changes.                                 | Rebase/merge completes.      | Resolve conflicts promptly while context is fresh.           |
| 10   | Run tests                                               | Verify nothing broke.                                               | Tests pass.                  | Run linting and unit tests.                                  |
| 11   | `git push -u origin feat/A-login`                       | Upload the feature branch.                                          | Branch available on GitHub.  | First push uses `-u`; later pushes can use `git push`.       |
| 12   | Open Pull Request                                       | Request review and validation.                                      | PR created.                  | Include screenshots or notes if relevant.                    |
| 13   | Address review feedback                                 | Incorporate requested changes.                                      | PR updated.                  | Push to the same branch.                                     |
| 14   | Merge PR                                                | Integrate feature into `main`.                                      | `main` updated.              | Prefer Squash Merge for a clean history.                     |
| 15   | Delete feature branch                                   | Remove completed work branch.                                       | Repository stays tidy.       | Delete both local and remote branch.                         |
