# CLAUDE.md

## 이 저장소

Python으로 만든 웹 방화벽(WAF)이다. asyncio HTTP 리버스 프록시가 요청을 YAML 규칙(SQLi, SSRF, XSS)으로 검사해 뒤쪽 서버로 넘기거나 403으로 막는다.

- `movptr06/web-security`의 GitHub 포크이며 공개 저장소, MIT. README에는 팀원 4명이 적혀 있다.
- **지금은 학습용 프로토타입이다.** 기본 설정에서 루프백이 아닌 접속자는 응답을 받지 못한다(알려진 문제 1).

## 구조와 의존 방향

```text
src/waf.py            조립: 인자 파싱, 객체 생성·주입, 로그 파일 쓰기
src/web/proxy.py      HttpProxy: 프록시, X-Forwarded-For 덧붙임, 403 응답. 검사 함수는 주입받음
src/web/request.py    HttpRequest: 원시 바이트 파싱과 URL 디코딩
src/con/handler.py    Handler: 크기 제한 → allowlist → 규칙 검사 → 로그·차단 판정
src/config/config.py  설정과 규칙 파일 로드, allowlist 판정
src/log/logger.py     탐지 결과를 JSON 문자열로 변환
src/ruleset/          Rule, Definition, Detector, RuleSet, Action, Severity, validate
rules/{sqli,ssrf,xss}/  기본 규칙 YAML 8개
test/unit/            unittest 모듈. 실행 목록은 test/unit/test.txt
```

- import: `waf.py` → `config`, `log`, `con`, `web.proxy` / `con` → `ruleset`, `web.request` / `config`, `log` → `ruleset` / `ruleset` → `web.request`
- `web/proxy.py`는 내부 모듈을 import하지 않는다.
- `src`가 import 루트다(`from ruleset.rule import Rule`). `__init__.py`는 없다.
- 요청만 검사하고 응답은 그대로 전달한다. 연결 하나에 요청 하나를 처리하며 HTTPS는 지원하지 않는다.

## 설치·실행·테스트

