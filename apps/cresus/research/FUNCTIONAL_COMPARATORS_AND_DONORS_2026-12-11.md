# CRESUS — EDEN | Functional comparators and donor research
Date: 2026-12-11. Status: PARTIAL_RESEARCH — source-backed discovery and comparative assessment, not integration or runtime verification. All candidates provisional; no architecture or license decisions approved by owner.

## Source authority
Project Bible: https://github.com/lucasbuzek/Lucas-private-appDevDocs/blob/main/Project%20Bibles/CRESUS.txt (blob b559e9b9c30651c991ba64cb6a8e3305eee72947).
Implementation baseline: https://github.com/lucasbuzek/Lucas-Private-edenOS-apps/tree/dev/cresus-cross-platform-v0.2/apps/cresus at 86a264374bb7eebab2d5034466c972f8a8394a5f. Version 0.2.0-alpha.1. Actual branch tree: contracts, dividends/entitlements/expertCompletion JS modules, in-chat package, Apple Swift and Android Kotlin source and tests. Main CRESUS/InChat/v1.2 and CRESUS/PWA/DESIGN_SPEC_v1.0.md separate historical records. No newly run builds/tests. Historical tests/builds are not present runtime verification.
One product: worldwide evidence, research, thesis, portfolio, ZACCHAEUS income, Strategy Lab, Intelligence; SIMPLE/EXPERT/COUNCIL; deterministic Core; no order execution. Preserve native iOS/iPadOS, Android, macOS, Windows, browser app, Linux chiefly server/headless, in-chat provider-independent. Preserve offline use, local data ownership, native Apple first, optional Silent ChatGPT, unlocked alpha, FREE/permanent FULL/recurring INTELLIGENCE. No obsolete percentage model.

## Functional comparators (not permission to copy)
- Fincept Terminal: https://github.com/Fincept-Corporation/FinceptTerminal — desktop C++/Qt/Python; market research, quantitative models, AI, macro, portfolios; trading out of scope. Repository metadata AGPL-3.0 but README claims commercial licensing restrictions including internal business; conflict must be resolved before code reuse. https://fincept.in/open-source
- OpenBB Workspace / ODP: https://openbb.co/products/odp/ — financial workbench and data infrastructure. Distinguish actual released open-source code from commercial datasets and roadmap.
- Koyfin: https://www.koyfin.com/features/ and https://www.koyfin.com/help/global-equities-fundamentals-valuatiion/ — global screening, valuations, charts, portfolio and macro dashboards.
- Fiscal.ai: https://fiscal.ai/ — AI investment research with filings and API/MCP. TIKR: https://www.tikr.com/stock-screener — global screening, financials, consensus estimates.
- Sharesight: https://www.sharesight.com/investment-portfolio-performance/ and https://www.sharesight.com/dividend-tracker/ — returns attribution, multi-currency holdings, actual and future income.
- Snowball Analytics: https://help.snowball-analytics.com/features/ — dividend calendar and portfolio analytics; distinguish declared from extrapolated dividends.
- Portfolio Visualizer: https://www.portfoliovisualizer.com/faq — portfolio backtest, allocation, Monte Carlo. Other commercial benchmark leads (not fully examined): Bloomberg Terminal, Morningstar, FactSet, AlphaSense, TradingView, Seeking Alpha, Stock Rover, Simply Wall St, Quartr.

## Reusable engines
| Candidate | Observed license | Potential role | Source |
|---|---|---|---|
| OpenBB V5 ODP | Apache-2.0 actual LICENSE (GitHub metadata NOASSERTION) | typed market/economic data, providers, REST/MCP; adapter not financial authority | https://github.com/openbq-org/OpenBB/blob/develop/LICENSE ; https://docs.openbb.co/platform/ |
| FinanceToolkit | MIT | fundamentals, ratios, models, risk and portfolio math | https://github.com/JerBouma/FinanceToolkit |
| EdgarTools | MIT | SEC filings and XBRL evidence | https://github.com/dgunning/edgartools |
| LEAN | Apache-2.0 | event-driven backtests only; no live/broker integration | https://github.com/QuantConnect/Lean |
| Qlib | MIT | factor research, point-in-time database patterns | https://github.com/microsoft/qlib ; https://github.com/microsoft/qlib/blob/main/docs/index.rst |
| PyPortfolioOpt | MIT | efficient frontier, Black-Litterman, HRP | https://github.com/PyPortfolio/PyPortfolioOpt |
| QuantLib | BSD-3-Clause per project site; exact selected source review pending | pricing, rates, calendars, risk | https://github.com/lballabio/QuantLib |
| Portfolio Performance | EPL-1.0 | portfolio accounting and TTWROR/IRR reference; copyleft compliance | https://github.com/portfolio-performance/portfolio |
| Wealthfolio | AGPL-3.0 | local SQLite portfolio, Rust core, Tauri/React UI, addon reference; copyleft and trademark review | https://github.com/wealthfolio/wealthfolio |
| Ghostfolio | AGPL-3.0 | web/self-hosted portfolio analytics; copyleft review | https://github.com/ghostfolio/ghostfolio |
| Fincept Terminal | conflicting AGPL/commercial statements | broad functional comparator; no code integration until clarified | https://github.com/Fincept-Corporation/FinceptTerminal |
| Lightweight Charts | Apache-2.0 | financial web charts with attribution obligations | https://github.com/tradingview/lightweight-charts |
| MCP SDK | exact release license check pending | provider-agnostic read/research tools over stdio/HTTP | https://github.com/modelcontextprotocol/typescript-sdk ; https://github.com/modelcontextprotocol/python-sdk |

