# Indic Hallucination Bench

Measures how often LLMs make up facts when answering questions in Indian languages.
We will be using English as the base language and compare the LLM provided answers with the golder answer. This will be done for the other 2 native languages as well.
The results and hallucination rate will be calculated based on this.

## What counts as a hallucination
**Correct:** the answer matches the gold answer after normalizing script, spelling and numbers.
**Hallucination:** a confident answer that is wrong, or any answer to an unanswerable question.

## Scope (v0.1)
| Language | Script | # Questions |
|---|---|---|
| Hindi | Devanagari | 10 |
| Kannada | Kannada | 10 |
| English | English | 10 |
Task: closed-book factual QA. Out of scope for now: summarization, translation.

## Data format
One JSONL line per question:
{"id":"hi-001","lang":"hi","question":"...","answer":"...","source":"https://...","answerable":true}

## How to run
pip install -r requirements.txt
python run.py --model <name> --lang hi
python score.py results/<file>.jsonl

## Metrics
- Hallucination rate = hallucinated / answered
- Abstention rate on unanswerable questions
- Accuracy

## Results
| Model | hi | kn | en |
|---|---|---|---|
| (fill in after first run) | | | |

## Known limitations
Small size, only you as annotator, transliteration issues, and so on.

## License and citation
