![video](https://raw.githubusercontent.com/hashtag-longrangers/AI-Interview-Software/master/Images/Video.png)

#### Pipeline

The video processing pipeline was built the following way :
- Launch the webcam
- Identify the face by Histogram of Oriented Gradients
- Zoom on the face
- Dimension the face to 48 * 48 pixels
- Make a prediction on the face using our pre-trained model
- Also identify the number of blinks on the facial landmarks on each picture

#### Model

The model we have chosen is an **XCeption** model, since it outperformed the other approaches we developed so far. We tuned the model with :
- Data augmentation
- Early stopping
- Decreasing learning rate on plateau
- L2-Regularization
- Class weight balancing
- And kept the best model

![model](https://raw.githubusercontent.com/aryasoni98/AI-Interview/master/Images/model_fit.png)

The XCeption architecture is based on DepthWise Separable convolutions that allow to train much fewer parameters, and therefore reduce training time on Colab's GPUs to less than 90 minutes.

![model](https://raw.githubusercontent.com/aryasoni98/AI-Interview/master/Images/video_pipeline2.png)

When it comes to applying CNNs in real life application, being able to explain the results is a great challenge. We can indeed  plot class activation maps, which display the pixels that have been activated by the last convolution layer. We notice how the pixels are being activated differently depending on the emotion being labeled. The happiness seems to depend on the pixels linked to the eyes and mouth, whereas the sadness or the anger seem for example to be more related to the eyebrows.

![model](https://raw.githubusercontent.com/aryasoni98/AI-Interview/master/Images/light.png)

## Ensemble Model

The ensemble model has not been implemented on this version.

![model](https://raw.githubusercontent.com/aryasoni98/AI-Interview/master/Images/ensemble_pipeline.png)

