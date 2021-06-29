✓ 배운 내용
-------------------
### 01. 새로운 Django 프로젝트

<br>

#### 프로젝트
1️⃣ IaaS (Infrastructure as a Service)
* 서버 장비 + 운영체제만 제공
* 개발자가 필요한 프로그램을 직접 설치 및 설정
* 까다롭지만 필요한 최적의 환경을 구성 가능

<br>

2️⃣ PaaS (Platform as a Service)
* 서버 장비 + 운영체제 + 실행환경 제공
* 전체적인 실행환경이 갖춰져 있음
* 서버 구축보다 개발하는 프로젝트에 더 집중 가능

<br>

#### 배포 준비하기

1️⃣ 디버그 모드 끄기
```
# 프로젝트/settings.py

DEBUG = False
```

<br>

2️⃣ 호스트 설정하기
```
# 프로젝트/settings.py

ALLOWED_HOSTS = ['.pythonanywhere.com]
```

<br>

3️⃣ 정적 파일 한곳으로 모으기 - 1
```
# 프로젝트/settings.py

# STATIC_URL
# - 웹에서 정적파일에 대한 URL을 할당할 때 사용할 최상위 URL
# - 실제로 존재하는 디렉토리가 아닌 URL을 만들기 위한 부분

# STATIC_ROOT
# - 실제로 정적파일이 모아지는 경로
# - Django 프로젝트에서 사용하는 모든 정적 파일이 이 경로에 복사됨

STATIC_ROOT = os.path.join(BASE_DIR,'static')
```

<br>

4️⃣ 정적 파일 한곳으로 모으기 - 2
```
# 프로젝트루트에서 터미널 열기

python manage.py collectstatic
```

<br>
<br>

#### PaaS 이용하여 배포하기 (pythonanywhere 이용)
1️⃣ 프로젝트 디렉토리 전체 압축    

<br>

2️⃣ pythonanywhere 로그인       

<br>

3️⃣ File에서 zip 파일 업로드 후 'Open Bash console here' 클릭     

<br>

4️⃣ 콘솔창이 열리면 압축 해제하기     
```
~ $ unzip {프로젝트명.zip}
```

<br>

5️⃣ 가상환경 만들기     
```
~ $ virtualenv --python=python{버전} {가상환경 이름}
```

<br>

6️⃣ 가상환경 적용 후 장고 설치     
```
# 가상환경으로 이동
~ $ cd {가상환경 이름}

# 가상환경 적용
~ $ source bin/activate

# 장고 설치
~ $ pip install django=={버전}
```

<br>

7️⃣ 설치 완료 후, 오른쪽 상단 'Web'으로 이동    
* Add a new web app 클릭     

<br>

8️⃣ 'Manual configuration' 클릭 후 설치한 파이썬 버전 클릭     

<br>

9️⃣ 생성 완료 후 몇 가지 수정      
```
# Code
Source code: /home/{id}/{프로젝트명}
WSGI 클릭 후 아래와 같이 수정
- 19~47 주석
- Django 부분(76~89) 주석 해제
- Django path 부분(81) 수정 : /home/{id}/{프로젝트명}
- Django os.environ 부분(85) 수정 : {프로젝트명}.settings
- SAVE

# Virtualenv
-/home/{id}/{가상환경 이름}

# Static files
- URL : /static/
- Directory : /home/{id}/{프로젝트명}/static

# Reload 누른 후 위에 주소 복사하면 끝
```