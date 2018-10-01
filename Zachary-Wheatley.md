# WORD COUNT: 1,600


## //////FILE #1//////

Delta V Innovations:
Mobile Application


Requirements


Team Members
Matt Tarter
Zachary Wheatley

Customer Information
Delta V Innovations
Mike Flamm

Class Information
CS 499 Senior Design
Dr. Jane Hayes
9/17/2018 


Introduction

Right now, when a user opens the Delta V Innovations mobile application and they are filling out a crash report, they must manually enter information about the people or each car involved in the incident. In alignment with Delta V Innovations goal of improving how crash reporting is done within law enforcement, we have been tasked with adding an ID scanner and VIN bar code scanner to the mobile application to make for faster, more efficient reporting. 

Project Overview

Working with Mike Flamm, Owner of Delta V Innovations, we have been tasked with helping to make his innovative crash reporting mobile application more user friendly. To accomplish this goal, our team will be adding an ID scanner and VIN bar code scanner to the reporting features of the application.

Right now, without the Delta V Innovations mobile application, when a police officer is filling a report on a crash, they write everything down with pen and paper and then go back and enter it all into a computer. With the Delta V Innovations mobile application, the officer would just have to enter the information into the app and it would be stored on the cloud for use across several different devices. While the Delta V system is better, it still requires the officer to manually log all the data, which is very time consuming. Our goal is to help reduce the time of reporting by allowing an officer to scan a driver’s license and/or a car’s VIN bar code and have the report populate with data from that scan. 

Our goal is to create the scanning feature for the Delta V Innovations mobile application, but we understand that there will be issues that we run into which might stop us from reaching that goal. Issues like capturing a good scan on every platform in which we need to make the application available, decrypting the bar code correctly and, at the base level, generally understanding the technology suite we are using for the project. 

Development and Target Environments

When working on the mobile app for Delta V Innovations, we will be implementing features into preexisting code. This code was built our using React Native, which is a hybrid mobile development language which can deploy applications in iOS and Android operating systems. In order to successfully build and deploy our application in iOS and Android, we will have to have a windows and mac computer. We will also need and iOS and Android device for testing. 

User Interaction

Use Case #1:
	An officer is on a crash scene using the Delta V Innovations mobile application for reporting and the officer is prompted to enter in data about the driver of the vehicles. Instead of typing in the information, the officer scans the driver’s license of the driver and the information is updated in the mobile app.

Use Case #2:
	  An officer is on a crash scene using the Delta V Innovations mobile application for reporting and the officer is prompted to enter in data about the car involved in the car. Instead of typing in the information, the officer scans the VIN bar code on the car and the information is updated in the mobile app.

Functional Requirements

Req #
Priority
Requirement
1
High
The application must be able to take a picture of the bar code
2
High
The application must be able to understand and decrypt the bar codes
3
High
The application must be able to log the data into the report
4
Medium
The application must be able to upload data to the cloud


Nonfunctional Requirements

Req #
Priority
Requirement
1
High
The application must have an intuitive user interface
2
High
The application must be able to work across all iOS and Android devices
3
Medium
User must have ample space to store data on local device
4
Medium
The application must decrypt bar code in reasonable amount of time


Feasibility

Our team believes that we can achieve our ultimate goal of getting both the ID and VIN scanner completed in the time allotted for the project, but there are some concerns that we have about the deadline. Our first concern is that neither us have ever used React Native to build a mobile app which means that we will be learning this language on the fly possibly slowing progress. Our second concern is we don’t know how possible implementing the camera function will be in React Native because of all the different quirks about using the camera in both iOS and Android. 

If we end up discovering that this is possible, we believe that at a minimum we will be able to get one of the scanners completed. 

Conclusion

In conclusion, we believe that, in partnership with Delta V Innovations, our addition to their mobile app will help elevate their app to be more user friendly and truly help Delta V Innovations to reach their goal of improving crash reporting. 


## /////FILE #2/////

Delta V Innovations:
Mobile Application


Planning and Estimating


Team Members
Matt Tarter
Zachary Wheatley

Customer Information
Delta V Innovations
Mike Flamm

Class Information
CS 499 Senior Design
Dr. Jane Hayes
9/17/2018 


High Level Schedule and Allocation of Resources:

Week
Task
Week 1: September 16 – 22
Understand the Technology
Week 2: September 23 – 29
Begin Implementing Bar Code Scanner
Week 3: September 30 – October 6
Continue Bar Code Scanner
Week 4: October 7 – 13
Continue Bar Code Scanner
Week 5: October 14 – 20
Read Scanned Data for Driver’s License
Week 6: October 21 – 27
Read Scanned Data for VIN
Week 7: October 28 – November 3
Finalize Last Bits of the Project


Task Size Estimate:

Task #
Task Description
Story Point Estimation
1
Bar Code Scanner
8
2
Read Scanned Data for Driver’s License
4
3
Read Scanned Data for VIN
4


Risk List:

Risk
Mitigation and Management
Loss of Work
Ensuring that Github is used well and checks are made before dumping code.
Technology Issues
Working with Experts to ensure that we understand how to use React Native.
Implementation Issues
Ensuring that we put in proper research on how to build the application comments needed for the final project.

## //////FILE #3///////

2. Detailed Design

	2.1 Detailed Method Design

While interacting with our application, there are several key functions which will ensure that the application runs at its highest level. The largest and most difficult group of functions which we will have to implement have to do with the camera system. In order for us to get a good scan of an ID or VIN barcode, we need to have a system that will be able to start the camera, display the image on the screen, allow the user to capture a good scan, and finally be able to access that image easy to retrieve the barcode data. Using a React Native package, which helps to interface with the camera’s for both iOS and Android devices, we are able to achieve this functionality without having to break our backs writing that intensive code. From that, our job is to properly implement the start camera, display camera, and capture image functions so that it works in our user interface and is simple to use. 

When implementing the ID scanner, we will send the image through a Google Barcode decryption API which will then give use the data which is contained on the ID such as name, date of birth, address, license class, and any restrictions on the license. After that is done, we will display that data on the user interface and the user will have the opportunity to save the data to a report. 

When implementing the VIN scanner, we use the same Google API to decrypt the barcode, but that doesn't just give back the data that we need. Because of the complex way in which a VIN is stored into the barcode, there needs to be further work done in order to get data. After receiving the raw VIN, we will interface with an API from the National Highway Traffic Safety Administration (or NHTSA), which is a segment from the United States Department of Transportation. The API from NHTSA gives us the ability to look us individual VINs and receive very detailed information which we can use to find out the specific year, make, model and more about the car. After all that is done, we will look up the car in our own database and display the corresponding information on the user interface. The user will also be given the option to save the car to a specific report they are working on.
 
	2.2 User Interface Design

For the user interface of our application, we took from the design set forth from our client and the design work done by the last CS 499 team which worked on this project.

In the image to the left, you can see the “References” menu on the application, which has already been built out by the previous team. Two buttons will be added, the “ID Scanner” and “VIN Scanner”. When either of the buttons are pressed, you will be prompted with the respective scanner view. In the scanner view, it will prompt you to hold the camera still and ask you to capture an image of the ID or VIN you are trying to scan. Finally, you will be given a screen which contains a read out of the data presented by the barcode that you just scanned.
