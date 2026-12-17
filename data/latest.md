# 코인 데일리 스냅샷

- 수집 시각: 2026-12-17 15:24 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 매수** → BTC 목표 비중 **80%** (전일 판정: 매수)
- 오늘 총점 30.6 / 3일 평균 36.9 / 오늘 구간 '매수'
- 판정 가능 지표 14/17개 (82%)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | 0.0 |
| 파생·심리 | 30% | 37.5 |
| 밸류에이션 | 25% | 100.0 |
| 매크로 | 15% | -37.5 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +2 | +2 | MVRV Z -0.14 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.748 |
| 수급 | 현물 ETF 순유입 | -2 | -2 | 4거래일 연속 순유출 |
| 수급 | 거래소 순유입(7일) | +2 | +2 | 7일 순유입 분포 2백분위 |
| 수급 | 거래소 보유량(30일) | +1 | +1 | 30일 -10.21% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | -1 | -1 | 7일 +4.8% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +1 | +1 | 3회 평균 0.0042% |
| 파생·심리 | RSI(14) | +2 | +2 | RSI 27.3 |
| 파생·심리 | 롱/숏 비율 | +0 | +0 | 롱/숏 분포 53백분위 |
| 파생·심리 | 미결제약정(OI) | +0 | +1 | OI 7일 +0.1%, 가격 -12.8% |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | -1 | -1 | 50일선 아래 |
| 매크로 | DXY | -1 | -1 | 106.48, 20일 +2.5% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 162.09 |
| 매크로 | CPI·PCE | -1 | -1 | 둔화−재가속 합계 -2 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 23448.5 | 23106.43 | pt | 2026-12-16 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | -2.56 | -2.17 | % | 2026-12-16 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 25136.47 | 25306.92 | pt | 2026-12-16 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 106.481 | 106.62 | pt | 2026-12-17 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 2.52 | 2.69 | % | 2026-12-17 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 162.085 | 161.793 | 엔 | 2026-12-17 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 0.62 | 0.79 | % | 2026-12-17 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 3.73 | 4.08 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.93 | 2.87 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.84 | 3.67 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.26 | 3.14 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | -2 | -2 |  | 2026-12-17 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 10.103 | 10.297 | % | 2026-12-17 06:16 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.6949 | 1.6657 | 조$ | 2026-12-17 06:16 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | -250.8 | -293.1 | 백만$ | 2026-12-15 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 4거래일 연속 순유출 / 집계 기준일 2026-12-15 |
| B.자금흐름 | IBIT(블랙록) 순유입 | -140.7 | -153.9 | 백만$ | 2026-12-15 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | -605.0 | -605.0 | 백만$ | 2026-12-15 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | -4 | -4 | 일 | 2026-12-15 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 43982.33 | 44237.8 | USD | 2026-12-16 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 27.33 | 27.66 |  | 2026-12-16 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | -12.8 | -6.44 | % | 2026-12-16 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.19 | 2.16 | 십억$ | 2026-12-16 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | 0.14 | -10.48 | % | 2026-12-16 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 2.45 | 2.76 | 배 | 2026-12-16 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 53.3 | 63.3 | 백분위 | 2026-12-16 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | 0.0073 | 0.0063 | % | 2026-12-17 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | 0.0042 | 0.003 | % | 2026-12-17 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 68.68 | 72.57 |  | 2026-12-17 06:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-29JAN27-38000-C |
| D.온체인 | MVRV Z-Score | -0.1402 | -0.031 |  | 2026-12-10 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.7477 | 0.7897 |  | 2026-12-10 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 58776.0 | 56127.0 | $ | 2026-12-10 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 43947.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 40438.9 | 62880.0 | BTC | 2026-12-16 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 71090.4 | 65579.2 | BTC | 2026-12-16 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | -349312.9 | -339164.4 | BTC | 2026-12-16 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 2.2 | 2.2 | 백분위 | 2026-12-16 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | -30651.5 | -2699.3 | BTC | 2026-12-16 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | -10.21 | -9.03 | % | 2026-12-16 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2434745.0 | 2464230.0 | BTC | 2026-12-16 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-16 18:00 ~ 12-17 15:24 KST)

피드 상태: CoinDesk: 0건 (피드 응답 없음) / The Block: 12건 / Cointelegraph: 14건 / 블록미디어: 10건

