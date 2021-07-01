✓ 배운 내용
-------------------
### 04. 클래스형 뷰(Class-Based Views)

<br>

#### 클래스(class)와 클래스형 뷰(Class-Based Views)
* 클래스 : 변수와 함수의 집합     
ㄴ 클래스는 함수와 달리 상속 받을 수 있음     
* 클래스형 뷰 : 개발자들이 자주 쓸만한 view를 클래스로 만들어 둔 것
ㄴ 클래스형 뷰를 이용해서 Django에서 제공하는 view를 상속받기만 하면, 대부분의 로직 완성 가능!

<br>

#### 함수형 뷰 vs 클래스형 뷰
1️⃣ 함수형 뷰
```
# 프로젝트/posts/views.py

# Tip : 보통 django에서 제공해주는 걸 위에다쓰고, 프로젝트 내에 있는 걸 아래에다 씀
from django.shortcuts import render, redirect, get_object_or_404
from django.core.paginator import Paginator
from .models import Post
from .forms import PostForm

def post_create(request):
    if request.method == 'POST':
        post_form = PostForm(request.POST)
        if post_form.is_valid():
            new_post = post_form.save()
            return redirect('post-detail', post_id=new_post.id)
    else:
        post_form = PostForm()
    return render(request, 'posts/post_form.html', {'form': post_form})

-------------------------------------------------------------

# 프로젝트/posts/usrls.py

urlpatterns = [
	path('posts/new/', views.post_create, name='post-create'),
]
```

<br>

2️⃣ 클레스형 뷰
```
# 프로젝트/posts/views.py

from django.shortcuts import render, redirect, get_object_or_404
from django.core.paginator import Paginator
from django.views import View # 추가
from .models import Post
from .forms import PostForm

class PostCreateView(View): # 클래스는 파스칼케이스 많이 사용
    def get(self, request):
        post_form = PostForm()
        return render(request, 'posts/post_form.html', {'form': post_form})

    def post(self, request):
        post_form = PostForm(request.POST)
        if post_form.is_valid():
            new_post = post_form.save()
            return redirect('post-detail', post_id=new_post.id)

-------------------------------------------------------------

# 프로젝트/posts/usrls.py

urlpatterns = [
	path('posts/new/', views.PostCreateView.as_view(), name='post-create'),
]
```

<br>

-------------------------------------------------------------

<br>

#### 제네릭뷰(Generic view)
* 제네릭 뷰 : 개발자들이 자주 쓸만한 view를 하나의 형태로 만들어 둔 것    
ㄴ 제네릭 뷰를 상속하면 원하는 기능을 빠르고 짜임새 있는 구조로 제작 가능     

1️⃣ 포스트 작성을 위한 뷰 (PostCreateView 수정)
```
# 프로젝트/posts/views.py

from django.urls import reverse # 추가

class PostCreateView(CreateView):
    model = Post
    form_class = PostForm
    template_name = 'posts/post_form.html'
    context_object_name = 'form'

    def get_success_url(self):
        return reverse('post-detail', kwargs={'post_id': self.object.id})
```

<br>

2️⃣ 포스트 목록을 위한 뷰

* 클래스 변환 전 (함수형 뷰)
```
# 프로젝트/posts/views.py

def post_list(request):
    posts = Post.objects.all()
    paginator = Paginator(posts, 6)
    curr_page_number = request.GET.get('page')
    if curr_page_number is None:
        curr_page_number = 1
    page = paginator.page(curr_page_number)
    context = {'page': page}
    return render(request, 'posts/post_list.html', context)

-------------------------------------------------------------

# 프로젝트/posts/usrls.py

urlpatterns = [
	path('posts/', views.post_list, name='post-list'),
]
```
<br>

