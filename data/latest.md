# 코인 데일리 스냅샷

- 수집 시각: 2026-12-10 23:45 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 매수** → BTC 목표 비중 **80%** (전일 판정: 매수)
- 오늘 총점 28.1 / 3일 평균 20.6 / 오늘 구간 '매수'
- 판정 가능 지표 14/17개 (82%)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | -25.0 |
| 파생·심리 | 30% | 75.0 |
| 밸류에이션 | 25% | 75.0 |
| 매크로 | 15% | -37.5 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +1 | +1 | MVRV Z 0.02 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.762 |
| 수급 | 현물 ETF 순유입 | +2 | -1 | 3거래일 연속 순유입 |
| 수급 | 거래소 순유입(7일) | -2 | -2 | 7일 순유입 분포 91백분위 |
| 수급 | 거래소 보유량(30일) | -1 | -1 | 30일 +1.77% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | -1 | -1 | 7일 +15.1% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +2 | +1 | 3회 평균 -0.0023% |
| 파생·심리 | RSI(14) | +1 | +2 | RSI 34.7 |
| 파생·심리 | 롱/숏 비율 | +2 | +2 | 롱/숏 분포 7백분위 |
| 파생·심리 | 미결제약정(OI) | +1 | +1 | OI 7일 -23.8%, 가격 -14.3% (레버리지 정리) |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | -1 | -1 | 50일선 아래 |
| 매크로 | DXY | -1 | -1 | 105.26, 20일 +2.3% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 161.59 |
| 매크로 | CPI·PCE | -1 | -1 | 둔화−재가속 합계 -2 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 24136.252 | 24063.381 | pt | 2026-12-10 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | -2.57 | -3.12 | % | 2026-12-10 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 25466.27 | 25575.45 | pt | 2026-12-10 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 105.256 | 104.65 | pt | 2026-12-10 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 2.28 | 2.48 | % | 2026-12-10 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 161.593 | 160.734 | 엔 | 2026-12-10 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 0.63 | 0.34 | % | 2026-12-10 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 3.73 | 4.08 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.93 | 2.87 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.84 | 3.67 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.26 | 3.14 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | -2 | -4 |  | 2026-12-10 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 9.642 | 9.809 | % | 2026-12-10 14:36 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.7705 | 1.7509 | 조$ | 2026-12-10 14:36 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | 177.1 | 418.1 | 백만$ | 2026-12-09 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 3거래일 연속 순유입 / 집계 기준일 2026-12-09 |
| B.자금흐름 | IBIT(블랙록) 순유입 | 60.9 | 135.9 | 백만$ | 2026-12-09 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | -442.1 | -429.0 | 백만$ | 2026-12-09 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | 3 | 2 | 일 | 2026-12-09 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 50438.99 | 47283.62 | USD | 2026-12-09 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 34.71 | 25.51 |  | 2026-12-09 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | -14.3 | -20.7 | % | 2026-12-09 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.23 | 2.38 | 십억$ | 2026-12-09 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | -23.84 | -23.95 | % | 2026-12-09 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 2.02 | 1.5 | 배 | 2026-12-09 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 6.7 | 3.3 | 백분위 | 2026-12-09 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | 0.0006 | -0.0036 | % | 2026-12-10 08:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | -0.0023 | 0.0002 | % | 2026-12-10 08:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 68.82 | 72.78 |  | 2026-12-10 14:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-1JAN27-46000-C |
| D.온체인 | MVRV Z-Score | 0.0231 | 0.2003 |  | 2026-12-03 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.7624 | 0.8281 |  | 2026-12-03 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 66159.0 | 57194.0 | $ | 2026-12-03 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 50440.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 35943.0 | 43648.4 | BTC | 2026-12-09 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 56446.1 | 40346.7 | BTC | 2026-12-09 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | 13871.4 | 39303.3 | BTC | 2026-12-09 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 91.1 | 94.4 | 백분위 | 2026-12-09 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | -20503.0 | 3301.6 | BTC | 2026-12-09 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | 1.77 | 2.37 | % | 2026-12-09 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2749498.0 | 2769855.0 | BTC | 2026-12-09 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-09 18:00 ~ 12-10 23:45 KST)

피드 상태: CoinDesk: 0건 (피드 응답 없음) / The Block: 20건 / Cointelegraph: 27건 / 블록미디어: 10건

