**6. repository 만들기**

### repository 만들기

GitHub에서 새 저장소를 만드는 방법입니다.

1. [https://github.com](https://github.com)에 로그인합니다.
2. 오른쪽 상단 **+** 버튼을 클릭하고 **New repository**를 선택합니다.
3. **Repository name**에 이름을 입력합니다.  
   (예: `my-docs` 또는 `사용자이름.github.io`)
4. **Public**으로 설정합니다.
5. **Add a README file**에 체크해도 됩니다.
6. **Create repository**를 클릭합니다.

저장소가 생성되면 파일을 올릴 준비가 됩니다.

---

### repository 연결 및 파일 올리기

로컬 MkDocs 프로젝트와 GitHub 저장소를 연결합니다.

```bash
# 원격 저장소 연결
git remote add origin https://github.com/사용자이름/저장소이름.git

# 파일 추가
git add .

# 커밋
git commit -m "MkDocs 프로젝트 업로드"

# 업로드
git push -u origin main
```

이제 로컬 파일이 GitHub에 올라갑니다.

---

### GitHub Actions 설정

GitHub Actions를 사용하면 코드를 올릴 때마다 자동으로 사이트를 배포할 수 있습니다.

1. 저장소에서 **Actions** 탭을 클릭합니다.
2. **set up a workflow yourself**를 선택하거나,  
   `.github/workflows` 폴더를 만들고 `deploy.yml` 파일을 추가합니다.

간단한 배포 예시 (MkDocs용):

```yaml
name: Deploy MkDocs

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.x'
      - run: pip install mkdocs
      - run: mkdocs gh-deploy --force
```

파일을 저장하고 커밋하면 Actions가 자동으로 실행됩니다.

---

### Actions 실행 확인

1. 저장소 상단 **Actions** 탭을 클릭합니다.
2. 실행 중인 워크플로우를 확인할 수 있습니다.
3. 초록색 체크가 나타나면 성공적으로 배포된 것입니다.
4. 빨간색이 나타나면 로그를 열어 오류 내용을 확인합니다.

---

### 브라우저에서 확인

배포가 완료되면 아래 주소로 접속합니다.

```
https://사용자이름.github.io/저장소이름/
```

또는 저장소 **Settings → Pages**에서 배포된 주소를 확인할 수 있습니다.

---

### 터미널로 배포하는 법

GitHub Actions 없이 직접 배포하고 싶을 때 사용합니다.

```bash
# MkDocs로 바로 배포
mkdocs gh-deploy
```

이 명령어는 사이트를 빌드하고 `gh-pages` 브랜치에 올려 GitHub Pages로 배포합니다.

---

### 앞으로의 작업 흐름

이후에는 보통 아래 순서로 작업합니다.

1. `docs` 폴더에서 Markdown 문서 수정
2. 로컬에서 미리보기 (`mkdocs serve`)
3. 변경 사항 커밋 및 푸시
4. GitHub Actions가 자동으로 배포  
   (또는 `mkdocs gh-deploy`로 수동 배포)
5. 브라우저에서 결과 확인

---

### 정리

| 단계                  | 내용                              |
|-----------------------|-----------------------------------|
| Repository 만들기     | GitHub에서 새 저장소 생성         |
| 연결 및 파일 올리기   | `git remote` → `add` → `push`     |
| GitHub Actions 설정   | 자동 배포 워크플로우 추가         |
| Actions 실행 확인     | Actions 탭에서 성공 여부 확인     |
| 브라우저에서 확인     | 배포된 주소로 접속                |
| 터미널 배포           | `mkdocs gh-deploy`                |

이번 장에서는 Repository를 만들고, GitHub Actions를 설정하여 자동 배포하는 방법과 터미널로 직접 배포하는 방법을 살펴보았습니다.