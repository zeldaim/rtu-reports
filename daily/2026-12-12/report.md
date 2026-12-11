# RTU 일일 보안 보고서 2026-12-12

**상태: 주의** · 오늘 상태 주의 - 운영 커널이 실제 악용된 커널 CVE(KEV)에 해당한다

## 상태 이유 (코드 규칙)

- [주의] 운영 커널이 실제 악용된 커널 CVE(KEV)에 해당한다 `E-KERNEL-KEV-AFFECTED` `E-KERNEL-VERSION`
- [주의] 근거를 못 가져온 출처가 2개 있다 - 그 부분은 판단하지 않았다 `M-CI-TESTS` `M-SERVER`

## 핵심 수치

| 근거 | 항목 | 값 |
|---|---|---|
| `E-SEC-VULN-TOTAL` | 서버 이미지 알려진 취약점 전체 | 194 |
| `E-SEC-VULN-HIGH` | High | 57 |
| `E-SEC-VULN-FIXABLE-HIGH` | 수정 버전이 있는 Critical/High (배포 게이트 차단 대상) | 0 |
| `E-KERNEL-KEV-AFFECTED` | 운영 커널에 해당하는 KEV 커널 CVE | 3 |
| `E-NUCLEI-TOTAL` | Nuclei 스캔 발견 전체 (관제 서버) | 0 |
| `E-NUCLEI-HIGH` | Nuclei High 이상 (인증 우회 등) | 0 |
| `E-API-COUNT` | API-BOM 의 API 수 | 10 |
| `E-API-UNAUTH` | 인증 없는 API 수 | 1 |
| `E-KISA-EVIDENCE` | 증거가 있는 KISA 항목 수 (118개 중) | 16 |
| `E-DEPS-OPEN-PRS` | 열린 Dependabot PR 수 | 3 |

## 서술 (검증을 통과한 문장만)

- 운영 커널이 실제 악용된 커널 CVE(KEV)에 해당한다 `E-KERNEL-KEV-AFFECTED` `E-KERNEL-VERSION`
- High: 57 `E-SEC-VULN-HIGH`
- 증거가 있는 KISA 항목 수 (118개 중): 16 `E-KISA-EVIDENCE`

## 확인하지 못한 것

- `M-CI-TESTS` Command '['gh', 'run', 'view', '48698637194', '--log']' timed out after 180 seconds
- `M-SERVER` RTU_SERVER_URL · RTU_OPERATOR_TOKEN · RTU_SITE 미설정 (서버 운영 근거 없음)

_엔진: rules · LLM 오류: RuntimeError: Ollama 연결 실패: <urlopen error [WinError 10061] 대상 컴퓨터에서 연결을 거부했으므로 연결하지 못했습니다> · 문장 3개 중 검증 거부 0개_
