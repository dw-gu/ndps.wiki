Command | Type | Parameter | Description | Example | Request Result   / Response | Note
-- | -- | -- | -- | -- | -- | --
code? | Query |   | security code 조회 | code? | security code : N |  
sn? | Query |   | 장비 시리얼 번호 조회 | sn? | XXXXXXXX |  
play | Control |   | 차임 MP3 테스트 재생 | play | play test |  
svr? | Query |   | TCP 서버 IP/PORT 조회 | svr? | xxx.xxx.xxx.xxx port |  
msvr? | Query |   | MTCP 서버 IP/PORT 조회 | msvr? | xxxxx.co.kr port |  
reboot | Control |   | 장비 재부팅 | reboot |   | 즉시 재부팅
aacscid | Set | CID[구분자VOL] | ACS CID 추가(공백,=,:,콤마   가능) | aacscid   01012341234=80 | OK | 기존 목록 유지
sacscid | Set | CID[구분자VOL] | ACS CID 초기화 후 1개 설정 | aacscid   01012341234,80 | OK | 기존 목록 전부 삭제
cdmavol | Set | 0~200 | CDMA 라이브 볼륨 설정(%) | cdmavol 80 | Cdma vol changed -6dB | 100=0dB
eq? | Query |   | EQ 설정값 조회 | eq? | eq ch:x,x,x cd:x,x,x   mp:x,x,x |  
eq | Set | EQ 문자열 | EQ 설정 변경 | eq ch:1,2,3 cd:4,5,6   mp:7,8,9 | EQ OK |  
ats? | Query |   | 전화 수신→웰컴 멘트 지연시간 조회 | ats? | ats N | 단위: 초
ats | Set | 0~255 | 전화 수신→웰컴 멘트 지연시간 설정 | ats 3 | ATS OK |  
adt? | Query |   | 앰프 지연시간 조회 | adt? | adt N | 단위: 초
adt | Set | 0~255 | 앰프 지연시간 설정 | adt 2 | ADT OK |  
obp? | Query |   | OAE 버튼 누름 시간 조회 | obp? | obp N | 단위: ms
obp | Set | (ms) | OAE 버튼 누름 시간 설정 | obp 500 | obp OK |  
ot? | Query |   | 운영 타입 조회 | ot? | ot N (0~3) | 0:NONE        1:2G      2:3G      3:OAE
ot | Set | 0~3 | 운영 타입 설정 | ot 3 | OT OK |  
ca | Set | CID | 발신 허용 CID 추가 | ca 01012345678 | CID ADD OK |  
cd | Set | CID | 발신 허용 CID 삭제 | cd 01012345678 | CID DEL OK |  
cid? | Help |   | CID 명령 사용법 | cid? | ca   01012345678     cd 01012345678 |  
chi? | Query |   | 차임 사용 여부 조회 | chi? | acs   chi X     live chi Y | 0:OFF 1:ON
acs chi | Set | 0/1 | ACS 차임 ON/OFF | acs chi 1 | ACS CHIME OK
live chi | Set | 0/1 | LIVE 차임 ON/OFF | live chi 0 | ACS CHIME OK
rec? | Query |   | 녹음 기능 사용 여부 조회 | rec? | Record Enabled 1 |  
rec | Set | 0/1 | 녹음 기능 사용 여부 설정 | rec 1 | REC OK |  
cvt? | Query |   | 전화 방송 유효 시간 조회 | cvt? | cvt 10 | 단위: 초
cvt | Set |   |   | cvt 10 | CALL VALID TIME SEC   OK | 단위: 초
rdt? | Query |   | 라디오 지연시간 조회 | rdt? | rdt N | 단위: 초
rdt | Set | (sec) | 라디오 지연시간 설정 | rdt 3 | RDT OK |  
lto? | Query |   | LIVE 방송 타임아웃 조회 | lto? | lbt N | 단위: 초
lto | Set | (sec) | LIVE 방송 타임아웃 설정 | lto 30 | LBT OK |  
? | Help |   | 전체 명령 목록 조회 | ? | 명령 리스트 출력 |  
반복설정? | Query |   | cdma 방송 후 녹음 파일 반복 횟수   조회 | 반복설정? | 3 |  
반복안함 | Set |   | cdma 방송 후 녹음 파일 반복   안하게 설정 | 반복안함 | Repeat OFF |  
반복설정 | Set |   | cdma 방송 후 녹음 파일 반복 횟수   설정 | 반복설정 4 | REC CNT OK |  
재방송 | Action |   | 문자로 녹음 파일 재방송 실행 | 재방송 3 | Start |  
 

