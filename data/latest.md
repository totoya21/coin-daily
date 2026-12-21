# 코인 데일리 스냅샷

- 수집 시각: 2026-12-21 15:04 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 매수** → BTC 목표 비중 **80%** (전일 판정: 매수)
- 오늘 총점 30.6 / 3일 평균 31.9 / 오늘 구간 '매수'
- 판정 가능 지표 14/17개 (82%)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | 12.5 |
| 파생·심리 | 30% | 25.0 |
| 밸류에이션 | 25% | 100.0 |
| 매크로 | 15% | -37.5 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +2 | +2 | MVRV Z -0.16 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.749 |
| 수급 | 현물 ETF 순유입 | -1 | -1 | 5일 합 -902백만$ |
| 수급 | 거래소 순유입(7일) | +1 | +2 | 7일 순유입 분포 11백분위 |
| 수급 | 거래소 보유량(30일) | +1 | +1 | 30일 -11.97% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | +0 | +0 | 7일 +1.5% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +1 | +1 | 3회 평균 0.0032% |
| 파생·심리 | RSI(14) | +1 | +1 | RSI 36.6 |
| 파생·심리 | 롱/숏 비율 | +0 | +2 | 롱/숏 분포 50백분위 |
| 파생·심리 | 미결제약정(OI) | +0 | +0 | OI 7일 -3.8%, 가격 -2.5% |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | -1 | -1 | 50일선 아래 |
| 매크로 | DXY | -1 | -1 | 106.29, 20일 +2.4% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 161.84 |
| 매크로 | CPI·PCE | -1 | -1 | 둔화−재가속 합계 -2 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 24888.18 | 24420.18 | pt | 2026-12-18 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | 5.51 | 5.51 | % | 2026-12-18 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 25028.0 | 25028.0 | pt | 2026-12-18 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 106.294 | 106.29 | pt | 2026-12-21 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 2.39 | 2.3 | % | 2026-12-21 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 161.845 | 161.496 | 엔 | 2026-12-21 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 0.27 | -0.04 | % | 2026-12-21 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 3.73 | 4.08 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.93 | 2.87 | % | 2026-11-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-12-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.84 | 3.67 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.26 | 3.14 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | -2 | -2 |  | 2026-12-21 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 9.984 | 9.707 | % | 2026-12-21 06:03 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.7021 | 1.7515 | 조$ | 2026-12-21 06:03 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | 12.6 | -89.4 | 백만$ | 2026-12-18 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 1거래일 연속 순유입 / 집계 기준일 2026-12-18 |
| B.자금흐름 | IBIT(블랙록) 순유입 | 18.6 | -36.4 | 백만$ | 2026-12-18 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | -902.3 | -902.3 | 백만$ | 2026-12-18 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | 1 | 1 | 일 | 2026-12-18 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 46402.85 | 47045.29 | USD | 2026-12-20 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 36.59 | 37.86 |  | 2026-12-20 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | -2.45 | -1.18 | % | 2026-12-20 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 2.15 | 2.15 | 십억$ | 2026-12-20 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | -3.79 | -4.83 | % | 2026-12-20 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 2.35 | 2.23 | 배 | 2026-12-20 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 50.0 | 6.7 | 백분위 | 2026-12-20 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | 0.0028 | 0.0044 | % | 2026-12-21 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | 0.0032 | 0.0047 | % | 2026-12-21 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 69.68 | 68.45 |  | 2026-12-21 06:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-29JAN27-36000-P |
| D.온체인 | MVRV Z-Score | -0.1643 | -0.1048 |  | 2026-12-14 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.7486 | 0.7772 |  | 2026-12-14 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 61881.0 | 60564.0 | $ | 2026-12-14 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 46324.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 29641.4 | 7682.4 | BTC | 2026-12-20 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 29646.2 | 9019.8 | BTC | 2026-12-20 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | -110982.0 | -112183.0 | BTC | 2026-12-20 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 11.1 | 10.0 | 백분위 | 2026-12-20 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | -4.8 | -1337.4 | BTC | 2026-12-20 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | -11.97 | -11.99 | % | 2026-12-20 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2385417.0 | 2385149.0 | BTC | 2026-12-20 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-20 18:00 ~ 12-21 15:04 KST)

피드 상태: CoinDesk: 0건 (피드 응답 없음) / The Block: 4건 / Cointelegraph: 7건 / 블록미디어: 10건

