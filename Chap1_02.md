✓ 배운 내용
-------------------
### 02. Django 구조 이해하기

<br>

#### Django 프로젝트 생성하기
1️⃣ 환경 구성
1. 프로젝트가 담길 폴더 원하는 위치에 만들기
```
% mkdir codeit-django
```
2. local 환경 구축 후 확인을 위해 pyenv와 Django 버전확인      
ㄴ Chap1_01 참고    
```
% pyenv versions
% django-admin --version 
```
<br>
<br>

2️⃣ 프로젝트 생성 및 실행
1. django-admin startproject {프로젝트 이름} 으로 프로젝트 생성
```
% django-admin startproject costaurant
```
2. 아래 명령어로 생성 완료 확인
```
% ls
```
3. 아래 명령어 입력 후, 실행 해보기
```
% python manage.py runserver
```
```
인터넷 창에서 http://127.0.0.1:8000/ 입력
```

<br>     
<br>

#### runserver 더 알아보기
* '개발 서버'(Development Server)라고 말함   
* 개발 서버인 이유는 보안과 관련된 사항이나 성능을 보장하지 않는 말 그대로 확인용 서버이기 때문
* 실제 배포 시에는 개발 서버를 사용하는 것이 아닌 따로 웹 서버를 사용해서 배포해야 함 
* python manage.py runserver 명령어 뒤에 사실 {ip:port} 가 숨겨져 있음
* 아이피 주소(IP Address)는 Internet Protocol의 앞 글자를 딴 것으로 네트워크 상에서 다른 컴퓨터와 내 컴퓨터를 구별하는 일종의 주소
* 포트(Port)는 IP로 찾은 컴퓨터 내부에서 실행되고 있는 프로그램이나 서비스를 구분하는 값
* 127.0.0.1은 내 컴퓨터를 가리키는 주소

<br>

---------------------

<br> 

#### Django 프로젝트 구조 알아보기

1️⃣ Django Project 구조   
<img src="https://github.com/seohyeon2/Django-Toy-Project/blob/master/wiki_img/chap1_02_01.jpeg" width="400" height="500">
<br>  

```
Costaurant(프로젝트명)/ # Project Root(최상위 디렉토리)  
    manage.py
    db.sqlit3
    Costaurant(프로젝트명)/ # Project App
        __init__.py
        settings.py
        urls.py
        wsgi.py
```
* Project Root(최상위 디렉토리) : 프로젝트 전체 파일이 들어 있는 디렉토리
* manage.py : 하나의 Django 프로젝트를 생성하면 자동으로 만들어지는 프로젝트 관리를 위한 명령 유틸리티   
ㄴ Django 앱을 만들거나, 데이터베이스 관련 기능을 수행하거나, 개발 서버를 실행하는 등의 여러기능을 실행 가능   
ㄴ manage.py와 거의 동일한 기능을 하는 것으로 django-admin이 있음   
ㄴ 실제로 manage.py는 django-admin을 감싸서 구현한 형태로 생성한 프로젝트에 대해 설정을 해주는 몇 가지 기능이 더 들어 있는 것   
ㄴ [참고문서](https://docs.djangoproject.com/en/2.2/ref/django-admin/)   
* db.sqlit3 : Django 프로젝트의 데이터베이스 파일
* Project App : Django 프로젝트를 위한 여러 파일이 담겨 있는 디렉토리
* __init__.py : __init__.py 파일이 포함된 디렉토리를 Python의 패키지로 인식하게끔 하기 위해서 사용   
ㄴ python 3.3 이후 버전부터는 이 파일이 없어도 패키지로 인식되지만 하위 버전 호환을 위해 작성해 주는 것이 좋음   
* settings.py : Django 프로젝트의 여러 가지 설정을 담고 있는 파일   
* urls.py : Django 프로젝트로 들어온 url을 보고 알맞은 로직(View)으로 연결해주는 역할을 하는 파일   
ㄴ Django 프로젝트의 목차 같은 역할을 함    
* wsgi.py : Django와 웹서버 간 통식을 위한 프로토콜로 웹 서버와 Django 어플리케이션을 연결해주는 역할을 함   

<br>

---------------------

<br>     

#### Resualble App의 DjangoCon기준 
* 한 가지 앱은 한 가지 기능을 하고, 그 기능을 잘 수행해야 한다.
* 장고 개발자는 프로젝트를 많은 앱으로 구성하는 것을 두려워하면 안된다.
* 각각의 앱을 유연하게 작성해야 한다.
* 다른 사람에게 배포가 가능하도록 만들어야 한다.

<br>

---------------------

<br>      

#### 새로운 URL 처리  
1️⃣ VSCode로 프로젝트를 열어 앱폴더의 urls.py 로 이동   
2️⃣ 모듈 추가
```
from Django.urls import path,include
```
3️⃣ url patterns = [] 부분에 url 추가  
```
path('foods/',include('foods.urls'))
```
4️⃣ food앱에 'urls.py' 생성 후 아래와 같이 입력
```
from django.urls import path
from . import views

urlpatterns = [
    path('index/', views.index),
]
```
5️⃣ food앱에 'view.py' 수정
```
from django.shortcuts import render
from django.http import HttpResponse


def index(request):
    return HttpResponse("<h2>hello, Django!</h2>")

```
<br>

---------------------

<br>

#### 커맨드 라인 더 편하게 사용하기   
