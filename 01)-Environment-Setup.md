## Clone the Repository
First install [git](https://git-scm.com) if you don't already have it.  Instructions for Mac, Windows or Linux can be found [here](https://www.atlassian.com/git/tutorials/install-git).  Then open a Mac Terminal or Windows PowerShell in your workspace folder (or wherever you keep your local repositories) and execute the following command.
```
git clone https://github.com/roachlong/sample-similarity-search.git
cd sample-similarity-search
git status
```

## Anaconda
Start by submitting a request to download Anaconda from [here](https://www.anaconda.com/download).  You'll receive an email with the download link to select the installation package for your operating system.

Then we need to make sure the following packages are installed, which you may want to run in a conda virtual environment.
```
conda create -n ai_env
conda activate ai_env
conda install tensorflow
conda install notebook
conda install pip
pip install pandas
pip install matplotlib
pip install seaborn
pip install scikit-learn
conda install -c conda-forge ipywidgets
conda install -c conda-forge jupyter_contrib_nbextensions
```

## Jupyter Notebook
To launch Jupyter with AI packages check that you're in your virtual environment and start notebook.
```
conda activate ai_env
python -m notebook
```