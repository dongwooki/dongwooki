# IIS 웹 사이트 — 화면으로 처음부터 따라 하기

> 실제 기출 웹 문항들(2025-1·2025-2·2026-2·2026-3회, 매운맛 2026-4)의 조건을 한 문제로 합친 연습용 시나리오입니다. 화면은 ICQA 에뮬레이터와 같은 메뉴 이름·배치로 다시 그린 **재현 그림**이며, **빨간 테두리 = 누르거나 입력할 곳**입니다.
> 시험장에서는 문제의 [실행] 버튼을 누르면 IIS 관리자가 바로 열리므로 0단계는 연습용 PC에서만 필요합니다.

## 오늘 만들 웹 사이트 (연습 문제)

```exam
q: <제시문제>와 같이 IIS 웹 사이트를 추가하고 설정하시오.
1. 웹 사이트 이름: ICQA / 실제 경로: C:\inetpub\wwwroot
2. IP 주소: 192.168.0.100 / 포트: 80 / 호스트 이름: www.icqa.or.kr
3. 기본 문서는 index.html만 사용
4. 연결 시간 제한: 180초, 최대 동시 연결 수: 50
5. 액세스 거부 IP 주소: 10.10.10.0/25
6. 익명 인증 사용 안 함
7. 로그 파일 형식: IIS
8. 상태 코드 403 → 이 사이트에서 URL 실행: /ErrorPages/ICQA_403.aspx
```

**전체 흐름 한눈에**: ① IIS 관리자 열기 → ② **사이트 만들기**(이름·경로·바인딩) → ③ 만든 사이트를 **선택**한 상태에서 기능 아이콘으로 하나씩 설정(기본 문서 → 고급 설정 → IP 제한 → 인증 → 로깅 → 오류 페이지) → ④ 조건 번호에 하나씩 체크.

> 핵심 원칙: **②에서 만든 사이트(ICQA)를 왼쪽 트리에서 먼저 클릭한 뒤** ③의 아이콘을 엽니다. 서버(맨 위)를 선택한 채로 설정하면 모든 사이트에 적용되어 오답입니다.

---

## 0단계. IIS 관리자 열기

**시험장·에뮬레이터에서는 명령어를 입력하지 않습니다.** 문항을 고르고 실행하면 **인터넷 정보 서비스(IIS) 관리자** 창이 자동으로 열립니다.

```screen
caption: 개념도 — 시험장: 문항 목록에서 '웹 사이트 설정' 문항 선택 → [실행] → 해당 관리 도구 창이 바로 열림 (실제 버튼 이름·배치는 다를 수 있음)
window: 네트워크관리사 2급 실기 — 시험 화면
body:
list: 번호 | 문항 | 상태
row: 2 | 네트워크 설정 | 미완료
row: 3 | DHCP 설정 | 미완료
row: 4 | DNS 설정 | 미완료
row: 5 | 웹 사이트 설정 | 미완료 | hl
row: 6 | FTP 설정 | 미완료
row: 7 | 로컬 보안 정책 | 미완료
row: 8 | 서비스 설정 | 미완료
row: 9 | 계정 설정 | 미완료
buttons: *실행 | 답안 전송
```

```screen
caption: 개념도 — 연습용 'ICQA 실습용 에뮬레이터': 프로그램 목록에서 '인터넷 정보 서비스(IIS) 관리자' 선택 → 실행 (실제 배치는 다를 수 있음)
window: ICQA 실습용 에뮬레이터
body:
icons: 네트워크 연결 | DHCP | DNS | *인터넷 정보 서비스(IIS) 관리자 | 로컬 보안 정책 | 서비스 | 로컬 사용자 및 그룹
buttons: *실행 | 닫기
```

> 아래 **Windows + R** 방법은 **실제 Windows(Server)로 연습할 때만** 필요합니다. 시험장과 에뮬레이터에서는 건너뜁니다.


`Windows 키 + R` → `inetmgr` 입력 → [확인]. (또는 서버 관리자 → 도구 → 인터넷 정보 서비스(IIS) 관리자)

```screen
caption: 실행 창에 inetmgr 입력
window: 실행
body:
text: 프로그램, 폴더, 문서 또는 인터넷 리소스 이름을 입력하십시오.
field: 열기(O): | inetmgr | hl
buttons: *확인 | 취소 | 찾아보기(B)...
```

IIS 관리자가 열리면 화면은 **세 부분**입니다.

