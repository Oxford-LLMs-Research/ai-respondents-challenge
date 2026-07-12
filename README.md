# AI Respondents Challenge — Starter Kit

Starter notebook for the **Oxford LLMs 2026 AI Respondents Challenge**: predict survey
respondents' answers to held-out questions, with any method, and disclose what your
approach relied on.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Oxford-LLMs-Research/ai-respondents-challenge/blob/main/starter_notebook.ipynb)

The notebook is a minimal end-to-end pipeline — load the challenge dataset, prompt an open
LLM on Nebius with a handful of respondent features, parse replies to valid answer labels,
and write a correctly formatted submission. It is a working example, not a recommended
design: how you predict is entirely up to you.

- **Data:** [oxford-llms/ai-respondents-challenge](https://huggingface.co/datasets/oxford-llms/ai-respondents-challenge) on Hugging Face
- **Rules & submission format:** https://llmsforsocialscience.net/research/challenge/#rules
- **Leaderboard:** https://llmsforsocialscience.net/research/challenge/#leaderboard

You'll need a Nebius API key (teams get one from the organizers at the school).
