Welcome to the nmns wiki!

서버 명세
1. noShow 가져오기
get /web/getNoShow/핸드폰번호
{noShowCount: 2, lastNoShowDate: '20180505' } or {noShowCount: 0} or {err: '휴대전화 포맷이 아닙니다.'}
2. noShow 추가하기
post /web/addNoShow
{phone: 핸드폰번호}
{result: 'ok'} or {result: 'fail'} or {err: '휴대전화 포맷이 아닙니다.'}
3. 회원가입
4. 로그인
5. 비밀번호 변경
6. 비밀번호 리셋
7. 매장 정보 모두 가져오기(계정/예약정보/회원정보/매장노쇼/알림톡 리스트)
8. Push 기능(예약취소 알림/매장 정보 변경 알림)
