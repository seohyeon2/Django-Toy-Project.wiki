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

2️⃣ 정적 파일 디렉토리 만들기 (샌드위치 구조)
```
정적 파일(static files) : 웹 페이지를 렌더링(Rendering)하는 과정에서 필요한 추가적인 파일
```
1. 프로젝트의 앱 안에 'static' 디렉토리 생성        
2. static 디렉토리 안에 앱 이름과 같은 디렉토리 생성     
3. 그 안에 파일들 넣어주기    
ㄴ 더 이쁘게 구조화 시키기 위해 css,fonts,images 디렉토리를 만든 후 파일별로 나누어준다.     
  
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

#### 샌드위치 구조를 사용하는 이유
* 샌드위치 구조를 사용하지 않으면 같은 이름의 파일이 있을 시, 앱끼리 충돌이 일어날 수 있음

<br>

---------------------

<br> 

#### Template Language
1️⃣ 템플릿 변수   
* 우리가 지정한 데이터로 변환
* view에서 넘겨 받은 값으로 변환    
* {{ 변수명.속성 }}

<br>
       
2️⃣ 템플릿 태그      
* 템플릿 작성에 로직을 사용    
* {% 태그 %} {% end 태그 %}      

<br>
        
3️⃣ 템플릿 필터     
* 템플릿 변수를 특정 형식으로 변환   
* {{ 변수명|필터 }}  
     
<br>
       
