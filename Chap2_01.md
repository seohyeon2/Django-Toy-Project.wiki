✓ 배운 내용
-------------------
### 01. 새로운 Django 프로젝트

<br>

#### 프로젝트 생성 및 설정 (복습)
1️⃣ 새로운 디렉토리 생성
```
~ % mkdir {디렉토리명 : django}
```
<br>

2️⃣ 새로운 디렉토리 안으로 이동 후, 가상환경 설정하기
```
~ % cd django
django % pyenv local {가상환경 이름 : django-envs}
```
<br>

3️⃣ django 프로젝트 생성
```
django % django-admin startproject {프로젝트명 : costory}
```

<br>

4️⃣ 프로젝트 디렉토리로 이동 후 VSC로 폴더 열기
```
django % cd costory
costory % code .
```

<br>

5️⃣ 시간대 변경
```
# costory/settings.py

TIME_ZONE = 'Asia/Seoul'
```

<br>

6️⃣ 앱 만들기
```
costory % python manage.py startapp {앱이름 : posts}
```

<br>

7️⃣ 만든 앱 추가하기
```
# costory/settings.py

INSTALLED_APPS = [
 'posts'
]
```

<br>

8️⃣ 데이터베이스에 반영
```
costory % python manage.py migrate
```

<br>


9️⃣ 정상적으로 작동되는지 확인해보기
```
costory % python manage.py rumserver
```

<br>

-------------------------------------------------------------

<br>

#### URL 구조 만들기
* 전체 웹 사이트의 틀(기능)이 잘 짜여질려면 URL 구조가 중요!
* URL 구조를 먼저 생각하고 기능을 구현하면 더 편함
```
#costory/urls.py에 아래와 같이 추가
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('posts.urls')),
]

-------------------------------------------------------------

#costory/posts/urls.py를 만들고 아래와 같이 추가 

from django.urls import path
from . import views

urlpatterns = [
    # path('', views.index),
    # path('posts/', views.post_list),
    # path('posts/new/', views.post_create),
    # path('posts/<int:post_id>/', views.post_detail),
    # path('posts/<int:post_id>/edit/', views.post_update),
    # path('posts/<int:post_id>/delete/', views.post_delete),
]
```

<br>
<br>

#### 모델 만들기
```
#costory/posts/models.py

from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=50)
    content = models.TextField()
    dt_created = models.DateTimeField(verbose_name="Date Created", auto_now_add=True) # 최초시간 저장
    dt_modified = models.DateTimeField(verbose_name="Date Modified", auto_now=True) # 현재시간(수정된 시간) 저장

    # 클래스명과 포스트 제목 출력
    def __str__(self):
        return self.title
```

<br>

-------------------------------------------------------------

<br>

#### 데이터 조작하기 (Shell)
```
# django shell로 이동
costory % python manage.py shell

-------------------------------------------------------------

# 모델 가져오기
> from {앱 이름: posts}.models import {클래스 이름 : Post}

-------------------------------------------------------------

# 모든 데이터 조회
> Post.objects.all()

-------------------------------------------------------------

# 데이터 추가
> Post.objects.create(
  title = '첫 포스팅',
  content = '내용적는 부분입니다.' 
)

-------------------------------------------------------------

# 데이터 수정
> post = Post.objects.get(id=1) # id대신 pk써도 됨
> post.title # 수정하고 싶은 데이터 가져오기
> post.title = '내용을 수정하였습니다.'
> post.save()
```

<br>
<br>

#### 데이터 조작하기 (관리자페이지)
```
# 관리자 계정 생성
costory % python manage.py createsuperuser
Username :
Email : 
Password : 

-------------------------------------------------------------

# 서버 실행 후 admin 페이지(http://127.0.0.1:8000/admin)에서 로그인
costory % python manage.py runserver

-------------------------------------------------------------

# 관리자페이지에서 데이터를 다루기 위해 관리자 페이지에 데이터 추가하기
# costory/posts/admin.py

from django.contrib import admin
from .models import Post

admin.site.register(Post)

-------------------------------------------------------------

# 데이터 추가
> Post.objects.create(
  title = '첫 포스팅',
  content = '내용적는 부분입니다.' 
)

-------------------------------------------------------------

# 데이터 수정
> post = Post.objects.get(id=1) # id대신 pk써도 됨
> post.title # 수정하고 싶은 데이터 가져오기
> post.title = '내용을 수정하였습니다.'
> post.save()
```

<br>

-------------------------------------------------------------

<br>

