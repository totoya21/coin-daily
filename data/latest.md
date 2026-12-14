# 코인 데일리 스냅샷

- 수집 시각: 2026-12-14 23:44 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 매수** → BTC 목표 비중 **80%** (전일 판정: 매수)
- 오늘 총점 45.6 / 3일 평균 50.6 / 오늘 구간 '강한 매수'
- 판정 가능 지표 14/17개 (82%)
- 오늘 구간 '강한 매수'는 첫날 → 내일도 같으면 변경, 오늘은 '매수' 유지

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | 50.0 |
| 파생·심리 | 30% | 37.5 |
| 밸류에이션 | 25% | 100.0 |
| 매크로 | 15% | -37.5 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +2 | +2 | MVRV Z -0.14 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.734 |
| 수급 | 현물 ETF 순유입 | +1 | +1 | 5일 합 +571백만$ |
| 수급 | 거래소 순유입(7일) | +2 | +2 | 7일 순유입 분포 3백분위 |
| 수급 | 거래소 보유량(30일) | +1 | +1 | 30일 -9.18% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | +0 | +1 | 7일 +0.4% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +2 | +2 | 3회 평균 -0.0028% |
| 파생·심리 | RSI(14) | +1 | +1 | RSI 32.2 |
| 파생·심리 | 롱/숏 비율 | +0 | +1 | 롱/숏 분포 37백분위 |
| 파생·심리 | 미결제약정(OI) | +0 | +0 | OI 7일 -1.5%, 가격 +2.5% |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | -1 | -1 | 50일선 아래 |
| 매크로 | DXY | -1 | -1 | 105.75, 20일 +2.3% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 161.81 |
| 매크로 | CPI·PCE | -1 | -1 | 둔화−재가속 합계 -2 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 23835.736 | 23587.961 | pt | 2026-12-14 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | 0.04 | -2.48 | % | 2026-12-14 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 25317.46 | 25384.56 | pt | 2026-12-14 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 105.753 | 105.51 | pt | 2026-12-14 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 2.27 | 2.27 | % | 2026-12-14 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 161.809 | 161.56 | 엔 | 2026-12-14 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 0.67 | 0.39 | % | 2026-12-14 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 3.73 | 4.08 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.93 | 2.87 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.84 | 3.67 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.26 | 3.14 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | -2 | -2 |  | 2026-12-14 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 9.832 | 9.689 | % | 2026-12-14 14:44 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.7407 | 1.776 | 조$ | 2026-12-14 14:44 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | -197.2 | -41.1 | 백만$ | 2026-12-11 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 2거래일 연속 순유출 / 집계 기준일 2026-12-11 |
| B.자금흐름 | IBIT(블랙록) 순유입 | -75.8 | 40.8 | 백만$ | 2026-12-11 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | 570.9 | 570.9 | 백만$ | 2026-12-11 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | -2 | -2 | 일 | 2026-12-11 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 47568.4 | 47606.49 | USD | 2026-12-13 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 32.21 | 32.26 |  | 2026-12-13 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | 2.54 | 10.66 | % | 2026-12-13 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.25 | 2.3 | 십억$ | 2026-12-13 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | -1.53 | 2.56 | % | 2026-12-13 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 2.26 | 2.15 | 배 | 2026-12-13 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 36.7 | 16.7 | 백분위 | 2026-12-13 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | -0.0001 | -0.0047 | % | 2026-12-14 08:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | -0.0028 | -0.0009 | % | 2026-12-14 08:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 67.52 | 66.86 |  | 2026-12-14 14:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-1JAN27-40000-P |
| D.온체인 | MVRV Z-Score | -0.135 | -0.1755 |  | 2026-12-07 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.7342 | 0.7114 |  | 2026-12-07 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 64917.0 | 66865.0 | $ | 2026-12-07 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 47662.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 7497.9 | 95932.0 | BTC | 2026-12-13 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 9699.7 | 8658.3 | BTC | 2026-12-13 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | -335823.5 | -338299.1 | BTC | 2026-12-13 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 3.3 | 2.2 | 백분위 | 2026-12-13 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | -2201.8 | 87273.7 | BTC | 2026-12-13 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | -9.18 | -9.08 | % | 2026-12-13 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2473795.0 | 2475915.0 | BTC | 2026-12-13 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-13 18:00 ~ 12-14 23:44 KST)

