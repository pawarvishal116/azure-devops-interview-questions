# Ram has developed application and while developing he made 100 commits , 
now he wants to push all his commits into remote develop branch as a single commit . How he can achieve that ? 

--->
Ram can achieve this using Git Squash.

Step 1: Make sure Ram is on develop
git checkout develop
git status


Step 2: Fetch the latest remote changes
git fetch origin

Step 3: Start interactive rebase
git rebase -i HEAD~100


Git will open an editor displaying 100 commits.
Example:
pick a123456 Commit 100
pick b234567 Commit 99
pick c345678 Commit 98
pick d456789 Commit 97
...
pick e567890 Commit 1

Step 4: Change pick to squash
Keep the first line as pick and change all remaining 99 lines to squash (or s).
pick a123456 Commit 100
squash b234567 Commit 99
squash c345678 Commit 98
squash d456789 Commit 97
...
squash e567890 Commit 1


Save and close the editor.


Step 5: Enter the final commit message
Git will open another editor.

You can provide one meaningful commit message:
Developed application with all required features

- Added application functionality
- Updated configuration
- Fixed bugs
- Added validations


Step 6: Verify the result
git log --oneline -5


Ram should now see one consolidated commit representing his 100 commits (in addition to earlier history).


Method 2: Squash using Git reset
There is another simpler approach if Ram wants to combine all 100 commits into one.
git checkout develop

git reset --soft HEAD~100

git commit -m "Developed application - initial implementation"

git push origin develop

####################################  implement in azure devops 

2. Step-by-step Azure DevOps implementation
Step 1: Push Ram's feature branch
Ram should push his local branch to Azure DevOps.

git checkout feature/ram-application

git push origin feature/ram-application


His 100 commits will be available in the remote feature branch.
Step 2: Create a Pull Request
Go to Azure DevOps:
1. Open your project.
2. Navigate to Repos → Pull Requests.
3. Click New Pull Request.

Select the following:

SOURCE BRANCH
feature/ram-application

TARGET BRANCH
develop



4. Enter the PR title and description.
5. Add reviewers.
6. Create the PR.

Step 3: Complete the Pull Request using Squash
Once the PR is approved:
1. Open the PR.
2. Click the dropdown arrow beside Complete.
3. Select Complete.
4. Find the Merge type option.
You will see options similar to these:

Select:
Select this
Squash commit

5. Customize the commit message if required.
6. Click Complete merge.
Azure DevOps will combine all 100 source commits into one new commit on develop. 
Microsoft Learn+1

3. Verify the result
Navigate to:

Repos → Commits → Select develop

You should see one consolidated commit representing Ram's application changes.

You can also verify using:
git fetch origin

git log origin/develop --oneline -10


4. Difference between merge strategies in Azure DevOps

Azure DevOps provides four main merge strategies:

Merge strategy						Result
Merge (no fast-forward)			Preserves all 100 commits
Squash commit						One commit
Rebase and fast-forward			Preserves individual commits with linear history
Semi-linear merge				Preserves commits with a merge commit
