# 코인 데일리 스냅샷

- 수집 시각: 2026-12-31 16:05 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 매수** → BTC 목표 비중 **80%** (전일 판정: 매수)
- 오늘 총점 41.2 / 3일 평균 44.2 / 오늘 구간 '매수'
- 판정 가능 지표 14/17개 (82%)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | 50.0 |
| 파생·심리 | 30% | 37.5 |
| 밸류에이션 | 25% | 75.0 |
| 매크로 | 15% | -25.0 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +2 | +2 | MVRV Z -0.01 |
| 밸류에이션 | 가격÷STH-RP | +1 | +2 | 가격÷STH-RP 0.861 |
| 수급 | 현물 ETF 순유입 | +1 | +2 | 5일 합 +359백만$ |
| 수급 | 거래소 순유입(7일) | +1 | +1 | 7일 순유입 분포 24백분위 |
| 수급 | 거래소 보유량(30일) | +1 | +1 | 30일 -11.13% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | +1 | +0 | 7일 -4.7% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +1 | +1 | 3회 평균 0.0038% |
| 파생·심리 | RSI(14) | +0 | +0 | RSI 50.3 |
| 파생·심리 | 롱/숏 비율 | +2 | +0 | 롱/숏 분포 10백분위 |
| 파생·심리 | 미결제약정(OI) | +0 | +0 | OI 7일 +3.5%, 가격 +6.3% |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | -1 | +1 | 50일선 아래 |
| 매크로 | DXY | -1 | -1 | 107.05, 20일 +2.1% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 162.44 |
| 매크로 | CPI·PCE | +0 | +0 | 둔화−재가속 합계 +0 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 24729.82 | 24936.33 | pt | 2026-12-30 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | -0.07 | -0.32 | % | 2026-12-30 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 24766.86 | 24800.88 | pt | 2026-12-30 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 107.053 | 107.0 | pt | 2026-12-31 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 2.11 | 1.99 | % | 2026-12-31 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 162.439 | 162.736 | 엔 | 2026-12-31 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 0.51 | 0.48 | % | 2026-12-31 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 3.73 | 4.08 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.93 | 2.87 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.75 | 3.9 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-12-23 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.41 | 3.32 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-12-23 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | 0 | 0 |  | 2026-12-31 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 9.067 | 9.382 | % | 2026-12-31 07:02 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.8611 | 1.8022 | 조$ | 2026-12-31 07:02 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | -12.6 | 147.9 | 백만$ | 2026-12-29 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 1거래일 연속 순유출 / 집계 기준일 2026-12-29 |
| B.자금흐름 | IBIT(블랙록) 순유입 | -14.1 | 78.1 | 백만$ | 2026-12-29 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | 359.4 | 155.3 | 백만$ | 2026-12-29 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | -1 | 3 | 일 | 2026-12-29 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 49949.03 | 48029.25 | USD | 2026-12-30 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 50.32 | 44.18 |  | 2026-12-30 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | 6.27 | 0.11 | % | 2026-12-30 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.52 | 2.33 | 십억$ | 2026-12-30 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | 3.55 | 2.17 | % | 2026-12-30 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 1.44 | 1.86 | 배 | 2026-12-30 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 10.0 | 33.3 | 백분위 | 2026-12-30 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | 0.0043 | 0.0039 | % | 2026-12-31 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | 0.0038 | 0.0043 | % | 2026-12-31 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 59.15 | 58.65 |  | 2026-12-31 07:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-29JAN27-40000-C |
| D.온체인 | MVRV Z-Score | -0.0062 | -0.0792 |  | 2026-12-24 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.8614 | 0.8219 |  | 2026-12-24 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 57875.0 | 58464.0 | $ | 2026-12-24 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 49854.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 17457.9 | 18303.8 | BTC | 2026-12-30 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 20496.9 | 19169.7 | BTC | 2026-12-30 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | -53327.0 | -102764.6 | BTC | 2026-12-30 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 24.4 | 18.9 | 백분위 | 2026-12-30 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | -3039.0 | -866.0 | BTC | 2026-12-30 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | -11.13 | -12.15 | % | 2026-12-30 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2418675.0 | 2382522.0 | BTC | 2026-12-30 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-30 18:00 ~ 12-31 16:05 KST)

피드 상태: CoinDesk: 0건 (피드 응답 없음) / The Block: 8건 / Cointelegraph: 19건 / 블록미디어: 10건

