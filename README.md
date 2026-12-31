# Nytrevy

I build **Agent Skills for Claude**: small, tested tools for software development, and for tax and small business in Brazil.

## Featured: [OMNIPROOF](https://github.com/Nytrevy/omniproof)

[![CI](https://github.com/Nytrevy/omniproof/actions/workflows/ci.yml/badge.svg)](https://github.com/Nytrevy/omniproof/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/Nytrevy/omniproof)](https://github.com/Nytrevy/omniproof/releases/latest)

**Finds out what "done" means before an AI agent writes the code.** The agent shows you its guesses in one short message, you correct the wrong ones, and each line becomes a test.

| 96 real changes to 35 open source projects, Claude Haiku | Without | With OMNIPROOF |
|---|---|---|
| Hidden tests failing (mean per task) | 28.4% | **19.7%** |
| Tasks fully right | 50 | **57** |

Two plain sentences in a `CLAUDE.md` did about as well, and on Claude Sonnet there was no measurable gain. The [README](https://github.com/Nytrevy/omniproof#benchmark) gives you the sentences and all the results.

```
/plugin install omniproof --marketplace Nytrevy/omniproof
```

## More skills

| Project | What it does |
|---|---|
| [**ci-failure-triage**](https://github.com/Nytrevy/ci-failure-triage) | Diagnoses failing GitHub Actions runs: the first real error, flaky test or regression, root cause, smallest safe fix |
| [**mei-assistente**](https://github.com/Nytrevy/mei-assistente) 🇧🇷 | Reads the bank statement of a Brazilian micro-business (MEI) and writes monthly reports, limit alerts and tax return data, all on your computer |
| [**elisao-fiscal-brasil**](https://github.com/Nytrevy/elisao-fiscal-brasil) 🇧🇷 | Lawful tax planning in Brazil: income tax, dividends, company regimes, holdings and the IBS/CBS reform |

## How I work

- Automated tests and CI in every project, and versioned releases.
- Results are published even when they are not flattering.

**Stack:** Python · Bash · GitHub Actions · Claude Agent Skills