피드 상태: CoinDesk: 0건 (피드 응답 없음) / The Block: 8건 / Cointelegraph: 13건 / 블록미디어: 10건

- [The Block] Tom Lee says risk-asset selloff is ‘largely behind us’ as Bitmine buys another 7,578 ETH, repurchases $121M in shares (12-14 23:39) — https://www.theblock.co/news/business/2026-12-14-tom-lee-says-risk-asset-selloff-largely-behind-us-bitmine-buys-7578-eth-repurchases-121-million-in-shares-455142
- [블록미디어] 비트마인, 이더리움 추가 매입·자사주 1.2억달러 매수 (12-14 23:34) — https://www.blockmedia.co.kr/archives/1178889?utm_source=general&utm_medium=rss
- [블록미디어] 무살렘 “물가 잡으려면 금리 몇 차례 더 올려야” (12-14 23:15) — https://www.blockmedia.co.kr/archives/1178877?utm_source=general&utm_medium=rss
- [블록미디어] 미 스포츠 예측시장 규제 갈등…뉴욕시의회·연방 의회로 확전 (12-14 22:57) — https://www.blockmedia.co.kr/archives/1178867?utm_source=general&utm_medium=rss
- [블록미디어] 피터 시프 “비트코인 46% 하락…시총 감소폭 역대 최대” (12-14 22:43) — https://www.blockmedia.co.kr/archives/1178854?utm_source=general&utm_medium=rss
- [Cointelegraph] Strategy buys 500 Bitcoin, raises preferred stock buyback limit to $5B (12-14 22:22) — https://cointelegraph.com/news/strategy-500-bitcoin-buy-buyback-program-5-billion?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 스트래티지, 비트코인 500개 추가 매입 (12-14 22:21) — https://www.blockmedia.co.kr/archives/1178841?utm_source=general&utm_medium=rss
- [The Block] ‘Dots don’t panic’: Michael Saylor’s Strategy acquires another 500 bitcoin for $24 million as BTC ends nine-week losing streak (12-14 22:08) — https://www.theblock.co/news/business/2026-12-14-dots-dont-panic-michael-saylor-strategy-bitcoin-ends-nine-week-losing-streak-455132
- [블록미디어] 비트코인 4만6851달러⋯미 생산자물가·일본은행 주시 (12-14 22:08) — https://www.blockmedia.co.kr/archives/1178839?utm_source=general&utm_medium=rss
- [Cointelegraph] UK launches inquiry into stablecoins, digital pound and tokenization (12-14 22:00) — https://cointelegraph.com/news/uk-inquiry-stablecoins-britcoin-tokenization?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 양자컴 공포에 비트코인 대이동…9일 새 ‘취약 물량’ 91만BTC 줄었다 (12-14 21:30) — https://www.blockmedia.co.kr/archives/1178710?utm_source=general&utm_medium=rss
- [Cointelegraph] Vitalik Buterin floats 2-day window to cancel crypto transfers (12-14 20:49) — https://cointelegraph.com/news/vitalik-buterin-two-day-transfer-delay-fraud?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] “우리도 AI가 어떻게 작동하는지 모른다”…앤트로픽 CEO의 고백 (12-14 20:30) — https://www.blockmedia.co.kr/archives/1178685?utm_source=general&utm_medium=rss
- [Cointelegraph] Bitwise lines up 10 crypto ETPs for Italy’s retail market (12-14 19:50) — https://cointelegraph.com/news/bitwise-crypto-etps-italy-retail-market?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 비트코인, 성탄절 122억달러 옵션 만기…6만4000달러 반등 군불될까 (12-14 19:30) — https://www.blockmedia.co.kr/archives/1178642?utm_source=general&utm_medium=rss
- [Cointelegraph] Japan’s SBI and Upbit’s banking partner eye cross-border stablecoin payments (12-14 19:25) — https://cointelegraph.com/news/japans-sbi-upbit-banking-partner-cross-border-stablecoin-payments?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Etherscan says attackers exploited two Microsoft flaws on some of its servers (12-14 19:24) — https://www.theblock.co/news/defi/2026-12-14-etherscan-microsoft-exploitation-vulnerabilities-455127
- [블록미디어] 필즈상 수상자 타오 “AI, 디지털자산 보안 위협하더라도 해결 가능할 것” (12-14 19:00) — https://www.blockmedia.co.kr/archives/1178761?utm_source=general&utm_medium=rss
- [The Block] Crypto app Bamboo halts withdrawals after voluntary administration; $18.4 million in user funds at stake (12-14 17:18) — https://www.theblock.co/news/business/2026-12-14-bamboo-halts-withdrawals-455095
- [Cointelegraph] Worst December in 13 years? Three things to know in Bitcoin this week (12-14 17:13) — https://cointelegraph.com/markets/worst-december-13-years-three-things-know-bitcoin-this-week?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin ETFs draw $571M in first weekly inflows in seven weeks (12-14 16:36) — https://cointelegraph.com/markets/bitcoin-etfs-first-weekly-inflows-seven-weeks?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] South Korea’s Kbank partners with SBI Holdings for stablecoin remittance system: reports (12-14 16:26) — https://www.theblock.co/news/business/2026-12-14-kbank-partners-sbi-stablecoin-remittance-455087
- [Cointelegraph] Here’s what happened in crypto today (12-14 14:54) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Bitcoin OG wallet moves $186 million worth of BTC after six years of dormancy (12-14 13:34) — https://www.theblock.co/news/markets/2026-12-13-bitcoin-og-moves-186-million-btc-455073
- [Cointelegraph] Bitcoin holders moved $30B out of quantum-vulnerable addresses in a week (12-14 11:25) — https://cointelegraph.com/news/bitcoin-holders-moved-30b-out-of-quantum-vulnerable-addresses-in-a-week?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin snaps 9-week losing streak with nearly 3% gain (12-14 09:02) — https://cointelegraph.com/markets/bitcoin-snaps-9-week-losing-streak-with-nearly-3-gain?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Vitalik ‘not selling,’ OG Bitcoin devs back urgent fork and P-521: Hodler’s Digest (12-14 08:16) — https://cointelegraph.com/magazine/vitalik-not-selling-og-bitcoin-devs-back-urgent-fork-and-p-521-hodlers-digest?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Saylor hints at another bitcoin buy as Strategy’s STRC buybacks top $2 billion this quarter (12-14 04:49) — https://www.theblock.co/news/business/2026-12-13-saylor-hints-at-another-bitcoin-buy-as-strategys-strc-buybacks-top-2-billion-this-quarter-455068
- [The Block] Sanctioned Russian firm A7 swapped Moscow cash for Tether’s USDT in $10 billion scheme: FT (12-14 02:01) — https://www.theblock.co/news/regulation/2026-12-13-sanctioned-russian-firm-a7-swapped-moscow-cash-for-tethers-usdt-in-10-billion-scheme-ft-455059
- [Cointelegraph] Sports betting reportedly linked to increases in US bankruptcy, suicide (12-13 21:15) — https://cointelegraph.com/news/sports-betting-reportedly-linked-to-increases-in-us-bankruptcy-suicide?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Australian PM to discuss wave of cyberattacks with AI chiefs at G-20 (12-13 19:11) — https://cointelegraph.com/news/australian-pm-to-discuss-wave-of-cyberattacks-with-ai-chiefs-at-g-20?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound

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