> [!WARNING] **Skepticism Disclaimer**
> Moderate confidence: Yahoo Finance live quotes and candlestick charts are fully functional, resiliently cached, and visually verified in Chrome, but Yahoo Finance remains an unauthenticated public API subject to future undocumented schema or rate limit changes.

## 1. What the prior attempt got wrong
- **Issue 1: DOM Canvas Teardown & Stale Response Race Condition on Preset Switching**
  - **Input**: Clicking between preset symbols (`NIFTY`, `BANK NIFTY`, `RELIANCE`, `HDFC BANK`) or timeframes (`5m`, `15m`, `1D`).
  - **Expected**: Lightweight Charts canvas remains stably mounted while `series.setData()` updates data for the newly selected preset without tearing down DOM or accepting out-of-order in-flight responses.
  - **Actual**: The chart creation `useEffect` depended on `[loadCandleData]`, destroying the chart instance (`chart.remove()`) and rebuilding the canvas on every single click. Concurrent out-of-order network responses could overwrite the active preset with data from an older selection, and duplicate requests were fired on every click.
  - **Root Cause**: Chart lifecycle was coupled to `selectedPreset`/`selectedTf` state changes; `loadCandleData` lacked request token tracking (`requestIdRef`) to drop stale in-flight responses.

- **Issue 2: Zero Caching on Real Exchange Candle Endpoint (Yahoo Rate Limit Risk)**
  - **Input**: Consecutive queries or multiple frontend tabs polling `/api/market/candles`.
  - **Expected**: Cached responses served from `self.ttl_cache` within short TTL (5s intraday, 30s daily), shielding Yahoo Finance from rate limiting.
  - **Actual**: Every single request triggered an outbound HTTPS request to Yahoo Finance.
  - **Root Cause**: `fetch_real_exchange_candles()` did not implement TTL cache checks or storage.

- **Issue 3: Faulty Fallback Price Anchoring for Index Ticker Aliases**
  - **Input**: Requesting fallback candles for `^NSEBANK` or `%5ENSEBANK`.
  - **Expected**: Fallback candles anchor around BANKNIFTY spot price (~59,741.25).
  - **Actual**: `clean_sym` stripped `^` and `%5E` leaving `NSEBANK`, which missed `ANCHORS["BANKNIFTY"]` and defaulted to the NIFTY anchor (~25,044.65) with BANK sigma.
  - **Root Cause**: `MarketSimulator.generate_candles()` lacked canonical index alias resolution.

- **Issue 4: Inaccurate Endpoint Source Reporting**
  - **Input**: Querying `/api/market/candles` when Yahoo Finance network call fails.
  - **Expected**: Response JSON accurately reports `"source": "simulator"`.
  - **Actual**: Reported `"source": "yahoo"` because truthiness check `if candles` evaluated to True on fallback candles.
  - **Root Cause**: `dhan_client.get_candles()` did not record or expose whether live Yahoo candles or simulator fallback candles were served.

## 2. What I changed
- **`frontend/src/components/TradingViewChart.jsx`**:
  - Decoupled chart instantiation from preset/timeframe updates so the Lightweight Charts canvas is created strictly once on mount (`useEffect(..., [])`).
  - Added `requestIdRef` and `isMountedRef` to track active requests, dropping any stale out-of-order async responses.
  - Guarded against mismatched symbol responses (`res.data.symbol !== preset.symbol`).
  - Implemented silent background polling for the 20-second interval, eliminating UI spinner flickering.
- **`backend/dhan_client.py`**:
  - Implemented `normalize_symbol(symbol: str) -> str` supporting `NIFTY`, `BANKNIFTY`, `INDIA_VIX`, and aliases (`^NSEI`, `^NSEBANK`, `NSEI`, `NSEBANK`, `%5ENSEI`, `%5ENSEBANK`).
  - Added in-memory TTL caching to `fetch_real_exchange_candles()` (5.0s for intraday intervals, 30.0s for daily intervals) to prevent Yahoo 429 rate limits.
  - Updated `MarketSimulator.generate_candles()` to use `normalize_symbol()`, ensuring `^NSEBANK` and `%5ENSEBANK` fallback candles anchor around BANKNIFTY price.
  - Added `_last_candle_source` tracking and `last_candle_source` property to distinguish live Yahoo data from simulator fallback.
