# DNS 영역 — 화면으로 처음부터 따라 하기

> 실제 기출 DNS 문항(2025-3과 매운맛 2026-4의 영역·SOA 조건, 2025-1의 Mail A 레코드)에 웹 기출의 www.icqa.or.kr(192.168.0.100)과 학습 정리에 출제 기록이 있는 **ftp 별칭(CNAME)·메일(MX)** 레코드를 더한 연습용 시나리오입니다. MX 우선 순위는 원래 값이 전해지지 않아 기본값 10을 썼습니다. 화면은 실제 Windows와 같은 메뉴 이름·배치로 다시 그린 **재현 그림**이며, **빨간 테두리 = 누르거나 입력할 곳**입니다.
> 시험장에서는 문제의 [실행] 버튼을 누르면 DNS 관리자가 바로 열리므로 0단계는 연습용 PC에서만 필요합니다.

## 오늘 만들 DNS 영역 (연습 문제)

```exam
q: <제시문제>와 같이 DNS 서버에 정방향 조회 영역을 만들고 레코드와 SOA를 설정하시오.
after: 제시 문제와 같이 정상적으로 설정이 완료되었다.
1. 이름: icqa.or.kr (주 영역)
2. 호스트(A): www → 192.168.0.100 / Mail → 192.168.10.24
3. 별칭(CNAME): ftp는 www.icqa.or.kr의 별칭
4. 메일 교환기(MX): 메일 서버 Mail.icqa.or.kr, 우선 순위 10
5. 일련 번호: 10 / 주 서버: ns.icqa.or.kr / 책임자 E-mail 주소: network.icqa.or.kr
6. Refresh 간격: 1200초 / Retry 간격: 900초 / 64000초 이후에 만료
7. 최소(기본) TTL: 1시간 30분
```

**전체 흐름 한눈에**: ① DNS 관리자 열기 → ② **정방향 조회 영역 → 새 영역** 마법사(주 영역 → 영역 이름 → 영역 파일 → 동적 업데이트) → ③ 만든 영역에 **레코드**(A → CNAME → MX) → ④ **마지막에** 영역 속성 **SOA 탭**(단위 먼저, 숫자 나중) → ⑤ 조건 번호에 하나씩 체크.

> 핵심 원칙: **영역 → 레코드 → SOA 순서**를 지킵니다. 레코드를 하나 만들 때마다 일련 번호가 1씩 저절로 올라가므로, SOA를 먼저 맞추면 일련 번호 10이 11, 12 …로 바뀌어 오답이 됩니다.

---

## 0단계. DNS 관리자 열기

**시험장·에뮬레이터에서는 명령어를 입력하지 않습니다.** 문항을 고르고 실행하면 **DNS** 창이 자동으로 열립니다.

```screen
caption: 개념도 — 시험장: 문항 목록에서 'DNS 설정' 문항 선택 → [실행] → 해당 관리 도구 창이 바로 열림 (실제 버튼 이름·배치는 다를 수 있음)
window: 네트워크관리사 2급 실기 — 시험 화면
body:
list: 번호 | 문항 | 상태
row: 2 | 네트워크 설정 | 미완료
row: 3 | DHCP 설정 | 미완료
row: 4 | DNS 설정 | 미완료 | hl
row: 5 | 웹 사이트 설정 | 미완료
row: 6 | FTP 설정 | 미완료
row: 7 | 로컬 보안 정책 | 미완료
row: 8 | 서비스 설정 | 미완료
row: 9 | 계정 설정 | 미완료
buttons: *실행 | 답안 전송
```

```screen
caption: 개념도 — 연습용 'ICQA 실습용 에뮬레이터': 프로그램 목록에서 'DNS' 선택 → 실행 (실제 배치는 다를 수 있음)
window: ICQA 실습용 에뮬레이터
body:
icons: 네트워크 연결 | DHCP | *DNS | 인터넷 정보 서비스(IIS) 관리자 | 로컬 보안 정책 | 서비스 | 로컬 사용자 및 그룹
buttons: *실행 | 닫기
```

> 아래 **Windows + R** 방법은 **실제 Windows(Server)로 연습할 때만** 필요합니다. 시험장과 에뮬레이터에서는 건너뜁니다.