```screen
caption: IIS 관리자 첫 화면 — 왼쪽 '연결' 트리 / 가운데 '기능 보기' 아이콘 / 오른쪽 '작업' 창
window: 인터넷 정보 서비스(IIS) 관리자
path: ICQA-SERVER
tree: ICQA-SERVER / -응용 프로그램 풀 / -*사이트 / --Default Web Site
list: 이름 | 상태 | 바인딩
row: Default Web Site | 시작됨 | *:80 (http)
```

| 부분 | 하는 일 |
|---|---|
| 왼쪽 **연결** 트리 | 서버 → 사이트 → 각 사이트. **무엇에 설정할지 고르는 곳** |
| 가운데 **기능 보기** | 고른 대상의 기능 아이콘(기본 문서, IP 주소 및 도메인 제한, 인증, 로깅, 오류 페이지 …) |
| 오른쪽 **작업** 창 | 그 화면에서 할 수 있는 동작(웹 사이트 추가, 고급 설정, 추가/제거, 적용 …) |

---

## 1단계. 웹 사이트 추가 (조건 1·2)

왼쪽 트리에서 **사이트** 우클릭 → **웹 사이트 추가**.

```screen
caption: '사이트' 우클릭 메뉴
window: 인터넷 정보 서비스(IIS) 관리자
path: ICQA-SERVER › 사이트
tree: ICQA-SERVER / -응용 프로그램 풀 / -*사이트 / --Default Web Site
menu: *웹 사이트 추가... | 기본값 설정... | - | 새로 고침 | - | FTP 사이트 추가...
```

`웹 사이트 추가` 창에 조건 값을 그대로 입력합니다. **포트는 조건에 있을 때만 바꾸고**(없으면 80 그대로), 호스트 이름은 조건에 있으면 입력합니다.

```screen
caption: 웹 사이트 추가 — 조건 1·2
window: 웹 사이트 추가
body:
field: 사이트 이름(S): | ICQA | hl
field: 응용 프로그램 풀(L): | ICQA
field: 실제 경로(P): | C:\inetpub\wwwroot | hl
group: 바인딩
combo: 종류(T): | http
field: IP 주소(I): | 192.168.0.100 | hl
field: 포트(O): | 80
field: 호스트 이름(H): | www.icqa.or.kr | hl
check: [x] 즉시 웹 사이트 시작(M)
buttons: *확인 | 취소
```

[확인]을 누르면 트리의 **사이트** 아래에 **ICQA**가 생깁니다. **반드시 생겼는지 확인**하고, 이제부터는 **ICQA를 클릭한 상태**에서 작업합니다.

```screen
caption: 새 사이트 ICQA가 생긴 모습 → ICQA를 클릭하면 가운데에 ICQA의 기능 아이콘이 나온다
window: 인터넷 정보 서비스(IIS) 관리자
path: ICQA-SERVER › 사이트 › ICQA
tree: ICQA-SERVER / -응용 프로그램 풀 / -사이트 / --Default Web Site / --*ICQA
text: ICQA 홈
icons: HTTP 응답 헤더 | IP 주소 및 도메인 제한 | MIME 형식 | 기본 문서 | 디렉터리 검색 | 로깅 | 오류 페이지 | 인증 | 출력 캐시 | 압축
```

---

## 2단계. 기본 문서 — index.html만 (조건 3)

ICQA 선택 → 가운데 **기본 문서** 더블클릭.

```screen
caption: ICQA 기능 아이콘 중 '기본 문서'
window: 인터넷 정보 서비스(IIS) 관리자
path: ICQA-SERVER › 사이트 › ICQA
tree: ICQA-SERVER / -사이트 / --*ICQA
icons: IP 주소 및 도메인 제한 | *기본 문서 | 디렉터리 검색 | 로깅 | 오류 페이지 | 인증
```

목록에 기본값 5개가 보입니다. **index.html만 남기고 나머지를 하나씩 선택 → 오른쪽 작업 창 [제거] → [예]**. (index.htm은 index.html과 다른 항목이니 지웁니다.)

```screen
caption: 기본 문서 목록 — 지울 것 4개(빨간 줄)를 하나씩 [제거]
window: 인터넷 정보 서비스(IIS) 관리자
path: ICQA-SERVER › 사이트 › ICQA › 기본 문서
body:
list: 이름 | 항목 유형
row: Default.htm | 상속됨 | hl
row: Default.asp | 상속됨 | hl
row: index.htm | 상속됨 | hl
row: index.html | 상속됨
row: iisstart.htm | 상속됨 | hl
buttons: 추가... | *제거 | 위로 이동 | 아래로 이동
```

