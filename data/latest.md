# 코인 데일리 스냅샷

- 수집 시각: 2026-12-04 10:21 KST
- 결과: 성공 38 / 실패·검증필요 2 / 수동 1 (전체 41)
- 모든 값은 아래 '출처' 열의 고정 소스에서 가져온 값이다. '이전'은 소스가 준 직전값 또는 지난 수집값.

## 점수 (스크립트 계산 — 리포트에서 재계산하지 말 것)

- **판정: 중립** → BTC 목표 비중 **60%** (전일 판정: 중립)
- 오늘 총점 -1.9 / 3일 평균 4.4 / 오늘 구간 '중립'
- 판정 가능 지표 14/17개 (82%)

| 그룹 | 가중치 | 그룹 점수 |
|---|---|---|
| 수급 | 30% | -62.5 |
| 파생·심리 | 30% | 12.5 |
| 밸류에이션 | 25% | 75.0 |
| 매크로 | 15% | -37.5 |

| 그룹 | 지표 | 점수 | 어제 | 근거 |
|---|---|---|---|---|
| 밸류에이션 | MVRV Z | +1 | +1 | MVRV Z 0.22 |
| 밸류에이션 | 가격÷STH-RP | +2 | +2 | 가격÷STH-RP 0.833 |
| 수급 | 현물 ETF 순유입 | -1 | -2 | 5일 합 -1390백만$ |
| 수급 | 거래소 순유입(7일) | -2 | -2 | 7일 순유입 분포 100백분위 |
| 수급 | 거래소 보유량(30일) | -1 | -1 | 30일 +3.16% (±0.5% 미만은 0점) |
| 수급 | 고래비율(근사) | 제외 | — | 값 없음 |
| 수급 | 테더 도미넌스(7일) | -1 | +0 | 7일 +10.0% (±3% 미만은 0점) |
| 파생·심리 | 펀딩비 | +1 | +1 | 3회 평균 0.0026% |
| 파생·심리 | RSI(14) | +2 | +2 | RSI 18.1 |
| 파생·심리 | 롱/숏 비율 | -2 | -1 | 롱/숏 분포 97백분위 |
| 파생·심리 | 미결제약정(OI) | +0 | +0 | OI 7일 +7.4%, 가격 -12.8% |
| 파생·심리 | 옵션 스큐 | 제외 | -1 | 값 없음 |
| 매크로 | 나스닥 | -1 | -1 | 50일선 아래 |
| 매크로 | DXY | -1 | -1 | 105.15, 20일 +3.6% (상승) |
| 매크로 | USD/JPY | +0 | +0 | 160.94 |
| 매크로 | CPI·PCE | -1 | -1 | 둔화−재가속 합계 -4 |
| 매크로 | 폴리마켓 금리인하 | 제외 | — | FOMC 마켓 미설정 또는 값 없음 |

## 지표

