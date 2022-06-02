Updated Progress Report - 03/06/2022:
* Python Graphical User Interface constructed and displaying Active, Training and Configuration Modes
* Training of base required activities completed (sitting, standing, walking and running)
* Ability to add new activity classifications 
* Influx cloud upload and download of data completed
* KNearest-Neighbours Algorithm updated with each data point containing 10 previous data read points
* Poster Updates completed


Currently the progress which has been completed includes - 20/05/2022:
* The C program on the mobile node (Thingy:52) to obtain the sensor data from the accelerometer and gyro and transmit them to the base node via BLE.
* The C program on the base node (nRF52840 Dongle) to receive the advertising packets containing the sensor data from the mobile node and transmit them to the PC using JSON as the serialization protocol
* The python code for receiving data from COM port and storing them in a CSV file as the training data
* The Python code to classify the physical activity in real time using the KNN algorithm based on the training data.
* The web dashboard viewer to display the sensor data in real time, e.g. the gyro and accelerometer on Thingy:52 as well as activity status
* An experiment was performed to analyze the accuracy of activity classification
* Completion of the poster, project report and the wiki site on GitHub
* Starting construction of the Multiprocessing core
