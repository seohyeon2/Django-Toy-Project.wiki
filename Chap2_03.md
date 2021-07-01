✓ 배운 내용
-------------------
### 03. 다양한 상황 대처하기

<br>

#### 저장된 데이터가 없다면
* 데이터가 없다는 걸 UI로 알려주기
* if 사용
```
ex) 아직 저장된 글이 없다면?

# 프로젝트/posts/templates/posts/post_list.html

{% if posts %}
    # 게시글이 있을 때 작동할 코드 적기
{% else %}
    # 게시글이 없을 때 작동할 코드 적기
{% endif %}
```

<br>

-------------------------------------------------------------

<br>

#### 가져올 데이터가 존재 하지 않는다면
* Http404 오류를 내어 알려주기
* try 사용하거나 장고가 제공하는 get_object_or_404 사용 
```
ex) pk가 1000인 데이터가 없다면?

# 프로젝트/posts/views.py

-------------------------------------------------------------

# try 사용
from django.http import Http404

def post_detail(request, post_id):
    try:
        post = Post.objects.get(id=post_id)
    except Post.DoesNotExist:
        raise Http404()

    context = {'post': post}
    return render(request, 'posts/post_detail.html', context)

-------------------------------------------------------------

# get_object_or_404()사용

from django.shortcuts import render, redirect, get_object_or_404

def post_detail(request, post_id):
    post = get_object_or_404(Post, id=post_id)
    context = {'post': post}
    return render(request, 'posts/post_detail.html', context)
```

<br>

-------------------------------------------------------------

<br>

#### 테스트 데이터 추가하는 법
* 시딩(seeding) : 사용할 데이터를 데이터베이스에 추가하는 것    
ㄴ 테스트에 필요한 데이터 준비, 초기 데이터를 입력해야 하는 경우에 유용   
ㄴ 'seed_file'은 JSON, XML 파일 사용 가능   
* dumpdata 사용
* 많은 데이터가 필요할 땐, django-seed 사용 
ㄴ django-seed는 유효성검증을 거치지 않기 때문에 유효성검증을 해야한다면 지양 
```
ex) 한개의 데이터 추가해보기

-------------------------------------------------------------

# 프로젝트 폴더에 json 파일 만들기 
프로젝트 % python manage.py dumpdata {모델명 : posts} > { 파일명과 이름 : posts_data.json}

-------------------------------------------------------------

# posts_data.json 들여쓰기 하는 법
프로젝트 % python manage.py dumpdata posts --indent=2 > posts_data.json

-------------------------------------------------------------

# json 데이터를 데이터베이스에 넣어주기
프로젝트 % python manage.py loaddata posts_data.json

```
```
ex) 여러개의 데이터 추가해보기

-------------------------------------------------------------

# Django-seed 설치
프로젝트 % pip install Django-seed

-------------------------------------------------------------

# Django-seed 추가

# 프로젝트/프로젝트/settings.py

INSTALLED_APPS = [
    # 추가
    'django_seed',
]

-------------------------------------------------------------

# seed 데이터 추가
프로젝트 % python manage.py seed posts --number={추가하고 싶은 개수 :50}

```

<br>

-------------------------------------------------------------

<br>

#### 유효성 검증을 뒤늦게 추가한 경우
* 함수 작성 후 장고셸에서 사용
```
ex) 뒤늦게 문자열에 '&'를 넣으면 안된다는 것을 추가했다면

-------------------------------------------------------------

# 프로젝트/posts/validate_data.py 생성

from .models import Post

def validate_post():
    # 1. 모든 포스트 데이터 가져오기
    posts = Post.objects.all()

    # 2. 각각의 포스트 데이터를 보면서 내용안에 '&'가 있는지 체크하기
    for post in posts:
        if '&' in post.content:
            print(post.id, '번 글에 &가 있습니다.')

            # 3. 만약 '&'가 있다면 해당 '&'를 삭제처리
            post.content = post.content.replace('&', '')

            # 4. 데이터 저장하기
            post.save()

        # django-seed의 오류 잡기(처음 글을 작성한 시간보다 수정일이 과거일 경우 현재 시간으로 수정)
        if post.dt_modified < post.dt_created:
            print(post.id, '번 글의 수정일이 생성일보다 과거입니다.')
            post.save()

-------------------------------------------------------------

# Shell 입장

프로젝트 % python manage.py shell

-------------------------------------------------------------

# validate_post() 추가 후 실행

> posts.validate_data import validate_post()
> validate_post()
```

