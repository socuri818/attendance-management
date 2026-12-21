# 하원선생님 출퇴근·급여 정산

하원선생님의 출퇴근 기록과 급여 정산을 관리하는 웹앱입니다.

- 주소: https://socuri818.github.io/attendance-management/
- 로그인: Firebase Auth(이메일/비밀번호, Google)
- 동기화: Firestore `attendance/{familyId}` 문서 실시간 동기화(로그인한 사용자만 읽기/쓰기 가능)
- 홈 화면 앱(PWA): 아이폰 Safari에서 공유 → 홈 화면에 추가
- 아이폰 홈 화면 앱에서는 Google 로그인 창이 열리지 않을 수 있으니 이메일/비밀번호 로그인을 사용하세요.

## 가족 코드로 함께 쓰기

1. 한 분이 로그인 후 **가족 공간 만들기**로 공간을 만들면 `fam-...` 가족 코드가 생깁니다.
2. 설정(⚙) → 가족 공유 · 계정에서 **초대 링크 복사**를 눌러 다른 분께 보내면,
   링크를 연 분이 로그인/가입 후 자동으로 같은 공간에 연결됩니다.
3. 같은 공간에 연결된 기기는 기록·설정이 실시간으로 함께 유지됩니다.

## 파일

- `index.html` — 앱 전체(HTML/CSS/JS 단일 파일)
- `manifest.webmanifest`, `sw.js`, 아이콘 PNG — 홈 화면 앱(PWA)
- `firestore.rules` — Firebase 콘솔에 게시된 Firestore 보안 규칙과 같은 내용
