# Day 6: How LLMs generate text, and using them in security

| Date | Skill area | Tools |
|---|---|---|
| Done by 2026-12-10 | AI for security | LLM chat assistant |

## What it covered

How a large language model (LLM) produces text, and two ways it can help security work: checking emails for phishing and helping with research.

## Next-token prediction

```mermaid
flowchart LR
    A[Text so far] --> B[Model scores every possible next token]
    B --> C[Pick one token]
    C --> D[Add it to the text]
    D --> A
```

An LLM writes one token at a time. A token is a piece of text, often a word or part of a word. The model looks at everything written so far, works out how likely each possible next token is, picks one, adds it, and repeats. A whole answer is that loop run many times.

## Using an LLM in security work

| Use | How it helps | What to watch |
|---|---|---|
| Phishing email analysis | Paste in a suspicious email and ask it to point out the warning signs, like the ones from [Day 3](day-03.md) | It predicts likely text, so it can sound sure and still be wrong. I make the final call |
| Security research | Explains unfamiliar terms, tools or code, and summarises long material | Check what it says against a real source before relying on it |

## Where it fits

| Track | Link |
|---|---|
| HTB CJCA | Not covered directly |
| ISC2 CC | Not in the CC outline |

[Back to the day list](README.md)
