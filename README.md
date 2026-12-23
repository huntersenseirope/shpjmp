> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Disrupt Quant — 2026 Quantitative Challenge

Markets seldom reveal which variables matter, which relationships will last, or whether a pattern reflects real structure rather than noise. Treat this unfamiliar multi-asset market as a quantitative researcher would: build a systematic strategy grounded in evidence, disciplined validation, and sound risk management.

**Released:** Thursday, September 17, 2026  
**Deadline:** Sunday, September 20, 2026 at 11:59 PM Eastern Time

The challenge is intended to take roughly **4–6 hours of focused work**. You are not expected to use the entire three-day window. It is there so you can work around academic and personal commitments.

## Start here

Use Python 3.12 or 3.13; the evaluation environment uses Python 3.13. You do not need a GPU or container software on your laptop.

```bash
# Clone the challenge repository using the URL in your invitation,
# or unzip the supplied candidate archive and enter its directory.
cd Disrupt_Quant_2026_Challenge
python -m venv .venv
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python starter/backtester.py
```

That command evaluates the equal-weight example on development data and writes metrics, daily returns, and six diagnostic plots to `results/development/`.

1. Read [CHALLENGE.md](CHALLENGE.md), [RULES.md](RULES.md), and the [data dictionary](data/data_dictionary.md).
2. Study the development data and edit **the root `strategy.py`**.
3. Freeze your approach before you inspect validation performance. Run validation explicitly:

```bash
python starter/backtester.py --split validation
python starter/backtester.py --split validation --cost-multiplier 1.5
python validate_submission.py --starter-check
```

4. Write a research note of no more than two pages as `research_note.pdf`, and update this README with reproduction instructions and your AI disclosure.
5. Run `python validate_submission.py`. Submit your private repository URL and full 40-character commit SHA through the form linked in your invitation. Grant access to the reviewer account specified in that invitation.

More sophisticated machine-learning models are not automatically preferred. A simple strategy backed by strong reasoning, robust validation, and careful risk management may score better than a complex model.

Your final ranking will not be based solely on P&L or Sharpe ratio. We care about how you think, how you test hypotheses, how you manage risk, and how you support conclusions with evidence.

## Your submission README

Replace or extend this section:

- Candidate name:
- Strategy name and 2–3 sentence summary:
- Reproduction command and environment:
- Development and validation metrics, with dates:
- Important assumptions and known limitations:
- AI tools used:
- How they were used:

Only documentation, the example, and market observations are provided. Any explanatory research examples in `starter/` demonstrate the API; they are not trading recommendations.

---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
