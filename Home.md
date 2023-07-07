[ Executive Summary ]

Request :
I would like to build a web application that can be scalable and distribute a large amount of users. I really don’t know how many users I will get so the technical specification is as many as possible. 

(1) User authentication (login / logout).

(2) Authenticated users can upload photos.

(3) The default page displays the latest N uploaded photos.

<br/>
<br/>

In this demo, we will accomplish this goal through the following five levels:

<br/>

(0) A basic version with all the components deployed on one single server using HCS (HCloud Computing Service). The web application is developed with PHP, using Apache as the web server, with MySQL as the database to store user upload information.

(1) Based on the basic version we developed in level (0), scale the application to two or more servers (HCS).

(2) Off load user uploads to H2O (Object Storage).

(3) Dynamically scale the size of your server fleet according to the actual traffic to your web application (HLB).

(4) Implement a cache layer between the web server and the database server. (TBD?)
<br/>
<br/>

***
<br/>






