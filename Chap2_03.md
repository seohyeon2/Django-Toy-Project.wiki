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
<br>

#### 가져올 데이터가 존재 하지 않는다면
* Http404 오류를 내어 알려주기
* try 사용하거나 장고가 제공하는 get_object_or_404 사용 
```
ex) pk가 1000인 데이터가 없다면?

# 프로젝트/posts/views.py

# try 사용
from django.http import Http404

def post_detail(request, post_id):
    try:
        post = Post.objects.get(id=post_id)
    except Post.DoesNotExist:
        raise Http404()

    context = {'post': post}
    return render(request, 'posts/post_detail.html', context)

# get_object_or_404()사용

from django.shortcuts import render, redirect, get_object_or_404

def post_detail(request, post_id):
    post = get_object_or_404(Post, id=post_id)
    context = {'post': post}
    return render(request, 'posts/post_detail.html', context)

```

<br>
<br>
