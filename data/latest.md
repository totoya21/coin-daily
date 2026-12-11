# 코인 데일리 스냅샷

- 수집 시각: 2026-12-12 00:36 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 매수** → BTC 목표 비중 **80%** (전일 판정: 매수)
- 오늘 총점 49.4 / 3일 평균 31.5 / 오늘 구간 '매수'
- 판정 가능 지표 14/17개 (82%)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | 50.0 |
| 파생·심리 | 30% | 50.0 |
| 밸류에이션 | 25% | 100.0 |
| 매크로 | 15% | -37.5 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +2 | +1 | MVRV Z -0.21 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.664 |
| 수급 | 현물 ETF 순유입 | +1 | +2 | 5일 합 +232백만$ |
| 수급 | 거래소 순유입(7일) | +2 | -2 | 7일 순유입 분포 1백분위 |
| 수급 | 거래소 보유량(30일) | +1 | -1 | 30일 -5.29% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | +0 | -1 | 7일 -2.4% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +1 | +2 | 3회 평균 0.0005% |
| 파생·심리 | RSI(14) | +1 | +1 | RSI 30.2 |
| 파생·심리 | 롱/숏 비율 | +1 | +2 | 롱/숏 분포 13백분위 |
| 파생·심리 | 미결제약정(OI) | +1 | +1 | OI 7일 -30.7%, 가격 -11.1% (레버리지 정리) |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | -1 | -1 | 50일선 아래 |
| 매크로 | DXY | -1 | -1 | 105.41, 20일 +2.2% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 161.20 |
| 매크로 | CPI·PCE | -1 | -1 | 둔화−재가속 합계 -2 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 23499.43 | 23334.34 | pt | 2026-12-11 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | -2.84 | -2.57 | % | 2026-12-11 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 25382.79 | 25466.27 | pt | 2026-12-11 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 105.405 | 105.67 | pt | 2026-12-11 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 2.17 | 2.28 | % | 2026-12-11 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 161.203 | 161.094 | 엔 | 2026-12-11 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 0.17 | 0.63 | % | 2026-12-11 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 3.73 | 4.08 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.93 | 2.87 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.84 | 3.67 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.26 | 3.14 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | -2 | -2 |  | 2026-12-11 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 9.981 | 9.642 | % | 2026-12-11 15:31 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.7216 | 1.7705 | 조$ | 2026-12-11 15:31 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | -41.1 | 177.1 | 백만$ | 2026-12-10 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 1거래일 연속 순유출 / 집계 기준일 2026-12-10 |
| B.자금흐름 | IBIT(블랙록) 순유입 | 40.8 | 60.9 | 백만$ | 2026-12-10 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | 232.5 | -442.1 | 백만$ | 2026-12-10 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | -1 | 3 | 일 | 2026-12-10 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 46884.03 | 50438.99 | USD | 2026-12-10 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 30.19 | 34.71 |  | 2026-12-10 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | -11.12 | -14.3 | % | 2026-12-10 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.12 | 2.19 | 십억$ | 2026-12-10 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | -30.72 | -23.84 | % | 2026-12-10 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 2.04 | 1.95 | 배 | 2026-12-10 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 13.3 | 6.7 | 백분위 | 2026-12-10 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | -0.0013 | 0.0022 | % | 2026-12-11 08:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | 0.0005 | -0.0023 | % | 2026-12-11 08:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 72.96 | 70.33 |  | 2026-12-11 15:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-1JAN27-40000-P |
| D.온체인 | MVRV Z-Score | -0.2126 | 0.0231 |  | 2026-12-04 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.6645 | 0.7624 |  | 2026-12-04 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 70745.0 | 66159.0 | $ | 2026-12-04 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 47010.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 26187.0 | 35943.0 | BTC | 2026-12-10 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 232318.0 | 56446.1 | BTC | 2026-12-10 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | -212526.3 | 13871.4 | BTC | 2026-12-10 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 1.1 | 91.1 | 백분위 | 2026-12-10 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | -206131.0 | -20503.0 | BTC | 2026-12-10 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | -5.29 | 1.77 | % | 2026-12-10 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2565011.0 | 2749498.0 | BTC | 2026-12-10 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-11 18:00 ~ 12-12 00:36 KST)

피드 상태: CoinDesk: 0건 (피드 응답 없음) / The Block: 4건 / Cointelegraph: 7건 / 블록미디어: 10건

