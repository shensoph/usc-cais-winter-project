**Name: Sophie Shen**  
**Email: shensoph@usc.edu**

**Project overview:**  
My project implements a convolutional neural network to classify chest X-rays as normal, or with pneumonia or tuberculosis. 

**Dataset:**  
I used the Chest X-Ray Dataset from kaggle, which contains over 25,000 chest X-ray images already split into training, testing, and validation sets.   
Preprocessing steps:

1. I resized all images to 224x224 pixels in order to have a fixed input size for the CNN.  
2. I converted the images into tensors so that all values are scaled to \[0, 1\], and normalized the pixel values with mean \= 0.5 and std \= 0.5 for all three RGB channels. This rescaled the range \[0, 1\] to the range \[-1, 1\]. Normalizing is important so that all the data is on a similar scale.

**Model Development and Training:** 

1. Convolutional and pooling layers:  
   1. This model contains three convolutions with an increasing number of filters (32, 64, and 128 features). This works because of abstraction. Initial layers capture low level patterns (ex: edges) while higher more complex layers can capture high level patterns (ex: lung texture patterns).  
   2. I chose a kernel size of three because smaller kernels are faster, reducing computation time.  
   3. I performed batch normalization after each convolution, which normalizes and standardizes the outputs of each layer before passing on to the next. This helps prevent overfitting. For example many of the X-ray images varied in contrast and coloring, which could be overfit to.  
   4. 2D max pooling applied throughout the convolutional layers reduces the dimensions of the feature maps, which helps prevent overfitting.  
2. Flattening the low dimensional output  
   1. Before flattening I did global average pooling, which reduces each feature map to a single mean value. In my model, global average pooling applied once at the end of the convolutions turned 128 feature maps into a 128 element vector. I did this to help reduce the computation time by reducing the total number of parameters.  
3. Pass through the fully connected layers  
   1. I used ReLU as the activation function between hidden layers because it doesn’t cause a small gradient.  
   2. The final output layer contains three nodes to classify X-rays as normal, pneumonia, or tuberculosis.  
4. Training   
   1. For the optimizer I used Adam with a learning rate of 0.001 because it implements both RMSprop and momentum.  
   2. For the loss function I used CrossEntropyLoss because it is standard for multi class classification.  
5. Hyperparameters  
   1. Input size: 224x224. When resizing the X-ray images, I chose the dimensions 224x224 pixels in order to maintain important details in the images.  
   2. Batch size: 64\. Standard batch size  
   3. Learning rate: 0.001. Standard learning rate that avoids overshooting.  
   4. Epochs: 5\. I initially started with 10 epochs, but that took too long to train so I reduced down to 5 epochs.

**Model Evaluation/Results**

* Metric: Accuracy (the percentage of correctly predicted images over the total test set).  
* Results: The model achieved a final accuracy of 73.02% on the test images.  
* I wanted to measure other metrics like accuracy for each category, percent of false positives (normal falsely categorized as pneumonia or tuberculosis) and percent of false negatives (pneumonia or tuberculosis falsely categorized as normal), but my runtime disconnected and it would take a really long time to rerun all the previous code.

**Discussion**

1) **How well does your dataset, model architecture, training procedures, and chosen metrics fit the task at hand?**   
   The task at hand is to develop a machine learning model that classifies chest X-ray images into three diagnostic categories: normal, pneumonia, and tuberculosis. The dataset is a good fit for this task because it contains a large quantity of these X-ray images. My model architecture is a good foot for this task because I implement batch normalization and global average pooling, which specifically address overfitting to the varying X-ray image quality. Accuracy provides a good initial metric, but for practical applications of this model in a healthcare setting more specific metrics would be needed to paint a clearer picture. For example, this model could be very accurate in categorizing pneumonia X-rays but very inaccurate in categorizing tuberculosis X-rays, and you would not be able to tell from just the accuracy metric alone.  
2) **Can your efforts be extended to wider implications, or contribute to social good? Are there any limitations in your methods that should be considered before doing so?**  
   Using machine learning to screen chest X-rays for various diseases like pneumonia and tuberculosis has a lot of potential for social good. Any nurse who can administer an X-ray could help patients preliminarily screen for these diseases, instead of patients waiting to get seen by a radiologist only when they start experiencing disease symptoms.   
   There are a couple limitations to my model. The 73% accuracy indicates that there are still a high amount of both false positives and false negatives. False negatives are particularly important in this medical context because misdiagnosing a sick patient as healthy could be life threatening. Additionally, the chest X-ray dataset did not contain demographic data on the X-rays. If the dataset lacks diversity in race, sex, age, X-ray hardware, or any other factors, my model could contain inherent biases.  
3) **If you were to continue this project, what would be your next steps?**  
   If I were to continue this project, I would want to get better metrics by making a confusion matrix and calculating recall, particularly to make sure the model rarely misses positive cases of pneumonia or tuberculosis. Then to address these issues, I would edit hyperparameters like the batch number and number of epochs and train the model again. I would also want to try implementing skip connections, connecting activations of earlier layers to further ones, to help avoid the error from a deeper model.