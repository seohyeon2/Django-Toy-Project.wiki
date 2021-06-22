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
<img src="https://github.com/seohyeon2/Django-Toy-Project/blob/master/wiki_img/chap1_02_01.jpeg" width="300" height="400">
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
* wsgi.py : 웹 서버와 Django 어플리케이션을 연결해주는 역할을 함   





1️⃣ 터미널에서 바로 Visual Studio Code 열 수 있게 설정

1. 명령 팔레트 열기 (Command + Shift + p )   
2. 검색창에 Shell Command install 'code' command in PATH 입력 후 클릭해서 설치   
ㄴ 터미널에서 열고 싶은 폴더로 이동 후 아래 명령어 입력 하면 Visual Studio Code에서 폴더 열림    
ㄴ 명령어로 열지 않을 땐 직접 Open Folder 해서 열어주기  
```
~ % code . 
```

<br>
<br>

2️⃣ Homebrew 설치
1. [Homebrew](https://brew.sh/index_ko) 홈페이지 지시에 따라 설치
2. 아래 명령어로 설치 완료 확인
```
~ % brew --version
```

<br>
<br>

3️⃣ Homebrew로 pyenv 설치하기
1. brew install {패키지명} 을 통해 pyenv와 pyenv-virtualenv 설치   
```
~ % brew install pyenv
~ % brew install pyenv-virtualenv 
```

<br>
<br>

4️⃣ pyenv를 이용해서 python 설치하기       
1. pyenv로 설치 할 수 있는 python 버전 보기 
```
~ % pyenv install --list
```
2. pyenv install {파이썬 버전}으로 python 설치하기 
```
~ % pyenv install 3.9.5
```
3. 설치 확인을 위한 python 버전 확인하기    
ㄴ versions는 모든 버전 확인, version은 사용하고 있는 버전만 확인 
```
~ % pyenv versions
```

<br>
<br>

5️⃣ python 가상 환경 구성 및 적용하기    
1. pyenv virtualenv {파이썬 버전} {가상 환경 이름)으로 가상 환경 생성하기    
ㄴ 생성된 가상 환경을 삭제하고 싶으면 터미널에 'pyenv uninstall {가상 환경 이름}' 입력    
```
~ % pyenv virtualenv 3.9.5 Django-envs
```
2. 가상 환경을 적용하고 싶은 폴더로 가서 Local로 적용하기    
ㄴ global 가상 환경 : 시스템 전역에 적용하는 환경, global을 가상 환경을 적용하면 따로 지정하지 않아도 기본적으로 global 환경사용     
ㄴ global 적용 명령어 : 'pyenv global {가상 환경 이름}'      
ㄴ local 가상 환경 : 특정 디렉토리 내부에서만 적용되는 환경, global 환경이 지정되어 있더라도 local 환경이 적용됨     
ㄴ local 적용 명령어 : 'pyenv local {가상 환경 이름}'     
```
% pyenv local django-envs
```

<br>
<br>

6️⃣ Django 설치하기   
1. 가상 환경이 적용된 폴더 위치에서 아래 명령어 입력    
ㄴ pip로 잘 설치가 안되면 관련 이슈 확인     
ㄴWARNING: ~ 'pip install --upgrade pip' command. 무시해도 됨      
```
% pip install django==3.2.3
```
2. 설치 확인을 위한 django 버전 확인하기
```
% django-admin --version
```
3. 설치되어 있는 python 패키지 목록 보기
```
% pip list
```

<br>

---------------------

<br>      


#### VSCode 더 편하게 사용할 수 있는 확장 프로그램   
* Python Extension : 파이썬 문법에 맞는 하이라이팅과 자동 완성 지원   
* Django Extension : Django 템플릿 언어에 맞는 하이라이팅과 자동 완성 지원   
* viscose-icons : VSCode 왼쪽 트리 구조의 파일들을 각 언어에 맞는 이쁜 아이콘으로 바꿔줌
* indent-rainbow : 들여쓰기를 여러 가지 색으로 구분지어 알아보기 쉽게 해줌
* Bracket Pair Colorizer 2 : 짝이 맞는 괄호를 색별로 구분 해줌

<br>

---------------------

<br>      

#### VSCode에서 파이썬 버전 선택하는 법   
1️⃣ VSCode 화면의 왼쪽 하단에 현재 적용된 파이썬 환경이 표시되어 있음  
2️⃣ cmd + p 를 눌러 명령 팔레트 실행   
3️⃣ Python: Select Interpreter를 선택 한 다음 원하는 파이썬 환경을 선택  

<br>

---------------------

<br>

#### 커맨드 라인 더 편하게 사용하기   
1️⃣ 현재 사용 중인 Shell 확인    
ㄴ 사실 옆에만 봐도 확인 가능한 것 같음 (bash 쓸 땐 옆에 $ 였고, zsh는 % 였다.)
```
~ % echo $SHELL
```

<br>
<br>

2️⃣ zsh 설치 or 설정     
ㄴ 카탈리나OS 이후 버전의 맥북이라면 bash와 zsh 둘다 지원하고 있어서 별도의 설치 없이 아래의 과정으로 변경 가능함     
  '시스템 환경설정 -> 사용자 및 그룹 -> 변경을 위해 왼쪽 하단 자물쇠 클릭후 암호 입력 ->      
   왼쪽 상단의 현재 사용자를 마우스 오른쪽 클릭하여 고급 옵션으로 들어가기 -> 로그인 셸부분에서 원하는 쉘로 변경하기'      
ㄴ 설치의 경우 아래 명령어 입력     
```
~ % brew install zsh  
```

<br>
<br>

3️⃣ Oh-My-Zsh 설치    
ㄴ 사용자의 비밀번호를 물어보는 과정이 있을 수 있음
```
% sh -c "$(curl -fsSL https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
```

<br>
<br>

4️⃣ Zsh 테마 변경 및 설정    
1. 홈 경로(~) 에서 VSCode 실행
```
~ % code .
```
2. .zshrc 파일 수정    
ㄴ왼쪽의 폴더 트리에서 .zshrc 파일 클릭 후 'ZSH_THEME' 부분(11번째 줄 근처)에 원하는 테마 이름 적어주기    
ㄴ다른 테마는 [공식 깃허브](https://github.com/ohmyzsh/ohmyzsh/wiki/External-themes)에서 찾아보기    
```
ZSH_THEME="agnoster"
```

<br>

---------------------

<br>

#### 재미있는 Zsh 플러그인
* zsh-syntax-highlighting : 명령어를 자동으로 하이라이팅 해줌
```
% cd ~
% git clone https://github.com/zsh-users/zsh-syntax-highlighting.git
% echo "source ${(q-)PWD}/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh" >> ${ZDOTDIR:-$HOME}/.zshrc
```
* autojump : 내가 이전에 이동 했었던 경로를 기억해두었다가 해당 디렉토리 이름만으로도 이동시켜줌
```
~ % brew install autojum
~ % code .
```
```
.zshrc 오픈 -> plugins=(git autojump) 추가
```

<br>