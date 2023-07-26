[ 시나리오 : Senario ]

기아 중고차 인증 서비스 웹 서비스를 (3티어 구조) 서비스를 HCloud에서 구축을 하고 싶습니다. 해당 페이지는 아래와 같은 기능을 하였으면 합니다.
- 유저 로그인/로그아웃 기능을 원합니다. 
- 인증된 유저는 사진을 업로드 할 수 있습니다. 
- 웹 페이지는 업로드 한 사진을 볼 수 있습니다. 

> I would like to build a 3 tier web application that can be scalable and distribute a large amount of users for Kia Certified Second Hand Car Buy Sell Web service. I really don’t know how many users I will get so the technical specification is as many as possible. 

> (1) User authentication (login / logout).

> (2) Authenticated users can upload photos.

> (3) The default page displays the latest N uploaded photos.

*********************

해당 웹 데모는 아래와 같은 레벨로 구성되어 있습니다.
> In this web demo, we will accomplish this goal through the following levels:

<br/>

(0 레벨) 하나의 단일 서버에 모든 3티어 구성 요소가 배치된 기본 버전으로, HCS (HCloud Computing Service)를 사용하여 구축되었습니다. 웹 애플리케이션은 PHP로 개발되었으며, 웹 서버로는 Apache를 사용하며, 사용자 업로드 정보를 저장하기 위해 데이터베이스로 MySQL을 사용합니다.

(1 레벨) 레벨 (0)에서 개발한 기본 버전을 기반으로 애플리케이션을 두 개 이상의 서버로 확장합니다 (HCS를 사용하여)

(2 레벨) 웹 애플리케이션의 실제 트래픽에 따라 HCS 서버가 로드밸런싱 되며 H53을 통한 도메인을 설정합니다 (HLB 및 H53을 사용하여).

<br/>

> (0) A basic version with all the components deployed on one single server using HCS (HCloud Computing Service). The web application is developed with PHP, using Apache as the web server, with MySQL as the database to store user upload information.

> (1) Based on the basic version we developed in level (0), scale the application to two or more servers (HCS).

> (2) Dynamically load balancing the actual traffic to your web application on HCS server and to apply DNS through H53 service (HLB & H53).


// Off load user uploads to H2O (Object Storage) ==> (TBD)

// Implement a cache layer between the web server and the database server ==> (TBD)



<br/>
<br/>
<br/>

**[ Level 0 ]**

이 레벨에서는 모든 구성 요소가 하나의 단일 서버 (HCS)에 배치된 기본 버전을 구축합니다. 웹 애플리케이션은 PHP로 개발되었으며, HCS 웹 서버로 Apache를 사용하며, 사용자 업로드 정보를 저장하기 위해 데이터베이스로 MySQL을 사용합니다. 여기에 코드를 준비해 두었으니 HCS 인스턴스를 시작하고 기본 구성을 수행한 다음 데모 코드를 배포하기만 하면 됩니다.

> In this level, we will build a basic version with all the components deployed on one single server (HCS). The web application is developed with PHP, using Apache as the HCS web server, with MySQL as the database to store user upload information. I have prepared code here, so you just need to launch an HCS instance, carry out some basic configurations, then deploy the demo code.

HCloud IaaS 콘솔에 로그인하고, 클라우드 서버 콘솔로 이동하세요. Centos 7.9 AMI를 사용하여 HCS 인스턴스를 시작하세요. 인스턴스가 "실행 중"이 되고 건강 상태 확인을 통과하면, HCS 인스턴스에 SSH로 접속하여 소프트웨어 종속성을 설정하고, Github에서 데모 코드를 기본 웹 서버 폴더로 다운로드하세요. 자세한 내용은 IaaS 포털 HCS 생성 및 IaaS/PaaS 리소스 접속 문서를 확인하세요.

