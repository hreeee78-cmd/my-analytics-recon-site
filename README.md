# site — 대시보드 · 보고서

정적 웹(HTML + Apache ECharts 5.6.0)입니다. 빌드 없이 이 폴더가 곧 배포물입니다. 화면의 숫자 · 문장 · 테이블 이름 · 정의서 · 계보는 모두 `data/snapshot_<cycle>.json`(파이프라인 스냅샷, 형식은 `../SCHEMA.md`)에서 옵니다. 화면은 통계를 다시 세지 않습니다.

## 파일 구조

```
site/
├─ forecast.html                                    ← 전망 › 목표 페이스 (스냅샷 forecast 절, 주간만)
├─ index.html  change.html  segments.html  experiments.html
├─ quality.html  trends.html  definitions.html     ← 대시보드 8페이지(목표 페이스 포함)
├─ report.html                                      ← A4 세로 보고서(8주에 세운다 — 지금은 «아직 세우지 않음» 자리)
├─ assets/
│   ├─ style.css     ← 토큰(라이트 · 다크) · 타이포 · 그리드 · 부품 스타일
│   ├─ print.css     ← 인쇄 · PDF 레이아웃(@page, 쪽 나눔, 쪽 꼬리말, 보고서 본문 폭 182mm)
│   └─ common.js     ← 로드 · 어댑터 · 서식 · 차트 · 부품 · 상단 바(전역 EA)
└─ data/                                   ← tools/publish_site.py 가 쓴다
    ├─ snapshot_weekly.json  snapshot_monthly.json   (out/ 의 스냅샷 복사본, 검증 통과일 때만)
    ├─ verify_weekly.json    verify_monthly.json     (검증 결과 — 데이터 품질 · 개요의 «검증» 카드)
    └─ report_weekly.json    report_monthly.json     (8주 — 보고서 AI 요약 세 문장 · 담당자 코멘트)
```

채우는 순서: `python pipeline/run.py --cycle weekly|monthly` → `python tools/verify.py` → `python tools/publish_site.py`. 보고서(`pipeline/report.py` · `report.html`)와 화면 · PDF 숫자 대조(`tools/check_site.py`)는 8주에 더합니다.

로컬에서 보기: `site/`에서 `python -m http.server 8791` → `http://127.0.0.1:8791/`. 주기는 위 오른쪽 토글 또는 `?period=monthly`, 테마는 달 · 해 단추 또는 `?theme=dark`.

## 페이지 추가 규칙

1. 새 페이지 = HTML 파일 하나. 기존 페이지를 복사해 `<script>` 안의 `EA.boot({ id, title, group }, (v) => { ... })`만 바꿉니다.
2. 화면은 `EA.ui.*` · `EA.charts.*` 부품으로만 그립니다. 부품이 모자라면 `common.js`에 더합니다.
3. 색은 토큰(`var(--ink)`, `var(--series-1)` …)만 씁니다. 차트는 `EA.tokens()`로 토큰을 읽어 다크 모드에 맞춥니다.
4. 사이드바에 넣으려면 `common.js`의 `EA.PAGES`에 한 줄.
5. 데이터 파일 이름은 `EA.config`에서만 바꿉니다.
6. 숫자 자리는 `EA.ui.metricValue(m, "current"|"previous"|"baseline")`로 씁니다 — `data-kpi` · `data-f`가 붙어 8주의 `tools/check_site.py`가 스냅샷과 대조합니다.

## 어댑터 — `EA.adapt(raw, info)` (common.js 6절)

스냅샷 필드를 이름만 바꿔 담습니다. 새 숫자를 만들지 않습니다.

| 화면용 필드 | 스냅샷에서 |
|---|---|
| `meta` | `title` · `period` · `previous_period` · `history_periods`(평균에 쓴 주기 수) · `generated_at` · `data_cutoff` · `run_seconds` · `source` |
| `metrics[]` | `kpis[]` — `current` · `previous` · `history_mean`(→ `baseline`) · `change` · `verdict`(code · label · reason · flags · evidence · checks) · `display` · `trend`(→ `series`) · `history` · `segments` · `lineage`(→ `source`) |
| `metrics[].checkList` | `verdict.checks`의 데이터 성숙도 · 표본 · 통계적 유의성 · 믹스 효과를 점검 목록으로 |
| `defs` | `definitions` (YAML 흐름 매핑이 쉼표에서 갈라진 `reason`은 화면에서만 한 문장으로 되돌림) |
| `summary` · `funnel` · `experiments` · `quality` · `annotations` · `glossary` · `limits` · `rules` | 같은 이름 그대로 (`rules` = `rules_snapshot`) |
| `forecast` | 스냅샷 `forecast`(월말 전망, SCHEMA.md 10절) 그대로. 없으면 `null` — 월간 · 옛 스냅샷. `modules.forecast`가 없는 스냅샷은 `false`로 봅니다 |
| `verify` · `report` | `data/verify_<cycle>.json` · `data/report_<cycle>.json` — 스냅샷 `generated_at`이 같을 때만 씀 |
| `human_note` | `report_<cycle>.json`의 한 줄(notes.md) → 없으면 스냅샷 `human_note` |

