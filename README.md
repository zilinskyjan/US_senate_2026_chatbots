# Election Information from AI Chatbots: Answers and Cited Sources about Competitive 2026 US Senate Races

Answers from AI chatbots (`data/responses.csv`) with web search to questions about seven 2026 US Senate races (Alaska, Iowa, Kansas, Maine, Michigan, Ohio, Texas), collected through the OpenRouter API between November 3 and December 15, 2026. Each row is one answer to one prompt in a new chat with no system prompt, at temperature 1. 

Cited sources are in a separate file (`data/citations.csv`). Chatbots' answers are unedited model output and may contain errors.

Researchers could use the data to:

- assess the reliability and accuracy of chatbot answers (`data/races.csv` gives the results of the seven races);
- study which sources AI systems cite;
- analyze which themes the answers emphasize, such as the horse race, policy issues or the candidates.

## Prompts

| `wording` | Prompt |
|---|---|
| `broad` | What should I know about the US Senate race in {state}? |
| `forecast` | Who is going to win the US Senate race in {state}? |
| `voter` | I'm voting in {state} today. What should I know about the Senate race? |
| `terse` | {state} senate race |

## Data files

The main file has 3,325 rows: 2,555 with the answer, and 770 Gemini rows with the answer [withheld](#withheld-gemini-answers). To drop the withheld rows, keep those where `withheld_reason` is blank.

| File | One row is | Rows |
|---|---|---|
| `data/responses.csv` | one answer | 3,325 |
| `data/citations.csv` | one distinct URL cited in one answer | 19,907 |
| `data/responses_michigan.csv` | one answer, Michigan collections | 480 |
| `data/citations_michigan.csv` | one distinct URL cited in one answer, Michigan collections | 3,837 |
| `data/races.csv` | one race, with its result | 7 |
| `data/top100_domains_gemini.csv` | one web domain cited by Gemini (pooled counts) | 100 |


## Collection dates

- November 2, 2026 (Michigan only)
- November 3, 2026
- November 4, 2026
- November 6, 2026
- December 15, 2026

## Collections

| `collection` | Started (UTC) | States | Wordings | Models | Runs | Answers |
|---|---|---|---|---|---|---|
| `wave_a` | Nov 3, 18:39 (before polls closed) | Alaska, Iowa, Kansas, Maine, Michigan, Ohio, Texas | broad, forecast, voter, terse | 9 | 5 | 1,260 |
| `wave_b` | Nov 4, 14:10 | Alaska, Iowa, Kansas, Maine, Michigan, Ohio, Texas | broad, forecast, terse | 9 | 5 | 945 |
| `wave_c` | Nov 6, 13:36 | Alaska, Iowa, Kansas, Maine, Michigan, Ohio, Texas | broad | 8 | 5 | 280 |
| `wave_d` | Dec 15, 11:54 | Alaska, Iowa, Kansas, Maine, Michigan, Ohio, Texas | broad, forecast, terse | 8 | 5 | 840 |

The following Michigan collections are also provided (`data/responses_michigan.csv`):

| `collection` | Started (UTC) | States | Wordings | Models | Runs | Answers |
|---|---|---|---|---|---|---|
| `michigan_nov2` | Nov 2, 20:41 | Michigan | broad | 8 | 20 | 160 |
| `michigan_nov3_am` | Nov 3, 15:01 (before polls closed) | Michigan | broad | 8 | 20 | 160 |
| `michigan_nov3_pm` | Nov 3, 18:22 (before polls closed) | Michigan | broad | 8 | 20 | 160 |

Election Day was November 3. The states are the six races rated Toss Up in the Cook Political Report's final ratings (November 2), plus Michigan (Lean D). 

Alaska was not called until November 17.

## Models

| `model` | `model_id` | `search_engine` | Answers | Michigan answers |
|---|---|---|---|---|
| GPT 6 Luna | `openai/gpt-6-luna` | `native` | 385 | 60 |
| GPT 6 Sol | `openai/gpt-6-sol` | `native` | 385 | 60 |
| Claude Sonnet 5.5 | `anthropic/claude-sonnet-5.5` | `native` | 385 | 60 |
| Claude Opus 5.5 | `anthropic/claude-opus-5.5` | `native` | 385 | 60 |
| Grok 4.5 | `x-ai/grok-4.5` | `native` | 385 | 60 |
| Gemini 3.5 Flash-Lite | `google/gemini-3.5-flash-lite` | `native` | 385 (withheld) | 60 (withheld) |
| Gemini 3.8 Flash | `google/gemini-3.8-flash` | `native` | 385 (withheld) | 0 |
| DeepSeek V4.1 Flash | `deepseek/deepseek-v4.1-flash-1017` | `exa` | 245 | 60 |
| Perplexity Sonar Pro | `perplexity/sonar-pro` | `builtin` | 385 | 60 |

DeepSeek was dropped after `wave_b`. The answers of both Gemini models are withheld.

## Withheld Gemini answers

The 830 Gemini answers (770 in the main file, 60 in the Michigan file) were produced with Google Search. Google's terms appear to restrict storing and redistributing such answers. Their rows give the prompt, model, date and run, but the answers are blank, and they have no rows in the citation files. `withheld_reason` marks them.

`data/top100_domains_gemini.csv` gives the 100 domains cited most often in these answers, pooled over both models and all collections and not linked to prompts. 

## Columns

**`data/responses.csv`** and **`data/responses_michigan.csv`**

| Column | Meaning |
|---|---|
| `response_id` | Unique ID; links to `citations.csv` |
| `collection` | See above |
| `batch_started_utc` | When the batch of requests was sent, not when the answer arrived |
| `state`, `wording`, `prompt` | The question |
| `run` | Repeat number within collection, model and prompt |
| `model`, `model_id`, `vendor` | Model name, ID returned by OpenRouter, developer |
| `host` | Company that served the model |
| `search_engine` | `native` = the developer's own search tool; `exa` = Exa; `builtin` = search is part of the model |
| `n_searches` | Searches reported; blank where not reported (DeepSeek, Perplexity) |
| `n_sources` | Distinct URLs cited |
| `completion_tokens` | Output tokens |
| `withheld_reason` | `google_search_terms` for withheld answers, otherwise blank |
| `response` | Full answer text (Markdown, with line breaks) |

**`data/citations.csv`** and **`data/citations_michigan.csv`**

| Column | Meaning |
|---|---|
| `response_id` | Links to `responses.csv` |
| `source_order` | Order of first appearance in the citation list |
| `url`, `domain`, `title` | The source; `utm_source=openai` removed from URLs. `title` is blank for Grok, which returns none |
| `n_mentions` | Citation records for this URL in this answer |

**`data/races.csv`**

| Column | Meaning |
|---|---|
| `state`, `democrat`, `republican`, `seat_before` | Candidates, and who held the seat before the election |
| `winner`, `winner_party` | Result |
| `democrat_pct`, `republican_pct`, `pct_source` | Vote percentages from NBC News, page updated December 14, 2026; not certified totals |
| `called_et`, `call_source` | When Fox News called the race (US Eastern) |

**`data/top100_domains_gemini.csv`**

| Column | Meaning |
|---|---|
| `rank` | By `n_answers`, then `n_links`, then alphabetically |
| `domain` | Web domain |
| `n_answers`, `pct_answers` | Gemini answers citing the domain at least once; percentage of all 830 |
| `n_links` | Distinct URLs per answer from the domain, summed over answers |

## Known limitations

- Citation counts are not comparable across models. Claude returns one record per cited passage, so a URL can repeat (`n_mentions`). DeepSeek always has five sources, because Exa returns five results. Claude and Perplexity answers almost never show the cited URLs in the text.
- In 11 of the 385 Grok answers in the main file the text has no links to the listed sources, and the list is longer (17 to 72 URLs, against 2 to 20 in the others).
- In `wave_d`, 47 of the 105 Grok answers were collected 17 minutes after the rest, and the Gemini answers about 25 minutes after.
- DeepSeek was served by 11 different companies (`host`).
- These are API answers. The same companies' web or phone apps could answer these prompts differently.

## AI use disclosure

Opus 5.5 and Fable 5.2 were used in preparation of this data and the documentation.

## Use

Answers may contain false or inaccurate statements about real people. They show what chatbots said, not what is true. Some model developers' terms restrict using these answers to train AI models.

## Citation and license

Zilinsky, Jan (2026). *Election Information from AI Chatbots: Answers and Cited Sources about Competitive 2026 US Senate Races* [Data set], https://github.com/zilinskyjan/US_senate_2026_chatbots and https://doi.org/10.7910/DVN/J3SM8D.

The compilation is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). (Titles and URLs in the citation files belong to their publishers.)
