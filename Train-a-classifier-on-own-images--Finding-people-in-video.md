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

We provide 3 implement in output_function folder:

Methods for finding and showing the results of the person in the image by drawing the bounding box of the person's face on the image. `find_person_in_image_softmax_model.py`


Methods for finding and showing the results of the person in the video using model train with softmax. `find_person_in_video_softmax_model.py`

`python find_person_in_video_softmax_model.py ~/model_path.h5 ~/model_weights_path.h5 ~/class_name.sav input_video output_loc --export_video True --id 86`

The model_path and model_weights_path here is the model facenet training with softmax with format '.h5'. When classify image using model training softmax you will get a file name 'class_name.sav' and file 'class_name.txt' which contains all id of class. Use it for this method. The option export_video will export an mp4 video in the output folder with the face bounding box.

Methods for finding and showing the results of the person in the video using model train with triplet loss. `find_person_in_video_triplet_model.py`

`python output_function.py model_path model_classfier_path input_video output_loc --export_video --frame_skip --threshold --id 86`

The model_path here is the folder path which is create by train model facenet with triplet loss. When training classifier mode, you will get a file name 'model_classifier_***.sav' and file 'class_name.txt' which contains all id of class. Use it for this method. The option export_video will export an mp4 video in the output folder with the face bounding box.