```screen
caption: 정리 후 — index.html 한 줄만 남아야 정답
window: 인터넷 정보 서비스(IIS) 관리자
path: ICQA-SERVER › 사이트 › ICQA › 기본 문서
body:
list: 이름 | 항목 유형
row: index.html | 상속됨 | hl
```

> index.html이 목록에 없으면 [추가...] → 이름 `index.html` → [확인].

---

## 3단계. 고급 설정 — 연결 시간 제한 180초·최대 동시 연결 50 (조건 4)

왼쪽 트리에서 **ICQA**를 다시 클릭 → 오른쪽 작업 창 **웹 사이트 관리** 아래 **고급 설정...**

```screen
caption: 오른쪽 작업 창의 '고급 설정...'
window: 인터넷 정보 서비스(IIS) 관리자
path: ICQA-SERVER › 사이트 › ICQA
tree: ICQA-SERVER / -사이트 / --*ICQA
menu: 탐색 | 사용 권한 편집... | - | 바인딩... | 기본 설정... | - | 웹 사이트 관리 | 다시 시작 | 시작 | 중지 | - | *고급 설정... | 제한...
```

고급 설정 창에서 **제한** 묶음을 펼쳐 두 값을 고칩니다(기본 120초 → 180, 4294967295 → 50).

```screen
caption: 고급 설정 → 제한
window: 고급 설정
body:
prop: (일반)
prop: 이름 | ICQA
prop: 실제 경로 | C:\inetpub\wwwroot
prop: 제한
prop: 연결 시간 제한(초) | 180 | hl
prop: 최대 대역폭(바이트/초) | 4294967295
prop: 최대 동시 연결 수 | 50 | hl
buttons: *확인 | 취소
```

---

## 4단계. IP 주소 및 도메인 제한 — 10.10.10.0/25 거부 (조건 5)

ICQA 선택 → **IP 주소 및 도메인 제한** 더블클릭 → 오른쪽 작업 창 **거부 항목 추가...**

```screen
caption: 거부 제한 규칙 추가 — /25는 마스크 255.255.255.128
window: 거부 제한 규칙 추가
body:
text: 다음 IP 주소나 도메인 이름에 대한 액세스를 거부합니다.
radio: ( ) 특정 IP 주소(S):
radio: (o) IP 주소 범위(R): | hl
field: IP 주소 범위 | 10.10.10.0 | hl
field: 마스크 또는 접두사(M): | 255.255.255.128 | hl
buttons: *확인 | 취소
```

| 조건 표기 | 고를 것 | 입력 |
|---|---|---|
| 한 대(예: 192.168.1.5) | 특정 IP 주소 | 그 주소 |
| 대역(/25, /24 …) | **IP 주소 범위** | 네트워크 주소 + 마스크(/25 = 255.255.255.128, /24 = 255.255.255.0) |
| "허용" | 오른쪽 작업 창 **허용 항목 추가** | 같은 방식 |

---

## 5단계. 인증 — 익명 인증 사용 안 함 (조건 6)

ICQA 선택 → **인증** 더블클릭 → **익명 인증** 선택 → 오른쪽 작업 창 **사용 안 함**.

```screen
caption: 인증 목록 — 익명 인증 상태가 '사용 안 함'으로 바뀌어야 함
window: 인터넷 정보 서비스(IIS) 관리자
path: ICQA-SERVER › 사이트 › ICQA › 인증
body:
list: 이름 | 상태 | 응답 유형
row: 익명 인증 | 사용 안 함 | | hl
row: ASP.NET 가장 | 사용 안 함 |
row: 기본 인증 | 사용 안 함 | HTTP 401 챌린지
row: Windows 인증 | 사용 안 함 | HTTP 401 챌린지
buttons: 사용 | *사용 안 함 | 편집...
```

---

## 6단계. 로깅 — 형식 IIS (조건 7)

ICQA 선택 → **로깅** 더블클릭 → **형식(M)** 드롭다운 W3C → **IIS** → 오른쪽 작업 창 **[적용]**.

