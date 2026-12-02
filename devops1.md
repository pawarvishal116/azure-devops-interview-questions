# We have 50 commits in develop branch and we want to push 5 commits into release branch (which will be deployed in production ) . How we can achieve this ?


Step 1: Switch to develop branch
git checkout develop
git pull origin develop

Step 2: Identify the 5 commits
git log --oneline develop

Example output:
a123456  Fix payment API 						---- latest commit 
b234567  Update database configuration
c345678  Fix pipeline issue
d456789  Add new validation
e567890  Update logging
f678901  Update UI								---- oldest commit

Suppose you want these 5 commits:
a123456
b234567
c345678
d456789
e567890

Step 3: Switch to release branch
git checkout release
git pull origin release

Step 4: Cherry-pick the 5 commits
git cherry-pick e567890 d456789 c345678 b234567 a123456      -> first commit older commit


Git will apply these five commits to your release branch.

Important: Apply commits in chronological order (oldest first), especially if they depend on each other.


Step 5: Resolve conflicts (if any)

If Git reports conflicts:
git status


Open the conflicting files and resolve the conflicts.

Then:
git add .
git cherry-pick --continue


If you want to cancel the entire cherry-pick operation:
git cherry-pick --abort


Step 6: Verify the changes
git log --oneline -5


One important suggestion: Don't cherry-pick directly into release. Always create a temporary branch from release, cherry-pick your commits there, and raise a PR. This keeps production protected by your Azure DevOps branch policies.
