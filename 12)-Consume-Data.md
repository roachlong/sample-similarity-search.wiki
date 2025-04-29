We'll start the consumer for our property-updates topic before we start loading data.  Our listener will recieve the raw property data, pre-process and clean the data, vectorize the input, and store the vectorized data in our CRDB property vectors table.  This will enable us to build a client facing application that can provide real estate comparables based on similarity searches.

Open a separate system terminal so we can run the property listener independently, don't forget to also load the virtual environment.  First we need to store the connection string to our vector database as an environment variable.  Then spin up the consumer app and let it run while we load the property data.
```
conda activate tf-macos
export DATABASE_URL="postgresql://root@localhost:26257/defaultdb?sslmode=disable"
python property_listener.py
```

[<Back](https://github.com/roachlong/sample-similarity-search/wiki/11\)-Schema-Objects) <div align="right">[Next>](https://github.com/roachlong/sample-similarity-search/wiki/13\)-Load-Data)</div>