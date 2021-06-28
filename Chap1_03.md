✓ 배운 내용
-------------------
### 03. Template과 View

<br>

#### 템플릿 적용하기
1️⃣ 템플릿 디렉토리 만들기 (샌드위치 구조)    
1. 프로젝트의 앱 안에 'templates' 디렉토리 생성    
2. templates 디렉토리 안에 앱 이름과 같은 디렉토리 생성        
3. 그 안에 html 파일등 템플릿을 구성할 때 필요한 것들 넣어주기    

<br>
<br>

2️⃣ 정적 파일 디렉토리 만들기 (샌드위치 구조)
```
정적 파일(static files) : 웹 페이지를 렌더링(Rendering)하는 과정에서 필요한 추가적인 파일
```
1. 프로젝트의 앱 안에 'static' 디렉토리 생성        
2. static 디렉토리 안에 앱 이름과 같은 디렉토리 생성     
3. 그 안에 파일들 넣어주기    
ㄴ 더 이쁘게 구조화 시키기 위해 css,fonts,images 디렉토리를 만든 후 파일별로 나누어준다.     

<br>     
<br>

3️⃣ 정적 파일 사용하기 (템플릿 태그 이용)
```
템플릿 태그 : static에 있는 정적 파일을 현재 이 템플릿 파일에서 사용한다고 알려주는 것
```
1. 기존에 상대 경로로 표시되어 있던 것들을 템플릿 태그를 사용해 변경해 준다.
```
ex)
# foods(앱 이름)/templates/foods/index.html

{% load static %} # => 맨 윗줄에 추가 

<head>
# <link rel="stylesheet" href="css/styles.css"> => 아래와 같이 변경
<link rel="stylesheet" href={% static 'foods/css/styles.css' %}>
</head>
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

#### 새로운 URL 처리  (hello print)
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
<br>

#### 공식문서 코드
* 위의 코드와 다른 점은 'path('', views.index, name='index')' 를 이렇게 설정함

```
#costaurant/urls.py

from django.contrib import admin
from django.urls import path,include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('foods/',include('foods.urls')),
]
```
```
#costaurant/foods/urls.py
﻿
from django.contrib import admin
from django.urls import path
from . import views

urlpatterns = [
     path('', views.index, name='index')
]
```
```
#costaurant/foods/views.py 
﻿
from django.shortcuts import render
from django.http import HttpResponse

def index(request):
    return HttpResponse("<h2>Hello, Django!</h2>")
```

<br>
<br>

#### 공식문서 코드와 강의 코드의 차이점
* url이 다름   
ㄴ 공식문서 코드 사용 시 'http://127.0.0.1:8000/foods/'까지 써줘야 오류페이지(404)가 안 뜸, 뒤에 index 쓰면 오류   
ㄴ 강의 코드 사용 시 'http://127.0.0.1:8000/foods/index'까지 써줘야 오류페이지(404)가 안 뜸 , 뒤에 index 안 쓰면 오류

<br>

---------------------

<br>

#### render() 알아보기
* render( request, template_name, context=None, context_type=None, status=None, using=None )
* render 함수는 인자로 주어진 템플릿을 사전형(dict) 인자인 context와 결합해서 렌더링을 거친 다음 HttpResponse 객체로 반환하는 함수     
ㄴ 쉽게 말하면 인자로 넘겨주는 템플릿과 context 데이터를 합쳐서 HttpResponse 객체로 돌려주는 함수   
* 필수 인자(request, template_name)   
ㄴ request : 데이터를 요청한 요청 객체를 넘겨줌    
ㄴ template_name : 렌더링에 사용할 대상 템플릿을 명시
* 선택 인자(context, context_type, status, using)      
ㄴ context : 템플릿에 추가할 값들이 들어 있는 사전형 인자로 기본값은 None    
ㄴ content_type : 결과로 만들어 내는 문서의 유형, 기본값은 'text/html' 즉 HTML 웹 페이지    
ㄴ status : 상태 코드(Status Code) 값이며 기본값은 200(성공), 상태 코드는 클라이언트의 요청이 성공적으로 처리되었는지에 대한 정보를 주는 코드    
ㄴ using : 템플릿을 렌더하는 템플릿 엔진을 지정할 수 있는 인자, 원하는 경우 다른 템플릿 엔진을 사용하여 템플릿을 렌더링할 수 있음

<br>

---------------------

<br>

#### MVC 아키텍처와 MVT 아키텍처
1️⃣ MVT 구조 (MVC 구조를 기반으로 만들어짐)   
* Model : 데이터 구조를 만들고 데이터베이스와의 소통을 담당 
* View : 로직을 담당, Model과 Template 사이 연결, 요청이 들어오면 응답을 해주는 역할
* Template : 화면 구성 담당, 매번 바뀌는 동적인 화면을 구성  

2️⃣ 차이점
```
MVC 구조           MVT 구조 (Django)
Model       ->    Model
View        ->    Template
Controller  ->    View
```
3️⃣ Django가 MVT 라는 구조를 만든 이유
* 기존 MVC 아키텍처에서는 Controller가 중심에서 모든 요청을 맡아 처리
* MVT 아키텍처에서는 실제로 요청을 받아들이는 부분, 즉 기존의 MVC의 Controller가 했던 역할의 일부를 분리해서 Django 프레임워크가 직접 처리함
* 덕분에 개발자는 서비스에 중요한 Model, View, Template에 집중하고 나머지 모든 부분은 Django 프레임워크에 맡겨서 훨씬 편리하고 빠르게 개발할 수 있음
* 이와 같은 개발의 간편함이 Django 프레임워크가 MVT 아키텍처를 통해 추구하고자 하는 것  

<br>
