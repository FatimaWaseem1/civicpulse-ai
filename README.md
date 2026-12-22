# CivicPulse AI

**[Try the live demo](https://fatima-civicpulse.streamlit.app)** It may take a minute to wake up.

A hackathon prototype that lets you test a draft policy clause on four AI stakeholders before it becomes law.

Paste in a clause and four Gemini personas (small business, economist, local council and green transition) each score it from 0 to 100 and explain why. The app charts the scores and exports a PDF brief.

## Features

- Four stakeholder agents with scores and one-line reasons
- An overall feasibility score
- A UK map and public feedback view
- PDF export
- A SHA-256 hash of each result, with a QR code

## What is real and what is simulated

| Part | Status |
|---|---|
| Stakeholder scoring with Gemini | Working |
| PDF brief and SHA-256 hashing | Working |
| Blockchain ledger | Simulated. Nothing is written to a chain |
| Regional map scores | Fixed sample data |
| Public feedback and sentiment | Fixed sample data |

The scores are model opinions, not economic forecasts.

## Run it

You need Python 3.10+ and a [Gemini API key](https://aistudio.google.com/app/apikey).

```bash
pip install -r requirements.txt
cp .env.example .env    # then add your key
streamlit run app.py
```

## Next steps

- Replace the sample map scores with real regional data
- Analyse real consultation responses
- Record hashes on a test network

## Tech

Python, Streamlit, LangChain, Google Gemini, PyDeck, Plotly, ReportLab

## License

MIT
