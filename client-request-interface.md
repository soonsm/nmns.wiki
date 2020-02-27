# HTTP
## GET
0. /
  노쇼 조회 페이지
  - 데이터: {noShowCount: 등록된 총 노쇼 개수, searchCount: 노쇼 조회 수, visitCount: 사용자 방문 횟수(처음 방문시 1), addNoShowCount: 사용자의 노쇼 등록 횟 수}
1. /home
  메인 페이지(캘린더)로 이동
  - 데이터: {user: 사용자 객체, kakaotalk: 카카오톡 아이디, tips: 팁, logoUrl: 로고 이미지 URL}
2. /index
  처음 페이지(로그인/회원가입/소개)로 이동
3. /error
  공통 에러페이지로 이동(렌더링 시 status code 넣어줘야 함)
4. /signup
  회원가입 페이지로 이동함. 
  렌더링 시 kakaotalk 넣어주면 회원가입 object에 넣어줌 / authRequired=true 넣어주면 곧바로 3번째 가입완료 페이지로 이동함
5. /naver
  네이버 연동용 콜백 페이지. 네이버 API에 등록 필요.
  naver.marko 로 렌더링한다.
6. /addNotice/title=${제목}&&contents=${내용}
- 공지사항 입력(테스트 용도)

## POST
**1. /signup**
- 회원가입 요청
- 데이터(**FORMDATA**) : {"email":${회원 가입하는 이메일, string}, **"snsType": ${SNS 연동(KAKAO, NAVER) 연동이 아닌 경우 값 없음, string, optional} "password":${비밀번호(SNS 연동이 아닌 경우에는 필수 값), string, optional}, "snsLinkId" : ${SNS에서 부여한 사용자 id(SNS 연동인 경우 필수 값), string, optional}**, "shopName":${매장이름, string, optional}, "bizBeginTime":${매장 운영 시작시간, string, HHmm}, "bizEndTime":${매장 운영 종료시간, string, HHmm}, "useYn":${알림톡 사용여부, string}, "callbackPhone":${알림톡 사용 시 예약취소 알림톡 받을 전화번호, string, optional}, "notice":${알림톡 안내 내용, string, optional}, "cancelDue":${취소가능시간, string, optional}, "kakaotalk":${카카오톡 연동, string, optional}, **"logo":${매장 이미지, binary, optional}**}
* 응답 : HTTP status code로 응답 / {"status":${응답코드(200: 정상, 400:에러), string}, "message":${오류내용, string}}로 데이터 전달

**2. /signin**
- 로그인 : 인증, 자동로그인 시 처리, 이후 메인 페이지로 이동

**3. /resetPassword**
- 패스워드 초기화 : 인풋 이메일에 대해 패스워드 초기화 메일 발송, 결과 json으로(성공/실패)
- 데이터: {email: ${email}}
- 응답: 성공이면 200, 실패면 404

**4. /sendVerification**
- 인증 이메일 다시 보내기
- 데이터 : **{email: ${email, string, optional}}**
- 응답 : HTTP status code로 응답 / {"status":${오류코드, string}, "message":${오류내용, string}}로 데이터 전달 (정상이면 "200")
- **데이터 email이 있으면 해당 이메일로 보내고, 없으면 세션정보에서 찾아서 보낸다.**

**5. /sns_siginin**
  * 네이버/카카오 아이디로 로그인/회원가입 : 네이버/카카오로부터 제공받은 정보를 전달함, 이미 로그인 된 상태에서는 보내지 않는다. 그런 경우는 41번 참조
  * 데이터: {snsLinkId: ${SNS에서 부여한 id, string}, snsType: ${SNS 종류(KAKAO, NAVER), string}, snsEmail: ${SNS email, string, optional} }
  * 이미 로그인 되어있는 상태에서 연동하는 경우 응답: /로 redirect
  * 회원가입이 되있는 경우 응답: 로그인 처리 후 {"status": "200"}
  * 회원가입이 되어있지 않은 사용자에 대한 응답: {"status": "200", "sns": {snsType: ${sns 종류(NAVER, KAKAO), string}, snsLinkId: ${SNS에서 부여한 id, string}, snsEmail: ${SNS email(회원가입 화면의 email input에 채워질 데이터), string}}}

**6. /naver_link**
* 네이버 계정 연동 요청: 내 계정과 네이버 계정을 연동하여 네이버를 통한 로그인이 가능하도록 함
* 로그인이 되어 있는 상태에서만 요청 가능함.
* 데이터: {naverEmail: ${Naver email, string} snsLinkId: ${SNS에서 부여한 id, string}}
* 정상 응답: HTTP response로 {"status": "200"}과 함께 Websocket으로 41번 API 형식으로 응답을 준다. 
* 로그인이 되어 있지 않은 경우 응답: HTTP status code로 응답 / {"status":${오류코드, string}, "message":${오류내용, string}}로 데이터 전달

# Websocket request

* 서버에서 socket.on("${요청위치}", function(data){console.log(data);}); 와 같이 접근

