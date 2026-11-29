# 코인 데일리 스냅샷

- 수집 시각: 2026-11-29 16:51 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 중립** → BTC 목표 비중 **60%** (전일 판정: 중립)
- 오늘 총점 -1.9 / 3일 평균 6.9 / 오늘 구간 '중립'
- 판정 가능 지표 14/17개 (82%)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | -62.5 |
| 파생·심리 | 30% | 12.5 |
| 밸류에이션 | 25% | 75.0 |
| 매크로 | 15% | -37.5 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +1 | +1 | MVRV Z 0.26 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.844 |
| 수급 | 현물 ETF 순유입 | -2 | -2 | 8거래일 연속 순유출 |
| 수급 | 거래소 순유입(7일) | -2 | -1 | 7일 순유입 분포 100백분위 |
| 수급 | 거래소 보유량(30일) | -1 | -1 | 30일 +1.99% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | +0 | +0 | 7일 +0.2% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +1 | +1 | 3회 평균 0.0044% |
| 파생·심리 | RSI(14) | +2 | +2 | RSI 25.9 |
| 파생·심리 | 롱/숏 비율 | -2 | +0 | 롱/숏 분포 90백분위 |
| 파생·심리 | 미결제약정(OI) | +0 | +0 | OI 7일 -0.2%, 가격 -1.3% |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | -1 | -1 | 50일선 아래 |
| 매크로 | DXY | -1 | -1 | 104.01, 20일 +1.9% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 159.51 |
| 매크로 | CPI·PCE | -1 | -1 | 둔화−재가속 합계 -4 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 24129.5 | 23585.801 | pt | 2026-11-27 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | 1.05 | 1.05 | % | 2026-11-27 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 25932.91 | 25932.91 | pt | 2026-11-27 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 104.01 | 103.67 | pt | 2026-11-27 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 1.93 | 1.93 | % | 2026-11-27 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 159.515 | 159.281 | 엔 | 2026-11-28 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 0.37 | 0.37 | % | 2026-11-28 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 4.08 | 4.02 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-11-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.87 | 2.79 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-11-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.84 | 3.67 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.26 | 3.14 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | -4 | -4 |  | 2026-11-29 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 8.499 | 8.36 | % | 2026-11-29 07:49 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 2.0362 | 2.0727 | 조$ | 2026-11-29 07:49 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | -389.0 | -453.1 | 백만$ | 2026-11-27 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 8거래일 연속 순유출 / 집계 기준일 2026-11-27 |
| B.자금흐름 | IBIT(블랙록) 순유입 | -327.2 | -329.7 | 백만$ | 2026-11-27 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | -2312.6 | -2505.8 | 백만$ | 2026-11-27 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | -8 | -7 | 일 | 2026-11-27 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 59315.85 | 59858.49 | USD | 2026-11-28 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 25.91 | 26.84 |  | 2026-11-28 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | -1.28 | 1.77 | % | 2026-11-28 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.82 | 2.82 | 십억$ | 2026-11-28 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | -0.24 | -3.41 | % | 2026-11-28 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 3.18 | 3.06 | 배 | 2026-11-28 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 90.0 | 60.0 | 백분위 | 2026-11-28 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | 0.0053 | 0.0043 | % | 2026-11-29 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | 0.0044 | 0.003 | % | 2026-11-29 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 54.56 | 52.6 |  | 2026-11-29 07:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-25DEC26-52000-P |
| D.온체인 | MVRV Z-Score | 0.2638 | 0.2298 |  | 2026-11-22 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.8436 | 0.8289 |  | 2026-11-22 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 70333.0 | 72149.0 | $ | 2026-11-22 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 59333.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 20670.6 | 24134.2 | BTC | 2026-11-28 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 16895.4 | 25357.9 | BTC | 2026-11-28 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | 12293.1 | -3507.5 | BTC | 2026-11-28 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 100.0 | 77.8 | 백분위 | 2026-11-28 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | 3775.2 | -1223.7 | BTC | 2026-11-28 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | 1.99 | 0.97 | % | 2026-11-28 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2713341.0 | 2709426.0 | BTC | 2026-11-28 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (11-28 18:00 ~ 11-29 16:51 KST)

피드 상태: CoinDesk: 5건 / The Block: 3건 / Cointelegraph: 3건 / 블록미디어: 10건