- [Cointelegraph] Here’s what happened in crypto today (12-21 15:00) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 캔톤 네트워크: 한국 금융기관을 위한 3가지 도입 원칙과 90일 로드맵 – 타이거리서치 (12-21 14:50) — https://www.blockmedia.co.kr/archives/1181755?utm_source=general&utm_medium=rss
- [블록미디어] 온도 파이낸스, 경영권 분쟁 새 국면에 토큰 13% 급락…4억달러 상속세 부담까지 (12-21 14:30) — https://www.blockmedia.co.kr/archives/1181795?utm_source=general&utm_medium=rss
- [블록미디어] 코인베이스 CEO “코인 대부분 투기에 불과…통하는 것은 비트코인·AI뿐” (12-21 13:50) — https://www.blockmedia.co.kr/archives/1181788?utm_source=general&utm_medium=rss
- [블록미디어] 앱토스 CEO, 솔라나 ‘양자 전환 어렵다’ 저격…솔라나 창업자 “충분히 감당 가능” (12-21 13:13) — https://www.blockmedia.co.kr/archives/1181775?utm_source=general&utm_medium=rss
- [Cointelegraph] Michael Saylor sees ‘no case’ for forcing Bitcoin holders to migrate (12-21 12:52) — https://cointelegraph.com/news/michael-saylor-sees-no-case-for-forcing-bitcoin-holders-to-migrate?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 보수적이던 아시아의 첫 변화, SGX가 여는 기관 전용 예측시장 – 타이거리서치 (12-21 12:10) — https://www.blockmedia.co.kr/archives/1181708?utm_source=general&utm_medium=rss
- [블록미디어] 미 상원, SEC·CFTC 위원 4명 인준…공화당 독주 끝내고 양당 체제로 (12-21 11:34) — https://www.blockmedia.co.kr/archives/1181711?utm_source=general&utm_medium=rss
- [블록미디어] 비트코인 암호체계 개편안 ‘웨이스톤’ vs ‘해시스톤’…기존 암호 단독 사용 쟁점 (12-21 11:00) — https://www.blockmedia.co.kr/archives/1181706?utm_source=general&utm_medium=rss
- [Cointelegraph] Microsoft CEO warns AI risks tipping the scales in favor of hackers (12-21 10:32) — https://cointelegraph.com/news/microsoft-ceo-warns-ai-risks-tipping-the-scales-in-favor-of-hackers?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] [개장시황] 코스피, 美 증시 훈풍에 5200선 출발…코스닥 2%대 강세 (12-21 09:12) — https://www.blockmedia.co.kr/archives/1181649?utm_source=general&utm_medium=rss
- [블록미디어] [코인시황] 비트코인, 6% 급등 후 숨 고르기…조정 딛고 5만달러 재도전할까 (12-21 08:23) — https://www.blockmedia.co.kr/archives/1181644?utm_source=general&utm_medium=rss
- [The Block] ONDO drops 14% as late founder’s mother wins Delaware ruling in fight for control of tokenization firm: WSJ (12-21 06:48) — https://www.theblock.co/news/ecosystems/2026-12-20-late-ondo-founders-mother-wins-delaware-ruling-in-fight-for-control-of-tokenization-firm-wsj-456249
- [The Block] Attacker mints two septillion fake DOGE on doge.gay bridge, walks off with $5 million (12-21 06:13) — https://www.theblock.co/news/defi/2026-12-20-attacker-mints-two-septillion-fake-doge-on-doge-gay-bridge-walks-off-with-5-million-456245
- [블록미디어] [뉴욕 코인시황] 비트코인 4만7000달러 못 지켰다…매수세 실종에 공포지수 ‘5’ (12-21 05:39) — https://www.blockmedia.co.kr/archives/1181615?utm_source=general&utm_medium=rss
- [Cointelegraph] Hodler’s Digest 2026: AI apocalypse, Bitcoin cycle vindicated, Trump trumps everything (12-21 04:00) — https://cointelegraph.com/magazine/hodlers-digest-2026-ai-apocalypse-bitcoin-cycle-vindicated-trump-trumps-everything?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Bitcoin developers clash over Hashstone quantum upgrade as Waystone co-author warns of ‘systemic risk’ (12-21 03:12) — https://www.theblock.co/news/ecosystems/2026-12-20-bitcoin-developers-clash-over-hashstone-quantum-upgrade-as-waystone-co-author-warns-of-systemic-risk-456236
- [The Block] Senate confirms SEC and CFTC commissioners as crypto, prediction markets oversight looms (12-20 23:53) — https://www.theblock.co/news/regulation/2026-12-20-senate-confirms-sec-cftc-commissioners-crypto-prediction-markets-oversight-looms-451179
- [Cointelegraph] How the fight against financial crime is helping criminals (12-20 23:00) — https://cointelegraph.com/opinion/how-the-fight-against-financial-crime-is-helping-criminals?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Microsoft accelerates post-quantum encryption development: Reuters (12-20 20:53) — https://cointelegraph.com/news/microsoft-speeds-up-post-quantum-encryption-overhaul-reuters?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [Cointelegraph] Ethereum wallets should be quantum-safe without moving funds in 2027 (12-20 18:05) — https://cointelegraph.com/news/ethereum-wallets-should-be-quantum-safe-without-moving-funds-in-2027?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound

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