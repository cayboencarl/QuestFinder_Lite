# Step By Step How to Build QuestFinder (Lite)

1. Make a public repository on GitHub
2. Clone the repository to your computer using Git Bash
3. Make a virtual environment for your project. In Git Bash:
   - `python -m venv .venv`: creates a private copy of Python for this project, in a hidden `.venv` folder.
   - `source .venv/Scripts/activate`: makes `python` mean this project's Python. The prompt should start with `(.venv)`.
   - `python -m pip install flask`: uses `python -m pip`, not plain `pip`, so pip installs into the Python you just activated.
   - `pip freeze > requirements.txt` : saves the exact packages and versions installed, so anyone can rebuild the same environment later or so it works with other's terminal. 

4. git commands 
    - `git status` : checks the status of your repo and the changes made
    - `git add -A` : stages the changes for commit
    - `git commit -m " "` : commits the changes made or the added changes in git add -A
    - `git push -u origin main` : push the changes to remote repo(github)
    - `git log --oneline` : prints the commit history
    - `git show --stat HEAD` : see what is inside the latest commit 
    - `git check-ignore -v file` : to know why is it being ignored 
    - `git rm --cached file` : stops the tracking but keeps the file
    - `git commit --amend` : Edit or fix the last commit 
    - `git branch -vv` : see upstreams and ahead/behind
    - `git remote -v` : see where origin points 