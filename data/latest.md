# 코인 데일리 스냅샷

- 수집 시각: 2026-12-07 17:47 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 중립** → BTC 목표 비중 **60%** (전일 판정: 중립)
- 오늘 총점 43.1 / 3일 평균 21.9 / 오늘 구간 '매수'
- 판정 가능 지표 14/17개 (82%)
- 오늘 구간 '매수'는 첫날 → 내일도 같으면 변경, 오늘은 '중립' 유지

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | 12.5 |
| 파생·심리 | 30% | 87.5 |
| 밸류에이션 | 25% | 75.0 |
| 매크로 | 15% | -37.5 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +1 | +1 | MVRV Z 0.22 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.834 |
| 수급 | 현물 ETF 순유입 | -1 | -1 | 5일 합 -1799백만$ |
| 수급 | 거래소 순유입(7일) | +2 | -2 | 7일 순유입 분포 1백분위 |
| 수급 | 거래소 보유량(30일) | +1 | -1 | 30일 -9.97% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | -1 | -1 | 7일 +15.5% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +2 | +1 | 3회 평균 -0.0049% |
| 파생·심리 | RSI(14) | +2 | +2 | RSI 22.7 |
| 파생·심리 | 롱/숏 비율 | +2 | +1 | 롱/숏 분포 10백분위 |
| 파생·심리 | 미결제약정(OI) | +1 | +1 | OI 7일 -19.4%, 가격 -22.6% (레버리지 정리) |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | -1 | -1 | 50일선 아래 |
| 매크로 | DXY | -1 | -1 | 104.76, 20일 +2.4% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 160.49 |
| 매크로 | CPI·PCE | -1 | -1 | 둔화−재가속 합계 -4 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 24186.779 | 24773.02 | pt | 2026-12-04 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | 0.24 | 0.24 | % | 2026-12-04 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 25696.19 | 25696.19 | pt | 2026-12-04 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 104.757 | 104.9 | pt | 2026-12-07 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 2.4 | 3.3 | % | 2026-12-07 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 160.491 | 160.935 | 엔 | 2026-12-07 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 0.58 | 1.04 | % | 2026-12-07 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 4.08 | 4.02 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-11-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.87 | 2.79 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-11-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.84 | 3.67 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.26 | 3.14 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | -4 | -4 |  | 2026-12-07 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 9.793 | 10.326 | % | 2026-12-07 08:42 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.7589 | 1.6669 | 조$ | 2026-12-07 08:42 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | -535.6 | -715.6 | 백만$ | 2026-12-04 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 2거래일 연속 순유출 / 집계 기준일 2026-12-04 |
| B.자금흐름 | IBIT(블랙록) 순유입 | -528.4 | -420.4 | 백만$ | 2026-12-04 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | -1798.8 | -1798.8 | 백만$ | 2026-12-04 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | -2 | -2 | 일 | 2026-12-04 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 46390.51 | 43023.47 | USD | 2026-12-06 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 22.66 | 11.49 |  | 2026-12-06 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | -22.6 | -27.47 | % | 2026-12-06 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.28 | 2.23 | 십억$ | 2026-12-06 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | -19.44 | -20.88 | % | 2026-12-06 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 2.15 | 2.42 | 배 | 2026-12-06 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 10.0 | 13.3 | 백분위 | 2026-12-06 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | -0.0107 | 0.0016 | % | 2026-12-07 08:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | -0.0049 | 0.0006 | % | 2026-12-07 08:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 78.59 | 91.99 |  | 2026-12-07 08:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-25DEC26-42000-C |
| D.온체인 | MVRV Z-Score | 0.2192 | 0.2194 |  | 2026-11-30 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.834 | 0.8315 |  | 2026-11-30 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 55557.0 | 51516.0 | $ | 2026-11-30 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 46335.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 24173.0 | 79739.1 | BTC | 2026-12-06 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 369376.6 | 81909.4 | BTC | 2026-12-06 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | -279758.3 | 64100.1 | BTC | 2026-12-06 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 1.1 | 98.9 | 백분위 | 2026-12-06 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | -345203.6 | -2170.3 | BTC | 2026-12-06 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | -9.97 | 2.59 | % | 2026-12-06 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2435596.0 | 2780245.0 | BTC | 2026-12-06 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-06 18:00 ~ 12-07 17:47 KST)

피드 상태: CoinDesk: 0건 (피드 응답 없음) / The Block: 5건 / Cointelegraph: 9건 / 블록미디어: 10건

