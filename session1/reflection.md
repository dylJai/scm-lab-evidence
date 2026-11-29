# Session 1 Reflection

Method: I used the Git command line for all Git operations in scm-lab-evidence.

## Q1. Why is a commit history useful when maintaining software?
A commit history is a record of every change, showing what was changed, when, and why. For example, if a bug appeared in my README, I could run git log --oneline and see that the change came in the commit "Add student name to README", then use git diff to see exactly which line changed. If that commit caused the problem, I could revert it without touching "Add .gitignore" or "Add Session 1 notes". Clear commit messages also work as documentation that helps teammates understand the reason behind each change.

## Q2. Git vs GitHub
Git is the version control program on my computer, and I used it to create commits and branches in scm-lab-evidence without any internet connection. GitHub is the online service that hosts Git repositories and adds collaboration features such as pull requests. My exercise repository, skills-introduction-to-github, was created and lives on GitHub, where I used a pull request in the browser. My scm-lab-evidence repository started on my computer with git init, and became a GitHub repository only after I connected it and pushed.

## Q3. Why use a branch and pull request instead of changing main directly?
Working on a separate branch keeps unfinished or broken changes away from the stable main branch. In the exercise, I made my change on the branch my-first-branch and opened pull request #2, which gave a checkpoint to review the change before it was merged. This lowers the risk of broken or unreviewed code reaching main, especially when several people work on the same project.

## Q4. Which commands changed only your computer, and which changed GitHub?
The commands git init, git add, git commit, git switch, git merge, git restore and git diff only worked on my own computer. The command git push uploaded my commits to GitHub and so changed it, and in the exercise, creating the repository, opening the pull request and merging it in the browser also changed GitHub. The commands git clone and git pull only copied data from GitHub down to my computer, so they did not change GitHub.

## Concept table
| Term | Definition |
|---|---|
| Repository | A project folder together with its full history of changes. |
| Working tree | The files I can see and edit in my project folder. |
| Staging area | The list of changes I have chosen to include in the next commit. |
| Commit | A saved snapshot of the staged changes, with a message, author and date. |
| Branch | A movable pointer to a line of commits, used for parallel work. |
| Merge | Combining the work of two branches into one. |
| Remote | A copy of the repository on another server, such as origin on GitHub. |
| Push / Pull / Clone | Push uploads my commits to the remote, pull downloads and integrates new commits, and clone copies a remote repository for the first time. |