<br>

-------------------------------------------------------------

<br>

#### 페이지네이션(Pagination) 알아보기
* Django에서 제공하는 Pagination 사용
* [공식 문서](https://docs.djangoproject.com/en/2.2/topics/pagination/)
```
# Shell 입장

프로젝트 % python manage.py shell

-------------------------------------------------------------

# Paginator 가져오기

> from django.core.paginator import Paginator

-------------------------------------------------------------

# 모든 데이터 가져온 후 개수 알아보기

> from posts.models import Post
> posts = Post.objects.all()
> posts.count()

-------------------------------------------------------------

# 가져온 데이터로 페이지네이션 구현하기

# 각 페이지에 6개만 보여주기
> pages = Paginator(posts,6)

# 1이상 10미만의 페이지 만들기
> pages.page_range
> range(1,10)

# 1페이지 가져온 후 리스트 출력
> page = pages.page(1)
> page.object_list

# 현재 페이지의 다음 페이지가 존재하는지 알아보기 ( 있다면 True, 없다면 False)
> page.has_next()

# 현재 페이지의 이전 페이지가 존재하는지 알아보기 ( 있다면 True, 없다면 False)
> page.has_previous()

# 현재 페이지의 다음 페이지 번호 알아보기
> page.next_page_number()
```

<br>
<br>

#### 페이지네이션(Pagination) 구현하기

1️⃣ views.py 수정
```
# 프로젝트/posts/views.py

from from django.core.paginator import Paginator

def post_list(request):
    posts = Post.objects.all()
    paginator = Paginator(posts, 6)
    curr_page_number = request.GET.get('page')
    if curr_page_number is None:
        curr_page_number = 1
    page = paginator.page(curr_page_number)
    return render(request, template_name, {'page': page})
```
<br>

2️⃣ post_list.html 수정
```
# 프로젝트/posts/templates/posts/post_list.html

{% extends './base.html' %}
{% load static %}

{% block css %}
    <link rel="stylesheet" href="{% static 'posts/css/post_list.css' %}">
{% endblock css %}

{% block logo_text %}
    <div id="header">
        <div class="container">
            <h1><img src="{% static 'posts/images/headertxt.png' %}"></h1>
        </div>
    </div>
{% endblock logo_text %}

{% block content %}
    <div class="btn_post">
        <a href="{% url 'post-create'%}">글쓰기</a>
    </div>
    {% if page.object_list %} # 수정
        <div class="post_container">
            {% for post in page.object_list %} # 수정
                <div class="post"><a href="{% url 'post-detail' post.id %}">         
                    <h2 class="title">{{post.title}}</h2>
                    <p class="date">{{post.dt_created}}</p>
                    <p class="text">{{post.content|slice:":100"}}</p>
                </a></div>
            {% endfor %}
        </div>
        <div class="paginator">
            {% if page.has_previous %}
                <a href="?page=1" class="first">first</a>
                <a href="?page={{page.previous_page_number}}" class="prev">prev</a>
            {% endif %}
        
            <span class="page">
                <p>{{page.number}} of {{page.paginator.num_pages}}</p>
            </span>

            {% if page.has_next %}
                <a href="?page={{page.next_page_number}}" class="next">next</a>
                <a href="?page={{page.paginator.num_pages}}" class="last">last</a>
            {% endif %}
        </div>
    {% else %}
        <div class="blank">
            <p>보여줄 글이 없어요.<br>첫 글을 작성해보면 어떨까요?</p>
        </div>
    {% endif %}
{% endblock content %}
```

<br>