* 클래스 변환 후 (클래스형 뷰)
```
# 프로젝트/posts/views.py

from django.views.generic import CreateView, ListView # 추가

class PostListView(ListView):
    model = Post
    template_name = 'posts/post_list.html'
    context_object_name = 'posts'
    ordering = ['-dt_created']
    paginate_by = 6
    page_kwarg = 'page'

-------------------------------------------------------------

# 프로젝트/posts/templates/posts/post_list.html

page -> page_obj로 변경 (쿼리스트링 부분은 제외)

ex)
page.objext_list -> page_obj.object_list 

-------------------------------------------------------------

# 프로젝트/posts/usrls.py

urlpatterns = [
	path('posts/', views.PostListView.as_view(), name='post-list'),
]
```

<br>

3️⃣ 포스트 상세 조회를 위한 뷰

* 클래스 변환 전 (함수형 뷰)
```
# 프로젝트/posts/views.py

def post_detail(request, post_id):
    post = get_object_or_404(Post, id=post_id)
    context = {'post': post}
    return render(request, 'posts/post_detail.html', context)

-------------------------------------------------------------

# 프로젝트/posts/usrls.py

urlpatterns = [
	path('posts/<int:post_id>/', views.post_detail, name='post-detail'),
]
```

<br>

* 클래스 변환 후 (클래스형 뷰)
```
# 프로젝트/posts/views.py

from django.views.generic import CreateView, ListView, DetailView # 추가

class PostDetailView(DetailView):
    model = Post
    template_name = 'posts/post_detail.html'
    pk_url_kwarg = 'post_id'
    context_object_name = 'post'

-------------------------------------------------------------

# 프로젝트/posts/usrls.py

urlpatterns = [
	path('posts/<int:post_id>/', views.PostDetailView.as_view(), name='post-detail'),
]
```

<br>

4️⃣ 포스트 수정 조회를 위한 뷰

* 클래스 변환 전 (함수형 뷰)
```
# 프로젝트/posts/views.py

def post_update(request, post_id):
    post = get_object_or_404(Post, id=post_id)
    if request.method == 'POST':
        post_form = PostForm(request.POST, instance=post)
        if post_form.is_valid():
            post_form.save()
            return redirect('post-detail', post_id=post.id)
    else:
        post_form = PostForm(instance=post)
    return render(request, 'posts/post_form.html', {'form': post_form})

-------------------------------------------------------------

# 프로젝트/posts/usrls.py

urlpatterns = [
	path('posts/<int:post_id>/edit/', views.post_update, name='post-update'),
]
```

<br>

* 클래스 변환 후 (클래스형 뷰)
```
# 프로젝트/posts/views.py

from django.views.generic import CreateView, ListView, DetailView, UpdateView # 추가

class PostUpdateView(UpdateView):
    model = Post
    form_class = PostForm
    template_name = 'posts/post_form.html'
    pk_url_kwarg = 'post_id'

    def get_success_url(self):
        return reverse('post-detail', kwargs={'post_id': self.object.id})

-------------------------------------------------------------

# 프로젝트/posts/usrls.py

urlpatterns = [
	path('posts/<int:post_id>/edit/', views.PostUpdateView.as_view(), name='post-update'),
]
```

<br>

5️⃣ 포스트 삭제를 위한 뷰

* 클래스 변환 전 (함수형 뷰)
```
# 프로젝트/posts/views.py

def post_delete(request, post_id):
    post = get_object_or_404(Post, id=post_id)
    if request.method == 'POST':
        post.delete()
        return redirect('post-list')
    else:
        return render(request, 'posts/post_confirm_delete.html', {'post': post})

-------------------------------------------------------------

# 프로젝트/posts/usrls.py

urlpatterns = [
	path('posts/<int:post_id>/delete/', views.post_delete, name='post-delete'),
]
```

<br>

* 클래스 변환 후 (클래스형 뷰)
```
# 프로젝트/posts/views.py

from django.views.generic import CreateView, ListView, DetailView, UpdateView, DeleteView # 추가

class PostDeleteView(DeleteView):
    model = Post
    template_name = 'posts/post_confirm_delete.html'
    pk_url_kwarg = 'post_id'
    context_object_name = 'post'

    def get_success_url(self):
        return reverse('post-list')

-------------------------------------------------------------

# 프로젝트/posts/usrls.py

urlpatterns = [
	path('posts/<int:post_id>/delete/', views.PostDeleteView.as_view(), name='post-delete'),
]
```