4️⃣ 템플릿 주석    
* 템플릿 언어의 주석처리를 담당       
* {# 주석 #} 

<br>

#### Template Language 더알아보기
* [공식 문서](https://docs.djangoproject.com/en/3.2/ref/templates/builtins/)

<br>

---------------------

<br> 

#### 중복되는 템플릿 코드 없애기
1️⃣ 중복되는 코드를 따로 파일(부모 템플릿)을 생성해 넣어주기   

<br>

2️⃣ 자식 템플릿에서 코드를 넣을 부분을 {% block %} 으로 지정
```
{% block 이름 %}
{% endblock 이름 %}
```    

<br>

3️⃣ 자식 템플릿에서 부모 템플릿 상속받기
```
{% extends '부모 템플릿 경로' %}
{% load static %}
```

<br>

4️⃣ 부모 템플릿에서 {% block %} 처리한 부분 채우기
```
{% block 이름 %} 
  # 코드 작성
(% endblock 이름 %} 
```

<br>

---------------------

<br> 

#### 현재 날짜 가져오기
1️⃣ 날짜 데이터 생성을 위해 모듈 추가    
```
from datetime import datetime
```   
<br>

2️⃣ 날짜 가져와 변수에 담기
```
today = datetime.today().date() # datetime.today() 까지만 하면 시간도 출력 됨
contact = {"date":today}
```    

<br>

3️⃣ render로 전달하기
```
# 프로젝트/앱/views.py

from django.shortcuts import render
from datetime import datetime

def index(request):
    today = datetime.today().date()
    contact = {"date":today}
    return render(request, 'menus/index.html',context=context)
```

<br>

4️⃣ render로 전달받은 데이터 적용하기(템플릿변수 사용)
```
#menus/templates/menus/index.html

{% block date-block %} 
  <div>{{date}}</div>
(% endblock date-block %} 
```

<br>
<br>

#### Datetime 모듈 더알아보기
* [공식 문서](https://docs.python.org/3/library/datetime.html)

<br>

---------------------

<br> 

#### 우아한 URL 미설정
1️⃣ URL을 만들고 view 연결하기    
```
# 프로젝트/앱/urls.py

urlpatterns = [
    path('url이름/',views.함수이름)
]

ex)
urlpatterns = [
    path('chicken/',views.chicken)
]
```   
<br>

2️⃣ 연결할 view 작성하기
```
# 프로젝트/앱/views.py

from django.shortcuts import render

def chicken(request):
    return render(request, 'menus/chicken.html')
```    

<br>

3️⃣ 연결할 html 생성
```
ex) 프로젝트/앱/templates/앱/chicken.html
```

<br>

4️⃣ view에서 렌더할 template 작성하기

<br>
<br>

#### 우아한 URL 설정(경로 변수를 이용한 동적 URL 사용)
1️⃣ URL을 만들고 view 연결하기    
```
# 프로젝트/앱/urls.py

ex)
urlpatterns = [
    path('menu/<str:food>/',views.food_detail)
]

# <str:food>이 동적URL!
# '~/menu/' 이런 URL이 있을 때 'menu/'다음에 오는 모든 문자열을 food로 보고
# food_detail 함수를 호출할 때, 인수로 넣어 줌 

# <str: variable> 외 다른 것들 알아보기
# <int: variable> - 0 또는 양의 정수와 일치하는지 확인
# <slug: variable> - 문자, 숫자, 언더바(_), 하이픈(-)으로 구성된 문자열인지 확인
```   
<br>

2️⃣ 연결할 view 작성하기
```
# 프로젝트/앱/views.py

from django.shortcuts import render

def food_detail(request,food):
    context = {"name" : food}
    return render(request, 'menus/detail.html',context=context)
```    

<br>

3️⃣ 연결할 html 생성
```
ex) 프로젝트/앱/templates/앱/detail.html
```

<br>

4️⃣ view에서 렌더할 template 작성하기
```
<h2>{{name}}</h2>
```

<br>
<br>

#### Django URL 더 알아보기
1️⃣ URL 처리순서  
1. 처음 요청이 들어오면 Django는 맨 처음 사용할 URLConf 모듈을 찾음.    
2. 따로 변경하지 않았다면 프로젝트 앱 내 settings.py의 ROOT_URLCONF 설정을 사용.     
3. ROOT_URLconf로 정의된 URLConf 모듈을 보고 urlpatterns 리스트 안쪽의 django.urls.path() 함수를 순서대로 실행.    
4. 요청과 일치하는 URL 패턴이 있다면 django.urls.path() 함수에 따라 view를 호출하거나, 일치하는 URL 패턴 다음의 URL을 하위 URLconf 모듈로 넘김.    

<br>
       
2️⃣ Path 함수 알아보기
```
django.urls.path

path(route, view, kwargs=None, name=None) 
```       
1. route    
* URL 문자열을 인수로 받으며 경로 변수(Path Converter)를 사용하여 URL의 일부를 view의 인수로 보낼 수 있음

2. Path converters
* str : 경로 구분 기호(/)를 제외한 모든 문자열과 매칭됨
* int : 0 또는 양의 정수와 매칭됨
* slug : 문자, 숫자, 하이픈(-), 밑줄(_)로 구성된 문자열과 매칭됨
* uuid : 범용 고유 식별자(UUID)와 매칭 됨   
ㄴ[참고 문서](https://ko.wikipedia.org/wiki/범용고유식별자)    
* path : 경로 구분 기호(/)를 포함한 모든 문자열과 매칭 됨

3. view
* 함수형 view 또는 클래스 기반 view가 들어갈 수 있고, include를 사용해서 다른 URFconf 모듈로 연결할 수도 있음

4. kwargs
* view에 추가 인자를 전달 할 때 사용

5. name
* path 함수가 가지는 URL 패턴에 이름을 붙여 주기 위해 사용, URL을 직접 템플릿에 적지 않게 해주고 URL을 직관적으로 참조할 수 있게 해줌

6. 참고 문서
* [공식 문서](https://docs.djangoproject.com/en/2.2/topics/http/urls/)

<br>

---------------------

<br> 

#### 템플릿 태그 중첩해서 사용하는 법
```
# 에러 O
{% static {{img_path}} %}

# 에러 X
{% get_static_prefix %}{{img_path}}
```   


<br>

---------------------

<br> 

#### 에러 페이지 처리하기
1️⃣ 상태코드(Status Code) : 요청에 대한 처리 결과가 어떻게 되었는지 알려주는 코드   
1. 1XX : 요청을 받아서 작업을 진행하고 있음
ㄴ 100 : 요청의 첫 부분을 받아서 다음 요청을 기다리고 있다는 것을 알려 줌, 이미 요청을 완료했다면 해당 응답을 무시할 수 있음      
ㄴ 101 : 클라이언트가 서버에게 프로토콜 전환을 요청했고 서버에서 프로토콜을 변경한다는 것을 나타냄         
2. 2XX : 요청에 대한 처리 결과가 정상     
ㄴ 200 : 정상일 때 일반적으로 받는 상태 코드   
ㄴ 201 : 요청이 성공적으로 처리되어 새로운 리소스를 생성했다는 것을 의미    
ㄴ 202 : 서버가 성공적으로 요청을 받았지만 아직 처리 전인 상태     
ㄴ 203 : 서버가 성공적으로 요청을 처리했지만 요청에 포함된 정보가 다른 곳에서 수정된 정보를 나타냄    
ㄴ 204 : 정상 처리 되었지만, 서버에서 보내줄 데이터 없음    
ㄴ 205 : 요청을 성공적으로 처리했고 콘텐프를 제공하지 않으며 클라이언트가 문서 보기를 재설절할 것을 요구함         
3. 3XX : 요청을 완료하기 위해 추가적인 동작 필요    
ㄴ 300 : 요청에 대해 서버가 여러 응답이 가능하며 하나를 선택해야 함을 나타냄       
ㄴ 301 : 요청한 자원이 새로운 주소로 옮겨짐   
ㄴ 302 : 요청한 리소스가 일시적으로 이동했음을 나타내며 향후 다시 해당 리소스를 요청할 때도 동일한 주소로 해야 한다는 것을 알려줌      
ㄴ 304 : 요청에 대한 변경 사항이 없음 -> 마지막으로 받았던 자원 사용        
4. 4XX : 클라이언트의 요청에 문제가 있음   
ㄴ 400 : 클라이언트의 요청을 서버가 이해할 수 없다는 것을 의미    
ㄴ 401 : 클라이언트가 해당 요청에 대한 응답을 받기 위해서는 추가적인 인증이 필요하다는 것을 나타냄            
ㄴ 403 : 요청한 자원에 대한 접근 권한이 없음 -> 요청은 이해했으나 금지됨        
ㄴ 404 : 요청한 자원이 없음    
5. 5XX : 서버가 요청을 처리하는 과정에서 문제 발생   
ㄴ 500 : 서버 내부 오류를 의미       
ㄴ 501 : 클라이언트가 요청한 방법을 서버에서 수행할 수 있는 기능이 없음을 의미       
ㄴ 502 : 서버가 요청을 처리하는데 필요한 작업 중 게이트웨이로부터 잘못된 응답을 받았다는 것을 의미       

<br>

[참고 문서](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

<br>
       
2️⃣ 404 에러 처리하기  
```
# 프로젝트/앱/views.py

from django.http import Http404

def food_detail(request,food):
    context = dict()
    if food == "chicken" :
        context["name"] = "코딩에 빠진 닭"
        context["description"] = "주머니가 가벼운 당신의 마음까지 생각한 가격!"
        context["price"] = 10000
        context["img_path"] = "menus/images/chicken.jpg"
    else :
        raise Http404("raise : 파이썬에서 지정한 에러 강제 발생시켜주는 문법")
    return render(request, 'menus/detail.html',context=context)
```     

<br>
