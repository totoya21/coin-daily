# 코인 데일리 스냅샷

- 수집 시각: 2026-12-29 16:34 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 매수** → BTC 목표 비중 **80%** (전일 판정: 매수)
- 오늘 총점 47.5 / 3일 평균 47.5 / 오늘 구간 '매수'
- 판정 가능 지표 14/17개 (82%)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | 50.0 |
| 파생·심리 | 30% | 25.0 |
| 밸류에이션 | 25% | 100.0 |
| 매크로 | 15% | 0.0 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +2 | +2 | MVRV Z -0.05 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.834 |
| 수급 | 현물 ETF 순유입 | +1 | +1 | 5일 합 +20백만$ |
| 수급 | 거래소 순유입(7일) | +1 | +1 | 7일 순유입 분포 19백분위 |
| 수급 | 거래소 보유량(30일) | +1 | +1 | 30일 -12.17% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | +1 | +1 | 7일 -5.3% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +1 | +1 | 3회 평균 0.0036% |
| 파생·심리 | RSI(14) | +0 | +0 | RSI 46.8 |
| 파생·심리 | 롱/숏 비율 | +1 | +1 | 롱/숏 분포 20백분위 |
| 파생·심리 | 미결제약정(OI) | +0 | +0 | OI 7일 +7.3%, 가격 +8.8% |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | +1 | +1 | 50일선 위 |
| 매크로 | DXY | -1 | -1 | 106.46, 20일 +2.0% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 162.70 |
| 매크로 | CPI·PCE | +0 | +0 | 둔화−재가속 합계 +0 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 25090.631 | 25187.15 | pt | 2026-12-28 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | 0.81 | 3.14 | % | 2026-12-28 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 24824.95 | 24857.4 | pt | 2026-12-28 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 106.461 | 106.4 | pt | 2026-12-29 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 1.98 | 2.18 | % | 2026-12-29 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 162.7 | 161.907 | 엔 | 2026-12-29 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 0.62 | 0.64 | % | 2026-12-29 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 3.73 | 4.08 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.93 | 2.87 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.75 | 3.9 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-12-23 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.41 | 3.32 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-12-23 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | 0 | 0 |  | 2026-12-29 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 9.51 | 9.647 | % | 2026-12-29 07:25 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.7759 | 1.7526 | 조$ | 2026-12-29 07:25 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | 281.7 | 19.8 | 백만$ | 2026-12-24 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 2거래일 연속 순유입 / 집계 기준일 2026-12-24 |
| B.자금흐름 | IBIT(블랙록) 순유입 | 135.7 | 58.7 | 백만$ | 2026-12-24 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | 20.0 | 20.0 | 백만$ | 2026-12-24 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | 2 | 2 | 일 | 2026-12-24 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 48964.52 | 49249.08 | USD | 2026-12-28 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 46.8 | 47.6 |  | 2026-12-28 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | 8.82 | 6.13 | % | 2026-12-28 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.35 | 2.4 | 십억$ | 2026-12-28 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | 7.27 | 9.21 | % | 2026-12-28 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 1.7 | 1.85 | 배 | 2026-12-28 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 20.0 | 20.0 | 백분위 | 2026-12-28 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | 0.0044 | 0.0029 | % | 2026-12-29 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | 0.0036 | 0.0009 | % | 2026-12-29 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 59.93 | 64.58 |  | 2026-12-29 07:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-29JAN27-38000-P |
| D.온체인 | MVRV Z-Score | -0.0527 | -0.1507 |  | 2026-12-22 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.8342 | 0.7807 |  | 2026-12-22 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 58665.0 | 62971.0 | $ | 2026-12-22 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 48939.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 26883.1 | 8910.6 | BTC | 2026-12-28 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 32021.4 | 11559.1 | BTC | 2026-12-28 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | -100727.6 | -95571.7 | BTC | 2026-12-28 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 18.9 | 20.0 | 백분위 | 2026-12-28 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | -5138.3 | -2648.5 | BTC | 2026-12-28 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | -12.17 | -11.86 | % | 2026-12-28 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2383240.0 | 2388065.0 | BTC | 2026-12-28 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-28 18:00 ~ 12-29 16:34 KST)

피드 상태: CoinDesk: 0건 (피드 응답 없음) / The Block: 5건 / Cointelegraph: 17건 / 블록미디어: 10건

