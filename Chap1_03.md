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

