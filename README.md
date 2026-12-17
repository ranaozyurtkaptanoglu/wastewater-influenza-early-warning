# Wastewater, Searches and News: A Multi-Source Early Warning System for Influenza Hospitalizations

Code and data for the paper *"Wastewater, Searches and News: A Multi-Source Early Warning System for Influenza Hospitalizations"* (submitted).

The study measures how far ahead, and how accurately, wastewater surveillance and Google search data anticipate influenza hospital admissions in all 50 US states over four influenza seasons (September 2022 to December 2026). Forecasts are evaluated with a rolling origin that treats hospital data as one week late. Two weeks ahead, R² rises from 0.44 with hospital data alone to 0.64 with wastewater and search signals, and mean absolute error falls by 18%.

## Repository structure

| Path | Content |
| --- | --- |
| `notebooks/01_national_analysis_50_states.ipynb` | National analysis (Sections 3.1–3.5 and 4.1 of the paper): data download, lead-lag analysis, rolling-origin forecasts, Wilcoxon tests, state-level network density |
| `notebooks/02_five_state_case_analysis_TR.ipynb` | Five-state case analysis (Section 4.2): surge classification, regression models, LSTM, news classification with DeBERTa, LLM agent with RAG. Markdown and comments are in Turkish |
| `data/` | CDC wastewater (NWSS), CDC hospital admissions (NHSN) and Google Trends data as downloaded for the paper |
| `results/` | Result tables produced by notebook 01 |
| `figures/` | Figures 1–3 of the paper |
| `docker-compose.yml` | Local PostgreSQL database used by notebook 02 |

## Data sources

All data are public:

- CDC NWSS wastewater viral activity levels, influenza A: <https://data.cdc.gov/resource/atcp-73re>
- CDC NHSN weekly hospital respiratory data: <https://data.cdc.gov/resource/ua7e-t2fy>
- Google Trends, via `pytrends` (state level; search terms "flu symptoms", "flu test", "tamiflu", "fever", "cough")
- Google News RSS (notebook 02 only; headlines are not redistributed here)

Google Trends values are relative and sampled, so a new download can differ slightly from the copy in `data/`. To reproduce the paper's numbers exactly, copy the files in `data/` next to notebook 01 before running it; the notebook then reads them instead of downloading.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_national_analysis_50_states.ipynb
```

Notebook 02 additionally needs:

- a PostgreSQL database: `docker compose up -d` (uses `docker-compose.yml`)
- an OpenRouter API key for the LLM agent, stored in a local `.env` file as `OPENROUTER_API_KEY=...`. The `.env` file is excluded from the repository.

## Glossary of variable names (Turkish → English)

| Turkish | English |
| --- | --- |
| `hafta` | week (week-ending date) |
| `eyalet` | state |
| `sezon` | influenza season (starts in August) |
| `grip_100k` | influenza admissions per 100,000 |
| `as_grip` | wastewater influenza A level (state median WVAL) |
| `tesis` | number of reporting wastewater sites |
| `ara_tamiflu`, `ara_belirti`, `ara_test` | searches for "tamiflu", "flu symptoms", "flu test" |
| `h_son`, `h_oran` | last known hospital value, its weekly growth ratio |
| `sadece hastane` | hospital only |
| `hastane + atik su` | hospital + wastewater |
| `hastane + arama` | hospital + search |
| `hepsi` | all signals |
| `naif` | naive forecast (last known value) |
| `k` | forecast horizon in weeks |

## License

Code is released under the MIT License (see `LICENSE`). Data remain subject to the terms of their original providers.
