# 코인 데일리 스냅샷

- 수집 시각: 2026-12-23 15:25 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 매수** → BTC 목표 비중 **80%** (전일 판정: 매수)
- 오늘 총점 34.4 / 3일 평균 33.1 / 오늘 구간 '매수'
- 판정 가능 지표 14/17개 (82%)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | 25.0 |
| 파생·심리 | 30% | 12.5 |
| 밸류에이션 | 25% | 100.0 |
| 매크로 | 15% | -12.5 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +2 | +2 | MVRV Z -0.21 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.738 |
| 수급 | 현물 ETF 순유입 | -1 | -1 | 5일 합 -826백만$ |
| 수급 | 거래소 순유입(7일) | +1 | +2 | 7일 순유입 분포 12백분위 |
| 수급 | 거래소 보유량(30일) | +1 | +1 | 30일 -10.07% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | +1 | +0 | 7일 -6.4% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +1 | +1 | 3회 평균 0.0059% |
| 파생·심리 | RSI(14) | +0 | +1 | RSI 43.4 |
| 파생·심리 | 롱/숏 비율 | +0 | -1 | 롱/숏 분포 43백분위 |
| 파생·심리 | 미결제약정(OI) | +0 | +0 | OI 7일 +3.4%, 가격 +8.4% |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | +1 | +1 | 50일선 위 |
| 매크로 | DXY | -1 | -1 | 106.33, 20일 +1.9% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 161.66 |
| 매크로 | CPI·PCE | -1 | -1 | 둔화−재가속 합계 -2 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 25017.279 | 24888.18 | pt | 2026-12-21 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | 7.33 | 7.33 | % | 2026-12-21 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 24981.02 | 24981.02 | pt | 2026-12-21 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 106.327 | 106.16 | pt | 2026-12-23 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 1.92 | 1.93 | % | 2026-12-23 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 161.657 | 161.692 | 엔 | 2026-12-23 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | -0.08 | -0.11 | % | 2026-12-23 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 3.73 | 4.08 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.93 | 2.87 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.84 | 3.67 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.26 | 3.14 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | -2 | -2 |  | 2026-12-23 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 9.638 | 10.047 | % | 2026-12-23 06:21 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.7589 | 1.6906 | 조$ | 2026-12-23 06:21 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | -216.7 | 12.6 | 백만$ | 2026-12-21 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 1거래일 연속 순유출 / 집계 기준일 2026-12-21 |
| B.자금흐름 | IBIT(블랙록) 순유입 | -102.0 | 18.6 | 백만$ | 2026-12-21 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | -825.9 | -902.3 | 백만$ | 2026-12-21 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | -1 | 1 | 일 | 2026-12-21 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 47976.41 | 44995.99 | USD | 2026-12-22 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 43.38 | 33.91 |  | 2026-12-22 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | 8.45 | -1.55 | % | 2026-12-22 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.23 | 2.19 | 십억$ | 2026-12-22 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | 3.41 | 0.61 | % | 2026-12-22 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 2.3 | 2.4 | 배 | 2026-12-22 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 43.3 | 76.7 | 백분위 | 2026-12-22 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | 0.01 | 0.0065 | % | 2026-12-23 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | 0.0059 | 0.0015 | % | 2026-12-23 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 68.19 | 65.66 |  | 2026-12-23 06:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-29JAN27-39000-C |
| D.온체인 | MVRV Z-Score | -0.206 | -0.2065 |  | 2026-12-16 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.7375 | 0.7314 |  | 2026-12-16 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 65207.0 | 61474.0 | $ | 2026-12-16 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 48090.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 34844.6 | 25915.6 | BTC | 2026-12-22 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 33673.5 | 25898.0 | BTC | 2026-12-22 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | -254337.3 | -261095.2 | BTC | 2026-12-22 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 12.2 | 10.0 | 백분위 | 2026-12-22 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | 1171.1 | 17.5 | BTC | 2026-12-22 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | -10.07 | -10.08 | % | 2026-12-22 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2427382.0 | 2426067.0 | BTC | 2026-12-22 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-22 18:00 ~ 12-23 15:25 KST)

피드 상태: CoinDesk: 0건 (피드 응답 없음) / The Block: 4건 / Cointelegraph: 18건 / 블록미디어: 10건

