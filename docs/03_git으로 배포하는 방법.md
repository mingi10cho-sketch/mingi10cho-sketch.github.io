**3. git으로 배포하는 법**

### git 설치 확인

Git을 사용하려면 먼저 컴퓨터에 Git이 설치되어 있는지 확인해야 합니다.

터미널(또는 명령 프롬프트)을 열고 아래 명령어를 입력합니다.

```bash
git --version
```

버전 정보가 나오면 이미 설치된 상태입니다.  
만약 “command not found” 같은 메시지가 나오면 [https://git-scm.com](https://git-scm.com)에서 운영체제에 맞는 버전을 다운로드해 설치합니다.

---

### 최초 1회: 사용자 정보 등록

Git을 처음 사용할 때는 본인 정보를 등록해야 합니다.  
이 정보는 나중에 커밋할 때 기록됩니다.

터미널에서 아래 두 줄을 입력합니다. (이름과 이메일은 본인 것으로 바꿉니다)

```bash
git config --global user.name "홍길동"
git config --global user.email "hong@example.com"
```

등록이 잘 되었는지 확인하려면 다음 명령어를 사용합니다.

```bash
git config --list
```

---

### repository 연결

GitHub에서 만든 저장소와 내 컴퓨터를 연결하는 단계입니다.

1. GitHub 저장소 페이지에서 초록색 **Code** 버튼을 클릭하고 HTTPS 주소를 복사합니다.  
   (예: `https://github.com/사용자이름/저장소이름.git`)

2. 컴퓨터에서 작업할 폴더로 이동한 뒤 아래 명령어를 실행합니다.

```bash
git clone https://github.com/사용자이름/저장소이름.git
```

또는 이미 폴더가 있다면:

```bash
git remote add origin https://github.com/사용자이름/저장소이름.git
```

이제 로컬 폴더와 GitHub 저장소가 연결됩니다.

---

### 파일 올리기

파일을 수정하거나 새로 만든 뒤 GitHub에 올리는 방법입니다.

```bash
# 변경된 파일 확인
git status

# 모든 변경 사항 추가
git add .

# 커밋 (변경 내용 저장)
git commit -m "첫 번째 파일 업로드"

# GitHub에 업로드
git push -u origin main
```

처음 `git push`를 할 때 GitHub 로그인 창이 뜨면 계정으로 로그인하면 됩니다.

이후에는 파일을 수정할 때마다 아래 세 줄만 반복하면 됩니다.

```bash
git add .
git commit -m "수정 내용 설명"
git push
```

---

### 정리

| 단계                    | 내용                              |
|-------------------------|-----------------------------------|
| git 설치 확인           | `git --version`으로 확인          |
| 사용자 정보 등록        | 이름과 이메일 설정 (최초 1회)     |
| repository 연결         | `git clone` 또는 `git remote add` |
| 파일 올리기             | `add` → `commit` → `push`         |

이번 장에서는 Git을 설치하고 사용자 정보를 등록한 뒤, GitHub 저장소와 연결하여 파일을 올리는 방법을 살펴보았습니다.  
이 과정을 통해 로컬에서 작업한 내용을 웹에 배포할 수 있습니다.