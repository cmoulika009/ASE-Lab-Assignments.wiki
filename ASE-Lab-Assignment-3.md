<html>
<head>
</head>
<body>
<h1 align="center" style="font-family:cambria;">MUSIC FOR EVERYONE</h1>
<p style="font-size: 30px"><b>Class Id:</b> 8<br/><b>Student Id:</b> 16234180<br/><b>Student Name:</b> Moulika Chadalavada</p>
<hr/>
<h3><b><u>Objective:</u></b></h3>
<p>The main aim of this tutorial is to allow user to access application with Social logins (Facebook,Google,Twitter etc.) by using <b>OAuth 2.0</b> Service. Also to develop a <b>Mashup application</b> using atleast two Web Services.</p>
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

* To do so initially developer account is created for both facebook and google plus where a _**client_id**_ and _**secret_key**_ will be generated.

* This id's are appended in Google API and Facebook API URL which used in implementing social login.

* Also the redirect URL also has to be specified, which is the destination page that is redirected once the user is logged in successfully.

* In the Login Page on clicking _**Google Plus**_ button, the google login page will pop-up to the user where he has to enter email id and password for successful login.

![Google Verification](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Google%20Verification.jpg)

* In the Login Page on clicking _**Facebook**_ button, the google login page will pop-up to the user where he has to enter email id and password for successful login.

![FB Val](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Facebook%20Validation.jpg)

<h4><u>Mashup Application:</u></h4>
* Once the user is logged in successfully he will be redirected to home page.

![Home](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Home.jpg)

* The two API's that are used here to perform Mashup are **_Alchemy News API_** and **_Spotlight Music API_**.
* The application helps in creating music playlists from Spotify based on what is happening in the news that is extracted from Alchemy.
* In the home page search button the user enter few keywords of news they are interested in. 
* This information is sent to the **_Alchemy API_** which checks the news articles that are related to these keywords and returns the titles to those articles. 
* The news titles are then parsed and inserted into **_Spotify API_** that finds songs with titles that match to each and every word in the news titles.
* For example, if the users gives keyword 'heart' and click on **Go** button then this keyword is sent to Alchemy API to fetch all the headlines related it.
* The fetched headlines are displayed in the text-area as show below.

![News Search](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Home%20News%20Search.jpg)

* The data is sent to Spotify API which reads every word in the headlines and returns the songs along with album name,artist etc. as shown below.

![Music](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Home%20Spotify%20Music.jpg)

* To add these suggested songs into Spotify playlist then the user has to click on **_Create Spotify Playlist from suggested list_** button which will be redirected to Spotify login page.

![Spotify Sign](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Creating%20Spotify%20Play%20List.jpg)

![Spotify Login](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Creating%20Spotify%20Play%20List%20Login.jpg)

* If the user logged in successfully then the displayed playlist will be added in Spotify.

![SDone](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/Creating%20Spotify%20Play%20List%20Done.jpg)

* The code quality of the scripts is performed in JSLint.

![JSLint](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-3-Mashup%20Application/Documentation/Images/JLint.jpg)
</body>
</html>