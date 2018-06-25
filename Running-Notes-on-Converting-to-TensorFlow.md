- Will really need to be aware of passing session object in functions....
- aren't alpha and lam in the selu file supposed to be dependent on the data? the values are for only if we have standardized data... is that always true? is that what the alphadropoutlayer guarantees?


- this is the most basic example of creating a custom estimator. https://github.com/tensorflow/models/blob/master/samples/core/get_started/custom_estimator.py and explained here https://www.tensorflow.org/get_started/custom_estimators 

- how does and will debugging proceed?

- avoid adding things to the computational graph unnecessarily https://www.kdnuggets.com/2017/05/how-not-program-tensorflow-graph.html 

- hm change the print statements to log statements while you're at it?

- can use deprication



- how to do the ensemble: https://github.com/Hvass-Labs/TensorFlow-Tutorials/blob/master/05_Ensemble_Learning.ipynb 

- you can do better memory management by reading from csv using their input_fn https://developers.googleblog.com/2017/09/introducing-tensorflow-datasets.html

-much more sophisticated estimator example: https://gist.github.com/peterroelants/9956ec93a07ca4e9ba5bc415b014bcca

- how to use the damn datasets https://www.tensorflow.org/get_started/datasets_quickstart 


- use this to save best checkpoints https://github.com/vonclites/checkmate and/or use the global step https://stackoverflow.com/questions/50178866/save-checkpoint-with-tensorflow 

- nope how about here https://www.tensorflow.org/api_docs/python/tf/train/CheckpointSaverListener 
