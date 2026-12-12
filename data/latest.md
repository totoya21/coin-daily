# 코인 데일리 스냅샷

- 수집 시각: 2026-12-12 23:59 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 매수** → BTC 목표 비중 **80%** (전일 판정: 매수)
- 오늘 총점 53.1 / 3일 평균 32.7 / 오늘 구간 '매수'
- 판정 가능 지표 14/17개 (82%)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | 62.5 |
| 파생·심리 | 30% | 50.0 |
| 밸류에이션 | 25% | 100.0 |
| 매크로 | 15% | -37.5 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +2 | +1 | MVRV Z -0.29 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.639 |
| 수급 | 현물 ETF 순유입 | +1 | +2 | 5일 합 +571백만$ |
| 수급 | 거래소 순유입(7일) | +2 | -2 | 7일 순유입 분포 1백분위 |
| 수급 | 거래소 보유량(30일) | +1 | -1 | 30일 -12.18% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | +1 | -1 | 7일 -5.3% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +2 | +2 | 3회 평균 -0.0025% |
| 파생·심리 | RSI(14) | +1 | +1 | RSI 30.3 |
| 파생·심리 | 롱/숏 비율 | +1 | +2 | 롱/숏 분포 30백분위 |
| 파생·심리 | 미결제약정(OI) | +0 | +1 | OI 7일 -19.9%, 가격 +3.3% |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | -1 | -1 | 50일선 아래 |
| 매크로 | DXY | -1 | -1 | 105.51, 20일 +2.3% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 161.56 |
| 매크로 | CPI·PCE | -1 | -1 | 둔화−재가속 합계 -2 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 23587.961 | 23334.34 | pt | 2026-12-11 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | -2.48 | -2.84 | % | 2026-12-11 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 25384.56 | 25382.79 | pt | 2026-12-11 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 105.51 | 105.67 | pt | 2026-12-11 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 2.27 | 2.17 | % | 2026-12-11 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 161.56 | 161.094 | 엔 | 2026-12-11 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 0.39 | 0.17 | % | 2026-12-11 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 3.73 | 4.08 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.93 | 2.87 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.84 | 3.67 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.26 | 3.14 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | -2 | -2 |  | 2026-12-12 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 9.679 | 9.981 | % | 2026-12-12 14:56 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.7715 | 1.7216 | 조$ | 2026-12-12 14:56 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | -197.2 | -41.1 | 백만$ | 2026-12-11 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 2거래일 연속 순유출 / 집계 기준일 2026-12-11 |
| B.자금흐름 | IBIT(블랙록) 순유입 | -75.8 | 40.8 | 백만$ | 2026-12-11 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | 570.9 | 232.5 | 백만$ | 2026-12-11 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | -2 | -1 | 일 | 2026-12-11 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 46934.52 | 46884.03 | USD | 2026-12-11 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 30.33 | 30.19 |  | 2026-12-11 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | 3.31 | -11.12 | % | 2026-12-11 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.29 | 2.15 | 십억$ | 2026-12-11 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | -19.88 | -30.72 | % | 2026-12-11 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 2.25 | 2.19 | 배 | 2026-12-11 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 30.0 | 13.3 | 백분위 | 2026-12-11 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | -0.0013 | -0.006 | % | 2026-12-12 08:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | -0.0025 | 0.0005 | % | 2026-12-12 08:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 68.46 | 76.47 |  | 2026-12-12 14:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-1JAN27-40000-P |
| D.온체인 | MVRV Z-Score | -0.2931 | -0.2126 |  | 2026-12-05 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.6393 | 0.6645 |  | 2026-12-05 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 73361.0 | 70745.0 | $ | 2026-12-05 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 46900.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 29349.6 | 26187.0 | BTC | 2026-12-11 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 216557.2 | 232318.0 | BTC | 2026-12-11 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | -427255.4 | -212526.3 | BTC | 2026-12-11 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 1.1 | 1.1 | 백분위 | 2026-12-11 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | -187207.5 | -206131.0 | BTC | 2026-12-11 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | -12.18 | -5.29 | % | 2026-12-11 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2388469.0 | 2565011.0 | BTC | 2026-12-11 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-11 18:00 ~ 12-12 23:59 KST)

