# RTU 일일 보안 보고서 2026-12-14

**상태: 주의** · 주의 상태 유지

## 상태 이유 (코드 규칙)

- [주의] 운영 커널이 실제 악용된 커널 CVE(KEV)에 해당한다 `E-KERNEL-KEV-AFFECTED` `E-KERNEL-VERSION`

## 핵심 수치

| 근거 | 항목 | 값 |
|---|---|---|
| `E-CI-TESTS-PASSED` | 통과한 시험 수 | 1022 |
| `E-SEC-VULN-TOTAL` | 서버 이미지 알려진 취약점 전체 | 195 |
| `E-SEC-VULN-HIGH` | High | 58 |
| `E-SEC-VULN-FIXABLE-HIGH` | 수정 버전이 있는 Critical/High (배포 게이트 차단 대상) | 0 |
| `E-KERNEL-KEV-AFFECTED` | 운영 커널에 해당하는 KEV 커널 CVE | 3 |
| `E-NUCLEI-TOTAL` | Nuclei 스캔 발견 전체 (관제 서버) | 0 |
| `E-NUCLEI-HIGH` | Nuclei High 이상 (인증 우회 등) | 0 |
| `E-API-COUNT` | API-BOM 의 API 수 | 10 |
| `E-API-UNAUTH` | 인증 없는 API 수 | 1 |
| `E-KISA-EVIDENCE` | 증거가 있는 KISA 항목 수 (118개 중) | 16 |
| `E-SRV-DETECTIONS-24H` | 최근 24시간 탐지 수 | 0 |
| `E-SRV-RESPONSES-24H` | 최근 24시간 자동 대응 수 | 0 |
| `E-DEPS-OPEN-PRS` | 열린 Dependabot PR 수 | 0 |

## CVE 숫자를 읽는 법 (숫자 ≠ 실증)

- 서버 이미지 195건은 스캐너(grype)가 SBOM 의 패키지 이름 · 버전을 취약점 DB 와 **맞춘 수**다. 그 코드가 이 서버에서 실행되는지, 밖에서 닿는 경로가 있는지는 보지 않았다 `E-SEC-VULN-TOTAL`
- Critical/High 58건 중 수정 버전이 있는 것은 0건이다. 나머지 58건은 배포판이 아직 고치지 않아 다시 빌드해도 남는다 - 숫자가 커도 지금 할 조치가 있다는 뜻은 아니고, 영향이 있는지는 VEX(영향 없음의 근거)로 따로 판단해야 한다 `E-SEC-VULN-HIGH` `E-SEC-VULN-FIXABLE-HIGH`
- 커널 KEV 3건은 **버전 번호만** 대조했다. 배포판이 백포트한 수정은 반영하지 못하고(과대 · 과소 둘 다 가능), 이 커널에서 악용을 재현하지 않았다 `E-KERNEL-KEV-AFFECTED`
- 이 보고서는 어떤 CVE 도 실제로 악용해 보지 않았다(**실증 0건**). 숫자는 '확인할 후보 목록'이지 '뚫리는 곳의 수'가 아니다.
- 같은 경고의 외부 사례(2026-12-09 파이썬 사용자 모임 · Lablup 발표): 악성 패키지 스캐너 탐지 448건 중 실제 악성은 17건(3.8%), 오탐 65.2%. 컨테이너 이미지의 Critical/High 는 빌드 후 오래된 이미지일수록 많았고(빌드 당일 151건 · 24일 지난 이미지 877건), 늘어난 대부분은 다시 빌드하면 사라지는 커널 헤더(linux-libc-dev) 항목이었다. 탐지 수는 판정이 아니다.

## 서술 (검증을 통과한 문장만)

- 운영 커널이 실제 악용된 커널 CVE(KEV)에 해당하므로 주의 상태가 유지됩니다(E-KERNEL-KEV-AFFECTED, E-KERNEL-VERSION). `E-KERNEL-KEV-AFFECTED` `E-KERNEL-VERSION`

## 다음 조치

- 운영 커널의 CVE를 모니터링하고, 필요한 경우 업데이트를 수행합니다. `E-KERNEL-KEV-AFFECTED` `E-KERNEL-VERSION`

_엔진: local:qwen2.5:7b-instruct · 문장 2개 중 검증 거부 0개_
