[ Senario ]

I would like to build a web application that can be scalable and distribute a large amount of users. I really don’t know how many users I will get so the technical specification is as many as possible. 

(1) User authentication (login / logout).

(2) Authenticated users can upload photos.

(3) The default page displays the latest N uploaded photos.

***

In this demo, we will accomplish this goal through the following five levels:

<br/>

(0) A basic version with all the components deployed on one single server using HCS (HCloud Computing Service). The web application is developed with PHP, using Apache as the web server, with MySQL as the database to store user upload information.

(1) Based on the basic version we developed in level (0), scale the application to two or more servers (HCS).

(2) Off load user uploads to H2O (Object Storage).

(3) Dynamically scale the size of your server fleet according to the actual traffic to your web application (HLB).

(4) Implement a cache layer between the web server and the database server. (TBD?)

<br/>
<br/>
<br/>

**[ Level 0 ]**

In this level, we will build a basic version with all the components deployed on one single server (HCS). The web application is developed with PHP, using Apache as the HCS web server, with MySQL as the database to store user upload information. I have prepared code here, so you just need to launch an HCS instance, carry out some basic configurations, then deploy the demo code.

Login to your HCloud IaaS Console and navigate to the Cloud Server Console. Launch an HCS instance with an Centos 7.9 AMI. In your security group settings, open port 80 for HTTP and port 22 for SSH access. After the instance becomes “running” and passes health checks, SSH into your HCS instance to setup software dependencies and download the demo code from Github to the default web server folder:

SSH into the instance you've just created.

First of all we install the MySQL database server :
```
$ sudo apt-get update
$ sudo apt-get install mysql-server
$ sudo mysql_secure_installation
```

Then we install Apache and PHP :
```
$ sudo apt-get install awscli apache2 
$ sudo apt-get install php libapache2-mod-php php-mysql php-curl php-xml php-memcached php-mbstring
```

You might need to restart your Apache web server : 
```
$ sudo service apache2 restart
```

Then clone the git repository:
```
$ sudo apt-get install git
$ cd /var
$ sudo chown -R ubuntu:ubuntu www
$ cd /var/www/html
$ git clone https://github.com/ziojins11/webdemo.git
$ cd web-demo
```