피드 상태: CoinDesk: 0건 (피드 응답 없음) / The Block: 10건 / Cointelegraph: 15건 / 블록미디어: 10건

- [Cointelegraph] Here’s what happened in crypto today (12-12 22:19) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Coinbase chief Armstrong says crypto will become preferred currency of AI (12-12 21:02) — https://cointelegraph.com/news/coinbase-chief-armstrong-says-crypto-will-be-preferred-currency-of-ai?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Scaramucci says Bitcoin’s price may drop into the low-$30,000 range: Report (12-12 18:13) — https://cointelegraph.com/news/scaramucci-says-bitcoin-price-may-drop-into-the-low-30000-range-report?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] ECB considering adaptable digital euro protected by ‘cryptoagility,’ report says (12-12 15:44) — https://cointelegraph.com/news/ecb-considering-adaptable-digital-euro-protected-by-cryptoagility-report-says?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 코인베이스 CEO “시장이 거꾸로 보고 있다…AI 시대 비트코인이 선호 화폐 될 것” (12-12 15:09) — https://www.blockmedia.co.kr/archives/1178348?utm_source=general&utm_medium=rss
- [The Block] Ledger confirms Bitcoin app flaw, BitGo CEO on a Satoshi coin dump, and more (12-12 14:40) — https://www.theblock.co/newsletters/the-daily/2026-12-12-ledger-confirms-bitcoin-app-flaw-bitgo-ceo-a-satoshi-coin-dump-more-crypto-news-455016
- [블록미디어] “텔레그램 채팅방 이전됩니다” 누르지 마세요…계정 탈취 피싱 주의보 (12-12 14:24) — https://www.blockmedia.co.kr/archives/1178338?utm_source=general&utm_medium=rss
- [블록미디어] 미국 셧다운 피했다…상원 임시예산안 통과, 이란 전쟁 갈등은 내년으로 (12-12 11:18) — https://www.blockmedia.co.kr/archives/1178316?utm_source=general&utm_medium=rss
- [블록미디어] 미 연준, 100억달러 국채 매입 재개…단기 자금시장 유동성 공급 (12-12 10:00) — https://www.blockmedia.co.kr/archives/1178298?utm_source=general&utm_medium=rss
- [블록미디어] “비트코인이 사라지면 XRP가 대체…은행 없는 금융 위한 것” 전 리플 개발자 주장 (12-12 09:37) — https://www.blockmedia.co.kr/archives/1178293?utm_source=general&utm_medium=rss
- [블록미디어] 촌뜨기 CEO 기업에 투자하는 ETF…젠슨황 스캔들의 역설 (12-12 08:53) — https://www.blockmedia.co.kr/archives/1178280?utm_source=general&utm_medium=rss
- [Cointelegraph] US lawmaker moves to block CFTC’s prediction market framework (12-12 06:52) — https://cointelegraph.com/news/us-lawmaker-seeks-overturn-cftcs-new-prediction-market-rule?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 강세론자 스카라무치도 경고… “비트코인 3만달러대 하락 가능”-블룸버그 (12-12 06:50) — https://www.blockmedia.co.kr/archives/1178270?utm_source=general&utm_medium=rss
- [블록미디어] [뉴욕 금·채권·달러] 국채금리·달러 동반 하락…금 1.16% 반등 (12-12 06:40) — https://www.blockmedia.co.kr/archives/1178266?utm_source=general&utm_medium=rss
- [Cointelegraph] Mesh expands into Brazil with Aurex acquisition, tapping Pix payment network (12-12 06:32) — https://cointelegraph.com/news/mesh-brazil-aurex-acquisition-pix-payment-network?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] [뉴욕증시 마감] AI 불안·연준 긴축 속 증시 혼조…기술주 반등 (12-12 06:12) — https://www.blockmedia.co.kr/archives/1178261?utm_source=general&utm_medium=rss
- [블록미디어] [뉴욕 코인시황/마감] 비트코인 4.6만달러 위태…연준 긴축에 극단적 공포 지속 (12-12 05:54) — https://www.blockmedia.co.kr/archives/1178258?utm_source=general&utm_medium=rss
- [The Block] Fed’s Waller says ‘DeFi crypto bros’ can’t escape the need for trust (12-12 05:16) — https://www.theblock.co/news/defi/2026-12-11-feds-waller-says-defi-crypto-bros-cant-escape-the-need-for-trust-454916
- [Cointelegraph] Ledger finds 7 more apps affected by private key vulnerability (12-12 04:59) — https://cointelegraph.com/news/ledger-finds-seven-apps-affected-private-key-vulnerability-bitcoin?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Bitcoin would recover ‘pretty fast’ if hackers stole and dumped Satoshi’s coins, BitGo CEO says (12-12 03:39) — https://www.theblock.co/news/ecosystems/2026-12-11-bitgo-ceo-says-bitcoin-would-recover-pretty-fast-hackers-stole-dumped-satoshis-coins-454761
- [The Block] Goldman Sachs drops plans for Bitcoin Premium Income ETF after NEOS acquisition (12-12 02:51) — https://www.theblock.co/news/markets/2026-12-11-goldman-sachs-drops-plans-bitcoin-premium-income-etf-after-neos-acquisition-454762
- [Cointelegraph] Bitcoin eyes $45K as oil tumbles, tech stocks rebound (12-12 02:43) — https://cointelegraph.com/markets/bitcoin-45k-oil-tumbles-tech-stocks-rebound?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Goldman Sachs scraps Bitcoin income ETF as acquisitions change the playbook (12-12 02:05) — https://cointelegraph.com/news/goldman-sachs-withdraws-bitcoin-income-etf-after-acquisitions?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Bitcoin miners face revenue squeeze as hashprice falls 63% below 2022 bear market lows (12-12 02:00) — https://www.theblock.co/news/ecosystems/2026-12-11-bitcoin-miners-face-revenue-squeeze-hashprice-falls-63-below-2022-bear-market-lows-454729
- [The Block] TD Cowen cuts year-end 2027 bitcoin forecast to $104,000, lowers crypto treasury stock targets after quantum selloff (12-12 00:39) — https://www.theblock.co/news/markets/2026-12-11-td-cowen-cuts-year-end-2027-bitcoin-forecast-to-104000-lowers-crypto-treasury-stock-targets-after-quantum-selloff-454733
- [Cointelegraph] Robinhood event contracts increase 117% as crypto trading volume nearly halves (12-11 22:15) — https://cointelegraph.com/news/robinhood-event-contracts-rise-117-crypto-trading-halves?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Ledger confirms flaw in older Bitcoin app versions, urges affected Taproot users to move funds today (12-11 22:14) — https://www.theblock.co/news/business/2026-12-11-ledger-confirms-flaw-in-older-bitcoin-app-versions-urges-affected-taproot-users-to-move-funds-today-454711
- [Cointelegraph] Zcash testnet adds post-quantum addresses, freezes Sapling deposits (12-11 21:41) — https://cointelegraph.com/news/zcash-post-quantum-addresses-testnet-freezes-sapling-deposits?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Ledger says Bitcoin Taproot flaw was patched in November (12-11 20:52) — https://cointelegraph.com/news/ledger-bitcoin-taproot-flaw-patched-november?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Three dormant Ethereum addresses wake up to move $133 million in ETH after more than 10 years (12-11 20:45) — https://www.theblock.co/news/markets/2026-12-11-three-dormant-ethereum-addresses-wake-up-to-move-133-million-in-eth-after-more-than-10-years-454704
- [Cointelegraph] THORChain proposal offers nodes a way to turn away illicit funds (12-11 20:08) — https://cointelegraph.com/news/thorchain-proposal-nodes-turn-away-illicit-funds?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Blockchain.com among first crypto exchanges registered by Nigerian SEC (12-11 19:02) — https://cointelegraph.com/news/blockchaincom-secures-nigerian-sec-registration?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Washington state judge rules Coinbase staking is not a security (12-11 18:14) — https://cointelegraph.com/news/washington-judge-rules-coinbase-staking-service-not-securities?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] FDIC board approves final rule implementing GENIUS Act for payment stablecoins (12-11 18:10) — https://www.theblock.co/news/regulation/2026-12-11-fdic-board-approves-final-rule-genius-act-454693
- [The Block] Japanese conglomerate SBI’s stake in XRP treasury firm Evernorth plunges 57% in value (12-11 18:01) — https://www.theblock.co/news/business/2026-12-11-japans-sbi-paper-loss-evernorth-454689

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