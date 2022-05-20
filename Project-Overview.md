# Scenario
As mobile devices become increasingly prevalent throughout society similarly is there a continuous increase in obesity rates throughout the population. In order to attempt to decrease this obesity rate the use of mobile phones to track and encourage activity with real-time activity detection. 

# Description
Within this project a real-time activity classification solution will be designed and developed. This will be implemented using the Thingy52 sensor unit using a multitude of available sensors in order to classify whether a person is: sitting, standing, walking or running. 

This will be accomplished by taking the acceleration and gyroscope measurements from the Thingy52, transmitting the data to a base station connected to a computer based program will apply machine learning to classify the detected activity. Within this project, the device will be tested when attached to the thigh of the user, this is to simulate a phone being placed within pants pocket.

# Key Performance Indicators
To ensure that the project is completed in an acceptable state, key performance indicators will be created which will identify the required goals to be accomplished throughout the project.

## KPI1 - KNN Algorithm Accuracy of 90% 
Ensuring that the KNN algorithm accurately classifies the activity from the received data is the most important indicator within the project. Therefore, in order to accomplish the project to completion it is expected to receive a 90% accuracy rate through the KNN classification in a continuous live tested environment.

This high accuracy will be when being used in a real-life scenario, including rapid changing between sitting, standing, walking and running. Moreover, a high accuracy within an imperfect environment.

## KPI2 - Reliable Bluetooth Communication and Minimal Data Loss
As the data is being transmitted over Bluetooth there is an important requirement for the communication network to be highly reliable and decrease the loss of data when rapid movement is occurring during testing of the project implementation. 

## KPI3 - Built Dashboard Infrastructure With Stored Training Data
An influx dashboard will be designed and implemented to store both the live data and the training data generated throughout the use of the project device. This is important as it allows for both the development team and any users to have a live-data visualizer which can assist in the debugging and training process, as well for understanding the functionality of how the project functions. This also allows to show the range of values expected for each of the separate activity categories.

## KPI4 - Computer Based Graphical Interface
A graphical interface will be constructed to allow for users to have direct access in monitoring the constructed system. This will allow the users to quickly see the activity which is being completed as well as the data which directly corelates to this prediction.

## KPI5 - Activity Transition and Error Detection
During the implementation of this project there is an expected error in the predictions generated through the KNN Machine Learning. In order to successfully deploy the final project it would be required for a transition between the activities to be known, such that when an error does occur the system will automatically decline this peace of data

# System Overview
The system being produced consists of two major area; first the Zephyr code functionality which allows for the programming of the base and mobile node which will be collecting data. As well as the computer program which will be used to receive the data and complete the analysis to classify an activity from this data.

## Zephyr Hardware Environment

The standard Zephyr libraries for Bluetooth low energy (BLE) connection and IMU sensing units such as the accelerometer and gyroscope on Nordic Thing:52 are used for obtaining the sensor data and transmitting them to the PC for processing by the Python programs using ML/AI algorithms. The base node nRF52840 USB dongle adopts a Zephyr multi-threaded design: (1) the BLE base-entry thread to delay start by waiting for USB to be ready and (2) the console thread to read BLE buffers and print them to USB console.

![BlockDiagram](https://user-images.githubusercontent.com/47955888/169449158-e6ac8111-b427-4147-b45d-ddb6212cbc98.png)

## Python Computer Program
The computer based program will be implemented using the Python software language, for its ability to quickly process and format data. As well for the wide range of constructed libraries allowing for a wide range of required functionality.

Within the computer program the main sections which will be implemented are:
1. Serial Communication Interface
This interface will be used to complete UART communication with the base node in order to receive the movement data from the Thingy52. Implemented the pyserial library to effectively communication with the base node.
2. Graphical User Interface
A graphical interface to allow for simple interaction for the device user so that the device can be used easily and results from KNN predictions can be visually outputted for the user.
3. Influx Interface
The cloud based dashboard will be constructed using the InfluxDB platform. Therefore the python program is required to upload all received data to the online data bucket for displaying on the dashboard. 
4. KNN Machine Learning 
The K-Nearest Neighbor deployment on the device will allow for the program to make interpretive predictions to the current state of the user. Determining whether they are; sitting, standing walking or running. The KNN algorithm will be approached using the sklearn python library.

This program will also be utilizing multiprocessing to ensure that no delays in the real-time calculations occur due to secondary tasks beings completed and allow data to be processed as efficiently as possible. 

![CSSE4011-Project](https://user-images.githubusercontent.com/47955888/169426038-e11b50c9-224e-4a85-b67e-83e3c2ddd3e5.png)

# Sensor Integration
To collect the physical activity data, the Nordic Thingy:52 is being used which is built on a Bluetooth 5-ready nRF52832 SoC and embeds a 9-axis IMU accelerometer (aX, aY, aZ), gyroscope (gX, gY, gZ) and compass (mX, mY, mZ). After performing the experiment and data analysis, It was decided to use aX, aY, aZ and gX as the activity features because the Thingy:52 is attached to one knee and only gX is needed from the gyroscope when raising the foot and the value of gX will change accordingly. The compass data are not used because the activity can be towards any orientation.

# Wireless Network Communication
Within this project there is minimal requirements for multiple Bluetooth communication, with the only Bluetooth connection required being between the mobile node (Thingy52) and the base node. Following this all remaining communication is completed using serial or over internet connection.

The full model of the Bluetooth infrastructure shown here.

![bt drawio](https://user-images.githubusercontent.com/47955888/169447220-9d27d421-6131-4826-97fd-53c764fc6bc4.png)

Furthermore, the environment working diagram can be shown as below, with the separate processes within the Zephyr environment completing all the required communication in simple flow functions.

![bluetooth-infrastructure](https://user-images.githubusercontent.com/47955888/169447697-8b1d7445-53e0-4990-aaf6-e0506a2a325f.png)

This infrastructure will be used to send packet data over the Bluetooth infrastructure and between all devices being used within the project. To this end the following packet formatting is being implemented throughout the devices.

![Bluetooth-packets](https://user-images.githubusercontent.com/47955888/169448882-7f4ae0b0-e3fe-46e0-aff1-bc7b809395b1.png)

# Algorithm Schemes
Implemented within the project, the K-Nearest Neighbors machine learning algorithm is used to complete the activity identification. This has been chosen as the KNN algorithm is primary used for classification within a set range of range and classifications which are provided during initial training. Therefore the KNN algorithm is best suited for completing the activity classification.

During the initial design and testing of the device and KNN algorithm, the following schemes were used for training and testing the algorithms in use. Where the left chart identifies the schema for collecting the training data and the right chart identifying the live use of the KNN algorithm to predict the current activity.

![image](https://user-images.githubusercontent.com/47955888/169298925-4136bf82-f3e2-44ab-9c5e-74185691ae40.png)

Through the use of the KNN ML algorithm in the testing environment an average accuracy of 95.25% has been achieved where the activity was correctly predicted.
