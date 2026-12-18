# 노을마루 주식회사 공식 웹사이트 (Noeulmaru Co., Ltd.)

순수 정적 HTML/CSS 웹사이트입니다. 빌드 과정 없이 Cloudflare Pages에 바로 연결할 수 있습니다.

## 페이지 구성

| 경로 | 파일 | 설명 |
| --- | --- | --- |
| `/` | `index.html` | 국문 메인 (회사소개·대표 인사말·3대 핵심사업·문의) |
| `/en/` | `en/index.html` | 영문 메인 (국문과 1:1 대응) |
| `/privacy.html` | `privacy.html` | 개인정보처리방침 (국·영문 병기, 시행일 2026-12-18) |
| `/terms.html` | `terms.html` | 서비스 이용약관 (국문 + 영문 요약, 시행일 2026-12-18) |
| `/support.html` | `support.html` | 앱 지원·고객센터 (국·영문 병기) |

공통 스타일: `style.css` (네이비·딥 틸·아이보리, 반응형)

## Cloudflare Pages 연결

1. Cloudflare 대시보드 → Workers & Pages → Create → Pages → Connect to Git
2. GitHub 저장소 `jaeholee1968-eng/noeulmaru-web` 선택
3. 빌드 설정: Framework preset `None`, Build command 비움, Build output directory `/` (루트)
4. 배포 후 커스텀 도메인 연결

## 법인 정보

- 노을마루 주식회사 / Noeulmaru Co., Ltd.
- 대표이사: 이재호 / Jae Ho Lee
- 법인등록번호: 110111-0976530 · 사업자등록번호: 296-87-04326 · D-U-N-S: 697355689
- 주소: 서울시 성동구 행당로8길 8
- 이메일: contact@noeulmaru.com
