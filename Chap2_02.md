✓ 배운 내용
-------------------
### 02. Django 폼(Form)

<br>

#### 폼(Form)
* 사용자가 입력한 데이터를 서버로 전송하기 위한 방식

<br>
<br>

#### HTML Form

1️⃣ label과 input
```
<form>
    <lable>이름</lable>
    <input type="text">
</form>
```

<br>

2️⃣ for & id
* 각각의 input태그와 label태그를 묶어주기 위해서 label태그에는 for 속성, input태그에는 id 사용
```
# for & id 사용 
<form>
    <label for="title">제목</label>
    <input type="text" id="title">
</form>

# for & id 미사용
<form>
    <label>제목
        <input type="text">
    </label>
</form>
```

<br>

3️⃣ name
* 입력된 데이터를 서버로 전송할 때, 서버에서 각각의 데이터를 구분하기 위한 속성으로 name 속성이 있는 양식 요소만 값이 서버로 전달됨
```
<form>
    <label for="title">제목</label>
    <input type="text" id="title" name="title">
</form>
```

<br>

4️⃣ type
* 입력할 값에 따른 유형을 나타내는 속성
* type에 따라 사용자가 브라우저에서 값을 입력하는 형식인 위젯(widget)이 달라짐
```
# email
<label for="email">이메일</label>
<input type="email" id="email" name="email">

-------------------------------------------------------------

# password
<label for="pwd">비밀번호</label>
<input type="password" id="pwd" name="pwd">

-------------------------------------------------------------

# button
<input type="button" value="버튼입니다">

-------------------------------------------------------------

# radio
<input type="radio" id="male" name="gender" value="male">
<label for="male">남자</label><br>
<input type="radio" id="female" name="gender" value="female">
<label for="female">여자</label><br>
<input type="radio" id="other" name="gender" value="other">
<label for="other">기타</label>

-------------------------------------------------------------

# checkbox
<input type="checkbox" id="lang1" name="lang1" value="Python">
<label for="lang1">파이썬(Python)</label><br>
<input type="checkbox" id="lang2" name="lang2" value="JAVA">
<label for="lang2">자바(JAVA)</label><br>
<input type="checkbox" id="lang3" name="lang3" value="Go">
<label for="lang3">고(Go)</label><br>

-------------------------------------------------------------

# date
<label for="birthday">생년월일</label>
<input type="date" id="birthday" name="birthday">

-------------------------------------------------------------

# file
<label for="userfiles">파일선택</label>
<input type="file" id="userfiles" name="userfiles" multiple>


-------------------------------------------------------------

# submit
<input type="submit" value="전송하기"> 
```

<br>

5️⃣ form 속성
* action : 입력된 데이터를 전송할 서버의 URL을 지정하는 속성
* method : 전달 방식 지정해주는 속성
```
<form action="register" method="post">
    <label for="name">이름</label>
    <input type="text" id="name" name="name">
    <input type="submit" value="제출하기">
</form>
```

<br>

6️⃣ GET과 POST
* GET : 유저가 데이터를 입력하고 전송했을 때 URL 뒤에 쿼리 스트링 형태로 데이터를 전달하는 방식    
ㄴ 서버에서 데이터를 가져오는 요청을 보낼 때 사용     
* POST : 전송되는 URL에는 표시되지 않고 서버로 전송하는 메세지 안쪽에 데이터를 넣어서 전달하는 방식       
ㄴ 그 외에 서버의 데이터를 변경하거나 다른 로직을 수행할 때 사용    
ㄴ 민감한 데이터는 POST 방식 사용     
```
# GET
<form action="/register" method="get">
    <label for="name">이름</label>
    <input type="text" id="name" name="name">
    <label for="email">이메일</label>
    <input type="email" id="email" name="email">
    <input type="submit" value="제출하기">
</form>

# 결과 : http://www.codeit-django.com/register?name=우재&email=woojae@codeit.kr

-------------------------------------------------------------

# POST 
<form action="/register" method="post">
    <label for="name">이름</label>
    <input type="text" id="name" name="name">
    <label for="email">이메일</label>
    <input type="email" id="email" name="email">
    <input type="submit" value="제출하기">
</form>

# 결과 : http://www.codeit-django.com/register
```

<br>

-------------------------------------------------------------

<br>