> Login to your HCloud IaaS Console and navigate to the Cloud Server Console. Launch an HCS instance with an Centos 7.9 AMI. (For AWS, In your security group settings, open port 80 for HTTP and port 22 for SSH access). After the instance becomes “running” and passes health checks, SSH into your HCS instance to setup software dependencies and download the demo code from Github to the default web server folder. For more details, please refer to these documentations (IaaS Portal HCS Creation and IaaS/PaaS Resource Access - Firewall Request/Bastion and DBSafer (SAC/DAC) Usage Guide.

<br/>

방금 생성한 HCS 인스턴스로 SSH로 접속하세요.
> SSH into the HCS instance you've just created.

<br/>


먼저 MySQL 데이터베이스 서버를 설치합니다.
>First of all we install the MySQL database server :
```
$ sudo yum update
$ sudo yum localinstall https://dev.mysql.com/get/mysql57-community-release-el7-11.noarch.rpm
$ sudo rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2022
$ sudo yum install mysql-server
$ sudo systemctl start mysqld
```

```
$ sudo awk '/temporary password/{print $11}' /var/log/mysqld.log    # TO check initial PW 
$ mysql -u root -p
$ SET global validate_password_policy=LOW;   # Lowering PW Policy
$ ALTER user 'root'@'localhost' IDENTIFIED BY 'admin123';
```

그 다음 Apache 와 PHP를 설치합니다.
> Then we install Apache and PHP :
```
$ sudo rpm -Uvh https://mirror.webtatic.com/yum/el7/epel-release.rpm
$ sudo rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm
$ sudo yum install awscli apache2  
$ sudo yum -y install php55w php55w-opcache
$ sudo yum -y install php55w-xml php55w-mcrypt php55w-gd php55w-devel php55w-mysql php55w-intl php55w-mbstring
```

AWS SDK for PHP도 설치해야 합니다.
> Also need to install AWS SDK for PHP
```
$ sudo php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
$ sudo php -r "if (hash_file('sha384', 'composer-setup.php') === 'e21205b207c3ff031906575712edab6f13eb0b361f2085f1f1237b7126d785e826a450292b6cfd1d64d92e6563bbde02') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
$ sudo php composer-setup.php
$ sudo php -r "unlink('composer-setup.php');"
```
composer.phar를 PATH에 있는 디렉토리로 이동하여 어떤 디렉토리에서든지 간편하게 composer를 호출할 수 있도록 하세요.
> Put the composer.phar into a directory on your PATH, so you can simply call composer from any directory
```
$ sudo mv composer.phar /usr/local/bin/composer 
``` 

프로젝트의 기본 디렉토리에서 다음을 실행하여 AWS SDK for PHP를 의존성으로 설치하세요.
> Run the following in the base directory of your project to install AWS SDK for PHP as a dependency:
```
$ composer require aws/aws-sdk-php
```


아파치 웹 서버를 다시 시작합니다
> You might need to restart your Apache web server : 
```
$ sudo service httpd restart
```

그런 다음 git 리포지토리를 클론하세요.
> Then clone the git repository:
```
$ sudo yum install git
$ cd /var/www/html
$ sudo git clone https://github.com/ziojins11/webdemo.git
$ cd webdemo
```

그런 다음 데모용으로 MySQL 데이터베이스와 MySQL 사용자를 생성합니다. 이 데모에서는 데이터베이스 이름으로 "webdemo"를 사용하고, MySQL 사용자 이름으로 "user"를 사용하며, 비밀번호로 "admin123"을 사용합니다.
> Then we create a MySQL database and a MySQL user for our demo. In this demo, we use “webdemo” as the database name, and “user” as the MySQL username and "admin123" as the password.

```
$ sudo mysql -u root -p
mysql> CREATE DATABASE web_demo;
mysql> CREATE USER 'user'@'localhost' IDENTIFIED BY 'admin123';
mysql> GRANT ALL PRIVILEGES ON web_demo.* TO 'user'@'localhost';
mysql> quit
```

Github에서 클론한 코드에는 예제로 미리 채워진 데모 데이터가 포함되어 있습니다. 이 데모 데이터를 "web_demo.sql"에서 "web_demo" 데이터베이스로 가져오기 위해 다음 명령을 사용합니다. 이전 단계에서 지정한 사용자 이름인 "user"를 해당 위치에 대체해야 합니다. 비밀번호를 요청받으면 이전 단계에서 지정한 "admin"을 사용하세요.
> In the code you clone from Github, we have pre-populated some demo data as examples. We use the following command to import the demo data in web_demo.sql to the web_demo database. You need to replace "user" with the username you specified in the previous step. When prompted for a password, use the "admin" you specified in the previous step.
```
$ cd /var/www/html/webdemo
$ mysql -u user -p < web_demo.sql
```

텍스트 편집기를 사용하여 "config.php"를 열고, 해당 파일에서 위에서 언급한 "CREATE USER" 문에서 사용한 사용자 이름과 비밀번호와 일치하도록 "config.php"의 사용자 이름과 비밀번호를 변경하세요.
> Use a text editor to open "config.php", then change the username and password in config.php, matching the username and password you used in the above-mentioned "CREATE USER" statement.

```
// Database connection parameters
$db_hostname = "localhost";
$db_database = "web_demo";
$db_username = "user";
$db_password = "admin123";
```

웹 브라우저에서 "http://{HCS 인스턴스의 IP 주소}/webdemo/index.php"로 이동합니다. 이제 애플리케이션이 작동하는 것을 확인할 수 있어야 합니다. 이 레벨에서는 HCS 인스턴스를 배포하고 인스턴스를 데이터베이스 서버로 사용하는 방법을 배웠습니다.
> In your browser, browse to "http://{the ip of the HCS instance}/webdemo/index.php. You should be able to see that your application is now working. Overall, in this level, we have discovered how we deploy the HCS instance and use the instance as DB server. 

<br/>
<br/>


[ Level 1 ]

HCS 인스턴스를 생성하고 해당 인스턴스에 Apache와 PHP를 설치한 후, HLB(로드 밸런서)를 생성하고 HCS 인스턴스를 리스너(target group)에 등록합니다. HCS 웹 서버와 HLB 모두 Apache가 실행 중이므로, HTTP를 사용하여 트래픽을 HLB에 전달합니다. HLB는 이 트래픽을 리스너로 전달합니다. 이때 리스너는 이전에 생성한 HLB에 대한 것입니다. 이 리스너는 HTTP:80로 설정되어 있습니다. 그리고 HLB IP 주소에 바인딩된 H53(DNS 서비스)도 생성합니다.

>Once you've created HCS instances and installed Apache and PHP on your instances, create a HLB and register the HCS instances to the listener (target group). Since we have Apache running on those HCS web servers and HLB, you can use HTTP (forwarding traffic to HTTP:80 to the listener you've set when you've just created HLB. Also create H53 (DNS Service) that is bound to the HLB IP address.


브라우저에서 http://{HLB IP}/web-demo/index.php 로 이동해주세요. 여기서 로그인하고 사진을 업로드할 수 있어야 합니다. 이를 수행하는 동안 HCS 인스턴스의 IP 주소가 다시 로그인을 요청받지 않고 표시되어야 합니다. 또한 IP 주소가 변경되더라도 세션 ID가 동일하게 유지되는 것을 확인할 수 있어야 합니다. 이를 통해 세션 공유가 작동하며 데모가 여러 개의 서버에서 작동하는 것을 확인할 수 있습니다.

>In your browser, browser to http://{HLB IP}/web-demo/index.php. You should be able to login and upload photos. While doing this, you should be able to see the IP address of HCS instances without being asked to login again. You should also see the session id remains the same regardless of the changes in the IP address. This proves that session sharing is working, and your demo works on multiple servers.


생성한 HLB 와 연결한 3개의 웹 서버 (variable.tf 에 추가한 HCS 인스턴스)가 ROUNDROBIN 방식으로 잘 작동함을 확인할 수 있습니다. 

![스크린샷 2023-07-26 오전 10 31 02](https://github.com/ziojins11/webdemo/assets/57607580/e239af06-27a4-4da0-b901-8abc11f3153a)










