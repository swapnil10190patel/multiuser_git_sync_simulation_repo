# multiuser_git_sync_simulation_repo


Part 1 – One-Time Initial Setup (Both Laptops)

This is done once only.



| Step                               | Command                                                                                 | Purpose                                            | Expected Result               | Optional Recommendation                                         |
| ---------------------------------- | --------------------------------------------------------------------------------------- | -------------------------------------------------- | ----------------------------- | --------------------------------------------------------------- |
| Clone repository                   | `git clone https://github.com/swapnil10190patel/multiuser_git_sync_simulation_repo.git` | Download the repository to the laptop.             | Local repository created.     | Clone into `C:\GitProjects\multiuser_git_sync_simulation_repo`. |
| Configure username                 | `git config --local user.name "User A"`                                                 | Record who made each commit.                       | Commits show correct author.  | Keep local config instead of global.                            |
| Configure email                    | `git config --local user.email "usera@example.com"`                                     | Associate commits with the correct GitHub account. | Commits are linked to GitHub. | Use the same email as GitHub.                                   |
| Verify remote                      | `git remote -v`                                                                         | Ensure pushes go to the correct repository.        | Origin URL displayed.         | Verify before first push.                                       |
| Configure GitHub branch protection | GitHub Settings                                                                         | Prevent accidental changes to `main`.              | Protected branch.             | Require PR approval and disable force pushes.                   |
