## Clone the Repository
First install [git](https://git-scm.com) if you don't already have it.  Instructions for Mac, Windows or Linux can be found [here](https://www.atlassian.com/git/tutorials/install-git).  Then open a Mac Terminal or Windows PowerShell in your workspace folder (or wherever you keep your local repositories) and execute the following command.
```
git clone https://github.com/roachlong/sample-similarity-search.git
cd sample-similarity-search
git status
```

## Python
On Mac we can install Python with ```brew install python``` and on Windows you can follow the instructions [here](https://www.geeksforgeeks.org/how-to-install-python-on-windows) to download and run the installer.

Then we need to make sure the following packages are installed, which you may want to run in a python virtual environment.
```
python3 -m venv venv
venv/bin/pip3 install faker
venv/bin/pip3 install numpy
venv/bin/pip3 install psycopg
```