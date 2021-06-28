✓ 배운 내용
-------------------
### 03. Model

<br>

#### 모델 작성하기
1️⃣ models.py에 작성
```
# 프로젝트/앱/models.py

from django.db import models

class Menu(models.Model):
    name = models.CharField(max_length=50)
    description = models.CharField(max_length=100)
    price = models.IntegerField()
    img_path = models.CharField(max_length=255)

    def __str__(self):
        return self.name
```

<br>

2️⃣ 모델 만들기
```
# 터미널에서 프로젝트 루트에서 다음과 같은 코드 치기

python manage.py make migrations
```

3️⃣ 모델 적용하기
```
python manage.py migrate
```

<br>     
<br>

#### 모델 작성 순서 정리
1. 사용할 데이터 확인
2. 데이터 모델링
3. 데이터에 맞는 field 작성
4. 모델 생성 or 변경
5. 장고에 반영


<br>     
<br>

#### 필드 더 알아보기
* 필드(Field) : 데이터 테이블에서의 열(column), 즉 데이터의 속성을 의미    
* CharField : 제한된 길이의 문자열을 위한 필드
* IntegerField : 정수 값을 위한 필드이며 -2147483648 부터 2147483647 범위를 지원
* BooleanField : Boolean 값을 위한 필드
* DateField : 파이썬의 datetime.date 객체 형태로 표시되는 날짜 필드
* DateTimeField : 파이썬의 datetime.datetime 객체 형태로 표시되는 날짜 필드
* EmailField : CharField의 하위 클래스로 문자열이 이용 가능한 이메일 주소인지 EmailValidator를 통해 확인함 
* FileField : 파일 업로드를 위한 필드
* ImageField : FileField를 상속하여 구현되는 파일 업로드를 위한 필드
* GenericIPAddressField : IP 주소를 체크를 하는 필드 
* JSONField : JSON 파일을 위한 필드 (django 3.1 버전 이상부터 지원) 
* FilePathField : 특정 폴더의 파일 패스를 표현하는 필드 
* URLField : URL을 위한 필드
* [공식 문서](https://docs.djangoproject.com/en/3.1/ref/models/fields/#django.db.models.Field.default)

<br>

---------------------

<br> 

#### Migration
* 모델(Model)의 변경 사항 즉 Django 프로젝트의 데이터 구조 변경 사항을 관리하기 위한 Django만의 관리 방법
* Django의 ORM(Object-Relational Mapping)을 통해 진행

<br>
<br>

#### Migration 명령어
1️⃣ makemigrations : 모델의 변경 사항을 인식해서 새로운 마이그레이션 만듬, 이때 마이그레이션은 각 앱 디렉토리 내 migrations 디렉토리 안쪽에 생성
```
python manage.py makemigrations
```

<br>

2️⃣ migrate : 생성된 최신 버전의 마이그레이션을 데이터베이스에 반영
```
python manage.py migrate

# 이전 마이그레이션으로 되돌리기
python manage.py migrate {앱 이름} {되돌릴 마이그레이션 번호}
```

<br>

3️⃣ showmigrations : 현재 프로젝트의 모든 마이그레이션과 반영 상태 나타냄
```
python manage.py showmigrations

# 특정 앱만 보고 싶을 때
python manage.py showmigrations
```

<br>

4️⃣ sqlmigrate : 인수로 넘겨준 마이그레이션이 ORM을 통해 변경된 SQL문을 출력, 모델이 의도한 대로 sql문으로 변경되어 반영됐는지 확인 가능
```
python manage.py sqlmigrate {앱 이름} {마이그레이션}
```

* [공식 문서](https://docs.djangoproject.com/en/2.2/topics/migrations/)

<br>

---------------------

<br> 

#### Django shell로 데이터 조작하기
1️⃣ shell 열기
```
python manage.py shell
```

<br>

2️⃣ 모델 불러오기
```
from {앱이름.models} import {클래스명}

ex)
from foods.models import Menu
```

<br>

3️⃣ 데이터 저장하기(Create)
```
# 데이터베이스에 데이터 저장하기
{model}.objects.create({필드명}={값})

ex)
Menu.objects.create(name="코딩에 빠진닭",....)
```

<br>

4️⃣ 데이터 조회하기(Read)
```
# 모든 데이터 조회하기
{model}.objexts.all() 

ex)
Menu.objects.all()

-

# 세부 데이터까지 조회하기
{model}.objexts.all().values() 

ex)
Menu.objects.all().values()

-

# 하나 데이터 조회하기
{model}.objects.get(field=value)

ex)
Menu.objects.get(id=1)

-

# 조건에 맞는 여러 데이터 조회하기
{model}.objects.filter(field=value)

ex)
Menu.objects.filter(name__contains="코")
Menu.objects.filter(price__range=(2000,10000))

-

# 정렬해서 데이터 조회하기
{model}.objects.order_by('field_1', '-field_2')

ex)
#오름차순
Menu.objects.order_by('price')
#내림차순
Menu.objects.order_by('-price')

-

# 데이터 개수 세기
{model}.objects.count()

-

# 특정 조건을 제외한 데이터 조회하기
{model}.objects.exclude(field=value)
```

<br>

5️⃣ 데이터 수정하기(Update)
```
data = {model}.objects.get(id=1) # 가져오기
data.name = 'Woojae' # 수정
data.save() # 저장
```

<br>

6️⃣ 데이터 삭제하기(Delete)
```
data = {model}.objects.get(id=3) # 가져오기
data.delete() # 삭제
```

* [공식 문서](https://docs.djangoproject.com/en/2.2/ref/models/querysets/)

<br>

---------------------

<br> 

#### 데이터를 추가하는 방법
1️⃣ Django Shell 이용
2️⃣ 관리자 도구 사용하기

<br>
<br>

#### 관리자 도구 사용하기
1️⃣ 관리자 계정 생성하기
```
python manage.py createsuperuser
Username:
Email address:
Password:
```

<br>

2️⃣ 관리자 페이지 사용하기
```
# 서버 실행
python manage.py runserver

# 관리자 페이지 접속
localhost:8000/admin

# 로그인
```

<br>

3️⃣ 관리자 페이지에 모델 추가
```
# 프로젝트/앱이름/admin.py

from {모델명} import {클래스} 
admin.site.register(클래스)
```

<br>

---------------------

<br> 

#### 하드코딩(HardCoding)
* 소스 코드안에 데이터가 직접 입력되어 있는 코딩 형태
* 데이터 유실 위험 & 유지보수 어려움

<br>
<br>

#### 하드코딩 없애보기
1️⃣ 데이터베이스 안에 있는 데이터 보내주기
```
# 프로젝트/앱이름/views.py

from .models import Menu

def index(request):
    context = dict()
    today = str(datetime.today().date())
    menus = Menu.objects.all()
    context['date'] = today
    context['menus'] = menus
    return render(request, 'foods/index.html', context)
```

<br>

2️⃣ 가져온 데이터를 이용해 동적으로 처리해주기
```
# 프로젝트/앱이름/templates/앱이름/index.html

...
{% block food-container %}
  {% for menu in menus %}
    <div class="food">
      <img src={% get_static_prefix %}{{menu.img_path}} width="300" height="200" />
      <div class="info">
        <h3>{{menu.name}}</h3>
        <P>{{menu.description}}</p>
        <a href="#">메뉴 보기</a>
      </div>
    </div>
  {% endfor %}
{% endblock food-container %}
...
```

<br>
<br>

#### 더 간단하게 나타내보기
1️⃣ urls.py 수정
```
# 프로젝트/앱이름/urls.py

from django.urls import path
from . import views

urlpatterns = [
    path('menu/', views.index),
    path('menu/<int:pk>/', views.food_detail),
]
```

2️⃣ views.py 수정
```
# 프로젝트/앱이름/views.py

from .models import Menu

def food_detail(request, pk):
    context = dict()
    menu = Menu.objects.get(id=pk)
    context["menu"] = menu
    return render(request, 'foods/detail.html', context=context)
```

<br>

3️⃣ index.html 수정
```
# 프로젝트/앱이름/templates/앱이름/index.html

...
{% block food-container %}
  {% for menu in menus %}
    <div class="food">
      <img src={% get_static_prefix %}{{menu.img_path}} width="300" height="200" />
      <div class="info">
        <h3>{{menu.name}}</h3>
        <P>{{menu.description}}</p>
        <a href="menu.id">메뉴 보기</a>
      </div>
    </div>
  {% endfor %}
{% endblock food-container %}
...
```
