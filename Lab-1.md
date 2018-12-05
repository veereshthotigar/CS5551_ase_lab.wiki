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


##  Login and register page.

The very first thing is to initiate the angular JS app and creating the routes for login, register, and home page.

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/logic1.PNG)

Created the login and register page along OAuth social login via facebook.

First, we have created the login page and register page which looks like,

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/login.PNG)

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/register.PNG)

then wrote the logic to save the details in HTML5 local storage and the logic is,

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/logic2.PNG)

the below screenshot illustrates the user details stored in the local storage after successful registration.

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/localStorage.PNG)

For OAuth FB sign in, we created the app in developer.facebook.com like this,

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/fbSetup1.PNG)

then we added the below logic in our app to include OAuth javascript SDK and logic to facebook login.

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/fbsetupLogic1.PNG)

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/fbsetupLogic2.PNG)

And clicking on login with facebook button a pop-up dialog appears like below,

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/fbLogin1.PNG)

## Home Page

We have created a container to show the logged in username top right corner for both normal and Facebook SignIn and also created the Logout button to allow the user to sign out from the application. 

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/Home_Page.png)

We have searched for the knowledge graph API and found google knowledge graph API. Created a Google developer account to create the API key to access the API and enabled the knowledge graph API to use In our project.

Later we have written a logic in the home page (home_controller) to make an Ajax call for the Google Knowledge Service API. From the input tag, we bound the searched text to the above API URL, the retrieved results are as shown below picture. 

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/Item%201%20details.png)

## About and Contact Pages:

We described our project details in the About HTML page, like main Goals and Objective.

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/About%202.png)

We have provided our team details and link for the GitHub repository through an image.

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/Contact%20page.png)

## Quality Check:

We have checked the quality of our code in Jslint tool at very first we found several warnings which we have fixed in the later. 

## GitHub Repository:

Created source and document folders under **CS5551_WebKrakers_LabAssignments** repository

Invited the lab partner as the collaborator and created the 3 iterations, 5 issues with 9 story points.

## Iteration 1 : 

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/Iteration%201.PNG)

## Iteration 2 : 

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/Iteration%202.PNG)

## Iteration 3 : 

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/Iteration%203.PNG)

## Burndown chart :

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/board.PNG)

## Contribution chart :

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/contribution%20chart.PNG)

## Class diagram for school library :

![](https://github.com/saisampathkumar/CS5551_WebKrakers_LabAssignments/blob/master/LabAssignment_1/documentation/library.png)

## Video Link:

https://www.youtube.com/watch?v=cGn3alpwZvU&t=1s

## References :
1. https://developers.facebook.com/apps/
2. https://developers.google.com/
3. https://www.w3schools.com/
4. https://docs.angularjs.org/api
