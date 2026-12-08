# 머니코디 — 한국 금융 계산기·비교 도구 모음

> 예적금 금리, 알뜰폰 요금제, 아파트 청약, 공모주, 전세대출·취득세·연봉 실수령액을 **한 사이트에서 숫자로 비교**하는 무료 웹앱입니다.
> 서버비 0원으로 돌아가고, 설치하면 앱처럼 열립니다. → **[moneycodi.com](https://moneycodi.com/?utm_source=github&utm_medium=referral&utm_campaign=home&utm_content=inline_link)**

[![사이트](https://img.shields.io/badge/moneycodi.com-무료·회원가입%20없음-2f6f4e)](https://moneycodi.com/?utm_source=github&utm_medium=referral&utm_campaign=home&utm_content=inline_link)
![페이지](https://img.shields.io/badge/공개%20페이지-162개-lightgrey)
![가이드](https://img.shields.io/badge/심층%20가이드-25편-lightgrey)
![계산기](https://img.shields.io/badge/계산기-16종-lightgrey)
![회사](https://img.shields.io/badge/연봉조회-55만%20사업장-lightgrey)

---

## 왜 만들었나

금리·청약·통신비를 비교하려면 보통 사이트 서너 개를 열어야 합니다. 광고와 상담 유도 문구 사이에서 **실제 숫자**를 찾기가 어렵고, "최고 연 4.3%"가 우대조건을 다 채웠을 때만 나오는 값이라는 설명은 잘 보이지 않습니다.

그래서 이렇게 정했습니다.

- **숫자를 먼저** 보여 줍니다. 결론 숫자 → 계산 공식 → 실제 숫자 표 순서.
- **출처와 기준 시각**을 화면에 답니다. 금리는 조회 시점, 청약은 공고, 알뜰폰은 수집 시각.
- **회원가입 없이** 전부 열립니다. 계산 조건은 브라우저에만 저장합니다.

---

## 1. 지금 있는 것

| 기능 | 무엇을 보여 주나 | 링크 |
|---|---|---|
| 금리 비교 | 예금·적금·신용대출·주담대·전세대출을 기간·권역별로. 금융감독원 「금융상품통합비교공시」를 **조회 시점에** 불러옵니다 | [금리 순위](https://moneycodi.com/rates/?utm_source=github&utm_medium=referral&utm_campaign=rates&utm_content=inline_link) |
| 알뜰폰 | 17개 사업자 공개 요금제 **1,975건**을 매일 수집해, 조건별 필터(월 5천원 이하 153개·무제한 47개·평생할인 132개)와 **24개월 실부담**으로 | [알뜰폰 비교](https://moneycodi.com/mvno/?utm_source=github&utm_medium=referral&utm_campaign=mvno&utm_content=inline_link) |
| 아파트 청약 | 청약홈 공고 기준 분양 일정·자격·가점 | [청약 일정](https://moneycodi.com/apt/?utm_source=github&utm_medium=referral&utm_campaign=apt&utm_content=inline_link) |
| 공모주 | 이번 주 청약 일정·희망 공모가·주관사 | [공모주](https://moneycodi.com/ipo/?utm_source=github&utm_medium=referral&utm_campaign=ipo&utm_content=inline_link) |
| 코인·시세 | 비트코인·이더리움 김치프리미엄, 환율, 코스피·나스닥 | [투자·시세](https://moneycodi.com/coin/?utm_source=github&utm_medium=referral&utm_campaign=coin&utm_content=inline_link) |
| 금융 뉴스 | 평일 아침 3줄 브리핑 + RSS | [뉴스](https://moneycodi.com/news/?utm_source=github&utm_medium=referral&utm_campaign=news&utm_content=inline_link) |
| 회사 연봉 | 전국 552,864개 사업장 평균연봉 + 내 연봉 티어·상위 % | [연봉 조회](https://moneycodi.com/calc/salary-tier/?utm_source=github&utm_medium=referral&utm_campaign=salary_tier_launch&utm_content=inline_link) |
| 내 순자산 티어 (신규) | 가계금융복지조사 2026으로 전국 가구 상위 %·동년배 중앙값 대비 배수, 결과 카드 | [순자산 티어](https://moneycodi.com/calc/wealth-tier/?utm_source=github&utm_medium=referral&utm_campaign=calc_wealth-tier&utm_content=inline_link) |
| 통신비 낭비 진단 | 내 요금 vs 1,975개 중 맞춤 TOP 3 · 24개월 차이 금액·절약 영수증 카드 | [낭비 진단](https://moneycodi.com/calc/mvno-save/?utm_source=github&utm_medium=referral&utm_campaign=calc_mvno-save&utm_content=inline_link) |
| 주식 조건 검색 (신규) | 코스피·코스닥 **2,771종목**을 배당수익률·PBR·PER·시총으로. 고배당 4%↑ 516·저PBR 1배 미만 1,698·저PER 10배↓ 789종목, 리츠·스팩 제외, 조건 URL 공유 | [주식 스크리너](https://moneycodi.com/invest/screener/?utm_source=github&utm_medium=referral&utm_campaign=20261208_invest-screener&utm_content=inline_link) |
| 물타기 평단가 (신규) | 추가 매수 후 새 평단가·총투자금·본전까지 상승률·목표 평단가까지 필요 수량 | [물타기](https://moneycodi.com/calc/stock-avg/?utm_source=github&utm_medium=referral&utm_campaign=20261208_invest-screener&utm_content=inline_link) |
| 배당금 월수령 (신규) | 배당소득세 15.4% 반영 세후 월 배당, 목표 월 배당에 필요한 투자금 역산, 금융소득 2,000만원 기준 | [배당 월수령](https://moneycodi.com/calc/dividend/?utm_source=github&utm_medium=referral&utm_campaign=20261208_invest-screener&utm_content=inline_link) |
| 해외주식 양도세 (신규) | 연간 차익 − 250만원 공제, 22% 세액·세후 차익·실효세율, 절세 팁 | [양도세](https://moneycodi.com/calc/us-stock-tax/?utm_source=github&utm_medium=referral&utm_campaign=20261208_invest-screener&utm_content=inline_link) |

---

## 1-B. 공유되도록 만든 도구 (2026-12 신규)

결과가 이미지·링크로 남아 스스로 퍼지는 도구입니다. 회원가입 없이 열립니다.

| 도구 | 무엇을 보여 주나 | 바로가기 |
|---|---|---|
| 2026 연말정산 13월의 월급 | 총급여·부양가족·신용카드·체크카드·월세·연금저축·IRP·기납부세액 → 예상 환급액과 등급(환급왕~세금 주의보), 항목별 공제 효과, 1080×1350 영수증 카드 | [tax-refund](https://moneycodi.com/calc/tax-refund/?utm_source=github&utm_medium=organic&utm_campaign=tax_refund&utm_content=inline_link) |
| 프리랜서 3.3% 환급 | 수입·업종(인적용역 8개 고시 경비율)·부양가족·노란우산공제·연금저축 → 5월 종합소득세 환급·추가납부, 3.3% 대비 환급률 등급, 영수증 카드 | [tax-refund?mode=freelancer](https://moneycodi.com/calc/tax-refund/?mode=freelancer&utm_source=github&utm_medium=organic&utm_campaign=calc_tax-refund&utm_content=inline_link) |
| 대출 갈아타기 절약 | 잔액·현재 금리·남은 기간·상환방식 → 1년 이자 절약, 총 절약, 월 상환액 변화, 중도상환수수료 손익분기. 갈아탈 금리는 금감원 공시 연동 | [loan-switch](https://moneycodi.com/calc/loan-switch/?utm_source=github&utm_medium=organic&utm_campaign=calc_loan-switch&utm_content=inline_link) |
| 내 연봉 티어 | 국세청 신고 2,102만 명 분포에서 상위 %·티어·2026년 월 실수령액. 회사명을 넣으면 55만 사업장 평균연봉과 나란히 비교 | [salary-tier](https://moneycodi.com/calc/salary-tier/?utm_source=github&utm_medium=referral&utm_campaign=calc_salary-tier&utm_content=inline_link) |
| 내 순자산 티어 | 가계금융복지조사 2026(2026-03-31 기준)로 전국 가구 상위 %·티어·동년배 중앙값 대비 배수. 1080×1350 결과 카드 저장 | [wealth-tier](https://moneycodi.com/calc/wealth-tier/?utm_source=github&utm_medium=referral&utm_campaign=calc_wealth-tier&utm_content=inline_link) |
| 통신비 낭비 진단 | 지금 내는 통신비·데이터 사용량으로 24개월 차이 금액과 맞춤 TOP 3(사업자 중복 없이). 절약 영수증 카드 저장 | [mvno-save](https://moneycodi.com/calc/mvno-save/?utm_source=github&utm_medium=referral&utm_campaign=calc_mvno-save&utm_content=inline_link) |

조건은 주소에 남기 때문에(`?s=5000`, `?nw=&age=`, `?f=&d=&net=`, `?s=&d=&k=&cr=&ck=&r=&ps=&ir=&t=`) 링크를 받은 사람이 같은 화면을 바로 열어 볼 수 있습니다.

- **연말정산 전체 글**: [2026 연말정산 13월의 월급 — 환급액 계산법과 12월 31일 전 체크리스트](https://hsangwoo84.github.io/moneycodi-guide/tax-refund/) — 카드 공제 105만원 = 173,250원, 연금저축 600만원 더하면 1,163,250원, 총급여별 표·공제율·FAQ
- **프리랜서 3.3% 전체 글**: [프리랜서 3.3% 종합소득세 환급 — 수입별 환급액과 업종별 단순경비율](https://hsangwoo84.github.io/moneycodi-guide/freelancer-tax/) — 수입 1,200만원 290,048원 환급, 5,300만원 안팎부터 추가납부, 인적용역 8개 경비율·노란우산·연금저축 효과
- **대출 갈아타기 전체 글**: [대출 갈아타기 1년 이자 절약 — 중도상환수수료 손익분기 계산법](https://hsangwoo84.github.io/moneycodi-guide/loan-switch/) — 3,000만원 1%p면 1년 271,181원, 수수료 14만원이면 본전 6개월, 잔액·상환방식별 표
- **순자산 티어 전체 글**: [내 순자산은 전국 상위 몇 %? — 2026 가계금융복지조사 표 + 통신비 24개월 낭비 계산법](https://hsangwoo84.github.io/moneycodi-guide/wealth-mvno-save/) — 나이대별 중앙값·10분위 경계 표와 1,975건 통신비 계산법
- **주식 조건 검색 전체 글**: [국내 주식 배당주 조건 검색 — 배당 4%·저PBR·저PER 스크리너와 계산기 3종](https://hsangwoo84.github.io/moneycodi-guide/stock-screener/) — 조건별 종목 수 표(배당 4%↑ 516·PBR 1배 미만 1,698·PER 10배↓ 789), 시총 1조 이상 고배당·저PBR 예시, 물타기·배당·양도세 계산 예시

---

## 2. 기본 계산기 12종 (금액·기간 프리셋 포함)

계산기는 **금액·기간을 미리 넣은 페이지**로도 만들어 두었습니다(예적금 36 · 대출 24 · 연봉 18 · 전세 6개 페이지). 검색으로 바로 그 조건의 결과 표에 도착할 수 있습니다.

| 계산기 | 하는 일 | 예시 바로가기 |
|---|---|---|
| 예금 이자 | 세후 이자·만기 수령액(이자소득세 15.4%) | [1억원·24개월](https://moneycodi.com/calc/deposit/100m-24m/?utm_source=github&utm_medium=referral&utm_campaign=calc_deposit&utm_content=inline_link) |
| 적금 | 월 납입 기준 만기 금액 | [적금 계산기](https://moneycodi.com/calc/deposit/?utm_source=github&utm_medium=referral&utm_campaign=calc_deposit&utm_content=inline_link) |
| 대출 이자 | 원리금균등·원금균등·만기일시 비교 | [2억원·24개월](https://moneycodi.com/calc/loan/200m-24m/?utm_source=github&utm_medium=referral&utm_campaign=calc_loan&utm_content=inline_link) |
| 연봉 실수령액 | 2026년 4대보험·소득세 반영 | [연봉 5,000만원](https://moneycodi.com/calc/salary/5000/?utm_source=github&utm_medium=referral&utm_campaign=calc_salary&utm_content=inline_link) |
| 청약 가점 | 무주택·부양가족·통장 기간 84점 | [청약 가점](https://moneycodi.com/calc/apt-score/?utm_source=github&utm_medium=referral&utm_campaign=calc_apt-score&utm_content=inline_link) |
| 중도상환수수료 | 면제 시점(보통 3년)과 남은 수수료 | [중도상환](https://moneycodi.com/calc/prepayment/?utm_source=github&utm_medium=referral&utm_campaign=calc_prepayment&utm_content=inline_link) |
| 취득세 | 6억·9억 구간, 다주택 중과, 생애최초 감면 | [취득세](https://moneycodi.com/calc/acq-tax/?utm_source=github&utm_medium=referral&utm_campaign=calc_acq-tax&utm_content=inline_link) |
| 전월세 전환 | 월세 ↔ 전세 전환율과 법정 상한 | [전월세 전환](https://moneycodi.com/calc/jeonse/200m/?utm_source=github&utm_medium=referral&utm_campaign=calc_jeonse&utm_content=inline_link) |
| 전세대출 | 보증기관별 한도·이자 | [전세대출](https://moneycodi.com/calc/jeonse-loan/?utm_source=github&utm_medium=referral&utm_campaign=calc_jeonse-loan&utm_content=inline_link) |
| 김치프리미엄 | 달러가·환율·국내가로 김프 계산 | [코인](https://moneycodi.com/coin/?utm_source=github&utm_medium=referral&utm_campaign=coin&utm_content=inline_link) |
| 알뜰폰 24개월 | 할인 종료 후 정상가까지 합산 | [알뜰폰](https://moneycodi.com/mvno/?utm_source=github&utm_medium=referral&utm_campaign=mvno&utm_content=inline_link) |
| 대출 상환방식 | 기간·거치에 따른 총이자 차이 | [계산기 허브](https://moneycodi.com/calc/?utm_source=github&utm_medium=referral&utm_campaign=calc_hub&utm_content=inline_link) |

### 숫자 예시 (2026년 12월 기준 요율·가정)

- 1,000만원 정기예금, 연 3.5%, 1년 → **세후 이자 296,100원**
- 연봉 5,000만원 → **월 실수령 3,556,060원**
- 3억원 대출, 연 4.5%, 10년 → 원리금균등 총이자보다 **원금균등이 약 504만원 적음**
- 보증금 2억원 차액에 월세 50만원 → **전월세 전환율 3.0%** (법정 상한 5.25%)
- 5억원 1주택 취득세 → **5,500,000원** (다주택은 8%·12% 중과)
- 월 3,300원 알뜰폰 요금제 → **24개월 실부담 490,600원**
- 공모가 2만원 × 10주 → **증거금 100,000원** (50% 기준)

> 위 값은 계산 공식을 보여 주기 위한 예시입니다. 실제 가입·계약 조건은 금융사 공시와 약관을 확인하세요.

---

## 2-B. 전국 사업장 평균연봉 조회 (2026-12 신규)

상장사 109곳만 보던 회사 연봉 조회를 **전국 552,864개 사업장**으로 넓혔습니다. 국민연금공단이 매월 공개하는 「국민연금 가입 사업장 내역」(가입자 3인 이상 법인·10인 이상 개인사업장, 2026년 10월 신고분)을 보험료율로 역산합니다.

**추정식**: 1인 평균 기준소득월액 = 당월고지금액 ÷ 보험료율(2026년 **9.5%**) ÷ 가입자 수 → 추정 연봉 = × 12

| 규모 | 사업장 수 | 평균 추정연봉 | 중위 |
|---|---|---|---|
| 3~9인 | 339,163곳 | 3,922만원 | 3,779만원 |
| 10~49인 | 185,106곳 | 4,092만원 | 3,983만원 |
| 50~299인 | 25,226곳 | 4,725만원 | 4,576만원 |
| 300~999인 | 2,600곳 | 5,321만원 | 5,413만원 |
| 1,000인 이상 | 769곳 | 6,008만원 | 6,029만원 |

| 업종(대분류) | 사업장 수 | 평균 추정연봉 |
|---|---|---|
| 금융·보험 | 5,415곳 | 6,593만원 |
| 제조업 | 92,482곳 | 5,461만원 |
| 정보통신 | 15,068곳 | 4,867만원 |
| 숙박·음식 | 15,976곳 | 3,527만원 |

- **상한 주의**: 국민연금 기준소득월액 상한이 659만원(2026.7~2027.6)이라, 상한에 걸린 952곳은 **7,908만원 이상**으로 표시합니다. 상장사는 DART 사업보고서 실측값을 대표 숫자로 함께 보여 줍니다(삼성전자 1억 5,800만원 / 국민연금 추정 7,824만원).
- **전체 글**: [내 연봉 상위 몇 %일까 — 전국 55만 사업장 평균연봉 조회](https://hsangwoo84.github.io/moneycodi-guide/salary-tier/)
- **바로 조회**: [내 연봉 티어 · 회사 평균연봉](https://moneycodi.com/calc/salary-tier/?utm_source=github&utm_medium=referral&utm_campaign=salary_tier_launch&utm_content=inline_link)

---

## 3. 알뜰폰 조건별 비교 · 주간 결산

알뜰폰은 “할인가”가 아니라 **24개월 실부담**으로 봐야 순위가 맞습니다. 2026년 12월 6일 21:31 수집 기준 **17개 사업자 1,975개** 요금제입니다(망별 LG U+ 861·SKT 561·KT 553).

| 구간 | 요금제 수 | 24개월 월평균 최저 | 고를 때 기준 | 링크 |
|---|---|---|---|---|
| 전체 | 1,975개 | 1,490원 | 망·데이터 구간으로 먼저 좁히기 | [순위 보기](https://moneycodi.com/mvno/?utm_source=github&utm_medium=referral&utm_campaign=20261206_mvno-24months&utm_content=inline_link) |
| 데이터 무제한 | 47개 | 20,909원 (중간값 29,900원) | 소진 후 QoS 1·3·5·10Mbps | [무제한 비교](https://moneycodi.com/mvno/unlimited/?utm_source=github&utm_medium=referral&utm_campaign=20261206_mvno-24months&utm_content=inline_link) |
| 월 5,000원 이하 | 153개 | 10원 (중간값 3,900원) | 할인형 67개는 5~24개월 뒤 3,300~41,800원 | [초저가 비교](https://moneycodi.com/mvno/under-5000/?utm_source=github&utm_medium=referral&utm_campaign=20261206_mvno-24months&utm_content=inline_link) |

- **할인 유형**(대표 329개): 평생할인 132개 · 기간할인 118개 · 할인 없음 79개. 기간할인은 할인 종료 후 요금이 중간값 **3.7배**로 오릅니다.
- **계산식**: 24개월 실부담 = 할인가 × 할인 개월 + 정상가 × 남은 개월. 월 3,300원 요금제의 할인이 6개월이면 3,300×6 + 27,500×18 = **514,800원**(월평균 21,450원)입니다.
- **전체 글**: [알뜰폰 1,975개 조건별 비교 — 월 5천원 이하 153개, 평생할인 132개](https://hsangwoo84.github.io/moneycodi-guide/mvno-1975/) · [알뜰폰 24개월 실부담 비교](https://hsangwoo84.github.io/moneycodi-guide/mvno-24months/)

### 주간 결산 `/weekly/`

매주 월요일 갱신되는 한 화면 요약입니다. 이번 주(12월 1주) 기준 알뜰폰 24개월 실부담 최저 **월평균 1,490원**(24개월 35,760원), 정기예금 최고 금리와 공모주 다음 청약 일정은 **조회 시점**에 금감원 공시·청약홈 공고를 읽어 채웁니다.

→ [이번 주 주간 결산 보기](https://moneycodi.com/weekly/?utm_source=github&utm_medium=referral&utm_campaign=weekly&utm_content=inline_link)

---

## 4. 심층 가이드 25편

계산 공식과 실제 숫자 표로 정리한 글입니다. 각 글은 관련 계산기와 연결됩니다.

| 주제 | 결론 숫자 | 링크 |
|---|---|---|
| 예금 이자 세금 | 15.4% 원천징수, 비과세·ISA로 아끼는 법 | [읽기](https://moneycodi.com/guide/deposit-tax/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 중도상환수수료 | 3억원 5년 만기, 1년 뒤 상환 시 288만원 | [읽기](https://moneycodi.com/guide/prepayment-fee/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 청약 가점 | 무주택 7년·부양가족 2명·통장 9년 = 42점 | [읽기](https://moneycodi.com/guide/apt-score/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 전세대출 한도 | 보증금 3억, 신혼부부형이면 2.4억·월 이자 64만원 | [읽기](https://moneycodi.com/guide/jeonse-loan/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 연봉 실수령액 | 연봉 5,000만원 → 월 3,556,060원 | [읽기](https://moneycodi.com/guide/salary-tax/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 취득세 | 5억 1주택 5,500,000원, 생애최초 200만원 감면 | [읽기](https://moneycodi.com/guide/acq-tax/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 전월세 전환율 | 2억 차액·월세 50만원 = 3.0% | [읽기](https://moneycodi.com/guide/jeonse-rent/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 대출 상환방식 | 3억·4.5%·10년, 원금균등이 504만원 적게 | [읽기](https://moneycodi.com/guide/loan-repay/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 공모주 청약 | 균등배정·증거금 50%·환불 D+2 | [읽기](https://moneycodi.com/guide/ipo-guide/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 알뜰폰 24개월 실부담 | 월 3,300원 요금제도 24개월엔 514,800원 | [읽기](https://moneycodi.com/guide/mvno-guide/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 금융소득종합과세 | 연 2,000만원 초과분 합산, 3.0%면 원금 6억 6,666만원부터 | [읽기](https://moneycodi.com/guide/financial-income-tax/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| ISA vs 예금 | 1억·3.5%·3년이면 ISA가 390,500원 더 남음 | [읽기](https://moneycodi.com/guide/isa-vs-deposit/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 전세보증금 안전 확인 | HUG 보증은 주택가격 90%·선순위 60% | [읽기](https://moneycodi.com/guide/jeonse-safety/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 연말정산 미리보기 | 총급여 5,000만·신용 900만+체크 700만 → 공제 2,400,000원 | [읽기](https://moneycodi.com/guide/yearend-tax/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 생애최초 주택 구입 | 취득세 12억 이하 200만원 감면, 3억·4.5%·30년 월 1,520,056원 | [읽기](https://moneycodi.com/guide/first-home-loan/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 비상금 파킹통장 vs CMA vs 예금 | 1,000만원 3개월이면 14,805원 차이 | [읽기](https://moneycodi.com/guide/emergency-fund/?utm_source=github&utm_medium=referral&utm_campaign=20261206_guide-25&utm_content=inline_link) |
| 예금자보호 1억원·분산 예치 | 1억원·연 3.7%면 원금 96,430,000원이 한도 | [읽기](https://moneycodi.com/guide/deposit-protect/?utm_source=github&utm_medium=referral&utm_campaign=20261206_guide-25&utm_content=inline_link) |
| 신용점수와 대출 금리 | 3,000만원 1년이면 97만원 차이 | [읽기](https://moneycodi.com/guide/credit-score/?utm_source=github&utm_medium=referral&utm_campaign=20261206_guide-25&utm_content=inline_link) |
| DSR 40%·스트레스 DSR 한도 | 연봉 5,000만 수도권 2억 3,836만·지방 3억 182만 | [읽기](https://moneycodi.com/guide/loan-dsr/?utm_source=github&utm_medium=referral&utm_campaign=20261206_guide-25&utm_content=inline_link) |
| 신혼부부·생애최초·다자녀 특별공급 | 3인 이하 맞벌이 120%면 월 9,040,516원 | [읽기](https://moneycodi.com/guide/special-supply/?utm_source=github&utm_medium=referral&utm_campaign=20261206_guide-25&utm_content=inline_link) |
| 주택연금 | 70세·5억원이면 월 1,539,000원 | [읽기](https://moneycodi.com/guide/housing-pension/?utm_source=github&utm_medium=referral&utm_campaign=20261206_guide-25&utm_content=inline_link) |
| 1세대 1주택 양도세 비과세 | 양도 15억·차익 5억이면 과세는 1억원 | [읽기](https://moneycodi.com/guide/apt-tax-save/?utm_source=github&utm_medium=referral&utm_campaign=20261206_guide-25&utm_content=inline_link) |
| 카드 소득공제 황금 비율 | 총급여 5,000만·2,000만 사용이면 공제 2,250,000원 | [읽기](https://moneycodi.com/guide/card-deduction/?utm_source=github&utm_medium=referral&utm_campaign=20261206_guide-25&utm_content=inline_link) |
| 성과급·상여금 실수령액 | 성과급 500만원이면 실수령 3,769,554원 증가 | [읽기](https://moneycodi.com/guide/salary-bonus/?utm_source=github&utm_medium=referral&utm_campaign=20261206_guide-25&utm_content=inline_link) |
| 알뜰폰 로밍·eSIM·듀얼심 | 5일 여행 55,000원 · 종량 281,500원 | [읽기](https://moneycodi.com/guide/mvno-roaming/?utm_source=github&utm_medium=referral&utm_campaign=20261206_guide-25&utm_content=inline_link) |

전체 목록: [moneycodi.com/guide](https://moneycodi.com/guide/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link)

---

## 5. 만든 방식 (서버비 0원)

| 구성 | 선택 | 이유 |
|---|---|---|
| 호스팅 | Cloudflare Pages (정적) | 페이지가 빌드 시점에 HTML로 생성되어 요청마다 서버 연산이 없습니다 |
| 데이터 API | Cloudflare Functions (서버리스) | 금감원·청약홈 키를 브라우저에 노출하지 않고 서버에서만 호출 |
| 빌드 | Python 빌드 스크립트 | 계산기 프리셋·가이드·사이트맵·OG 카드·내부링크를 한 번에 생성 |
| 검색 | `sitemap.xml` + IndexNow | 페이지 갱신을 네이버·Bing에 즉시 알립니다 |
| 설치 | 카테고리별 PWA 매니페스트 | 필요한 카테고리만 골라 홈 화면에 설치 |
| 측정 | GA4 | 채널·설치 퍼널을 UTM으로 연결 |

설계상 지킨 것 두 가지:

1. **금리 원본 데이터는 저장하지 않습니다.** 금융감독원 공시 데이터는 이용 조건상 서버에 쌓아 두지 않고, 화면을 열 때마다 조회해 그립니다(기준 시각만 표시). 그래서 "어제 금리" 같은 과거 시세 표는 만들지 않았습니다.
2. **계산 조건은 브라우저에만 남깁니다.** 서버에 보내지 않고 `localStorage`에 두었다가, 다음에 열면 "지난번 계산 이어보기"로 보여 줍니다.

---

## 6. 데이터 출처와 갱신

| 데이터 | 출처 | 갱신 |
|---|---|---|
| 예적금·대출 금리 | 금융감독원 금융상품통합비교공시 | 조회 시점 |
| 알뜰폰 요금제 | 14개 사업자 공개 요금 페이지 | 매일 07시대 자동 수집 |
| 아파트 청약 | 한국부동산원 청약홈 | 조회 시점 |
| 공모주 일정 | 공개 공시 자료 | 조회 시점 |
| 코인 시세·김프 | 업비트 KRW, 코인게코(달러) | 60초 |
| 금융 뉴스 | 공개 보도자료 | 평일 아침 |

---

## 7. 앱처럼 설치하기

- **Android·데스크톱 Chrome**: 주소창 오른쪽 설치 아이콘 또는 하단 설치 배너 → "설치"
- **iPhone Safari**: 공유 → "홈 화면에 추가"
- 카테고리별로 따로 설치할 수 있습니다: 예적금 · 시세 · 계산기 · 알뜰폰 · 청약 · 공모주 · 뉴스

---

## 8. 이런 분께

- 예금 만기 전에 "지금 갈아타면 얼마 남나"를 계산하려는 분
- 알뜰폰 광고의 "월 3,300원"이 6개월 뒤 얼마가 되는지 확인하려는 분
- 청약 가점이 몇 점인지, 통장 기간이 어디서 갈리는지 궁금한 분
- 전세에서 월세로, 월세에서 전세로 옮길 때 손익을 따져 보려는 분
- 연봉 협상 전에 실수령액을 알아 두려는 분

---

## 9. 한계 (먼저 밝힙니다)

- 참고용 정보이며 **투자 권유나 금융상품의 판매·중개가 아닙니다.**
- 금리·공모가·청약 일정은 **조회 시점** 값이고 이후 바뀔 수 있습니다. 계약 전 금융사 공시와 공고문을 확인하세요.
- 알뜰폰은 사업자 공개 페이지 기준이라 카드·결합 할인 등 개인 조건은 반영되지 않습니다.
- 세율·보험료율은 연도 기준을 표기하며, 법령 개정 시 달라집니다.

---

## 10. 자주 묻는 질문

**Q. 가장 싼 알뜰폰 요금제는 얼마인가요?**
2026년 12월 6일 수집 기준 1,821개 중 24개월 월평균 최저는 1,490원(24개월 총액 35,760원)입니다. 월 5,000원 이하 52개만 보면 최저 10원·중간값 2,979원입니다.

**Q. 데이터 무제한은 얼마부터 있나요?**
QoS 1~10Mbps 무제한 18개 중 24개월 월평균 최저는 20,909원입니다. 속도(1·3·5·10Mbps)와 할인 종료 후 요금을 함께 보세요.

**Q. 금리 표를 어제 기준으로 볼 수 있나요?**
아니요. 금감원 공시 데이터는 저장 조건이 있어 화면을 열 때마다 새로 불러오고, 기준 시각만 표시합니다.

**Q. 회원가입이 필요한가요?**
전부 회원가입 없이 열립니다. 계산 조건은 브라우저에만 저장됩니다.

---

## 라이선스·인용

이 저장소의 글은 출처(`moneycodi.com`)를 밝히면 인용·링크할 수 있습니다. 서비스 코드는 공개하지 않습니다.

문의: 사이트 하단 **서비스 소개** 페이지의 문의처.