* 서버 응답은 항상 {"type":"response", "status":${요청결과, boolean, 성공true 실패false}, "message":${실패일 경우 실패메시지, string, optional}, "data":${데이터}}로 이루어짐

* 서버 푸시는 항상 {"type":"push", "data":[{"id":${푸시 id, string}, "title":${푸시 제목, string}, "body":${푸시 내용, string, optional}, "data" : ${푸시에 필요한 데이터, object, optional}}]}로 이루어짐
* 서버 푸시는 주는 위치 "message"임. id, title 필수(클라이언트 구현 완료)
* 서버 푸시에서 예약 취소에 대한 실시간 처리인 경우, response.data.data : {"type":"cancel reserv"(고정), "id":${예약 id, string}, "manager":${해당 예약 담당자 id, string}}
* 클릭시 url연결해야 하는 경우, response.data.data:{"url":${연결할 url(프로토콜 포함), string}}
* 서버에서 **알림톡 전송 성공 등 알럿 띄워줘야 하는 경우** 주는 위치는 "message", 데이터는 {"type":"alert", "data":{"body":${알림 띄워줄 내용, string}}}
* 아래 서버응답은 data부분만 표시

* optional 표시가 없는 것은 required




**(서버구현완료)1. NoShow 조회**

 - 요청 위치 : "get noshow", 데이터 : {"contact":${고객 모바일, string}}
 - ㄴ데이터에 contact는 반드시 존재
 - 응답 형식 : "data":{"summary":{"contact":${고객 모바일, string}, "noShowCount": ${노쇼 카운트, int}, "lastNoShowDate":${날짜, string, YYYY-MM-DD, optional}}, "detail:[{"id":${노쇼ID, string}, "date":${날짜, string, YYYYMMDD}, "noShowCase":${매장 코멘트, string, optional, "늦음" "노쇼" 등 라벨}}]
 - 노쇼 카운트가 없으면 0으로 보내줘야함

**2.(서버구현완료) NoShow 등록**

 - 요청 위치 : "add noshow", 데이터 : {"id":${노쇼 ID, string}, "contact":${고객 모바일, string}, "name":${고객 이름, string, optional},"noShowCase":${매장 코멘트, string, optional}, "date":${노쇼 날짜, string, YYYYMMDD}}
 - 응답 형식 : "data":{"id":${노쇼 ID(요청한대로), string}, "contact":${고객 모바일(요청한대로), string}, "name":${등록한 고객 이름, string, optional}, "noShowCount": ${노쇼 카운트}, "date":${날짜, string, YYYYMMDD}]}




**(서버구현완료)3. NoShow 삭제**

 - 요청 위치 : "delete noshow", 데이터 : {"id":${노쇼ID, string}}
 - 응답 형식 : "data":없음(status = true이면 성공, 실패면 false)


**(서버 구현 완료)3.5. 매장정보 조회(클라이언트 완료)**

 - 요청 위치 : "get info", 데이터 없음
 - 응답 형식 : "data":{email, authStatus(BEFORE_EMAIL_VERIFICATION(인증전), EMAIL_VERIFICATED(인증됨)), bizBeginTime(영업시작시간 HHmm), bizEndTime(영업종료시간, HHmm), signUpdate(가입일 YYYYMMDD), shopName(상호), bizType(업종), isFirstVisit(첫방문 여부, true, false), newAnnouncement(새로운 공지사항 갯수, number), kakaotalk(카카오톡 연동여부, boolean), naver(네이버 연동여부, boolean), logo(로고 이미지 경로, string, optional), **logoFileName(로고 이미지 원본 이름, string, optional)**
alrimTalkInfo = {useYn: 'N',
            callbackPhone: null,
            cancelDue: '3시간',
            notice: '예약시간을 지켜주세요.'}}

(서버 구현 완료)4. 매장정보 수정(클라이언트 완료)

 - 요청 위치 : "update info", 데이터 : {shopName(옵션), bizBeginTime(옵션), bizEndTime(옵션), bizType(옵션), logo(옵션, 로고파일 삭제시에만 적용, null로 보냄)} 
 - 응답 형식 : status = true, false로 결과 확인



