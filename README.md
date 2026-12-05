# 머니코디 — 한국 금융 계산기·비교 도구 모음

> 예적금 금리, 알뜰폰 요금제, 아파트 청약, 공모주, 전세대출·취득세·연봉 실수령액을 **한 사이트에서 숫자로 비교**하는 무료 웹앱입니다.
> 서버비 0원으로 돌아가고, 설치하면 앱처럼 열립니다. → **[moneycodi.com](https://moneycodi.com/?utm_source=github&utm_medium=referral&utm_campaign=home&utm_content=inline_link)**

[![사이트](https://img.shields.io/badge/moneycodi.com-무료·회원가입%20없음-2f6f4e)](https://moneycodi.com/?utm_source=github&utm_medium=referral&utm_campaign=home&utm_content=inline_link)
![페이지](https://img.shields.io/badge/공개%20페이지-141개-lightgrey)
![가이드](https://img.shields.io/badge/심층%20가이드-15편-lightgrey)
![계산기](https://img.shields.io/badge/계산기-12종-lightgrey)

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
| 알뜰폰 | 14개 사업자 공개 요금제 1,822건을 매일 07시대에 수집해, **24개월 실부담**이 낮은 순으로 | [알뜰폰 비교](https://moneycodi.com/mvno/?utm_source=github&utm_medium=referral&utm_campaign=mvno&utm_content=inline_link) |
| 아파트 청약 | 청약홈 공고 기준 분양 일정·자격·가점 | [청약 일정](https://moneycodi.com/apt/?utm_source=github&utm_medium=referral&utm_campaign=apt&utm_content=inline_link) |
| 공모주 | 이번 주 청약 일정·희망 공모가·주관사 | [공모주](https://moneycodi.com/ipo/?utm_source=github&utm_medium=referral&utm_campaign=ipo&utm_content=inline_link) |
| 코인·시세 | 비트코인·이더리움 김치프리미엄, 환율, 코스피·나스닥 | [투자·시세](https://moneycodi.com/coin/?utm_source=github&utm_medium=referral&utm_campaign=coin&utm_content=inline_link) |
| 금융 뉴스 | 평일 아침 3줄 브리핑 + RSS | [뉴스](https://moneycodi.com/news/?utm_source=github&utm_medium=referral&utm_campaign=news&utm_content=inline_link) |

---

## 2. 계산기 12종 (금액·기간 프리셋 포함)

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

## 3. 심층 가이드 15편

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
| 알뜰폰 24개월 실부담 | 월 3,300원 요금제도 24개월엔 490,600원 | [읽기](https://moneycodi.com/guide/mvno-guide/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 금융소득종합과세 | 연 2,000만원 초과분 합산, 3.0%면 원금 6억 6,666만원부터 | [읽기](https://moneycodi.com/guide/financial-income-tax/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| ISA vs 예금 | 1억·3.5%·3년이면 ISA가 390,500원 더 남음 | [읽기](https://moneycodi.com/guide/isa-vs-deposit/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 전세보증금 안전 확인 | HUG 보증은 주택가격 90%·선순위 60% | [읽기](https://moneycodi.com/guide/jeonse-safety/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 연말정산 미리보기 | 총급여 5,000만·신용 900만+체크 700만 → 공제 2,400,000원 | [읽기](https://moneycodi.com/guide/yearend-tax/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |
| 생애최초 주택 구입 | 취득세 12억 이하 200만원 감면, 3억·4.5%·30년 월 1,520,056원 | [읽기](https://moneycodi.com/guide/first-home-loan/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link) |

전체 목록: [moneycodi.com/guide](https://moneycodi.com/guide/?utm_source=github&utm_medium=referral&utm_campaign=20261205_open-guide&utm_content=inline_link)

---

## 4. 만든 방식 (서버비 0원)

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

## 5. 데이터 출처와 갱신

| 데이터 | 출처 | 갱신 |
|---|---|---|
| 예적금·대출 금리 | 금융감독원 금융상품통합비교공시 | 조회 시점 |
| 알뜰폰 요금제 | 14개 사업자 공개 요금 페이지 | 매일 07시대 자동 수집 |
| 아파트 청약 | 한국부동산원 청약홈 | 조회 시점 |
| 공모주 일정 | 공개 공시 자료 | 조회 시점 |
| 코인 시세·김프 | 업비트 KRW, 코인게코(달러) | 60초 |
| 금융 뉴스 | 공개 보도자료 | 평일 아침 |

---

## 6. 앱처럼 설치하기

- **Android·데스크톱 Chrome**: 주소창 오른쪽 설치 아이콘 또는 하단 설치 배너 → "설치"
- **iPhone Safari**: 공유 → "홈 화면에 추가"
- 카테고리별로 따로 설치할 수 있습니다: 예적금 · 시세 · 계산기 · 알뜰폰 · 청약 · 공모주 · 뉴스

---

## 7. 이런 분께

- 예금 만기 전에 "지금 갈아타면 얼마 남나"를 계산하려는 분
- 알뜰폰 광고의 "월 3,300원"이 6개월 뒤 얼마가 되는지 확인하려는 분
- 청약 가점이 몇 점인지, 통장 기간이 어디서 갈리는지 궁금한 분
- 전세에서 월세로, 월세에서 전세로 옮길 때 손익을 따져 보려는 분
- 연봉 협상 전에 실수령액을 알아 두려는 분

---

## 8. 한계 (먼저 밝힙니다)

- 참고용 정보이며 **투자 권유나 금융상품의 판매·중개가 아닙니다.**
- 금리·공모가·청약 일정은 **조회 시점** 값이고 이후 바뀔 수 있습니다. 계약 전 금융사 공시와 공고문을 확인하세요.
- 알뜰폰은 사업자 공개 페이지 기준이라 카드·결합 할인 등 개인 조건은 반영되지 않습니다.
- 세율·보험료율은 연도 기준을 표기하며, 법령 개정 시 달라집니다.

---

## 라이선스·인용

이 저장소의 글은 출처(`moneycodi.com`)를 밝히면 인용·링크할 수 있습니다. 서비스 코드는 공개하지 않습니다.

문의: 사이트 하단 **서비스 소개** 페이지의 문의처.
