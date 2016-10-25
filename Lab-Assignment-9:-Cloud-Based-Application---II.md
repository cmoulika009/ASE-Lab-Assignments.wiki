<BODY>
<H1 ALIGN="CENTER">Cloud Based Application- II</H1>
<p style="font-size: 30px"><b>Class Id:</b> 8<br/><b>Student Id:</b> 16234180<br/><b>Student Name:</b> Moulika Chadalavada</p>
<hr/>
<h3><b><u>Objective</u></b></h3>

<h4><u>Mashup Application:</u></h4>
![Server](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Start%20Server.jpg)

![Client](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Client%20Index.jpg)

* Once the user is logged in successfully he will be redirected to home page.

![Home](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Spotify%20Home.jpg)

* The two API's that are used here to perform Mashup are **_Alchemy News API_** and **_Spotlight Music API_**.
* The application helps in creating music playlists from Spotify based on what is happening in the news that is extracted from Alchemy.
* In the home page search button the user enter few keywords of news they are interested in. 
* This information is sent to the **_Alchemy API_** which checks the news articles that are related to these keywords and returns the titles to those articles. 
* The news titles are then parsed and inserted into **_Spotify API_** that finds songs with titles that match to each and every word in the news titles.
* For example, if the users gives keyword 'heart' and click on **Go** button then this keyword is sent to Alchemy API to fetch all the headlines related it.
* The fetched headlines are displayed in the text-area as show below.

![News Search](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/News%20Alchemy.jpg)

* The data is sent to Spotify API which reads every word in the headlines and returns the songs along with album name,artist etc. as shown below.

![Music](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Spotify%20Results.jpg)

* To add these suggested songs into Spotify playlist then the user has to click on **_Create Spotify Playlist from suggested list_** button which will be redirected to Spotify login page.

![Spotify Sign](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Spotify%20Playlist%20Add.jpg)

![Spotify Login](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Spotify%20Login.jpg)

* If the user logged in successfully then the displayed playlist will be added in Spotify.

![SDone](https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Spotify%20playlist.jpg)