(서버 구현 완료) 4-1. 매니저 추가(클라이언트 완료)
 - 요청 위치 : "add manager", 데이터 : {"id": ${매니저 키}, "name":${매니저 이름, string}, "color":${저장할 색깔, string, #RRGGBB, optional}}
 - 응답 형식 : {"id": ${매니저 키}}

(서버 구현 완료) 4-2. 매니저 수정(클라이언트 완료)
 - 요청 위치 : "update manager", 데이터 : {"id": ${매니저 키}, "name":${변경후 매니저 이름, string}, "color":${변경할 색깔, string, #RRGGBB}} 
 - 응답 형식 : {"id": ${매니저 키}}

(서버 구현 완료) 4-3. 매니저 삭제(클라이언트 완료)
 - 요청 위치 : "delete manager", 데이터 : {"id": ${매니저 키}}
 - 응답 형식 : {"id": ${매니저 키}}

(서버 구현 완료) 4-4. 매니저 조회(클라이언트 완료)
 - 요청 위치 : "get manager", 데이터 : 데이터 없음(모든 매니저 조회만 가능)
 - 응답 형식 : "data":[{"id": ${매니저 키}, "name":${매니저 이름, string}, "color":${매니저 색깔, string, #RRGGBB}}]

**4-5. 로고 파일 업로드**
 - 요청 위치 : "upload logo", 데이터 : **{fileData:${arraybuffer 이미지}, fileName:${파일이름, string}}**
 - 응답 형식 : "data":{logo:${로고파일 경로, string}}

(서버 구현 완료)5.비밀번호 변경(클라이언트 완료)
 - 요청 위치 : "update password", 데이터 : {**"currentPassword":${현재 패스워드, string}, "newPassword":${변경할 패스워드, string}**}
 - 응답 형식 : status = true이면 성공, false이면 실패(message에 실패 원인 나옴)


(위 5가지는 이메일 인증 전에도 가능) - (서버 구현 완료)


**(서버 구현 완료)6. 예약 추가(구현 완료)(클라이언트 완료)**

 - 요청 위치 : "add reserv"
- 요청 데이터 : {"id": ${예약키}, "type":${예약/일정 구분, string, R(예약)/T(일정), optional, default: R}, "name":${고객 이름 혹은 일정이름, string, optional}, "contact":${고객 전화번호, string, optional}, "start":${시작일시, string, YYYYMMDDHHmm}, "end":${종료일시, string, YYYYMMDDHHmm}, "isAllDay":${하루종일여부, boolean, optional}, "manager":${담당 매니저 id, string, optional}, "etc":${부가정보, string, optional},
**contents: ${시술 혹은 일정 리스트, json string, ex: "[{'id': 0, 'value':'네일케어'},{'id': 1, 'value':'페디케어'}]", optional}**
- 응답 데이터 : {"id": ${예약키}}
- type 이 R(예약)이면 contact 필수, T(일정)이면 name 필수

**(서버 구현 완료)7. 예약 수정(구현 완료)**

 - 요청 위치 : "update reserv"
 - 수정된 요청 데이터 : {"id": ${예약키, string}, "status": ${상태, string, 값: RESERVED, CANCELED, DELETED, NOSHOW, **optional**}, "type":${예약/일정 구분, string, R(예약)/T(일정), optional, default: R}, "name":${고객 이름 혹은 일정이름, string, optional}, "contact":${고객 전화번호, string, **optional**}, "start":${시작일시, string, YYYYMMDDHHmm, **optional**}, "end":${종료일시, string, YYYYMMDDHHmm, **optional**}, "isAllDay":${하루종일여부, boolean, optional}, **contents: ${시술 혹은 일정 리스트, json string, ex: "[{'id': 0, 'value':'네일케어'},{'id': 1, 'value':'페디케어'}]", optional}**, "manager":${담당 매니저 id, string, optional}, "etc":${부가정보, string, optional}, **_"noShowCase":${노쇼케이스, string, optional}_**}
- 수정된 응답 형식 : {"id": ${예약키}}
- status: NOSHOW로 해서 주면 자동으로 노쇼 리스트에 반영됨
- 노쇼로 하고 noShowCase가 있으면 그대로 반영. 노쇼일자는 예약의 시작일 기준

**(서버 구현 완료)9. 예약 조회(클라이언트 완료)**

 - 수정된 요청 위치 : "get reserv", 데이터 : {"start":${조회 시작 일자, string, YYYYMMDD}, "end":${조회 종료 일자, string, YYYYMMDD}}
 - 수정된 응답 형식 : "data":[{"id": ${예약키, string}, "type":${예약/일정 구분, string, R(예약)/T(일정) - 항상 R로 준다.}, "name":${고객 이름, string}, "contact":${고객 전화번호, string, optional}, "start":${시작일시, string, YYYYMMDDHHmm}, "end":${종료일시, string, YYYYMMDDHHmm}, "isAllDay":${하루종일여부, boolean, optional}, **"contentList":${시술 혹은 일정 리스트, array[string], optional}**, "manager":${담당 매니저 id, string}, "etc":${부가정보, string, optional}, "status": ${상태, string, 값: RESERVED, CANCELED, DELETED, NOSHOW, **CUSTOMERCANCELED**}}], "holiday":[{"date":${날짜, string, YYYY-MM-DD}, "title":${휴일이름, string}]

**9-1. 일정 조회**
 - 요청 위치 : "get task", 데이터 : {"start":${조회 시작 일자, string, YYYYMMDD}, "end":${조회 종료 일자, string, YYYYMMDD}}
 - 응답 형식 : "data":[{"date": ${일정 날짜, string, YYYYMMDD}, "task":[{"id": ${예약키, string}, "name":${일정이름, string}, "start":${시작일시, string, YYYYMMDDHHmm}, "end":${종료일시, string, YYYYMMDDHHmm}, "isDone":${완료 여부, boolean}, "contents":${일정, string, optional}, "manager":${담당 매니저 id, string}, "etc":${부가정보, string, optional}, "status": ${상태, string, 값: RESERVED, CANCELED, DELETED, NOSHOW, **CUSTOMERCANCELED**}}]}]

**10. 알림 조회(로그인 후 처음 요청)(클라이언트 구현 완료)**

 - 요청 위치 : "get noti", 데이터 : 없음
 - 응답 형식 : 서버 푸시 응답과 동일


**11. 알림 삭제(확인 완료했다는 의미)(클라이언트 구현 완료)(사용안함)**

 - 요청 위치 : "delete noti", 데이터 : {"id":${알림 key, string}}
 - 응답 형식 : 데이터 없이 응답


**12. 고객 조회**

 - 요청 위치 : "get customer", 데이터 : {"name":${고객 이름, string}, "contact":${고객 모바일, string}}
 - 응답 형식 : "data":{"id": ${아이디, string}, "contact":${고객 모바일, string}, "name":${고객이름, string, optional}, "totalNoShow":${총 노쇼 횟수, number, optional}, "myNoShow":${내 매장 노쇼 횟수, number, optional}, "isAllDay":${마지막예약이 하루종일인지, boolean, optional}, "manager":${고객원장의 담당자 id, string, optional}, 
**contents: ${시술 혹은 일정 리스트, json string, ex: "[{'id': 0, 'value':'네일케어'},{'id': 1, 'value':'페디케어'}]", optional}**, "etc":${부가정보, string}}
**"pointMembership":${누적 멤버십 포인트, number}**,
**"cardSales":${누적 카드 매출, number}**,
**"cashSales":${누적 현금 매출, number}**,
 - 조회된 내용이 없어도 빈 객체로 줘야함
 - 고객 이름 없는 경우 빈칸("")으로 나감
 - 고객 이름이 있는 경우 고객이름&고객연락처 and조건으로 조회 / 없는 경우 고객 모바일로만 조회



**(서버 구현 완료)13. 알림톡 정보 조회(미사용)**
 - 요청 위치 : "get alrim", 데이터 없음
 - 응답 형식 : "data":{"useYn: ${사용여부 Y, N}", "cancelDue": ${취소 가능시간, ex: 3시간}, "callbackPhone": ${취소알림톡 받을 폰}, ${"notice":알림톡 전송 시 안내 메시지}}



**(서버 구현 완료)14. 알림톡 정보 수정(클라이언트 완료)**
 - 요청 위치 : "update alrim", 데이터 : "data":{"useYn: ${사용여부 Y, N optional}", "cancelDue": ${취소 가능시간, ex: 3시간 optional}, "callbackPhone": ${취소알림톡 받을 폰 optional}, ${"notice":알림톡 전송 시 안내 메시지 optional}}
 - 응답 형식 : status로 확인(true/false)
 - 특이사항 : useYn이 N에서 Y로 바꿀 때는 callbackPhone이 DB에 저장되어 있는 값이 있거나 update 요청에 반드시 있어야 함


**(서버구현완료)18. 예약 간략정보 조회(노쇼 추가용)(클라이언트 완료)**
 - 요청 위치 : "get summary", 데이터 : {"start" : ${조회 시작일시, string, YYYYMMDDHHmm, optional}, "end" : ${조회 종료일시, string, YYYYMMDDHHmm, optional}, "target":${고객 전화번호 혹은 고객이름, string, optional}}
 - 응답 형식 : "data" : [{"id":${예약key, string}, "name":${고객이름, string, optional}, "contact":${고객전화번호, string}, "start":${예약 시작일시, string, YYYYMMDDHHmm}, **contents: ${시술 혹은 일정 리스트, json string, ex: "[{'id': 0, 'value':'네일케어'},{'id': 1, 'value':'페디케어'}]", optional}**, "status":${현재 예약상태, string, 도메인은 9번 참조}}]
 - 삭제된 예약은 주지 않아야함
 - 요청 데이터가 모두 없으면 전체 예약정보 조회

**(서버구현완료)20. 이메일 인증 재요청(클라이언트 완료)**
 - 요청 위치 : "send verification", 데이터 : 없음
 - 응답 형식 : 없음, status로 판별

**21. 고객 정보 조회(자동완성용)(클라이언트 완료)**
 - 요청 위치 : "get customer info", 데이터 : {**"target":${조회할 전화번호 혹은 고객이름, string, optional}, **"id":${클라이언트로 그대로 넘겨줄 값, string}, "name":${이름, string, optional}, "contact":${전화번호, string, optional}}
 - 응답 형식 : "data" : {"id":${요청시 받은 id, string}, "query":${요청시 받은 전화번호 혹은 이름, string, optional}, "result":{[{"contact":${고객전화번호, string}, "name":${고객이름, string, optional}]}
 - 고객 이름이 없는 경우도 있을 수 있음(예약할때 이름 비우고 넣은 경우에도 기 입력 정보로 포함)
 - **target, contact와 name 셋 중 하나는 반드시 포함**

22. 팁 정보 조회
 - 요청 위치 : "get tips", 데이터 : 없음
 - 응답 형식 : "data":[{"title":${팁 제목, string}, "body":${팁 내용, string}}]
 
23. 피드백 등록
 - 요청 위치 : "submit feedback", 데이터 : {"data":${피드백 내용, string}}
 - 응답 불필요

24. 알림톡 이력 조회
 - 요청 위치 : "get alrim history", 데이터 : {"start":${조회 시작일자, YYYYMMDD, string, optional}, "end":${조회 종료일자, YYYYMMDD, string, optional}, "contact":${보낸 연락처, string, optional}}
 - 응답 형식 : "data":[{"date":${전송 일시, YYYYMMDDHHmm, string}, "name":${고객 이름, string}, "contact":${고객 연락처, string}, "contents": ${알림톡 내용, string, optional}}]
 - 취소알림이나 예약알림이나 상관없이 전송일시 내림차순 정렬 / 취소알림일 경우 매장이름을 고객이름에 넣어줌
 - 요청 데이터 없으면 전체 조회

24-1. 고객별 알림톡 이력 조회
 - 요청 위치 : "get customer alrim", 데이터 : {"id":${고객 id, string}}
 - 응답 형식 : "data":[{"date":${전송 일시, YYYYMMDDHHmm, string}, "contents": ${알림톡 내용, string, optional}}]
 - 취소알림이나 예약알림이나 상관없이 전송일시 내림차순 정렬

25. 고객 목록 조회
 - 요청 위치 : "get customer list", 데이터 : {"type":${검색타입, string}, "target":${검색어, string, optional}, "sort":${고객 정렬 방법, string, optional}}
 - 응답 형식 : "data":[{"id": ${아이디, string}, "name": ${고객 이름, string, optional}, "contact":${고객 연락처, string, optional}, "reservCount":${총 예약 횟수, **number**}, "totalNoShow":${총 노쇼횟수, number}, "myNoShow":${내 매장 노쇼횟수, number}, "etc":${고객메모, string, optional}, "managerId":${매니저 아이디, string, optional},
"pointMembership":${누적 멤버십 포인트, number},
"cardSales":${누적 카드 매출, number},
"cashSales":${누적 현금 매출, number},
 "history":[{\"start":${예약시작일시, YYYYMMDDHHmm, string}, "end":${예약종료일시, YYYYMMDDHHmm, string}, "managerId":${담당자 id, string, optional}, "managerName":${담당자 이름, string, optional}, "managerColor":${담당자 색깔 '#RRGGBB'형식, string, optional}, contents: ${시술 혹은 일정 리스트, json string, ex: "[{'id': 0, 'value':'네일케어'},{'id': 1, 'value':'페디케어'}]", optional}, "status":${예약상태, string}, "price":${해당 예약에서의 매출액, number, optional}}]}]
 - 요청의 정렬타입(sort)는 "sort-name", "sort-date", "sort-manager" 중 1가지; 각각은 이름(오름차순), 마지막 방문일(내림차순), 매니저 이름(오름차순)을 나타냄. 값이 비어있을 경우 기본으로 sort-name; sort-name은 값이 없는경우 가장 마지막에. 값이 같을 경우 마지막 방문일 내림차순, 방문일도 같을 경우 매니저 이름 오름차순. sort-date는 값이 없는 경우 가장 마지막에. 값이 같을 경우 이름 오름차순, 이름도 같을 경우 매니저 이름 오름차순. sort-manager는 값이 없는 경우 가장 마지막에, 값이 같을 경우 이름 오름차순, 이름도 같을 경우 마지막 방문일 내림차순.
 - 고객별 히스토리도 방문일시 내림차순으로 정렬
 - history 없으면 빈 array 줘야함
 - number항목 숫자로 줘야함(없으면 0)
 - 응답에서 담당자 id아니고 이름과 색깔임(삭제 고려)
 - 요청의 검색타입은 "all", "name", "contact", "manager"중 1가지(추가 가능)

26. 고객 추가
 - 요청 위치 : "add customer", 데이터 : {"id":${고객 id, string}, "name":${고객 이름, string}, "contact":${고객 연락처, string}, "etc":${고객메모, string, optional}, "managerId":${매니저 아이디, string}}
 - 응답 형식 : "data":{"id":${요청에서 넘겨준 id, string}, **"totalNoShow":${총 노쇼횟수, number, optional}**}
 - name, contact 둘 중 하나는 필수
 - 매니저가 배정되지 않은 경우 managerId는 ""로 세팅

27. 고객정보 수정
 - 요청 위치 : "update customer", 데이터 : {"id":${고객 id, string}, "name":${고객 이름, string}, "contact":${고객 연락처, string}, "etc":${고객메모, string, optional}, "managerId":${매니저 아이디, string}}
 - 수정 한 고객의 모든 정보를 업로드 한다.
 - 응답 형식 : "data":{"id":${요청에서 넘겨준 id, string}, "reason":${실패사유, string, optional}}
 - 응답의 실패사유는 "이미 이름과 연락처가 동일한 고객이 존재할 경우에만 세팅, 이 경우 반드시 "DUPLICATED"로 세팅
 - ㄴ 이렇게 세팅해서 줄 경우 클라이언트에서 유저에게 확인 절차 후 바로 27-1 고객정보 병합 요청을 보내도록 함

27-1. 고객정보 병합
 - 요청 위치 : "merge customer", 데이터 : {"id":${합쳐지기 이전 변경하려고 했던 고객 id, string}, "name":${합친 이후 고객 이름, string}, "contact":${합친 이후 고객 연락처, string}, "etc":${합친 이후 덮어쓸 고객메모, string}, "managerId":${매니저 아이디, string}}
 - 응답 형식 : "data":{"id":${요청에서 전달한 고객 id, string}, "targetId":${합쳐진 고객 id, string, optional}}
 - targetId는 실패할 경우 주지 않아도 된다.
 - id의 고객예약/알림톡 내역을 targetId의 고객예약/알림톡 내역에 합치는것으로 이후 "id" 아이디를 가진 고객은 사라짐
 - etc, managerId는 targetId 고객의 정보에 덮어씌우기
 

28. 고객 삭제
 - 요청 위치 : "delete customer", 데이터 : {"id":${고객 id, string}}
 - 응답 형식 : "data":{"id":${요청에서 넘겨준 id, string}}

29. 알림톡 재전송
 - 요청 위치 : "resend alrimtalk", 데이터 : {"id":${예약 id, string}}
 - 응답 형식 : "data":{"id":${요청에서 넘겨준 id, string}}

30. 공지사항 조회
 - 요청 위치 : "get announcement", 데이터 : {"page":${공지사항 조회용 페이지, number, optional, default: 1}, **"combined":${공지사항/예약알림 합쳐줄지 여부, boolean, optional, default:false}**}
 - 응답 형식 : "data": {"announcement":[{"id":${공지사항 id, string}, "title":${공지사항 제목, string}, "contents":${공지사항 내용(HTML), string}, "registeredDate":${등록일자, string, YYYYMMDD**HHmm**}, "isRead":${읽은 적이 있는지 여부, boolean}}], "schedule":[{"id":${알림 id, string}, "title":${알림 제목, string}, "contents":${알림 내용(HTML), string}, "registeredDate":${등록일자, string, YYYYMMDD**HHmm**}, "isRead":${읽은 적이 있는지 여부, boolean}, "type":${내용 타입, string, SCHEDULE_ADDED - 예약 추가, SCHEDULE_CANCELED - 예약 취소}, **"manager":${해당 예약 담당자ID, string}**]
 - 응답은 모두 등록일자 내림차순으로 줘야함
 - 한 페이지당 최대 **5개** (5개보다 적은 숫자로 오면 페이지 끝으로 인식)
 **- combined : true로 합쳐지게 요청오면 응답에 announcement로 합쳐서 줘야함.**
** - 등록일자에 시간 추가됨. 내용 타입 추가됨. 도메인 참조. 한 페이지당 5개로 제한해서 줘야함.**

31. 메뉴 리스트 조회
 - 요청 위치 : "get menu list", 데이터  : 없음(한번에 전체 리스트 조회)
 - 응답 형식 : "data":[{"id":${메뉴 id, string}, "name":${메뉴 이름, string}, "priceCash":${정가(현금가), number, optional}, "priceCard":${정가(카드가), number, optional}, "priceMembership":${회원가, number, optional}}]
 - 응답 형식에 지정된 순서대로 주어야함

32. 메뉴 리스트 수정
 - 요청 위치 : "update menu list", 데이터 : [{"id":${메뉴 id, string}, "name":${메뉴 이름, string}, "priceCash":${정가(현금가), number, optional}, "priceCard":${정가(카드가), number, optional}, "priceMembership":${회원가, number, optional}, **"action":${삭제 동작, string, "delete" 값으로 올 경우 삭제}**}]
 - 응답 형식 : "data":[{"id":${메뉴 id, string}, "name":${메뉴 이름, string}, "priceCash":${정가(현금가), number, optional}, "priceCard":${정가(카드가), number, optional}, "priceMembership":${회원가, number, optional}}]
 - 응답 데이터는 수정에 실패했을 경우에만 전체 원래 리스트를 준다.(성공하면 주지 않음)
 - 요청 데이터의 순서에 따라서 다시 정렬하여 저장 필요

33. 메뉴 추가
 - 요청 위치 : "add menu", 데이터 : {"id":${메뉴 id, string}, "name":${메뉴 이름, string}, "priceCash":${정가(현금가), number, optional}, "priceCard":${정가(카드가), number, optional}, "priceMembership":${회원가, number, optional}}
 - 응답 형식 : "data":{"id":${요청시 전달한 id, string}}

34. 메뉴 수정(단건)
 - 요청 위치 : "update menu", 데이터 : {"id":${메뉴 id, string}, "name":${메뉴 이름, string}, "priceCash":${정가(현금가), number, optional}, "priceCash":${정가(카드가), number, optional}, "priceMembership":${회원가, number, optional}}
 - 응답 형식 : "data":{"id":${요청시 전달한 id, string}}

35. 매출 조회(카드매출/현금매출/멤버십 적립)
 - 요청 위치 : 'get sales list', 데이터 : {'start':${조회 시작일(YYYYMMDD), string}, 'end':${조회 종료일(YYYYMMDD), string}, 
'name': ${고객이름(특정 고객에 대해서 조회 할 때), string, optional},
'customerId': ${고객아이디(특정 고객에 대해서 조회 할 때), string, optional}, 'item': ${시술 내용, string, optional},
'scheduleId' : ${매출과 연관된 예약 아이디, string, optional},
'paymentList': ${조회에 포함 할 결제수단 리스트, list[string], optional, 값: CASH, CARD, MEMBERSHIP, optional},
'priceStart' : ${조회에 포함 할 매출 최소 가격, number, optional}, 'priceEnd' : ${조회에 포함 할 매출 최대 가격, number, optional},
'managerId' : ${담당자 아이디(특정 담당자의 매출에 대해 조회 할 때), string, optional}}
- 응답 형식 : 'data': **{"totalSalesCount":${총 검색된 매출 건수, number}, "totalSalesAmount":${총 검색된 매출액 합계, number}, "totalSalesCard":${총 검색된 카드매출 건수, number}, "totalSalesCash":${총 검색된 현금매출 건수, number}, "totalSalesMembership":${총 검색된 매출 중 멤버십 충전 건수, number}, "sales":[{ 'id' : ${매출 id, string},  'type' : ${매출 종류, string, CARD(카드), CASH(현금), MEMBERSHIP(멤버십 사용)},**
 **'date' : ${매출날짜(YYYYMMDD), string}, 'time' : ${매출시간(hhmmss), string}, **
**'scheduleId' : ${매출과 연관된 예약 아이디, string}, 'customerId' : ${매출을 일으킨 고객 아이디, string}, 'customerName':${고객 이름, string}, 'item' : ${매출 내용, string}, 'payment' : ${결제수단(CASH, CARD, MEMBERSHIP), string},**
**'price' : ${금액(멤버십 사용의 경우 사용된 멤버십), number}, 'managerId': ${담당자 아이디(매출관 연관된), string}} ]}**
- 응답의 sales 리스트는 오름차순 정렬

36. 예약건에 대한 매출 조회
- 요청 위치 : 'get reserv sales', 데이터 : {'scheduleId' : ${예약 아이디, string}}
- 요청 데이터의 예약 아이디로 조회되는 매출 내역이 있는 경우와 없는 경우 응답 데이터가 달라진다.
- 매출 내역이 존재 하는 경우 응답 : 'data': [ 'id' : ${매출 id, string},  
'type' : ${매출 종류, string, CARD(카드), CASH(현금), MEMBERSHIP(멤버십 사용)},
 'date' : ${매출날짜(YYYYMMDD), string}, 'time' : ${매출시간(hhmmss), string}, 
'scheduleId' : ${매출과 연관된 예약 아이디, string}, 'customerId' : ${매출을 일으킨 고객 아이디, string},
'item' : ${매출 내용, string}, 'payment' : ${결제수단(CASH, CARD, MEMBERSHIP), string}, 
'price' : ${금액(멤버십 사용의 경우 사용된 멤버십), number}, 'managerId': ${담당자 아이디(매출관 연관된), string}, **'priceCard' : ${카드 가격, number, optional}, 'priceCash' : ${현금 가격, number, optional}, 'priceMembership' : ${멤버십 가격, number, optional}, 'balanceMembership' : ${남은 멤버십 잔액, number}** }]

- 매출 내역이 존재하지 않는 경우 응답: 'data':  [{'item': ${예약 상세 화면에 있는 시술 이름, string}, 'customerId':${고객 아이디, string}, 'managerId':${담당자 아이디, string}, 'priceCard' : ${카드 가격, number, optional}, 'priceCash' : ${현금 가격, number, optional}, 'priceMembership' : ${멤버십 가격, number, optional}, 'balanceMembership' : ${남은 멤버십 잔액, number} }]
- priceCard, priceCash, priceMembership의 경우는 item이 메뉴에 등록되어 있는 경우에 제공된다.
**- priceCard 등은 매출 내역이 존재하는 경우에도 제공되어야한다.**

37. 멤버십 증감 내역 조회(멤버십 적립, 멤버십 수정(증감), 멤버십 사용)
- 요청 위치 : 'get membership history', 데이터 : {'customerId': ${고객아이디, 멤버십을 소유한 고객, string},'start':${조회 시작일(YYYYMMDD), string, optional}, 'end':${조회 종료일(YYYYMMDD), string, optional}}
- 응답 형식 : 'data': [ 'id' : ${id, string}, 'customerId' : ${멤버십을 소유한 고객 아이디, string},
'type' : ${종류, string, MEMBERSHIP_ADD(적립), MEMBERSHIP_INCREMENT(증가), MEMBERSHIP_DECREMENT(감소), MEMBERSHIP(사용)},
'date' : ${날짜(YYYYMMDD), string}, 'time' : ${시간(hhmmss), string}, 
'scheduleId' : ${멤버십 사용인 경우 연관된 예약 아이디, string, optional},
'item' : ${멤버십 증감 내용, string}, 'payment' : ${멤버십 적립 결제수단(CASH, CARD), string, optional}, 
'price' : ${ 멤버십 적립 시 계산한 금액, number, optional}, 'membershipChange' : ${멤버십 증감 값, number}
'managerId': ${멤버십 사용인 경우 연관된 담당자 아이디, string, optional}, 'balanceMembership' : ${남은 멤버십 잔액, number}]

38. 매출 내역 저장(추가 및 수정)
- 요청 위치 : 'save sales', 데이터 : [***{'id':${매출 아이디, 매출 내역을 저장하는 timestamp(YYYYMMDDHHmmssSSS) + 랜덤스트링}***, 'type':${매출 종류, CARD(카드), CASH(현금), MEMBERSHIP(멤버십 사용), string}, 
'customerId':${매출을 일으킨 고객 아이디, string}, 'item':${매출내용, string}, 
'scheduleId':${예약아이디, string}, 'managerId':${예약 담당자 아이디, string}, 
'price': ${결제 금액, number}}]
- 응답 형식: 'data':[{'id':${매출 아이디}, 'date':${매출 날짜(YYYYMMDD), string}, 'time':${매출시간(hhmmss), string},
'type':${매출 종류, CARD(카드), CASH(현금), MEMBERSHIP(멤버십 사용), string}, 
'customerId':${매출을 일으킨 고객 아이디, string}, 
'item':${매출내용, string}, 'scheduleId':${예약아이디, string}, 'managerId':${예약 담당자 아이디, string}, 
'price': ${결제 금액, number}}]
- 요청 데이터의 id로 조회되는 매출이 없으면 매출 내역을 추가한다.
- 요청 데이터의 id로 조회되는 매출이 있으면 기존 매출 내역을 수정한다.
40. 멤버십 적립/멤버십 임의 수정(증/감)
- 멤버십 적립: 돈을 내고 멤버십을 적립하는 경우
- 멤버십 임의 수정: 매장에서 고객에게 멤버십을 환불해주거나, 멤버십 적립 시 오기입으로 인해 수정이 필요 할 때 사용
- 요청 위치 : 'add membership', 데이터: {'id':${리턴으로 돌려줘야 하는 값, string}, 'type':${종류, MEMBERSHIP_ADD(적립), MEMBERSHIP_INCREMENT(증가), MEMBERSHIP_DECREMENT(감소), string}, 
'customerId':${멤버십 보유 고객 아이디, string}, 'item':${멤버십 증감 내용, string}, 
'payment': ${멤버십 적립의 경우 결제수단, CASH, CARD, string, optional}, 'price': ${결제 금액, number},
'membershipChange': ${멤버십 변동 값(항상 양수), number}}
- 응답 형식: 'data':{'id':${요청시 전송한 값}, 'date':${날짜(YYYYMMDD), string}, 'time':${시간(hhmmss), string},
'type':${종류, MEMBERSHIP_ADD(적립), MEMBERSHIP_INCREMENT(증가), MEMBERSHIP_DECREMENT(감소), string},
'customerId':${멤버십 보유 고객 아이디, string}, 'item':${멤버십 증감 내용, string}, 
'payment': ${멤버십 적립의 경우 결제수단, CASH, CARD, string, optional}, 'price': ${결제 금액, number},
'membershipChange': ${멤버십 변동 값(항상 양수), number}, 'balanceMembership':${남은 멤버십 잔액, number}} 

41. SNS 연동(네이버, 카카오)
- 이미 계정이 있는 사용자가 네이버/카카오 계정과 연동하여 로그인 시 네이버/카카오 로그인을 사용하기 위함
- 요청 위치 : 'link sns', 데이터 : {'snsLinkId': ${naver, kakao에서 할당한 사용자 식별 고유 값, string} 'snsType':${sns 종류(NAVER, KAKAO), string }, 'snsEmail':${SNS의 email, string, optional}}
- 응답 형식 : 'data':{'snsLinkId':${naver, kakao에서 할당한 사용자 식별 고유 값, string}, 'snsType':${sns 종류(NAVER, KAKAO), string}}
- 네이버 연동의 경우 HTTP로 요청(HTTP Post 6번 API)하고 응답만 Websocket을 통해 이 API 응답 형식으로 받는다.
