# 이주연 포트폴리오 — 선(線)이 걷는 이야기책

웹툰 작가·스토리 크리에이터 **이주연**의 정적 포트폴리오 웹사이트입니다.  
GitHub Pages에 바로 배포할 수 있도록 필요한 파일만 정리되어 있습니다.

## 📁 폴더 구성

```text
github-pages/
├── index.html       # 메인 포트폴리오 페이지
├── favicon.svg      # 브라우저 탭 아이콘
├── media/           # 포트폴리오에 실제 사용되는 이미지 (42개)
├── .nojekyll        # GitHub Pages Jekyll 처리 비활성화
├── .gitignore       # 불필요한 OS/임시 파일 제외
└── README.md        # 배포 안내 문서
```

---

## 🚀 GitHub에 올리고 홈페이지(GitHub Pages)로 공개하는 방법

### 방법 1. GitHub 웹사이트에서 직접 업로드 (가장 쉬움 · Git 설치 불필요)

1. [GitHub](https://github.com/)에 로그인 후 오른쪽 상단 **`+` → `New repository`** 클릭
2. **Repository name** 입력 (예: `portfolio` 또는 `내아이디.github.io`) → **`Public`** 선택 → **`Create repository`** 클릭
3. 생성된 저장소 화면에서 **`uploading an existing file`** 링크 클릭
4. 이 `github-pages` 폴더 **안의 내용물 전체**(`index.html`, `favicon.svg`, `media` 폴더, `.nojekyll`, `.gitignore`, `README.md`)를 드래그해서 업로드
   > 💡 주의: `github-pages` 폴더 자체를 통째로 올리지 말고, **폴더 안의 파일들과 `media` 폴더**가 저장소 최상위(루트)에 위치하도록 올려주세요.
5. 아래 **`Commit changes`** 버튼 클릭
6. 저장소 상단 **`Settings`** → 왼쪽 메뉴 **`Pages`** 클릭
7. **Build and deployment** 아래 **Source**를 `Deploy from a branch`로 두고, **Branch**를 `main` / `/ (root)`로 선택한 뒤 **`Save`** 클릭
8. 1~2분 후 상단에 표시되는 주소(`https://내아이디.github.io/저장소이름/`)로 접속 확인!

### 방법 2. Git 명령어로 올리기 (Git 설치 시)

```bash
cd github-pages
git init
git add .
git commit -m "Deploy portfolio to GitHub Pages"
git branch -M main
git remote add origin https://github.com/내아이디/저장소이름.git
git push -u origin main
```

---

## 💡 카카오톡 / SNS 공유 썸네일 팁

`index.html`에 Open Graph(`og:title`, `og:description`, `og:image`) 메타태그가 이미 포함되어 있습니다.  
카카오톡 등에서 미리보기 이미지가 가장 안정적으로 표시되길 원한다면, GitHub Pages 배포가 끝난 뒤 `index.html` 상단의 `og:image`와 `twitter:image` 경로를 아래처럼 전체 URL로 바꿔주면 더욱 확실합니다:

```html
<meta property="og:image" content="https://내아이디.github.io/저장소이름/media/image2.png" />
<meta name="twitter:image" content="https://내아이디.github.io/저장소이름/media/image2.png" />
```
