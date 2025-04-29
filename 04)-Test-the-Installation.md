Start a python session in your terminal with ```python``` and execute the following:
```
import tensorflow as tf
print(tf.__version__)
print("Num GPUs Available:", len(tf.config.list_physical_devices("GPU")))
quit()
```
**Note**: Above should something similar to the following:
```
>>> print(tf.__version__)
2.16.2
>>> print("Num GPUs Available:", len(tf.config.list_physical_devices("GPU")))
Num GPUs Available: 1
```

[<Back](https://github.com/roachlong/sample-similarity-search/wiki/03\)-Anaconda) <div align="right">[Next>](https://github.com/roachlong/sample-similarity-search/wiki/05\)-Register-Your-Kernel)</div>