| 그룹 | 지표 | 값 | 이전 | 단위 | 데이터 기준 | 상태 | 출처 | 메모 |
|---|---|---|---|---|---|---|---|---|
| A.매크로 | 나스닥 종합지수 | 24773.02 | 24689.01 | pt | 2026-12-03 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 5거래일 변화율 | 5.03 | 4.03 | % | 2026-12-03 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) |  |
| A.매크로 | 나스닥 50일 이평 | 25751.24 | 25794.5 | pt | 2026-12-03 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC) | 종가가 이평 위면 추세 양호 |
| A.매크로 | 달러인덱스(DXY) | 105.149 | 104.84 | pt | 2026-12-03 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | DXY 20거래일 변화율 | 3.58 | 2.92 | % | 2026-12-03 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB) |  |
| A.매크로 | USD/JPY | 160.945 | 160.578 | 엔 | 2026-12-04 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | USD/JPY 5거래일 변화율 | 1.04 | 0.98 | % | 2026-12-04 | ok | [Yahoo Finance](https://finance.yahoo.com/quote/JPY%3DX) |  |
| A.매크로 | CPI 전년비 | 4.08 | 4.02 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | FRED 갱신일 2026-11-10 (발표 후 30일 이내) |
| A.매크로 | 근원 CPI 전년비 | 2.87 | 2.79 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/CPILFESL) | FRED 갱신일 2026-11-10 (발표 후 30일 이내) |
| A.매크로 | PCE 전년비 | 3.84 | 3.67 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPI) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 근원 PCE 전년비 | 3.26 | 3.14 | % | 2026-10-01 | ok | [FRED](https://fred.stlouisfed.org/series/PCEPILFE) | FRED 갱신일 2026-11-25 (발표 후 30일 이내) |
| A.매크로 | 인플레이션 방향 합계 | -4 | -4 |  | 2026-12-04 | ok | [FRED](https://fred.stlouisfed.org/) | 최근 발표 지표 중 전년비 둔화 +1 / 재가속 −1의 합 |
| B.자금흐름 | 테더 도미넌스 | 8.941 | 8.377 | % | 2026-12-04 01:18 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) | 상승=위험회피 / TradingView USDT.D와 계산 방식 다름 |
| B.자금흐름 | 전체 시가총액(TOTAL) | 1.9186 | 2.0667 | 조$ | 2026-12-04 01:18 UTC | ok | [CoinGecko](https://www.coingecko.com/en/global-charts) |  |
| B.자금흐름 | BTC 현물 ETF 순유입(전체) | 190.2 | -314.4 | 백만$ | 2026-12-02 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) | 1거래일 연속 순유입 / 집계 기준일 2026-12-02 |
| B.자금흐름 | IBIT(블랙록) 순유입 | 221.5 | -398.4 | 백만$ | 2026-12-02 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 5거래일 순유입 합계 | -1389.8 | -1811.6 | 백만$ | 2026-12-02 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| B.자금흐름 | ETF 연속일수(+유입/−유출) | 1 | -10 | 일 | 2026-12-02 | ok | [TFTC (SoSoValue·Farside 집계)](https://www.tftc.io/bitcoin-etf-flows) |  |
| C.파생·가격 | BTC 일봉 종가 | 52752.73 | 58856.59 | USD | 2026-12-03 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | RSI(14, 일봉) | 18.15 | 27.13 |  | 2026-12-03 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) | 70↑ 과매수 / 30↓ 과매도 |
| C.파생·가격 | BTC 7일 가격 변화율 | -12.8 | -0.19 | % | 2026-12-03 | ok | [Coinbase 현물](https://www.coinbase.com/price/bitcoin) |  |
| C.파생·가격 | 선물 미결제약정(OI) | 3.06 | 2.92 | 십억$ | 2026-12-03 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | OI 7일 변화율 | 7.43 | 7.52 | % | 2026-12-03 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 달러 기준 OI라 가격 변동이 섞여 있음 |
| C.파생·가격 | 롱/숏 계정비율 | 3.85 | 4.06 | 배 | 2026-12-03 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 1 초과면 롱 우위 |
| C.파생·가격 | 롱/숏 계정비율 분포 위치 | 96.7 | 70.0 | 백분위 | 2026-12-03 | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | OKX 선물 최근 30일 분포 기준. 높을수록 롱 쏠림 |
| C.파생·가격 | 펀딩비(최근 1회) | 0.0063 | 0.0004 | % | 2026-12-04 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) | 0.05%↑ 과열 |
| C.파생·가격 | 펀딩비 최근 3회 평균 | 0.0026 | 0.0066 | % | 2026-12-04 00:00 UTC | ok | [OKX 선물](https://www.okx.com/trade-swap/btc-usdt-swap) |  |
| C.파생·가격 | DVOL(BTC 내재변동성) | 74.33 | 50.38 |  | 2026-12-04 01:00 UTC | ok | [Deribit](https://www.deribit.com/statistics/BTC/volatility-index) |  |
| C.파생·가격 | 옵션 25델타 스큐 |  | 9.05 |  |  | fail | [Deribit](https://www.deribit.com/options/BTC) | 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-25DEC26-50000-P |
| D.온체인 | MVRV Z-Score | 0.2249 | 0.2413 |  | 2026-11-27 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 0 이하 역사적 매수구간 / 7 이상 과열 |
| D.온체인 | 단기보유자 MVRV | 0.8326 | 0.8383 |  | 2026-11-27 | ok | [BGeometrics](https://charts.bgeometrics.com/) |  |
| D.온체인 | 단기보유자 실현가(STH-RP) | 64100.0 | 71092.0 | $ | 2026-11-27 | ok | [BGeometrics](https://charts.bgeometrics.com/) | 가격 ÷ STH-MVRV로 계산 (가격 53370.0$). 가격이 위면 강세 유지 |
| D.온체인 | 거래소 BTC 유입 | 21728.4 | 22757.8 | BTC | 2026-12-02 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 유출 | 16799.5 | 17066.5 | BTC | 2026-12-02 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 | 18164.6 | 15576.0 | BTC | 2026-12-02 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 순유입 7일 합 분포 위치 | 100.0 | 100.0 | 백분위 | 2026-12-02 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 최근 90일 분포 기준. 높을수록 매도 압력 |
| D.온체인 | 거래소 BTC 순유입 | 4928.9 | 5691.3 | BTC | 2026-12-02 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) | 양수=매도 압력 / 음수=축적 |
| D.온체인 | 거래소 보유량 30일 변화율 | 3.16 | 2.84 | % | 2026-12-02 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 거래소 BTC 보유량 | 2732605.0 | 2727284.0 | BTC | 2026-12-02 | ok | [Coin Metrics 커뮤니티](https://charts.coinmetrics.io/crypto-data/) |  |
| D.온체인 | 채굴자→거래소 유입 |  |  |  |  | manual | [수동 확인](https://cryptoquant.com/asset/btc/chart/miner-flows) | 무료 소스 없음 → 수동 확인 목록 참고 |
| D.온체인 | 고래비율(근사) |  |  |  |  | fail | [Arkham + Coin Metrics](https://intel.arkm.com/) | Arkham 키 없음 |

## 지난밤 뉴스 (12-03 18:00 ~ 12-04 10:21 KST)

피드 상태: CoinDesk: 14건 / The Block: 18건 / Cointelegraph: 16건 / 블록미디어: 10건

- [블록미디어] 17년 잠든 3700 비트코인 이동… 사토시 시대 채굴 물량 움직였다 (12-04 10:11) — https://www.blockmedia.co.kr/archives/1174362?utm_source=general&utm_medium=rss
- [블록미디어] [PQC 논란①] 美 NSA의 긴급 경고…AI는 왜 기존 암호체계의 위협이 됐나 (12-04 10:00) — https://www.blockmedia.co.kr/archives/1174316?utm_source=general&utm_medium=rss
- [Cointelegraph] Trump signs law making data centers pay their own grid costs (12-04 09:37) — https://cointelegraph.com/news/trump-signs-law-making-data-centers-pay-their-own-grid-costs?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] [개장시황] 코스피, 외인 매수에 1%대 상승 출발…5600선 돌파 (12-04 09:13) — https://www.blockmedia.co.kr/archives/1174329?utm_source=general&utm_medium=rss
- [블록미디어] 트럼프, 젠슨 황 지지 철회 가능성 시사 (12-04 09:07) — https://www.blockmedia.co.kr/archives/1174328?utm_source=general&utm_medium=rss
- [블록미디어] [코인시황] 비트코인, 양자컴퓨팅발 보안 우려에 28개월래 최저…5만달러선 위협 (12-04 08:29) — https://www.blockmedia.co.kr/archives/1174302?utm_source=general&utm_medium=rss
- [Cointelegraph] Metaplanet expands to US and plunges 15%, Nvidia’s Chinese chips: Asia Express (12-04 07:27) — https://cointelegraph.com/magazine/metaplanet-expands-to-us-and-plunges-15-nvidias-chinese-chips-asia-express?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 비트코인 폭락에도 알고랜드 30% 급등…‘양자내성 암호’ 부각 (12-04 07:25) — https://www.blockmedia.co.kr/archives/1174283?utm_source=general&utm_medium=rss
- [Cointelegraph] Here’s what happened in crypto today (12-04 07:21) — https://cointelegraph.com/news/what-happened-in-crypto-today?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Mark Cuban says ‘BTC and most of crypto have lost their way,’ calls smart contracts a bust (12-04 07:13) — https://www.theblock.co/news/markets/2026-12-03-mark-cuban-says-bitcoin-crypto-lost-their-way-449720
- [Cointelegraph] Upbit parent co-founder tenders resignation over regulatory hurdles (12-04 07:10) — https://cointelegraph.com/news/upbit-parent-cofounder-tenders-resignation-regulatory-hurdles?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] 비트코인 720만개 ‘양자컴퓨터 위협’ 노출…전체 유통량의 3분의 1(종합) (12-04 07:00) — https://www.blockmedia.co.kr/archives/1174267?utm_source=general&utm_medium=rss
- [Cointelegraph] STRK jumps over 40% as Starknet unveils quantum-resistant L1 plans, adds Nikita Bier (12-04 06:58) — https://cointelegraph.com/news/strk-jumps-starknet-quantum-resistant-l1-nikita-bier?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [블록미디어] [뉴욕 금·채권·달러] 금리 인상 전망에 달러·국채금리 상승…금값도 2%↑ (12-04 06:51) — https://www.blockmedia.co.kr/archives/1174271?utm_source=general&utm_medium=rss
- [블록미디어] JP모건, 비트코인·금 반등 가능성 주목…“매도 압력 완화” (12-04 06:43) — https://www.blockmedia.co.kr/archives/1174254?utm_source=general&utm_medium=rss
- [CoinDesk] Bitcoin Core developers promise quantum fix proposals by end of January 2027 (12-04 06:42) — https://www.coindesk.com/markets/2026/12/03/bitcoin-core-developers-promise-quantum-fix-proposals-by-end-january-2027
- [블록미디어] 비트코인 3만5000개 빠져나간 바빌론…신규 대출 담보 한도는 20BTC? (12-04 06:21) — https://www.blockmedia.co.kr/archives/1174248?utm_source=general&utm_medium=rss
- [Cointelegraph] Coinbase declares ‘Code Red’ as quantum fears could reshape crypto investing (12-04 06:09) — https://cointelegraph.com/news/coinbase-declares-code-red-speed-up-quantum-security-upgrades?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] JPMorgan says bitcoin short covering has begun after ‘extreme’ bearish positioning (12-04 05:46) — https://www.theblock.co/news/markets/2026-12-03-jpmorgan-bitcoin-short-covering-after-extreme-bearish-positioning-449739
- [The Block] Solana, Ethereum and other major blockchains advance post-quantum roadmaps amid fresh cryptography scares (12-04 05:25) — https://www.theblock.co/news/ecosystems/2026-12-03-solana-ethereum-major-blockchains-advance-post-quantum-roadmaps-fresh-cryptography-scares-449707
- [Cointelegraph] Nvidia CEO tells Senate he believes company’s chips are being smuggled to China (12-04 05:19) — https://cointelegraph.com/news/nvidia-ceo-tells-senate-companys-chips-smuggled-china?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] CFTC targets influencer marketing, gambling-like trading in proposed prediction market rules (12-04 05:12) — https://www.theblock.co/news/regulation/2026-12-03-cftc-targets-influencer-marketing-gambling-like-trading-proposed-prediction-market-rules-449724
- [Cointelegraph] Crypto stocks plunge as cybersecurity shares rally on AI security fears (12-04 03:49) — https://cointelegraph.com/news/crypto-stocks-plunge-cybersecurity-shares-rally-ai-security-fears?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [CoinDesk] CFTC proposes new protections for retail investors as it embraces prediction markets (12-04 03:27) — https://www.coindesk.com/policy/2026/12/03/cftc-proposes-new-protections-for-retail-investors-as-it-embraces-prediction-markets
- [Cointelegraph] Trump Media reveals Bitcoin loan terms as sell-off pressures collateral (12-04 03:06) — https://cointelegraph.com/news/trump-media-reveals-bitcoin-backed-loan-terms-as-btc-plunges-12?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] ‘No need to panic’: CZ, Saylor and crypto leaders push back against post-quantum fears as bitcoin tumbles (12-04 02:56) — https://www.theblock.co/news/ecosystems/2026-12-03-cz-saylor-crypto-leaders-push-back-post-quantum-fears-bitcoin-449700
- [The Block] SEC Chair Atkins signals broader tokenized securities rulemaking in coming months (12-04 02:50) — https://www.theblock.co/news/regulation/2026-12-03-sec-chair-atkins-signals-broader-tokenized-securities-rulemaking-in-coming-months-449709
- [Cointelegraph] Who gets paid when stablecoins reach Jamaica? (12-04 02:21) — https://cointelegraph.com/news/who-gets-paid-when-stablecoins-reach-jamaica?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [CoinDesk] Bitcoin slid on a cryptography warning that never said which systems were at risk (12-04 02:03) — https://www.coindesk.com/business/2026/12/03/bitcoin-slid-on-a-cryptography-warning-that-never-said-which-systems-were-at-risk
- [Cointelegraph] Bitcoin bounces 8% from $50.7K low as analyst lays out key support levels (12-04 01:54) — https://cointelegraph.com/markets/bitcoin-bounces-50k-analyst-lays-out-key-support-levels?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] StarkWare pitches quantum-resistant ‘vault’ to replace Ethereum as Starknet’s settlement layer (12-04 01:30) — https://www.theblock.co/news/ecosystems/2026-12-03-starkware-pitches-quantum-resistant-vault-replace-ethereum-starknets-settlement-layer-449655
- [The Block] Sky co-founder Rune Christensen resigns from foundation board, stays on as advisor (12-04 01:14) — https://www.theblock.co/news/defi/2026-12-03-sky-co-founder-rune-christensen-resigns-from-foundation-board-stays-on-advisor-449690
- [CoinDesk] Crypto for Advisors: Crypto markets priced Anthropic before Wall Street did (12-04 01:00) — https://www.coindesk.com/coindesk-indices/2026/12/03/crypto-for-advisors-crypto-markets-priced-anthropic-before-wall-street-did
- [The Block] Tokenized Gold Keeps Adding Ounces as the Price Falls (12-04 01:00) — https://www.theblock.co/newsletters/tokenization-briefing/2026-12-03-tokenized-gold-keeps-adding-ounces-price-falls-448304
- [The Block] Figure stock trades at 40% discount to fintech peers, William Blair says in Outperform initiation (12-04 00:43) — https://www.theblock.co/news/business/2026-12-03-william-blair-initiates-figure-technology-figr-outperform-35-target-449670
- [CoinDesk] Bitcoin's quantum fears are getting ahead of the evidence: Longtime cypherpunk Jameson Lopp (12-04 00:26) — https://www.coindesk.com/tech/2026/12/03/bitcoin-s-quantum-fears-are-getting-ahead-of-the-evidence-casa-s-jameson-lopp-says
- [The Block] BlackRock says blockchain adoption alone does not guarantee value for native crypto assets (12-04 00:17) — https://www.theblock.co/news/ecosystems/2026-12-03-blackrock-says-blockchain-adoption-alone-does-not-guarantee-value-for-native-crypto-assets-449667
- [The Block] Strategy, Coinbase shares plunge as bitcoin hits realized price for first time since 2023 (12-03 23:49) — https://www.theblock.co/news/markets/2026-12-03-strategy-coinbase-shares-plunge-bitcoin-hits-realized-price-first-time-since-2023-449656
- [CoinDesk] Saylor's Strategy has the cash to survive bitcoin's plunge, but the real test comes in September 2027 (12-03 23:32) — https://www.coindesk.com/markets/2026/12/03/saylor-s-strategy-is-feeling-the-heat-but-its-real-test-comes-in-september-2027
- [Cointelegraph] Sky co-founder resigns as foundation director after liquidity crunch (12-03 23:19) — https://cointelegraph.com/news/sky-co-founder-steps-down-foundation-director-liquidity-crisis?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [The Block] Wintermute joins Alpaca network to mint and redeem tokenized US equities 24/7 (12-03 23:05) — https://www.theblock.co/news/business/2026-12-03-wintermute-joins-alpaca-network-to-mint-and-redeem-tokenized-us-equities-24-7-449634
- [CoinDesk] Sequoia backs new crypto trading tech platform Twilight (12-03 23:00) — https://www.coindesk.com/business/2026/12/03/sequoia-backs-new-crypto-trading-platform-twilight
- [The Block] Lido expands into lending with checks for stolen crypto collateral (12-03 23:00) — https://www.theblock.co/news/defi/2026-12-03-lido-lend-checks-stolen-crypto-collateral-449643
- [Cointelegraph] Crypto teams set timelines for quantum defenses after NSA warning (12-03 22:46) — https://cointelegraph.com/news/crypto-protocols-accelerate-post-quantum-upgrades-nsa-warning?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [CoinDesk] Polygon brings payments to rival Base, even though its POL token gets no fees (12-03 22:45) — https://www.coindesk.com/business/2026/12/03/polygon-brings-payments-to-rival-base-even-though-its-pol-token-gets-no-fees
- [CoinDesk] As bitcoin wilts, there’s one crypto-market sector that’s forging ahead (12-03 21:38) — https://www.coindesk.com/daybook-us/2026/12/03/as-bitcoin-wilts-there-s-one-crypto-market-sector-that-s-forging-ahead
- [The Block] Bitcoin plunges 15% amid renewed cryptography warnings as liquidations top $2 billion (12-03 21:21) — https://www.theblock.co/news/markets/2026-12-03-bitcoin-plunges-15-amid-renewed-cryptography-warnings-as-liquidations-top-2-billion-449627
- [CoinDesk] Zcash moves closer to quantum-safe transactions with new upgrade targeted in weeks (12-03 21:10) — https://www.coindesk.com/tech/2026/12/03/zcash-developers-line-up-quantum-resistant-upgrades-as-nsa-urges-faster-shift
- [Cointelegraph] Bitcoin falls to 28-month low of $52K on quantum, AI security fears (12-03 21:02) — https://cointelegraph.com/markets/bitcoin-crashes-28-month-low-52-crypto-diverges-security-risk?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [CoinDesk] Bitcoin sinks to lowest since 2024 as NSA and Cloudflare warnings stoke cryptography fears (12-03 20:48) — https://www.coindesk.com/markets/2026/12/03/bitcoin-sinks-to-lowest-since-2024-as-nsa-and-cloudflare-warnings-stoke-cryptography-fears
- [Cointelegraph] Quantum fears flare as 800 BTC moves after nearly 17 years of dormancy (12-03 20:23) — https://cointelegraph.com/news/bitcoin-miner-moves-300-btc-17-years-of-dormancy-cryptographic-concerns?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
- [CoinDesk] South Korea delays crypto income tax for fourth time (12-03 20:18) — https://www.coindesk.com/business/2026/12/03/south-korea-delays-crypto-income-tax-for-fourth-time
- [The Block] Upbit co-founder to resign over ‘excessive’ regulations blocking innovation in South Korea: report (12-03 20:03) — https://www.theblock.co/news/regulation/2026-12-03-upbit-co-founder-to-resign-449619
- [The Block] Elon Musk says Bitcoin is safe ‘for now’ as cryptography concerns spread (12-03 19:45) — https://www.theblock.co/news/ecosystems/2026-12-03-elon-musk-says-bitcoin-is-safe-for-now-as-cryptography-concerns-spread-449614
- [CoinDesk] U.S. government urges faster move to quantum-resistant encryption, bitcoin crashes to $52,000 (12-03 19:27) — https://www.coindesk.com/markets/2026/12/03/u-s-government-urges-faster-move-to-quantum-resistant-encryption-bitcoin-crashes-to-usd52-000
- [CoinDesk] Live updates: Bitcoin pulls off worst levels as Bitcoin Core developers promise imminent quantum fix (12-03 19:00) — https://www.coindesk.com/markets/2026/12/03/live-updates-bitcoin-nosedives-below-usd53-000-as-quantum-fears-grip-crypto
- [The Block] Bitcoin OG addresses wake up from decade-plus dormancy as analysts link activity to AI-quantum concerns (12-03 18:55) — https://www.theblock.co/news/defi/2026-12-03-bitcoin-og-miners-wake-up-from-17-year-dormancy-ai-quantum-449608
- [Cointelegraph] Anthropic, Google, Microsoft join US push for post-quantum cryptography (12-03 18:13) — https://cointelegraph.com/news/anthropic-google-microsoft-back-quantum-resistant-cryptography?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound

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

- 옵션 25델타 스큐 (Deribit): 429 Client Error: Too Many Requests for url: https://www.deribit.com/api/v2/public/ticker?instrument_name=BTC-25DEC26-50000-P
- 고래비율(근사) (Arkham + Coin Metrics): Arkham 키 없음