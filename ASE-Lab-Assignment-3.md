<html>
<head>
</head>
<body>
<h1 align="center" style="font-family:cambria;">MUSIC FOR EVERYONE</h1>
<p style="font-size: 30px"><b>Class Id:</b> 8<br/><b>Student Id:</b> 16234180<br/><b>Student Name:</b> Moulika Chadalavada</p>
<hr/>
<h3><b><u>Objective:</u></b></h3>
<p>The main aim of this tutorial is to allow user to access application with Social logins (Facebook,Google,Twitter etc.) by using <b>OAuth 2.0</b> Service. Also to develop a <b>Mashup application</b> using at two Web Services.</p>
<h3><b><u>API's Used:</u></b></h3>
<p><b>Social Login:</b> Oauth,Google API,Facebook API<br/> <b>Mash Up:</b> Spotify Music API , Alchemy News API<br/></p>
<h3><b><u>Languages/Software Used:</u></b></h3><p>WebStorm, HTML, CSS, JavaScript, Angular JS, AJAX, JLint, Bootstrap.
<h3><b><u>Application Description:</u></b></h3>

* Initially this application contains a home page where the user can either login/register.
* On clicking Login/Register button the user is redirected to Login page.

![Welcome](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Welcome.jpg)

* In the Login Page the user can either Login or Register(if he is a new User).
* The User can Login by giving UserName and Password from where he will be redirected to Home Page.
* If he is a new user the all the mandatory details under registration form has to be entered to proceed further to Home page.

![Login](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Login.jpg)

* If the user has not entered any of the mandatory details then validation will be thrown, blocking him to proceed further to Home page.


![LVal](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Login%20Validation.jpg)

<h4><u>Oauth Social Logins</u></h4>
* Apart from the above ways to validate user, he can also redirect to application using Social Logins such as Google and Facebook.

* To do so initially developer account is created for both facebook and google plus where a **client_id** and **secret_key** will be generated.

* This id's are appended in Google API and Facebook API URL which used in implementing social login.

* Also the redirect URL also has to be specified, which is the destination page that is redirected once the user is logged in successfully.

* In the Login Page on clicking _**Google Plus**_ button, the google login page will pop-up to the user where he has to enter email id and password for successful login.

![Google Verification](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Google%20Verification.jpg)

* In the Login Page on clicking _**Facebook**_ button, the google login page will pop-up to the user where he has to enter email id and password for successful login.

![FB Val](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Facebook%20Validation.jpg)

![Home](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Home.jpg)

![News Search](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Home%20News%20Search.jpg)

![Music](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Home%20Spotify%20Music.jpg)

![Spotify Sign](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Creating%20Spotify%20Play%20List.jpg)

![Spotify Login](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Creating%20Spotify%20Play%20List%20Login.jpg)

![SDone](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Creating%20Spotify%20Play%20List%20Done.jpg)

</body>
</html>