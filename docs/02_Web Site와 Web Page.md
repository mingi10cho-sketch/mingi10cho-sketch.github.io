**목차**

1. **Web Site와 Web Page**  
   - Web Site란?  
   - Web Page 언어 (HTML)  
   - Web Page의 작동 (JavaScript)  
   - 계산기 Web Page 만들기  

2. **Web Site와 Web Page**  
   - github.com  
   - GitHub 가입  
   - Repository 생성  
   - Web Page Deploy  

3. **GitHub로 Web Blog 만들기**  
   - 블로그용 Repository 설정  
   - Markdown으로 글 작성하기  
   - GitHub Pages로 블로그 배포하기  
   - 간단한 커스터마이징  

---

**2. Web Site와 Web Page**

### github.com

GitHub는 코드를 저장하고 관리하는 플랫폼입니다.  
특히 **GitHub Pages** 기능을 이용하면 HTML 파일을 올려 무료로 웹페이지를 공개할 수 있어, 개인 사이트나 간단한 블로그를 만들 때 자주 사용됩니다.

주소: [https://github.com](https://github.com)

---

### GitHub 가입

1. [https://github.com](https://github.com)에 접속합니다.
2. 오른쪽 상단 **Sign up**을 클릭합니다.
3. 이메일, 비밀번호, 사용자 이름(Username)을 입력합니다.
4. 이메일 인증을 완료하면 가입이 끝납니다.

가입 후 로그인하면 나만의 대시보드가 나타납니다.

---

### Repository 생성

Repository는 웹페이지 파일들을 저장하는 공간입니다.

1. 로그인 후 오른쪽 상단 **+** → **New repository**를 선택합니다.
2. **Repository name**에 이름을 입력합니다.  
   (예: `my-website` 또는 `사용자이름.github.io`)
3. **Public**으로 설정합니다. (무료 배포를 위해 필요)
4. **Create repository**를 클릭합니다.

저장소가 생성되면 파일을 올릴 준비가 됩니다.

---

### Web Page Deploy

GitHub Pages를 이용해 웹페이지를 배포하는 방법입니다.

1. 저장소에 `index.html` 파일을 업로드합니다.
2. 저장소 상단 **Settings** → 왼쪽 **Pages**를 클릭합니다.
3. Source를 **Deploy from a branch**로 선택합니다.
4. Branch를 `main`으로 설정하고 **Save**를 누릅니다.
5. 잠시 후 아래와 같은 주소가 생성됩니다.

```
https://사용자이름.github.io/저장소이름/
```

이 주소로 접속하면 내가 만든 웹페이지를 확인할 수 있습니다.

---

### 정리

| 단계            | 내용                          |
|-----------------|-------------------------------|
| github.com      | 웹페이지 배포 플랫폼          |
| GitHub 가입     | 계정 생성                     |
| Repository 생성 | 파일 저장 공간 만들기         |
| Web Page Deploy | GitHub Pages로 실제 공개      |

이번 장에서는 GitHub에 가입하고 저장소를 만든 뒤, 간단한 웹페이지를 배포하는 방법까지 살펴보았습니다.