A separate process will be used to train a deep learning regression model that can precdict the sale price of residential properties based on our vectorized input.  We store the inputs in a pickle file and train the model ourside of our pipeline in order to avoid long delays in processing.

Open a separate system terminal so we can run the property trainer independently, don't forget to also load the virtual environment.  Make sure the folders where we will store processed files, models and scalers exist.  Then spin up the model trainer app and let it run while we load and pre-process the property data.
```
conda activate tf-macos
mkdir -p data/archived data/processed data/models data/scaler
python property_trainer.py
```

<div align="justify">
<span>[<Back](https://github.com/roachlong/sample-similarity-search/wiki/13\)-Load-Data)</span>
<span>[Next>](https://github.com/roachlong/sample-similarity-search/wiki/15\)-Search-Data)</span>
</div>