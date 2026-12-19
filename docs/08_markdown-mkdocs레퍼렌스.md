**8. markdown-mkdocs 레퍼런스**

### Markdown 치트시트

#### 텍스트 강조
```markdown
*기울임* 또는 _기울임_
**굵게** 또는 __굵게__
***굵은 기울임***
~~취소선~~
```

#### 목록
**순서 없는 목록**
```markdown
- 항목1
- 항목2
  - 하위 항목
```

**순서 있는 목록**
```markdown
1. 첫 번째
2. 두 번째
3. 세 번째
```

#### 링크와 이미지
```markdown
[링크 텍스트](https://example.com)
![이미지 설명](image.png)
```

#### 인용문
```markdown
> 인용문입니다.
> 여러 줄도 가능합니다.
```

#### 코드
```markdown
인라인 코드: `code`

코드 블록:
```python
print("Hello")
```
```

#### 표
```markdown
| 제목1 | 제목2 |
|-------|-------|
| 내용1 | 내용2 |
| 내용3 | 내용4 |
```

#### 수평선
```markdown
---
```

#### 체크박스
```markdown
- [ ] 할 일
- [x] 완료된 일
```

#### 각주
```markdown
본문 내용[^1]

[^1]: 각주 설명
```

#### 줄바꿈
문장 끝에서 스페이스 두 번 입력 후 엔터를 치면 줄바꿈됩니다.

#### 이스케이프
특수문자를 그대로 표시할 때 `\`를 앞에 붙입니다.
```markdown
\* 별표 그대로 표시
```

---

### MkDocs 기본 설정

`mkdocs.yml` 파일에서 사이트를 설정합니다.

#### docs_dir / site_dir
```yaml
docs_dir: docs      # 문서가 있는 폴더 (기본값)
site_dir: site      # 빌드 결과물이 생성되는 폴더
```

#### nav (메뉴 구성)
```yaml
nav:
  - 홈: index.md
  - 가이드:
    - 시작하기: guide/start.md
    - 고급: guide/advanced.md
```

#### theme (테마 설정)
```yaml
theme:
  name: material
  language: ko
  palette:
    - scheme: default      # 라이트 모드
      primary: indigo
      toggle:
        icon: material/brightness-7
        name: 다크 모드로 전환
    - scheme: slate        # 다크 모드
      primary: indigo
      toggle:
        icon: material/brightness-4
        name: 라이트 모드로 전환
```

#### 로고와 파비콘
```yaml
theme:
  logo: assets/logo.png
  favicon: assets/favicon.ico
```

#### plugins (플러그인)
```yaml
plugins:
  - search
  - tags
```

#### markdown_extensions (Markdown 확장)
```yaml
markdown_extensions:
  - admonition          # 주석 박스
  - pymdownx.details
  - pymdownx.superfences
  - tables
  - footnotes
  - attr_list
```

#### extra / copyright
```yaml
extra:
  social:
    - icon: fontawesome/brands/github
      link: https://github.com/사용자이름

copyright: Copyright &copy; 2026 내 이름
```

#### 주석 박스 (Admonition)
`admonition` 확장을 사용하면 예쁜 박스 형태로 내용을 강조할 수 있습니다.

```markdown
!!! note "참고"
    참고 내용을 여기에 작성합니다.

!!! warning "주의"
    주의해야 할 내용입니다.

!!! tip "팁"
    유용한 팁입니다.
```

---

### 정리

| 구분              | 주요 내용                              |
|-------------------|----------------------------------------|
| Markdown          | 텍스트 강조, 목록, 링크, 표, 코드 등   |
| MkDocs 설정       | nav, theme, plugins, extensions        |
| 디자인            | 다크/라이트 모드, 로고, 파비콘         |
| 확장 기능         | admonition(주석 박스), 검색 등         |

이번 장에서는 Markdown 주요 문법과 MkDocs 설정 방법을 한눈에 볼 수 있도록 정리했습니다.  
필요한 부분을 복사해서 `mkdocs.yml`이나 문서에 바로 활용하면 됩니다.