`Windows 키 + R` → `dnsmgmt.msc` 입력 → [확인]. (또는 서버 관리자 → 도구 → DNS)

```screen
caption: 실행 창에 dnsmgmt.msc 입력
window: 실행
body:
text: 프로그램, 폴더, 문서 또는 인터넷 리소스 이름을 입력하십시오.
field: 열기(O): | dnsmgmt.msc | hl
buttons: *확인 | 취소 | 찾아보기(B)...
```

왼쪽 트리에서 서버 이름을 펼칩니다. 시험은 언제나 **정방향 조회 영역**(이름 → IP)입니다.

```screen
caption: DNS 관리자 첫 화면 — 서버 아래 '정방향 조회 영역'
window: DNS 관리자
path: DNS › ICQA-SERVER › 정방향 조회 영역
tree: DNS / -ICQA-SERVER / --*정방향 조회 영역 / --역방향 조회 영역 / --신뢰 지점 / --조건부 전달자
text: (아직 영역이 없어 오른쪽이 비어 있음)
```

| 부분 | 하는 일 |
|---|---|
| **정방향 조회 영역** 우클릭 | 새 영역 마법사(조건 1) |
| 만든 **영역(icqa.or.kr)** 우클릭 | 새 호스트(A)·새 별칭(CNAME)·새 메일 교환기(MX) (조건 2~4) |
| 영역 우클릭 → **속성** | [권한 시작(SOA)] 탭 (조건 5~7) |
| 역방향 조회 영역 | IP → 이름(PTR). 이 문제에서는 쓰지 않음 |

---

## 1단계. 새 영역 마법사 — 주 영역 (조건 1)

**정방향 조회 영역** 우클릭 → **새 영역...** → 첫 안내 페이지 [다음].

```screen
caption: '정방향 조회 영역' 우클릭 → 새 영역
window: DNS 관리자
path: DNS › ICQA-SERVER › 정방향 조회 영역
tree: DNS / -ICQA-SERVER / --*정방향 조회 영역 / --역방향 조회 영역
menu: *새 영역... | - | 보기 | 새로 고침 | 목록 내보내기... | - | 도움말
```

영역 형식은 **주 영역**. Active Directory 저장 체크는 건드리지 않습니다.

```screen
caption: 영역 형식 — 주 영역
window: 새 영역 마법사
body:
text: 영역 형식
radio: (o) 주 영역 | hl
radio: ( ) 보조 영역
radio: ( ) 스텁 영역
buttons: < 뒤로(B) | *다음(N) > | 취소
```

---

## 2단계. 영역 이름 — icqa.or.kr (조건 1)

영역 이름 칸에는 **도메인만** 넣습니다. 끝에 점(.)도, `.zone`도 붙이지 않습니다.

```screen
caption: 영역 이름 — icqa.or.kr (끝의 점·.zone 없이)
window: 새 영역 마법사
body:
text: 영역 이름
field: 영역 이름(Z): | icqa.or.kr | hl
buttons: < 뒤로(B) | *다음(N) > | 취소
```

| 문제에 보이는 모양 | 영역 이름 칸 |
|---|---|
| 이름: icqa.or.kr (2025-3) | `icqa.or.kr` |
| 영역 파일 화면 `for icqa.or.kr.zone` (2025-1·2025-2·2025-4·2026-2·2026-3) | **`.zone` 빼고** `icqa.or.kr` |
| `ns.icqa.or.kr.`처럼 끝에 점 | 점 빼고 입력 |

> `icqa.or.kr.`처럼 끝에 점을 넣으면 영역 파일 이름이 `icqa.or.kr..dns`가 되어 오답입니다.

---

## 3단계. 영역 파일 → 동적 업데이트 → 마침 (조건 1)

영역 파일은 자동으로 채워지는 **새 파일(icqa.or.kr.dns) 그대로** [다음]. 동적 업데이트는 조건이 없으면 기본값 **'동적 업데이트 허용 안 함'** 그대로 [다음] → 마지막 페이지 **[마침]**.