2026-12-27에 macOS, Python 3.14.7, PyYAML 6.0.5로 확인했다. 모두 저장소 루트에서 실행한다.

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python3 src/waf.py -p 18080 127.0.0.1 8000   # 뒤쪽 서버가 127.0.0.1:8000 일 때
```

인자: `RHOST RPORT`, `-p` 수신 포트(기본 80), `-f` 설정(기본 `waf-config.yml`), `-l` 로그(기본 `waf-log.json`).

테스트(전체 CI에 해당):

```bash
(cd test; rc=0; for m in $(grep . unit/test.txt); do python3 -m unittest unit.$m || rc=1; done; exit $rc)
```

- 현재 10개 모듈 중 9개 통과, `log.logger` 실패(기대값은 `Host`, 코드는 헤더 이름을 소문자로 바꿈). 그래서 종료 코드는 1이다.
- **`test/unit/test.sh`는 합격 판정에 쓰지 않는다.** macOS 기본 bash 3.2에는 `readarray`가 없어 테스트를 하나도 안 돌리고 0으로 끝난다. 다른 bash에서도 마지막이 `echo`라 실패가 종료 코드에 남지 않는다.
- 새 테스트 모듈은 `test/unit/test.txt`에 추가해야 위 명령이 실행한다.

지식그래프(API 키 불필요):

```bash
graphify extract . --code-only   # 처음 만들 때
graphify update .                # 갱신
```

확인하지 못한 것: Linux 실행, IPv6 접속, 부하. 린트·포맷·타입 검사·빌드·배포는 설정 자체가 없다.

## 도메인 규칙

- 규칙 파일 필수 키: `name`, `description`, `severity`(CRITICAL/HIGH/MEDIUM/LOW), `action`(ALLOW/COUNT/BLOCK), `definition`. 검증은 `assert`다.
- `definition` 키: `ipv4Network`, `ipv6Network`, `method`, `header`, `cookie`, `urlResource`, `queryString`, `queryParameter`, `body`, `jsonBody`.
- **모르는 키는 조용히 무시된다.** 철자를 틀려 조건이 하나도 안 남으면 모든 요청이 일치한다. `action`, `severity` 오타도 시작할 때 걸리지 않는다.
- 조건이 여러 개면 모두 맞아야 한다(AND). `method`는 완전 일치, IP는 대역 포함, 나머지는 정규식이다.
- `header`, `cookie`, `queryParameter`, `jsonBody`는 `이름: 정규식` 꼴이고 `"*"`는 모든 이름이다. 한 항목 안에 이름을 여러 개 쓰면 **하나만 맞아도 된다**(OR).
- 정규식의 줄바꿈은 지우고 이어 붙인다(YAML `|` 블록). 줄 끝 공백은 정규식에 남는다.
- 헤더 이름은 소문자로 바뀐다. 헤더 값, 경로, 쿼리, 본문은 URL 디코딩 후 검사하지만 **쿠키는 디코딩하지 않는다.**
- ALLOW 규칙은 평가에서 빠진다. 처음 일치한 규칙에서 멈추며, 디렉터리 안 순서는 `os.walk`에 달려 있다.
- `waf-config.yml` 키: `rules`(`file`은 파일이나 디렉터리, 실행 위치 기준 경로. `action`으로 덮어쓰기), `allow`(`ipv4Network`, `ipv6Network`, `userAgent`), `x-forwarded-for`(신뢰 프록시), `size`(`max`와 `action` 둘 다 필요, `action`은 ALLOW/BLOCK만), `block`(차단 페이지 파일).
- `size`를 생략하면 `max` 8KB, `action` ALLOW다. 넘는 본문은 비우고 나머지 항목만 검사한다.
- 규칙이나 정규식을 바꾸면 오탐(정상 요청)과 미탐(공격 요청)을 함께 확인한다.

## 건드리면 안 되는 것

- 실행 로그(`waf-log.json`, `-l`로 지정한 파일)에는 Authorization, 쿠키, 본문이 평문으로 남는다. 커밋하지 말고 이슈·PR에 붙이지 않는다.
- `.env`는 커밋하지 않는다. 저장소에 비밀값을 넣지 않는다.
- `LICENSE`의 저작권 표시와 README의 팀원 표기는 요청 없이 바꾸지 않는다.
- git 기록을 재작성하거나 force push하지 않는다.

## 알려진 문제

커밋 `0cf2350` 기준. [재현]은 실행해 확인, [코드]는 코드를 읽어 확인.

1. [재현] `config.py:85-89`: `forward`를 초기화하지 않아 신뢰 목록 밖 IP는 `UnboundLocalError`, 응답 없음.
2. [재현] `config.py:75-76`, `handler.py:19-24`: 8KB 넘는 본문은 본문 검사를 건너뛴다. 24번 줄은 `http.json_body`가 아닌 `self.json_body`를 비운다.
3. [재현] `request.py:10-13,45-46`: 쿠키 우회 3가지(URL 인코딩, 깨진 조각이 앞에 있음, `Cookie` 헤더 2개).
4. [코드] `proxy.py:82-98`: chunked를 풀고도 `Transfer-Encoding` 헤더를 그대로 보낸다.
5. [코드] `proxy.py:27-103`: 길이 없는 응답은 본문 유실, HEAD·304는 멈춤, `Reader.read` 재귀 한도, EOF 미처리.
6. [코드] `config.py:96`: allowlist의 User-Agent 조건이 반대(`not user_agent_`여야 함).
7. [코드] `config.py:89-102`, `request.py:34-37`: 위조한 X-Forwarded-For로 allowlist 통과.
8. [재현] 기본 규칙 오탐: 문자열이 있는 JSON 본문(SQLi), `JSESSIONID` 쿠키(XSS). 원인은 `"`, `on[a-z]+=` 같은 넓은 패턴.
9. [코드] `ruleset.py:17-22`, `handler.py:46`: 먼저 걸린 COUNT 규칙이 뒤의 BLOCK을 무력화한다.
10. [코드] `rules/`: SSRF의 `[^https?]://`는 문자 집합이라 `ftp://` 등이 통과, XSS는 `<script src=…>`를 놓침, URL 경로 규칙 없음.
11. [코드] User-Agent 없음, `X-Forwarded-For: unknown` 등은 예외가 나 오류 응답 없이 빈 응답이나 무응답이 된다.
12. [재현] 규칙의 키·action 오타를 잡지 못한다(`definition.py:55-65`, `action.py:8-12`).
13. [코드] `detector.py:129-146`: `jsonBody` 규칙은 숫자 값이나 최상위 배열에서 예외.
14. [코드] 로그: 재시작마다 배열이 중첩되고, 탐지마다 파일 전체를 다시 쓴다.
15. [코드] 읽기 시간 제한이 없고 크기 검사 전에 본문을 전부 메모리에 읽는다.
16. [코드] README의 clone 주소가 원본 저장소를 가리킨다.

## 작업 규칙

