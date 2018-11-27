# Mysql설치

codeanywhere계정에 mysql을 설치 했다. 루트계정은 `mysql -u root -p`로 들어가서 `1q2w3e`를 입력하면 된다.

# php 연동

`sudo apt-get install php-mysqlnd`로 mysqli를 다운 받고 다음과 같이 php파일을 작성한다.

```
<?php
$servername = "localhost";
$username = "root";
$password = "1q2w3e";

// Create connection
$conn = new mysqli($servername, $username, $password);

// Check connection
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}
echo "Connected successfully";
?>
```

그리고 hello.php를 접속한 화면

![connectionphpmysql](https://github.com/gwnuysw/CreditManagementForGWNUcse/blob/master/ProjectManage/Images/mysqlconnection.png?raw=true)

# 데이터 베이스와 릴레이션 스키마 생성

현재 codeanywhere mysql에 만들어 놨습니다.

```
create database Creditmanage;
use Creditmanage;

create table graduation(
 item varchar(20),
 credit int,
 PRIMARY KEY (item)
 );

create table course(
 coursecode varchar(10),
 name varchar(20),
 gaincredit int,
 item varchar(20),
 period varchar(10),
 PRIMARY KEY(coursecode),
 FOREIGN KEY(item) REFERENCES graduation(item)
 );

create table signuped(
  studentid int,
  coursecode varchar(10),
  period varchar(10),
  primary key(studentid, coursecode, period),
  foreign key(coursecode, period) references course(coursecode, period)
);

```
