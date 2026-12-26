# 코인 데일리 스냅샷

- 수집 시각: 2026-12-26 15:29 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 매수** → BTC 목표 비중 **80%** (전일 판정: 매수)
- 오늘 총점 47.5 / 3일 평균 42.5 / 오늘 구간 '매수'
- 판정 가능 지표 14/17개 (82%)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | 37.5 |
| 파생·심리 | 30% | 37.5 |
| 밸류에이션 | 25% | 100.0 |
| 매크로 | 15% | 0.0 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +2 | +2 | MVRV Z -0.09 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.810 |
| 수급 | 현물 ETF 순유입 | +1 | -1 | 5일 합 +20백만$ |
| 수급 | 거래소 순유입(7일) | +1 | +1 | 7일 순유입 분포 18백분위 |
| 수급 | 거래소 보유량(30일) | +1 | +1 | 30일 -11.88% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | +0 | +1 | 7일 -0.9% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +1 | +1 | 3회 평균 0.0015% |
| 파생·심리 | RSI(14) | +0 | +0 | RSI 49.2 |
| 파생·심리 | 롱/숏 비율 | +2 | +2 | 롱/숏 분포 10백분위 |
| 파생·심리 | 미결제약정(OI) | +0 | +0 | OI 7일 +5.5%, 가격 +9.1% |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | +1 | +1 | 50일선 위 |
| 매크로 | DXY | -1 | -1 | 106.06, 20일 +2.3% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 161.81 |
| 매크로 | CPI·PCE | +0 | +0 | 둔화−재가속 합계 +0 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 25187.15 | 25028.961 | pt | 2026-12-24 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | 3.14 | 3.14 | % | 2026-12-24 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 24857.4 | 24857.4 | pt | 2026-12-24 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 106.06 | 106.37 | pt | 2026-12-24 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 2.31 | 2.31 | % | 2026-12-24 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 161.809 | 161.609 | 엔 | 2026-12-24 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | -0.21 | 0.17 | % | 2026-12-24 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 3.73 | 4.08 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.93 | 2.87 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.75 | 3.9 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-12-23 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.41 | 3.32 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-12-23 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | 0 | 0 |  | 2026-12-26 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 9.522 | 9.255 | % | 2026-12-26 06:23 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.7828 | 1.8323 | 조$ | 2026-12-26 06:23 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | 281.7 | 19.8 | 백만$ | 2026-12-24 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 2거래일 연속 순유입 / 집계 기준일 2026-12-24 |
| B.자금흐름 | IBIT(블랙록) 순유입 | 135.7 | 58.7 | 백만$ | 2026-12-24 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | 20.0 | -351.1 | 백만$ | 2026-12-24 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | 2 | 1 | 일 | 2026-12-24 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 49873.28 | 49181.35 | USD | 2026-12-25 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 49.19 | 47.39 |  | 2026-12-25 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | 9.14 | 9.85 | % | 2026-12-25 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.39 | 2.43 | 십억$ | 2026-12-25 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | 5.52 | 11.48 | % | 2026-12-25 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 1.51 | 1.41 | 배 | 2026-12-25 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 10.0 | 6.7 | 백분위 | 2026-12-25 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | 0.0042 | 0.0026 | % | 2026-12-26 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | 0.0015 | 0.0051 | % | 2026-12-26 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 61.89 | 63.5 |  | 2026-12-26 06:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-29JAN27-39000-C |
| D.온체인 | MVRV Z-Score | -0.0877 | -0.1304 |  | 2026-12-19 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.8105 | 0.7874 |  | 2026-12-19 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 61556.0 | 62503.0 | $ | 2026-12-19 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 49891.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 12444.5 | 24324.1 | BTC | 2026-12-25 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 15437.8 | 63224.5 | BTC | 2026-12-25 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | -104594.5 | -187203.0 | BTC | 2026-12-25 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 17.8 | 15.6 | 백분위 | 2026-12-25 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | -2993.3 | -38900.4 | BTC | 2026-12-25 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | -11.88 | -11.68 | % | 2026-12-25 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2390360.0 | 2393157.0 | BTC | 2026-12-25 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-25 18:00 ~ 12-26 15:29 KST)

