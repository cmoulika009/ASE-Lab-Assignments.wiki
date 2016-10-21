<BODY>
<H1 ALIGN="CENTER">Cloud Based REST Application</H1>
<p style="font-size: 30px"><b>Class Id:</b> 8<br/><b>Student Id:</b> 16234180<br/><b>Student Name:</b> Moulika Chadalavada</p>
<hr/>
<h3><b><u>Objective</u></b></h3>

The main aim of this tutorial is to develop a application with atleast two REST Service using Tomcat Server. Testing of the application is done using JUNIT. This application is used to fetch latitude & longitude from Address and Address from Latitude & Longitude.

<h3><b><u>Softwares/Tools Used</u></b></h3>

Eclipse,Java,WebStorm,JSP,HTML,CSS,Bootstrap,Tomcat Server,Mongo DB

<h3><b><u>Implementation of REST Services</u></b></h3>

Implemented 2 Rest Services to fetch **Address from Latitude&Longitude** and **Latitude&Longitude from Address**.The GUI is created in Webstrom where the Address/Latitude & Longitude is given to fetch respective details. Initially the GUI screen is displayed as below.<br/><br/>
<div align="center">
<h3><u>Address to Latitude & Longitude</u></h3>
<p><b>Screen to fetch latitude & longitude from address</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-8-RESTCloudApp/Documentation/Screen1.jpg" width="800px" height="500px">
</div>
<br/>
If the address is entered in the text field and clicks on **Get Latitude Longitude**, then the REST service is invoked using below link and based on address Latitude and Longitude is fetched by invoking **AddressConverter** class.
<p><b><i>$http.get("http://localhost:8091/RESTExample/restexample/AddressConverter/"+h);</i></b></p>

In AddressConverter class using below link Google Maps API is invoked and the JSON is fetched, and using **ObjectMapper** the JSON file is read and latitude and longitude is fetched.

<p><b><i>maps.googleapis.com/maps/api/geocode/json?address=University of Missouri Kansas City&sensor=true</i></b></p>
<div align="center">
<p><b>Screen that shows how Google Maps API is invoked</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-8-RESTCloudApp/Documentation/JavaGoogle.jpg" width="800px" height="500px"><br/><br/>
<p><b>Screen that shows the JSON file of Google API</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-8-RESTCloudApp/Documentation/JSONGoogle.jpg" width="800px" height="500px"><br/><br/>
<p><b>Screen that shows how latitude and longitude is passed to JSON Object</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-8-RESTCloudApp/Documentation/JSONScreen2.jpg" width="800px" height="500px">
</div><br/>
<p><b><i>$scope.cal={"address":data.address,"latitude":data.latitude,"location":data.location, "longitude":data.longitude};</i></b></p>
<div align="center">
<p><b>Screen that displays latitude and longitude from address</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-8-RESTCloudApp/Documentation/Screen2.jpg" width="800px" height="500px">
</div>
<div align=center>
<h3><u>Latitude & Longitude to Address</u></h3>
<p><b>Screen to fetch address from latitude & longitude</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-8-RESTCloudApp/Documentation/Screen4.jpg" width="800px" height="500px">
</div>
<br/>
If the latitude and longitude is entered in the text field and clicks on **Get Address**, then the REST service is invoked using below link and based on address Latitude and Longitude is fetched by invoking **LatLngConverter** class.
<p><b><i>$http.get("http://localhost:8091/RESTExample/restexample/LatLngConverter/"+lat+"/"+lng);</i></b></p>

In LatLngConverter class using below link Google Maps API is invoked and the JSON is fetched, and using **ObjectMapper** the JSON file is read and address is fetched.

<p><b><i>maps.googleapis.com/maps/api/geocode/json?latlng=28.6353080,77.2249600&sensor=true</i></b></p>
<div align="center">
<p><b>Screen that shows how Google Maps API invocation and JSON parsing</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-8-RESTCloudApp/Documentation/JavaLat-Addr.jpg" width="800px" height="500px"><br/><br/>
<p><b>Screen that shows the JSON file of Google API</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-8-RESTCloudApp/Documentation/JSONAddress.jpg" width="800px" height="500px">
</div><br/><br/>
<p><b><i>$scope.cal={"address":data.address,"latitude":data.latitude,"location":data.location, "longitude":data.longitude};</i></b></p>
<div align="center">
<p><b>Screen that displays latitude and longitude from address</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-8-RESTCloudApp/Documentation/Screen5.jpg" width="800px" height="500px">
</div>

<h3><b><u>JUNIT Testing</u></b></h3>
JUnit is a unit testing framework for Java programming language. JUnit has been important in the development of test-driven development. For this application the below test cases are executed.

In **CalculateTest.java** the expected values are given and the logic class file is invoked from where for given address latitude and longitude is fetched. Using **assertEquals()** the given and extracted values are compared & results are displayed.
<div align="center">
<p><b>JUNIT failure scenario for Address to Lat & Long</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-8-RESTCloudApp/Documentation/JUnitTest-1.jpg" width="800px" height="500px"><br/><br/>
<p><b>JUNIT success scenario which gives Lat & Long for given Address</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-8-RESTCloudApp/Documentation/JUnitTest-Failure.jpg" width="800px" height="500px"><br/><br/>
<p><b>JUNIT success scenario which gives Address for Lat & Long</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-8-RESTCloudApp/Documentation/JUnitTest-2.jpg" width="800px" height="500px">
</div>

<h3><b><u>MONGO DB CRUD Operations</u></b></h3>
The below link contains the CRUD operations that are performed using Mongo DB

<a href="https://github.com/cmoulika009/ASE-Lab-Assignments/wiki/MONGO-CRUD-OPERATIONS">https://github.com/cmoulika009/ASE-Lab-Assignments/wiki/MONGO-CRUD-OPERATIONS</a>

<h3><b><u>References</u></b></h3>
ASE Tutorial 8

<a href="http://stackoverflow.com">http://stackoverflow.com</a> 

<a href="http://www.tutorialspoint.com/junit/">http://www.tutorialspoint.com/junit/</a> 

<a href="https://mlab.com">https://mlab.com</a> 
