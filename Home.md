Welcome to the nmns wiki!

서버 명세
1. noShow 가져오기
get /web/getNoShow/핸드폰번호
{noShowCount: 2, lastNoShowDate: '20180505' } or {noShowCount: 0} or {err: '휴대전화 포맷이 아닙니다.'}
2. noShow 추가하기
post /web/addNoShow
{phone: 핸드폰번호}
{result: 'ok'} or {result: 'fail'} or {err: '휴대전화 포맷이 아닙니다.'}