- [블록미디어] 기관 자금 돌아왔다…비트코인·이더리움 ETF 나란히 ‘순유입’ (12-31 16:00) — https://www.blockmedia.co.kr/archives/1185603?utm_source=general&utm_medium=rss
- [블록미디어] “세계 경제, 내년 온체인으로 이동⋯비트코인은 단순 투자자산 아냐” (12-31 15:30) — https://www.blockmedia.co.kr/archives/1185581?utm_source=general&utm_medium=rss
- [Cointelegraph] Here’s what happened in crypto today (12-31 15:00) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 이란, 거래소 허가제 도입…디지털자산 규제 권한 중앙은행에 일임 (12-31 15:00) — https://www.blockmedia.co.kr/archives/1185565?utm_source=general&utm_medium=rss
- [블록미디어] 지캐시 공동창업자 벤사손 “지캐시 기존 암호체계 언제든 뚫릴 수 있어” (12-31 14:20) — https://www.blockmedia.co.kr/archives/1185560?utm_source=general&utm_medium=rss
- [Cointelegraph] Bitcoin dev stands by Waystone compromise despite NSA warning (12-31 14:09) — https://cointelegraph.com/news/bitcoin-dev-stands-by-waystone-compromise-despite-nsa-warning?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] [양자내성 전쟁⑤] 美 정부, 양자내성 전환 2차 권고…비트코인은 이견 좁히고 이더리움은 일정 재편 (12-31 14:00) — https://www.blockmedia.co.kr/archives/1185506?utm_source=general&utm_medium=rss
- [블록미디어] [2027 전망] 혹한기 지나 봄 오나…美 지니어스법 시행에 韓 디지털자산법도 속도 낼까 (12-31 13:46) — https://www.blockmedia.co.kr/archives/1185476?utm_source=general&utm_medium=rss
- [블록미디어] 뉴욕주, 지니어스법 맞춰 스테이블코인 규제 개편…주정부 감독권 유지 추진 (12-31 13:30) — https://www.blockmedia.co.kr/archives/1185550?utm_source=general&utm_medium=rss
- [블록미디어] 비트코인, 한때 5만1000달러 돌파…숏스퀴즈·양자내성 전환 기대감 (12-31 12:05) — https://www.blockmedia.co.kr/archives/1185523?utm_source=general&utm_medium=rss
- [Cointelegraph] Bitcoin briefly tops $51K as $350M in BTC shorts liquidated (12-31 11:14) — https://cointelegraph.com/markets/bitcoin-briefly-tops-51k-as-350m-in-btc-shorts-liquidated?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 비탈릭 “지갑 주소 그대로 양자내성 전환”…이더리움, 검증자부터 암호체계 바꾼다 (12-31 10:45) — https://www.blockmedia.co.kr/archives/1185493?utm_source=general&utm_medium=rss
- [블록미디어] [코인시황] 비트코인, 美 연준 매파 기조에도 반등…5만달러 근접 (12-31 08:29) — https://www.blockmedia.co.kr/archives/1185446?utm_source=general&utm_medium=rss
- [Cointelegraph] NSA names cryptographic algorithms at risk from AI advances (12-31 08:26) — https://cointelegraph.com/news/us-agencies-identify-cryptography-at-risk-from-ai-advances?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Crypto’s 2027 outlook: Bitcoin’s recovery, quantum security and a $600 billion stablecoin market (12-31 07:31) — https://www.theblock.co/news/markets/2026-12-30-bitcoin-recovery-quantum-security-600-billion-stablecoin-market-cryptos-2027-outlook-455360
- [Cointelegraph] Trump signs law banning war, death bets on US prediction markets: Report (12-31 07:11) — https://cointelegraph.com/news/trump-signs-law-banning-war-death-bets-on-us-prediction-markets-report?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] ‘All done behind the scenes’: Vitalik Buterin details Ethereum’s planned switch to quantum-safe wallets (12-31 07:00) — https://www.theblock.co/news/ecosystems/2026-12-30-all-done-behind-the-scenes-vitalik-buterin-details-ethereums-planned-switch-to-quantum-safe-wallets-458064
- [Cointelegraph] Fed officials float larger rate hikes as inflation progress stalls (12-31 06:46) — https://cointelegraph.com/news/fed-officials-float-larger-rate-hikes-asinflation-progress-stalls?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Zcash nears $1K, heads for back-to-back annual gains despite crypto downturn (12-31 05:04) — https://cointelegraph.com/news/zcash-nears-1k-back-to-back-annual-gains-despite-crypto-downturn?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] New York overhauls stablecoin rules ahead of GENIUS Act rollout (12-31 04:38) — https://cointelegraph.com/news/new-york-overhauls-stablecoin-rules-genius-act-rollout?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Trump signs DEATH BETS Act, banning prediction market bets on war and assassination (12-31 04:13) — https://www.theblock.co/news/regulation/2026-12-30-trump-signs-death-bets-act-banning-prediction-market-bets-on-war-and-assassination-458058
- [Cointelegraph] Ethereum researcher claims AI advance that could weaken crypto wallet security (12-31 04:09) — https://cointelegraph.com/news/ethereum-foundation-researcher-claims-unverified-advance-in-elliptic-curve-cryptography?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bittensor co-founder pledges to repay users after $39M hack (12-31 03:25) — https://cointelegraph.com/news/bittensor-co-founder-pledges-reimburse-users-following-39m-hack?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] The Trillion-Dollar Haircut (12-31 02:35) — https://www.theblock.co/newsletters/data-and-insights/2026-12-30-the-trillion-dollar-haircut-etf-carnage-456572
- [The Block] New York regulator aligns stablecoin rules with GENIUS Act ahead of January rollout (12-31 02:22) — https://www.theblock.co/news/regulation/2026-12-30-new-york-regulator-aligns-stablecoin-rules-with-genius-act-ahead-of-january-rollout-458052
- [Cointelegraph] Why Coinbase may need a new clearinghouse for Bitcoin perpetuals (12-31 01:21) — https://cointelegraph.com/news/why-coinbase-may-need-new-clearinghouse-bitcoin-perpetuals?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin price tests $49K as markets brace for Fed minutes (12-31 00:59) — https://cointelegraph.com/markets/bitcoin-price-tests-49k-as-markets-brace-for-fed-minutes?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Ethereum researcher says AI-assisted method beats standard attack on two elliptic curves, withholds details (12-31 00:40) — https://www.theblock.co/news/ecosystems/2026-12-30-ethereum-researcher-says-ai-assisted-method-beats-standard-attack-on-two-elliptic-curves-withholds-details-458042
- [The Block] Satoshi’s estimated Bitcoin fortune exceeds public trackers by $1 billion, Coinbase director says (12-30 23:46) — https://www.theblock.co/news/ecosystems/2026-12-30-satoshis-estimated-bitcoin-fortune-exceeds-public-trackers-by-1-billion-coinbase-director-says-458033
- [Cointelegraph] Zcash co-founder aims to make privacy proofs quantum-resistant within weeks (12-30 22:48) — https://cointelegraph.com/news/zcash-co-founder-quantum-proof-private-transactions-weeks?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] US judge freezes approvals for stock perps on Coinbase and Kalshi (12-30 22:07) — https://cointelegraph.com/news/us-judge-cftc-stock-perpetual-coinbase-bitnomial-kalshi?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Would Bitcoin survive a zombie apocalypse? Big Questions (12-30 22:03) — https://cointelegraph.com/magazine/would-bitcoin-survive-a-zombie-apocalypse-big-questions?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Coinbase exec links another $1B in Bitcoin to Satoshi Nakamoto (12-30 20:44) — https://cointelegraph.com/news/satoshi-nakamoto-extra-20800-bitcoin?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Three ways crypto could deepen its ties with Wall Street in 2027 (12-30 20:00) — https://cointelegraph.com/magazine/three-ways-crypto-deepen-ties-wall-street-2027?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin buyers on Coinbase, Binance in focus as $50K breakout stays play (12-30 19:25) — https://cointelegraph.com/markets/bitcoin-buyers-coinbase-binance-focus-50k-breakout-in-play?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bittensor stops producing blocks amid suspected crypto exploit (12-30 19:01) — https://cointelegraph.com/news/bittensor-halts-block-production-suspected-12m-exploit?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Crypto hack losses hit a record $9 billion in 2026, more than tripling 2025 levels: DefiLlama (12-30 18:01) — https://www.theblock.co/news/web3/2026-12-30-record-crypto-hack-in-2026-defillama-454701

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

- 옵션 25델타 스큐 (Deribit): 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-29JAN27-40000-C
- 고래비율(근사) (Arkham + Coin Metrics): Arkham 키 없음