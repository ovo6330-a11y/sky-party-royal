SKY PARTY ROYAL 3D
1. index.html을 브라우저에서 열면 로컬 게임 (인터넷 CDN 필요).
2. Firebase Console https://console.firebase.google.com/ 프로젝트 생성, 웹 앱 추가, Authentication 익명 로그인 활성화, Firestore 데이터베이스 생성.
3. firebase-config.js에 웹 앱 config 입력. Firestore Rules 탭에 firestore.rules 내용 게시.
4. GitHub 공개 저장소 생성 후 index.html과 firebase-config.js 업로드. Settings > Pages > Deploy from a branch > main / root > Save.
5. 필요한 경우 Firebase Authentication Settings > Authorized domains에 사용자명.github.io 등록.
6. 두 기기에서 같은 Pages URL 및 방 코드를 입력하고 연결 표시, 채팅, 탭, 마블 공유 확인.
주의: 방 코드는 접근 비밀번호가 아님. 규칙은 친구끼리 테스트용이며 인증 사용자 간 공개 방 읽기/마블 덮어쓰기를 허용함. 마블은 공유되는 한 사람+AI 보드이며 독립적인 다인 턴 서버가 아님. 아케이드, 퍼즐, 레이싱, 루미큐브는 개인 플레이. 3D/2D 버튼으로 원본 도시명 보드 확인 가능. 실제 배포/브라우저 테스트는 미실시.