#### 포스트 목록 페이지 제작
```
#costory/posts/urls.py
from django.urls import path
from . import views

urlpatterns = [
    # path('', views.index),
    path('posts/', views.post_list),
    # path('posts/new/', views.post_create),
    # path('posts/<int:post_id>/', views.post_detail),
    # path('posts/<int:post_id>/edit/', views.post_update),
    # path('posts/<int:post_id>/delete/', views.post_delete),
]

-------------------------------------------------------------

#costory/posts/view.py

from django.shortcuts import render
from .models import Post # 데이터 가져오기

def post_list(request):
    posts = Post.objects.all() 
    context = {'posts': posts}
    return render(request, 'posts/post_list.html', context) # 데이터 전달

-------------------------------------------------------------

#costory/posts/templates/posts/base.html 생성

<!DOCTYPE HTML>
<html>
  <head>
    <meta charset="UTF-8">
    <title>Costory :: 코스토리</title>
  </head>

  <body>
    {% block post_container %}
    {% endblock post_container %}
  </body>
</html>

-------------------------------------------------------------

#costory/posts/templates/posts/post_list.html 생성

{% extends './base.html' %}

{% block post_container %}
    <h3>글 목록 페이지</h3>
    <table>
        <tr>
            <td>제목</td>
            <td>작성일</td>
            <td>수정일</td>
        </tr>
        {% for post in posts %}
            <tr>
                <td>{{post.title}}</td>
                <td>{{post.dt_created}}</td>
                <td>{{post.dt_modified}}</td>
            </tr>
        {% endfor %}
    </table>
{% endblock post_container %}
```

<br>
<br>

#### 포스트 상세 페이지 제작
```
#costory/posts/urls.py
from django.urls import path
from . import views

urlpatterns = [
    # path('', views.index),
    path('posts/', views.post_list),
    # path('posts/new/', views.post_create),
    path('posts/<int:post_id>/', views.post_detail),
    # path('posts/<int:post_id>/edit/', views.post_update),
    # path('posts/<int:post_id>/delete/', views.post_delete),
]

-------------------------------------------------------------

#costory/posts/view.py에 추가

def post_detail(request, post_id):
    post = Post.objects.get(id=post_id)
    context = {'post': post}
    return render(request, 'posts/post_detail.html', context)
-------------------------------------------------------------

#costory/posts/templates/posts/post_detail.html 생성

{% extends './base.html' %}

{% block post_container %}
	<h2>{{post.title}}</h2>
	<div>작성일 : {{post.dt_created}}</div>
	<hr>
	<div>{{post.content|linebreaksbr}}</div> # linebreaksbr : '\n'을 '<br>'로 바꿔줌
	<hr>
{% endblock post_container %}
```

<br>
<br>

#### 사이트 연결
```
# 하드코딩 방지를 위해 name 속성 쓰기

#costory/posts/urls.py

path('posts/', views.post_list, name='post-list'),
path('posts/<int:post_id>/', views.post_detail, name='post-detail'),

-------------------------------------------------------------

# 목록에서 제목 클릭 시 상세 페이지로 이동하는 코드

#costory/posts/templates/posts/post_list.html 

#<td><a href="/posts/{{post.id}}">{{post.title}}</a></td> # 하드코딩
<td><a href={% url 'post-detail' post.id %}>{{post.title}}</a></td> 


# ! 'post-detail' post.id
ㄴ 띄어쓰기로 인자 구분

-------------------------------------------------------------

# 상세 페이지에서 목록으로 이동하는 코드

#costory/posts/templates/posts/post_detail.html

#<a href="/posts/">돌아가기</a> # 하드코딩
<a href={% url 'post-list' %}>돌아가기</a>
```


<br>

-------------------------------------------------------------

<br>

#### 디자인 입히기
1️⃣ 공통되는 부분들은 '부모 템플릿'을 제작해 상속받게 하기    
```
ex)

{% extends './base.html' %}
{% load static %}
```
2️⃣ 템플릿 마다 달라져야 하는 부분들은 'Block' 처리      
```
ex)

{% block 이름 %}
{% endblock 이름 %}
```
3️⃣ img,css 같은 static 파일들은 'static' 탬플릿 태그를 이용해 처리    
```
ex)

{% block css %}
<link rel="stylesheet" href="{% static 'posts/css/post-detail.css' %}">
{% endblock css %}
```
4️⃣ 직접 파일안에 작성하는 하드코딩형태가 아닌 데이터베이스에서 데이터를 가져와 보여주기     
```
ex)

{% block content %}
    <div class="post_container">
        {% for post in posts %}
            <div class="post"><a href="{% url 'post-detail' post.id %}">         
                <h2 class="title">{{post.title}}</h2>
                <p class="date">{{post.dt_created}}</p>
                <p class="text">{{post.content|slice:":100"}}</p>
            </a></div>
        {% endfor %}
    </div>
{% endblock content %}
```

<br>