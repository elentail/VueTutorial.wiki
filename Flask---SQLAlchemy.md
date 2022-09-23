## 목차
0. [postgres docker 설치](#0-postgre-docker-설치)
1. [sqlalchemy engine 설정](#1-sqlalchemy-engine-설정)
2. [sqlalchemy table class](#2-table-class)
3. [sqlalchemy table 초기화](#3-drop-create-table)
4. [sqlalchemy session 설정](#4-session-설정)
5. [backref vs back_populates](#5-backref-vs-back_populates)
6. [전체코드](#6-전체코드)




## 0. postgre docker 설치

### - docker 설치 및 실행

```
$ docker pull postgres:14.1
$ docker run -d --rm --name sr-postgres \
   -p 5432:5432 \
   -e POSTGRES_PASSWORD=POSTGRES_PASS \
   -e TZ=Asia/Seoul \
   -v /tmp/pgdata:/var/lib/postgresql/data \
   postgres:14.1
```

### - docker 접속 및 psql

```
$ docker exec -it sr-postgres /bin/bash
root$ psql -U postgres
```
### - create database

```
postgres=# CREATE DATABASE mydb WITH ENCODING 'UTF-8';
CREATE DATABASE
postgres=# \c mydb
You are now connected to database "mydb" as user "postgres".
mydb=# \dt
         List of relations
 Schema | Name  | Type  |  Owner   
--------+-------+-------+----------
 public | users | table | postgres
(1 row)

```
___

## 1. sqlalchemy engine 설정

```python
from sqlalchemy import create_engine
# echo=True for logging raw query
engine = create_engine("postgresql://postgres:POSTGRES_PASS@localhost:5432/mydb", echo=True)
```
___
## 2. table class
```python
from sqlalchemy.orm import declarative_base, relationship

Base = declarative_base()
  
class Student(Base):
  __tablename__ = "students"
  
  id = Column(Integer, primary_key=True)
  name = Column(String)
  fullname = Column(String)

  def __repr__(self):
      return "<T'infos(name='%s', fullname='%s'')>"%(self.name, self.fullname)  
      
class StudentCourse(Base):
  __tablename__ = "student_courses"
  
  id = Column(Integer, primary_key=True)
  content =Column(String)
  student_id = Column(Integer, ForeignKey("students.id"))
  student = relationship("Student")
  
rk = Student(name='RK',fullname='RoRo K');
ko = Student(name='KO',fullname='RuRu K');

c1 = StudentCourse(content='C1',student_id=1);
c2 = StudentCourse(content='C2',student_id=1);

```
___
## 3. drop create table
```python
Base.metadata.drop_all(engine)
Base.metadata.create_all(engine)
```
___
## 4. session 설정

### session 을 닫아주지 않으면 connection 이 계속증가하여 auto close 가능하게 변경

```python

from sqlalchemy.orm import sessionmaker
Session = sessionmaker(bind=engine)

@contextmanager
def session_scope():
    """Provide a transactional scope around a series of operations."""
    session = Session()
    try:
        yield session
        session.commit()
    except:
        session.rollback()
        raise
    finally:
        session.close()

with session_scope() as session:
  session.add_all([rk,ko])
  session.add_all([c1,c2])

  for row in session.query(StudentCourse).all():
    print(row.student);
```
___
## 5. backref vs back_populates
### 1. backref 
* 두 번째 테이블엔 관계를 명시해줄 필요가 없다. (relation)
* 관계를 자동으로 채워주지 않는다.

```python
class Parent(Base):
    __tablename__ = 'parent'
    id = Column(Integer, primary_key=True)
    children = relationship("Child", backref="parent")

class Child(Base):
    __tablename__ = 'child'
    id = Column(Integer, primary_key=True)
    parent_id = Column(Integer, ForeignKey('parent.id'))
```
>>> parent = Parent()
>>> child = Child()
>>> child.parent = parent
>>> print(parent.children)
[]




### 2. back_populates 
* 두 테이블에 모두 관계를 명시해주어야 한다.
* SQLAlchemy가 관계를 자동으로 채워준다.

```python
class Parent(Base):
    __tablename__ = 'parent'
    id = Column(Integer, primary_key=True)
    children = relationship("Child", back_populates="parent")

class Child(Base):
    __tablename__ = 'child'
    id = Column(Integer, primary_key=True)
    parent_id = Column(Integer, ForeignKey('parent.id'))
    parent = relationship("Parent", back_populates="children")
```

>>> parent = Parent()
>>> child = Child()
>>> child.parent = parent
>>> print(parent.children)
[Child(...)]



___
## 6. 전체코드
```python

from sqlalchemy import Column, Integer, String, DateTime, ForeignKey
from sqlalchemy import create_engine
from sqlalchemy.orm import declarative_base, relationship ,sessionmaker
from contextlib import contextmanager


engine = create_engine("postgresql://postgres:POSTGRES_PASS@localhost:5432/mydb", echo=True)
Session = sessionmaker(bind=engine)
#session = Session()

Base = declarative_base()
  
class Student(Base):
  __tablename__ = "students"
  
  id = Column(Integer, primary_key=True)
  name = Column(String)
  fullname = Column(String)

  def __repr__(self):
      return "<T'infos(name='%s', fullname='%s'')>"%(self.name, self.fullname)  
      
class StudentCourse(Base):
  __tablename__ = "student_courses"
  
  id = Column(Integer, primary_key=True)
  content =Column(String)
  student_id = Column(Integer, ForeignKey("students.id"))
  student = relationship("Student")
  
@contextmanager
def session_scope():
    """Provide a transactional scope around a series of operations."""
    session = Session()
    try:
        yield session
        session.commit()
    except:
        session.rollback()
        raise
    finally:
        session.close()
        

Base.metadata.drop_all(engine)
Base.metadata.create_all(engine)
 
rk = Student(name='RK',fullname='RoRo K');
ko = Student(name='KO',fullname='RuRu K');

c1 = StudentCourse(content='C1',student_id=1);
c2 = StudentCourse(content='C2',student_id=1);


with session_scope() as session:
  session.add_all([rk,ko])
  session.add_all([c1,c2])

  for row in session.query(StudentCourse).all():
    print(row.student);


```

참고

[]

https://planbs.tistory.com/entry/Engine%EA%B3%BC-Session-Scoped-Session

https://gungadinn.github.io/data/2019/07/09/ORM/

https://gggggeun.tistory.com/77


[django orm vs sqlalchemy]

https://ebs-integrator.com/blog/django-orm-vs-sql-alchemy/

[docker]

https://www.bearpooh.com/122
