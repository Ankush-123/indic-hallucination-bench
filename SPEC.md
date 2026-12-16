# Indic Hallucination Benchmark — Project Spec

> AI agent / IDE instruction: Read this file before every task. Check the current day and checkpoint below, tell the developer where they are against the goal, and flag any drift using the Corrective Measures section. Do not let scope grow.

## Owner
Ankush. Reviewer: Dhanush.

## Long-term goal
Build public proof of work in AI evaluation strong enough to get noticed by top AI labs (target: Anthropic).

## Problem statement
Millions of Indians ask AI chatbots questions in Hindi, Kannada and other Indian languages. Most hallucination benchmarks test English only. Nobody clearly knows whether models make things up more often when the question is not in English, or whether Indian-built models do better than global ones.

## What we are building
A benchmark, not a model. Same documents, same questions, asked in English, Hindi and Kannada, sent to three models. A judge model labels each answer as correct, wrong, or hallucinated (not supported by the document). Output: hallucination rate by language and by model.

## Models under test
1. Anthropic Claude
2. OpenAI GPT
3. Sarvam (Indian model built for Indic languages)

## Core research questions
1. Do models hallucinate more in Hindi and Kannada than in English?
2. Does Sarvam hallucinate less than Claude and GPT in Indian languages?

## Scope (fixed — do not expand)
- 1 public document, officially available in English, Hindi and Kannada
- 10 golden questions with known correct answers, written in English
- Same 10 questions in Hindi and Kannada, checked by hand
- 3 languages x 3 models x 10 questions = 90 answers
- Stretch, only after Day 3 ships: add more documents and questions to strengthen the finding
- Out of scope: fine-tuning, UI, extra languages, extra models, fancy frameworks

## Timeline: 3 days, 8 hours per day

### Day 1 — Data
- [x] Create public GitHub repo with this spec file in the root
- [ ] Save the document in all 3 languages as text in `data/docs/` (`doc_en.txt`, `doc_hi.txt`, `doc_kn.txt`)
- [ ] Write 10 golden English questions + correct answers in `data/questions_en.json`
- [ ] Translate into Hindi and Kannada, check by hand: `questions_hi.json`, `questions_kn.json`
- Done when: all three question files are pushed

### Day 2 — Engine
- [ ] Python script that sends document + question to each model
- [ ] Save every raw answer to `results/raw/`
- [ ] Judge script: labels each answer correct / wrong / hallucinated
- [ ] Manually spot-check 20 judge labels to confirm the judge is reliable
- Done when: all 90 answers are generated and labelled

### Day 3 — Finding
- [ ] Compute hallucination rate per language and per model
- [ ] One clear chart: languages on one axis, models as bars
- [ ] README: problem, method, headline result, how to run, limitations
- [ ] LinkedIn post with the chart and one-sentence headline finding
- Done when: repo is public, README is complete, post is live

## Definition of done (end of Day 3)
1. Public GitHub repo with working code
2. Dataset (documents + questions in 3 languages)
3. Results chart with the headline finding
4. Clear README
5. LinkedIn post live

## Non-negotiable rules
- Push to GitHub every 2 hours. No exceptions.
- Maximum 1 hour of watching or reading before building something.
- Learn only what you are stuck on right now.
- Ugly and finished beats clean and unfinished.

## Corrective measures (for the IDE agent to enforce)
- No commit in the last 2 hours: stop everything, commit what exists now.
- Watching tutorials for more than 1 hour: stop, write code.
- Adding a 4th language, a 4th model, a UI, or a framework: reject, out of scope.
- Behind schedule at end of a day: cut scope, never extend the deadline.
- Stuck on one bug for more than 45 minutes: ask for help or skip and note it in the README.
- Judge labels look wrong in spot check: fix the judge prompt before computing results.

## Status log (update every 2 hours)
| Time | Day | What was pushed | Blocker |
|---|---|---|---|
| 2026-12-16 15:20 | 1 | Repo created, README added; scope cut to 1 document, 10 questions | About 1 day behind |
