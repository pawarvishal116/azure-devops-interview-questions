# Ram has some uncommited \changes in his local branch and now he has to empty his working directory due to some emergncy bug fix . How can ram handle such situation without losing his uncommited changes ? 

Ram can handle this situation using Git Stash.

Git stash temporarily saves uncommitted changes so that Ram can switch branches, work on an emergency bug fix, and later restore his original work without losing anything.
1. Understand the scenario
Suppose Ram is working on:

feature/ram-application

He has modified three files but hasn't committed them yet.
feature/ram-application

Modified:
  app.py
  config.py
  database.py

Uncommitted changes
Suddenly, an emergency production bug needs fixing.

Ram needs to:
1. Temporarily save his current changes.
2. Switch to the bug-fix branch.
3. Fix the production issue.
4. Commit and push the bug fix.
5. Return to his original branch.
6. Restore his previous changes.
2. Step-by-step solution using Git Stash

Step 1: Check the working directory
git status
Example:
On branch feature/ram-application

Changes not staged for commit:
  modified: app.py
  modified: config.py

Untracked files:
  new_file.py
Step 2: Stash the changes
git stash push -u -m "WIP: Ram application development"

What does this command do?
- git stash: Temporarily saves changes.
- push: Creates a new stash entry.
- -u: Includes untracked files.
- -m: Adds a descriptive message.
Changes safely stashed
Now check:
git status
The working directory should be clean.

Step 3: Switch to the emergency bug-fix branch
git checkout develop

git pull origin develop

git checkout -b hotfix/production-bug
Ram can now work on the emergency fix without disturbing his original development work.
Step 4: Fix and commit the emergency bug
After fixing the issue:
git add .

git commit -m "Fix critical production bug"

git push origin hotfix/production-bug
Now Ram can create a Pull Request in Azure DevOps:
hotfix/production-bug → release
After review and approval, the fix can be deployed.
Step 5: Return to his original branch
git checkout feature/ram-application
Step 6: Restore the previously stashed changes
There are two important commands.

Option A: Apply stash
git stash apply
Restores the changes but keeps the stash entry.

Option B: Pop stash
git stash pop
Restores the changes and removes that stash entry if successfully applied.

I recommend git stash apply initially because it gives Ram an additional safety net.
Step 7: Verify the changes
git status
Ram should see his previous modified and untracked files again.

Once everything is verified, he can remove the stash:
git stash drop
3. Useful Git stash commands
Command	Purpose
git stash	Save tracked changes
git stash -u	Save tracked and untracked changes
git stash list	List saved stashes
git stash show -p	View changes inside stash
git stash apply	Restore without deleting stash
git stash pop	Restore and remove stash
git stash drop	Delete a particular stash
git stash clear	Delete all stash entries
4. Understand the complete workflow
1. Working on feature branch
   Uncommitted changes
2. Save changes
   
   git stash push -u
3. Switch to hotfix branch
   
   git checkout -b hotfix/production-bug
4. Fix and commit production bug
   
   git commit -m "Fix production bug"
5. Push and raise Azure DevOps PR
   
   git push origin hotfix/production-bug
6. Return to feature branch
   
   git checkout feature/ram-application
7. Restore original work
   
   git stash apply
   Original changes restored
5. Important interview question: What if there are conflicts?
Suppose Ram stashed his changes to app.py, but the emergency bug fix also modified app.py.

When he runs:
git stash apply
Git might report a merge conflict.

Ram must:
1. Open the conflicting file.
2. Resolve the conflict manually.
3. Stage the resolved file.
git add app.py
4. Verify the result.
git status
Remember: Git stash is local. It is not automatically uploaded to Azure DevOps.
6. Bonus: What if Ram has already staged some files?
For example:
git add app.py
And then he modifies config.py without staging it.

He can still save everything:
git stash push -u -m "Emergency backup"
Git stash handles both staged and unstaged changes.

My recommendation: Whenever Ram needs to temporarily leave his current work for an emergency fix, use git stash push -u. It is one of the most useful commands in day-to-day Git and DevOps work.
