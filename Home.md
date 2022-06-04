Welcome to the Git-commands-notes wiki!

**git init** - Initialize a GIT repository on your local machine

**git status** - Show the working tree status

**git add <name_of_file>** - To add a new file or a modified file in working area to staging area

**git commit -m "Some message"**  -  To commit all changes that are present in the staging area

**git log --name-only** - Displays status of commits in the currently active branch with name of the file that was modified

**git checkout -- <path_to_file>**  -  To discard changes made to the file in the working area

**git reset HEAD <path_to_file>**  -  To unstage a file from a staging area. This will not roll back changes made to the file
                                  in the working area
								   
**git branch** - To display all branches in the repository

**git branch <name_of_branch>** - To create a new branch

**git branch -d <name_of_branch>** - To delete a branch

**git checkout <name_of_branch>**  -  To switch to the specified branch

**git checkout <previous commit ID>**  -  To restore to an older version of the repo, you
                                      can use this command
                                      To revert back to the latest commit, you use the command 
									  "git checkout <name_of_branch>						


**git reset --soft HEAD~1**  -  Let's say that you made changes to the file in the working
                            directory, added the file to staging area and then commited it
                            You now have total of 3 commits in git log
                            However, this commit was a mistake and you want to uncommit this 3rd change. You would use this command to go back 1 commit. Now, in the git log, you will only have the first two commits. However, the changes made to the file will still be there in staging area and working area. Only the HEAD is updated, no changes are made to the staging area and working area


**git reset --hard HEAD~1**  -  With this command, you not only move the HEAD to the previous commit, you
                            also remove the changes in the staging area and from the working directory


**git reset --mixed HEAD~1** -  Not only is the HEAD moved to the mentioned commit, the staging 
                             area is also moved to the same state. However, the changes made to the files in working area are retained 							


**git revert**  -   Both reset and revrt are used to undo previous commits. However, git reset changes the history of commits
                and this may cause inconvenience to other developers working in a larger project.
	        Git revert helps to undo the commits but does not change commit history, instead it creates new commits
		Eg. git revert HEAD~2



Important links for understanding git concepts - 

https://www.freecodecamp.org/news/save-the-day-with-git-reset/