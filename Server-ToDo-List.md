## 로그인 framework
passport 적용 방법
18.06.04 로그인까지 함<br />
Clear 로그인 이후에 다른 request에 대한 인증하는 것까지 해야 함<br />
Clear 로그아웃, 로그아웃 후 request가 거절되는지까지 봐야 함<br />
18.06.13 로그인, 로그아웃, 세션관리까지 함<br />
TODO: 회원가입 및 로그인 시 DB에 있는 값으로 로그인 해야 함<br />
TODO: 아래 에러 처리 해야 함<br />
(node:11816) UnhandledPromiseRejectionWarning: Unhandled promise rejection (rejection id: 2): ReferenceError: newWebUser is not defined<br />
(node:11816) [DEP0018] DeprecationWarning: Unhandled promise rejections are deprecated. In the future, promise rejections that are not handled will terminate the Node.js process with a non-zero exit code.<br />
TODO: 프로파일 통해서 Local DB로 연동 할 수 있는 방법 구현<br />
TODO: 로그인 시도 시 클라이언트 쿠키에 이메일 저장하여 다시 이메일 입력하지 않도록 하기<br />
TODO: 로그인 실패 시 렌더링 data 추가하기<br />
TODO: 회원가입 실패 시 렌더링 data 추가하기<br />
TODO: 비밀번호 reset<br />

## email 전송 방법
email 전송 수단 조사
## 서버 명세 구체화
Web UI mock up 작업 후 그에 따라서 구체화 한다.
## Server에서 Web으로 Push 주는 방법 조사
예: socket.io 