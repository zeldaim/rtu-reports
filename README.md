# rtu-reports - 무인 배수지 RTU 보안 보고서 기록 (자동 생성)

[reservoir-rtu-lab](https://github.com/zeldaim/reservoir-rtu-lab) 의 `reports/run_daily.sh` 가 매일 만든 결과만 모은 레포다. 코드는 그쪽에 있다.

매일 08:00(작업 스케줄러) 만든다. **실행마다 커밋 하나** - 같은 날 다시 돌려 파일이 덮어써져도 이전 버전은 git 이력에 남는다 (`git log -p -- reports/history/daily/<날짜>/report.md`).

| 경로 | 내용 |
|---|---|
| `index.html` | 대시보드 (날짜별 상태 · 핵심 지표 추세 · 오늘 서술) |
| `screenshots/<날짜>.png` · `latest.png` | 그날 대시보드 화면 |
| `daily/<날짜>/report.md` | 일일 보고서 (상태 · 이유는 코드 규칙, 서술은 로컬 LLM 중 검증 통과분) |
| `daily/<날짜>/evidence.json` | 그날 근거 원본 (모든 숫자의 출처) |
| `comprehensive/<기간>.md` | 종합보고서 (일요일마다 7일) |

![오늘 대시보드](screenshots/latest.png)

만드는 법과 검증 방식: reservoir-rtu-lab 의 개발 문서 3.52 · `reports/`.

**공개 범위:** 시뮬레이션 랩의 보안 상태(시험 수 · 취약점 수 · 커널 · 스캔 결과 · 서버 탐지 종류별 개수)만 담는다. 토큰 · 비밀번호 · IP · 로그 원문은 넣지 않는다 (수집기가 숫자와 짧은 이름만 만든다).
