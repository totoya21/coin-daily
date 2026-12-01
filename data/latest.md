# 코인 데일리 스냅샷

- 수집 시각: 2026-12-02 01:29 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 중립** → BTC 목표 비중 **60%** (전일 판정: 중립)
- 오늘 총점 13.1 / 3일 평균 4.4 / 오늘 구간 '중립'
- 판정 가능 지표 14/17개 (82%)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | -62.5 |
| 파생·심리 | 30% | 62.5 |
| 밸류에이션 | 25% | 75.0 |
| 매크로 | 15% | -37.5 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +1 | +1 | MVRV Z 0.22 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.826 |
| 수급 | 현물 ETF 순유입 | -2 | -2 | 9거래일 연속 순유출 |
| 수급 | 거래소 순유입(7일) | -2 | -2 | 7일 순유입 분포 98백분위 |
| 수급 | 거래소 보유량(30일) | -1 | -1 | 30일 +2.11% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | +0 | +0 | 7일 -2.9% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +1 | +1 | 3회 평균 0.0043% |
| 파생·심리 | RSI(14) | +2 | +2 | RSI 28.1 |
| 파생·심리 | 롱/숏 비율 | +2 | -1 | 롱/숏 분포 7백분위 |
| 파생·심리 | 미결제약정(OI) | +0 | +0 | OI 7일 +10.3%, 가격 -2.7% |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | -1 | -1 | 50일선 아래 |
| 매크로 | DXY | -1 | -1 | 104.63, 20일 +2.8% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 160.36 |
| 매크로 | CPI·PCE | -1 | -1 | 둔화−재가속 합계 -4 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 24733.195 | 24479.211 | pt | 2026-12-01 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | 2.67 | 1.05 | % | 2026-12-01 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 25844.27 | 25932.91 | pt | 2026-12-01 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 104.626 | 104.39 | pt | 2026-12-01 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 2.83 | 2.26 | % | 2026-12-01 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 160.356 | 159.561 | 엔 | 2026-12-01 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 0.85 | 0.46 | % | 2026-12-01 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 4.08 | 4.02 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-11-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.87 | 2.79 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-11-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.84 | 3.67 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.26 | 3.14 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | -4 | -4 |  | 2026-12-01 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 8.212 | 8.481 | % | 2026-12-01 16:28 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 2.1021 | 2.0417 | 조$ | 2026-12-01 16:28 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | -423.5 | -389.0 | 백만$ | 2026-11-30 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 9거래일 연속 순유출 / 집계 기준일 2026-11-30 |
| B.자금흐름 | IBIT(블랙록) 순유입 | -410.0 | -327.2 | 백만$ | 2026-11-30 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | -2066.9 | -2312.6 | 백만$ | 2026-11-30 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | -9 | -8 | 일 | 2026-11-30 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 59539.5 | 59938.8 | USD | 2026-11-30 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 28.15 | 28.95 |  | 2026-11-30 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | -2.7 | -2.0 | % | 2026-11-30 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.97 | 2.83 | 십억$ | 2026-12-01 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | 10.35 | -0.17 | % | 2026-12-01 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 2.1 | 2.11 | 배 | 2026-12-01 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 6.7 | 73.3 | 백분위 | 2026-12-01 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | 0.0078 | 0.0066 | % | 2026-12-01 16:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | 0.0043 | 0.0052 | % | 2026-12-01 16:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 48.06 | 51.93 |  | 2026-12-01 16:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-25DEC26-54000-C |
| D.온체인 | MVRV Z-Score | 0.2184 | 0.2643 |  | 2026-11-24 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.8264 | 0.8446 |  | 2026-11-24 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 72101.0 | 70655.0 | $ | 2026-11-24 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 59584.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 29874.3 | 8580.4 | BTC | 2026-11-30 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 20667.1 | 9925.7 | BTC | 2026-11-30 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | 9851.6 | 10023.4 | BTC | 2026-11-30 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 97.8 | 98.9 | 백분위 | 2026-11-30 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | 9207.3 | -1345.3 | BTC | 2026-11-30 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | 2.11 | 1.73 | % | 2026-11-30 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2721450.0 | 2712043.0 | BTC | 2026-11-30 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-01 18:00 ~ 12-02 01:29 KST)

피드 상태: CoinDesk: 13건 / The Block: 11건 / Cointelegraph: 8건 / 블록미디어: 10건

