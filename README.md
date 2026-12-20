# 평가원 세계 관측도

링크를 받은 누구나 세계와 주역 프로필을 편집할 수 있고, 한 사람이 저장하면 모든 사람 화면에 바로 반영되는 세계 지도예요.

- 화면: `index.html` (GitHub Pages로 올림)
- 공용 저장소: Firebase Firestore (무료 Spark 요금제로 충분)
- 설정: `firebase-config.js`, 권한 규칙: `firestore.rules`

편집할 때마다 `history` 컬렉션에 기록이 남아서, 누가 실수로 지운 세계도 Firebase 콘솔에서 찾아 되살릴 수 있어요.
