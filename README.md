<p align="center">
  <a href="https://caibaoct.com">
    <img src="./banner-1280x360.png" alt="财报CT (caibaoct.com) — China A-Share Statutory Financial Forensics & Pre-Earnings SHA-256 Seals" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://caibaoct.com"><img src="https://img.shields.io/badge/Live_App-caibaoct.com-0F4C81" alt="Live Website" /></a>
  <a href="https://registry.modelcontextprotocol.io"><img src="https://img.shields.io/badge/Official_MCP_Registry-com.caibaoct%2Fashare--ct-0284C7" alt="Official MCP Registry" /></a>
  <a href="https://www.npmjs.com/package/caibaoct-mcp"><img src="https://img.shields.io/npm/v/caibaoct-mcp?label=npm%20caibaoct-mcp&color=0EA5E9" alt="npm caibaoct-mcp" /></a>
  <a href="https://pypi.org/project/caibaoct/"><img src="https://img.shields.io/pypi/v/caibaoct?label=PyPI%20caibaoct&color=0D9488" alt="PyPI caibaoct" /></a>
  <a href="https://www.npmjs.com/package/dsh-caibaoct"><img src="https://img.shields.io/npm/v/dsh-caibaoct?label=npm%20dsh-caibaoct&color=0284C7" alt="npm dsh-caibaoct" /></a>
  <a href="https://github.com/walkinginw/caibaoct/releases"><img src="https://img.shields.io/badge/Pre--Earnings_Vault-%230001_%E2%86%92_%230002_SHA--256-D97706" alt="SHA-256 Electronic Seals" /></a>
</p>

### 🩺 Point-in-Time Financial Forensics & Cyclical Commodity Spread Engineering

Building **[财报CT (`caibaoct.com`)](https://github.com/walkinginw/caibaoct)** — an open, zero-login statutory financial statement risk scanner & cyclical commodity processing-spread radar covering **5,500+ China A-share listed companies** (SSE / SZSE / BSE):

- **Pure Objective Hard-Redline Subtraction (`#0002` Calibrated)**: Separates financial institutions (`unrated`) from industrial corporations; `高危 (danger)` is triggered strictly by statutory non-standard audit opinions, ST/*ST warnings, denoised deposit-loan twin-highs with TTM cashflow divergence, acute short-debt gaps, or extreme share-pledge redlines — zero stock recommendations.
- **Pre-Earnings Cryptographic Attestation (`#0001 → #0002`)**: Pre-disclosure high-risk manifests are locked in filename-encrypted AES-256 `.7z` archives on [GitHub Releases](https://github.com/walkinginw/caibaoct/releases) with chained `Prev7zSHA256` & salted Merkle proofs (verifiable client-side via WebCrypto or `shasum -a 256`).
- **Dual-Horizon Commodity Spreads**: Tracks 9 cyclical manufacturing chains comparing quarterly cumulative averages (aligned to current income statements under moving-average inventory accounting) vs 20-day spot margins (1–2 month lag into next-quarter gross margins).

---

### ⚡ 30 秒接入你的 AI 客户端 / Python 量化回测脚本（免注册 · 免 API Key）

```bash
# 1) Claude Code / Cursor / Cherry Studio / Cline (Stateless Streamable HTTP MCP or npx stdio)
claude mcp add --transport http caibaoct-ashare https://caibaoct.com/mcp
npx -y caibaoct-mcp

# 2) Agent Skills (skills.sh / Claude Code Marketplace / Gemini CLI / DeepSeek Harness)
npx skills add walkinginw/caibaoct
gemini extensions install https://github.com/walkinginw/caibaoct
dsh plugin --profile web add dsh-caibaoct

# 3) Official PyPI Package & Python uvx MCP Bridge (Zero third-party dependencies)
pip install caibaoct
uvx --from caibaoct caibaoct filter 600519 002594 601899
```

```python
# 10-line Python Quant Pre-Trade Hard-Redline Filter (JoinQuant / MyQuant / VN.PY)
import json, urllib.request

url = "https://caibaoct.com/api/v1/stock/batch?codes=600519,002594,601899,300750"
items = json.loads(urllib.request.urlopen(url, timeout=15).read())["items"]
safe_pool = [x["symbol"] for x in items if x["signal_level"] != "danger"]
```

- **Methodology & Empirical Audit (2019–2026 Delisted-Inclusive PIT Backtest)**: [https://caibaoct.com/methodology](https://caibaoct.com/methodology)
- **Full-Market LLM Snapshot**: [https://caibaoct.com/llms-full.txt](https://caibaoct.com/llms-full.txt) · **OpenAPI 3.0**: [https://caibaoct.com/openapi.json](https://caibaoct.com/openapi.json)
