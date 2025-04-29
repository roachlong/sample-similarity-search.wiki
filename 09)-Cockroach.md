If we're executing the demo as a stand alone lab we can install and run a single node instance of cockroach on our laptops.  For Mac you can install CRDB with ```brew install cockroachdb/tap/cockroach```.  For Windows you can download and extract the latest binary from [here](https://www.cockroachlabs.com/docs/releases), then add the location of the cockroach.exe file (i.e. C:\Users\myname\AppData\Roaming\cockroach) to your Windows Path environment variable.

Then open a new Mac Terminal or PowerShell window and execute the following command to launch your single node database.
```
cockroach start-single-node --insecure --store=/tmp/cockroach-data
```
Then open a browser to http://localhost:8080 to view the dashboard for your local cockroach instance.

[<Back](https://github.com/roachlong/sample-similarity-search/wiki/08\)-Kafka) <div align="right">[Next>](https://github.com/roachlong/sample-similarity-search/wiki/10\)-CDC-Configuration)</div>