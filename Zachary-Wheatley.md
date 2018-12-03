# WORD COUNT: 5012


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

## //////FILE #4///////

Field Mobile Application

Team Members
Matt Tarter
Zachary Wheatley
 
Customer Information
Delta V Innovations
Mike Flamm
 
Class Information
CS 499 Senior Design
Dr. Jane Hayes
11/12/2018



Table of Contents

Implementation
Source code listing with in-line comments
User’s manual – format of your choosing
Administrator’s manual (configuration) along with System requirements and Installation – format of your choosing – note that this may be one paragraph of text

Testing
Test plan, test cases, test results for one level of testing in addition to acceptance testing (unit or integration or system PLUS acceptance) – you must perform all these levels but must only provide deliverables for acceptance testing plus one other level

Technical Metric Collection (seek “waiver” for metrics that do not apply)
Estimated story points (or lines of code or function points)
Actual lines of code (or function points) – as implemented 
Complexity of each module (class or method) (such as McCabe’s cyclomatic complexity, Module coupling indicator for each module (from Chidamber-Kemerer (CK) metrics), Weighted methods per class (for each class) (also from CK metrics))
Complexity of overall system (such as depth of inheritance tree, Coupling between object classes (both are CK metrics))
Product size (such as number of user stories, number of acceptance test plans, etc.)
Product effort (number of person hours for this assignment)
Defects (number detected during the quality assurance reviews, if any)

User’s Manual

In order to access the VIN Scanner and the Driver’s License Scanner in the application, on the front page of the application, which is prompted when you open up the application, there is a button called “Reference Material.” Click on that button and a menu will open which will contain several options, two of which being “VIN Scanner” and “ID Scanner.” If you click on either of the buttons, you will be prompted with a camera. Hold that camera up to the VIN barcode or ID barcode. Keep the barcode in the camera until the camera closes, in which case the barcode will have been scanned. The next screen will appear automatically and will contain information gather from the scan.

Administrator’s Manual

In order to install the Delta V Innovations Field Mobile Application, the user must have a mobile device with a camera built into the device. This device must be running either iOS (Apple’s iPhone operating system) or Android (A Google designed operating system used on Google, Samsung, and other manufacturers phones). 

If running iOS, you will need to be running iOS 10.0 or later. (It is preferable if the user’s device is running the most up-to-date version of iOS.) To start the installation process, go to the Apple App Store on the device and navigate to the search section of the App Store. Do a search for “Delta V Innovations”. Look for the application icon and application name that is shown to the right in the search results. To install, click the button to the right of the app icon which says “Get”. The application will then download and be present in one of the pages on the user’s iPhone.

If running Android, you will need to be running Android 7.0 (Nougat) or later. (It is preferable if the user’s device is running the most up-to-date version of Android.) To start the installation process, go to the Google Play store on the device and navigate to the search section of the Google Play store. Do a search for “Delta V Innovations”. Look for the application icon and application name that is shown above in the search results. To install, click the button to the right of the app icon which says “Install”. The application will then download and be present in one of the pages on the user’s Android.

2. Testing
Acceptance Testing

In order to ensure that the application is functioning as intended we have created test cases based on expectations discussed in meetings with our project customer. These test cases check that the features of the application work and interact with the application user as intended. Figure 2.1 is a test case chart with case numbers, descriptions of the test cases and the conditions under which they pass or fail. 

Test Case #
Test Case
Pass Conditions
Fail Conditions
Result
1
User touches navigation button for VIN Scanner
Navigation button turns opaque showing user has touched it. Upon release the application will navigate to VIN Scanner screen.
Button does not turn opaque. Application does not navigate to VIN Scanner screen or takes to long to navigate. 
Pass
2
User touches navigation button for ID Screen
Navigation button turns opaque showing user has touched it. Upon release the application will navigate to ID Scanner screen.
Button does not turn opaque. Application does not navigate to ID Scanner screen or takes to long to navigate. 
Pass
3
User correctly scans VIN barcode
Information is processed correctly by API’s and app navigates to next screen to display info to user
Information is not processed correctly. User isn’t automatically taken to next screen. Application takes too long to process information. 
Pass
4
User correctly scans ID or VIN barcode 
Information is processed correctly by API’s and app navigates to next screen to display info to user
Information is not processed correctly. User isn’t automatically taken to next screen. Application takes too long to process information. 
Pass
Figure 2.1

System Testing

System testing is testing the completed product that has been integrated into the necessary other software and hardware. We used system testing to ensure that the completed product performs correctly when integrated into the hardware and other software components and so that we know which part of the system is failing under which conditions. 

