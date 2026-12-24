# FAA Handbook Study Assistant

Student pilots have to learn a lot from the FAA's *Pilot's Handbook of Aeronautical Knowledge*, which is over 500 pages long. A chatbot can answer questions quickly, but it can also make up numbers or rules that sound right, which is a real problem when the answer is a safety limit.

This project tests whether letting a small language model look things up in the handbook first (retrieval-augmented generation, or RAG) makes its answers more reliable. I'm a private pilot, so I picked a topic I know.

## How it works

1. The handbook's 17 chapters are split into 1,981 short passages.
2. For each question, the system finds the 3 passages closest in meaning.
3. The language model answers using those passages and is asked to name the chapter and page.

The baseline is the same model answering without the handbook.

## Results

I tested both systems on the same 36 questions, which were written before running either one.

| | Without handbook | With handbook (RAG) |
|---|---|---|
| Fully correct answers | 9 of 36 | 19 of 36 |
| Answers with an unsupported claim | 78% | 39% |
| Average response time | 3.0 seconds | 4.1 seconds |

For example, when asked for the emergency transponder code, the baseline said 7500, which is the hijacking code. The RAG system correctly said 7700.

**My recommendation is more development before anyone uses it.** RAG doubled the number of correct answers and cut unsupported claims in half, but 39% is still too high for a tool that student pilots would trust.

## What went wrong

RAG missed 15 of the 32 questions the handbook can answer.

- **9 were search problems.** The right passage wasn't in the top 3.
- **6 were model problems.** The right passage was there, but the model misread it, ignored it, or did the math wrong.

It also made up answers to 2 of the 4 questions the handbook can't answer, like a specific airport's tower frequency.

## Limitations

- 36 questions is a small test set.
- Tables came out scrambled when the text was extracted, and RAG got both table questions wrong.
- The report doesn't document how each reference answer was checked against the handbook.

## Files

- `Project2_FAA_Handbook_RAG.ipynb` has the full code, answers, and scoring
- `Project 2 Report.pdf` is the written report

## Running it

The handbook isn't included because of its size. Download the *Pilot's Handbook of Aeronautical Knowledge* (FAA-H-8083-25C) from faa.gov, save it as `FAA Pilot's Handbook.pdf`, and put it in the same folder as the notebook.

This is a class project, not a source for flight training or safety decisions.

## Tools

Python, Hugging Face Transformers, Sentence Transformers, Qwen2.5-1.5B-Instruct, and pypdf

*Applied project for Natural Language Processing, M.S. in Applied Analytics, Boston College (2026)*
