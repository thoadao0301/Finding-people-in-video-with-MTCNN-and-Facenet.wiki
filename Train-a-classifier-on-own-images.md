This page describes how to train your own classifier on your own dataset. 

Training a classifier on the training set part of the dataset is done as:

python classifier_softmax_facenet.py model_path model_weights_path train_data_path --test_data_path --use_mtcnn_model --threshold_mtcnn_model --margin --show_wrong_predict

python classifier_triplet_facenet.py mode model_path model_weights_path train_data_path --test_data_path --use_mtcnn_model --threshold_mtcnn_model --margin --show_wrong_predict

python output_function.py model_facenet_path model_weights_path model_classfier_path input_video output_loc --export_video --frame_skip --threshold --id