**5. mkdocs 설치**

### mkdocs 설치

MkDocs를 사용하려면 먼저 설치해야 합니다.  
터미널(또는 명령 프롬프트)에서 아래 명령어를 입력합니다.

```bash
pip install mkdocs
```

설치가 완료되면 버전을 확인합니다.

```bash
mkdocs --version
```

버전 정보가 정상적으로 출력되면 설치가 성공한 것입니다.

---

### 프로젝트 생성

MkDocs 프로젝트를 새로 만드는 방법입니다.

원하는 폴더로 이동한 뒤 아래 명령어를 실행합니다.

```bash
mkdocs new .
```

또는 새 폴더 이름으로 만들 수도 있습니다.

```bash
mkdocs new my-docs
cd my-docs
```

이 명령어를 실행하면 MkDocs 프로젝트의 기본 파일들이 자동으로 생성됩니다.

---

### 프로젝트 폴더 구조

프로젝트를 생성하면 대략 다음과 같은 구조가 만들어집니다.

```
my-docs/
├── docs/
│   └── index.md      ← 첫 화면 문서
├── mkdocs.yml        ← 설정 파일
└── site/             ← 빌드 후 생성되는 폴더
```

- `docs/` : 실제 문서를 작성하는 폴더
- `index.md` : 사이트에 처음 들어왔을 때 보이는 첫 페이지
- `mkdocs.yml` : 사이트 이름, 테마, 메뉴 등을 설정하는 파일

---

### index.md는 첫 화면

`docs/index.md` 파일이 사이트의 첫 화면입니다.  
여기에 Markdown으로 내용을 작성하면 됩니다.

예시:

```markdown
# 환영합니다

이 사이트는 **MkDocs**로 만들었습니다.

## 시작하기
- MkDocs 설치
- 문서 작성
- 배포하기
```

---

### mkdocs 설정

`mkdocs.yml` 파일을 열어 기본 설정을 할 수 있습니다.

간단한 예시:

```yaml
site_name: 나의 문서 사이트
site_description: MkDocs로 만든 사이트입니다.

nav:
  - 홈: index.md
```

`site_name`은 브라우저 탭과 상단에 표시되는 사이트 이름입니다.

---

### 로컬 미리보기

작성한 내용을 바로 확인하고 싶을 때 사용합니다.

터미널에서 프로젝트 폴더로 이동한 뒤 아래 명령어를 실행합니다.

```bash
mkdocs serve
```

실행 후 브라우저에서 `http://127.0.0.1:8000` 으로 접속하면  
실시간으로 변경 내용을 확인할 수 있습니다.

종료하려면 터미널에서 `Ctrl + C`를 누릅니다.

---

### repository 연결 및 파일 올리기

GitHub 저장소와 연결하고 파일을 올리는 방법입니다.

```bash
# 원격 저장소 연결
git remote add origin https://github.com/사용자이름/저장소이름.git

# 파일 추가 및 업로드
git add .
git commit -m "MkDocs 프로젝트 첫 업로드"
git push -u origin main
```

이후 파일을 수정할 때마다 아래 명령어만 반복하면 됩니다.

```bash
git add .
git commit -m "수정 내용"
git push
```

---

### 정리

| 단계                  | 명령어 / 내용                        |
|-----------------------|--------------------------------------|
| 설치                  | `pip install mkdocs`                 |
| 버전 확인             | `mkdocs --version`                   |
| 프로젝트 생성         | `mkdocs new .`                       |
| 첫 화면               | `docs/index.md`                      |
| 설정 파일             | `mkdocs.yml`                         |
| 로컬 미리보기         | `mkdocs serve`                       |
| GitHub에 올리기       | `git add` → `commit` → `push`        |

이번 장에서는 MkDocs 설치부터 프로젝트 생성, 기본 설정, 로컬 미리보기, 그리고 GitHub에 파일을 올리는 방법까지 살펴보았습니다.