```screen
caption: 영역 파일(기본값 그대로) → 동적 업데이트(기본값 그대로)
window: 새 영역 마법사
body:
text: 영역 파일
radio: (o) 다음 이름으로 새 파일 만들기
field: 파일 이름 | icqa.or.kr.dns
radio: ( ) 기존 파일 사용
buttons: < 뒤로(B) | *다음(N) > | 취소
window: 새 영역 마법사
body:
text: 동적 업데이트
radio: ( ) 보안 동적 업데이트만 허용
radio: ( ) 보안되지 않은 동적 업데이트 및 보안 동적 업데이트 허용
radio: (o) 동적 업데이트 허용 안 함
buttons: < 뒤로(B) | *다음(N) > | 취소
```

[마침] 뒤 정방향 조회 영역 아래에 **icqa.or.kr**이 생겼는지 확인합니다.

---

## 4단계. 새 호스트(A) — www, Mail (조건 2)

트리에서 **icqa.or.kr** 우클릭 → **새 호스트(A 또는 AAAA)...**

```screen
caption: 만든 영역 icqa.or.kr 우클릭 메뉴 — 레코드 세 종류가 여기 모여 있음
window: DNS 관리자
path: DNS › ICQA-SERVER › 정방향 조회 영역 › icqa.or.kr
tree: DNS / -ICQA-SERVER / --정방향 조회 영역 / ---*icqa.or.kr / --역방향 조회 영역
menu: 서버 데이터 파일 업데이트 | 다시 로드 | - | *새 호스트(A 또는 AAAA)... | 새 별칭(CNAME)... | 새 메일 교환기(MX)... | 새 도메인... | 새 위임... | 기타 새 레코드... | - | 삭제 | 새로 고침 | - | 속성
```

이름 칸에는 **www만** 넣습니다(뒤의 도메인은 저절로 붙어 FQDN 칸에 보임). [호스트 추가] → 확인 메시지 [확인] → 창이 그대로 남으니 **Mail도 이어서** 입력 → [호스트 추가] → 마지막에 [완료].

```screen
caption: 새 호스트 두 번 — www 192.168.0.100 / Mail 192.168.10.24
window: 새 호스트
body:
field: 이름(빈칸이면 부모 도메인 이름 사용)(N): | www | hl
field: 정규화된 도메인 이름(FQDN): | www.icqa.or.kr
field: IP 주소(P): | 192.168.0.100 | hl
check: [ ] 연결된 PTR(포인터) 레코드 만들기(C)
buttons: *호스트 추가(H) | 취소
window: 새 호스트
body:
field: 이름(빈칸이면 부모 도메인 이름 사용)(N): | Mail | hl
field: 정규화된 도메인 이름(FQDN): | Mail.icqa.or.kr
field: IP 주소(P): | 192.168.10.24 | hl
check: [ ] 연결된 PTR(포인터) 레코드 만들기(C)
buttons: *호스트 추가(H) | 완료
```

> 이름 칸에 `www.icqa.or.kr`을 통째로 넣으면 `www.icqa.or.kr.icqa.or.kr`이 됩니다. **앞부분만** 넣습니다.

---

## 5단계. 새 별칭(CNAME) — ftp → www.icqa.or.kr (조건 3)

**icqa.or.kr** 우클릭 → **새 별칭(CNAME)...** → 별칭 이름에 `ftp`, 대상 호스트의 FQDN에 `www.icqa.or.kr` → [확인]. ([찾아보기]로 4단계의 www를 골라도 됩니다.)

```screen
caption: 새 리소스 레코드 — 별칭(CNAME). 대상은 IP가 아니라 이름(FQDN)
window: 새 리소스 레코드
body:
tabs: *별칭(CNAME)
field: 별칭 이름(빈칸이면 부모 도메인 사용)(S): | ftp | hl
field: 정규화된 도메인 이름(FQDN): | ftp.icqa.or.kr
field: 대상 호스트의 FQDN(F): | www.icqa.or.kr | hl
buttons: 찾아보기(B)... | *확인 | 취소
```

---

## 6단계. 새 메일 교환기(MX) — Mail.icqa.or.kr, 우선 순위 10 (조건 4)

