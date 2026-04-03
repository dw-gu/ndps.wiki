<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File href="file:///C:\TEMP\msohtmlclip1\01\clip.htm">
<link rel=File-List href="file:///C:\TEMP\msohtmlclip1\01\clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:windowtext;
	font-size:8.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-weight:700;
	text-align:center;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#E9ECEF;
	mso-pattern:black none;}
.xl64
	{font-weight:700;
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#E9ECEF;
	mso-pattern:black none;}
.xl65
	{font-weight:700;
	text-align:center;}
.xl66
	{text-align:center;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl67
	{border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl68
	{text-align:left;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl69
	{text-align:center;
	border:.5pt solid windowtext;}
.xl70
	{border:.5pt solid windowtext;}
.xl71
	{text-align:left;
	border:.5pt solid windowtext;}
.xl72
	{border:.5pt solid windowtext;
	white-space:normal;}
.xl73
	{text-align:left;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl74
	{text-align:center;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:8.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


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
lto? | Query |   | LIVE 방송 타임아웃 조회 | lto? | lbt N | 단위: 초
lto | Set | (sec) | LIVE 방송 타임아웃 설정 | lto 30 | LBT OK |  
? | Help |   | 전체 명령 목록 조회 | ? | url 전송 |  
반복설정? | Query |   | cdma 방송 후 녹음 파일 반복 횟수   조회 | 반복설정? | 3 |  
반복안함 | Set |   | cdma 방송 후 녹음 파일 반복   안하게 설정 | 반복안함 | Repeat OFF |  
반복설정 | Set |   | cdma 방송 후 녹음 파일 반복 횟수   설정 | 반복설정 4 | REC CNT OK |  
재방송 | Action |   | 문자로 녹음 파일 재방송 실행 | 재방송 3 | Start |  
지연방송? | Query |   | 지연 방송 사용 여부 조회 | 지연방송? | use_delay_broadcast   1     0 - NOT_USE__DELAY_BROAD     1 - USE_DELAY_BROAD |  
지연방송 | Set |   | 지연 방송 사용 여부 설정 | 지연방송 1 | OK |  



</body>

</html>