- [블록미디어] [2026 결산] 입법 표류에 역대급 해킹까지…디지털자산 시장의 혹독한 한 해 (12-29 16:20) — https://www.blockmedia.co.kr/archives/1184575?utm_source=general&utm_medium=rss
- [블록미디어] 에이브, 켈프다오 해킹 수습에 4만ETH 투입…8개월 만에 부실채권 해소 추진 (12-29 16:00) — https://www.blockmedia.co.kr/archives/1184600?utm_source=general&utm_medium=rss
- [블록미디어] [마감시황] 코스피, 개인 매수세에 5200선 회복…삼전·닉스 반등 (12-29 15:38) — https://www.blockmedia.co.kr/archives/1184621?utm_source=general&utm_medium=rss
- [블록미디어] 이더리움 스테이킹, 5월 이후 최대 이탈…한 달 새 24만개 ‘증발’ (12-29 15:30) — https://www.blockmedia.co.kr/archives/1184561?utm_source=general&utm_medium=rss
- [블록미디어] 금융위, 내년부터 금융권 블록체인 망분리 규제 완화…스테이블코인은 제외 (12-29 15:15) — https://www.blockmedia.co.kr/archives/1184597?utm_source=general&utm_medium=rss
- [블록미디어] 공정위, 디지털자산 유동성 공급 허용 추진…거래소 쏠림 완화 (12-29 14:56) — https://www.blockmedia.co.kr/archives/1184595?utm_source=general&utm_medium=rss
- [블록미디어] 알트코인 86개 중 46개는 반토막…포트폴리오로 비트코인 이긴 건 ‘딱 하나’ (12-29 14:30) — https://www.blockmedia.co.kr/archives/1184534?utm_source=general&utm_medium=rss
- [Cointelegraph] Coinbase hacker began prepping 19 months before attack: BitOK (12-29 13:57) — https://cointelegraph.com/news/coinbase-hacker-probed-crypto-exchanges-for-19-months-before-attack?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Putin signs law imposing up to five years in prison for illegal crypto mining (12-29 13:36) — https://www.theblock.co/news/regulation/2026-12-28-putin-signs-law-illegal-crypto-mining-457944
- [블록미디어] 세계 2위 비트코인 채굴국 러시아, 불법 채굴에 칼 빼들어…”최대 징역 5년” (12-29 13:33) — https://www.blockmedia.co.kr/archives/1184550?utm_source=general&utm_medium=rss
- [블록미디어] ‘양자내성 연구 진전’에 비트코인 다시 사는 스마터 웹…스트래티지는 매입 중단 (12-29 13:00) — https://www.blockmedia.co.kr/archives/1184544?utm_source=general&utm_medium=rss
- [블록미디어] 코인베이스 해커, 크라켄·쿠코인도 노렸다⋯19개월간 340차례 사전 테스트 (12-29 12:30) — https://www.blockmedia.co.kr/archives/1184531?utm_source=general&utm_medium=rss
- [Cointelegraph] Aave proposal seeks to accelerate $477M leveraged ETH unwind (12-29 09:20) — https://cointelegraph.com/news/aave-proposal-seeks-to-accelerate-477m-leveraged-eth-unwind?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Here’s what happened in crypto today (12-29 06:59) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitget Wallet denies breach after discovery of fake AI agent tools (12-29 06:14) — https://cointelegraph.com/news/bitget-wallet-denies-breach-discovery-fake-ai-agent-tools?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Aave approves up to $63M to settle Kelp exploit debt on Ethereum (12-29 05:56) — https://cointelegraph.com/news/aave-approves-up-to-63m-settle-kelp-exploit-debt-ethereum?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Ethereum L2 HPP to shut down mainnet, migrate to Base (12-29 04:40) — https://cointelegraph.com/news/ethereum-l2-hpp-shut-down-mainnet-migrate-base?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Gold faces worst year since 2013, Bitcoin braces for back-to-back annual losses (12-29 04:17) — https://cointelegraph.com/news/gold-worst-year-since-2013-bitcoin-braces-back-to-back-annual-losses?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Vietnam grants SCEX its first crypto exchange license as regulated market takes shape (12-29 03:45) — https://www.theblock.co/news/regulation/2026-12-28-vietnam-grants-scex-first-crypto-exchange-license-regulated-market-takes-shape-457936
- [Cointelegraph] Bitcoin holds near $48.5K as US strikes on Cuba weigh on stocks (12-29 01:43) — https://cointelegraph.com/markets/bitcoin-holds-48k-us-strikes-cuba-weigh-stocks?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Strategy skips bitcoin purchases, spends $243 million on STRC buyback as Strive adds 94 BTC (12-29 00:58) — https://www.theblock.co/news/markets/2026-12-28-strategy-skips-bitcoin-purchases-spends-243-million-strc-buyback-strive-adds-94-btc-457923
- [Cointelegraph] Strategy pauses Bitcoin purchases, buys back $243M in STRC shares (12-28 23:17) — https://cointelegraph.com/news/strategy-skips-bitcoin-buy-243m-strc-repurchase?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Vietnam grants first crypto exchange license to SCEX (12-28 22:48) — https://cointelegraph.com/news/vietnam-first-crypto-exchange-license-scex?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] South Korea plans quantum-risk checks for crypto listings in H2 2027 (12-28 22:02) — https://cointelegraph.com/news/south-korea-quantum-risk-checks-crypto-listings-2027?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] eCash warns Cashtab breach may have exposed users’ seed phrases (12-28 21:16) — https://cointelegraph.com/news/ecash-warns-malicious-wallet-exposed-users-seed-phrases?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Can crypto self-custody survive the next decade? (12-28 21:00) — https://cointelegraph.com/magazine/self-custody-hardware-wallets-next-decade?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] UK clarifies when 0.5% transfer tax applies to tokenized funds (12-28 20:56) — https://cointelegraph.com/news/uk-tokenized-fund-tax-rules-05-transfer-tax?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Nomura agrees to sell crypto subsidiary Laser Digital to Marex (12-28 20:39) — https://cointelegraph.com/news/nomura-sell-crypto-subsidiary-laser-digital-2027?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Cuba strike clouds $50K BTC price outlook: Three things to know in Bitcoin this week (12-28 19:36) — https://cointelegraph.com/markets/cuba-strike-btc-price-three-things-bitcoin-this-week?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] GOPAX partially resumes crypto deposits and withdrawals after 52-day halt (12-28 19:02) — https://cointelegraph.com/news/gopax-resumes-crypto-deposits-withdrawals-52-day?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] South Korea unveils post-quantum cryptography plans for financial and crypto sectors (12-28 18:51) — https://www.theblock.co/news/regulation/2026-12-28-south-korea-post-quantum-cryptography-plans-457910
- [The Block] Nomura to sell crypto subsidiary Laser Digital to UK firm due to low profitability (12-28 18:45) — https://www.theblock.co/news/business/2026-12-28-nomura-to-sell-crypto-subsidiary-laser-digital-457905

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

- 옵션 25델타 스큐 (Deribit): 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-29JAN27-38000-P
- 고래비율(근사) (Arkham + Coin Metrics): Arkham 키 없음