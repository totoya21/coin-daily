# 코인 데일리 스냅샷

- 수집 시각: 2027-01-02 15:56 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 매수** → BTC 목표 비중 **80%** (전일 판정: 매수)
- 오늘 총점 22.5 / 3일 평균 27.9 / 오늘 구간 '매수'
- 판정 가능 지표 14/17개 (82%)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | 12.5 |
| 파생·심리 | 30% | 12.5 |
| 밸류에이션 | 25% | 75.0 |
| 매크로 | 15% | -25.0 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +2 | +1 | MVRV Z -0.01 |
| 밸류에이션 | 가격÷STH-RP | +1 | +1 | 가격÷STH-RP 0.862 |
| 수급 | 현물 ETF 순유입 | +1 | +1 | 5일 합 +438백만$ |
| 수급 | 거래소 순유입(7일) | +0 | +0 | 7일 순유입 분포 50백분위 |
| 수급 | 거래소 보유량(30일) | +1 | +1 | 30일 -11.53% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | -1 | +0 | 7일 +3.0% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +1 | +1 | 3회 평균 0.0006% |
| 파생·심리 | RSI(14) | +0 | +0 | RSI 43.0 |
| 파생·심리 | 롱/숏 비율 | -1 | +0 | 롱/숏 분포 70백분위 |
| 파생·심리 | 미결제약정(OI) | +1 | +0 | OI 7일 -6.8%, 가격 -5.1% (레버리지 정리) |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | -1 | -1 | 50일선 아래 |
| 매크로 | DXY | -1 | -1 | 107.44, 20일 +2.5% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 162.43 |
| 매크로 | CPI·PCE | +0 | +0 | 둔화−재가속 합계 +0 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 24493.17 | 24729.82 | pt | 2026-12-31 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | -2.14 | -2.14 | % | 2026-12-31 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 24728.23 | 24728.23 | pt | 2026-12-31 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 107.44 | 107.0 | pt | 2026-12-31 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 2.48 | 2.48 | % | 2026-12-31 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 162.427 | 162.736 | 엔 | 2026-12-31 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 0.51 | 0.46 | % | 2026-12-31 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 3.73 | 4.08 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.93 | 2.87 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.75 | 3.9 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-12-23 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.41 | 3.32 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-12-23 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | 0 | 0 |  | 2027-01-02 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 9.808 | 9.28 | % | 2027-01-02 06:51 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.7209 | 1.819 | 조$ | 2027-01-02 06:51 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | -32.3 | 53.1 | 백만$ | 2026-12-31 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 1거래일 연속 순유출 / 집계 기준일 2026-12-31 |
| B.자금흐름 | IBIT(블랙록) 순유입 | -6.7 | -8.7 | 백만$ | 2026-12-31 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | 437.8 | 489.9 | 백만$ | 2026-12-31 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | -1 | 1 | 일 | 2026-12-31 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 47320.01 | 49315.76 | USD | 2027-01-01 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 42.95 | 48.43 |  | 2027-01-01 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | -5.12 | 0.27 | % | 2027-01-01 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.28 | 2.44 | 십억$ | 2027-01-01 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | -6.8 | -0.97 | % | 2027-01-01 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 2.29 | 2.03 | 배 | 2027-01-01 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 70.0 | 43.3 | 백분위 | 2027-01-01 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | -0.0039 | 0.0023 | % | 2027-01-02 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | 0.0006 | 0.0053 | % | 2027-01-02 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 62.49 | 59.19 |  | 2027-01-02 06:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-29JAN27-36000-P |
| D.온체인 | MVRV Z-Score | -0.0055 | 0.0137 |  | 2026-12-26 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.8619 | 0.872 |  | 2026-12-26 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 54835.0 | 56494.0 | $ | 2026-12-26 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 47263.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 14796.6 | 19652.2 | BTC | 2027-01-01 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 10720.6 | 26076.1 | BTC | 2027-01-01 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | -13781.2 | -20850.5 | BTC | 2027-01-01 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 50.0 | 43.3 | 백분위 | 2027-01-01 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | 4076.0 | -6423.9 | BTC | 2027-01-01 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | -11.53 | -11.5 | % | 2027-01-01 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2417660.0 | 2413558.0 | BTC | 2027-01-01 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (01-01 18:00 ~ 01-02 15:56 KST)

피드 상태: CoinDesk: 0건 (피드 응답 없음) / The Block: 4건 / Cointelegraph: 6건 / 블록미디어: 10건

