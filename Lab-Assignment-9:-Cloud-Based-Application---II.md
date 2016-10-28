<BODY>
<H1 ALIGN="CENTER">Cloud Based Application- II</H1>
<p style="font-size: 30px"><b>Class Id:</b> 8<br/><b>Student Id:</b> 16234180<br/><b>Student Name:</b> Moulika Chadalavada</p>
<hr/>
<h3><b><u>Objective</u></b></h3>
Using Node.js Express Framework, the below tasks are achieved.<br/><br/>
1. Create a Private REST service that is Mashup of at least two public REST services.<br/>
2. Use this private web service in your web/mobile/hybrid application<br/>
3. Try to use a different web service and create some good use case<br/>
4. Application should have good UI/UX. <br/>

The API's which are used for Mash up are **Spofity API** and **Alchemy Data News API**.

<h3><b><u>Software/Tools Used</u></b></h3>
Webstorm, Angular JS, Node JS, HTML, CSS, Bootstrap

<h3><b><u>API's Used</u></b></h3>
Alchemy News API: Highly targeted search, trend analysis and historical access to news and blog content.
Spotify API: This API is used to fetch data from the Spotify music catalog and manage user’s playlists and saved music.

<h3><b><u>Application Description</u></b></h3>
The application is about creating Private REST Service using Mash up of two public service i.e. Alchemy News API and Spotify API. In **server.js** server is created using **http.CreateServer** and listen for requests. Request is came from browser and response is sent back to same browser. In **client.js** start 'html' (**path: '/index.html'**) file is given and the callback response is handled (**var req = http.request(options, callback);**)
<div align="center">
<p><b>Server.js where connection is started</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Start%20Server.jpg"><br/>
<p><b>Client.js which starts index.html and handles callback responses</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Client%20Index.jpg">
</div><br/>
Once the server is started, index.html has to be executed which displays below login page where the user has to enter valid details. Once the user is logged in successfully he will be redirected to home page.

<div align="center">
<p><b>Login Page</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Home.jpg"><br/><br/>
<p><b>Home Page</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Spotify%20Home.jpg">
</div>
<br/>
The two API's that are used here to perform Mashup are **_Alchemy News API_** and **_Spotlight Music API_**.This application helps in creating music playlists from Spotify based on what is happening in the news that is extracted from Alchemy.

In the home page search button the user enter few keywords of news they are interested in. This information is sent to the **_Alchemy API_** which checks the news articles that are related to these keywords and returns the titles to those articles. The news titles are then parsed and inserted into **_Spotify API_** that finds songs with titles that match to each and every word in the news titles.

The below is the API URL to which the keyword is parsed and the top news is fetched.

<u>https://gateway-a.watsonplatform.net/calls/data/GetNews?outputMode=json&start=now-1d&end=now&count=5&q.enriched.url.enrichedTitle.keywords.keyword.text=searchkey&return=enriched.url.url,enriched.url.title&apikey=secretkey</u> (secretkey: client_id ; searchkey: keyword entered in search)

* Private Rest API Call for Alchemy News API
<div align="center">
<p><b>Alchemy News API invocation from Private Rest</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/AlchemyJSON%20Code.jpg">
<p><b>JSON Output for the word search 'India'</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Capture.JPG"><br/>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/JSONParser.jpg">
</div>

For example, if the users gives keyword 'heart' and click on **Go** button then this keyword is sent to Alchemy API to fetch all the headlines related it. The fetched headlines are displayed in the text-area as show below.

<div align="center">
<p><b>Word Search to get top News from Alchemy API</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/News%20Alchemy.jpg">
</div><br/><br/>
The data is sent to Spotify API which reads every word in the headlines and returns the songs along with album name,artist etc. as shown below.

The below is the spotify API URL to which each and every word from news is sent and music album is fetched as response.

<u>https://api.spotify.com/v1/search?type=track&limit=10&q=track:keyword</u> (keyword: words that are fetched from Alchemy News)

* Private Rest API Call for Spotify API
<div align="center">
<p><b>Spotify API invocation from Private Rest</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Spotify%20JSON%20Parser.jpg">
<p><b>JSON Output</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Spotify%20JSON.jpg"><br/>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Spotify%20JSON%20Parser2.jpg">
</div>

<div align="center">
<p><b>Based on words Music Library is returned using Spotify API</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Spotify%20Results.jpg">
</div><br/><br/>
To add these suggested songs into Spotify playlist then the user has to click on **_Create Spotify Playlist from suggested list_** button which will be redirected to Spotify login page.

<div align="center">
<p><b>Spotify Sign Up/Sign In to Add Playlist</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Spotify%20Playlist%20Add.jpg">

<p><b>Spotify Login In Page to Add Playlist</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Spotify%20Login.jpg">
</div><br/><br/>
If the user logged in successfully then the displayed playlist will be added in Spotify.

<div align="center">
<p><b>Spotify Playlist is Added Successfully</b></p>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-9-Cloud-Based-App-II/Documentation/Spotify%20playlist.jpg">
</div>

<h3><b><u>References</u></b></h3>
ASE Tutorial-9

<a href="http://stackoverflow.com">http://stackoverflow.com</a> 

<a href="http://getbootstrap.com/">http://getbootstrap.com/</a>

<a href="https://developer.spotify.com/web-api/">https://developer.spotify.com/web-api/</a>

<a href="http://www.alchemyapi.com/api/newsapi">http://www.alchemyapi.com/api/newsapi</a>

<a href="https://www.youtube.com/watch?v=fPKzsPac_OU">https://www.youtube.com/watch?v=fPKzsPac_OU</a>