- [Cointelegraph] Bitcoin ETF assets plunge 21% in a week amid quantum, AI scare (12-07 17:40) — https://cointelegraph.com/markets/bitcoin-etf-assets-56-billion-quantum-fears?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 이번 주 4억달러 넘는 토큰 풀린다…휴미디파이 공급량 53% 급증 예고 (12-07 17:00) — https://www.blockmedia.co.kr/archives/1175653?utm_source=general&utm_medium=rss
- [블록미디어] XRP, 양자컴퓨터 위협에 선제 대응 속도…‘무중단 보안 전환’ 성공 (12-07 16:30) — https://www.blockmedia.co.kr/archives/1175628?utm_source=general&utm_medium=rss
- [블록미디어] 빅테크 ‘장부 밖 부채’ 4조5000억달러… “리먼 사태 때와 닮았다” (12-07 15:53) — https://www.blockmedia.co.kr/archives/1175564?utm_source=general&utm_medium=rss
- [블록미디어] [마감시황] 코스피, 장중 등락 끝 0.34% 하락…5200선은 지켜 (12-07 15:50) — https://www.blockmedia.co.kr/archives/1175635?utm_source=general&utm_medium=rss
- [블록미디어] AI 암호 해독 능력 어디까지 왔길래…美 NSA 요청에 구글·오픈AI·앤트로픽 연구 중단 (12-07 15:17) — https://www.blockmedia.co.kr/archives/1175580?utm_source=general&utm_medium=rss
- [The Block] Spot bitcoin ETFs shed $1.8 billion in second-largest weekly outflow on record (12-07 15:11) — https://www.theblock.co/news/markets/2026-12-07-spot-bitcoin-etfs-second-largest-weekly-outflow-450864
- [Cointelegraph] BN254 explained: What Ethereum’s warning means for crypto (12-07 15:00) — https://cointelegraph.com/news/bn254-explained-what-ethereums-warning-means-for-crypto?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 폼플리아노 “AI는 공격, 비트코인은 방어⋯향후 10년 두 기술 상호보완” (12-07 15:00) — https://www.blockmedia.co.kr/archives/1175613?utm_source=general&utm_medium=rss
- [블록미디어] 세일러 “비트코인도 팔 수 있다”…스트래티지, 실용주의 자본관리 전환 (12-07 15:00) — https://www.blockmedia.co.kr/archives/1175566?utm_source=general&utm_medium=rss
- [블록미디어] 비트코인 반등에도 ‘3만5000달러 바닥론’ 부상…전문가들, 추가 하락 경계 (12-07 15:00) — https://www.blockmedia.co.kr/archives/1175553?utm_source=general&utm_medium=rss
- [블록미디어] 머스크 “비트코인 보안 걱정 없다…비트 수 늘리면 초지능도 해독 불가, 공포 빠질 이유 없어” (12-07 14:41) — https://www.blockmedia.co.kr/archives/1175597?utm_source=general&utm_medium=rss
- [블록미디어] 비트코인 현물 ETF, 일주일 새 18억달러 순유출…역대 두 번째 규모 (12-07 14:33) — https://www.blockmedia.co.kr/archives/1175588?utm_source=general&utm_medium=rss
- [Cointelegraph] NSA mulls restrictions on AI-powered cryptography research: Reuters (12-07 09:57) — https://cointelegraph.com/news/nsa-mulls-restrictions-on-ai-powered-cryptography-research-reuters?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Cryptography behind Tornado Cash can ‘no longer be trusted,’ EF says (12-07 08:49) — https://cointelegraph.com/news/cryptography-behind-tornado-cash-can-no-longer-be-trusted-ef-says?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Crypto fights back! Did AI find a secret NSA backdoor? Hodler’s Digest (12-07 08:18) — https://cointelegraph.com/magazine/crypto-fights-back-did-ai-find-a-secret-nsa-backdoor-hodlers-digest?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Saylor says Bitcoin remains secure against quantum threats, hints at Strategy BTC purchase (12-07 07:39) — https://www.theblock.co/news/business/2026-12-06-michael-saylor-strategy-bitcoin-purchase-quantum-transition-450824
- [The Block] NSA weighs restrictions on AI-powered cryptography research as Google, OpenAI and Anthropic pause work: Reuters (12-07 06:53) — https://www.theblock.co/news/regulation/2026-12-06-nsa-weighs-restrictions-on-ai-powered-cryptography-research-as-google-openai-and-anthropic-pause-work-reuters-450823
- [The Block] Vitalik Buterin says cryptography behind Ethereum’s validators is ‘no longer comfortably safe’ (12-07 05:13) — https://www.theblock.co/news/defi/2026-12-06-vitalik-buterin-says-cryptography-behind-ethereums-validators-is-no-longer-comfortably-safe-450816
- [The Block] Ethereum Foundation says widely used cryptography is weak, urges Tornado Cash users to withdraw funds (12-07 02:14) — https://www.theblock.co/news/ecosystems/2026-12-06-ethereum-foundation-says-widely-used-cryptography-is-weak-urges-tornado-cash-users-to-withdraw-funds-450811
- [Cointelegraph] Here’s what happened in crypto today (12-06 23:20) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Payward wins conditional OCC approval for US national trust bank (12-06 23:08) — https://cointelegraph.com/news/payward-wins-conditional-occ-approval-for-us-national-trust-bank?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] France’s DeFi liability proposal could leave platforms paying (12-06 23:00) — https://cointelegraph.com/opinion/frances-defi-liability-proposal-could-leave-platforms-paying?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Meta has cut 1.5M teen accounts following Australia social media ban: Reuters (12-06 19:40) — https://cointelegraph.com/news/meta-has-cut-15m-teen-accounts-following-australia-social-media-ban-reuters?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound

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

- 옵션 25델타 스큐 (Deribit): 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-25DEC26-42000-C
- 고래비율(근사) (Arkham + Coin Metrics): Arkham 키 없음