# vendor/ — 얼굴 인식 라이브러리 (사이트 내장)

`index.html`(v2.4)이 CDN보다 먼저 불러오는 얼굴 인식 라이브러리입니다.

- 파일: `face-api.min.js` — `@vladmandic/face-api@1.7.15` 의 `dist/face-api.min.js`
- 출처: https://cdn.jsdelivr.net/npm/@vladmandic/face-api@1.7.15/dist/face-api.min.js
- 라이선스: MIT © Vladimir Mandic (`LICENSE.face-api.txt` 원문 동봉)
- 원본 그대로이며 맨 끝의 외부(jsDelivr) `sourceMappingURL` 주석 한 줄만 제거했습니다.
- 이 라이브러리는 100% 클라이언트에서 실행되며 수련생 정보를 어디로도 보내지 않습니다.

`models/` 에는 같은 버전 패키지의 모델 3개(매니페스트 + `.bin`)가 들어 있습니다.
업데이트 시 `index.html`의 `FACE_SOURCES` 에 있는 jsDelivr/unpkg 버전 번호도 함께 맞춥니다.