Test Case #
Test Case
Pass Conditions
Fail Conditions
Result
1
Camera opens
User is able to see on the screen what the camera is looking at
User is unable to see on the screen what the camera is looking at
Pass
2
Detecting Barcode
When a barcode is shown in front of camera, the camera is able to detect that and capture that image
When a barcode is shown in front of camera, the camera is unable to detect that and capture that image
Pass
3
Proper Decoding
For a given barcode scan, the system decodes the information on the barcode correctly. 
For a given barcode scan, the system decodes the information on the barcode incorrectly. 
Pass
4
Interaction with API
The API sends and receives correct data. 
The API sends and receives incorrect data
Pass
5
User Interface
The User Interface is shown correctly across all devices
The User Interface is shown incorrectly across all devices
Pass
6
Effects on other application features
No other features of the application are affected by the addition of this feature
Other features of the application are affected by the addition of this feature
Pass


 Testing Quality Review

During the production of our application, we referenced the test cases we made in order to test individual parts of our code to ensure that we were building correctly towards our end goal. We believe that the test cases we made helped to clearly define that end goal and we overall very helpful in getting us closer and closer to our end goal of a final product.

3. Technical Metric Collection
Estimated story points (or lines of code or function points)

Task #
Task Description
Story Point Estimation
1
Barcode Scanner
8
2
Read Scanned Data for Driver’s License
4
3
Read Scanned Data for VIN
4
4
Communicate with API for VIN
2

Product size
We planned our application around 2 user stories and 10 test cases
Product effort (number of person hours for this assignment)
Matt Tarter - 65 hours
Zachary Wheatley - 65 hours


## //////FILE #5///////


Zachary Wheatley
CS 499
19 Oct 2018

Ethics Short Essay

	As a person, one of the most important things that you can realize is that you don’t now and never will know everything and that, on occasion, you will be wrong. To understand this fact of life, you can live a life where you will be open to more ideas and ways of thinking. Not understanding this will lead to failure, will make those you work with on any project resent you and not trust you. In the example of the Killer Robot, we can see how a programmer’s psychology turned a cutting edge robotics project into a complete disaster.
	In the example of the Killer Robot, a programmer named Randy Samuels, who worked on an innovative robot project at Silicon Techtronics, Inc., was indicted in the murder of Bart Matthews, who operated the robot which was designed and built by Randy Samuels and Silicon Techtronics, Inc. In the third article of the series titled “’Killer Robot’ programmer was Prima Donna, co-works claim”, gives us a lot of insight on how it was to work with programmer Randy Samuels. 
	Professor Skinner from the Department of Software Psychology at Silicon Valley University gives us an insight on what a programmer being called a ‘Prima Donna’ actually means. Professor Skinner says, “This is a term used to refer to a programmer who just cannot accept criticism, or more accurately, cannot accept his or her own fallibility.” As I stated about, this is the very type of attitude that could cause someone to get themselves into trouble. One of Randy’s co-workers gives an example of an incident involving Randy Samuels. 
“One co-worker told of an incident in which Samuels stormed out of a quality assurance meeting. This meeting involved Samuels and three 'readers' of a software module which he had designed and implemented. Such a meeting is called a code review. One of the readers mentioned that Samuels had used a very inefficient algorithm (program) for achieving a certain result and Samuelson "turned beet red." He yelled a stream of obscenities and then left the meeting. He never returned.”
	That incident can give us a deep understanding of exactly how bad and how deeply rooted Randy Samuels’ had a sense of extreme self-worth and over confident. In a meeting, which sole purpose is to provide feedback on code so that it can work at the highest level possible, Randy was unable to even take an ounce of feedback and even stormed out and yelled at his critics.
	The programming errors made by Randy which lead to the death of Bart Matthews, might have been prevented if Randy would have been open to criticism by his peers. This is just another example of how not knowing your faults can lead to your downfall.


## //////FILE #6///////

Maintenance Assignment

Analysis
Requirements or User Stories

Task #
Task Description
Story Point Estimation
1
Barcode Scanner
8
2
Read Scanned Data for Driver’s License
4
3
Read Scanned Data for VIN
4
4
Communicate with API for VIN
2
5
Manual Entry for VIN
2
6
History of VIN Scans
2
7
Delete VIN Scan History
2


Paper Interface Prototype

For the user interface of our application, we took from the design set forth from our client and the design work done by the last CS 499 team which worked on this project.

In the image to the left, you can see the “References” menu on the application, which has already been built out by the previous team. Two buttons will be added, the “ID Scanner” and “VIN Scanner”. When either of the buttons are pressed, you will be prompted with the respective scanner view. In the scanner view, it will prompt you to hold the camera still and ask you to capture an image of the ID or VIN you are trying to scan. Finally, you will be given a screen which contains a read out of the data presented by the barcode that you just scanned. 






Updated acceptance test plan

