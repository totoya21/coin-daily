# 코인 데일리 스냅샷

- 수집 시각: 2026-12-28 16:14 KST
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
| 밸류에이션 | MVRV Z | +2 | +2 | MVRV Z -0.15 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.781 |
| 수급 | 현물 ETF 순유입 | +1 | +1 | 5일 합 +20백만$ |
| 수급 | 거래소 순유입(7일) | +1 | +1 | 7일 순유입 분포 20백분위 |
| 수급 | 거래소 보유량(30일) | +1 | +1 | 30일 -11.86% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | +1 | +0 | 7일 -3.4% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +1 | +1 | 3회 평균 0.0009% |
| 파생·심리 | RSI(14) | +0 | +0 | RSI 47.6 |
| 파생·심리 | 롱/숏 비율 | +1 | +2 | 롱/숏 분포 20백분위 |
| 파생·심리 | 미결제약정(OI) | +0 | +0 | OI 7일 +9.2%, 가격 +6.1% |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | +1 | +1 | 50일선 위 |
| 매크로 | DXY | -1 | -1 | 106.27, 20일 +2.2% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 162.52 |
| 매크로 | CPI·PCE | +0 | +0 | 둔화−재가속 합계 +0 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 25187.15 | 25028.961 | pt | 2026-12-24 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | 3.14 | 3.14 | % | 2026-12-24 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 24857.4 | 24857.4 | pt | 2026-12-24 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 106.274 | 106.06 | pt | 2026-12-28 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 2.18 | 2.31 | % | 2026-12-28 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 162.522 | 161.809 | 엔 | 2026-12-28 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 0.64 | -0.21 | % | 2026-12-28 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 3.73 | 4.08 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.93 | 2.87 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.75 | 3.9 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-12-23 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.41 | 3.32 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-12-23 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | 0 | 0 |  | 2026-12-28 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 9.647 | 9.476 | % | 2026-12-28 07:11 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.7526 | 1.7911 | 조$ | 2026-12-28 07:11 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | 281.7 | 19.8 | 백만$ | 2026-12-24 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 2거래일 연속 순유입 / 집계 기준일 2026-12-24 |
| B.자금흐름 | IBIT(블랙록) 순유입 | 135.7 | 58.7 | 백만$ | 2026-12-24 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | 20.0 | 20.0 | 백만$ | 2026-12-24 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | 2 | 2 | 일 | 2026-12-24 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 49249.08 | 49303.86 | USD | 2026-12-27 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 47.6 | 47.74 |  | 2026-12-27 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | 6.13 | 4.8 | % | 2026-12-27 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.39 | 2.46 | 십억$ | 2026-12-27 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | 9.21 | 12.02 | % | 2026-12-27 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 1.81 | 1.44 | 배 | 2026-12-27 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 20.0 | 10.0 | 백분위 | 2026-12-27 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | 0.0023 | -0.003 | % | 2026-12-28 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | 0.0009 | 0.0008 | % | 2026-12-28 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 64.41 | 61.44 |  | 2026-12-28 07:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-29JAN27-39000-C |
| D.온체인 | MVRV Z-Score | -0.1507 | -0.1101 |  | 2026-12-21 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.7807 | 0.8005 |  | 2026-12-21 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 62971.0 | 61546.0 | $ | 2026-12-21 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 49161.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 8910.6 | 8707.8 | BTC | 2026-12-27 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 11559.1 | 8449.4 | BTC | 2026-12-27 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | -95571.7 | -95730.6 | BTC | 2026-12-27 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 20.0 | 18.9 | 백분위 | 2026-12-27 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | -2648.5 | 258.4 | BTC | 2026-12-27 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | -11.86 | -11.8 | % | 2026-12-27 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2388065.0 | 2390671.0 | BTC | 2026-12-27 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-27 18:00 ~ 12-28 16:14 KST)

피드 상태: CoinDesk: 0건 (피드 응답 없음) / The Block: 4건 / Cointelegraph: 7건 / 블록미디어: 10건

