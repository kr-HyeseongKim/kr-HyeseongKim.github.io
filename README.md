# Hyeseong Kim — 개인 홈페이지

GitHub Pages로 운영되는 홈페이지입니다. 글 내용은 편집기에서 게시하고, 디자인과 사진·CV는 이 저장소에 있습니다.

## 내용 수정하는 법

[편집기](https://hyeseong-admin.web.app)에 로그인해서 고친 뒤 **게시하기**를 누릅니다. 새로고침하면 바로 보입니다. 사진과 CV도 편집기의 **기본 정보**에서 바꿉니다.

`content/data.json`은 게시할 때마다 자동으로 저장되는 백업입니다. 편집기의 데이터베이스에 연결되지 않을 때만 쓰이므로, **여기서 직접 고쳐도 홈페이지에 반영되지 않습니다.**

## 파일 구성

| 파일 | 내용 |
|---|---|
| `content/data.json` | 게시된 내용의 백업 (이름, 소개, 링크, 섹션과 모든 항목) |
| `profile.jpg` | 프로필 사진 |
| `Hyeseong Kim_CV.pdf` | CV 파일 |
| `cv.pdf` | 같은 CV (예전에 공유한 링크용) |
| `favicon.*`, `apple-touch-icon.png`, `icon-*.png`, `site.webmanifest` | 탭·즐겨찾기·홈 화면 아이콘 |
| `index.html`, `style.css`, `site.js` | 디자인 (내용 수정 시 건드릴 필요 없음) |

## data.json의 형식 (참고)

- 섹션 `type`: `text`(글), `entries`(경력·학력형), `publications`(논문형), `presentations`(발표형)
- 섹션 `page`: `main`(메인 페이지) 또는 `separate`(왼쪽 메뉴 아래 별도 페이지)
- `hidden: true`인 섹션이나 항목은 홈페이지에 보이지 않습니다.
- 날짜 `kind`: `range`(기간), `single`(기일), `ongoing`(시작 – present), `none`(없음)
- 논문 `status`: `published`(표시 없음), `submitted`, `review`(Under review)
- `highlight`에 적은 이름(예: `Kim, H.`)은 저자 목록에서 굵게 표시됩니다.