**icqa.or.kr** 우클릭 → **새 메일 교환기(MX)...** → '호스트 또는 자식 도메인'은 **비워 둠**(icqa.or.kr 도메인 자체의 메일 서버이므로) → 메일 서버의 FQDN `Mail.icqa.or.kr` → 우선 순위 10 → [확인].

```screen
caption: 새 리소스 레코드 — 메일 교환기(MX). 호스트 칸은 비워 둔다
window: 새 리소스 레코드
body:
tabs: *메일 교환기(MX)
field: 호스트 또는 자식 도메인(H): |
field: 정규화된 도메인 이름(FQDN): | icqa.or.kr
field: 메일 서버의 FQDN(F): | Mail.icqa.or.kr | hl
field: 메일 서버 우선 순위(S): | 10 | hl
buttons: 찾아보기(B)... | *확인 | 취소
```

> 우선 순위는 **숫자가 작을수록 먼저** 쓰입니다(기본값 10). 메일 서버가 두 대면 MX를 두 번 만듭니다.

트리의 **icqa.or.kr**을 클릭해 레코드 네 개가 모두 생겼는지 확인합니다.

```screen
caption: icqa.or.kr 레코드 목록 — 새로 만든 4줄(빨간 줄)
window: DNS 관리자
path: DNS › ICQA-SERVER › 정방향 조회 영역 › icqa.or.kr
body:
list: 이름 | 종류 | 데이터
row: (부모 폴더와 같음) | SOA(Start of Authority) | [5], icqa-server., hostmaster.
row: (부모 폴더와 같음) | 이름 서버(NS) | icqa-server.
row: (부모 폴더와 같음) | 메일 교환기(MX) | [10] Mail.icqa.or.kr. | hl
row: ftp | 별칭(CNAME) | www.icqa.or.kr. | hl
row: Mail | 호스트(A) | 192.168.10.24 | hl
row: www | 호스트(A) | 192.168.0.100 | hl
note: 데이터 열 끝의 점은 Windows가 붙여서 보여 주는 것. 입력할 때는 넣지 않는다
```

---

## 7단계. SOA — 단위를 먼저 '초'로 (조건 5·6)

**icqa.or.kr** 우클릭 → **속성** → **[권한 시작(SOA)]** 탭. 처음에는 서버 기본값이 들어 있고, 일련 번호는 레코드를 만든 만큼 이미 올라가 있습니다.

```screen
caption: SOA 탭 처음 모습 — 간격 단위가 분·일·시간으로 섞여 있다
window: icqa.or.kr 속성
body:
tabs: 일반 | *권한 시작(SOA) | 이름 서버 | WINS | 영역 전송
field: 일련 번호(S): | 5
field: 주 서버(P): | icqa-server.
field: 책임자(R): | hostmaster.
spin: 새로 고침 간격(E): | 15 | 분 | hl
spin: 다시 시도 간격(V): | 10 | 분 | hl
spin: 다음 날짜 이후에 만료(X): | 1 | 일 | hl
spin: 최소(기본값) TTL(M): | 1 | 시간 | hl
field: 이 레코드의 TTL(T): | 0 :1 :0 :0
buttons: 확인 | 취소 | 적용(A)
```

**숫자보다 단위가 먼저**입니다. 각 줄 오른쪽 단위 드롭다운을 열어 **초**를 고른 뒤 숫자를 고칩니다. 숫자만 1200으로 바꾸면 '1200분'이 되어 오답입니다.

```screen
caption: 단위 드롭다운 — '초' 선택
window: icqa.or.kr 속성
body:
spin: 새로 고침 간격(E): | 15 | 분 | hl
menu: *초 | 분 | 시간 | 일
```

최소 TTL '1시간 30분'은 메모지로 바꿔 둡니다.

```
Refresh 1200초 → 단위 '초', 1200
Retry    900초 → 단위 '초', 900
만료   64000초 → 단위 '초', 64000   (6400 아님, 0 네 개)

최소 TTL 1시간 30분 = 60분 + 30분 = 90분 → 단위 '분', 90
          (같은 값: 90 × 60 = 5400초 → 단위 '초', 5400)
'시간' 단위로는 1.5를 넣을 수 없다 → 1이나 2를 넣으면 오답
```

