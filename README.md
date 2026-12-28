# RomansBenchmark

**Reading a Whole Novel Is No Longer Hard: Sixteen Language Models on Five Unseen French Novels**

Can current language models answer questions about a complete novel they have never seen? This benchmark asks 100 open-ended questions, about the plot and the characters' motives, on five French novels posted online in December 2026. Each model receives the full novel, up to about 136,000 tokens, and answers one question per conversation.

📄 **[Read the article (PDF, 3 pages)](RomansBenchmark.pdf)**

## Results

The score is the percentage of correct answers, with partial answers counting for half. In the last column, models get only the title and the author, and must guess.

| Model | With the novel | Without the novel (guessing) |
|---|---:|---:|
| Claude Opus 5.6 | 100 | 32.5 |
| Claude Sonnet 5.6 | 100 | 29.5 |
| GPT-6.1 Terra | 99.5 | 3.5 * |
| Claude Opus 5 | 98 | 25.5 |
| Claude Sonnet 4.6 | 97.5 | 16 |
| DeepSeek V4.1 Flash | 97 | 18 |
| Claude Opus 4.6 | 96.5 | 21.5 |
| Claude Sonnet 5 | 96.5 | 20 |
| Claude Haiku 4.5 | 96 | 7 |
| GPT-5.6 Luna | 96 | 17.5 |
| GPT-5.6 Terra | 95.5 | 19.5 |
| GPT-6 Luna | 94.5 | 17 |
| Claude Haiku 5.5 | 93 | 12.5 |
| Gemma 4 31B | 86 | 18 |
| Gemini 3.1 Flash Lite | 84.5 | 16.5 |
| GPT-5.4 Nano | 79 | 13.5 |

\* GPT-6.1 Terra declined to guess on about two thirds of the questions.

With 100 questions and a single run, differences of one or two points are not meaningful. GPT-6.1 Terra is also the judge that grades all answers, including its own. The article discusses these and other limitations.

## Question dataset

The question dataset is not in this repository yet. **It will be published in a few months.** Until then, it is withheld to limit the risk of models being tuned to the test. The article shows six example questions.

## Building the article

```
pdflatex RomansBenchmark.tex
pdflatex RomansBenchmark.tex
```

## License

The article, its LaTeX sources and its figures are © 2026 Luc Gillibert, licensed under [CC BY 4.0](LICENSE). The novels belong to their respective authors and are not included here.
