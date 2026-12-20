# Japanese Stock Data Analysis

[English](README.md) | [日本語](README.ja.md)

A Python and Streamlit application for Japanese stock-market data, technical and fundamental analysis, watchlists, portfolio views, and data export.

## Run locally

We recommend Python 3.11 to match the `Dockerfile`. The pinned versions of NumPy and SciPy require Python 3.11 or later.

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

[Hosted application](https://japanese-stock-data-app.streamlit.app/).

## Features

The UI combines market overview, watchlists, portfolio summaries, symbol and theme search, moving averages, Bollinger Bands, RSI, MACD, stochastic indicators, and company fundamentals. CSV export and multiple-symbol comparisons support further analysis.

Provider availability, trading hours, API behavior, and dependency versions affect results. The Japanese guide retains the full indicator descriptions, examples, troubleshooting, and recorded output. Deployment-specific notes are in the repository's Streamlit guides.


## Contents

- [archive/](archive)
- [config/](config)
- [docs/](docs)
- [src/](src)
- [tests/](tests)

## Detailed documentation

The [Japanese guide](README.ja.md) retains the complete original setup instructions, configuration, examples, project status, and limitations. Supporting documents keep their existing language.