```screen
caption: 로깅 — 드롭다운만 바꾸면 저장 안 됨, 반드시 [적용]
window: 인터넷 정보 서비스(IIS) 관리자
path: ICQA-SERVER › 사이트 › ICQA › 로깅
body:
group: 로그 파일
combo: 형식(M): | IIS | hl
field: 디렉터리(Y): | %SystemDrive%\inetpub\logs\LogFiles
combo: 인코딩(E): | UTF-8
buttons: *적용 | 취소
```

> 에뮬레이터는 [적용] 없이 다른 화면으로 나가면 "변경 내용을 저장하시겠습니까?"를 묻습니다 → **예**.

---

## 7단계. 오류 페이지 — 403을 URL 실행으로 (조건 8)

ICQA 선택 → **오류 페이지** 더블클릭 → 목록의 **403** 더블클릭(이미 있으므로 '추가'가 아니라 '편집').

```screen
caption: 오류 페이지 목록 — 403 행을 더블클릭
window: 인터넷 정보 서비스(IIS) 관리자
path: ICQA-SERVER › 사이트 › ICQA › 오류 페이지
body:
list: 상태 코드 | 경로 | 형식
row: 401 | %SystemDrive%\inetpub\custerr\<LANGUAGE-TAG>\401.htm | 파일
row: 403 | %SystemDrive%\inetpub\custerr\<LANGUAGE-TAG>\403.htm | 파일 | hl
row: 404 | %SystemDrive%\inetpub\custerr\<LANGUAGE-TAG>\404.htm | 파일
row: 500 | %SystemDrive%\inetpub\custerr\<LANGUAGE-TAG>\500.htm | 파일
```

```screen
caption: 사용자 지정 오류 페이지 편집 — 'URL 실행'을 고르고 경로를 문제와 똑같이
window: 사용자 지정 오류 페이지 편집
body:
field: 상태 코드(S): | 403
group: 오류에 대한 응답 동작
radio: ( ) 정적 파일의 콘텐츠를 오류 응답에 삽입(I)
radio: (o) 이 사이트에서 URL 실행(E) | hl
field: URL(상대 경로 지정)(U): | /ErrorPages/ICQA_403.aspx | hl
radio: ( ) 302 리디렉션으로 응답(R)
buttons: *확인 | 취소
```

---

## 8단계. 마무리 점검 (조건 번호에 체크)

| 조건 | 확인 위치 | 확인할 값 |
|---|---|---|
| 1·2 | 트리의 ICQA 우클릭 → 바인딩 편집 / 기본 설정 | ICQA, C:\inetpub\wwwroot, 192.168.0.100:80, www.icqa.or.kr |
| 3 | 기본 문서 | index.html 한 줄 |
| 4 | 고급 설정 → 제한 | 180 / 50 |
| 5 | IP 주소 및 도메인 제한 | 10.10.10.0 / 255.255.255.128 거부 |
| 6 | 인증 | 익명 인증 '사용 안 함' |
| 7 | 로깅 | 형식 IIS ([적용] 했는지) |
| 8 | 오류 페이지 | 403 → /ErrorPages/ICQA_403.aspx (URL 실행) |

**이렇게 설정한 결과(실제 서비스라면)**: 일반 PC에서 브라우저로 `http://www.icqa.or.kr`에 접속하면 C:\inetpub\wwwroot\index.html이 열리고, 10.10.10.0~127 대역의 PC는 거부되어 403 대신 `/ErrorPages/ICQA_403.aspx` 안내 페이지를 봅니다. (시험에서는 접속 확인 없이 설정 값만 채점합니다.)

```screen
caption: 개념 그림 — 설정이 끝난 뒤 사용자가 접속하는 모습(시험 채점과는 무관)
window: 브라우저
addr: http://www.icqa.or.kr
page: C:\inetpub\wwwroot\index.html 의 내용이 표시됨 (기본 문서 = index.html)
```

## 자주 틀리는 것 5가지

1. **서버(맨 위)를 선택한 채로** 기본 문서·인증·IP 제한을 바꿈 → 반드시 트리에서 **ICQA** 클릭 후 작업.
2. 기본 문서에서 **index.htm**(l 없음)을 남겨 둠.
3. 거부 대역을 **'특정 IP 주소'**로 넣음 → 대역은 **IP 주소 범위 + 마스크**.
4. 로깅 형식을 바꾸고 **[적용]**을 안 누름.
5. 조건에 없는 **포트·인증 방식**까지 바꿈 → 조건에 없는 항목은 손대지 않기.
