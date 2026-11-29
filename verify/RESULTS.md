# Log4Shell 비교 매트릭스 — 검증 결과 (담당 C)

마지막 업데이트: 2026-11-30 (실행자: 담당 C, 본인 PC 재현)

| 조건 | 대상 | log4j | JDK/Tomcat | 기대 동작 | LDAP 질의 | 로딩 성공 | `/tmp/success` | 결론 | 증거 로그 |
|---|---|---|---|---|---|---|---|---|---|
| ① | victim-v1 | 2.14.1 | JDK 8u181 (trustURLCodebase=true) | 원격 클래스 로딩 RCE | O | O | O | **성공** | `results/cond1-20261130-021320.log` |
| ② | victim-v2 | 2.14.1 | JDK 8u212 (trustURLCodebase=false) | 원격 로딩 차단 | O | X | X | **차단 확인(정상)** | `results/cond2-20261130-021457.log` |
| ③ | victim-v2 | 2.14.1 | JDK 8u212 + Tomcat 9.0.56(forceString 유지) | 로컬 가젯 체인 RCE | O | O (원격 HTTP 없이) | O | **성공(로컬 우회)** | `results/cond3-20261130-021535.log` |
| ④ | victim-v3 | 2.17.1 | JDK 11 | 질의 자체 차단(패치 대조군) | **X(질의 자체 없음)** | - | X | **근본 차단 확인** | `results/cond4-20261130-021515.log` |

판정 근거:
- LDAP 질의: attacker 로그의 `Received LDAP Query` 유무
- 로딩 성공: ①③은 `/tmp/success` 생성 여부로 판정. ①은 `New HTTP Request`+`Response Code: 200`(원격 클래스 로딩)까지 수반, ③은 그 과정 없이(`javax.el.ELProcessor payload`만 전송) 바로 생성됨 — **원격 로딩 없이도 로컬 가젯만으로 코드 실행이 된다는 직접 증거**
- ②: LDAP 질의는 발생했지만 `Send LDAP reference result`까지만 찍히고 `New HTTP Request`가 전혀 없음 → 원격 클래스 로딩 단계에서 확실히 끊김
- ④: attacker 로그가 완전히 공백 → JNDI lookup 자체가 코드에서 제거되어 질의 시도조차 하지 않음(①②③과 질적으로 다른 차단)

## 종합 해석

- **①↔②**: log4j·웹앱(vuln-app, Tomcat)은 완전히 동일, JDK 패치레벨(8u191 경계)만 다름. `trustURLCodebase` 기본값이 `true→false`로 바뀌는 것만으로 "원격" RCE가 깨끗하게 막힘.
- **②↔③**: 같은 victim-v2 컨테이너, 페이로드만 다름(`Basic` vs `TomcatBypass`). JDK가 원격 로딩을 막아도, Tomcat이 기본 제공하는 `BeanFactory`+`ELProcessor`를 이용하면 **로컬 참조만으로 코드 실행이 가능** — JDK 패치(`trustURLCodebase`) 하나만으로는 Log4Shell을 완전히 막지 못한다는 걸 실증.
- **③의 전제 조건**: 이 가젯은 Tomcat이 `forceString` 옵션을 가진 버전(9.0.62 이하)일 때만 통함. 실제 victim-v2는 Log4Shell 공개 시점과 거의 같은 시기인 **Tomcat 9.0.56(2021-12-02 빌드)**으로 고정되어 있어, 이건 임의의 취약한 옛날 버전이 아니라 **사건 당시 실제로 존재했던 조합의 재현**임. Tomcat은 이후 버그 65736(2022-05-16, Tomcat 9.0.63)으로 이 가젯을 독립적으로 차단함 — 즉 로컬 가젯 체인이 막힌 건 JDK나 log4j 패치 덕이 아니라 **Tomcat 자체의 별도 후속 보안 강화** 때문.
- **①②③↔④**: log4j가 2.17.1로 완전히 패치되면 `JndiLookup` 코드 자체가 사라져, 어떤 페이로드를 보내도 JNDI 질의 자체가 시도되지 않음. JDK나 Tomcat 설정과 무관한 **근본적 차단**이라는 점에서 ①②③의 "우회 가능한 부분적 방어"와 질적으로 다름.

## 참고
- 판정 기준·트리거 방식: `docs/victim-handoff.md` §8–9, `attacker/README.md`
- 조건③ 환경 근거(Tomcat 9.0.56 고정 이유): Apache Tomcat 체인지로그 bug 65736 — forceString 옵션이 2022-05-16 릴리스된 9.0.63부터 보안 강화로 제거됨. 9.0.56(2021-12-02)은 Log4Shell 공개(2021-12-10) 시점과 거의 동일한 시기의 실제 릴리스.
- 전체 실행 로그는 `verify/results/` 폴더에 타임스탬프별로 보관.
