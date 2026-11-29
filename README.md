# 공개 사이트 파일 (D-080)

GitHub Pages 사용자 사이트 저장소(`dlsxj101.github.io`, 공개)에 그대로 올린다. 코드 저장소(peridoc)는 비공개라 Pages를 쓸 수 없다.

| 파일 | 주소 | 용도 |
|---|---|---|
| `index.html` | `https://dlsxj101.github.io/` | Play 등록정보의 "웹사이트", 영어 소개 페이지 |
| `peridoc/privacy.html` | `https://dlsxj101.github.io/peridoc/privacy.html` | Play 개인정보처리방침 URL |
| `app-ads.txt` | `https://dlsxj101.github.io/app-ads.txt` | AdMob 판매자 확인(앱 ID를 받은 뒤 채움) |

연락처는 dlsxj101@gmail.com(사용자 지정, 2026-11-19). 내용 원본은 `docs/privacy-policy.md`.

## 언어별 소개 페이지 (D-093)

`index.html`(영어, 사이트 맨 위)·`<언어>/index.html`·`sitemap.xml`·`robots.txt`·`assets/`는 `python tools/build_site.py`가
`docs/store-listing/<로캘>.txt`(스토어 등록정보 원본)로 만든다. 손으로 고치지 말고 등록정보를 고친 뒤 다시 만든다.
페이지마다 검색용 설명, canonical, 언어별 대체 주소(hreflang), 공유 미리보기(Open Graph), 앱 구조화 데이터(JSON-LD)가 들어간다.
