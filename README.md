# stock-brain-mcp (Python)

Python implementation based on [stock_brain_mcp_complete_architecture_implementation_guide.md](stock_brain_mcp_complete_architecture_implementation_guide.md). The holdings review adds persistence, lot-level cost basis, user-configured tax estimates, and safer trend-based review signals; it deliberately does not place trades.

## Layout (TS → Python)

| Guide (TS) | Python | What it does |
| --- | --- | --- |
| `package.json` / `tsconfig.json` | `pyproject.toml` | deps, scripts |
| `src/dataContract.ts` | `src/stock_brain_mcp/data_contract.py` | `MetricResult` + status types |
| `src/kiteAudit.ts` | `src/stock_brain_mcp/kite_audit.py` | Zerodha two-axis detox |
| `src/screenerRanker.ts` | `src/stock_brain_mcp/screener_ranker.py` | Tier 1 screen + 50/50 sizing |
| `src/deepDiveAudit.ts` | `src/stock_brain_mcp/deep_dive_audit.py` | Tier 2 CFO/PAT, ICR, CAGR |
| `src/marketContext.ts` | `src/stock_brain_mcp/market_context.py` | DMA, liquidity, completed-week exit checks |
| `src/index.ts` | `src/stock_brain_mcp/server.py` | MCP server + holdings, audit, and screening tools |
| — | `tests/test_rules.py` | offline pytest tests |

## Holdings-first review

The recommended weekly workflow starts with the positions you already own:

1. Save a fresh Zerodha Console holdings export as `data/holdings.xlsx`.
2. Call the MCP tool `review_held_positions`. It combines the holdings audit with
   Upstox EOD trend data and a local trailing-close tracker.
3. For a held company, call `audit_holding_fundamentals` with its full Screener
   workbook. Missing or unmatched statement data remains `UNKNOWN`.
4. Treat `REVIEW_FOR_POSSIBLE_SELL` as a prompt to investigate, not an order.
   The server never submits trades.

The trailing stop is 15% below the highest daily close observed **after local
tracking starts**. The first review establishes a baseline; it does not pretend
to know highs before tracking. Weekly support uses the last available session
in each completed week, so Friday market holidays are handled.

### Optional purchase lots and tax assumptions

Create `data/positions.json` if you want a holding-period and indicative tax
estimate. Enter every open lot and configure rates yourself; there are no
hard-coded tax rates because tax rules and personal circumstances change.

```json
{
  "tax": {
    "shortTermRatePct": 20,
    "longTermRatePct": 12.5,
    "longTermExemptionRemainingINR": 0,
    "dpChargePerIsinINR": 15.93
  },
  "holdings": {
    "TCS": [
      { "quantity": 10, "buyDate": "2025-03-10", "buyPrice": 3500 }
    ]
  }
}
```

Purchase lot quantities must match the quantity currently held in the Zerodha
export. The estimate uses the supplied rates and remaining LTCG exemption; it
is indicative only and excludes surcharge, cess, brokerage, STT, loss
set-off/carry-forward, and other tax adjustments. A missing/mismatched lot
leaves the estimate `UNKNOWN` or `INCOMPLETE`. Review `data/positions.json`
carefully, update cost basis/quantities after corporate actions, and do not
treat the estimate as tax advice.

Price history is stored locally in `data/portfolio_history.sqlite3` and is not
uploaded. Trend checks request the selected instruments' prices from the configured provider,
not your positions or tax lots. Each provider has its own trailing-stop baseline.

### Upstox setup and local connection test (Windows)