- [블록미디어] 싱가포르 DBS은행, OKX에 이더리움 1900개 입금… 유동성 관리 차원 해석도 (12-23 15:01) — https://www.blockmedia.co.kr/archives/1182803?utm_source=general&utm_medium=rss
- [The Block] Zcash, bitcoin jump after Anthropic publishes cryptography research, Circle bets $300 million on Variational, and more (12-23 15:00) — https://www.theblock.co/newsletters/the-daily/2026-12-23-zcash-bitcoin-jump-anthropic-cryptography-research-circle-300-million-variational-more-crypto-news-456621
- [블록미디어] 오픈AI, 지피티-5.6 솔·테라 서비스 종료… 루나는 유지 (12-23 14:59) — https://www.blockmedia.co.kr/archives/1182778?utm_source=general&utm_medium=rss
- [Cointelegraph] Here’s what happened in crypto today (12-23 14:57) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 은행 인가 특혜 논란에 저스틴 선 소송까지…트럼프 WLFI ‘첩첩산중’ (12-23 14:35) — https://www.blockmedia.co.kr/archives/1182753?utm_source=general&utm_medium=rss
- [블록미디어] 美 이더리움 현물 ETF서 3250만달러 순유출… 전액 블랙록서 빠져나가 (12-23 14:24) — https://www.blockmedia.co.kr/archives/1182780?utm_source=general&utm_medium=rss
- [블록미디어] AI와 비트코인 보안,  우리가 주목해야 할 진실–비트플래닛 (12-23 14:21) — https://www.blockmedia.co.kr/archives/1182765?utm_source=general&utm_medium=rss
- [블록미디어] 비트코인 현물 ETF, 하루 7738만달러 순유출…비트와이즈 자금 이탈 주도 (12-23 14:17) — https://www.blockmedia.co.kr/archives/1182779?utm_source=general&utm_medium=rss
- [블록미디어] 美 하이퍼리퀴드·니어 현물 ETF에 480만달러 순유입 (12-23 14:00) — https://www.blockmedia.co.kr/archives/1182751?utm_source=general&utm_medium=rss
- [블록미디어] 미 의회, 금융권에 “양자내성 암호체계 즉각 전환하라”…디지털자산 업계도 포함 (12-23 13:50) — https://www.blockmedia.co.kr/archives/1182724?utm_source=general&utm_medium=rss
- [블록미디어] [양자내성 전쟁④] ‘창’이자 ‘방패’ 된 AI…비트코인·지캐시 양자내성 해법 찾는다 (12-23 13:23) — https://www.blockmedia.co.kr/archives/1182699?utm_source=general&utm_medium=rss
- [Cointelegraph] Governments take services offline as AI hackers threaten Christmas (12-23 13:07) — https://cointelegraph.com/news/governments-take-services-offline-as-ai-hackers-threaten-christmas?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 비트코인 5만달러 뚫어도 안심 못 한다… 과거 급락장 절반은 다시 추락 (12-23 12:23) — https://www.blockmedia.co.kr/archives/1182696?utm_source=general&utm_medium=rss
- [Cointelegraph] US lawmakers urge crypto, banks to go post-quantum in ‘no-fail mission’ (12-23 09:55) — https://cointelegraph.com/news/us-lawmakers-urge-crypto-banks-to-go-post-quantum-in-no-fail-mission?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Crypto exchange Paribu to cover losses after hot wallet theft (12-23 08:02) — https://cointelegraph.com/news/crypto-exchange-paribu-halts-withdrawals-after-hot-wallet-incident?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Zcash surges 25%, bitcoin edges higher after Anthropic publishes post-quantum research notes (12-23 06:25) — https://www.theblock.co/news/ecosystems/2026-12-22-zcash-surges-25-bitcoin-edges-higher-after-anthropic-publishes-post-quantum-research-notes-456611
- [Cointelegraph] Gemini expands prediction market business as crypto trading slows (12-23 05:29) — https://cointelegraph.com/news/gemini-expands-prediction-market-business-crypto-trading-slows?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Nomura’s crypto trading freeze sends staff to padel courts: Report (12-23 04:45) — https://cointelegraph.com/news/nomuras-crypto-trading-freeze-sends-staff-padel-courts-report?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] CoinDesk sale talk surfaces 3 years after Bullish takeover (12-23 04:22) — https://cointelegraph.com/news/coindesk-sale-talk-surfaces-3-years-after-bullish-takeover?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] VanEck joins race for stablecoin reserves ahead of GENIUS Act rollout (12-23 04:09) — https://cointelegraph.com/news/vaneck-tokenized-money-market-fund-stablecoin-genius-act?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin holds near $45K as chip stocks fall, investors await US inflation data (12-23 02:15) — https://cointelegraph.com/markets/bitcoin-holds-45k-chip-stocks-fall-investors-us-inflation-data?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] CFTC sues California and AG Rob Bonta, warns Kalshi crackdown could ‘spark a liquidity crisis’ (12-23 01:23) — https://www.theblock.co/news/regulation/2026-12-22-cftc-sues-california-rob-bonta-warns-kalshi-crackdown-could-spark-liquidity-crisis-456593
- [The Block] Circle backs Variational with $300 million as Omni moves to Arc (12-23 00:07) — https://www.theblock.co/news/business/2026-12-22-circle-backs-variational-with-300-million-as-omni-moves-to-arc-456579
- [Cointelegraph] USDC issuer Circle commits $300M to Arc derivatives deal with Variational (12-22 23:04) — https://cointelegraph.com/news/circle-300-million-variational-arc-derivatives-deal?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Stacks moves up post-quantum upgrade target to Q1 2027 (12-22 22:32) — https://cointelegraph.com/news/stacks-quantum-resistant-bitcoin-transactions-q1-2027?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin’s quantum dilemma could split the network in two, Shaulov says (12-22 22:00) — https://cointelegraph.com/magazine/bitcoin-split-freezing-coins-risk-quantum-theft-shaulov?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Russia passes bill with up to 5 years in prison for illegal crypto mining (12-22 21:21) — https://cointelegraph.com/news/russia-pass-bill-prison-illegal-crypto-mining?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Banks vs crypto: Who is more resilient to AI and quantum threats? (12-22 21:01) — https://cointelegraph.com/news/banks-vs-crypto-ai-quantum-threats?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] South Korea’s top Bitcoin treasury firm plans to sell all its Bitcoin (12-22 20:40) — https://cointelegraph.com/news/south-korea-bitmax-sell-551-5-btc?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Eclipse announces wind-down 2 years after mainnet launch (12-22 19:53) — https://cointelegraph.com/news/eclipse-wind-down-two-years-mainnet-launch?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin rebounds above $45K as Asian stocks slide on US chip bill (12-22 19:14) — https://cointelegraph.com/markets/bitcoin-falls-45k-us-passes-ai-chip-export-curbs?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Ether ETFs notch 3-day inflow streak as Bitcoin outflows resume (12-22 18:27) — https://cointelegraph.com/markets/ether-etf-three-day-inflow-bitcoin-outflows?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound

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

- 옵션 25델타 스큐 (Deribit): 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-29JAN27-39000-C
- 고래비율(근사) (Arkham + Coin Metrics): Arkham 키 없음