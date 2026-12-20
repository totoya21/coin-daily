# 코인 데일리 스냅샷

- 수집 시각: 2026-12-20 14:30 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 매수** → BTC 목표 비중 **80%** (전일 판정: 매수)
- 오늘 총점 41.9 / 3일 평균 31.9 / 오늘 구간 '매수'
- 판정 가능 지표 14/17개 (82%)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | 25.0 |
| 파생·심리 | 30% | 50.0 |
| 밸류에이션 | 25% | 100.0 |
| 매크로 | 15% | -37.5 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +2 | +2 | MVRV Z -0.10 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.777 |
| 수급 | 현물 ETF 순유입 | -1 | -2 | 5일 합 -902백만$ |
| 수급 | 거래소 순유입(7일) | +2 | +0 | 7일 순유입 분포 10백분위 |
| 수급 | 거래소 보유량(30일) | +1 | +1 | 30일 -11.99% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | +0 | +0 | 7일 +0.2% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +1 | +1 | 3회 평균 0.0047% |
| 파생·심리 | RSI(14) | +1 | +1 | RSI 37.9 |
| 파생·심리 | 롱/숏 비율 | +2 | +0 | 롱/숏 분포 7백분위 |
| 파생·심리 | 미결제약정(OI) | +0 | +0 | OI 7일 -4.8%, 가격 -1.2% |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | -1 | -1 | 50일선 아래 |
| 매크로 | DXY | -1 | -1 | 106.29, 20일 +2.3% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 161.50 |
| 매크로 | CPI·PCE | -1 | -1 | 둔화−재가속 합계 -2 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 24888.18 | 24420.18 | pt | 2026-12-18 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | 5.51 | 5.51 | % | 2026-12-18 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 25028.0 | 25028.0 | pt | 2026-12-18 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 106.29 | 106.05 | pt | 2026-12-18 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 2.3 | 2.3 | % | 2026-12-18 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 161.496 | 162.144 | 엔 | 2026-12-18 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | -0.04 | -0.04 | % | 2026-12-18 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 3.73 | 4.08 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.93 | 2.87 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.84 | 3.67 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.26 | 3.14 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | -2 | -2 |  | 2026-12-20 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 9.707 | 9.606 | % | 2026-12-20 05:28 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.7515 | 1.7707 | 조$ | 2026-12-20 05:28 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | 12.6 | -89.4 | 백만$ | 2026-12-18 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 1거래일 연속 순유입 / 집계 기준일 2026-12-18 |
| B.자금흐름 | IBIT(블랙록) 순유입 | 18.6 | -36.4 | 백만$ | 2026-12-18 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | -902.3 | -1112.1 | 백만$ | 2026-12-18 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | 1 | -6 | 일 | 2026-12-18 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 47045.29 | 45696.65 | USD | 2026-12-19 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 37.86 | 33.35 |  | 2026-12-19 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | -1.18 | -2.64 | % | 2026-12-19 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.18 | 2.26 | 십억$ | 2026-12-19 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | -4.83 | -4.26 | % | 2026-12-19 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 1.88 | 1.9 | 배 | 2026-12-19 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 6.7 | 36.7 | 백분위 | 2026-12-19 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | 0.0047 | 0.0041 | % | 2026-12-20 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | 0.0047 | 0.0029 | % | 2026-12-20 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 68.59 | 67.31 |  | 2026-12-20 05:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-29JAN27-36000-P |
| D.온체인 | MVRV Z-Score | -0.1048 | -0.1081 |  | 2026-12-13 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.7772 | 0.7749 |  | 2026-12-13 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 60564.0 | 59014.0 | $ | 2026-12-13 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 47070.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 7682.4 | 22253.2 | BTC | 2026-12-19 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 9019.8 | 87010.9 | BTC | 2026-12-19 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | -112183.0 | -23571.9 | BTC | 2026-12-19 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 10.0 | 37.8 | 백분위 | 2026-12-19 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | -1337.4 | -64757.8 | BTC | 2026-12-19 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | -11.99 | -12.0 | % | 2026-12-19 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2385149.0 | 2386245.0 | BTC | 2026-12-19 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-19 18:00 ~ 12-20 14:30 KST)

피드 상태: CoinDesk: 0건 (피드 응답 없음) / The Block: 3건 / Cointelegraph: 0건 / 블록미디어: 10건

- [블록미디어] 오픈AI, 밀레니엄 난제 또 풀었나…”버치·스위너턴다이어 추측 핵심 명제 증명” (12-20 13:46) — https://www.blockmedia.co.kr/archives/1181566?utm_source=general&utm_medium=rss
- [The Block] Canton Network activates post-quantum signatures 11 days after fast-tracking rollout (12-20 08:08) — https://www.theblock.co/news/ecosystems/2026-12-19-canton-network-activates-post-quantum-signatures-11-days-after-fast-tracking-rollout-456221
- [블록미디어] 사토시 추정 110만BTC⋯동결 놓고 논쟁 (12-20 06:50) — https://www.blockmedia.co.kr/archives/1181564?utm_source=general&utm_medium=rss
- [The Block] Audited DeFi protocols Panoptic and EVAA lose over $1.5 million in separate exploits (12-20 06:47) — https://www.theblock.co/news/defi/2026-12-19-audited-defi-protocols-panoptic-and-evaa-lose-over-1-5-million-in-separate-exploits-456225
- [블록미디어] [뉴욕 코인시황] 미 증시 반등·ETF 순유입…비트코인 4만7000달러 회복 (12-20 06:29) — https://www.blockmedia.co.kr/archives/1181561?utm_source=general&utm_medium=rss
- [블록미디어] 미 PCE·GDP 발표 뒤 비트코인 파생상품 잇단 만기 (12-20 05:58) — https://www.blockmedia.co.kr/archives/1181558?utm_source=general&utm_medium=rss
- [블록미디어] 맥글론 “S&P500 20% 하락세 길어지면 비트코인 1만달러 가능”(종합) (12-20 05:45) — https://www.blockmedia.co.kr/archives/1181556?utm_source=general&utm_medium=rss
- [블록미디어] 젠슨 황 복귀, 엿새 사이 무슨 일이 있었나 (12-20 05:34) — https://www.blockmedia.co.kr/archives/1181554?utm_source=general&utm_medium=rss
- [블록미디어] 오픈AI·앤트로픽·구글서 AI 안전 인력 최소 24명 떠나 (12-20 05:19) — https://www.blockmedia.co.kr/archives/1181552?utm_source=general&utm_medium=rss
- [블록미디어] BTC·금 하락에 흔들리는 테더 준비금…“초과분 60억달러 유지”(종합) (12-20 05:08) — https://www.blockmedia.co.kr/archives/1181550?utm_source=general&utm_medium=rss
- [블록미디어] 엑스알피 0.79달러⋯0.80달러 회복이 첫 관문 (12-20 04:47) — https://www.blockmedia.co.kr/archives/1181548?utm_source=general&utm_medium=rss
- [블록미디어] 미국 디지털자산주 20곳, 올해 낙폭 중간값 45% (12-20 04:30) — https://www.blockmedia.co.kr/archives/1181546?utm_source=general&utm_medium=rss
- [The Block] Gala Games hacker nets $4.5 million in exploit that researcher links to recent Fusionist attack (12-20 03:32) — https://www.theblock.co/news/defi/2026-12-19-gala-games-hacker-nets-4-5-million-in-exploit-that-researcher-links-to-recent-fusionist-attack-456215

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