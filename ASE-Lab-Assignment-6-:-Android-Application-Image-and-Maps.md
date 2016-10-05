<BODY>
<H1 ALIGN="CENTER">Android Application - Image and Maps</H1>
<p style="font-size: 30px"><b>Class Id:</b> 8<br/><b>Student Id:</b> 16234180<br/><b>Student Name:</b> Moulika Chadalavada</p>
<hr/>
<h3><b><u>Objective</u></b></h3>
The main aim of this tutorial is to develop a android application that contains Signup page with basic details such as  First name, Last name, Image, Address etc.Image should be populated by using Camera or Gallery.Address should be populated using Location Manager. After Signup the home page should have a Map with Custom Marker i.e image from Signup form at current location.

<h3><b><u>Software's/API Used</u></b></h3> 
Google Maps API, Android Studio

<h3><b><u>Application Description</u></b></h3> 

The application Location@Image basically contains Login,Registration and Home page. In the Login page the user can Login by giving Email-id and Password.

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-6-Android-Picture-and-Map/Documentation/Images/Android%20Icon.png" alt="Android" height=420px width=250px hspace="20">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-6-Android-Picture-and-Map/Documentation/Images/Login%20Page.png" alt="Android" height=420px width=250px hspace="30">

If the user doesn't have account then he has to click on **'Click here to register'** link, which will be redirected to registration page. In the registration page the user can upload image from Camera/Library and he has to enter all the details such as Name,Email,Password,Address. If the user clicks on profile icon then the options Take Photo/Choose from Library options will be given to user.

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-6-Android-Picture-and-Map/Documentation/Images/Reg%20Page.png" alt="Android" height=420px width=250px hspace="20">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-6-Android-Picture-and-Map/Documentation/Images/Image%20Options.png" alt="Android" height=420px width=250px hspace="30">

If the user selects **Take Photo** then he can capture image using Camera as show below and the same will be stored in Local Storage also. 

_**Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);**_

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-6-Android-Picture-and-Map/Documentation/Images/Capture-1.png" alt="Android" height=420px width=250px  hspace="20">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-6-Android-Picture-and-Map/Documentation/Images/Capture-2.png" alt="Android" height=420px width=250px hspace="30">

Once the image is captured it will be displayed in Sign Up page as shown below.

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-6-Android-Picture-and-Map/Documentation/Images/Reg%20Cap%20View.png" alt="Android" height=420px width=250px hspace="20">

If the **Choose from Library** is opted then the image can be selected from Gallery as shown below.

_**Intent intent = new Intent(Intent.ACTION_PICK,android.provider.MediaStore.Images.Media.EXTERNAL_CONTENT_URI);**_

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-6-Android-Picture-and-Map/Documentation/Images/Gallery.png" alt="Android" height=420px width=250px hspace="20">
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-6-Android-Picture-and-Map/Documentation/Images/Gallery-1.png" alt="Android" height=420px width=250px hspace="30">

The selected image from Gallery will be displayed on signup page as shown below.
 
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-6-Android-Picture-and-Map/Documentation/Images/Gallery%20Reg.png" alt="Android" height=420px width=250px hspace="20">

Once Image is selected either by using Camera/Gallery, then all the details such as Name,Email,Password and Address has to be entered before clicking on **'Sign Up'**. Once Sign Up button is clicked then it will be redirected to Home page that contain Google Map with Marked location that is entered in Address field during Signup. Also at the marker the image that is selected during registration will be displayed as shown below. Location Manager is used to display the selected address on Google Maps based on Latitude and Longitude of the Address.

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-6-Android-Picture-and-Map/Documentation/Images/Maps%20Location-1.png" alt="Android" height=420px width=250px hspace="20">
