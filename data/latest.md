# 코인 데일리 스냅샷

- 수집 시각: 2026-12-08 20:09 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 매수** → BTC 목표 비중 **80%** (전일 판정: 중립)
- 오늘 총점 16.9 / 3일 평균 24.4 / 오늘 구간 '매수'
- 판정 가능 지표 14/17개 (82%)
- '매수' 구간 2일 연속 → 판정 변경 (중립 → 매수)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | -62.5 |
| 파생·심리 | 30% | 75.0 |
| 밸류에이션 | 25% | 75.0 |
| 매크로 | 15% | -37.5 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +1 | +1 | MVRV Z 0.22 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.835 |
| 수급 | 현물 ETF 순유입 | -1 | -1 | 5일 합 -1799백만$ |
| 수급 | 거래소 순유입(7일) | -2 | +2 | 7일 순유입 분포 97백분위 |
| 수급 | 거래소 보유량(30일) | -1 | +1 | 30일 +2.43% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | -1 | -1 | 7일 +16.8% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +1 | +2 | 3회 평균 -0.0000% |
| 파생·심리 | RSI(14) | +2 | +2 | RSI 25.7 |
| 파생·심리 | 롱/숏 비율 | +2 | +2 | 롱/숏 분포 3백분위 |
| 파생·심리 | 미결제약정(OI) | +1 | +1 | OI 7일 -12.7%, 가격 -20.4% (레버리지 정리) |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | -1 | -1 | 50일선 아래 |
| 매크로 | DXY | -1 | -1 | 104.76, 20일 +3.1% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 160.54 |
| 매크로 | CPI·PCE | -1 | -1 | 둔화−재가속 합계 -4 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 23826.039 | 24186.779 | pt | 2026-12-07 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | -2.67 | 0.24 | % | 2026-12-07 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 25631.34 | 25696.19 | pt | 2026-12-07 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 104.764 | 104.64 | pt | 2026-12-08 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 3.06 | 2.4 | % | 2026-12-08 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 160.545 | 160.74 | 엔 | 2026-12-08 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 0.59 | 0.58 | % | 2026-12-08 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 4.08 | 4.02 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-11-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.87 | 2.79 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-11-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.84 | 3.67 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.26 | 3.14 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | -4 | -4 |  | 2026-12-08 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 9.902 | 9.793 | % | 2026-12-08 11:06 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.7332 | 1.7589 | 조$ | 2026-12-08 11:06 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | -535.6 | -715.6 | 백만$ | 2026-12-04 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 2거래일 연속 순유출 / 집계 기준일 2026-12-04 |
| B.자금흐름 | IBIT(블랙록) 순유입 | -528.4 | -420.4 | 백만$ | 2026-12-04 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | -1798.8 | -1798.8 | 백만$ | 2026-12-04 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | -2 | -2 | 일 | 2026-12-04 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 47399.07 | 46390.51 | USD | 2026-12-07 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 25.69 | 22.66 |  | 2026-12-07 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | -20.39 | -22.6 | % | 2026-12-07 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.47 | 2.28 | 십억$ | 2026-12-07 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | -12.66 | -19.44 | % | 2026-12-07 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 1.88 | 2.18 | 배 | 2026-12-07 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 3.3 | 10.0 | 백분위 | 2026-12-07 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | -0.0014 | 0.0013 | % | 2026-12-08 08:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | -0.0 | -0.0049 | % | 2026-12-08 08:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 76.18 | 81.75 |  | 2026-12-08 11:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-25DEC26-40000-P |
| D.온체인 | MVRV Z-Score | 0.2203 | 0.2192 |  | 2026-12-01 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.8348 | 0.834 |  | 2026-12-01 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 57118.0 | 55557.0 | $ | 2026-12-01 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 47682.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 41441.2 | 24173.0 | BTC | 2026-12-07 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 51796.7 | 28850.4 | BTC | 2026-12-07 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | 41692.9 | -279758.3 | BTC | 2026-12-07 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 96.7 | 1.1 | 백분위 | 2026-12-07 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | -10355.4 | -345203.6 | BTC | 2026-12-07 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | 2.43 | -9.97 | % | 2026-12-07 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2766400.0 | 2776122.0 | BTC | 2026-12-07 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-07 18:00 ~ 12-08 20:09 KST)

