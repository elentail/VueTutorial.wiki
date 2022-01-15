## 목차

1. [flask 서버 만들기](#flask-서버-만들기)
2. [코딩을 잘하고 싶어요](#coding을-잘하고-싶어요)

___

## flask 서버 만들기
### * hello.py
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
### 2.
### 3.
### 4.
### 5.
### 6.

## Coding을 잘하고 싶어요