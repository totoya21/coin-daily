# 코인 데일리 스냅샷

- 수집 시각: 2027-01-01 16:29 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 매수** → BTC 목표 비중 **80%** (전일 판정: 매수)
- 오늘 총점 20.0 / 3일 평균 35.0 / 오늘 구간 '매수'
- 판정 가능 지표 14/17개 (82%)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | 25.0 |
| 파생·심리 | 30% | 12.5 |
| 밸류에이션 | 25% | 50.0 |
| 매크로 | 15% | -25.0 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +1 | +2 | MVRV Z 0.01 |
| 밸류에이션 | 가격÷STH-RP | +1 | +1 | 가격÷STH-RP 0.872 |
| 수급 | 현물 ETF 순유입 | +1 | +1 | 5일 합 +490백만$ |
| 수급 | 거래소 순유입(7일) | +0 | +1 | 7일 순유입 분포 43백분위 |
| 수급 | 거래소 보유량(30일) | +1 | +1 | 30일 -11.50% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | +0 | +1 | 7일 +0.3% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +1 | +1 | 3회 평균 0.0053% |
| 파생·심리 | RSI(14) | +0 | +0 | RSI 48.4 |
| 파생·심리 | 롱/숏 비율 | +0 | +2 | 롱/숏 분포 43백분위 |
| 파생·심리 | 미결제약정(OI) | +0 | +0 | OI 7일 -1.0%, 가격 +0.3% |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | -1 | -1 | 50일선 아래 |
| 매크로 | DXY | -1 | -1 | 107.44, 20일 +2.5% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 162.55 |
| 매크로 | CPI·PCE | +0 | +0 | 둔화−재가속 합계 +0 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 24493.17 | 24729.82 | pt | 2026-12-31 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | -2.14 | -0.07 | % | 2026-12-31 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 24728.23 | 24766.86 | pt | 2026-12-31 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 107.44 | 107.0 | pt | 2026-12-31 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 2.48 | 2.11 | % | 2026-12-31 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 162.55 | 162.427 | 엔 | 2027-01-01 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 0.46 | 0.51 | % | 2027-01-01 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 3.73 | 4.08 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.93 | 2.87 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.75 | 3.9 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-12-23 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.41 | 3.32 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-12-23 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | 0 | 0 |  | 2027-01-01 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 9.28 | 9.067 | % | 2027-01-01 07:27 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.819 | 1.8611 | 조$ | 2027-01-01 07:27 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | 53.1 | -12.6 | 백만$ | 2026-12-30 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 1거래일 연속 순유입 / 집계 기준일 2026-12-30 |
| B.자금흐름 | IBIT(블랙록) 순유입 | -8.7 | -14.1 | 백만$ | 2026-12-30 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | 489.9 | 359.4 | 백만$ | 2026-12-30 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | 1 | -1 | 일 | 2026-12-30 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 49315.76 | 49949.03 | USD | 2026-12-31 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 48.43 | 50.32 |  | 2026-12-31 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | 0.27 | 6.27 | % | 2026-12-31 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.4 | 2.44 | 십억$ | 2026-12-31 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | -0.97 | 3.55 | % | 2026-12-31 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 2.09 | 1.49 | 배 | 2026-12-31 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 43.3 | 10.0 | 백분위 | 2026-12-31 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | 0.0042 | 0.01 | % | 2027-01-01 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | 0.0053 | 0.0038 | % | 2027-01-01 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 58.94 | 58.3 |  | 2027-01-01 07:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-29JAN27-39000-C |
| D.온체인 | MVRV Z-Score | 0.0137 | -0.0062 |  | 2026-12-25 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.872 | 0.8614 |  | 2026-12-25 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 56494.0 | 57875.0 | $ | 2026-12-25 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 49263.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 19652.2 | 17457.9 | BTC | 2026-12-31 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 26076.1 | 20496.9 | BTC | 2026-12-31 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | -20850.5 | -53327.0 | BTC | 2026-12-31 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 43.3 | 24.4 | 백분위 | 2026-12-31 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | -6423.9 | -3039.0 | BTC | 2026-12-31 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | -11.5 | -11.13 | % | 2026-12-31 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2413558.0 | 2418675.0 | BTC | 2026-12-31 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-31 18:00 ~ 01-01 16:29 KST)

피드 상태: CoinDesk: 0건 (피드 응답 없음) / The Block: 8건 / Cointelegraph: 7건 / 블록미디어: 10건

