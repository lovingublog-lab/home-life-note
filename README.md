# 생활앱노트

앱 개발·판매자가 직접 작성하는 일상 속 앱 소개·활용 안내 채널입니다.

- 사이트: https://homelifenote.com/
- 영문 브랜드: Everyday Apps Journal
- 작성 기준: EDITORIAL_GUIDE.md 및 lovingublog-lab/auto-seo-blog의 BLOG_FLEET.md
- 실행: npm install 후 npm run build
- 배포: main 푸시 또는 GitHub Actions 수동 실행

## 2026-12-03 운영 전환

사용자 요청에 따라 기존 글 45편과 사용하지 않는 대표이미지 45개를 제거했습니다. 기존 소스는 archive/pre-app-relaunch-20261203 브랜치에 보존되어 있습니다. 복구가 필요한 파일은 해당 브랜치에서 확인할 수 있습니다.

도메인과 저장소 이름은 유지합니다. 정기 자동 발행과 AdSense 스크립트를 제거했으며, 새 앱 글은 사용자의 요청에 따라 작성합니다.

앱 글에는 appName, appStoreUrl, sourceCheckedAt을 기록하고, 앱 개발·판매 관계를 disclosure로 표시합니다. 앱 화면은 PNG·JPG·WebP, 필요한 설명 도식은 SVG를 사용할 수 있습니다.
