# Lab Assignment -2
## Team Details:
## Team # 6-1 
## Team Members:
##     • Bharath Kumar Eilane (Class ID -12)
##     • Hiresh Jakkala Bhaskar (Class ID - 17)
# Objective:
## Android
    • To Create Android application which should have Register features using firebase to store user data.
    • To Create a login functionality that should validate the user details from firebase.
    • To create a home page, which should have ML API.
    • To implement any mobile android features.
# Approach:
    • Create a layout in android for login and register activity.
    • Used Google Firebase for store and retrieve user details
    • With the help of Firebase real-time storage, user details are validated while login to the App.
    • After successful login, user will be redirected to Home Activity
    • In Home Activity, used camera feature to take pictures
    • Also used Google Cloud Vision API to send the image as request, to recognize the entities/objects in the image.
    • Finally the details are displayed to the user.
# Ionic
    • To Create an Ionic application which will have 3 tabs
            ▪ Firebase Login
            ▪ Google Maps to navigate.
            ▪ Four Square API
    • To  write 3 unit test cases for the ionic App,
            ▪ To check whether system recognize username and password as null or not.
            ▪ To check whether system recognize username as null or not.
            ▪ To check whether system recognize password as null or not.
# Approach: 
    • To  create a firebase login page.
    • To create a google map page, where Source and destination are inputs from user.
    • Google maps API is used to help user to navigate.
    • cordova-plugin-geolocation plugin is also used to get current location.
## Increment burndown chart:

![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/1.jpg)
![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/2.jpg)
![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/3.jpg)

## Github Contribution

![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/githubcontri.JPG)

# Screenshot of various stages of application:

## Android Signup/New user Registration:

![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/4.png)

### Below snippet will show the usage of TextView and EditText to get user details and button is used to initiate login and register features.

![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/5.png)

### Below snippet explains the usage of FirebaseAuth and signInWithEmailAndPassword method for login the user using firebase.

![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/6.png)

### Below snippet explains the usage of FirebaseAuth and createUserWithEmailAndPassword method for login the user using firebase.

![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/7.png)

### Home Activity

![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/8.png)
![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/9.png)
![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/10.png)

Once the camera button is clicked startcamera method will be triggered. Checked for camera permission if not ask the user to allow app to use camera. Intent to capture image is called.
Resulted image data is convert to bitmap class and send as a request to Google Cloud vision API.

![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/11.png)
![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/12.png)
![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/13.png)
![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/14.png)

# Ionic 
1)Creating an Application with Two API Services
  
 Created an a ionic-1 application using Google maps API’s and FourSquare services.
### Login and register
   created firebase login and registration page using the following firebase ionic script
![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/15.jpg)

## GUI Code for login and Register pages
![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/16.jpg)

### Implementation of four Square Api for searching places for your city

![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/17.jpg)

### Login UI

![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/18.jpg)

### FourSquare ApiUI:

![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/19.jpg)

### Test Case Runs:

![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/20.jpg)

### Test Case Code File :

![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/21.jpg)

### Google Map Navigation:

![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/22.jpg)
![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/23.jpg)
![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/24.jpg)
![](https://github.com/BharathRao555/CS5551_team_6_1_12_17_LabAss/blob/master/Lab2/Ionic/Documents/25.jpg)

## Youtube link for the recorded video
https://youtu.be/rtlfagcO6H0

### Conclusion	
The Android and ionic applications are successfully created.
### References:
https://cloud.google.com/vision/ <br/>
https://developer.foursquare.com/