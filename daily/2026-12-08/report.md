# RTU 일일 보안 보고서 2026-12-08

**상태: 주의** · 주의 상태 유지

## 상태 이유 (코드 규칙)

- [주의] 실습 클러스터에서 고위험 탐지 MODBUS_UNAUTH_WRITE (시연 · 시험 공격일 수 있다 - 운영 서버라면 위험) `E-SRV-DET-MODBUS_UNAUTH_WRITE` `E-SRV-SOURCE`
- [주의] 운영 커널이 실제 악용된 커널 CVE(KEV)에 해당한다 `E-KERNEL-KEV-AFFECTED` `E-KERNEL-VERSION`

## 핵심 수치

| 근거 | 항목 | 값 |
|---|---|---|
| `E-CI-TESTS-PASSED` | 통과한 시험 수 | 823 |
| `E-SEC-VULN-TOTAL` | 서버 이미지 알려진 취약점 전체 | 203 |
| `E-SEC-VULN-HIGH` | High | 55 |
| `E-SEC-VULN-FIXABLE-HIGH` | 수정 버전이 있는 Critical/High (배포 게이트 차단 대상) | 0 |
| `E-KERNEL-KEV-AFFECTED` | 운영 커널에 해당하는 KEV 커널 CVE | 2 |
| `E-NUCLEI-TOTAL` | Nuclei 스캔 발견 전체 (관제 서버) | 0 |
| `E-NUCLEI-HIGH` | Nuclei High 이상 (인증 우회 등) | 0 |
| `E-API-COUNT` | API-BOM 의 API 수 | 10 |
| `E-API-UNAUTH` | 인증 없는 API 수 | 1 |
| `E-KISA-EVIDENCE` | 증거가 있는 KISA 항목 수 (118개 중) | 16 |
| `E-SRV-DETECTIONS-24H` | 최근 24시간 탐지 수 | 3 |
| `E-SRV-RESPONSES-24H` | 최근 24시간 자동 대응 수 | 4 |
| `E-DEPS-OPEN-PRS` | 열린 Dependabot PR 수 | 3 |

## 서술 (검증을 통과한 문장만)

- 실습 클러스터에서 고위험 탐지 MODBUS_UNAUTH_WRITE가 확인되었습니다. 이는 시연 또는 시험 공격일 가능성이 있으므로 주의해야 합니다. `E-SRV-DET-MODBUS_UNAUTH_WRITE` `E-SRV-SOURCE`
- 운영 커널이 실제 악용된 커널 CVE(KEV)에 해당하므로 주의가 필요합니다. `E-KERNEL-KEV-AFFECTED` `E-KERNEL-VERSION`

## 다음 조치

- 실습 클러스터에서의 MODBUS_UNAUTH_WRITE 탐지를 확인하고, 해당 공격의 정체를 파악해야 합니다. `E-SRV-DET-MODBUS_UNAUTH_WRITE` `E-SRV-SOURCE`

_엔진: local:qwen2.5:7b-instruct · 문장 3개 중 검증 거부 0개_
