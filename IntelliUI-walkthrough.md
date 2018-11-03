# IntelliUI walkthrough

The IntelliUI interface's primary purpose is to allow the user to easily use and train neural network models.
When the user opens IntelliUI, he/she is presented with the following screen:

![Intellidetect Main window](https://github.com/Chaitanya-git/Intellidetect/blob/master/images/IntelliDetect%20UI.png)

This is the main window of IntelliUI. It's primary purpose it to allow the user to use a trained model to perform a prediction on a an example image. The image can be loaded using the "Load image" button and a prediction can be obtained using the "Process image" button. A result, with the network's confidence on the predicted result is shown below the image.

## Training models

Training models is also simple on IntelliUI. Simply click on the "Tools" menu, and click on "Train from file" to load a csv dataset and train the network on that dataset. Intellidetect expects the CSV to be formatted such that the first value in any given row represents the label and the values that follow represents the training input. By default, the Intellidetect uses a neural network configured for the MNIST dataset.

## Defining neural network configurations

While the default configuration works well for MNIST, you'll probably want to change that if you're training on anything other than MNIST. In intellidetect, the configuration of a neural network is specified using a simple configuration file. The default configuration used is shown below:

```
//Intellidetect Configuration file
version = Version 2.2.2
Id = DefaultNetwork
hiddenLayerCount = 1
layers =
        inputLayerSize = 784
        outputLayerSize = 10
        hiddenLayerSize0 = 100
hyperParameters =
        regularizationParameter = 0.25
        learningRate = 0.05
        momentumConstant = 0.0
        iterCount = 35
```

The configuration file simply lists all the configuration options as a set of key value pairs, with one property per line. Some properties are nested, ie The value for that property consists of another set or properties. These nested properties are indented to the right. 

The configuration file must specify a set of layers, and a set of hyperparameters. The layers field is required to also specify the inputLayerSize and the outputLayerSize. Optionally, any number of hiddenLayerSizes can also be specified, depending on how many hidden layers are required. The hidden layer sizes are specified in the following manner:

```
        hiddenLayerSize<n> = <size>
```
where 'n' represents the hidden layer number.
If hidden layers are used, then `hiddenLayerCount` must also be specified.

A set of hyperparameters are can also be specified in the configuration file. For instance, `learningRate` specifies the learning rate the network uses during gradient descent and `regularizationParameter` controls the extent to which the weights of the network are penalized by the cost function. `iterCount` specifies the number of times a single example is trained on. The number of epochs can be controlled using `numEpochs`. Batch size is set using `batchSize`.
An exhaustive list of configuration options are supported is available in "constants.h"

The configuration file must then be saved as `network.conf` in a dedicated directory with the same name as the one specified in the `Id` field.
Alternatively, set the `saveLocation` option to specify a different path.

## Saving and loading networks.

Loading a network is as easy as as clicking "Load network from file" in the "File" menu and selecting the folder in which the network configuration file is saved. Similarly, to save a trained network, simply select "Save" from the file menu.

### Directory structure of a trained network

When a network is trained and saved, the trained parameters are also saved in the network's dedicated directory, where the configuration file resides. The parameters are stored as `parameters.csv` and the training stats are stored as `trainingStats.csv`

## Training statistics

When a network is trained, data on the network's performance during training is aggregated. This data can be viewed as a nice loss vs training iteration graph from the "Training statistics" option in the "Tools" menu.

## Training on individual examples

Intellidetect also allows the user to correct the network manually when it gets an example image loaded into the interface wrong. A single example can be trained on by selecting "Train on current input" from the tools menu. This is generally not advisable on a pretrained network as the single example can significantly affect the performance of the network on other examples.

## More screenshots
![more ui screenshots of the training statistics and inference process, along with the training logs](https://github.com/Chaitanya-git/Intellidetect/blob/master/images/IntelliDetect2.png)