- [블록미디어] 이란 공습 재개, 유가 다시 100달러 우려⋯증시 전망도 불투명 (01-02 14:17) — https://www.blockmedia.co.kr/archives/1186138?utm_source=general&utm_medium=rss
- [블록미디어] 이란 전쟁 재개, 폴리마켓 62개 계정 44만달러 수익 (01-02 13:57) — https://www.blockmedia.co.kr/archives/1186132?utm_source=general&utm_medium=rss
- [블록미디어] 비트코인 4만7000달러 붕괴⋯미·이스라엘 공습에 이란 “보복 개시”(종합) (01-02 10:23) — https://www.blockmedia.co.kr/archives/1186111?utm_source=general&utm_medium=rss
- [블록미디어] [속보] 비트코인 47K 밑으로, CNN “이란 공습 3~7일 지속될 것” (01-02 10:05) — https://www.blockmedia.co.kr/archives/1186109?utm_source=general&utm_medium=rss
- [블록미디어] [속보] 美 민주당 일각, “트럼프 탄핵해야” 슈머 상원의원 “전쟁 즉시 끝내야, 헌법적 수단 총동원” (01-02 09:57) — https://www.blockmedia.co.kr/archives/1186103?utm_source=general&utm_medium=rss
- [블록미디어] 美·이스라엘 이란 공습 재개⋯비트코인 4만7000달러선 위태 (01-02 08:59) — https://www.blockmedia.co.kr/archives/1186077?utm_source=general&utm_medium=rss
- [블록미디어] [속보] 이란, 이스라엘 향해 미사일 발사 (01-02 08:47) — https://www.blockmedia.co.kr/archives/1186075?utm_source=general&utm_medium=rss
- [블록미디어] [속보] 민주당 원내대표, “이란 전쟁 종식 위한 ‘구속력 있는 법안’ 낼 것” (01-02 08:43) — https://www.blockmedia.co.kr/archives/1186073?utm_source=general&utm_medium=rss
- [블록미디어] [속보] 美, 이란 최고지도자 겨냥–NYT (01-02 08:40) — https://www.blockmedia.co.kr/archives/1186069?utm_source=general&utm_medium=rss
- [블록미디어] [속보] 트럼프, “이란 핵 막기 위해 폭격…역내 에너지 시설 공격 땐 보복” (01-02 08:36) — https://www.blockmedia.co.kr/archives/1186066?utm_source=general&utm_medium=rss
- [The Block] South Korea’s landmark crypto bill stuck in limbo over two major sticking points (01-02 08:01) — https://www.theblock.co/news/regulation/2027-01-01-south-koreas-landmark-crypto-bill-stuck-in-limbo-456105
- [The Block] How crypto VC changed in 2026 and how liquid funds traded in a bear market (01-02 05:04) — https://www.theblock.co/news/deals/2027-01-01-how-crypto-vc-changed-in-2026-and-how-liquid-funds-traded-in-a-bear-market-458126
- [The Block] New year, new Congress poised to crash crypto’s party as Warren, Waters and Brown take charge (01-02 03:01) — https://www.theblock.co/news/regulation/2027-01-01-new-year-new-congress-crash-cryptos-party-warren-waters-brown-take-charge-455986
- [Cointelegraph] Where crypto’s biggest predictions went wrong in 2026 (01-02 02:13) — https://cointelegraph.com/magazine/where-cryptos-biggest-predictions-went-wrong-2026?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin mining difficulty posts first annual decline as AI reshapes the industry (01-02 01:14) — https://cointelegraph.com/magazine/bitcoin-mining-difficulty-posts-first-annual-decline-ai-reshapes-industry?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Prediction market mania: Where do they go from here? (01-02 00:01) — https://www.theblock.co/news/regulation/2027-01-01-prediction-market-mania-where-do-they-go-from-here-455911
- [Cointelegraph] US Bitcoin ETFs post first annual net outflows as investors pull $7.3B (01-01 22:33) — https://cointelegraph.com/news/bitcoin-etfs-2026-first-year-net-sales?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Here’s what happened in crypto today (01-01 22:31) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin starts 2027 below $50K as economist warns of familiar risks (01-01 21:20) — https://cointelegraph.com/markets/bitcoin-starts-2027-50k-analyst-warns-old-macro-risks?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Relay halts services as 2027 kicks off with suspected $11M exploit (01-01 20:43) — https://cointelegraph.com/news/relay-protocol-halts-services-zachxbt-11m-exploit?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound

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

- 옵션 25델타 스큐 (Deribit): 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-29JAN27-36000-P
- 고래비율(근사) (Arkham + Coin Metrics): Arkham 키 없음