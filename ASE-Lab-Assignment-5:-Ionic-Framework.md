<BODY>
<H1 ALIGN="CENTER">Ionic Application - my@ConnectFriends</H1>
<p style="font-size: 30px"><b>Class Id:</b> 8<br/><b>Student Id:</b> 16234180<br/><b>Student Name:</b> Moulika Chadalavada</p>
<hr/>
<h3><b><u>Objective</u></b></h3>
The main aim of this tutorial is to develop a mashup application using Ionic Framework and also to write unit test cases for the developed application using Karma/Jasmine. The application should contain Login,Register and Home page.

<h3><b><u>What is Ionic?</u></b></h3>
Ionic is open source framework used for developing mobile applications. It provides tools and services for building mobile UI with native look and feel. Ionic framework needs native wrapper to be able to run on mobile devices.Ionic is front end HTML framework built on top of AngularJS and Cordova.

Ionic application can be deployed on web using **ionic serve** command. On android device using **ionic emulate android** command.

<h3><b><u>Softwares/Languages Used</u></b></h3> 

Ionic,WebStorm,Karma,Jasmine,Brackets,Angular JS, HTML, CSS

<h3><b><u>Application Description</u></b></h3> 
The application **my@ConnectFriends** is a Chat Application where user can add friends and view already existing friends. The user can call or mail or text to Friends using this application. To develop this application used **Firebase**, which is used to develop high-quality apps. We can develop cloud messaging using Firebase.

This application contains mainly Login and Registration Page, Home Page where user can manage Friends. The in-detail view of application is explained below.

<h4><b><u>Wireframes</u></b></h4> 

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/Android%20Login%20(2).jpg" alt="Android" hspace="20">

Initially the user can Login /Register from Home Page. Once the user clicks on Login button he will be redirected to Login page, where user has to enter email id or password for successful login.

**Web View:**

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/WebHome.jpg" alt="Android" height=420px width=280px hspace="20">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/WebLogin.jpg" alt="Android" height=420px width=280px hspace="30">

**Android View:**

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/Android%20Home.jpg" alt="Android" height=420px width=250px hspace="20">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/Android%20Login.jpg" alt="Android" height=420px width=250px hspace="30">

In the **login page** if the user has not entered any values or entered **invalid email id** then the validation will be thrown to user.

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/WebLoginNull.jpg" alt="Android" height=420px width=280px hspace="20">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/WebLoginInvalidEmail.jpg" alt="Android" height=420px width=280px hspace="30">

New users can register from home page or login page **(New Users Register Here)**. The user can to enter Name,Email Id,Password for successful user creation. If the user has not entered any details then validation will be thrown.

**Web View:**

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/WebReg.jpg" alt="Android" height=420px width=280px hspace="20">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/WebRegNull.jpg" alt="Android" height=420px width=280px hspace="30">

**Android View:**

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/Android%20Reg.jpg" alt="Android" height=420px width=250px hspace="20">

If the user has selected already existing email id the validation will be thrown, to select other email id.

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/WebRegExistEmail.jpg" alt="Android" height=420px width=280px hspace="20">

Once the user logs in successfully then he will be redirected to Home page where the user can search/add new friends. If the user clicks on **Add New Friends**, by entering friends details he can add new friends.

**Web View:**

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/Home.jpg" alt="Android" height=420px width=280px hspace="20">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/NewFriend.jpg" alt="Android" height=420px width=280px hspace="30">

**Android View:**

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/Android%20Hm.jpg" alt="Android" height=420px width=250px hspace="20">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/Android%20New%20Friend.jpg" alt="Android" height=420px width=250px hspace="30">


If the user clicks on Search Friends, he will be redirected to a page where all his friends list will be displayed with their availability status.Also if the user wants to get details of single user he has to click on particular friends name, where he will be redirected to a page from which he can call/message/send email to friends.   

**Web View:**

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/FriendsList.jpg" alt="Android" height=420px width=280px hspace="20">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/FriendsDtls.jpg" alt="Android" height=420px width=280px hspace="30">

**Android View:**

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/Android%20Serach.jpg" alt="Android" height=420px width=250px hspace="20">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/Android%20Each%20Friend.jpg" alt="Android" height=420px width=250px hspace="30">

In the side-menu if the user clicks on **Settings** he will be redirected to Settings page where he can either update account details or delete account. Also if the user clicks on **Logout** the session will close and he will be again redirected to home page.

**Web View:**

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/SideMenu.jpg" alt="Android" height=420px width=280px hspace="20">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/Profile.jpg" alt="Android" height=420px width=280px hspace="30">

**Android View:**

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/Android%20Menu.jpg" alt="Android" height=420px width=250px hspace="20">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/Android%20Profile.jpg" alt="Android" height=420px width=250px hspace="30">

The below are few test cases that are executed on the application using Karma.

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/TestCases.jpg" "alt="Android">

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/karma.JPG" "alt="Android">
<h3><b><u>References</u></b></h3>
ASE Tutorial-5

<a href="http://stackoverflow.com">http://stackoverflow.com</a> 

<a href="http://www.tutorialspoint.com/ionic/">http://www.tutorialspoint.com/ionic/</a>

<a href="http://ionicframework.com/">http://ionicframework.com/</a>

<a href="https://firebase.google.com/">https://firebase.google.com/</a>