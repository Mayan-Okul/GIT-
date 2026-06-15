# Git Project Documentation
**Student:** mnyapola
**Repository:** https://learn.zone01kisumu.ke/git/mnyapola/GIT

## 1. Setup and Installation
**Process:** Installed Git and configured username and email.
**Commands:**
git config --global user.name "mnyapola"
git config --global user.email "mnyapola@student.zone01kisumu.ke"
**Lesson learned:** Always configure Git before making commits so your identity is attached to every commit.

## 2. Git Commits to Commit
**Process:** Created the hello directory, added hello.sh, initialized the repo and made progressive commits.
**Challenge:** Making two separate commits for different lines required unstaging and carefully staging only specific changes.
**Solution:** Used git restore --staged to unstage and re-add only the needed lines.
**Lesson learned:** Git lets you control exactly what goes into each commit giving you a clean and meaningful history.

## 3. History
**Process:** Used various git log formats to view commit history.
**Lesson learned:** git log has powerful formatting options. The --pretty=format flag lets you customize output to show exactly what you need.

## 4. Check it Out
**Process:** Used git checkout with commit hashes to travel back to previous snapshots.
**Challenge:** Returning to latest version without using a commit hash.
**Solution:** Used git checkout main to return via branch name.
**Lesson learned:** Always return to a branch name not a hash to avoid detached HEAD state.

## 5. TAG me
**Process:** Tagged v1 on current commit and v1-beta on the previous commit.
**Challenge:** Tagging previous version without using a commit hash.
**Solution:** Used git checkout v1^ to go one commit back then tagged it as v1-beta.
**Lesson learned:** Tags are permanent markers for important versions. The ^ symbol means one commit before.

## 6. Changed Your Mind?
**Process:** Practiced reverting changes before staging, after staging and after committing.
**Challenge:** Understanding the difference between restore, restore --staged and revert.
**Solution:**
Before staging: git restore hello.sh
After staging: git restore --staged hello.sh
After committing: git revert HEAD
**Lesson learned:** Git gives full control to undo changes at any stage without losing history.

## 7. Move It
**Process:** Moved hello.sh into lib/ using git mv and created a Makefile.
**Challenge:** Understanding why to use git mv instead of regular mv.
**Solution:** git mv tells Git about the move so it tracks it as a rename not a delete and add.
**Lesson learned:** Always use git mv to move files so Git tracks history correctly.

## 8. Blobs, Trees and Commits
**Process:** Explored .git/ directory and used git cat-file to inspect objects.
**What each part does:**
objects/ - stores all files commits and trees as compressed objects
refs/    - stores pointers to commits like branches and tags
HEAD     - points to the current branch you are on
config   - stores repository settings like remote URLs
**Lesson learned:** Every file commit and directory is a Git object with a unique hash.

## 9. Branching
**Process:** Created greet branch, added greeter.sh, updated hello.sh and Makefile then compared with main.
**Challenge:** Keeping changes isolated in greet while main continued to evolve.
**Solution:** Used git diff main greet to compare branches before merging.
**Lesson learned:** Branches let you work on features in isolation without affecting main.

## 10. Conflicts, Merging and Rebasing
**Process:** Merged main into greet, created a conflict, resolved it, rebased greet on main then merged greet into main.
**Challenge:** Resolving the merge conflict in lib/hello.sh.
**Solution:** Manually edited the file to keep main branch changes then staged and committed.
Fast-Forwarding: When target branch has no new commits Git simply moves the pointer forward with no merge commit.
Merging: Preserves full history by creating a merge commit.
Rebasing: Replays commits on top of another branch creating clean linear history.
**Lesson learned:** Rebase is cleaner for linear history but merge is safer when working with others.

## 11. Local and Remote Repositories
**Process:** Cloned hello as cloned_hello, fetched changes, merged and pushed to remote.
**Challenge:** Understanding difference between fetch and pull.
**Solution:**
git fetch downloads changes but does not merge.
git pull = git fetch + git merge in one command.
**Lesson learned:** Always fetch first to review changes before merging into local branch.

## 12. Bare Repositories
**Process:** Created hello.git as bare repo, added as remote named shared, pushed and pulled changes.
**Challenge:** Understanding why bare repositories are needed.
**Solution:** A bare repo has no working directory. It is used as central repo everyone pushes to and pulls from just like GitHub works internally.
**Lesson learned:** Bare repositories are the foundation of collaborative Git workflows. You never work directly in them.