- [블록미디어] 써클 CEO, 52주 신저가 부근서 287만달러 지분 매각⋯사전 계획 물량 (12-10 23:31) — https://www.blockmedia.co.kr/archives/1177567?utm_source=general&utm_medium=rss
- [블록미디어] 미국 물가 예상치 부합에도 긴축 우려 지속⋯비트코인 4.8만달러대(종합) (12-10 23:21) — https://www.blockmedia.co.kr/archives/1177558?utm_source=general&utm_medium=rss
- [The Block] NYSE taps Clear Street as clearing broker for planned tokenized stock platform using Avalanche (12-10 23:00) — https://www.theblock.co/news/markets/2026-12-10-nyse-taps-clear-street-as-clearing-broker-on-upcoming-tokenized-stock-platform-avalanche-453180
- [블록미디어] 미국 11월 CPI 3.7% 상승⋯근원 CPI 2.9%로 예상치 부합(상보) (12-10 22:56) — https://www.blockmedia.co.kr/archives/1177553?utm_source=general&utm_medium=rss
- [블록미디어] [속보] 11월 미국 CPI 전년 대비 3.7% 상승⋯예상치 부합 (12-10 22:39) — https://www.blockmedia.co.kr/archives/1177528?utm_source=general&utm_medium=rss
- [Cointelegraph] Here’s what happened in crypto today (12-10 22:30) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Crypto Regulation Explained (12-10 22:26) — https://www.theblock.co/learn/campus/crypto-regulation-explained-450172
- [Cointelegraph] Ethereum Foundation sets first Kernel funding review for Q2 2027 (12-10 22:20) — https://cointelegraph.com/news/ethereum-foundation-framework-funding-critical-infrastructure?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 비트코인 반등에도 하락 베팅 여전⋯미국 CPI에 쏠린 눈 (12-10 22:13) — https://www.blockmedia.co.kr/archives/1177526?utm_source=general&utm_medium=rss
- [The Block] BitGo launches AI-assisted security service for businesses in and beyond crypto (12-10 22:01) — https://www.theblock.co/news/business/2026-12-10-bitgo-launches-ai-assisted-security-service-for-businesses-in-and-beyond-crypto-453222
- [Cointelegraph] Dolomite’s USD1 pool has less than a cent available for withdrawals (12-10 21:49) — https://cointelegraph.com/news/dolomite-no-bad-debt-usd1-withdrawal-crunch?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Dormant bitcoin whale moves $28 million in BTC for first time in over 15 years (12-10 21:31) — https://www.theblock.co/news/markets/2026-12-10-dormant-bitcoin-whale-moves-28-million-in-btc-for-first-time-in-over-15-years-453214
- [블록미디어] 2009~2010년 채굴된 비트코인 1.98만개 이동시킨 ‘초창기 고래’ 정체는 (12-10 21:30) — https://www.blockmedia.co.kr/archives/1177347?utm_source=general&utm_medium=rss
- [Cointelegraph] US bill targets anonymous access to foreign AI hacking tools (12-10 21:06) — https://cointelegraph.com/news/us-bipartisan-trace-act-targets-anonymous-access-ai-hacking-tools?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin loses $50K as ‘all hawkish’ Fed meeting weighs on stock futures (12-10 20:34) — https://cointelegraph.com/markets/bitcoin-loses-50k-all-hawkish-fed-meeting-stock-futures?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] “과거 급락장과 달라” 비트코인 폭락에도 레버리지 오히려 10% 늘었다⋯ 왜? (12-10 20:30) — https://www.blockmedia.co.kr/archives/1177343?utm_source=general&utm_medium=rss
- [Cointelegraph] Wall Street’s longer trading hours won’t erase crypto’s edge: Analysts (12-10 20:11) — https://cointelegraph.com/news/wall-street-overnight-trading-vs-crypto?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Securitize partners with Finstreet, Hanwha to expand tokenization across Middle East and Asia (12-10 20:02) — https://www.theblock.co/news/business/2026-12-10-securitize-finstreet-hanwha-tokenization-453201
- [The Block] Upbit moves bitcoin holdings to new cold wallets in preemptive security measure against cryptographic threats (12-10 19:51) — https://www.theblock.co/news/business/2026-12-10-upbit-moves-bitcoin-holdings-to-new-wallets-453197
- [블록미디어] “양자컴퓨터 공포, 되레 비트코인 호재 될 수도”⋯비트와이즈의 역발상 (12-10 19:30) — https://www.blockmedia.co.kr/archives/1177297?utm_source=general&utm_medium=rss
- [Cointelegraph] DeepSeek eyes $250B IPO valuation with February filing target: Report (12-10 19:26) — https://cointelegraph.com/news/deepseek-ipo-250-billion-february-filing?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] EU institutions reach digital euro deal, paving way for 2027 pilot (12-10 19:09) — https://www.theblock.co/news/regulation/2026-12-10-eu-digital-euro-deal-453187
- [블록미디어] [종합] 헌정 첫 대법원장 탄핵소추 가결…조희대, 소추 사유 전면 부인 (12-10 19:03) — https://www.blockmedia.co.kr/archives/1177502?utm_source=general&utm_medium=rss
- [블록미디어] 프랑스, 개인 지갑도 규제한다⋯디지털자산 5만유로 초과 시 신고 의무화 추진 (12-10 19:00) — https://www.blockmedia.co.kr/archives/1177463?utm_source=general&utm_medium=rss
- [Cointelegraph] EU Council and Parliament reach agreement on digital euro rules (12-10 18:54) — https://cointelegraph.com/news/eu-council-parliament-reach-deal-digital-euro-rules?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Hong Kong passes crypto tax break bill for private funds and family offices (12-10 18:37) — https://www.theblock.co/news/regulation/2026-12-10-hong-kong-crypto-tax-break-bill-453183
- [The Block] CryptoQuant says Bitcoin’s quantum upgrade could take all of 2027 or longer, 83 crypto firms join forces on post-quantum security, and more (12-10 14:20) — https://www.theblock.co/newsletters/the-daily/2026-12-10-cryptoquant-bitcoin-quantum-upgrade-2027-or-longer-83-crypto-firms-post-quantum-security-more-news-453114
- [The Block] SEC’s Trading and Markets Division to prioritize framework for self-custodial wallets (12-10 12:17) — https://www.theblock.co/news/regulation/2026-12-09-sec-framework-for-self-custodial-wallets-453156
- [Cointelegraph] Hong Kong passes crypto tax break, courting funds and family offices (12-10 12:03) — https://cointelegraph.com/news/hong-kong-passes-crypto-tax-break-courting-funds-and-family-offices?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Anthropic’s elliptic curve attack could cost ‘hundreds of millions to billions’ (12-10 10:03) — https://cointelegraph.com/news/anthropics-elliptic-curve-attack-could-cost-hundreds-of-millions-to-billions?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Broadridge pilots stock tokenization for employee shareholders (12-10 08:10) — https://cointelegraph.com/news/broadridge-pilots-stock-tokenization-employee-shareholders?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Fed’s Warsh holds hawkish line as inflation outlook shows signs of relief (12-10 07:23) — https://cointelegraph.com/news/feds-warsh-signals-changes-to-interest-rate-forecasts-in-2027?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Sen. Lummis pushes crypto ETF protections amid warnings over future quantum threats (12-10 07:20) — https://www.theblock.co/news/regulation/2026-12-09-se-lummis-pushes-crypto-etf-protections-warnings-future-quantum-threats-453120
- [Cointelegraph] Cypherpunk moves to shore up share price with reverse stock split (12-10 06:19) — https://cointelegraph.com/news/cypherpunk-shore-up-share-price-reverse-stock-split-nasdaq?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Lummis says US regulators could use stalled CLARITY Act as regulatory blueprint (12-10 05:54) — https://cointelegraph.com/news/lummis-us-sec-cftc-stalled-clarity-act-regulatory-blueprint?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Bitcoin, ether walk back gains as Fed raises rates despite Trump demands for cuts (12-10 05:23) — https://www.theblock.co/news/markets/2026-12-09-bitcoin-ether-walk-back-gains-fed-raises-rates-despite-trump-demands-cuts-452807
- [The Block] CryptoQuant says bitcoin’s price outlook depends on progress toward quantum resistance (12-10 04:41) — https://www.theblock.co/news/markets/2026-12-09-cryptoquant-bitcoin-price-outlook-depends-progress-toward-quantum-resistance-452685
- [The Block] Coinbase, Ripple and 81 other crypto firms commit to post-quantum security in joint letter (12-10 04:27) — https://www.theblock.co/news/regulation/2026-12-09-coinbase-ripple-81-crypto-firms-commit-post-quantum-security-joint-letter-452800
- [Cointelegraph] Fed raises rates by 25 basis points, projects further hikes in 2027 (12-10 04:05) — https://cointelegraph.com/news/fed-raises-interest-rates-25-basis-points-crypto-investors-eye-2027-outlook?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Lagarde calls digital euro ‘much better’ than stablecoins as EU talks advance (12-10 03:50) — https://cointelegraph.com/news/lagarde-digital-euro-much-better-stablecoins-eu-cbdc?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] SEC staff gives Fiat Chain Foundation no-action relief for ‘use it or lose it’ token (12-10 03:43) — https://www.theblock.co/news/regulation/2026-12-09-sec-staff-gives-fiat-chain-foundation-no-action-relief-for-use-it-or-lose-it-token-452681
- [Cointelegraph] Prediction markets, digital dollar face new curbs in Senate defense bill (12-10 03:21) — https://cointelegraph.com/news/prediction-markets-digital-dollar-cbdc-curbs-senate-defense-bill?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Binance patches security flaw that let outsiders see users’ trades and positions in real time (12-10 02:53) — https://www.theblock.co/news/ecosystems/2026-12-09-binance-patches-security-flaw-let-outsiders-see-users-trades-positions-real-time-452665
- [The Block] OCC’s Gould says agency is ‘restoring’ credibility as Democratic oversight looms (12-10 02:46) — https://www.theblock.co/news/regulation/2026-12-09-occs-gould-says-agency-is-restoring-credibility-as-democratic-oversight-looms-452669
- [Cointelegraph] Wall Street already has the customers crypto wants (12-10 02:21) — https://cointelegraph.com/news/wall-street-already-has-the-customers-crypto-wants?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Crypto’s Quantum Selloff (12-10 02:01) — https://www.theblock.co/newsletters/data-and-insights/2026-12-09-cryptos-quantum-selloff-452615
- [The Block] Coinbase now offers stock rewards on credit card purchases, expanding beyond bitcoin (12-10 02:00) — https://www.theblock.co/news/business/2026-12-09-coinbase-stock-rewards-one-credit-card-bitcoin-452656
- [The Block] Starknet open-sources post-quantum Layer 1 code with plans for early 2027 launch (12-10 01:42) — https://www.theblock.co/news/ecosystems/2026-12-09-starknet-open-sources-post-quantum-layer-1-code-plans-early-2027-launch-452637
- [Cointelegraph] Bitcoin reclaims $50K as markets await Fed rate decision (12-10 01:27) — https://cointelegraph.com/markets/bitcoin-passes-50k-btc-price-gains-near-8-fed-rates-decision?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Polymarket says secured funds and pledges top fundraising target (12-09 23:41) — https://cointelegraph.com/news/polymarket-raise-delay-concerns-mount-report?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Google researchers’ Bitcoin quantum attack scenario needs up to 37 machines (12-09 23:16) — https://cointelegraph.com/news/google-researchers-bitcoin-attack-needs-up-to-37-hypothetical-machines?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin’s race to PQAI: Can Bitcoiners agree on an upgrade in time? (12-09 22:30) — https://cointelegraph.com/magazine/bitcoins-race-to-pqai-will-it-upgrade-in-time?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Ethereum Foundation, Bitmine back decentralization policy group as regulators debate DeFi (12-09 22:30) — https://cointelegraph.com/news/ethereum-foundation-bitmine-back-decentralization-research-center-2027?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] AI anxiety and housing costs push young US adults toward speculation (12-09 21:59) — https://cointelegraph.com/news/ai-anxiety-prediction-markets-fueling-speculation-economy-delphi?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin’s realized price fell for a month before crash to $40.8K (12-09 20:05) — https://cointelegraph.com/markets/bitcoins-realized-price-fell-month-before-crash?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Hyperliquid weekly fees hit record $39M as HYPE price falls (12-09 19:51) — https://cointelegraph.com/news/hyperliquid-fees-record-hype-price-decline?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Cboe taps Ondo to explore US trading venue for tokenized stocks (12-09 19:01) — https://cointelegraph.com/news/cboe-ondo-mou-explore-us-tokenized-securities-venue?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound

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

- 옵션 25델타 스큐 (Deribit): 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-1JAN27-46000-C
- 고래비율(근사) (Arkham + Coin Metrics): Arkham 키 없음