# 코인 데일리 스냅샷

- 수집 시각: 2026-11-30 17:52 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 중립** → BTC 목표 비중 **60%** (전일 판정: 중립)
- 오늘 총점 1.9 / 3일 평균 3.1 / 오늘 구간 '중립'
- 판정 가능 지표 14/17개 (82%)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | -62.5 |
| 파생·심리 | 30% | 25.0 |
| 밸류에이션 | 25% | 75.0 |
| 매크로 | 15% | -37.5 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +1 | +1 | MVRV Z 0.26 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.845 |
| 수급 | 현물 ETF 순유입 | -2 | -2 | 8거래일 연속 순유출 |
| 수급 | 거래소 순유입(7일) | -2 | -2 | 7일 순유입 분포 99백분위 |
| 수급 | 거래소 보유량(30일) | -1 | -1 | 30일 +1.73% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | +0 | +0 | 7일 +1.8% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +1 | +1 | 3회 평균 0.0052% |
| 파생·심리 | RSI(14) | +2 | +2 | RSI 28.9 |
| 파생·심리 | 롱/숏 비율 | -1 | -2 | 롱/숏 분포 73백분위 |
| 파생·심리 | 미결제약정(OI) | +0 | +0 | OI 7일 -0.2%, 가격 -2.0% |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | -1 | -1 | 50일선 아래 |
| 매크로 | DXY | -1 | -1 | 104.19, 20일 +2.3% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 159.67 |
| 매크로 | CPI·PCE | -1 | -1 | 둔화−재가속 합계 -4 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 24129.5 | 23585.801 | pt | 2026-11-27 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | 1.05 | 1.05 | % | 2026-11-27 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 25932.91 | 25932.91 | pt | 2026-11-27 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 104.186 | 104.01 | pt | 2026-11-30 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 2.26 | 1.93 | % | 2026-11-30 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 159.668 | 159.281 | 엔 | 2026-11-30 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 0.46 | 0.37 | % | 2026-11-30 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 4.08 | 4.02 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-11-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.87 | 2.79 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-11-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.84 | 3.67 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.26 | 3.14 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | -4 | -4 |  | 2026-11-30 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 8.481 | 8.499 | % | 2026-11-30 08:43 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 2.0417 | 2.0362 | 조$ | 2026-11-30 08:43 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | -389.0 | -453.1 | 백만$ | 2026-11-27 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 8거래일 연속 순유출 / 집계 기준일 2026-11-27 |
| B.자금흐름 | IBIT(블랙록) 순유입 | -327.2 | -329.7 | 백만$ | 2026-11-27 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | -2312.6 | -2312.6 | 백만$ | 2026-11-27 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | -8 | -8 | 일 | 2026-11-27 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 59938.8 | 59315.85 | USD | 2026-11-29 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 28.95 | 25.91 |  | 2026-11-29 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | -2.0 | -1.28 | % | 2026-11-29 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.84 | 2.82 | 십억$ | 2026-11-29 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | -0.17 | -0.24 | % | 2026-11-29 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 2.97 | 3.11 | 배 | 2026-11-29 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 73.3 | 90.0 | 백분위 | 2026-11-29 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | 0.0057 | 0.0051 | % | 2026-11-30 08:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | 0.0052 | 0.0044 | % | 2026-11-30 08:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 53.88 | 55.07 |  | 2026-11-30 08:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-25DEC26-54000-C |
| D.온체인 | MVRV Z-Score | 0.2643 | 0.2638 |  | 2026-11-23 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.8446 | 0.8436 |  | 2026-11-23 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 70655.0 | 70333.0 | $ | 2026-11-23 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 59675.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 8580.4 | 20670.6 | BTC | 2026-11-29 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 9925.7 | 16895.4 | BTC | 2026-11-29 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | 10023.4 | 12293.1 | BTC | 2026-11-29 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 98.9 | 100.0 | 백분위 | 2026-11-29 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | -1345.3 | 3775.2 | BTC | 2026-11-29 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | 1.73 | 1.99 | % | 2026-11-29 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2712043.0 | 2713341.0 | BTC | 2026-11-29 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (11-29 18:00 ~ 11-30 17:52 KST)

피드 상태: CoinDesk: 6건 / The Block: 2건 / Cointelegraph: 7건 / 블록미디어: 10건

