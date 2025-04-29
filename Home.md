Welcome to the sample-similarity-search wiki! The following pages provide information on how to setup and execute a front-to-back AI solution supported by CockroachDB and running on a single laptop.

1) [Clone the Repository](https://github.com/roachlong/sample-similarity-search/wiki/01\)-Clone-the-Repository): we'll start by downloading the source files that have all the code you'll need to run the simulation
2) [Visual Studio Code](https://github.com/roachlong/sample-similarity-search/wiki/02\)-Visual-Studio-Code): install a popular IDE that we can use to run and debug the Python code, Jupyter Notebooks, or any other asset you may need
3) [Anaconda](https://github.com/roachlong/sample-similarity-search/wiki/03\)-Anaconda): a popular open-source distribution of the Python and R programming languages, specifically designed for data science, machine learning, and scientific computing
4) [Test the Installation](https://github.com/roachlong/sample-similarity-search/wiki/04\)-Test-the-Installation): confirm that your virtual environment has the libraries needed to build the code
5) [Register Your Kernel](https://github.com/roachlong/sample-similarity-search/wiki/05\)-Register-Your-Kernel): so that you can use your virtual environment with VS Code
6) [Source Data](https://github.com/roachlong/sample-similarity-search/wiki/06\)-Source-Data): and then we'll use a script to download sample data from a reliable website
7) [Docker](https://github.com/roachlong/sample-similarity-search/wiki/07\)-Docker): we'll need docker to host the sink for our local CDC
8) [Kafka](https://github.com/roachlong/sample-similarity-search/wiki/08\)-Kafka): and we'll use kafka as our IPC to channel messages from CDC to our listener app
9) [Cockroach](https://github.com/roachlong/sample-similarity-search/wiki/09\)-Cockroach): then install and stand-up a single-node instance for our database
10) [CDC Configuration](https://github.com/roachlong/sample-similarity-search/wiki/10\)-CDC-Configuration): and prepare our database for change data capture
11) [Schema Objects](https://github.com/roachlong/sample-similarity-search/wiki/11\)-Schema-Objects): setup the tables for our operational and vector data
12) [Consume Data](https://github.com/roachlong/sample-similarity-search/wiki/12\)-Consume-Data): and start-up a service to listen for and vectorize operational data coming from our CDC changefeed
13) [Load Data](https://github.com/roachlong/sample-similarity-search/wiki/13\)-Load-Data): then start loading the data from our source files into our operational data table
14) [Model Training](https://github.com/roachlong/sample-similarity-search/wiki/14\)-Model-Training): after storing vector data we can execute processes that use our vectors for training an AI regression model
15) [Search Data](https://github.com/roachlong/sample-similarity-search/wiki/15\)-Search-Data): and finally we can launch a client app to run similarity searches and use the resultant vectors to generate predictions from our models