- [블록미디어] 저스틴 선 “소송비 지급 명령”⋯월드리버티 “또 거짓말” (12-11 23:48) — https://www.blockmedia.co.kr/archives/1178165?utm_source=general&utm_medium=rss
- [블록미디어] 지캐시, 양자내성 서명 테스트넷 적용에도 10% 하락 (12-11 23:02) — https://www.blockmedia.co.kr/archives/1178140?utm_source=general&utm_medium=rss
- [Cointelegraph] Here’s what happened in crypto today (12-11 22:38) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 미국 셧다운 운명의 날⋯비트코인 4만6000달러대 하락(종합) (12-11 22:36) — https://www.blockmedia.co.kr/archives/1178128?utm_source=general&utm_medium=rss
- [블록미디어] 미국 AI 국유화 논의 급물살⋯국가안보·기술 경쟁력 충돌-악시오스 (12-11 22:16) — https://www.blockmedia.co.kr/archives/1178116?utm_source=general&utm_medium=rss
- [Cointelegraph] Robinhood event contracts increase 117% as crypto trading volume nearly halves (12-11 22:15) — https://cointelegraph.com/news/robinhood-event-contracts-rise-117-crypto-trading-halves?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Ledger confirms flaw in older Bitcoin app versions, urges affected Taproot users to move funds today (12-11 22:14) — https://www.theblock.co/news/business/2026-12-11-ledger-confirms-flaw-in-older-bitcoin-app-versions-urges-affected-taproot-users-to-move-funds-today-454711
- [블록미디어] 비트코인 17년 미스터리⋯리플 슈워츠에 쏠린 시선 (12-11 22:06) — https://www.blockmedia.co.kr/archives/1178114?utm_source=general&utm_medium=rss
- [Cointelegraph] Zcash testnet adds post-quantum addresses, freezes Sapling deposits (12-11 21:41) — https://cointelegraph.com/news/zcash-post-quantum-addresses-testnet-freezes-sapling-deposits?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 갤럭시 리서치 “레저 옛 비트코인 지갑서 취약점, 최대 1211BTC 탈취 위험” (12-11 21:30) — https://www.blockmedia.co.kr/archives/1177972?utm_source=general&utm_medium=rss
- [Cointelegraph] Ledger says Bitcoin Taproot flaw was patched in November (12-11 20:52) — https://cointelegraph.com/news/ledger-bitcoin-taproot-flaw-patched-november?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Three dormant Ethereum addresses wake up to move $133 million in ETH after more than 10 years (12-11 20:45) — https://www.theblock.co/news/markets/2026-12-11-three-dormant-ethereum-addresses-wake-up-to-move-133-million-in-eth-after-more-than-10-years-454704
- [블록미디어] 월가 사로잡은 금융 AI ‘로고’…기업가치 8개월 만에 37억달러로 (12-11 20:30) — https://www.blockmedia.co.kr/archives/1177878?utm_source=general&utm_medium=rss
- [Cointelegraph] THORChain proposal offers nodes a way to turn away illicit funds (12-11 20:08) — https://cointelegraph.com/news/thorchain-proposal-nodes-turn-away-illicit-funds?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 코인베이스, 미 워싱턴주 법원 ‘스테이킹 소송’ 승소…400만달러 벌금 무산 (12-11 19:30) — https://www.blockmedia.co.kr/archives/1177854?utm_source=general&utm_medium=rss
- [Cointelegraph] Blockchain.com among first crypto exchanges registered by Nigerian SEC (12-11 19:02) — https://cointelegraph.com/news/blockchaincom-secures-nigerian-sec-registration?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 비트코인 ‘장기 투자자’도 움직였다…거래소 유입 비중 10년 만에 최고 (12-11 19:00) — https://www.blockmedia.co.kr/archives/1177985?utm_source=general&utm_medium=rss
- [Cointelegraph] Washington state judge rules Coinbase staking is not a security (12-11 18:14) — https://cointelegraph.com/news/washington-judge-rules-coinbase-staking-service-not-securities?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] FDIC board approves final rule implementing GENIUS Act for payment stablecoins (12-11 18:10) — https://www.theblock.co/news/regulation/2026-12-11-fdic-board-approves-final-rule-genius-act-454693
- [The Block] Japanese conglomerate SBI’s stake in XRP treasury firm Evernorth plunges 57% in value (12-11 18:01) — https://www.theblock.co/news/business/2026-12-11-japans-sbi-paper-loss-evernorth-454689
- [블록미디어] [퇴근길시황] 코스피 5.36% 급락⋯비트코인 4만6000달러 후퇴·공포지수 4점 (12-11 18:00) — https://www.blockmedia.co.kr/archives/1178010?utm_source=general&utm_medium=rss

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

- 옵션 25델타 스큐 (Deribit): 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-1JAN27-40000-P
- 고래비율(근사) (Arkham + Coin Metrics): Arkham 키 없음