- [블록미디어] “AI가 ‘P=NP’ 난제 해결” 주장에 비트코인 하락 이유는?…”근거 없다” 반박도 나와 (11-30 17:30) — https://www.blockmedia.co.kr/archives/1172065?utm_source=general&utm_medium=rss
- [블록미디어] “AI 슈퍼사이클 아직 안 끝났다”…JP모건, 내년 S&P500 8200 전망 (11-30 17:00) — https://www.blockmedia.co.kr/archives/1172131?utm_source=general&utm_medium=rss
- [블록미디어] 모건스탠리 “내년 말 코스피 7000… 강세장 땐 9000” (11-30 16:51) — https://www.blockmedia.co.kr/archives/1172112?utm_source=general&utm_medium=rss
- [블록미디어] 피난처인 줄 알았는데…비트코인·금, 올해 주요 자산 수익률 나란히 ‘꼴찌’ (11-30 16:15) — https://www.blockmedia.co.kr/archives/1172127?utm_source=general&utm_medium=rss
- [블록미디어] [마감시황] 코스피 6% 급등해 5220선 회복… 삼성전자 7%·SK하이닉스 11% 올라 (11-30 15:54) — https://www.blockmedia.co.kr/archives/1172124?utm_source=general&utm_medium=rss
- [블록미디어] 캐시 우드 “비트코인, AI 해킹에도 더 강해질 것…폐쇄형 은행 시스템보다 유리” (11-30 15:30) — https://www.blockmedia.co.kr/archives/1172091?utm_source=general&utm_medium=rss
- [Cointelegraph] Here’s what happened in crypto today (11-30 15:00) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 비트코인·이더리움 ETF서 하루 4.5억달러 이탈…XRP는 ‘나홀로 순유입’ (11-30 15:00) — https://www.blockmedia.co.kr/archives/1172076?utm_source=general&utm_medium=rss
- [블록미디어] 머스크의 3조4000억달러 ‘빅딜’ 임박…스페이스X·테슬라 연내 합병 가능성 (11-30 14:30) — https://www.blockmedia.co.kr/archives/1172071?utm_source=general&utm_medium=rss
- [블록미디어] 포브스 ‘더티 30’에 권도형·FTX 창업자… 유망주에서 범죄자로 (11-30 14:21) — https://www.blockmedia.co.kr/archives/1172066?utm_source=general&utm_medium=rss
- [CoinDesk] Ripple's lending system wins enough votes to bring interest payments to XRP Ledger (11-30 14:13) — https://www.coindesk.com/tech/2026/11/30/ripple-s-lending-system-wins-enough-votes-to-bring-interest-payments-to-xrp-ledger
- [Cointelegraph] Buda says hacker accessed 190K customers’ data by guessing a password (11-30 13:44) — https://cointelegraph.com/news/buda-says-hacker-accessed-190k-customers-data-by-guessing-password?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 엔비디아 PER 10배도 안 되는데…월가는 왜 저가 매수를 경계하나 (11-30 13:33) — https://www.blockmedia.co.kr/archives/1172049?utm_source=general&utm_medium=rss
- [CoinDesk] Bitcoin climbs back above $60,000 as AI rebound lifts Asian stocks (11-30 13:15) — https://www.coindesk.com/markets/2026/11/30/bitcoin-climbs-back-above-usd60-000-as-ai-rebound-lifts-asian-stocks
- [Cointelegraph] SpaceX, Tesla merger could come as early as year-end: WSJ (11-30 12:00) — https://cointelegraph.com/news/spacex-tesla-merger-could-come-as-early-as-year-end-wsj?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Anthropic lattice breakthrough report, K-shaped crypto recovery: Hodler’s Digest (11-30 08:10) — https://cointelegraph.com/magazine/anthropic-lattice-breakthrough-report-but-many-rumors-wrong-hodlers-digest?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [CoinDesk] Russia's crypto pivot shows sanctions work as evasion networks evolve, Latvia FIU says (11-30 07:37) — https://www.coindesk.com/policy/2026/11/28/russia-s-crypto-pivot-shows-sanctions-work-as-evasion-networks-evolve-latvia-fiu-says
- [CoinDesk] Prediction market court moves will take some time: State of Crypto (11-30 07:22) — https://www.coindesk.com/policy/2026/11/29/prediction-market-court-moves-will-take-some-time-state-of-crypto
- [The Block] CZ-backed YZi Labs sent more capital to robotics startups than crypto firms over the last two years (11-30 06:21) — https://www.theblock.co/news/deals/2026-11-29-cz-backed-yzi-labs-sent-more-capital-to-robotics-startups-than-crypto-firms-over-the-last-two-years-447626
- [The Block] Leading cryptography researchers launch group for disclosing cryptographic breaks (11-30 04:53) — https://www.theblock.co/news/ecosystems/2026-11-29-leading-cryptography-researchers-launch-group-for-disclosing-cryptographic-breaks-447622
- [CoinDesk] Top cryptographers form review group as rumors swirl over AI breakthroughs in encryption (11-30 03:27) — https://www.coindesk.com/tech/2026/11/29/top-cryptographers-form-review-group-as-rumors-swirl-over-ai-breakthroughs-in-encryption
- [Cointelegraph] Crypto ATM kiosks face potential January deadline in Massachusetts: Report (11-29 22:18) — https://cointelegraph.com/news/crypto-atm-kiosks-face-potential-january-deadline-in-massachusetts?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [CoinDesk] Binance founder CZ blasts ‘outrageously false’ Netflix FTX show ‘The Altruists’ (11-29 21:43) — https://www.coindesk.com/business/2026/11/29/former-binance-boss-cz-blasts-outrageously-false-netflix-ftx-show-the-altruists
- [Cointelegraph] AI agents can already move money — who is accountable when they get it wrong? (11-29 20:30) — https://cointelegraph.com/opinion/ai-agents-can-already-move-money-who-is-accountable-when-they-get-it-wrong?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Pots Money IBS exploit drains $5.71M in USDT on BNB Chain (11-29 19:38) — https://cointelegraph.com/news/pots-money-ibs-exploit-drains-571m-in-usdt-on-bnb-chain?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound

## 전문가 코멘트 (최근 7일, RSS)

- [Sean Farrell (구글 알리미)] (피드 URL 미설정) () 

## 수동 확인 목록 (자동 수집 불가 항목, 항상 같은 페이지)

| 항목 | 확인 링크 |
|---|---|
| 채굴자→거래소 유입 (CryptoQuant) | https://cryptoquant.com/asset/btc/chart/miner-flows |
| 원조 고래비율 (CryptoQuant, 근사치 대조용) | https://cryptoquant.com/asset/btc/chart/flow-indicator/exchange-whale-ratio |
| 고래 대량 이동 (Whale Alert) | https://whale-alert.io/ |
| Glassnode / Sean Farrell X 목록 | (본인 X 목록 URL 입력) |

## 실패·검증필요 로그

- 옵션 25델타 스큐 (Deribit): 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-25DEC26-54000-C
- 고래비율(근사) (Arkham + Coin Metrics): Arkham 키 없음