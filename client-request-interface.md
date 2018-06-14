1. GET
 - /
  메인 페이지(캘린더)로 이동
 - /index
  처음 페이지(로그인/회원가입/소개)로 이동
 - /error
  공통 에러페이지로 이동(렌더링 시 status code 넣어줘야 함)

2. POST
 - /signup
  회원가입 : 내역 추가하고 signin과 같은 방식으로 인증 처리
 - /signin
  로그인 : 인증, 자동로그인 시 처리, 이후 메인 페이지로 이동
 - /resetPassword
  패스워드 초기화 : 인풋 이메일에 대해 패스워드 초기화 메일 발송, 이후 메인 페이지로 이동(이메일 주소 넣어줌)

3. PUT

4. DELETE

----------websocket request-----------


