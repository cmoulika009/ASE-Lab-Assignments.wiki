<BODY>
<H1 ALIGN="CENTER">Mongo CRUD Operation with Amazon AWS</H1>
<p style="font-size: 30px"><b>Class Id:</b> 8<br/><b>Student Id:</b> 16234180<br/><b>Student Name:</b> Moulika Chadalavada</p>
<hr/>
<h3><b><u>Objective</u></b></h3>
The main aim of this tutorial is to develop REST services for CRUD operation in MongoDB, this REST service is used in web application which contains Admin Login, Employee Registration, Home page where admin can view list of employees and also admin can update/delete details. This application has to be deployed in Amazon AWS.

<h3><b><u>Softwares/Tools Used</u></b></h3>
Mongo DB, Amazon AWS, Eclipse, JSP, HTML, Java, CSS, Tomcat

<h3><b><u>Application Desciption</u></b></h3>

This application is mainly to perform CRUD operations in Mongo DB with REST Service. Application contains Login page where the Admin has to login with valid details. After login list of employees are **fetched** from Mongo DB and displayed on Home Screen. Admin can also **add** new employees by giving employee details. Apart from this admin can update the employee details and can delete the existing employee. This application is deployed in Amazon AWS with below WAR file . 

**WAR File:** https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Source/AWSMognoProject.war

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/AWS%20Deploy.jpg">

Once the application is deployed successfully in AWS a link is generated. Through which any one can access to the application.

**Amazon AWS Link:** http://asesampleproject.cpmgzupmmd.us-west-2.elasticbeanstalk.com/

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/AWS%20Link.jpg">

Once the link is access the user can see login page, where the admin has to login with valid email id and password as shown below. If the user has not entered any details then validation will thrown to user. Also validation will be thrown if user has not entered valid email id (Email Id doesn't contain '@'/'.')

<div align="center">
<p><b>Admin Login Screen</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/Admin%20Fill%20Login.jpg"><br/><br/>
<p><b>Validation if no details entered in Login</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/Admin%20Login.jpg"><br/><br/>
<p><b>Validation if invalid email id is entered</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/Admin%20Valid%20Email.jpg"><br/><br/>
<p><b>Login page with valid details</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/Admin%20Login%20Crct.jpg">
</div>
<br/><br/>
Once the admin is logged in successfully, the admin can view employee details which are fetched from MongoDB. So initially the connection is made to MongoDB by specifying the respective Collection Name. (**Mongo URL:** mongodb://root:password@ds057386.mlab.com:57386/aseproject). If there are no details then null values are displayed in Home screen.
<div align="center">
<p><b>Mongo DB Collection with no details</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/MLAB%20Null.jpg"><br/><br/>
<p><b>Home Screen with No Details</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/Null%20Home.jpg"><br/><br/>
</div>

To add employee details **'Click here to add new employees!!!'** has to be clicked which will redirected to employee register page. Here the admin can select all the employee details and once submits the form the details are stored in Mongo DB and the same is displayed in Home screen
<div align="center">
<p><b>Employee Registration Screen</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/Employee%20Add.jpg"><br/><br/>
<p><b>Employee Details Displayed in Home Screen</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/Fist%20Employee%20Home.jpg"><br/><br/>
<p><b>Employee Details stored in Mongo DB</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/First%20Emp%20MLab.jpg">
</div> 
<br/><br/>
Once again if the admin logout and login again, all the record in DB are displayed in Home screen.

<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/All%20Emp%20List.jpg">

Apart from adding new employees, admin can update the employee details. The updated details will be stored in Mongo DB and the same in displayed in Home Screen also.
<div align="center">
<p><b>Update Link in Home Screen</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/Update%20Emp%20Home.jpg"><br/><br/>
<p><b>Update Details Screen where Salary and Address is changed</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/Update%20Screen.jpg"><br/><br/>
<p><b>Updated details in Mongo DB</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/Update%20MLab.jpg"><br/><br/>
<p><b>Updated details in Home Screen</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/Updated%20Home.jpg">
</div> 
<br/><br/>
Admin can also delete the user from the Home screen, the deleted user is also removed from Mongo DB and the user is not displayed in Home screen.
<div align="center">
<p><b>Delete Link in Home Screen</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/Delete%20Home.jpg"><br/><br/>
<p><b>Home Screen after deleting user</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-10-AWS-Mongo_CRUD/Documentation/After%20Del%20Home.jpg"><br/><br/>
</div>

<h3><b><u>Amazon AWS Link for this application:</u></b></h3> 
<a href="http://asesampleproject.cpmgzupmmd.us-west-2.elasticbeanstalk.com/">http://asesampleproject.cpmgzupmmd.us-west-2.elasticbeanstalk.com/</a> 

<h3><b><u>Source Code:</u></b></h3> 
<a href="https://github.com/cmoulika009/ASE-Lab-Assignments/tree/master/Lab-10-AWS-Mongo_CRUD/Source">https://github.com/cmoulika009/ASE-Lab-Assignments/tree/master/Lab-10-AWS-Mongo_CRUD/Source</a> 

<h3><b><u>References</u></b></h3>
ASE Tutorial-10

<a href="http://stackoverflow.com">http://stackoverflow.com</a> 

<a href="https://mlab.com">https://mlab.com</a> 

<a href="https://aws.amazon.com/">https://aws.amazon.com/</a>

<a href="http://getbootstrap.com/">http://getbootstrap.com/</a>