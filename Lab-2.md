## Team Details:

### Member 1:

**Name** : Veeresh M Thotigar
 
**Class ID**: 53

**Mail Id**: vmt9mm@mail.umkc.edu

### Member 2:

**Name**: Sai Sampath Kumar Raigiri

**Class Id**: 41

**Mail Id**: srtwr@mail.umkc.edu

### **Professor**: Yug Yung Lee

### **Course**: CS5551-Advanced Software Engineering

# Part 1 Android Application:

### Assignment Objective:

1. Create a <strong>Android Application</strong> with <strong>Login and Registration</strong> activities by using any <strong>cloud services</strong>.

2. Using any <strong>Machine Learning API</strong> create an activity in the <strong>Home Page</strong>.

3. Using any <strong>Smart Phone hardware features</strong> create an activity in the same <strong>Home Page</strong>

## Creation of Android Application : 

Firstly we created a project in the Firebase to generate the key 

<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/Creation%20of%20FireBase%20Project.PNG" width="640px" height="360px">

Then we Created an <strong>Android Application</strong> in the <strong>Android Studio</strong> named <strong>MIXED APP</strong> with Login and Registration Activities. Using Application Package name we have generated JSON File in the FireBase Website which is being added in the "app" folder of the application. The following picture describes the downloading option to download JSON File for the application.

<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/Creation%20of%20Json%20Package.PNG" width="640px" height="360px">

We have added the dependencies provided by the FireBase website in the Project Build Gradle file of the Application.

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/Updating%20the%20dependencies%20in%20project%20build%20gradle%20file.PNG)

Later on, we added Google FireBase Packages and Plugins to the App Build Gradle file of the Application.

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/Added%20Packages%20and%20Google%20plugins%20in%20Build%20App%20file.PNG)

## Activities Creation:

We have created the following activities in the application

1. LoginActivity
2. RegisterActivity
3. HomeActivity
4. FlashLightActivity
5. CameraActivity

### Login Activity:

<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/Login%20Page.png" height="640px" width="360px">

### Home Activity:

<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/Home%20Page.png" height="640px" width="360px">

### Registration Activity:

<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/Registration%20Page.png" height="640px" width="360px">

### Camera Activity:

<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/Camera%20Page.png" height="640px" width="360px">

### TorchLight Activity:

<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/Torch%20Light%20Page.png" height="640px" width="360px">

## Application Development:

### Login Activity:

By including the FireBase Authentication packages provided by the FireBase we have used signWithEmailAndPassword method to login into the application by checking the credentials present in the database using if condition.

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/Login%20Authentication.PNG)

### Registration Activity:

Similarly, we have used the createUserWithEmailAndPassword method from the Authentication Packages to register the user into the Application.

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/Registration%20Authentication.PNG)

The following picture represents the number of users registered into the application.

<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/Users%20Registered.PNG" width="640px" height="360px">

### Home Activity:

We have used Intent method available in the Android content Package to navigate/redirect from one activity to another activity.

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/Intent%20Method%20to%20redirect%20from%20one%20activity%20to%20another.PNG)

### Camera Activity:

The main feature of this application to detect text from the image and display it.

<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/Image%20to%20text%20Converter%20page.png" height="640px" width="360px">

We have created a method named textDetect to detect the text present in the image using FireBaseVisionImage class which are present in the FireBaseVision Package.

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/Text%20Detector.PNG)

similarly, we have created a method named processText to processed text and output the text using Toast.

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/Text%20Generator.PNG) 

### Torch Activity:

The Second most feature we have created in this application is to use the torch light feature of the Smartphone and switch it ON and OFF. The following picture describes the code which checks the availability of the FlashLight in the device.

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/checking%20the%20Availability%20of%20flash%20and%20status%20of%20toggle%20button.PNG)

The Following pictures describe the code which toggles the flashlight.

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Android%20Application/switching%20the%20flashlight.PNG)

# Part 2 Hybrid Application:
Created an IOnic application using tabs boiler plate.
Below is how app.module.ts looks
![module](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Hybrid%20Application/one.PNG)

tabs.html looks like this,
![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Hybrid%20Application/two.PNG)

1. Create an ionic App with at least two API features used in it.
  * Used api.foursquare to get comments
   ![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Hybrid%20Application/three.PNG)
  * Used Google text identification.
   ![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Hybrid%20Application/four.PNG)

2. To write At least three unit-test cases depending on our application.
![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Hybrid%20Application/Home%20Page%203%20Test%20Cases%20Code%201.PNG)

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Hybrid%20Application/Home%20Page%203%20Test%20Cases%20Code%202.PNG)

Output
![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Hybrid%20Application/Karma%20Executed%20Output.PNG)

3. To use one of the Cordova plugins. 
   Used barcode plugin,
![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_2/Documentation/Hybrid%20Application/five.PNG)

## Video Links:

### Ionic demonstration :

https://youtu.be/HiamnNYFhzk

### Android demonstration :
1. Code Explanation:

https://youtu.be/7oUxpH0Cwoc

2. Execution of Android Application:

https://www.youtube.com/watch?v=_jinUsbB944

3. Execution of torch in Android Application:

https://www.youtube.com/watch?v=2nIxp4EeWgY


## References :

https://developers.google.com/

https://ionicframework.com/docs/