- [The Block] Fidelity confirms Hyperliquid Fund trust filing, stays quiet on spot HYPE ETF plans (12-02 01:29) — https://www.theblock.co/news/markets/2026-12-01-fidelity-confirms-hyperliquid-fund-trust-filing-quiet-spot-hype-etf-plans-448272
- [CoinDesk] Binance executive handled funds linked to drug traffickers after $4.3 billion U.S. settlement: Report (12-02 01:17) — https://www.coindesk.com/policy/2026/12/01/binance-executive-handled-funds-linked-to-drug-traffickers-after-usd4-3-billion-u-s-settlement
- [The Block] Democrats Horsford and Gottheimer see a path to reviving the Clarity Act in 2027 (12-02 01:13) — https://www.theblock.co/news/regulation/2026-12-01-democrats-horsford-gottheimer-reviving-clarity-act-2027-448271
- [블록미디어] 미 10월 구인 770만건…전년비 57만건↑ (12-02 01:01) — https://www.blockmedia.co.kr/archives/1172848?utm_source=general&utm_medium=rss
- [블록미디어] 미 11월 제조업 PMI 55.4%…4년래 최고치 근접 (12-02 00:49) — https://www.blockmedia.co.kr/archives/1172846?utm_source=general&utm_medium=rss
- [The Block] Uphold acquires Germany’s DLT Finance to expand tokenized securities in Europe (12-02 00:44) — https://www.theblock.co/news/business/2026-12-01-uphold-acquires-dlt-finance-tokenized-securities-europe-448261
- [CoinDesk] Nvidia’s Huang pushes back on China spy concerns ahead of closed-door Congress meeting (12-02 00:38) — https://www.coindesk.com/policy/2026/12/01/nvidia-s-huang-pushes-back-on-china-spy-concerns-ahead-of-closed-door-congress-meeting
- [블록미디어] 젠슨 황 “앨리스 황 간첩 아냐”… 우회 수출·기밀 유출 부인 (12-02 00:23) — https://www.blockmedia.co.kr/archives/1172823?utm_source=general&utm_medium=rss
- [CoinDesk] Ripple’s dollar stablecoin overtakes Trump-linked equivalent, builds a $280 million lead (12-02 00:06) — https://www.coindesk.com/markets/2026/12/01/ripple-s-dollar-stablecoin-overtakes-trump-linked-equivalent-builds-a-usd280-million-lead
- [The Block] Hut 8 signs 18-year, $7.2 billion data center lease with frontier AI lab; stock jumps 12% (12-01 23:46) — https://www.theblock.co/news/business/2026-12-01-bitcoin-miner-hut-8-signs-7-2-billion-data-center-lease-frontier-lab-18-years-448243
- [The Block] MoonPay’s DFlow launches API to expand tokenized stock trading on Solana (12-01 23:46) — https://www.theblock.co/news/web3/2026-12-01-moonpays-dflow-api-tokenized-stock-trading-solana-448231
- [The Block] Eric Trump-backed American Bitcoin shares rise following Hut 8 deal worth up to $460 million (12-01 23:19) — https://www.theblock.co/news/business/2026-12-01-eric-trump-backed-american-bitcoin-shares-rise-following-hut-8-deal-worth-up-to-460-million-448230
- [블록미디어] ‘엔비디아 밀반출 의혹’ 메가스피드, 133억달러 거래 유출-로이터 (12-01 23:08) — https://www.blockmedia.co.kr/archives/1172785?utm_source=general&utm_medium=rss
- [CoinDesk] Las Vegas fraudster gets 12 years in prison for $24 million fake AI crypto mining scheme (12-01 23:05) — https://www.coindesk.com/policy/2026/12/01/las-vegas-fraudster-gets-12-years-in-prison-for-usd24-million-fake-ai-crypto-mining-scheme
- [The Block] Fireblocks makes quantum-safe bitcoin transactions cheap as coffee in new open-source research (12-01 23:00) — https://www.theblock.co/news/web3/2026-12-01-fireblocks-quantum-safe-bitcoin-transactions-cheap-as-coffee-446110
- [블록미디어] 젠슨 황, ‘중국 간첩 의혹’ 불륜 파문 후 첫 미 의회 출석 (12-01 22:54) — https://www.blockmedia.co.kr/archives/1172778?utm_source=general&utm_medium=rss
- [Cointelegraph] ECB digital euro initiative draws interest from 130 institutions (12-01 22:53) — https://cointelegraph.com/news/ecbs-digital-euro-initiative-130-banks-fintechs-cipollone?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 리얼리티, 로빈후드 넘었다…출범 6개월 만에 토큰화 주식 5위 (12-01 22:38) — https://www.blockmedia.co.kr/archives/1172772?utm_source=general&utm_medium=rss
- [Cointelegraph] Here’s what happened in crypto today (12-01 22:33) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] What if AI breaks Bitcoin’s SHA-256? Satoshi had a plan (12-01 22:30) — https://cointelegraph.com/magazine/what-if-ai-breaks-bitcoins-sha-256-satoshi-had-a-plan?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 비트코인 6.1만달러 회복… 3억달러 숏 청산이 이끈 반등 (12-01 22:17) — https://www.blockmedia.co.kr/archives/1172760?utm_source=general&utm_medium=rss
- [The Block] Paradigm-backed Symbiotic launches Merkle Adapter for institutional DeFi strategies (12-01 22:05) — https://www.theblock.co/news/defi/2026-12-01-symbiotic-launches-merkle-adapter-446830
- [Cointelegraph] Judge backs six-week deadline to return crypto from Binance hack (12-01 22:05) — https://cointelegraph.com/news/binance-explores-singapore-legal-route-recover-63b-hack?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [CoinDesk] Uphold buys DLT Finance to expand into regulated tokenized securities in Europe (12-01 22:00) — https://www.coindesk.com/business/2026/12/01/uphold-buys-dlt-finance-to-expand-into-regulated-tokenized-securities-in-europe
- [CoinDesk] Ethereum researcher says Anthropic's AI finding vindicates Bitcoin's bet on hashes (12-01 21:55) — https://www.coindesk.com/tech/2026/12/01/ethereum-researcher-says-anthropic-s-ai-finding-vindicates-bitcoin-s-bet-on-hashes
- [CoinDesk] Live updates: Bitcoin bounces after disastrous November (12-01 21:51) — https://www.coindesk.com/tech/2026/12/01/live-updates-bitcoin-bounces-after-disastrous-november
- [Cointelegraph] Russia’s biggest bank rolls out wallets with BTC, ETH and USDT support (12-01 21:47) — https://cointelegraph.com/news/russia-sberbank-crypto-wallets-btc-eth-usdt?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] ‘A complete nothingburger’: Anthropic releases lattice cryptography research, says findings pose no practical threat today (12-01 21:34) — https://www.theblock.co/news/ecosystems/2026-12-01-a-complete-nothingburger-anthropic-releases-lattice-cryptography-research-says-findings-pose-no-practical-threat-today-448218
- [The Block] Bitcoin flirts with $60,000 after worst month since June 2022 (12-01 21:33) — https://www.theblock.co/news/markets/2026-12-01-bitcoin-flirts-with-60000-after-worst-month-since-june-2022-448213
- [블록미디어] DWF 랩스 “2027년 디지털자산 시장, 양극화 심화된다…중산층 사라질 것” (12-01 21:30) — https://www.blockmedia.co.kr/archives/1172509?utm_source=general&utm_medium=rss
- [CoinDesk] Bitcoin investor’s Caribbean enclave would allow only crypto-focused banks (12-01 21:29) — https://www.coindesk.com/business/2026/12/01/bitcoin-investor-s-caribbean-enclave-would-allow-only-crypto-focused-banks
- [CoinDesk] Bitcoin rebound on thin ice as corporate accumulation stalls, ETFs bleed (12-01 21:22) — https://www.coindesk.com/daybook-us/2026/12/01/bitcoin-rebound-on-thin-ice-as-corporate-accumulation-stalls-etfs-bleed
- [CoinDesk] OpenAI struggles to close $20 billion round after cutting valuation (12-01 21:11) — https://www.coindesk.com/markets/2026/12/01/openai-struggles-to-close-usd20-billion-round-after-cutting-valuation
- [Cointelegraph] Blockstream researcher expects quantum-safe Bitcoin proposal in 2027 (12-01 20:51) — https://cointelegraph.com/news/bitcoin-quantum-safe-proposal-2027-blockstream?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [CoinDesk] Bitcoin bounces to $61,000 after worst month since 2022; ETF outflows hit ninth straight day (12-01 20:43) — https://www.coindesk.com/markets/2026/12/01/bitcoin-bounces-above-usd61-000-after-worst-month-since-2022-as-etf-outflows-hit-ninth-day
- [블록미디어] “오버위캔은 없다” 주식도 코인 거래처럼…월가의 ’24시간·7일’ 거래 실험 (12-01 20:30) — https://www.blockmedia.co.kr/archives/1172545?utm_source=general&utm_medium=rss
- [CoinDesk] Russia blocks crypto purchases by investors from 'unfriendly' countries for six months (12-01 19:46) — https://www.coindesk.com/policy/2026/12/01/russia-blocks-crypto-purchases-by-investors-from-unfriendly-countries-for-six-months
- [Cointelegraph] Bitcoin price rebounds to $61K after worst monthly loss since June 2022 (12-01 19:40) — https://cointelegraph.com/markets/bitcoin-price-rebounds-biggest-monthly-loss-june-2022?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 비트코인, 6만달러도 위태롭다…윈터뮤트 “반등 이끌 신규 매수세 없어” (12-01 19:30) — https://www.blockmedia.co.kr/archives/1172554?utm_source=general&utm_medium=rss
- [CoinDesk] WisdomTree wins UK regulatory approval to operate as a registered crypto provider (12-01 18:56) — https://www.coindesk.com/policy/2026/12/01/wisdomtree-wins-uk-regulatory-approval-to-operate-as-a-registered-crypto-provider
- [Cointelegraph] French bank’s $133M hack tops November crypto-linked thefts: PeckShield (12-01 18:49) — https://cointelegraph.com/news/french-banks-133m-hack-tops-crypto-theft-charts?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Las Vegas businessman sentenced to 12 years over $24 million AI-crypto fraud (12-01 18:04) — https://www.theblock.co/news/regulation/2026-12-01-las-vegas-businessman-sentenced-12-years-crypto-fraud-448207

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