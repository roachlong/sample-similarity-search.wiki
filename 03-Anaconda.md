Ensure you have Conda installed: ```conda --version```

If not, you can submit a request to download Anaconda from [here](https://www.anaconda.com/download).  You'll receive an email with the download link where you can select the installation package for your operating system.

Then open a terminal (inside VS Code or your system terminal) to create a virtual environment:
```
conda env create -f environment.yml
conda activate tf-macos
```
**Note**: comment out the following lines in the environment.yml file if you're not on a GPU enabled device such as Apple Silicon
```
  - pip:
      - tensorflow-macos
      - tensorflow-metal
```

[<Back](https://github.com/roachlong/sample-similarity-search/wiki/02\)-Visual-Studio_Code) <div align="right">[Next>](https://github.com/roachlong/sample-similarity-search/wiki/04\)-Test-the-Installation)</div>