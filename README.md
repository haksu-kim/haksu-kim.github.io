# 앱 지원 사이트

iPhone 앱의 지원 안내, 개인정보 처리방침, 이용약관을 앱별로 모아 둔 정적 사이트입니다.
GitHub Pages로 배포하며 빌드 과정이 없습니다(`.nojekyll`). HTML을 고쳐 `main`에 푸시하면 1~2분 뒤 반영됩니다.

주소: https://haksu-kim.github.io/

## 구조

| 파일 | 용도 |
|---|---|
| `index.html` | 앱 목록. App Store Connect의 **마케팅 URL** |
| `app-ads.txt` | AdMob 판매자 확인 파일. 도메인 맨 위에 있어야 하며 같은 AdMob 계정의 모든 앱이 함께 씀 |
| `assets/site.css` | 모든 페이지의 공통 스타일 (외부 글꼴·스크립트 없음) |
| `<앱>/index.html` | 지원·문의·자주 묻는 질문. App Store Connect의 **지원 URL** |
| `<앱>/privacy/index.html` | 개인정보 처리방침. App Store Connect의 **개인정보 처리방침 URL** |
| `<앱>/terms/index.html` | 이용약관 |
| `<앱>/icon.svg` | 앱 아이콘 |

페이지 사이 링크는 모두 상대 경로입니다.

## 앱 추가

1. `homelog/` 폴더를 복사해 새 앱의 영문 이름으로 바꾸고 내용을 고칩니다.
2. `index.html`의 앱 목록에 항목을 추가합니다.
3. 같은 AdMob 계정이면 `app-ads.txt`는 그대로 둡니다.
4. 문의 메일은 모든 앱이 `rootlab26@gmail.com` 하나를 같이 씁니다. 메일 링크의 제목(`?subject=` 뒤)만 앱 이름으로 바꿉니다(예: `[집일지] 문의`).

## 주의

- 출시한 앱은 앱 안에 이 주소가 들어 있으므로 **폴더 이름(주소)을 바꾸지 않습니다.**
- 개인정보 처리방침을 고치면 시행일과 각 앱 저장소의 요약(집일지: `HomeLog/Docs/APP_STORE.md`)도 맞춥니다.

## 집일지

- 지원 URL: https://haksu-kim.github.io/homelog/
- 개인정보 처리방침 URL: https://haksu-kim.github.io/homelog/privacy/
- 이용약관: https://haksu-kim.github.io/homelog/terms/
- 문의 메일: rootlab26@gmail.com (앱 코드: `AppConfig.supportEmail`, 메일 제목 `[집일지] 문의`)
- 앱 코드의 주소: HomeLog 저장소 `HomeLog/App/AppConfig.swift`의 `supportURL`, `privacyPolicyURL`