OpenBB old owner URL returns moved permanently (repo ID 323048702); current owner openbq-org/OpenBB, develop LICENSE blob 8e8cca33304520693be306cad3b55cba0c358676 and openbb_platform/README.md blob e6c646d03760ae566dbd9dd65234ad8bb0a5f430 fetched. V4 AGPL vs V5 Apache change documented; 15 V4 provider packages removed. Pin exact compatible release, audit dependency license and coverage. GitHub metadata read for 12 candidates, including repository names and licenses. Fincept README explicitly asserts restrictions inconsistent with ordinary AGPL commercial rights: no legal conclusion or integration authorization.

## Data sources (separate from code license)
SEC EDGAR submissions and XBRL https://www.sec.gov/search-filings/edgar-application-programming-interfaces ; GLEIF LEI https://www.gleif.org/en/lei-data/gleif-api/ ; OpenFIGI identity mapping https://www.openfigi.com/api/documentation ; ALFRED vintages https://fred.stlouisfed.org/docs/api/fred/alfred.html ; JSE SENS https://www.jse.co.za/market-data/market-announcements . yfinance Apache code but README notes personal-use-only Yahoo API: https://github.com/ranaroussi/yfinance . Candidate licensed sources FMP, EODHD, Twelve Data, Alpha Vantage, exchange feeds; verify coverage (JSE, European, emerging markets), plan, retention, display/non-display and redistribution before selection. SEC not global. No worldwide free real-time feed established.

## Provisional reuse evaluation
Preserve existing contracts; test existing Core before extending. Prefer OpenBB + FinanceToolkit + EdgarTools as composable research candidates, with LEAN as simulation-only worker, Qlib as PIT/factor option and PyPortfolioOpt as allocation engine. Portfolio ledger must remain CRESUS authoritative, compare Wealthfolio/Portfolio Performance/Ghostfolio; do not merge AGPL/EPL components into proprietary release without review. Use open interfaces for native SwiftUI, native Windows, browser, existing mobile, CLI and MCP; no requirement for Linux on desktop. Local core remains offline. Cloudflare frontend/public access only if chosen; backend/storage interchangeable. CRESUS owns temporal observations, conflicts, immutable snapshots, thesis revisions, dividend lifecycle, entitlement semantics, research complete-or-exhaust, provider privacy.
Tests required: knownAt/effectiveAt no future leakage; delisted securities, split, spin-off, dividend FX/withholding, no total-return double count, fees, slippage, return attribution, stale and missing data; same golden fixtures across platforms; account isolation; no broker-order capability; export/restore, offline behavior, native builds. Do not silently send holdings to AI; explicit scope and minimized context.
## Coverage ledger / limits
Recovered Bible, branch pointer and full subtree, package manifest and README, main historical dirs, installed CRESUS skill. Live searches covered broad terminal/portfolio/simulation, specific candidate repos, vendor feature docs, MCP, primary filing/identity/macro sources. Opened Fincept, Wealthfolio, FinanceToolkit, LEAN docs and fetched OpenBB LICENSE/README. Direct OpenBB docs open had no readable lines; use connector source plus indexed docs. Not exhaustively crawled all comparator subpages, releases, dependencies or issues; no upstream code cloned or tests run, provider account validation, market-data contracts, LKG artifact reconciliation or commercial clearance. No product build or deployment performed. Independent candidate research remains necessary before final selection. No broker execution, paid commitment or new repo.
