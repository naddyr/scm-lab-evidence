Q1. Why is a commit history useful when maintaining software? Give one concrete maintenance situation and refer to your own commits.

A commit history is useful because it records the changes made to a project and allows developers to track its progress. For example, if a problem occurs after modifying a file, developers can check the commit history to identify which change may have caused it. In my repository, I can refer to the Add feature update to README commit to identify when I added a new change to the README file. This makes it easier to understand previous changes and maintain the software.

Q2. Explain the difference between Git and GitHub, using your two repositories as examples.

Git is a version control system that runs on my computer and helps track changes made to files. GitHub is an online platform that hosts Git repositories and allows developers to share and collaborate on projects. In my exercise, I used Git locally to create commits and branches in the scm-lab-evidence repository before pushing the changes to GitHub. I also used GitHub for the GitHub Skills exercise, where I created a branch and submitted a pull request.

Q3. What risk does using a branch and pull request reduce?

Using a branch and pull request reduces the risk of introducing errors directly into the main branch. Changes can be reviewed and checked before they are merged into the main branch. This helps prevent unfinished or incorrect changes from affecting the main project.

Q4. State which of your commands changed only your computer and which changed GitHub.

Commands such as git init, git add, git commit, git branch, git merge and git restore changed files or Git history only on my computer. Commands such as git push uploaded my commits to GitHub, while git pull downloaded changes from GitHub to my computer. The git clone command copied the online repository to my computer.


Concept	Meaning


Repository	A project folder together with its complete history.

Working tree	The files you see and edit.

Staging area	Changes selected for the next commit.

Commit	        A saved snapshot of changes.

Branch         	A separate line of development.

Merge	        Combining changes from different branches.

Remote     	A copy of a repository hosted elsewhere, such as GitHub.

Push	        Uploading commits to a remote repository.

Pull         	Downloading and integrating changes from a remote repository.

Clone	        Copying a remote repository to your computer.

