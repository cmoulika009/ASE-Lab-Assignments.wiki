# Lab Assignment 2
_**Name: Moulika Chadalavada   
Student id: 16234180    
Class id: 8**_
***
**Question 1:** **Create Wireframes for Login,Register,Home Pages**

**Answer:**
* **Welcome Page :** This is the wireframe for welcome page from where user can either Login/Register.

![Welcome](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/WF%20Welcome.jpg)

* **Login Page:** This is the wireframe for Login page where user enters username and password and clicks Sign In button.

![WF1](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/WF%20Login.jpg)

* **Registration Page:** This is the wireframe for Registration Page where new user can register with respective details.

![WF2](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/WF%20Reg.jpg)

* **Home Page:** This is the wireframe for Home page where user can get directions and weather for source & destination points.

![WF3](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/WF%20Home.jpg)

**Question 2: Create a web application with at least 3 pages.**

Login: Create 2 buttons login, register.
* On clicking register button, page needs to transition to register page.
* On clicking login, it navigates to home page.

Register: Should have a form to take basic information from the user.

Home: Home page should use external web service to mark Start and End Points using Google Map Web Services and also display the weather details for both the places. Location should autocomplete feature for input.


**Answer:**
* A web application is created using BOOTSTRAP,ANGULAR-JS,HTML,CSS,AJAX.
* The below is the welcome page of the web application where the user can either Login/Register

![Index](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Index.jpg)

* Once the user clicks on login button the page is redirected to below login page.

![Login](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Login.jpg)

* If the user is not yet registered then user has to click either _**Click here to register**_ link in login page or _**Register**_ button in Welcome page.
* Then the user will be redirected to below registration page.

![Reg](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Registration.jpg)

* If the user has not entered all the details in registration page then validation will be thrown to user to enter all the mandatory fields.

![Reg Val](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Reg%20Validation.jpg) 

* If the user has not entered username and password then validation will be thrown to user to enter all the mandatory fields.

![Login Valid](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Login%20Validation.jpg)

* Once the user fills all the valid details and clicks on **_Sign me Up!_** then the user is redirected to login page where he has to enter valid Username and Password.
* LocalStorage is used to store username and password details.

![Local1](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Local%20Login.jpg)
![Local2](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Local%20Storage.jpg)

* Once the user click **_Sign In_** button in login page after filling valid username and password, he will be redirected to below home page.

![Home](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Home.jpg)

* In the home page the user can enter starting and destination point to get direction on the google map.
* Also the starting and destination point fields will be autocomplete.

![Auto](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/AutoSearch.jpg)

* Once the user gives starting and ending point both the direction and weather will be displayed.

![Weather](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-2/Documentation/Images/Weather.jpg)

* Finally quality check of JavaScript files is performed in _**JSLint**_
