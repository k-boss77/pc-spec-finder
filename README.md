# 노트북·PC 스펙 추천기 (PC Spec Finder)

4문항(형태 · 용도 · 예산 · 우선순위)만 고르면 CPU·램·SSD·그래픽·화면 기준의 권장 스펙표와 실무 구매 체크포인트 3가지, 피해야 할 함정 스펙을 보여 주는 무료 진단 도구입니다.

- 공개 주소(Vercel, 정본): https://pc-spec-finder.vercel.app/
- 미니앱: `pickle://mini-app?id=4a55c34c-81b1-49df-89ea-c55602712332`
- 개인 프로젝트입니다. 회사(pcsunup.com) 계정·링크와 섞지 않습니다.

## 파일

| 경로 | 설명 |
| --- | --- |
| `index.html` | 페이지 전체(마크업 + CSS + JS, 외부 의존성 없음) |
| `robots.txt` | 전체 허용 + sitemap 위치 |
| `sitemap.xml` | 정규 URL 1건 |
| `.nojekyll` | GitHub Pages 에서 Jekyll 처리 생략 |

## 쿠팡 파트너스 링크

- 결과 화면의 `조건에 맞는 특가 보러 가기` 버튼은 **형태 2 × 용도 4 × 예산 4 = 32개 조합**별로 다른 쿠팡 검색 결과로 이동합니다.
- 각 조합의 검색어(예: `영상편집 노트북 RTX 4060 32GB`)를 쿠팡 파트너스 공식 `/deeplink` API(`/v2/providers/affiliate_open_api/apis/openapi/v1/deeplink`)로 변환한 **공식 파트너스 링크**(`https://link.coupang.com/a/...`, `lptag=AF3372225`)를 그대로 씁니다. 변환 결과는 `deeplinks.json`에 남겨 두었습니다.
- 링크는 자바스크립트로 만들지 않고 **파일에 적힌 정적 `<a href>` 32개**로 두었습니다. 미니앱(iPhone 화면)은 파일에 적힌 정적 `<a href>`만 열 수 있기 때문에, 조합에 맞는 링크 하나만 `hidden` 을 풀어 보여 주는 방식입니다.
- 생성 스크립트: `build_deeplinks.py`(API 호출) → `patch_cta.py`(CTA 블록 치환).
- 2026-12-28 부터 모든 쿠팡 링크(CTA 32개 검색 URL + 실상품 8개)에 쿠팡 파트너스 채널 아이디 `subid=specfinder`가 붙습니다.

## 갱신

```sh
COUPANG_PARTNERS_ACCESS_KEY="$COUPANG_PARTNERS_ACCESS_KEY" \
COUPANG_PARTNERS_SECRET_KEY="$COUPANG_PARTNERS_SECRET_KEY" \
python3 work/pc-spec-finder/build_deeplinks.py    # 32조합 deeplinks.json 재생성
python3 work/pc-spec-finder/patch_cta.py          # index.html CTA 블록 치환
mini-app update 4a55c34c-81b1-49df-89ea-c55602712332 --file work/pc-spec-finder/index.html --seen <marker>
```

키는 금고(`COUPANG_PARTNERS_ACCESS_KEY`·`COUPANG_PARTNERS_SECRET_KEY`)에만 있고 이 저장소에는 넣지 않습니다.