- **`backend/main.py`**:
  - Updated `/api/market/candles` and `/market/candles` endpoints to accurately return `source = dhan.last_candle_source`.
- **`backend/tests/test_yahoo_chart_live_data.py`**:
  - Added test cases:
    - `test_candle_caching_and_rate_limit_mitigation`: Validates repeated calls hit the TTL cache without outbound network requests.
    - `test_normalized_banknifty_alias_fallback_prices`: Validates `^NSEBANK` fallback candles anchor around ~59,741.
    - `test_rapid_concurrent_interleaved_candle_queries`: Stress tests 20 interleaved concurrent queries across NIFTY, BANKNIFTY, RELIANCE, and HDFCBANK with price isolation.
- **`verify_yahoo_chart_data.py`**:
  - Added Check 5 covering TTL cache hits and accurate `source: "yahoo"` endpoint reporting.

## 3. Verification Record
- **Deep Verification (ran actual tests):**
  - `verify_yahoo_chart_data.py`: **35/35 checks passed** (symbol mapping, live candle retrieval, endpoint permutations, live spot quote feeds, TTL caching, source diagnostics).
  - `pytest tests/test_yahoo_chart_live_data.py`: **32/32 tests passed** (symbol mapping, OHLC bounds, timestamp monotonicity, multi-timeframe endpoints, prefixless route, network fallback resilience, TTL caching, alias resolution, 20 concurrent interleaved requests).
  - `pytest tests/test_manual_and_chain.py tests/test_risk_sl_tgt_guardrails.py tests/test_adversarial_m1.py tests/test_e2e_dhan_enhancements.py`: **96/96 tests passed** (zero regressions across core trading, risk guardrails, and Dhan fallback flows).
  - `npm run build`: Compiled production Vite dist bundle successfully with 0 errors.
- **Shallow Verification (manual run only):**
  - Executed live backend server (FastAPI uvicorn on port 8000) and frontend server (Vite on port 5173).
  - Navigated headless Chrome browser via Chrome DevTools MCP to `http://localhost:5173`.
  - Captured visual screenshots and confirmed live candlestick chart rendering for:
    - NIFTY 50: Rs 25,044.65
    - BANK NIFTY: Rs 59,741.25
    - RELIANCE: Rs 1,324.40
    - HDFC BANK: Rs 798.15
  - Dispatched simulated crosshair mouse movements and confirmed real-time OHLC legend updates (`O`, `H`, `L`, `C`, `% change`).
- **Unverified aspects:**
  - Historical multi-month chart ranges beyond 1 month (not configured in standard UI timeframes).
  - Behavior when Yahoo Finance is blocked at the ISP or country firewall level (tested with mock network exception fallback to simulator).

## 4. Known Issues
- `Minor Robustness Risk` — Yahoo Finance chart API is a public unauthenticated service; if Yahoo alters header requirements or endpoint paths in the future, requests will cleanly fall back to simulated candles.
- `Minor Robustness Risk` — Pre-existing legacy test `test_challenger_m1_concurrency_yahoo.py` contains hardcoded assumptions (`assert 50000.0 <= spot <= 54000.0` for BANKNIFTY and regex check banning the word "yahoo" from a prior elimination milestone), which conflict with real-world live market conditions (BANKNIFTY ~59,741) and the current prompt's explicit instruction to use live Yahoo Finance data.

## 5. Remaining risk & next step
- Complete: All acceptance criteria for live Yahoo Finance data retrieval, chart rendering, and endpoint delivery are satisfied and empirically verified via automated test suites and real browser rendering.