Use a read-only [Upstox Analytics Token](https://upstox.com/developer/api-documentation/analytics-token/).
Save it once to Windows Credential Manager (encrypted for your Windows user) from a local
PowerShell in the project directory; the input is hidden:

```powershell
.\.venv\Scripts\python.exe -m stock_brain_mcp.upstox --save-token
.\.venv\Scripts\python.exe -m stock_brain_mcp.upstox
```

Success prints `OK RELIANCE` and `OK NIFTY 500` with dates and session counts. The test
reads public instrument mappings and authenticated historical candles; it never reads
holdings, writes tracking state, or places orders. A 401/403 means to check the token
or its permissions. Never paste it into chat, source code, or MCP config.

The server reads `UPSTOX_ANALYTICS_TOKEN` first, then the saved credential, on every
request. The saved credential works for GUI clients such as the Codex desktop app,
which do not inherit variables set in a PowerShell window. Run `--save-token` again
after regenerating the token; `--delete-token` removes it.

Upstox is the default. Only set `MARKET_DATA_PROVIDER=yahoo` to select the older
Yahoo path explicitly; the server never silently substitutes Yahoo for Upstox.
Upstox results include the provider and session date. The monitor rejects stale
history and flags unusually large daily moves for manual corporate-action checks;
this is not a guarantee that every historical split or bonus has been adjusted.

## Commands (uv ≈ npm)

```bash
uv sync                          # npm install   (creates .venv/)
uv run pytest                    # npm test
uv run stock-brain-mcp           # npm start     (stdio server; waits for a client)
uv run mcp dev src/stock_brain_mcp/server.py   # MCP Inspector UI (needs Node)
uv add <pkg> / uv add --dev <pkg>              # npm i <pkg> / npm i -D <pkg>
```

Behind a corporate TLS proxy (Zscaler), use `uv sync --system-certs`.

## Claude Desktop config

```json
{
  "mcpServers": {
    "stock-brain": {
      "command": "uv",
      "args": ["--directory", "C:\\ABSOLUTE\\PATH\\TO\\stock-brain-mcp", "run", "stock-brain-mcp"],
      "env": { "PORTFOLIO_DATA_DIR": "C:\\ABSOLUTE\\PATH\\TO\\stock-brain-mcp\\data" }
    }
  }
}
```

Codex (`~/.codex/config.toml`):

```toml
[mcp_servers.stock-brain]
command = 'C:\ABSOLUTE\PATH\TO\stock-brain-mcp\.venv\Scripts\python.exe'
args = ["-m", "stock_brain_mcp"]
env_vars = ["UPSTOX_ANALYTICS_TOKEN"]

[mcp_servers.stock-brain.env]
PORTFOLIO_DATA_DIR = 'C:\ABSOLUTE\PATH\TO\stock-brain-mcp\data'
```

Codex starts this stdio server itself; you do not run it separately. Launching the
virtualenv's Python directly avoids `uv run` re-syncing packages on every start
(which fails behind TLS-intercepting proxies). `env_vars` optionally forwards the token
variable if Codex was started from a shell that set it; otherwise the saved credential is used.

## JS → Python cheat sheet (grep the code for `# PY:` to see each in context)

| JS / TS | Python |
| --- | --- |
| `type S = "A" \| "B"` | `S = Literal["A", "B"]` |
| `interface` + zod schema | pydantic `BaseModel` |
| `` `Hi ${x.toFixed(2)}` `` | `f"Hi {x:.2f}"` |
| `cond ? a : b` | `a if cond else b` |
| `arr.map(f)` / `.filter(p)` | `[f(x) for x in arr]` / `[x for x in arr if p(x)]` |
| `arr.some(p)` / `.every(p)` | `any(...)` / `all(...)` |
| `arr.at(-1)`, `arr.slice(-3)` | `arr[-1]`, `arr[-3:]` |
| `arr.sort((a,b) => ...)` | `arr.sort(key=lambda x: (k1, k2))` |
| `Math.floor(a / b)`, `Math.pow(a, b)` | `a // b`, `a ** b` |
| `fn(x, { opt = 1 } = {})` | `def fn(x, *, opt=1)` |
| `...rest` | `*args`, `**kwargs` |
| `Object.entries(o)` | `o.items()` |
| `try / catch (e)` | `try / except ValueError as e` |
| `require.main === module` | `if __name__ == "__main__":` |
| `null` / `NaN` | `None` / `math.nan` (NaN cells from pandas are truthy) |

**MCP stdio gotcha:** never `print()` in server code — stdout carries the protocol. Use `logging` (goes to stderr).
# stock-brain-mcp
