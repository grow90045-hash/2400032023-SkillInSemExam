# 2400032023-SkillInSemExam
SkillInSemExam-1
Initialize a Git repository
git init


This initializes a new Git repository in your project folder.

2. Add files to staging
git add .


. adds all files in the project to the staging area, preparing them for commit.

3. Commit changes with a message
git commit -m "Initial commit of student portal project"


This commits the staged files with a descriptive message.

4. Create a branch feature-login
git branch feature-login


Creates a new branch called feature-login.

git checkout feature-login


Switches to the feature-login branch.

(Or in one command: git checkout -b feature-login)

5. Make a small change in app.js and commit
# Edit app.js using your editor
git add app.js
git commit -m "Add login functionality skeleton in app.js"


Stages and commits the changes made in app.js.

6. Switch back to main
git checkout main


Returns to the main branch.

7. Change style.css and commit
# Edit style.css
git add style.css
git commit -m "Update styles for student portal"


Stages and commits the style changes.

8. Merge feature-login into main
git merge feature-login


Merges the changes from feature-login into main.
If there’s a conflict, Git will notify you.

9. Handle merge conflicts

Open the conflicted files, e.g., app.js.

Look for conflict markers:

<<<<<<< HEAD
// main branch code
=======
 // feature-login code
>>>>>>> feature-login


Edit to keep the correct code, then:

git add app.js
git commit -m "Resolve merge conflict between main and feature-login"

10. Use git diff to view changes
git diff


Shows unstaged changes between working directory and last commit.

git diff --staged


Shows changes staged for the next commit.

11. Undo changes using git reset and git checkout

Undo staged changes (keep file changes):

git reset HEAD <file>


Undo all changes in working directory (discard changes):

git checkout -- <file>


Undo last commit but keep changes staged:

git reset --soft HEAD~1

12. Tag the latest commit as v1.0
git tag v1.0


Creates a lightweight tag for the latest commit.
To push tags to remote:

git push origin v1.0