피드 상태: CoinDesk: 0건 (피드 응답 없음) / The Block: 19건 / Cointelegraph: 24건 / 블록미디어: 10건

- [Cointelegraph] ApeChain plans restart after $9.9M exploit and OpenAI security checks (12-08 20:00) — https://cointelegraph.com/news/apechain-restart-following-ai-cybersecurity-checks?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Ionic Digital sells entire bitcoin treasury for $175 million to fund AI expansion (12-08 19:31) — https://www.theblock.co/news/business/2026-12-08-ionic-digital-sells-entire-bitcoin-treasury-for-175-million-to-fund-ai-expansion-451236
- [Cointelegraph] Singapore’s largest bank opens its gold vault to retail with 1-gram tokens (12-08 19:31) — https://cointelegraph.com/news/dbs-launches-tokenized-physical-gold-singaporean-retail-investors?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] AI발 암호체계 공포에 코인베이스로 자금 이동…“양자 보안이 경쟁력” (12-08 19:30) — https://www.blockmedia.co.kr/archives/1176066?utm_source=general&utm_medium=rss
- [Cointelegraph] BitTorrent creator proposes 41% smaller post-quantum Bitcoin signatures (12-08 19:03) — https://cointelegraph.com/news/bittorrent-creator-proposes-smaller-quantum-resistant-signatures-bitcoin?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 비트코인 반등의 함정?…고래 22만개 이탈에 “3만6000달러 추락” 경고 (12-08 19:00) — https://www.blockmedia.co.kr/archives/1176247?utm_source=general&utm_medium=rss
- [The Block] Tempo launches post-quantum security group with Coinbase, Stripe and others (12-08 18:48) — https://www.theblock.co/news/business/2026-12-08-tempo-post-quantum-group-451229
- [블록미디어] [퇴근길시황] ‘이차전지 랠리’ 코스피 2% 반등⋯비트코인 4만7000달러·공포지수 3점 (12-08 18:00) — https://www.blockmedia.co.kr/archives/1176274?utm_source=general&utm_medium=rss
- [블록미디어] 수이, 양자내성 거래 메인넷 도입 ‘초읽기’…활성화 코드 반영 (12-08 17:45) — https://www.blockmedia.co.kr/archives/1176234?utm_source=general&utm_medium=rss
- [Cointelegraph] Fidelity’s $340M haul drags Bitcoin ETFs out of slump (12-08 17:31) — https://cointelegraph.com/markets/fidelitys-340m-haul-bitcoin-etfs-out-slump?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 1980억달러 규모 AI 데이터센터 사업 차질…메타·아마존·MS 결국 물러섰다 (12-08 17:16) — https://www.blockmedia.co.kr/archives/1176165?utm_source=general&utm_medium=rss
- [The Block] DBS launches tokenized physical gold from as little as 1 gram (12-08 17:15) — https://www.theblock.co/news/business/2026-12-08-dbs-tokenized-physical-gold-451224
- [블록미디어] 양자컴퓨터발 ‘교체 쇼크’…JP모건 “미국 기업 서버 40% 이상 손봐야” (12-08 17:00) — https://www.blockmedia.co.kr/archives/1176218?utm_source=general&utm_medium=rss
- [Cointelegraph] Ionic Digital sells remaining Bitcoin for $175M to fund data center push (12-08 16:43) — https://cointelegraph.com/news/ionic-digital-sells-bitcoin-data-center-push?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Bitcoin OG miner moves $879 million in BTC then pauses: onchain analysts (12-08 16:38) — https://www.theblock.co/news/web3/2026-12-08-bitcoin-og-miner-pauses-transfers-after-moving-879-million-451216
- [블록미디어] GPU 담보대출 2250억달러 시장 열린다⋯AI 인프라 금융 부상 (12-08 16:15) — https://www.blockmedia.co.kr/archives/1176194?utm_source=general&utm_medium=rss
- [블록미디어] “비트코인은 반등의 제왕”…반토막 7번에도 살아남았다 – 에릭 발추나스 (12-08 16:13) — https://www.blockmedia.co.kr/archives/1176151?utm_source=general&utm_medium=rss
- [블록미디어] 트럼프 탄핵안 미국 하원 제출…9일 본회의 표결 전망 (12-08 16:10) — https://www.blockmedia.co.kr/archives/1176228?utm_source=general&utm_medium=rss
- [블록미디어] [마감시황] 코스피, 하락 출발 딛고 2% 상승…5300선 회복 (12-08 15:51) — https://www.blockmedia.co.kr/archives/1176223?utm_source=general&utm_medium=rss
- [Cointelegraph] Here’s what happened in crypto today (12-08 15:00) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Can Bitcoin ETFs meet redemptions during a quantum upgrade? (12-08 14:57) — https://cointelegraph.com/news/can-bitcoin-etfs-meet-redemptions-during-a-quantum-upgrade?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Musk says bitcoin holders needn’t panic over quantum threats, BlackRock and others back Bitcoin’s security push, and more (12-08 14:40) — https://www.theblock.co/newsletters/the-daily/2026-12-08-musk-says-bitcoin-holders-neednt-panic-over-quantum-threats-blackrock-and-others-back-bitcoins-security-push-and-more-451174
- [The Block] Anthropic, OpenAI discover ‘serious’ weakness in elliptic-curve cryptography: NYT (12-08 14:13) — https://www.theblock.co/news/web3/2026-12-08-anthropic-openai-weakness-elliptic-curve-cryptography-nyt-451185
- [The Block] Bitcoin developers detail post-quantum upgrade as industry giants pledge support for security efforts (12-08 14:11) — https://www.theblock.co/news/ecosystems/2026-12-08-bitcoin-developers-post-quantum-upgrade-proposal-451186
- [Cointelegraph] Bitcoin devs pitch high-level design for upgrading Bitcoin’s cryptography (12-08 13:57) — https://cointelegraph.com/news/bitcoin-devs-pitch-high-level-design-for-upgrading-bitcoins-cryptography?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Tempo forms post-quantum alliance with Stripe, Coinbase, Uniswap (12-08 12:22) — https://cointelegraph.com/news/tempo-forms-post-quantum-alliance-with-stripe-coinbase-uniswap?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Tornado Cash bleeds $44M after Ethereum’s cryptography warning (12-08 09:57) — https://cointelegraph.com/news/tornado-cash-bleeds-44m-after-ethereums-cryptography-warning?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin treasury firms split on strategy amid market downturn (12-08 07:18) — https://cointelegraph.com/news/bitcoin-treasury-firms-split-strategy-market-downturn?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bank lobby backs Maxine Waters’ bid to reclaim House committee chair: Bloomberg (12-08 07:05) — https://cointelegraph.com/news/bank-backs-maxine-waters-house-committee-chair?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin regains ground as investors weigh quantum risks, Fed decision (12-08 06:21) — https://cointelegraph.com/news/bitcoin-regains-ground-investors-weigh-quantum-risks-fed-decision?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Kalshi urges Supreme Court to pump the brakes on New Jersey’s prediction market challenge (12-08 06:01) — https://www.theblock.co/news/regulation/2026-12-07-kalshi-urges-supreme-court-pump-brakes-new-jersey-prediction-market-challenge-451152
- [The Block] TD Cowen says crypto slump, unlike 2008 financial crisis, puts no pressure on Congress to pass Clarity Act (12-08 05:41) — https://www.theblock.co/news/regulation/2026-12-07-td-cowen-crypto-slump-2008-financial-crisis-clarity-act-451159
- [Cointelegraph] Kalshi asks Supreme Court to hold off on sports betting case (12-08 05:21) — https://cointelegraph.com/news/kalshi-supreme-court-new-jersey-sports-betting-case?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] BlackRock, Fidelity back plan to shield Bitcoin from quantum attacks (12-08 04:56) — https://cointelegraph.com/news/blackrock-fidelity-back-plan-bitcoin-quantum-attack?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Bitcoin treasury firm Empery Digital sells remaining BTC to prioritize AI investments (12-08 04:33) — https://www.theblock.co/news/business/2026-12-07-bitcoin-treasury-firm-empery-digital-sells-remaining-btc-451139
- [The Block] DeFi Development extends Solana buying streak to 13 weeks as DFDV shares fall (12-08 03:40) — https://www.theblock.co/news/business/2026-12-07-defi-development-extends-solana-buying-streak-13-weeks-dfdv-shares-fall-451134
- [Cointelegraph] CZ urges clear quantum security deadlines, warns of short-term disruption (12-08 03:29) — https://cointelegraph.com/news/cz-quantum-security-deadlines-warns-short-term-disruption?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Bitcoin hovers below $50K as Tesla stock slides after SpaceX merger talks collapse (12-08 02:17) — https://cointelegraph.com/markets/bitcoin-hovers-below-50k-tesla-stock-drops-spacex-merger-breakdown?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] NYSE parent ICE to allow USDC as collateral for crypto futures (12-08 01:52) — https://cointelegraph.com/news/nyse-parent-ice-usdc-as-collateral-crypto-futures?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] DTCC, Broadridge to bring onchain proxy voting to tokenized stocks in 2027 (12-08 01:46) — https://www.theblock.co/news/business/2026-12-07-dtcc-broadridge-onchain-proxy-voting-tokenized-equities-451118
- [The Block] Strive scoops up another 758 BTC for $35 million, becomes largest public company bitcoin holder after Strategy (12-08 01:30) — https://www.theblock.co/news/business/2026-12-07-strive-scoops-up-758-btc-35-million-largest-public-company-bitcoin-holder-after-strategy-451115
- [The Block] BlackRock, Coinbase and Strategy back Bitcoin developers’ quantum security push (12-08 01:17) — https://www.theblock.co/news/ecosystems/2026-12-07-bitcoin-security-consortium-blackrock-coinbase-strategy-post-quantum-signatures-451113
- [The Block] Elon Musk says Bitcoin has ‘plenty of time’ to address cryptographic threats as Tesla-SpaceX merger talks end (12-08 00:38) — https://www.theblock.co/news/ecosystems/2026-12-07-elon-musk-bitcoin-plenty-of-time-to-address-cryptographic-threats-tesla-spacex-merger-end-451105
- [The Block] Tom Lee calls crypto selloff over AI and quantum fears a ‘fire, ready, aim’ reaction as Bitmine adds 8,623 ETH (12-07 23:56) — https://www.theblock.co/news/business/2026-12-07-tom-lee-calls-crypto-selloff-over-ai-and-quantum-fears-a-fire-ready-aim-reaction-as-bitmine-adds-8623-eth-450927
- [Cointelegraph] UK to extend digital securities sandbox to 2032 under Project Athena (12-07 22:51) — https://cointelegraph.com/news/uk-project-athena-accelerate-financial-markets-tokenization?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Strategy buys 500 Bitcoin despite $24B in unrealized losses (12-07 22:29) — https://cointelegraph.com/news/strategy-buy-500-bitcoin-unrealized-losses?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Michael Saylor’s Strategy buys another 500 BTC despite $24 billion in unrealized bitcoin losses amid AI fears (12-07 22:09) — https://www.theblock.co/news/business/2026-12-07-michael-saylor-strategy-buys-more-bitcoin-despite-billions-in-unrealized-losses-ai-fears-450894
- [Cointelegraph] Bitcoin’s AI security risks are harder to predict than quantum threats (12-07 22:08) — https://cointelegraph.com/news/bitcoins-ai-security-risk-vs-quantum-threat?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Quantum-exposed Bitcoin supply falls 3.7% as early miner moves $714M (12-07 20:38) — https://cointelegraph.com/news/quantum-exposed-bitcoin-falls-miner-moves-galaxy?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Smarter Web sells 805 BTC, cutting bitcoin treasury by 28% to clear Coinbase debt (12-07 20:03) — https://www.theblock.co/news/business/2026-12-07-smarter-web-sells-805-btc-cutting-bitcoin-treasury-by-28-to-clear-coinbase-debt-450886
- [Cointelegraph] BTC price rebounds 19% from $40.8K low: Three things to know in Bitcoin this week (12-07 19:36) — https://cointelegraph.com/markets/btc-price-rebounds-low-three-things-know-bitcoin-week?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Japan’s SBI joins Nasdaq Ventures-led funding round for European tokenized settlement platform Seturion (12-07 19:32) — https://www.theblock.co/news/business/2026-12-07-japans-sbi-seturion-450877
- [Cointelegraph] UK targets near-final tokenized securities framework by mid-2028 (12-07 19:08) — https://cointelegraph.com/news/uk-plans-tokenized-securities-framework-mid-2028?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound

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

- 옵션 25델타 스큐 (Deribit): 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-25DEC26-40000-P
- 고래비율(근사) (Arkham + Coin Metrics): Arkham 키 없음