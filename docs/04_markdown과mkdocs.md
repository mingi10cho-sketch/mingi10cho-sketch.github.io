**4. markdown과 mkdocs**

### markdown

Markdown은 간단한 문법으로 문서를 작성할 수 있는 마크업 언어입니다.  
HTML보다 훨씬 쉽고, 나중에 웹페이지로 변환하기 좋습니다.

주요 문법 예시:

- `# 제목` → 큰 제목
- `## 소제목` → 작은 제목
- `**굵게**` → **굵게**
- `*기울임*` → *기울임*
- `- 목록` → 목록
- `[링크](주소)` → 링크
- `` `코드` `` → 코드

MkDocs나 GitHub에서는 Markdown 파일을 그대로 웹페이지로 보여줍니다.

---

### mkdocs

MkDocs는 Markdown으로 작성한 문서를 예쁜 웹사이트로 만들어 주는 도구입니다.  
특히 문서 사이트나 기술 블로그를 만들 때 많이 사용합니다.

주요 특징:
- Markdown만 작성하면 자동으로 웹사이트 생성
- 검색 기능, 네비게이션 메뉴 자동 생성
- GitHub Pages와 쉽게 연동

설치 방법 (터미널에서):

```bash
pip install mkdocs
```

새 프로젝트 만들기:

```bash
mkdocs new my-docs
cd my-docs
```

---

### markdown 연습

간단한 Markdown 파일을 만들어 봅시다.  
`docs/index.md` 파일을 열고 아래처럼 작성해보세요.

```markdown
# 환영합니다

이 사이트는 **MkDocs**로 만들었습니다.

## 주요 기능
- 쉬운 문서 작성
- 자동 메뉴 생성
- 검색 지원

[GitHub](https://github.com)로 이동하기
```

저장한 뒤 미리보기를 하면 웹페이지처럼 보입니다.

---

### VScode 미리보기

VS Code에서 Markdown을 편하게 작성하고 미리볼 수 있습니다.

1. VS Code를 실행합니다.
2. Markdown 파일(`.md`)을 엽니다.
3. 오른쪽 위 **미리보기 아이콘**을 클릭하거나  
   단축키 `Ctrl + Shift + V` (Mac은 `Cmd + Shift + V`)를 누릅니다.
4. 화면이 분할되면서 작성한 내용이 실시간으로 렌더링됩니다.

MkDocs를 사용할 때는 터미널에서 아래 명령어로 실시간 미리보기도 가능합니다.

```bash
mkdocs serve
```

브라우저에서 `http://127.0.0.1:8000`으로 접속하면 됩니다.

---

### repository 연결, 파일 올리기

MkDocs로 만든 사이트를 GitHub에 올리는 방법입니다.

1. GitHub에서 새 Repository를 만듭니다.
2. 로컬에서 원격 저장소를 연결합니다.

```bash
git remote add origin https://github.com/사용자이름/저장소이름.git
```

3. 파일을 올리고 배포합니다.

```bash
git add .
git commit -m "MkDocs 문서 첫 업로드"
git push -u origin main
```

MkDocs 사이트를 GitHub Pages로 배포하려면 `mkdocs.yml` 파일에 아래 설정을 추가합니다.

```yaml
site_name: 나의 문서
site_url: https://사용자이름.github.io/저장소이름/
```

그리고 빌드 후 배포합니다.

```bash
mkdocs gh-deploy
```

---

### 정리

| 항목              | 내용                              |
|-------------------|-----------------------------------|
| Markdown          | 쉬운 문서 작성 문법               |
| MkDocs            | Markdown을 웹사이트로 변환        |
| Markdown 연습     | 기본 문법으로 문서 작성           |
| VS Code 미리보기  | 실시간으로 결과 확인              |
| 파일 올리기       | Git으로 GitHub에 배포             |

이번 장에서는 Markdown 문법과 MkDocs 사용법, VS Code 미리보기, 그리고 GitHub에 파일을 올리는 방법까지 살펴보았습니다.