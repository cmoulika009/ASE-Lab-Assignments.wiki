<BODY>
<H1 ALIGN="CENTER">Ionic Firebase Application - myFoodKart</H1>
<p style="font-size: 30px"><b>Class Id:</b> 8<br/><b>Student Id:</b> 16234180<br/><b>Student Name:</b> Moulika Chadalavada</p>
<hr/>
<h3><b><u>Objective</u></b></h3>

The main aim of this tutorial is to develop a ionic application using **Firebase**. Firebase helps to develop high-quality apps, grow user base. Each feature works independently, and they work even better together. **YSlow** Analyzer is used to analyze web pages and to improve performance based on a set of rules.

<h3><b><u>About the Application</u></b></h3>

This is food app where the login and registration of user is handled using Firebase and all the validations are also handled. Once the user logs in, in the home page the food items list is displayed and the items can be selected. The selected items are added into cart from where the user can checkout the items. The purchase can be done using Netbanking/Credit/Debit. Also in settings page the user can change mobile number, password, email, address etc. The updated details are stored in Firebase, so once again if the user logs in the updated details will be reflected. If the user selects address Geolocation plugin is used to show the exact location on Google maps.

The below is the login page, where email id and password is mandatory. If both the details are entered then the details are checked in Firebase and allows the users to login.

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/Login.png" alt="Android" height=420px width=250px>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/Firebase.png" alt="Android" width=600px height=420px hspace="20">

Validations will be thrown if email id & password is not entered. Also if invalid email id is entered or the email id is not previously registered (checked in firebase).
<div align="center">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/invalid%20email.png" alt="Android" height=420px width=250px>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/email%20not%20in%20firebase.png" alt="Android" height=420px width=250px hspace="30"></div>

<div align="center">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/Red.png" alt="Android" height=420px width=250px><br/>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/Firebase.png" alt="Android" width=720px height=450px></div>

<div align="center">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/Password%20Mandatory.png" alt="Android" height=420px width=250px>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/Email%20already%20reg.png" alt="Android" height=420px width=250px hspace="30"></div>

<div align="center">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/Menu.png" alt="Android" height=420px width=250px>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/addtoCart.png" alt="Android" height=420px width=250px hspace="30"><br/>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/Menu%20Items%20Firebase.png" alt="Android" width=720px height=450px></div>

<div align="center">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/side-menu.png" alt="Android" height=420px width=250px>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/myCartTotal.png" alt="Android" height=420px width=250px hspace="30"></div>

<div align="center">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/CHeckout.png" alt="Android" height=420px width=250px>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/CheckoutAddress.png" alt="Android" height=420px width=250px hspace="30"></div>

<div align="center">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/Settings.png" alt="Android" height=420px width=250px><br/>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/Telephone.png" alt="Android" width=720px height=450px></div>

<div align="center">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/Settings%20Address.png" alt="Android" height=420px width=250px>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/Address.png" alt="Android" height=420px width=250px hspace="30"></div>

<div align="center">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/Geolocation.png" alt="Android" height=420px width=250px>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/DeleteAdd.png" alt="Android" height=420px width=250px hspace="30"></div>

<h3><b><u>YSLOW Testing</u></b></h3>
 
The webpages are tested in YSLOW. YSlow analyzes web pages and why they're slow based on Yahoo!'s rules for high performance web sites. The grades for individual rules are computed differently depending on the rule. 

The below are the screen shots for the application.<br/>
<div align="center">
<p><b>1. YSLOW Login</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/YSlow%20Login.png" alt="Android" width=700px height=450px><br>
<p><b>2. YSLOW Registration</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/Yslow%20Reg.png" alt="Android" width=700px height=450px><br/>
<p><b>3. YSLOW Settings</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-7-IonicWithFirebase/Documentation/YSlow%20Testing.png" alt="Android" width=700px height=450px></div>

<h3><b><u>References</u></b></h3>
ASE Tutorial-7

<a href="http://stackoverflow.com">http://stackoverflow.com</a> 

<a href="https://console.firebase.google.com/">https://console.firebase.google.com/</a>

<a href="http://yslow.org/">http://yslow.org/</a>