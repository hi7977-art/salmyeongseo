# 살명서 — 상품 모아보기

유튜브 쇼츠(살명서, [@salmyeongseo](https://www.youtube.com/@salmyeongseo))에 나온 꿀템을
**번호(#001~)로 바로 찾는** 모바일 우선 페이지입니다.

- 라이브: <https://hi7977-art.github.io/salmyeongseo/>
- 구성: 정적 파일만 (프레임워크·빌드 없음, 외부 요청은 썸네일 이미지뿐)

## 새 상품 추가하기

`products.json`의 `products` 배열 **맨 뒤에 한 덩어리만** 추가하면 목록·검색·번호칩에 자동 반영됩니다.

```json
{
  "no": "007",
  "id": "my-item",
  "title": "상품 이름",
  "hook": "영상에서 한 줄로 소개한 문구",
  "tags": ["검색어", "별칭", "카테고리"],
  "img": "thumbs/my-item.webp",
  "url": "https://link.coupang.com/a/XXXXXXXX",
  "video": "https://youtube.com/shorts/XXXXXXXXXXX"
}
```

- `no` — 0을 채운 세 자리(`007`). 번호칩과 `#007` 해시 이동이 이 값을 씁니다.
- `tags` — 제목에 없는 말로도 찾히게 하는 검색어(예: `케요네즈`).
- `img` — `thumbs/` 안의 정사각 썸네일(480×480 webp 권장). 없으면 파일만 빼면 됩니다.
- `video` — 비우거나 지우면 카드에서 영상 버튼이 사라집니다.
- `updated` — 상단에 "OO 기준"으로 표시되는 날짜를 함께 고쳐 주세요.

`index.html` 안의 `fallback-data`는 파일을 직접 열었을 때(fetch 불가) 쓰는 사본입니다.
평소에는 `products.json`이 우선이므로 고치지 않아도 되지만, 손볼 때는 둘을 같이 맞춰 주세요.

## 구조

```
index.html          페이지 (검색·번호 이동·강조 로직 포함, 외부 라이브러리 없음)
products.json       상품 데이터
thumbs/*.webp       상품 썸네일 (쇼츠 원본 클립에서 추출)
```

## 로컬에서 보기

```sh
cd site && python3 -m http.server 8000
# http://localhost:8000
```

## 고지

쿠팡 파트너스 활동의 일환으로 이에 따른 일정액의 수수료를 제공받습니다.