| 값 | 초 | 값 | 초 |
|---|---:|---|---:|
| 15분 | 900 | 1시간 | 3,600 |
| 20분 | 1,200 | 1시간 30분 | 5,400 |
| 30분 | 1,800 | 2시간 | 7,200 |
| 10시간 | 36,000 | 1일 | 86,400 |

---

## 8단계. SOA 값 넣기 — 일련 번호·주 서버·책임자·간격 (조건 5~7)

일련 번호 10, 주 서버·책임자는 **끝의 점 없이**, 책임자는 전자 메일의 @ 자리에 점을 쓴 모양 그대로 넣습니다. 다 넣으면 **[적용] → [확인]**.

```screen
caption: SOA 완성 — 단위 '초' 세 줄 + 최소 TTL 90분
window: icqa.or.kr 속성
body:
tabs: 일반 | *권한 시작(SOA) | 이름 서버 | WINS | 영역 전송
field: 일련 번호(S): | 10 | hl
field: 주 서버(P): | ns.icqa.or.kr | hl
field: 책임자(R): | network.icqa.or.kr | hl
spin: 새로 고침 간격(E): | 1200 | 초 | hl
spin: 다시 시도 간격(V): | 900 | 초 | hl
spin: 다음 날짜 이후에 만료(X): | 64000 | 초 | hl
spin: 최소(기본값) TTL(M): | 90 | 분 | hl
field: 이 레코드의 TTL(T): | 0 :1 :0 :0
buttons: 확인 | 취소 | *적용(A)
note: '이 레코드의 TTL'은 조건이 없으므로 그대로 둔다
```

| 조건 문장 | SOA 칸 | 넣는 값 |
|---|---|---|
| 일련 번호 10 | 일련 번호 | 10 |
| 주 서버 ns.icqa.or.kr | 주 서버 | ns.icqa.or.kr (끝의 점 없이) |
| 책임자 E-mail network.icqa.or.kr | 책임자 | network.icqa.or.kr (`admin@icqa.or.kr`처럼 나오면 @ → 점) |
| Refresh / Retry / 만료 | 새로 고침 / 다시 시도 / 다음 날짜 이후에 만료 | 단위 '초' → 1200 / 900 / 64000 |
| 최소(기본) TTL 1시간 30분 | 최소(기본값) TTL | 단위 '분' → 90 |

---

## 9단계. 마무리 점검 (조건 번호에 체크)

영역 속성을 닫았다가 다시 열어 SOA 값이 그대로인지 봅니다.

| 조건 | 확인 위치 | 확인할 값 |
|---|---|---|
| 1 | 정방향 조회 영역 | icqa.or.kr (끝의 점·.zone 없음), 주 영역 |
| 2 | icqa.or.kr 레코드 목록 | www 호스트(A) 192.168.0.100 / Mail 호스트(A) 192.168.10.24 |
| 3 | 같은 목록 | ftp 별칭(CNAME) → www.icqa.or.kr |
| 4 | 같은 목록 | 메일 교환기(MX) [10] Mail.icqa.or.kr |
| 5 | 속성 → 권한 시작(SOA) | 일련 번호 10 / ns.icqa.or.kr / network.icqa.or.kr |
| 6 | 같은 탭 | 1200 초 / 900 초 / 64000 초 |
| 7 | 같은 탭 | 최소(기본값) TTL 90 분 |

## 자주 틀리는 것 5가지

1. 영역 이름에 **.zone**이나 **끝의 점**을 붙임 → 도메인만 `icqa.or.kr`.
2. SOA에서 **숫자만** 바꾸고 단위는 분·시간·일 그대로 → 단위 드롭다운을 먼저 '초'로.
3. 1시간 30분을 '시간' 단위에 1이나 2로 넣음 → **90분**(또는 5400초).
4. SOA를 먼저 맞추고 레코드를 추가 → 일련 번호가 10보다 커짐. **레코드 → SOA(마지막)** 순서.
5. 호스트 이름 칸에 FQDN 전체를 넣거나, CNAME 대상에 IP를 넣거나, MX의 호스트 칸에 `Mail`을 넣음 → 이름 칸은 앞부분만, CNAME 대상은 FQDN, MX 호스트 칸은 비움.