Below is the acceptance test plan that we used to test the application.
Test Case #
Test Case
Pass Conditions
Fail Conditions
1
User touches navigation button for VIN Scanner
Navigation button turns opaque showing user has touched it. Upon release the application will navigate to VIN Scanner screen.
Button does not turn opaque. Application does not navigate to VIN Scanner screen or takes to long to navigate. 
2
User touches navigation button for ID Screen
Navigation button turns opaque showing user has touched it. Upon release the application will navigate to ID Scanner screen.
Button does not turn opaque. Application does not navigate to ID Scanner screen or takes to long to navigate. 
3
User correctly scans VIN barcode
Information is processed correctly by API’s and app navigates to next screen to display info to user
Information is not processed correctly. User isn’t automatically taken to next screen. Application takes too long to process information. 
4
User correctly scans ID barcode 
Information is processed correctly by API’s and app navigates to next screen to display info to user
Information is not processed correctly. User isn’t automatically taken to next screen. Application takes too long to process information. 
5
User manually enters VIN barcode
Entered data is processed correctly by API’s and app navigates to next screen to display info to user
Information is not processed correctly. User isn’t automatically taken to next screen. Application takes too long to process information. 
6
User navigates to view VIN scan history
User is taken to a screen where they are able to view previous scans done by the VIN scanner
User is not prompted with previous scans done by the VIN scanner
7
User deletes pass scans
The data of the past scans is completely deleted from the device
Data from old scans are still present on the device

Detailed Design
Updated Detail Design

While interacting with our application, there are several key functions which will ensure that the application runs at its highest level. The largest and most difficult group of functions which we will have to implement have to do with the camera system. In order for us to get a good scan of an ID or VIN barcode, we need to have a system that will be able to start the camera, display the image on the screen, allow the user to capture a good scan, and finally be able to access that image easy to retrieve the barcode data. Using a React Native package, which helps to interface with the camera’s for both iOS and Android devices, we are able to achieve this functionality without having to break our backs writing that intensive code. From that, our job is to properly implement the start camera, display camera, and capture image functions so that it works in our user interface and is simple to use. 

When implementing the ID scanner, we will send the image through a Google Barcode decryption API which will then give use the data which is contained on the ID such as name, date of birth, address, license class, and any restrictions on the license. After that is done, we will display that data on the user interface and the user will have the opportunity to save the data to a report. 

When implementing the VIN scanner, we use the same Google API to decrypt the barcode, but that doesn't just give back the data that we need. Because of the complex way in which a VIN is stored into the barcode, there needs to be further work done in order to get data. After receiving the raw VIN, we will interface with an API from the National Highway Traffic Safety Administration (or NHTSA), which is a segment from the United States Department of Transportation. The API from NHTSA gives us the ability to look us individual VINs and receive very detailed information which we can use to find out the specific year, make, model and more about the car. After all that is done, we will look up the car in our own database and display the corresponding information on the user interface. The user will also be given the option to save the car to a specific report they are working on.

With the twist that we received from our business partner, we had to then implement a history log along with the ability to delete the history log. This required us to, after each scan of either the VIN barcode or the ID barcode, store the data locally on the device. We were able to achieve this through the React Native system to work with the system storage on both iOS and Android devices. After being able to do this, we also created a function which would give us the ability to delete the log. This was achieved through the same React Native system which helped us to store the log in the system storage. 




Updated User Interface Design

In the updated user interface, we worked with the other Delta V Innovations Mobile team who was tasked with the redesign of the mobile application. We selected to use a lighter grey for the background color with white buttons. This holds true throughout the entire application. Below are pictures of the entire user interface that we built out for the project.

The first image is the layout of the VIN barcode scanner. This show from the launch of the application all the to the end result of the data being displayed.



The second image is the ID scanner. This also shows from the launch of the application all the way to the end result of the data being displayed. 






Updated Design Pattern Use

To make the mobile application feel cohesive we will be using the same color palette and font across every screen the user navigates. The interface aims to be simple and intuitive for users to effectively record necessary information. After reviewing the design of the mobile application last semester, our customer provided us with guidelines for the applications appearance. 

Our color palette for the project is shown below with color names and RGB/HTML color code values.


The font used in all text is Century Gothic. The background of the application will be in light grey and the text will be in black.  

Quality Assurance Review

I feel as if the strict design requirements that we set out for ourselves helped to guide our application design and was able to lead to our success in completing what our business partner was asking for in the final product. We were able to follow the design that we laid out with out any problems and are very proud of our work.


5
User manually enters VIN barcode
Entered data is processed correctly by API’s and app navigates to next screen to display info to user
Information is not processed correctly. User isn’t automatically taken to next screen. Application takes too long to process information. 
Pass
6
User navigates to view VIN scan history
User is taken to a screen where they are able to view previous scans done by the VIN scanner
User is not prompted with previous scans done by the VIN scanner
Pass
7
User deletes pass scans
The data of the past scans is completely deleted from the device
Data from old scans are still present on the device
Pass


7
Manual VIN Entry
User is able to enter a VIN manual and get the same data they would get from a scan
User is unable to enter a VIN manual and get the same data they would get from a scan
Pass
8
VIN Scan History
Application is storing the data from previous VIN scans done on the application
Application is not storing the data from previous VIN scans done on the application
Pass
9
Delete VIN Scan History
User is able to delete all of the VIN scan history that is stored on the application
User is unable to delete all of the VIN scan history that is store on the application
Pass

Product size
We planned our application around 7 user stories and 16 test cases
