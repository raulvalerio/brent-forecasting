# Data

Raw and processed data are **not** committed. Reasons: provider terms (Yahoo Finance and Baker Hughes) and reproducibility via code.

Regenerate everything with `notebooks/01_data_extraction.ipynb`:

| Source | How | Notes |
|---|---|---|
| Yahoo Finance | `yfinance` | Unofficial data; can change between downloads. Record the download date. |
| GPR index | matteoiacoviello.com/gpr_files | Free; cite Caldara and Iacoviello (2022) |
| Baker Hughes | rigcount.bakerhughes.com/na-rig-count | Check the site's terms before redistributing |
| EIA | EIA API v2 | Needs a free API key in `.env` (`EIA_API_KEY`) |

Weekly series are aligned to their publication date, never interpolated.