1. 구현, 개선, 수정 등 작업 진행은 로컬과 원격에 브랜치/워크트리(반드시 프로젝트 폴더 `.worktrees` 밑에 만들 것) 개설 후 진행.
2. 모든 코드는 '클린아키텍처'와 'SOLID' 원칙을 절대 준수할 것. (아키텍처는 일류적 구성이어야 함.)
3. 설계상 필요한(타당한) 경우를 제외하고 중복구현을 절대 금지함.
4. advisor 및 code-review를 적극 활용해 2번 원칙과 코드 품질을 유지할 것. 리뷰는 변경 전체를 한 번에 하고, 지적 사항을 모두 고친 뒤 고친 부분만 다시 확인할 것. (600줄이 넘어가는 파일은 미준수 의심해볼 것.)
5. 작업 범위를 축소하거나 미루지 말 것. 발견한 결함은 모두 근본 수정. 새 기능은 추가하지 말고 보고.
6. 규칙은 메모리가 아닌 구조(테스트·훅·검사)로 강제할 것.
7. 해당 브랜치를 각 단계별로 커밋(커밋은 항상 원격도 함께)/푸시. (원격 레포가 없는 경우 private 레포 생성)
8. 끝나면, 전체 CI를 통과시킨 뒤 PR로 묶어 메인으로 머지 후 배포·검증. (배포 설정이 되어 있지 않으면 무시) 테스트 합격 여부를 시간·속도나 재실행에 기대지 말 것.
9. 마무리로 해당 브랜치와 워크트리를 로컬·원격 모두 제거(로컬 브랜치 폴더 포함). graphify 지식그래프 갱신.
10. 작업은 의존관계를 파악해 워크플로우 및 다중 에이전트를 활용할 것. (의미없는 대기 시간 최소화)
11. 스킬을 적절하게 활용할 것. (필수: graphify[`graphify-out`은 `.gitignore`에 추가] / 선택: hallmark, Impeccable, unslop, cloudflare/security-audit-skill)
12. 깃허브 CI 사용 금지. (배포를 위한 Caddy 정도만 허용)
13. Paseo Advisor(/paseo-advisor, [Advisor])는 사용자가 별도로 지정하지 않으면 Advisor(Claude)를 우선 사용한다. Claude 사용 불가·한도 초과·서비스 오류일 때만 동일한 요청으로 Advisor Fallback(GPT)을 한 번 호출하고 전환 사실을 알린다. 거절·취소·권한 대기 시에는 전환하지 않는다.

## 이 프로젝트에 적용할 때

- **1**: `git worktree add .worktrees/<이름> -b <브랜치>` 후 `git push -u origin <브랜치>`.
- **2**: 도메인 `src/ruleset`, 유스케이스 `src/con`, 어댑터 `src/web`·`src/config`·`src/log`, 조립 `src/waf.py`. 의존은 도메인 쪽으로만 둔다. 현재 위반: `ruleset`이 `web.request`를 import하고, allowlist 판정이 설정 계층에 있다.
- **3**: 매칭 조건은 `detector.py`의 기존 함수를 재사용한다. 지금 있는 중복: `Detector._group`/`_object`, `Definition._group`/`_header`.
- **4**: 600줄 넘는 파일은 없다(최대 `src/ruleset/detector.py` 253줄).
- **6**: 지금 강제 수단은 위 테스트 명령을 손으로 돌리는 것뿐이다. 훅, 린터, CI가 없다. 아직 없는 검사: 테스트를 돌리는 pre-push 훅, import 방향 검사, 규칙 파일의 키·action 검증, 기본 규칙의 정상·공격 예시 테스트, 프록시·설정 테스트, 600줄 검사.
- **7**: 원격 `origin`이 있으므로 새 저장소를 만들지 않는다. 공개 저장소이니 푸시 전에 로그와 비밀값이 섞였는지 본다.
- **8**: 여러 사람이 쓰는 저장소라 **PR까지만 만들고 병합은 팀이 한다.** 전체 CI는 위 테스트 명령이며 `log.logger`를 고치기 전에는 통과하지 않는다. 배포 설정이 없으므로 배포는 생략한다.
- **9**: PR이 열려 있는 동안 원격 브랜치를 지우면 PR이 닫히므로 병합된 뒤에 정리한다. 남의 브랜치·워크트리는 지우지 않는다.
- **11**: 화면이 없으므로(차단 페이지는 한 줄 HTML) hallmark, Impeccable, unslop은 해당 없다. 보안 점검에는 security-audit-skill이 맞는다.
- **12**: `.github/`가 없다. 워크플로를 새로 만들지 않는다.
