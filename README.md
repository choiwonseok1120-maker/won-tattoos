# Won Tattoos 웹사이트

도쿄 신오카치마치의 반려동물 타투 아티스트 Won 의 가격 안내 사이트입니다.
일본어 / English / 한국어 / 简体中文 / 繁體中文 을 지원하며, 설치나 빌드가 필요 없는 정적 사이트입니다.

## 폴더 구성
| 경로 | 내용 |
|---|---|
| `site/index.html` | 페이지 전체 (디자인·문구·가격·계산기) |
| `site/img/` | 사진 |

## 가격·문구 수정
- 가격: `site/index.html` 아래쪽 스크립트의 `P`(사이즈별 가격), `RATE`(2마리 이상 비율), `ADD`·`DECO`(추가 디자인)
- 손님 후기(お客様の声): 사진을 `site/img/reviews/` 에 넣고, 스크립트의 `REVIEWS` 에 한 줄 추가 `[파일, 폭, 높이, [일본어, 영어, 한국어, 간체, 번체 설명]]`
- 문구: 같은 스크립트의 `T` — 한 줄에 `[일본어, 영어, 한국어, 간체, 번체]` 순서

## 공개 (자동)
`main` 브랜치에 올리면 GitHub Actions 가 `site/` 폴더를 GitHub Pages 에 자동 배포합니다.
주소: https://choiwonseok1120-maker.github.io/won-tattoos/