- [The Block] Fake Android VPN app gives hackers access to crypto wallet private keys: Kaspersky (12-31 23:54) — https://www.theblock.co/news/ecosystems/2026-12-31-fake-android-vpn-app-gives-hackers-access-to-crypto-wallet-private-keys-kaspersky-458087
- [The Block] Bittensor developers failed to apply security fix before 229,000 TAO theft, foundation says (12-31 23:37) — https://www.theblock.co/news/ecosystems/2026-12-31-bittensor-developers-failed-to-apply-security-fix-before-229000-tao-theft-foundation-says-458084
- [Cointelegraph] Here’s what happened in crypto today (12-31 23:10) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] A serial hacker? Bittensor attacker’s wallets linked to 19 incidents (12-31 21:40) — https://cointelegraph.com/news/bittensor-exploit-points-serial-hacker-19-incidents?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Latvia draws Polish firms seeking crypto licenses amid MiCA deadlock (12-31 21:30) — https://cointelegraph.com/news/latvia-crypto-license-hub-poland-mica-deadlock?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin active addresses fall 11% in a week to lowest since 2019 (12-31 19:25) — https://cointelegraph.com/markets/bitcoin-active-addresses-fall-2019-levels-return?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Cambodia detains North Korean man over fraud, money laundering charges linked to $1.2 billion in bitcoin transfers: report (12-31 18:13) — https://www.theblock.co/news/regulation/2026-12-31-cambodia-detains-north-korean-man-bitcoin-458079
- [블록미디어] 템플턴의 14가지 예측, “사토시 정체 밝혀진다” (01-01 15:53) — https://www.blockmedia.co.kr/archives/1185941?utm_source=general&utm_medium=rss
- [블록미디어] 미국 증시 새해에도 달릴까? S&P500 최대 9000포인트 전망 (01-01 12:38) — https://www.blockmedia.co.kr/archives/1185898?utm_source=general&utm_medium=rss
- [블록미디어] 미국 경제 견조하지만 위험 상존…인플레가 최대 변수 (01-01 11:21) — https://www.blockmedia.co.kr/archives/1185896?utm_source=general&utm_medium=rss
- [블록미디어] “침체와 과열 공존하는 2027년… ‘상방 블랙스완’과 채권 ‘숨구멍’으로 생존하라” (01-01 09:55) — https://www.blockmedia.co.kr/archives/1185884?utm_source=general&utm_medium=rss
- [블록미디어] 2027년 시장을 놀라게 할 10가지 사건 (01-01 09:19) — https://www.blockmedia.co.kr/archives/1185864?utm_source=general&utm_medium=rss
- [블록미디어] “캐나다 정부, 비상 현금 챙겨라” 은행으로 달려간 사람들 (01-01 08:41) — https://www.blockmedia.co.kr/archives/1185861?utm_source=general&utm_medium=rss
- [The Block] Crypto VC funding fell 40% in 2026, with fewer but larger deals (01-01 07:32) — https://www.theblock.co/news/deals/2026-12-31-crypto-vc-funding-fell-40-in-2026-with-fewer-but-larger-deals-458118
- [블록미디어] [뉴욕 금·채권·달러] 미 국채금리 5.2% 급등…달러 11년 만에 최대 상승 (01-01 06:51) — https://www.blockmedia.co.kr/archives/1185852?utm_source=general&utm_medium=rss
- [블록미디어] [뉴욕증시 마감] 이란 공습 우려에 나흘째 하락…S&P500 연간 6% 하회 (01-01 06:13) — https://www.blockmedia.co.kr/archives/1185845?utm_source=general&utm_medium=rss
- [블록미디어] [뉴욕 코인시황/마감] 비트코인 5만달러 돌파 후 반락…양자 대책에 숏스퀴즈 (01-01 06:06) — https://www.blockmedia.co.kr/archives/1185842?utm_source=general&utm_medium=rss
- [블록미디어] 미 FCC, 스페이스X 이어 스타클라우드 우주 데이터센터 승인 (01-01 05:22) — https://www.blockmedia.co.kr/archives/1185835?utm_source=general&utm_medium=rss
- [The Block] Best and worst crypto stocks of 2026: Riot Platforms bucks trend as Coinbase, Strategy and more slide (01-01 04:31) — https://www.theblock.co/news/markets/2026-12-31-best-worst-crypto-stocks-2026-strategy-riot-coinbase-456332
- [The Block] CryptoQuant says bitcoin price could hit $99,000 in 2027 depending on Fed and quantum developments (01-01 04:01) — https://www.theblock.co/news/markets/2026-12-31-cryptoquant-says-bitcoin-price-could-hit-99000-in-2027-depending-on-fed-and-quantum-developments-458106
- [Cointelegraph] Crypto’s New Year’s resolutions: What industry leaders want to see in 2027 (01-01 03:00) — https://cointelegraph.com/magazine/cryptos-new-years-resolutions-what-industry-leaders-want-2027?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Sen. Blumenthal presses Polymarket CEO over suspicious bets ahead of US strikes on Cuba (01-01 02:41) — https://www.theblock.co/news/regulation/2026-12-31-sen-blumenthal-presses-polymarket-ceo-over-suspicious-bets-ahead-of-us-strikes-on-cuba-458102
- [Cointelegraph] Bitcoin battles for $50K as US stocks fall in last 2026 trading session (01-01 02:32) — https://cointelegraph.com/markets/bitcoin-battles-50k-us-stocks-fall-last-2026-trading-session?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Ethereum Fell From 80% of RWA Volume to 14%. Here’s Who Took It (01-01 02:00) — https://www.theblock.co/newsletters/tokenization-briefing/2026-12-31-ethereum-fell-from-80-of-rwa-volume-to-14-457979
- [Cointelegraph] Ethereum researcher urges privacy protocol withdrawals, warns $500M at risk (01-01 01:59) — https://cointelegraph.com/news/ethereum-researcher-urges-privacy-protocol-withdrawals-warns-500m-at-risk?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound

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