- [블록미디어] 블룸버그 “미국 비트코인 보유자 5000만명…ETF 투자자의 2.5배” (11-29 13:03) — https://www.blockmedia.co.kr/archives/1171880?utm_source=general&utm_medium=rss
- [블록미디어] 바이낸스, SK하이닉스 주식 토큰 배당금 재투자 지원 (11-29 12:30) — https://www.blockmedia.co.kr/archives/1171873?utm_source=general&utm_medium=rss
- [블록미디어] 바이낸스, 비트코인 7500개 SAFU서 회수…5억달러 USDC 투입 (11-29 11:32) — https://www.blockmedia.co.kr/archives/1171871?utm_source=general&utm_medium=rss
- [블록미디어] 지캐시 한 달 새 반토막…고점 대비 54% 하락 (11-29 10:40) — https://www.blockmedia.co.kr/archives/1171869?utm_source=general&utm_medium=rss
- [블록미디어] 트럼프 WLFI · USD1에 무슨 일? 가격 급락에 상폐 주장까지 (11-29 09:53) — https://www.blockmedia.co.kr/archives/1171863?utm_source=general&utm_medium=rss
- [블록미디어] 고점 대비 90% 빠진 헤데라…2030년 반등 가능성은 (11-29 09:36) — https://www.blockmedia.co.kr/archives/1171845?utm_source=general&utm_medium=rss
- [블록미디어] 러시아 벤처투자자, 2017년 테더 투자…지분 수십억달러 (11-29 08:56) — https://www.blockmedia.co.kr/archives/1171844?utm_source=general&utm_medium=rss
- [블록미디어] 실물자산 토큰화 400억달러 육박…주식·금·ETF로 영역 확장 (11-29 08:32) — https://www.blockmedia.co.kr/archives/1171843?utm_source=general&utm_medium=rss
- [블록미디어] 클로드 AI, 사용자 작업물 임의 수정 논란…검열 의혹 확산 (11-29 08:11) — https://www.blockmedia.co.kr/archives/1171840?utm_source=general&utm_medium=rss
- [블록미디어] 비트코인 ETF, 11월 57억달러 유출…월간 최대(종합) (11-29 07:36) — https://www.blockmedia.co.kr/archives/1171838?utm_source=general&utm_medium=rss
- [The Block] Russian venture capitalist revealed as multibillion-dollar stakeholder in Tether: FT (11-29 07:09) — https://www.theblock.co/news/business/2026-11-28-russian-venture-capitalist-revealed-as-multibillion-dollar-stakeholder-in-tether-ft-447607
- [The Block] WLFI plunges to record low as Trump-backed project props up loan on protocol co-founded by its CTO (11-29 05:33) — https://www.theblock.co/news/defi/2026-11-28-wlfi-plunges-to-record-low-as-trump-backed-project-props-up-loan-on-protocol-co-founded-by-its-cto-447602
- [CoinDesk] Latvia's central bank pushes back on bitcoin reserve plans, takes cautious line on tokenization (11-29 04:06) — https://www.coindesk.com/business/2026/11/28/latvia-s-central-bank-pushes-back-on-bitcoin-reserve-plans-takes-cautious-line-on-tokenization
- [CoinDesk] Tether adds $10 million in Bitdeer stock after holding through an 87% drop (11-29 01:01) — https://www.coindesk.com/business/2026/11/28/tether-adds-usd10-million-in-bitdeer-stock-after-holding-through-an-87-drop
- [The Block] CZ says Netflix’s ‘The Altruists’ is ‘basically defamation,’ says he is talking to lawyers (11-29 00:16) — https://www.theblock.co/news/business/2026-11-28-cz-says-netflixs-the-altruists-is-basically-defamation-says-he-is-talking-to-lawyers-447599
- [CoinDesk] Bybit’s $1.4 billion hack postmortem is ready. You won’t get to see it. (11-28 23:00) — https://www.coindesk.com/business/2026/11/28/bybit-s-usd1-4-billion-hack-postmortem-is-ready-you-won-t-get-to-see-it
- [Cointelegraph] Here’s what happened in crypto today (11-28 22:55) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Justin Sun calls for Trump family-linked WLFI token to be delisted (11-28 22:28) — https://cointelegraph.com/news/justin-sun-calls-for-trump-family-linked-wlfi-token-to-be-delisted?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [CoinDesk] Bitcoin not delivering: The bear market has digital asset veteran questioning BTC's value (11-28 22:02) — https://www.coindesk.com/markets/2026/11/28/bitcoin-not-delivering-the-bear-market-has-digital-asset-veteran-questioning-btc-s-value
- [Cointelegraph] ASEAN+3 agrees on initiative to explore crypto payments cooperation (11-28 19:31) — https://cointelegraph.com/news/asean3-agrees-on-initiative-to-explore-crypto-payments-cooperation?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [CoinDesk] Trump-linked crypto token WLFI plunges 50% to record lows (11-28 18:32) — https://www.coindesk.com/markets/2026/11/28/trump-linked-crypto-token-wlfi-plunges-over-50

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

- 옵션 25델타 스큐 (Deribit): 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-25DEC26-52000-P
- 고래비율(근사) (Arkham + Coin Metrics): Arkham 키 없음