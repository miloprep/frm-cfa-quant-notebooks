# FRM & CFA Quantitative Finance Notebooks (Python)

Open-source, zero-dependency Python Jupyter notebooks covering core quantitative finance formulas tested on **GARP FRM Part I & II**, **CFA Level I, II & III** (including Python Practical Skills Module foundations), and **CMA Part 2**.

Every notebook runs on standard Python 3 (`math` and `statistics`) with pre-computed, verified outputs so you can read them directly on GitHub or execute them in Jupyter / Google Colab with zero setup.

## Notebooks Included

| # | Notebook | Exam Relevance | Key Formulas Covered |
| :--- | :--- | :--- | :--- |
| 01 | [Value at Risk (VaR) & Expected Shortfall](notebooks/01_value_at_risk_var.ipynb) | **FRM Part I/II · CFA L1/L2** | Parametric Delta-Normal VaR, $\sqrt{T}$ scaling, Normal Expected Shortfall (ES / CVaR), Historical Simulation VaR & ES |
| 02 | [Black-Scholes-Merton Pricing & Greeks](notebooks/02_black_scholes_greeks.ipynb) | **CFA L2 · FRM Part I** | BSM Call/Put with continuous dividend yield $q$, Put-Call Parity check, Delta, Gamma, Vega, Theta, Rho |
| 03 | [Bond Pricing, Duration & Convexity](notebooks/03_bond_duration_convexity.ipynb) | **CFA L1/L2 · FRM Part I** | Semi-annual bond valuation, Macaulay & Modified Duration, Effective Duration & Convexity, +100 bps shock attribution |
| 04 | [Extended 5-Component DuPont ROE Analysis](notebooks/04_dupont_roe_analysis.ipynb) | **CFA L1/L2 · CMA Part 2** | Tax Burden, Interest Burden, EBIT Margin, Asset Turnover, Financial Leverage decomposition |

## Quick Start

```bash
git clone https://github.com/miloprep/frm-cfa-quant-notebooks.git
cd frm-cfa-quant-notebooks
jupyter notebook notebooks/
```

No third-party packages are required to execute the cells—pure Python 3 standard library.

## Connect AI Assistants via MiloPrep MCP Server

MiloPrep also hosts a free, read-only remote **Model Context Protocol (MCP)** server (`com.miloprep.www/miloprep` in the Official MCP Registry) exposing official exam blueprints, 552 verified FAQs, sample practice MCQs, and program comparisons:

```json
{
  "mcpServers": {
    "miloprep": {
      "type": "http",
      "url": "https://www.miloprep.com/mcp"
    }
  }
}
```

## Free Printable Formula Reference PDFs (No Sign-Up)

Download crisp 4-page desk reference sheets covering the exact equations verified in these notebooks:

- **FRM Part I Quant, VaR & Valuation Formula Sheet (PDF):** https://www.miloprep.com/downloads/reference-sheets/frm-part-1-formula-sheet.pdf
- **CFA Level I Master Formula & BA II Plus Cheat Sheet (PDF):** https://www.miloprep.com/downloads/reference-sheets/cfa-level-1-formula-sheet.pdf
- **US CMA Part 1 & Part 2 Master Formula Sheet (PDF):** https://www.miloprep.com/downloads/reference-sheets/cma-formula-sheet.pdf

## Study Guides & Free Practice

- **FRM Study Guide & Blueprint:** https://www.miloprep.com/frm
- **CFA Study Guide & Blueprint:** https://www.miloprep.com/cfa
- **CMA Study Guide & Blueprint:** https://www.miloprep.com/cma
- **Free Online Practice Questions (No Signup):** https://www.miloprep.com/free-practice
- **Free Study PDF Packs:** https://www.miloprep.com/free-pdfs

---

*Disclaimer: MiloPrep is an independent study resource and is not affiliated with, endorsed by, or sponsored by GARP, CFA Institute, or IMA. All notebooks and worked examples are independently authored for educational use under the MIT License.*
