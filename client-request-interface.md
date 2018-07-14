------------- HTTP request --------------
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

* 서버에서 socket.on("${요청위치}", function(data){console.log(data);}); 와 같이 접근

* 서버 응답은 항상 {"type":"response", "status":${요청결과, boolean, 성공true 실패false}, "message":${실패일 경우 실패메시지, string, optional}, "data":${데이터}}로 이루어짐

* 서버 푸시는 항상 {"type":"push", "status":${푸시 타입(알림, 공지사항 등), string}, "data":${데이터}}로 이루어짐

* 아래 서버응답은 data부분만 표시

* optional 표시가 없는 것은 required




**(서버 구현 완료)1. NoShow 조회**

 - 요청 위치 : "get noshow", 데이터 : {"contact":${고객 모바일, string, optional}, "mine":${내 노쇼만 볼것인지 여부, boolean, optional}}
 - ㄴ데이터에 contact와 mine 둘 중 하나는 반드시 존재
 - 응답 형식 : "data":[{"contact":${고객 모바일, string}, "name":${고객 이름, string, optional}, "date":${날짜, string, YYYYMMDD}, "type":${매장 코멘트, string, optional, "늦음" "노쇼" 등 라벨}]

- 수정된 요청 데이터: {"contact":${고객 모바일, string}, "mineOnly":${내 노쇼만 볼것인지 여부, boolean}}
- contact 필수
- 수정된 응답 형식: "data":[{"noShowKey":${고객 모바일 해쉬값}, "contact":${요청 데이터의 contact} "name":${고객 이름, string, optional}, "noShowCount": ${노쇼 카운트}, "lastNoShowDate":${날짜, string, YYYY-MM-DD}, "noShowCaseList":[${매장 코멘트, string, optional, "늦음" "노쇼" 등 라벨}, "mine: ${내 매장 노쇼이지 여부, true, false}"]]



**(서버 구현 완료)2. NoShow 등록**

 - 요청 위치 : "add noshow", 데이터 : {"contact":${고객 모바일, string}, "name":${고객 이름, string, optional}, "date":${날짜, string, YYYYMMDD, optional}, "type":${매장 코멘트, string, optional}}
 - 응답 형식 : "data":{"contact":${등록한 고객 모바일, string}, "name":${등록한 고객 이름, string, optional}}

- 수정된 요청 데이터 : {"contact":${고객 모바일, string}, "name":${고객 이름, string, optional},"noShowCase":${매장 코멘트, string, optional}}
- 수정된 응답 형식 : "data":{"noShowKey":${등록한 고객 모바일 해쉬값, string}, "name":${등록한 고객 이름, string, optional}, 
"noShowCount": ${노쇼 카운트}, "lastNoShowDate":${날짜, string, YYYYMMDD}, "noShowCaseList":[${매장 코멘트, string, optional}]}




**(서버 구현 완료)3. NoShow 삭제**

 - 요청 위치 : "delete noshow", 데이터 : {"contact":${고객 모바일, string}, "date":${날짜, string, YYYYMMDD, optional}}
 - 응답 형식 : "data":{"contact":${삭제된 고객 모바일, string}}
- 수정된 요청 데이터: {"contact":${고객 모바일, string}}
- 수정된 응답 형식 : 없음(status = true이면 성공, 실패면 false)



**(서버 구현 완료)3.5. 매장정보 조회**

 - 요청 위치 : "get info", 데이터 없음
 - 응답 형식 : "data":{email, authStatus(BEFORE_VERIFICATION(인증전), EMAIL_VERIFICATED(인증됨)), emailAuthToken(이메일인증토큰), password, numOfWrongPassword, bizBeginTime(영업시작시간 HHmm), bizEndTime(영업종료시간, HHmm), accountStatus(0-정상, 1-lock), signUpdate(가입일 YYYYMMDD), shopName(상호), bizType(업종), 
alrimTalkInfo = {useYn: 'N',
            callbackPhone: null,
            cancelDue: '3시간',
            notice: '예약시간을 지켜주세요.'}}

**(서버 구현 완료)4. 매장정보 수정**

 - 요청 위치 : "update info", 데이터 : {shopName(옵션), bizBeginTime(옵션), bizEndTime(옵션), bizType(옵션)} 
 - 응답 형식 : status = true, false로 결과 확인



**(서버 구현 완료) 4-1. 매니저 추가**
 - 요청 위치 : "add manager", 데이터 : {"id": ${매니저 키}, "name":${매니저 이름, string}, "color":${저장할 색깔, string, #RRGGBB, optional}}
 - 응답 형식 : {"id": ${매니저 키}}

**(서버 구현 완료) 4-2. 매니저 수정**
 - 요청 위치 : "update manager", 데이터 : {"id": ${매니저 키}, "name":${변경후 매니저 이름, string}, "color":${변경할 색깔, string, #RRGGBB}} 
 - 응답 형식 : {"id": ${매니저 키}}

**(서버 구현 완료) 4-3. 매니저 삭제**
 - 요청 위치 : "delete manager", 데이터 : {"id": ${매니저 키}}
 - 응답 형식 : {"id": ${매니저 키}}

**(서버 구현 완료) 4-4. 매니저 조회**
 - 요청 위치 : "get manager", 데이터 : 데이터 없음(모든 매니저 조회만 가능)
 - 응답 형식 : "data":[{"id": ${매니저 키}, "name":${매니저 이름, string}, "color":${매니저 색깔, string, #RRGGBB}}]


**(서버 구현 완료)5.비밀번호 변경**
 - 요청 위치 : "update password", 데이터 : {"password":${변경할 패스워드, string}}
 - 응답 형식 : status = true이면 성공, false이면 실패(message에 실패 원인 나옴)


(위 5가지는 이메일 인증 전에도 가능) - (서버 구현 완료)


**(서버 구현 완료)6. 예약 추가(구현 완료)**

 - 요청 위치 : "add reserv", 데이터 : {"name":${고객이름, string, optional}, "contact":${고객 모바일, string}, "date":${예약일, string, YYYYMMDD}, "time":${예약시간, string, HHMMHHMM, optional}, "isAllDay":${하루종일여부, boolean, optional}, "contents":${시술 정보, string, optional}, "manager":${담당 매니저 이름, string}, "etc":${부가정보, string, optional}}
 - ㄴ 하루종일 true 이면 예약시간 없고, 예약시간 있으면 하루종일 데이터 없음 혹은 false
 - 응답 형식 : {"key": ${예약키}}
- 수정된 요청 데이터 : {"id": ${예약키}, "type":${예약/일정 구분, string, R(예약)/T(일정), optional, default: R}, "name":${고객 이름 혹은 일정이름, string}, "contact":${고객 전화번호, string}, "start":${시작일시, string, YYYYMMDDHHmm}, "end":${종료일시, string, YYYYMMDDHHmm}, "isAllDay":${하루종일여부, boolean, optional}, "contents":${시술정보, string, optional}, "manager":${담당 매니저 id, string, optional}, "etc":${부가정보, string, optional}
- 수정된 응답 데이터 : {"id": ${예약키}}

**(서버 구현 완료)7. 예약 수정(구현 완료)**

 - 요청 위치 : "update reserv", 데이터 : {"key": ${예약키, string}, "name":${고객이름, string, optional}, "contact":${고객 모바일, string}, "start":${예약 시작일시, string, YYYYMMDDHHMM}, "end":${예약 종료일시, string, YYYYMMDDHHMM}, "isAllDay":${하루종일여부, boolean, optional}, "contents":${시술 정보, string, optional}, "manager":${담당 매니저 id, string}, "etc":${부가정보, string, optional}}
 - 응답 형식 : "data":{반영 실패한 부분만 담아서 보냄}

- 수정된 요청 데이터 : {"id": ${예약키, string}, "status": ${상태, string, 값: RESERVED, CANCELED, DELETED, NOSHOW, **optional**}, "type":${예약/일정 구분, string, R(예약)/T(일정), optional, default: R}, "name":${고객 이름 혹은 일정이름, string}, "contact":${고객 전화번호, string, **optional**}, "start":${시작일시, string, YYYYMMDDHHmm, **optional**}, "end":${종료일시, string, YYYYMMDDHHmm, **optional**}, "isAllDay":${하루종일여부, boolean, optional}, "contents":${시술정보, string, optional}, "manager":${담당 매니저 id, string, optional}, "etc":${부가정보, string, optional}}
- 수정된 응답 형식 : {"id": ${예약키}}
- status: NOSHOW로 해서 주면 자동으로 노쇼 리스트에 반영됨
- 수정해야할 필요가 있는 property만 넣어서 주기!!

**8. 예약 삭제(이 API 폐기)**

 - 요청 위치 : "delete reserv", 데이터 : {"key": ${예약키, string}}
 - 응답 형식 : 데이터 없이 응답
 - 폐기 사유: 예약 수정을 통해서 삭제 할 수 있음

**(서버 구현 완료)9. 예약 및 일정 조회**

 - 수정된 요청 위치 : "get reserv", 데이터 : {"start":${조회 시작 일자, string, YYYYMMDD}, "end":${조회 종료 일자, string, YYYYMMDD}}
 - 수정된 응답 형식 : "data":[{"id": ${예약키, string}, "type":${예약/일정 구분, string, R(예약)/T(일정)}, "name":${고객 이름 혹은 일정이름, string}, "contact":${고객 전화번호, string, optional}, "start":${시작일시, string, YYYYMMDDHHmm}, "end":${종료일시, string, YYYYMMDDHHmm}, "isAllDay":${하루종일여부, boolean, optional}, "contents":${시술정보, string, optional}, "manager":${담당 매니저 id, string}, "etc":${부가정보, string, optional}, "status": ${상태, string, 값: RESERVED, CANCELED, DELETED, NOSHOW}}], **"holiday":[{"date":${날짜, string, YYYY-MM-DD}, "title":${휴일이름, string}]**


**10. 알림 조회(로그인 후 처음 요청)**

 - 요청 위치 : "get noti", 데이터 : 없음
 - 응답 형식 : 서버 푸시 응답과 동일


**11. 알림 삭제(확인 완료했다는 의미)**

 - 요청 위치 : "delete noti", 데이터 : {"target":${알림 key, string}}
 - 응답 형식 : 데이터 없이 응답


**12. 고객 조회**

 - 요청 위치 : "get customer", 데이터 : {"contact":${고객 모바일, string, optional}, "name":${고객 이름, string, optional}}
 - ㄴ고객 모바일과 고객 이름중 하나 필수
 - 응답 형식 : "data":{"totalNoShow":${총 노쇼 횟수, number, optional}, "myNoShow":${내 매장 노쇼 횟수, number, optional}, "start":${마지막예약의 예약시작시간, HHmm, string, optional}, "end":${마지막예약의 예약종료시간, HHmm, string, optional} "isAllDay":${마지막예약이 하루종일인지, boolean, optional}, "manager":${마지막 담당자, string, optional}, "color":${마지막 담당자 색깔, string, #RRGGBB, optional}, "contents":${마지막 입력 시술내용, string, optional}, "etc":${부가정보, string, optional}}
 - 조회된 내용이 없어도 빈 객체로 줘야함



**(서버 구현 완료)13. 알림톡 정보 조회**
 - 요청 위치 : "get alrim", 데이터 없음
 - 응답 형식 : "data":{"useYn: ${사용여부 Y, N}", "cancelDue": ${취소 가능시간, ex: 3시간}, "callbackPhone": ${취소알림톡 받을 폰}, ${"notice":알림톡 전송 시 안내 메시지}}



**(서버 구현 완료)14. 알림톡 정보 수정**
 - 요청 위치 : "update alrim", 데이터 : "data":{"useYn: ${사용여부 Y, N optional}", "cancelDue": ${취소 가능시간, ex: 3시간 optional}, "callbackPhone": ${취소알림톡 받을 폰 optional}, ${"notice":알림톡 전송 시 안내 메시지 optional}}
 - 응답 형식 : status로 확인(true/false)
 - 특이사항 : useYn이 N에서 Y로 바꿀 때는 callbackPhone이 DB에 저장되어 있는 값이 있거나 update 요청에 반드시 있어야 함



**15. 일정 추가(예약 추가 API 사용하면 됨)**
 - 요청 위치 : "add task", 데이터 : {"name":${일정이름, string}, "start":${일정 시작일시, string, YYYYMMDDHHmm}, "end":${일정 종료일시, stirng, YYYYMMDDHHmm, optional}, "isAllDay":${하루종일여부, boolean, optional}, "contents":${일정 내용, string, optional}}
 - 응답 형식 : "data":{"key":${일정 key, string}}

**16. 일정 삭제(예약 수정 API 사용하면 됨)**
 - 요청 위치 : "delete task", 데이터 : {"key":${일정 key, string}}
 - 응답 형식 : 데이터 없이 응답


**17. 일정 수정(예약 수정 API 사용하면 됨)**
 - 요청 위치 : "add task", 데이터 : {"key":${일정 key,string}, "name":${일정이름, string}, "start":${일정 시작일시, string, YYYYMMDDHHmm}, "end":${일정 종료일시, stirng, YYYYMMDDHHmm, optional}, "isAllDay":${하루종일여부, boolean, optional}, "contents":${일정 내용, string, optional}}
 - 응답 형식 : 데이터 없이 응답
*일정 key
*일정 종료 일시는 하루종일 일때는 없어도 됨

**(서버구현완료)18. 예약 간략정보 조회(노쇼 추가용)**
 - 요청 위치 : "get summary", 데이터 : {"start" : ${조회 시작일시, string, YYYYMMDD, optional}, "end" : ${조회 종료일시, string, YYYYMMDD, optional}, "contact":${고객전화번호, string, optional}, "name":${고객이름, string, optional}}
 - 응답 형식 : "data" : [{"id":${예약key, string}, "name":${고객이름, string, optional}, "contact":${고객전화번호, string}, "start":${예약 시작일시, string, YYYYMMDDHHmm}, "contents":${예약내용, string, optional}, "status":${현재 예약상태, string, 도메인은 9번 참조}}]
 - 삭제된 예약은 주지 않아야함
 - 요청 데이터가 모두 없으면 전체 예약정보 조회


**19. 예약 간략정보 수정(예약 수정 API 사용하면 됨)**
 - 요청 위치 : "update summary", 데이터 : {"id":${예약key, string}, "status":${변경할 예약상태, string, 도메인은 9번 참조}}
 - 응답 형식 : "data":{"id":${예약key, string}}

**(서버구현완료)20. 이메일 인증 재요청**
 - 요청 위치 : "send verification", 데이터 : 없음
 - 응답 형식 : 없음, status로 판별