#### Form 처리 과정
1️⃣ 클라이언트가 서버에 Form 양식 요청(GET방식)하고 서버가 응답하여 언바운드 폼(Unbound form)을 전달함     
2️⃣ 클라이언트가 데이터를 입력 후 전송(POST방식)     
3️⃣ 서버가 클라이언트로부터 받은 데이터와 폼을 바인딩 시켜 바운드폼(bound form) 생성       
4️⃣ 바운드폼이 유효하지 않으면 클라이언트에게 다시 폼을 입력 하라고 함     
5️⃣ 폼 데이터가 유효하다면 서버에서 로직 수행(데이터 가공, 수정, 저장 등)     
6️⃣ 작업이 끝나면 서버가 클라이언트에게 새로운 페이지로 안내함      

<br>
<br>

#### Django에서 Form 구현 (form 처리 1단게)

1️⃣ 앱 디렉토리 안에 forms.py 생성 후 모듈가져오기
```
# 프로젝트/posts/forms.py

from django import forms
```

<br>

2️⃣ 클래스 생성
```
# 프로젝트/posts/forms.py

from django import forms

class PostForm(forms.Form): # 폼 사용을 위해 상속 받아야 함
    title = forms.CharField(max_length=50, label='제목')
    content = forms.CharField(label='내용', widget=forms.Textarea)
```

<br>

3️⃣ urls.py 작성
```
# 프로젝트/posts/urls.py

from django.urls import path
from . import views

urlpatterns = [
	# path('', views.index),
	path('posts/', views.post_list, name='post-list'),
	path('posts/new/', views.post_create, name='post-create'),
	path('posts/<int:post_id>/', views.post_detail, name='post-detail'),
	# path('posts/<int:post_id>/edit/', views.post_update),
	# path('posts/<int:post_id>/delete/', views.post_delete),
]
```

<br>

4️⃣ view.py에 추가
```
#프로젝트/posts/views.py

from .forms import PostForm

def post_create(request):
    post_form = PostForm()
    return render(request, 'posts/post_form.html', {'form': post_form})
```

<br>

5️⃣ templates/posts/post_form.html 생성 후 내용 작성
```
<form> # action과 method를 작성해주지 않으면, action에는 현재 url이 들어가고 method는 get방식이 됨
    {{form.as_ul}}  # .as_ul : 폼에 각 요소들을 리스트 형식으로 렌더
    <input type="submit" value="전송">
</form>
```

<br>
<br>

#### Django에서 Form 구현 (form 처리 2단게)

1️⃣ Post 방식으로 바꿔주기
```
# templates/posts/post_form.html

<form method="post">{% csrf_token %} # csrf : 크로스 사이트 요청 위조를 방지하기 위해 사용
    {{form.as_ul}}
    <input type="submit" value="전송">
</form>
```

<br>
<br>

#### Django에서 Form 구현 (form 처리 3~4단게)

1️⃣ views.py 변경
```
# 프로젝트/posts/views.py

from django.shortcuts import render, redirect

def post_create(request):
    if request.method == 'POST':
        title = request.POST['title']
        content = request.POST['content']
        new_post = Post(
            title=title,
            content=content
        )
        new_post.save()
        return redirect('post-detail', post_id=new_post.id) # redirect : 다른 페이지로 이동시켜주는 함수
    else:
        post_form = PostForm()
        return render(request, 'posts/post_form.html', {'form': post_form})

```

<br>

-------------------------------------------------------------

<br>

#### 모델 폼(Model Form) 사용해보기
1️⃣ forms.py 수정
```
# 프로젝트/posts/forms.py

from django import forms
from .models import Post # 모델 가져오기

class PostForm(forms.ModelForm): # ModelForm 상속받기

    class Meta: # PosForm 클래스에 적용할 여러 옵션들을 넣어주는 클래스
        model = Post
        fields = ['title', 'content']
```

<br>

2️⃣ views.py도 모델 폼에 맞게 수정
```
# 프로젝트/posts/views.py

def post_create(request):
    if request.method == 'POST':
        post_form = PostForm(request.POST) # 바로 바인딩하기위해 적음
        new_post = post_form.save()
        return redirect('post-detail', post_id=new_post.id)
    else:
        post_form = PostForm()
        return render(request, 'posts/post_form.html', {'form': post_form})
```

<br>

-------------------------------------------------------------

<br>

#### Model에서 데이터 유효성 검증하기

