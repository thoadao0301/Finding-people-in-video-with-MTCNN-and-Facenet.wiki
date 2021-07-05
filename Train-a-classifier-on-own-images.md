This page describes how to train your own classifier on your own dataset and use the results. 
# Training a classifier
## With model training by softmax

Training a classifier on the training set part of the dataset is done as:

`python classifier_softmax_facenet.py ~/softmax_keras_facenet_model.h5 ~/model_softmax_checkpoint.h5 ~/dataset --test_data_path ~/dataset`

When training the model, you will receive 2 files when the training is done are softmax_keras_facenet_model.h5 and model_softmax_checkpoint.h5. Use there file for this model. The dataset provides here is the same as the dataset using for training the model facenet. We also provide a method to show the wrong prediction of the model. To use it, please adding the `--show_wrong_predict True` to the argument.

## With model training by triplet

`python classifier_triplet_facenet.py KNN ~/model_path train_data_path --test_data_path --show_wrong_predict True`

We provide 3 methods for training the classifier: KNN, SVM, LOGISTIC. the first argument is for select classifier training. When training the model, you will receive a folder that contains the model and its weights. Use the folder path for model_path in the arguments option. The dataset provides here is the same as the dataset using for training the model facenet. We also provide a method to show the wrong prediction of the model. To use it, please adding the `--show_wrong_predict True` to the argument. 

# Using classifier for finding people in the video

`python output_function.py model_facenet_path model_weights_path model_classfier_path input_video output_loc --export_video --frame_skip --threshold --id`