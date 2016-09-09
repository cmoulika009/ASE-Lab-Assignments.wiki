<h1 align="center">LAB ASSIGNMENT 2</h1>
_**Name: Moulika Chadalavada   
Student id: 16234180    
Class id: 8**_
***
**Objective:** 

* The main aim of this tutorial is to create a web application to find directions between two Geo-locations (auto-complete of locations) and its respective weather details using Google API and Weather Online API. 

* This application also stores the user details in local storage which are used further. This web application is mainly developed using Wireframes, Bootstrap, Angular-JS, AJAX, HTML5,CSS.

**1. Creating Wireframes for Login,Register,Home Pages using Creately**

* **Welcome Page :** This is the wireframe for welcome page from where user can either Login/Register.

![Welcome](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/WF%20Welcome.jpg)

* **Login Page:** This is the wireframe for Login page where user enters username and password and clicks Sign In button.

![WF1](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/WF%20Login.jpg)

* **Registration Page:** This is the wireframe for Registration Page where new user can register with respective details.

![WF2](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/WF%20Reg.jpg)

* **Home Page:** This is the wireframe for Home page where user can get directions and weather for source & destination points.

![WF3](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/WF%20Home.jpg)

**2. Create a web application with at least 3 pages.**

**Login: Create 2 buttons login, register.On clicking register button, page needs to transition to register page. On clicking login, it navigates to home page.**

**Register: Should have a form to take basic information from the user.**

**Home: Home page should use external web service to mark Start and End Points using Google Map Web Services and also display the weather details for both the places. Location should autocomplete feature for input.**

* The below is the welcome page of the web application where the user can either Login/Register

![Index](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Index.jpg)

* Once the user clicks on login button the page is redirected to below login page, where the user can enter username and password to sign in.

![Local1](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Local%20Login.jpg)

* If the user has not entered username and password then validation will be thrown to user to enter all the mandatory fields.

![Login Valid](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Login%20Validation.jpg)

* If the user is not yet registered then user has to click either _**Click here to register**_ link in login page or _**Register**_ button in Welcome page, then the user will be redirected to registration page.

![Reg](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Registration.jpg)

* If the user has not entered all the details in registration page then validation will be thrown to user to enter all the mandatory fields.

![Reg Val](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Reg%20Validation.jpg) 

* Once the user fills all the valid details and clicks on **_Sign me Up!_** then the user is redirected to login page.
* LocalStorage is used to store username and password details.

![Local2](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Local%20Storage.jpg)

* Once the user click **_Sign In_** button in login page after filling valid username and password, he will be redirected to below home page. Here the user can enter source and destination points to fetch weather and direction.

![Home](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Home.jpg)

* The starting and ending location fields will be autopopulated.

![Auto](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/AutoSearch.jpg)

![Dest Auto](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Dest%20AutoSearch.jpg)

* In the home page when the starting point is selected the weather details are automatically populated under _**Weather at Source**_ and similarly for destination point under _**Weather at Destination**_.

![w1](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Source%20Weather.jpg)

![w2](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Dest%20Weather.jpg)

* When the user click on **_Get Direction & Weather_** button after selecting both starting and destination points then the direction between 2 locations will be displayed on google maps.

![Direc](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Map.jpg)

* When the user wants to logout from the home page then he has to click on the navigation button which contains option _**Logout**_. If the user selects this option then he will be logged out from the account and redirected to Welcome page.

![Logout](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Logout.jpg)

* Finally quality check of JavaScript files is performed in _**JSLint**_
