# Scenario
As mobile devices become increasingly prevalent throughout society similarly is there a continuous increase in obesity rates throughout the population. In order to attempt to decrease this obesity rate the use of mobile phones to track and encourage activity with real-time activity detection. 

# Description
Within this project a real-time activity classification solution will be designed and developed. This will be implemented using the Thingy52 sensor unit using a multitude of available sensors in order to classify whether a person is: sitting, standing, walking or running. 

This will be accomplished by taking the acceleration and gyroscope measurements from the Thingy52, transmitting the data to a base station connected to a computer based program will apply machine learning to classify the detected activity. Within this project, the device will be tested when attached to the thigh of the user, this is to simulate a phone being placed within pants pocket.

# Key Performance Indicators
To ensure that the project is completed in an acceptable state, key performance indicators will be created which will identify the required goals to be accomplished throughout the project.

## KPI1 - NAME REQUIRED
...


# System Overview


## Zephyr Hardware Environment


## Python Computer Program


# Sensor Integration


# Wireless Network Communication


# Algorithm Schemes
Implemented within the project, the K-Nearest Neighbors machine learning algorithm is used to complete the activity identification. This has been chosen as the KNN algorithm is primary used for classification within a set range of range and classifications which are provided during initial training. Therefore the KNN algorithm is best suited for completing the activity classification.

During the initial design and testing of the device and KNN algorithm, the following schemes were used for training and testing the algorithms in use. Where the left chart identifies the schema for collecting the training data and the right chart identifying the live use of the KNN algorithm to predict the current activity.

![image](https://user-images.githubusercontent.com/47955888/169298925-4136bf82-f3e2-44ab-9c5e-74185691ae40.png)

Through the use of the KNN ML algorithm in the testing environment an average accuracy of 95.25% has been achieved where the activity was correctly predicted.
