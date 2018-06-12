- Will really need to be aware of passing session object in functions....
- aren't alpha and lam in the selu file supposed to be dependent on the data? the values are for only if we have standardized data... is that always true? is that what the alphadropoutlayer guarantees?


- this is the most basic example of creating a custom estimator. https://github.com/tensorflow/models/blob/master/samples/core/get_started/custom_estimator.py and explained here https://www.tensorflow.org/get_started/custom_estimators 

- how does and will debugging proceed?

- avoid adding things to the computational graph unnecessarily https://www.kdnuggets.com/2017/05/how-not-program-tensorflow-graph.html 

- hm change the print statements to log statements while you're at it?

- can use deprication

- how to do the ensemble: https://github.com/Hvass-Labs/TensorFlow-Tutorials/blob/master/05_Ensemble_Learning.ipynb 





Switch to tf.estimator.train_and_evaluate. Some differences:

Most of the constructor arguments, like train_input_fn, eval_input_fn, should be wrapped into tf.estimator.TrainSpec and tf.estimator.EvalSpec.
Remove the experiment_fn. Instead, create the Estimator, train_spec and eval_spec, then call tf.estimator.train_and_evaluate directly.
Inside tf.estimator.EvalSpec, the exporter field is the replacement for export_strategy. To be precise, tf.estimator.LatestExporter is the replacement for tf.contrib.learn.make_export_strategy. If you want to export only at the end of training use tf.estimator.FinalExporter.
If the TF_CONFIG environment variable is constructed manually, please read the train_and_evaluate documentation for the new requirementds (in particular, the chief node and evaluator node).