# 실행 환경

- 우분투 16.04
- apache2.4.37
- php 7.0.32

# php 설치

```
sudo apt install --reinstall libapache2-mod-php7.0
sudo apt install php
```

# 아파치 설정
`/etc/apache2`디렉토리에서 apache2.conf파일을 관리자 권한으로 열고 맨 마지막 줄에 다음 설정을 추가했다.
```
LoadModule php7_module modules/libphp7.so
<FilesMatch \.php$>
   SetHandler application/x-httpd-php
</FileMatch>
```
그리고 나서 `sudo apache2 restart` 를 실행해서 설정을 적용하면 된다.