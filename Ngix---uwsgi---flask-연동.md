## 목차
0. [가상화 환경 만들기](#0-가상화-환경-만들기)
1. [flask 서버 만들기](#1-flask-서버-만들기)
2. [nginx 설치](#2-nginx-설치)
3. [uwsgi 설치](#3-uwsgi-설치)
4. [uwsgi ini 작성](#4-uwsgi-ini-작성)
5. [nginx 설정](#5-nginx-설정)
6. [nginx uwsgi 연동](#6-nginx-uwsgi-연동)
___

## 전체 구조
![구조](https://i.imgur.com/haqK19z.png)
___

## 0 가상화 환경 만들기
#### python venv 를 통해 가상화 환경
* python -m venv ./venv
* pip install flask flask-cors

## 1 flask 서버 만들기
#### hello.py
```
from flask import Flask
app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello World!"

@app.route("/meet")
def meet():
    return "Nice to meet you!"

if __name__ == '__main__':
    app.run(host='0.0.0.0')
```


## 2 nginx 설치
#### nginx 웹 서버를 설치합니다.

* sudo apt install nginx

## 3 uwsgi 설치
#### uwsgi 를 설치 합니다.
* (venv)pip install uwsgi

#### uwsgi.py 파일 생성
```
from hello import app

if __name__ == "__main__":
    app.run(host='0.0.0.0')
```

## 4 uwsgi ini 작성
####  uwsgi 데몬으로 uwsgi 애플리케이션을 사용할 수 있도록 다음과 같은 ini 파일을 작성합니다.
#### test.ini
```
[uwsgi]

module = hello
callable = app

socket = /home/user/backend/test.sock
chmod-socket = 666
vacuum = true

daemonize = /home/user/backend/uwsgi.log

die-on-term = true
venv = /home/user/backend/venv
```

## 5 nginx 설정
#### sudo vim /etc/nginx/sites-enabled/default

```
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    
    root /var/www/html;

    index index.html index.htm index.nginx-debian.html;
    server_name _;

    location / {
        try_files $uri @app;
    }

    location @app {
        include uwsgi_params;
        uwsgi_pass unix:/home/user/backend/test.sock;
    }
}
```

## 6 nginx uwsgi 연동
### uwsgi 실행 (uswgi ini 파일)

* uwsgi --ini test.ini

### nginx 재시작

* sudo systemctl restart nginx