1️⃣ field 인자로 유효성 검증하기
```
ex) 같은 제목은 저장 못하게 하기

-------------------------------------------------------------

# 프로젝트/posts/models.py

class Post(models.Model):
    title = models.CharField(max_length=50, unique=True, error_messages={'unique': '이미 있는 제목이네요!'})

-------------------------------------------------------------

# 데이터는 바로 저장하게 하지 말고 is_valid 함수를 이용해 유효성 검증 거친 후 저장시키기
# 프로젝트/posts/viess.py
def post_create(request):
    if request.method == 'POST':
        post_form = PostForm(request.POST)
        if post_form.is_valid(): # 데이터가 유효할 때만 저장
            new_post = post_form.save()
            return redirect('post-detail', post_id=new_post.id)
    # 데이터가 유효하지 않을 땐 유저가 작성한 내용을 다시 그대로 반환
    else:
        post_form = PostForm()
    return render(request, 'posts/post_form.html', {'form': post_form})
```

<br>

2️⃣ Validator로 유효성 검증하기
* Validator : 임의의 값을 받아서 내부의 기준을 충족하지 않으면 ValidationError를 발생시키는 함수
* 모델 필드의 기본 인자로 처리할 수 없는, 보다 복잡한 유효성 검사가 필요할 때 사용
* 여러 데이터모델에서 사용 가능
* django에서 제공해주는 built-in Validator말고도 나만의 Validator를 만들 수도 있음
* [참고 문서](https://docs.djangoproject.com/en/3.2/ref/validators/)
```
ex) 지정한 글자보다 적을 경우 에러 내기

-------------------------------------------------------------

# 프로젝트/posts/models.py

from django.db import models
from django.core.validators import MinLengthValidator
from .validators import validate_symbols

class Post(models.Model):
    content = models.TextField(validators=[
        MinLengthValidator(10, '너무 짧군요! 10자 이상 적어주세요.'),
        validate_symbols
    ])
    
```

<br>

3️⃣ 사용자 정의 유효성 검증하기
```
ex) 제목에 '@' 안들어가게 하기

-------------------------------------------------------------

# 프로젝트/posts/validators.py 생성

from django.core.exceptions import ValidationError

def validate_symbols(value):
    if('@' in value) or ('#' in value):
        raise ValidationError('"@"와 "#"은 포함될 수 없습니다.', code='symbol-err')

-------------------------------------------------------------

# 프로젝트/posts/models.py

from .validators import validate_symbols # 만든 모듈 추가

class Post(models.Model):
    content = models.TextField(validators=[
        MinLengthValidator(10, '너무 짧군요! 10자 이상 적어주세요.'),
        validate_symbols
    ])
```

<br>
<br>

#### Form에서 유효성 검증하기

1️⃣ field 인자로 유효성 검증하기 (데이터와 동일)
```
ex) 제목에 '@' 안들어가게 하기

-------------------------------------------------------------

# 프로젝트/posts/forms.py

from .validators import validate_symbols

class PostForm(forms.ModelForm):
    memo = forms.CharField(max_length=80, validators=[validate_symbols])

    class Meta:
        model = Post
        fields = ['title', 'content']
```

<br>

2️⃣ clean_filed name 사용하기

```
ex) 제목에 '*' 안들어가게 하기

-------------------------------------------------------------

# 프로젝트/posts/forms.py

from django.core.exceptions import ValidationError

class PostForm(forms.ModelForm):

    def clean_title(self):
        title = self.cleaned_data['title']
        if '*' in title : 
           raise ValidationError('*는 포함될 수 없습니다.')
        return title
```

<br>

-------------------------------------------------------------

<br>

#### 폼을 커스텀해서 사용해보기 

```

# 프로젝트/posts/forms.py

from django import forms
from django.core.exceptions import ValidationError
from .models import Post

class PostForm(forms.ModelForm):

    class Meta:
        model = Post
        fields = ['title', 'content']
        widgets = {
            'title': forms.TextInput(attrs={
                    'class': 'title',
                    'placeholder': '제목을 입력하세요'}),
            'content': forms.Textarea(attrs={
                    'placeholder': '내용을 입력하세요'})}

    def clean_title(self):
        title = self.cleaned_data['title']
        if '*' in title:
            raise ValidationError('* 는 포함될 수 없습니다.')
        return title

-------------------------------------------------------------

# 프로젝트/posts/templates/posts/post_form.html

# 베이스가 되는 html과 css 추가해주기 
{% extends './base.html' %}
{% load static %}

{% block css %}
    <link rel="stylesheet" href="{% static 'posts/css/post_form.css' %}">
{% endblock css %}
   ...
        <div class="editor">
            <p>{{form.title}}</p>
            {% for error in form.title.errors %}
                <p class="error">{{error}}</p>
            {% endfor %}
            <p>{{form.content}}</p>
            {% for error in form.content.errors %}
                <p class="error">{{error}}</p>
            {% endfor %}
        </div>
  
  ...
{% endblock content %}
```

<br>


