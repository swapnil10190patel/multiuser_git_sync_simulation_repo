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


Part C – User 2 (Weekly Developer)

Because this user works for longer before merging, staying in sync is especially important.


| Step | Git Command                                             | Purpose                                       | Expected Result           | Optional Recommendation                                                                            |
| ---- | ------------------------------------------------------- | --------------------------------------------- | ------------------------- | -------------------------------------------------------------------------------------------------- |
| 1    | `git checkout main`                                     | Start from the stable branch.                 | On local `main`.          | Do this at the start of each work session.                                                         |
| 2    | `git pull --ff-only origin main`                        | Download User A's latest changes.             | Up-to-date `main`.        | Avoid starting from stale code.                                                                    |
| 3    | `git checkout -b feat/B-reporting`                      | Create an isolated branch.                    | New feature branch.       | One feature per branch.                                                                            |
| 4    | Develop throughout the week                             | Implement the feature.                        | Local changes accumulate. | Commit small logical units.                                                                        |
| 5    | `git add .` + `git commit -m "Add feature B"`                              | Save progress locally.                        | Commits recorded.         | Commit frequently.                                                                                 |
| 6    | `git push -u origin feat/B-reporting`                   | Back up work to GitHub.                       | Remote branch updated.    | Push daily even if the feature isn't finished.                                                     |
| 7    | Before creating the PR: `git fetch origin`              | Check for updates from User A.                | Remote refs refreshed.    | Always fetch before final integration.                                                             |
| 8    | `git rebase origin/main` *(or `git merge origin/main`)* | Incorporate the latest `main`.                | Branch updated.           | Use merge if you're not comfortable with rebase.                                                   |
| 9    | Resolve conflicts *(if any)*                            | Combine both users' work.                     | Rebase/merge succeeds.    | Test carefully after conflict resolution.                                                          |
| 10   | Run tests                                               | Confirm everything still works.               | Tests pass.               | Include integration tests if available.                                                            |
| 11   | If rebased, `git push --force-with-lease`               | Update the rewritten branch on GitHub safely. | Remote branch updated.    | Never use plain `--force`. If you used merge instead of rebase, a normal `git push` is sufficient. |
| 12   | Open Pull Request                                       | Request review.                               | PR created.               | Mention significant design decisions.                                                              |
| 13   | Address feedback                                        | Update the same branch.                       | PR refreshed.             | Rebase again if `main` changed significantly.                                                      |
| 14   | Merge PR                                                | Integrate into `main`.                        | Feature completed.        | Squash merge keeps history concise.                                                                |
| 15   | Delete feature branch                                   | Clean up after merge.                         | Branch removed.           | Delete both remote and local copies.                                                               |


## Workflow Diagram

![Overall Git Collaboration Workflow](overall_git_collaboration_workflow.png)

Git Merge Conflict Detected

You are currently resolving a merge conflict in **main.py** between your current branch (`feat/8-reporting`) and the target branch (`main`).

Your Options to Resolve

You can use the shortcut links at the top of the file editor to choose one of three paths:

- **Accept current change**: Keeps the geometry functions (`calculate_area`, `calculate_volume`, etc.) from your branch and discards the new finance functions.
- **Accept incoming change**: Keeps the financial calculation functions (`calculate_total`, `calculate_total2`, etc.) from the `main` branch and discards your geometry changes.
- **Accept both changes**: Combines both sets of functions into the file sequentially, which is likely what you want if both features are required.




👨‍💻 Author
Senior Lead Data Scientist | AI Systems Architect

Experienced in building production-grade agentic AI systems, LLM orchestration, and enterprise cloud deployments.

⭐ If You Find This Useful
Give it a star ⭐ and feel free to connect!

Questions or collaboration? I'm always open to discussing AI system architecture and best practices.