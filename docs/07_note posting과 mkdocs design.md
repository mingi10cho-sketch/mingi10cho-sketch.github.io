**7. note posting과 mkdocs design**

### 지금까지 작성한 note 준비

지금까지 만든 Markdown 파일들을 정리합니다.  
`docs` 폴더 안에 여러 노트를 추가할 수 있습니다.

예시 구조:

```
docs/
├── index.md          ← 홈 화면
├── chapter1.md
├── chapter2.md
└── note/
    └── my-note.md
```

새 노트를 추가할 때는 `docs` 폴더에 `.md` 파일을 만들고 Markdown으로 내용을 작성하면 됩니다.

---

### GitHub 웹에서 commit → 사이트 확인

터미널 없이 GitHub 웹사이트에서 직접 파일을 수정하고 배포할 수 있습니다.

1. GitHub 저장소에 들어갑니다.
2. `docs` 폴더나 `mkdocs.yml` 파일을 클릭합니다.
3. 연필 아이콘(Edit)을 눌러 내용을 수정합니다.
4. 페이지 아래 **Commit changes** 버튼을 클릭합니다.
5. 커밋 메시지를 입력하고 확정합니다.

잠시 기다린 후 배포된 사이트 주소로 접속하면 변경 내용이 반영된 것을 확인할 수 있습니다.

---

### mkdocs.yml 디자인

`mkdocs.yml` 파일을 수정하면 사이트의 디자인과 구조를 바꿀 수 있습니다.

기본 예시:

```yaml
site_name: 나의 노트
site_description: MkDocs로 만든 개인 문서 사이트

theme:
  name: material          # 예쁜 테마 사용 (설치 필요)

nav:
  - 홈: index.md
  - 1장: chapter1.md
  - 2장: chapter2.md
  - 노트: note/my-note.md
```

Material 테마를 사용하려면 터미널에서 한 번 설치합니다.

```bash
pip install mkdocs-material
```

테마를 적용하면 네비게이션, 검색창, 다크모드 등이 자동으로 추가됩니다.

---

### 완성된 push → 배포

로컬에서 작업한 내용을 GitHub에 올리고 배포하는 방법입니다.

```bash
# 변경 사항 추가
git add .

# 커밋
git commit -m "노트 추가 및 디자인 수정"

# 업로드
git push
```

GitHub Actions를 설정해 두었다면 자동으로 배포됩니다.  
직접 배포하고 싶을 때는 아래 명령어를 사용합니다.

```bash
mkdocs gh-deploy
```

---

### Terminal 작업이 유용한 이유

GitHub 웹에서 직접 수정하는 것도 가능하지만, 터미널을 사용하면 더 효율적입니다.

- 여러 파일을 한 번에 수정하고 올릴 수 있음
- `mkdocs serve`로 로컬에서 미리 확인 가능
- 실수했을 때 이전 버전으로 쉽게 되돌릴 수 있음
- 자동 배포(Actions)와 함께 사용하면 작업 속도가 빨라짐

특히 노트를 자주 작성하거나 디자인을 여러 번 수정할 때 터미널 작업이 훨씬 편리합니다.

---

### 정리

| 단계                        | 내용                              |
|-----------------------------|-----------------------------------|
| 노트 준비                   | `docs` 폴더에 Markdown 파일 작성  |
| GitHub 웹에서 수정          | 웹에서 직접 편집 후 Commit        |
| mkdocs.yml 디자인           | 테마와 메뉴 구조 설정             |
| push 후 배포                | `git push` 또는 `mkdocs gh-deploy`|
| 터미널 작업의 장점          | 빠른 수정과 미리보기, 버전 관리   |

이번 장에서는 노트를 작성하고, `mkdocs.yml`로 디자인을 조정하며, GitHub에 올려 배포하는 전체 흐름을 살펴보았습니다.