<br>

-------------------------------------------------------------

<br>

#### 제네릭뷰 더 빠르고 간단하게 바꾸기
* 파일명과 키워드를 기본값으로 사용하고 있기에 간단하게 바꾸기 가능
```
# 프로젝트/posts/views.py

from django.views.generic import (
    CreateView, ListView, DetailView, UpdateView, DeleteView, RedirectView
)
from django.urls import reverse
from .models import Post
from .forms import PostForm

#def index(request):
#    return redirect('post-list')
class IndexRedirectView(RedirectView):
    pattern_name = 'post-list' # edirection할 이름 적어주기

class PostListView(ListView):
    # model은 사용할 모델 이름 적어주는 곳
    model = Post
    ordering = ['-dt_created']
    paginate_by = 6


class PostDetailView(DetailView):
    model = Post
    # pk_url_kwarg = 'post_id' 삭제하려면 urls.py의 <int:post_id> 부분을 <int:pk>로 바꿔주면 됨
    # context_object_name은 하나의 데이터를 context로 넘겨줄 때 object라는 키워드와 모델명을 소문자로 적은 post라는 키워드가 기본적으로 사용됨
    # 이미 모델명을 소문자로 적은 context_object_name = 'post' 를 사용하고 있기 때문에 삭제 가능


class PostCreateView(CreateView):
    model = Post
    form_class = PostForm # CreateView에서 사용할 Form 클래스를 적어줌

    def get_success_url(self):
        return reverse('post-detail', kwargs={'pk': self.object.id})


class PostUpdateView(UpdateView):
    model = Post
    form_class = PostForm

    def get_success_url(self):
        return reverse('post-detail', kwargs={'pk': self.object.id})


class PostDeleteView(DeleteView):
    model = Post

    def get_success_url(self):
        return reverse('post-list')

-------------------------------------------------------------

# 프로젝트/posts/usrls.py

from django.urls import path
from . import views

urlpatterns = [
	path('', views.IndexRedirectView,as_view(), name='index'),
	path('posts/', views.PostListView.as_view(), name='post-list'),
	path('posts/new/', views.PostCreateView.as_view(), name='post-create'),
	path('posts/<int:pk>/', views.PostDetailView.as_view(), name='post-detail'),
	path('posts/<int:pk>/edit/', views.PostUpdateView.as_view(), name='post-update'),
	path('posts/<int:pk>/delete/', views.PostDeleteView.as_view(), name='post-delete'),
]
```

<br>

-------------------------------------------------------------

<br>

#### 제네릭뷰(Generic view) 정리
1️⃣ Base Views    
* 템플릿을 랜더해서 결과로 돌려주거나 다른 URL로 리디렉션 하는등의 기본적인 기능을 하는 뷰
* TemplateView, RedirectView가 이에 해당
* [공식 문서](https://docs.djangoproject.com/en/2.2/ref/class-based-views/base/)

<br>

2️⃣ Display Views    
* 데이터를 보여주는 기능을 하는 뷰
* ListView, DetailView가 이에 해당
* [공식 문서](https://docs.djangoproject.com/en/2.2/ref/class-based-views/generic-display/)

<br>

3️⃣ Edit Views     
* 데이터 생성, 수정, 삭제등의 기능을 하는 뷰
* FormView, CreateView, UpdateView, DeleteView가 이에 해당
* [공식 문서](https://docs.djangoproject.com/en/2.2/ref/class-based-views/generic-editing/)

<br>

4️⃣ Date Views     
* 날자를 중심으로 데이터를 조회하는 기능을 하는 뷰
* YearArchiveView, MonthArchiveView, DayArchiveView, TodayArchiveView가 이에 해당
* [공식 문서](https://docs.djangoproject.com/en/2.2/ref/class-based-views/generic-date-based/)

<br>