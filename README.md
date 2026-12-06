# ai-class-apply · 릴스블러 AI 클래스 신청서

인스타그램 `@reels_veler` 의 AI 클래스(기초반 원데이 · 중급반 4주 과정) 수강 신청 페이지입니다.
정적 페이지 한 장(`index.html`)이며, 신청서는 Google Forms `formResponse` 로 바로 전송되어
Google Drive `AI 수강생` 폴더의 응답 시트에 쌓입니다.

- 배포: GitHub Pages (main 브랜치 `/`)
- Google Forms
  - AI 수강생 기초반: `1QCssEyJp7Wa8lOxswlEISA7bb0gmfRneBFsTjOwfL2o`
  - AI 수강생 중급반: `1dIXMSSN84ixZkpqmTGGETNYdpTInzbvdXRvkDP0FvxA`

## 수정 방법

`index.html` 안에서 두 곳만 고치면 됩니다.

1. **수업 목록** — `const COURSES = [...]`
   각 항목: `type`(반 배지) `status`(모집중 / 마감 임박 / 마감) `title` `place` `chips`(회차 날짜)
   `capacity` `fee` `full`(폼에 기록될 문장) `open`(false 면 신청 버튼 비활성)
2. **폼 연결** — `const FORMS = { basic: {...}, intermediate: {...} }`
   `action` 은 `.../formResponse` 주소, `entries` 는 질문별 `entry.숫자` ID.

   ⚠️ 여기서 `entry` 번호는 폼 HTML의 `FB_PUBLIC_LOAD_DATA_` 에서 **각 항목 배열의 5번째 값
   (`[질문ID10진수, ...]`)** 입니다. 배열의 첫 번째 숫자는 itemId 라서, 그걸 넣으면
   Google이 조용히 빈 응답만 저장합니다(에러 없음). 질문ID(16진수, 예 `1ac6ac8e`)를
   10진수로 바꾼 값이 `entry` 번호입니다.

> Public 저장소입니다. 계좌번호·전화번호 등 개인정보는 이 파일에 넣지 마세요.
> (입금 계좌는 신청 접수 후 문자/DM으로 개별 안내)

## 로컬 확인

```bash
python3 -m http.server 8000   # http://localhost:8000
```