피드 상태: CoinDesk: 0건 (피드 응답 없음) / The Block: 2건 / Cointelegraph: 6건 / 블록미디어: 10건

- [블록미디어] 북한 해커, 美 AI 총동원⋯바이낸스 임원도 당해, 피해자 심리분석도 했다 (12-26 13:19) — https://www.blockmedia.co.kr/archives/1183862?utm_source=general&utm_medium=rss
- [블록미디어] 베니스토큰(VVV)에 위믹스의 ‘위험한 향기’가…주주와 코인 홀더 이해상충 (12-26 10:55) — https://www.blockmedia.co.kr/archives/1183840?utm_source=general&utm_medium=rss
- [블록미디어] 리플이 관리하는 XRP 308억개 소각 제안⋯탈중앙 전환-재산권 침해 논란(종합) (12-26 10:11) — https://www.blockmedia.co.kr/archives/1183831?utm_source=general&utm_medium=rss
- [블록미디어] [속보] “AI로 XRP 소각 프로그램 만들었다” (12-26 09:59) — https://www.blockmedia.co.kr/archives/1183827?utm_source=general&utm_medium=rss
- [블록미디어] [속보] XRP 탈중앙화 전환 vs 재산권 침해 논란 (12-26 09:53) — https://www.blockmedia.co.kr/archives/1183825?utm_source=general&utm_medium=rss
- [블록미디어] [속보] XRP 308억개 소각, 리플 동의 없이 검증인 투표로 가능 (12-26 09:47) — https://www.blockmedia.co.kr/archives/1183823?utm_source=general&utm_medium=rss
- [블록미디어] [속보] “엑스알피 308억개 소각하자” 파격 제안 나왔다 (12-26 09:40) — https://www.blockmedia.co.kr/archives/1183819?utm_source=general&utm_medium=rss
- [블록미디어] 비트코인 5만달러선 등락, ‘산타 랠리로 바닥 확인’ 찬반 의견 팽팽 (12-26 08:46) — https://www.blockmedia.co.kr/archives/1183810?utm_source=general&utm_medium=rss
- [블록미디어] AI 시대, 누가 누구를 어떻게 통제하나? 2027년 새해 추천 도서 리스트 (12-26 08:30) — https://www.blockmedia.co.kr/archives/1183808?utm_source=general&utm_medium=rss
- [블록미디어] [속보]비트코인 5만 달러 회복 (12-26 07:10) — https://www.blockmedia.co.kr/archives/1183801?utm_source=general&utm_medium=rss
- [Cointelegraph] Lido operator Launchnodes to exit Ethereum validators following security breach (12-26 06:50) — https://cointelegraph.com/news/lido-operator-launchnodes-exit-ethereum-validators-security-breach?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Crypto’s 12 biggest stories of 2026: From bitcoin’s bear market to Strategy’s BTC sales, tokenized stocks and the $6.3 billion Binance hack (12-26 04:01) — https://www.theblock.co/news/markets/2026-12-25-cryptos-12-biggest-stories-of-2026-from-bitcoins-bear-market-to-strategys-btc-sales-tokenized-stocks-and-the-6-3-billion-binance-hack-447061
- [Cointelegraph] Bitcoin went mainstream, but can it stay revolutionary? (12-26 03:00) — https://cointelegraph.com/magazine/bitcoin-went-mainstream-but-can-it-stay-revolutionary?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin taps $50K, but Glassnode warns the market bottom may not be in (12-26 01:04) — https://cointelegraph.com/markets/bitcoin-taps-50k-glassnode-warns-market-bottom-may-not-be-in?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Crypto DATs in 2026: A year of reckoning and changing business models (12-26 00:01) — https://www.theblock.co/news/ecosystems/2026-12-25-crypto-dats-in-2026-a-year-of-reckoning-and-changing-business-models-455765
- [Cointelegraph] Here’s what happened in crypto today (12-25 22:33) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Coinbase confirms exploit on Christmas, says user funds safe (12-25 22:31) — https://cointelegraph.com/news/coinbase-christmas-day-exploit-user-funds-safe?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin taps $50K for first time in 2 weeks as Santa rally holds (12-25 18:42) — https://cointelegraph.com/markets/bitcoin-taps-50k-first-time-two-weeks-btc-price-santa-rally-holds?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound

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