보여 주지 않을 것: `display.show=false` → 숫자 대신 `display.text`(«표본 부족»), 세그먼트 분해 · 믹스 효과 숫자도 숨김. `display.gray` → 회색 카드 + `gray_text`. `display.status="미성숙"` → 판단 보류 색의 알약, 추이 마지막 점에 «미성숙».

## 부품 목록 (`common.js`)

| 부품 | 함수 |
|---|---|
| 페이지 시작 · 상단 바 · 사이드바 | `EA.boot(page, render)` · `EA.shell(page, view)` |
| 판정 배지 | `EA.ui.verdictBadge(code)` · `verdictTally(summary.verdict_counts)` · 실험 `expBadge(verdict, verdict_label)` |
| KPI 카드 · 숫자 자리 · 표시 상태 | `kpiCard(m, meta)` · `metricValue(m, field)` · `displayPill(m)` · `changeText(m)` |
| 목표 페이스 차트(이달 누적 · 목표선 · 시나리오 · 필요 페이스) | `EA.charts.pace(el, forecast)` |
| 월말 도착 지점(방법마다 월말 가로 막대 · 목표 세로선) | `EA.charts.finish(el, forecast, {short})` |
| 폭포(총계 → 몫 → 총계) | `EA.charts.waterfall(el, [{label, value, kind: "total"\|"delta"}], {unit, short})` |
| 덤벨(전 → 후 점 두 개, 값이 없으면 글자) | `EA.charts.dumbbell(el, [{label, before, now, note}], {unit, beforeName, nowName})` |
| 불릿 막대(진도 · 비교선) | `EA.ui.bullet({pct, label, marks:[{label, pct}], end})` |
| 차트 카드 · 범례 · 주석 · 출처 꼬리말 | `chartCard` · `legend` · `annotationList` · `sourceFooter({definition, tables, rule, snapshot_at, note, html})` |
| 테이블(정렬) | `dataTable(el, {columns, rows, sortKey, dense, sortable})` |
| 점검 · 근거 | `evidenceList(checks)` · `evidenceDots(checks)` · `sentences(list)` |
| 구간 · 한계 · 진행 막대 | `ciBar(diff, ci, domain, tone)` · `limitBar(x, lo, hi, tone)` · `meter(cur, req, label)` |
| 실험 판정 단계 칸 · 계보 | `gateCell(state, label, note)` · `lineagePath(steps)` |
| 기타 | `alertBand` · `statusPill` · `gatePill` · `emptyState` · `summary` · `sectionHead` · `kv` · `chips` |
| 차트 | `EA.charts.trend`(임계값 구역 · 평균선 · 주석 · 미성숙) · `control`(XmR) · `bars` · `contrib`(기여 막대) · `lines` · `columns` |
| 서식 | `EA.fmt.value · mean · diff · pp · pct · p · pEq · ci · share · compact · date · dateFull · range · datetime · periodAxis` |

## 서식 — 소수 자릿수

단위별 소수 자릿수는 `common.js`의 `F.dec`(표 `DEC`) 한 곳에서 정합니다: `%` · `배`(ROAS)는 둘째 자리, 금액 · 개수는 정수. 페이지에서 따로 덮어쓰지 않습니다(기여 막대를 셋째 자리로 늘리는 `segments.html`만 예외).

큰 금액 줄여 쓰기는 `F.short(v, rule)` — `rule`은 스냅샷 `rules_snapshot.display.short_money`(`rules/display.yaml`, 억은 소수 둘째 자리 · 만은 정수, 끝의 0은 지움). 목표 페이스의 첫 화면 숫자에만 쓰고, 원 단위 전체 값은 툴팁 · 표에 둡니다.
