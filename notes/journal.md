Step By Step How to Build QuestFinder(Lite)

1. Make a public repository on GitHub
2. Clone the repository to your git bash
3. Make a virtual environment for your project
In your git bash:
(python -m venv .venv) creates a private copy of Python for this project, in a hidden .venv folder.
(source .venv/Scripts/activate) makes python mean this project's Python. Your prompt should now start with (.venv).
(python -m pip install flask) uses python -m pip, not plain pip, so you're sure pip installs into the Python you just activated.