- [The Block] Mt. Gox moves $1.66 billion worth of bitcoin to fresh wallets after six-month pause (12-28 16:01) — https://www.theblock.co/news/business/2026-12-28-mt-gox-moves-bitcoin-to-fresh-wallets-457896
- [블록미디어] 수이 기반 디앱 줄줄이 사업 철수⋯예치자산 94% 급감 ‘터보스’ 문 닫는다 (12-28 16:00) — https://www.blockmedia.co.kr/archives/1184133?utm_source=general&utm_medium=rss
- [Cointelegraph] Here’s what happened in crypto today (12-28 15:00) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 대출 갚으려 이더리움 대량 매도한 고래, 1800만달러 ‘폭풍 매수’ (12-28 15:00) — https://www.blockmedia.co.kr/archives/1184145?utm_source=general&utm_medium=rss
- [블록미디어] [2026 결산] 비트코인 15만~25만달러 전망 줄줄이 빗나가⋯주요 리서치 성적표는 (12-28 15:00) — https://www.blockmedia.co.kr/archives/1184118?utm_source=general&utm_medium=rss
- [블록미디어] 비트코인 팔고 이더리움 사는 고래…한 달 새 1980만달러 어치 ETH로 교환 (12-28 14:30) — https://www.blockmedia.co.kr/archives/1184153?utm_source=general&utm_medium=rss
- [Cointelegraph] No ‘Merry Christmas’ for crypto as holiday hacks hit record high (12-28 13:50) — https://cointelegraph.com/news/no-merry-christmas-for-crypto-as-holiday-hacks-hit-record-high?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] ‘해킹 협박’ 고팍스, 한 달여 만에 가상자산 입출금 재개…매매는 아직 (12-28 13:40) — https://www.blockmedia.co.kr/archives/1184140?utm_source=general&utm_medium=rss
- [블록미디어] 블랙록 비트코인 ETF 공매도 ‘역대 최대’…비트코인 5만달러 회복 시험대 (12-28 13:30) — https://www.blockmedia.co.kr/archives/1184121?utm_source=general&utm_medium=rss
- [블록미디어] 디지털엑스 “비트코인, 60% 급락에도 내년 우위 지속…변수는 금리·AI” (12-28 13:00) — https://www.blockmedia.co.kr/archives/1184103?utm_source=general&utm_medium=rss
- [Cointelegraph] Bitcoin slips to $48.5K as Christmas rally loses steam again (12-28 12:28) — https://cointelegraph.com/markets/bitcoin-slips-to-485k-as-christmas-rally-loses-steam?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] “비트코인 15만달러 간다더니”⋯드래곤플라이 파트너, 올해 전망 실패 인정 (12-28 12:00) — https://www.blockmedia.co.kr/archives/1184096?utm_source=general&utm_medium=rss
- [블록미디어] 비트코인 채굴 난이도 17년 만에 첫 연간 하락⋯채굴업체들 AI로 사업 전환 영향 (종합) (12-28 11:45) — https://www.blockmedia.co.kr/archives/1184089?utm_source=general&utm_medium=rss
- [블록미디어] 바이낸스 내 이더리움 비중 10개월 만 최고 수준…한 달 새 21.6%↑ (12-28 11:30) — https://www.blockmedia.co.kr/archives/1184080?utm_source=general&utm_medium=rss
- [The Block] Israeli officer indicted for Iran strike Polymarket bets also wagered on Yemen strike 23 minutes before public warning (12-28 11:09) — https://www.theblock.co/news/regulation/2026-12-27-israeli-officer-polymarket-bets-457888
- [Cointelegraph] Coinbase’s Christmas exploit, Bitcoin’s Santa rally: Hodler’s Digest (12-28 10:41) — https://cointelegraph.com/magazine/coinbases-christmas-exploit-bitcoins-santa-rally-hodlers-digest?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Bitcoin mining difficulty drops 5.9%, making 2026 its first down year ever (12-28 06:20) — https://www.theblock.co/news/ecosystems/2026-12-27-bitcoin-mining-difficulty-drops-5-9-making-2026-its-first-down-year-ever-457880
- [The Block] Bitcoin ETFs see $282 million Christmas Eve rebound while Zcash’s fund takes the crown (12-28 03:59) — https://www.theblock.co/news/markets/2026-12-27-bitcoin-etfs-see-282-million-christmas-eve-rebound-while-zcashs-fund-takes-the-crown-457874
- [Cointelegraph] The $10B question: Where is crypto safe after 2026? (12-28 03:00) — https://cointelegraph.com/magazine/the-10b-question-where-crypto-safe-after-2026?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] The West is building walls. Build your plan B first (12-27 23:00) — https://cointelegraph.com/opinion/west-is-building-walls-build-your-plan-b-first?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin’s government adoption came with a hefty price tag in 2026 (12-27 21:00) — https://cointelegraph.com/magazine/bitcoins-government-adoption-hefty-price-tag-2026?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound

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