# Kaan

Computer Engineering student in Istanbul. I build small tools around data and language models, and I
care most about one question: does the result hold up when you measure it honestly?

Two rules run through the projects below. The code does the calculations and the model only explains
them. And every claim comes with a test or an evaluation that could have failed.

## Projects

**[evds-hesap](https://github.com/kaan-svg/evds-hesap)**: MCP server for Turkish inflation calculations on central bank (TCMB EVDS) data.
Eight questions asked to Claude with and without it: **3/8 correct without, 8/8 with.** Found and
handled two silent data problems in EVDS: an archived CPI series and a 1,000-row response limit.
*Python, MCP, pandas*

**[backtest-auditor](https://github.com/kaan-svg/backtest-auditor)**: agent skill that checks whether a trading backtest can be trusted.
On a test backtest with 9 planted mistakes, an agent using it **found all 9**. Its scripts show
how a reported +191% becomes -55% once trades happen at prices that were actually known and costs
are included.
*Python, agent skills, pandas*

**[bist-backtest](https://github.com/kaan-svg/bist-backtest)**: backtesting engine for Borsa Istanbul stocks with realistic costs.
Moving-average, RSI and momentum strategies on 20 stocks, 2018-2025: they beat simply holding the
same stock in **4 of 80 cases**, and in **1 of 60** with walk-forward parameter selection.
*Python, pandas, GitHub Actions*

**[muteahhit-fizibilite](https://github.com/kaan-svg/muteahhit-fizibilite)**: local AI assistant for small construction projects in Alanya.
An agent on a local 8B model calls a tested feasibility calculator and searches the Turkish zoning
regulation (RAG). **94 of 100** evaluation runs passed; the weakest case is documented, not hidden.
*Python, Ollama, RAG, Gradio*

## Notes

None of these projects give investment, legal or engineering advice. Results come with their
limitations in each README.