- [블록미디어] 비트코인 ETF서 하루 3800억원 이탈…5거래일 연속 순유출 (12-17 15:05) — https://www.blockmedia.co.kr/archives/1180466?utm_source=general&utm_medium=rss
- [Cointelegraph] Here’s what happened in crypto today (12-17 15:00) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 바이낸스, 내년 우크라이나 현지 거래소 설립 추진…이용자 1000만명 육박 (12-17 15:00) — https://www.blockmedia.co.kr/archives/1180433?utm_source=general&utm_medium=rss
- [블록미디어] 지캐시, 양자컴퓨터 공격 막는 주소 도입…기존 코인은 직접 옮겨야 (12-17 14:21) — https://www.blockmedia.co.kr/archives/1180397?utm_source=general&utm_medium=rss
- [Cointelegraph] Justin Drake urges Tornado Cash users to exit ‘over the coming days’ (12-17 14:14) — https://cointelegraph.com/news/justin-drake-urges-tornado-cash-users-to-exit-over-the-coming-days?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Nebraska sues Crypto.com and Underdog prediction markets over sports contracts (12-17 14:09) — https://www.theblock.co/news/regulation/2026-12-17-nebraska-sues-crypto-com-underdog-prediction-markets-455872
- [블록미디어] 비트코인 보안 컨소시엄 “중국 칭화대 논문, 실질 위협 아냐” (12-17 13:45) — https://www.blockmedia.co.kr/archives/1180411?utm_source=general&utm_medium=rss
- [The Block] BTC holders are reducing their quantum exposure, AI research claims impractical way to break Bitcoin’s cryptography, and more (12-17 13:35) — https://www.theblock.co/newsletters/the-daily/2026-12-16-btc-holders-reducing-quantum-exposure-ai-research-impractical-break-bitcoin-cryptography-more-crypto-news-455864
- [블록미디어] 옵티미즘, 양자내성 도입 7년 앞당긴다…’2027년 프로토콜·2029년 지갑’ 목표 (12-17 13:00) — https://www.blockmedia.co.kr/archives/1180382?utm_source=general&utm_medium=rss
- [블록미디어] 스트래티지 추정 지갑서 11억달러 BTC 이동에…MSTR ’52주 신저가’ (종합) (12-17 12:30) — https://www.blockmedia.co.kr/archives/1180345?utm_source=general&utm_medium=rss
- [블록미디어] 스트라이브 CEO “비트코인 내년 중순 양자내성 업그레이드 기대” (12-17 12:17) — https://www.blockmedia.co.kr/archives/1180347?utm_source=general&utm_medium=rss
- [블록미디어] 린 올든 “향후 5년 금보다 비트코인 수익률 높을 것…다만 공짜 점심은 없다” (12-17 12:03) — https://www.blockmedia.co.kr/archives/1180329?utm_source=general&utm_medium=rss
- [블록미디어] ‘반 크립토’ 셰러드 브라운, 상원 농업위원장 선출…예측시장 규제 변수 부상 (12-17 11:20) — https://www.blockmedia.co.kr/archives/1180330?utm_source=general&utm_medium=rss
- [블록미디어] 비트코인 캐는 데 12만4000달러…2028년 반감기 ‘채굴업계 대재앙’ 오나 (12-17 11:15) — https://www.blockmedia.co.kr/archives/1180296?utm_source=general&utm_medium=rss
- [Cointelegraph] SEC staff says certain DeFi lending activities don’t require registration (12-17 09:44) — https://cointelegraph.com/news/sec-staff-says-certain-defi-lending-activities-dont-require-registration?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Robinhood joins crypto firms seeking US national bank charters (12-17 08:54) — https://cointelegraph.com/news/robinhood-joins-crypto-firms-seeking-us-national-bank-charters?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] SEC clarifies certain lending pools fall outside securities registration requirements (12-17 07:35) — https://www.theblock.co/news/regulation/2026-12-16-sec-clarifies-certain-lending-pools-fall-outside-securities-registration-requirements-455866
- [Cointelegraph] Bitcoin mining could make a comeback as AI economics shift: Schwab strategist (12-17 06:44) — https://cointelegraph.com/interview/bitcoin-mining-comeback-ai-economics-shift-schwab-strategist?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Commodity markets split on 24/7 trading as crypto platforms gain ground (12-17 06:19) — https://cointelegraph.com/news/commodity-markets-split-24-trading-crypto-platforms-gain-ground?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Drift Foundation says recovery efforts will continue despite Velocity closure (12-17 05:20) — https://cointelegraph.com/news/drift-frozen-crypto-assets-recovery-efforts-velocity?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Robinhood seeks OCC national trust bank charter to provide crypto custody (12-17 04:21) — https://www.theblock.co/news/regulation/2026-12-16-robinhood-seeks-occ-national-trust-bank-charter-provide-crypto-custody-455856
- [Cointelegraph] Gemini seeks $50M debt raise, flags potential Bitcoin sales (12-17 03:54) — https://cointelegraph.com/news/gemini-50m-debt-raise-flags-potential-bitcoin-sales?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Dutch Senate passes tax reform, keeps crypto subject to unrealized gains tax (12-17 03:17) — https://cointelegraph.com/news/dutch-senate-passes-tax-reform-keeps-crypto-subject-unrealized-gains-tax?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Bitcoin supply exposed to quantum risk drops by 919,000 BTC as coins move: CryptoQuant (12-17 03:12) — https://www.theblock.co/news/macro/2026-12-16-bitcoin-supply-exposed-to-quantum-risk-drops-cryptoquant-455839
- [The Block] Stablecoin Supply Lowest Level Since 2025 (12-17 01:45) — https://www.theblock.co/newsletters/data-and-insights/2026-12-16-stablecoin-supply-lowest-level-since-2025-455785
- [Cointelegraph] Bitcoin sinks below $43K as investors pull $780M from ETFs (12-17 01:24) — https://cointelegraph.com/markets/bitcoin-sinks-43k-investors-pull-780m-etfs?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Initia hit with $3.5 million exploit in third attack in less than two months (12-17 01:07) — https://www.theblock.co/news/ecosystems/2026-12-16-initia-hit-with-3-5-million-exploit-third-attack-in-less-two-months-455821
- [The Block] Bitcoin stalls below $44,000 as ETF outflows raise doubts over sustained demand (12-17 00:15) — https://www.theblock.co/news/markets/2026-12-16-bitcoin-stalls-below-44000-etf-outflows-raise-doubts-over-sustained-demand-455803
- [The Block] Securitize’s tokenized funds can now be used as DeFi collateral on Injective (12-16 23:00) — https://www.theblock.co/news/business/2026-12-16-securitize-injective-tokenized-funds-hinc-stac-scope-455710
- [The Block] AI-generated research claims new theoretical advance in breaking cryptography used by Bitcoin, but method remains impractical (12-16 22:55) — https://www.theblock.co/news/ecosystems/2026-12-16-ai-generated-research-claims-new-theoretical-advance-in-breaking-cryptography-used-by-bitcoin-but-method-remains-impractical-455792
- [Cointelegraph] Ethereum staking holds up despite 1.5M ETH exit queue: Figment (12-16 22:15) — https://cointelegraph.com/news/ethereum-staking-holds-up-exit-queue-figment?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] AI paper claims cryptographic advance, poses no immediate Bitcoin threat (12-16 22:05) — https://cointelegraph.com/news/ai-paper-cryptographic-advance-no-bitcoin-threat?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Coinbase launches tokens tracking BlackRock’s IBIT and 10 other iShares ETFs on Base (12-16 22:00) — https://www.theblock.co/news/markets/2026-12-16-coinbase-tokenized-blackrock-ishares-etfs-base-455714
- [The Block] Curve Finance integrates Chainlink into Block Oracle to work alongside LayerZero (12-16 20:00) — https://www.theblock.co/news/defi/2026-12-16-curve-finance-chainlink-layerzero-455755
- [Cointelegraph] ZKsync votes to end mandatory tokenholder approval for protocol upgrades (12-16 19:26) — https://cointelegraph.com/news/zksync-protocol-upgrades-pass-without-tokenholder-approval?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Strategy admits STRC overissuance, eyes cash for Bitcoin downturns (12-16 19:05) — https://cointelegraph.com/news/strategy-strc-overissued-cash-bitcoin-downturns?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound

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

- 옵션 25델타 스큐 (Deribit): 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-29JAN27-38000-C
- 고래비율(근사) (Arkham + Coin Metrics): Arkham 키 없음