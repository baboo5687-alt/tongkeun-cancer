# DB손해보험 미니 통큰암보험 · 비대면 신청 페이지

- 라이브 주소: **https://baboo5687-alt.github.io/tongkeun-cancer/**
- 파일: `index.html` (단일 파일 · 외부 라이브러리는 Pretendard 폰트 CDN만 사용)

## 신청 접수 구조

```
방문자 → 페이지 신청서 제출
        → Google Form (formResponse, no-cors POST)
        → Google Sheet 「DB손해보험_미니통큰암보험_비대면신청명단」
```

- Google Form: `DB손해보험 미니 통큰암보험 비대면 신청` (ID `1_o8frfvRhnOBFkylar7G39fCCsYxm60V6htS14keaH0`)
  - 전송 주소: `https://docs.google.com/forms/d/e/1FAIpQLScCmMmZck1GAcIztBFr423AsZyG_lYbjOfYicLCIcJ7Wk7KfA/formResponse`
- Google Sheet: `DB손해보험_미니통큰암보험_비대면신청명단` (ID `1qbilMOQ1m01iVls52uGUJhJmMMdg1_TEde-GWgynBhM`)
  - 헤더: 접수일시 · 이름 · 생년월일 · 만나이 · 연령대 · 성별 · 예상보험료 · 건강유형 · 체크항목 · 연락처 · 선호연락방법 · 병력메모 · 응답ID

## index.html 에서 수정할 곳

`<script>` 안쪽 위에 설정이 모여 있습니다.

```js
var PROTOTYPE = false;        // true 로 바꾸면 완료 화면에 '미리보기 모드' 안내가 다시 나옵니다.
var FORM_ACTION = "https://docs.google.com/forms/d/e/1FAIpQL.../formResponse";
var FORM_ENTRY = {
  name: "entry.341717311",    // 이름
  birth: "entry.344988897",   // 생년월일
  age: "entry.1171340859",    // 만나이
  band: "entry.196435601",    // 연령대
  gender: "entry.655123672",  // 성별
  premium: "entry.543523927", // 예상보험료
  health: "entry.2112853449", // 건강유형
  checks: "entry.156164911",  // 체크항목
  phone: "entry.1141948711",  // 연락처
  contact: "entry.1931631232",// 선호연락방법
  memo: "entry.1996900681"    // 병력메모
};
```

- 보험료 표: `PREMIUM` 객체 (나이대·성별별 예시 보험료)
- 보장 구성: `coverage()` 함수

## 주의

- 페이지의 보험료·보장금액은 모두 **예시**입니다. 광고물 심의 전에는 외부에 공개하지 않습니다.
- 설계사 등록번호, 심의필 번호 자리는 푸터에 placeholder로 남아 있습니다.
