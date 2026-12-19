# Humani-TBench: benchmark plan

**Status:** draft for the team to comment on, 19 December 2026. Nothing here is built yet.

Humani-TBench will measure how well an AI system can do a humanitarian evidence review. We take reviews that experts have already published, give a system the same question, and compare what it finds, keeps and concludes with what the experts did.

We start with five published reviews and two tasks, searching and screening. Both can be scored by counting, without a model judging another model. Scoring the written brief comes later, because it needs human checking.

## What we need from you

These seven decisions shape everything after them. Each has a proposal, so a "yes" is enough.

| # | Decision | Proposal | Who should decide |
|---|---|---|---|
| 1 | Which reviews go in the pilot? | The five in [Pilot reviews](#pilot-reviews) | Humanitarian and health experts |
| 2 | What counts as "kept" at screening? | Any paper not labelled EXCLUDE, with stricter cut-offs reported beside it | Review methods expert |
| 3 | Who checks the reference data? | Two people per review, working separately, and a third who settles differences | Project leads |
| 4 | Which reviews stay out of sight until version 1.0? | The five pilot reviews are public; the rest are published with version 1.0 | Project leads |
| 5 | What licence for the dataset? | CC BY 4.0 for what we write; links and identifiers only for the papers | Project leads, with EPFL's advice |
| 6 | Which outside systems do we compare with? | At least one that isn't ours, if its terms allow publishing scores | Project leads |
| 7 | Who owns each phase? | Names to fill in under [Phases](#phases) | Project leads |

## Why build it

- **We have no objective score for the pipeline today.** `chitchat evaluate` has a model compare two briefs. That is useful for development, but it can't tell us how many important papers we missed.
- **We can't yet justify our own choices.** Deep or shallow search, one model or another, and the Critic agent are all judgement calls until there is a score to compare.
- **Humanitarian reviews seem to be missing from existing benchmarks.** Existing datasets are mostly on health and medicine. We have only searched briefly, so a proper check is part of Phase 0.

| Existing work | What it covers | How we relate to it |
|---|---|---|
| [SYNERGY+](https://github.com/asreview/synergy-dataset) | Screening decisions from 114 reviews, built on OpenAlex, CC0 | The closest model for our screening data. Check whether any of its reviews are humanitarian |
| [Chan 2025](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12527522/) | Over 8,000 reviews on 51 health and medical topics | Much larger, for title and abstract screening |
| [SciLitBench](https://arxiv.org/abs/2609.05505) | Screening and data extraction, from one review on automating reviews | Several stages, like ours, but one topic |
| [HumSet](https://aclanthology.org/2022.findings-emnlp.321/) and [HumVI](https://arxiv.org/abs/2410.06370) | Humanitarian text, labelled by experts | Same field, different task |
| [HumaniBench](https://arxiv.org/abs/2505.11454) | Multimodal models and human-centred principles | Unrelated, but the name is close. Say so in the README and the paper |

## The three tasks

Each task is scored separately, so a system can take part in only one. A weak search then can't hide good screening.

| | Task 1: Search | Task 2: Screening | Task 3: Brief |
|---|---|---|---|
| The system gets | The question and the search end date | The question, the inclusion criteria and a fixed list of papers | The question and the review's included studies |
| It returns | A list of papers | Keep or drop for each paper | A written answer with citations |
| We compare with | The studies the review included | The same list | The review's main findings |
| Main score | Recall: the share of included studies found | Recall, with the share of reading saved | Findings reached, and claims supported by their source |
| Needs a judge? | No | No | Yes, with human checks |
| When | Pilot | Pilot | After the pilot |

Two extra runs are reported but kept out of the main scores:

- **Screening from the question alone,** without the review's criteria. This is how the pipeline is really used, since it drafts its own criteria.
- **The whole pipeline, end to end,** where the brief is written from whatever the system found itself.

### Task 1: Search

- **Main score, recall:** included studies found ÷ all included studies.
- **Reachable recall:** the same, counting only the studies that exist in the open sources we search (OpenAlex, Europe PMC, arXiv). This separates "our search was poor" from "the study isn't there to find".
- **Effort:** how many papers the system returned, and how many included studies there are per 100 papers returned.

We don't report precision as if it were exact. A paper missing from the review's list may still be relevant: the experts may never have seen it.

### Task 2: Screening

- **Recall:** included studies kept ÷ included studies in the list. Missing a relevant study is the most serious error, so this comes first.
- **Precision:** included studies kept ÷ all papers kept.
- **Work saved:** the share of papers a person no longer has to read, minus the share of included studies lost. This is the usual "work saved over sampling" score.
- **Our four labels** are scored at three cut-offs: everything but EXCLUDE (the main one), MEDIUM and above, and HIGH only.
- **Papers the system skipped or failed on** count as dropped, and their number is shown. Otherwise a system could look better by failing on hard papers.

**The fixed list** has every included study plus papers the review would have rejected. Most reviews don't publish what they rejected, so we rebuild it: run the review's published search again in open sources, add the papers found in Task 1, and mark everything not included as "not included". Some of those marks will be wrong, so two people check a random sample of 50 per review and we publish the error rate.

### Task 3: Brief

- **Findings reached:** each reference finding is marked reached, partly reached, missed or contradicted. Contradicted findings are shown on their own, because they are the most harmful.
- **Claims supported:** for a sample of claims, does the cited passage support the claim: yes, partly or no?
- **Judging:** a judge model from a different family than the system's model, with people marking at least 20% of the items. We publish how often they agree, and use the human marks if agreement is poor.

## Rules that keep it fair

1. **Same end date.** Each review stopped searching on some date, so later papers can't count for or against a system. Papers from later years are removed before scoring. Our sources often give only a year, so papers from the end year itself count only if they are on the included list.
2. **No copying the answer.** The published review, its protocol and its preprints are removed from what a system may use for that question. If a system can't block them, its result is marked "not blocked".
3. **Show what the model may already know.** A model may have read these reviews in training. We record each model's cutoff date and report reviews published before and after it separately.
4. **One study, several papers.** A study is often reported in more than one article. Finding any of them counts as finding the study.
5. **Show the spread.** Model output varies between runs, so each system runs three times and we report the average and the range.
6. **Each review counts equally.** A review with 51 studies must not outweigh one with 13. We average over reviews and always publish the score for each one.
7. **No ranking on five reviews.** Five are enough to test the method, not to say that one system is better than another by a few points.

## Pilot reviews

These five are open access, and together they cover cash, child health, hygiene, vaccination and mental health. They vary in size, date and type of evidence.

| Review | Included | Searched | Licence | Why it's here |
|---|---|---|---|---|
| [Cash transfers and health in humanitarian settings](https://doi.org/10.1136/bmjgh-2021-007902), BMJ Global Health 2022 | 23 studies | No start date, to 8 December 2021 | CC BY | No grey literature, so it should be the easiest to reach. **Do this one first** |
| [Child public health in conflict-affected populations](https://doi.org/10.1371/journal.pgph.0004880), PLOS Global Public Health 2025 | 51 studies | 1 January 2012 to 20 February 2025 | CC BY | Broad question, and includes grey literature |
| [Menstrual hygiene management in humanitarian crises](https://doi.org/10.3389/fpubh.2022.1018092), Frontiers in Public Health 2022 | 21 articles | January 2000 to April 2022 | CC BY | Qualitative findings as well as numbers |
| [Vaccination of forcibly displaced children](https://doi.org/10.1001/jamanetworkopen.2025.16237), JAMA Network Open 2025 | 39 studies | No date limits, searched November 2023 | CC BY | Mostly numbers: coverage and the factors behind it |
| [Promoting mental health in people affected by humanitarian crises](https://doi.org/10.1002/14651858.CD014300.pub2), Cochrane 2024 | 13 trials | To January 2023 | CC BY-NC | Trials only, with strict criteria |

The counts, dates and licences come from the articles or their abstracts. The first step for each review is to check them against the full text.

**For later:**

- [Shelter and settlements and health](https://doi.org/10.1186/s13031-026-00811-3) (Conflict and Health 2026, CC BY). It reports 138 articles and is recent, which helps with rule 3.
- [Vaccination delivery in protracted crises](https://doi.org/10.1186/s12913-022-08653-4) (BMC Health Services Research 2022, CC BY), 50 studies.
- The eight 2017 reviews of the [Humanitarian Evidence Program](https://fic.tufts.edu/research-item/the-humanitarian-evidence-program/), on topics such as shelter, outbreaks and child protection. We couldn't find their licence, so ask Tufts and Oxfam first.

**A review qualifies if** it has a clear humanitarian question, states its search dates and inclusion criteria, lists its included studies, has 10 to 100 of them, and can be read for free. We leave out reviews written by anyone on this project.

## What one benchmark item looks like

Each review is one folder, with one file people can read and edit:

```yaml
id: cash-health-2022
question: "What is the impact of cash transfers on health outcomes and the use of health services in humanitarian settings?"
topic: cash
review:
  title: "Impact of conditional and unconditional cash transfers on health outcomes and use of health services in humanitarian settings: a mixed-methods systematic review"
  doi: 10.1136/bmjgh-2021-007902
  licence: CC BY 4.0
  published: 2022-01-25
search:
  from: null                # no start date
  to: 2021-12-08
  grey_literature: false
blocked:                    # never allowed as evidence for this question
  - doi:10.1136/bmjgh-2021-007902
  - prospero:CRD42021237275
criteria:                   # in our own words, from the review's methods
  include: ["..."]
  exclude: ["..."]
included:
  - study: "Author 2019"
    reports:                # every article about this study
      - {doi: "10.xxxx/example", title: "...", year: 2019}
    open_sources: [openalex, europepmc]   # where it can be found; empty if nowhere
findings:                   # 3 to 5, in our own words, for Task 3
  - id: F1
    text: "..."
    where: "Results, Table 2"
checked_by: ["...", "..."]
```

The list for Task 2 sits beside it as `pool.jsonl`, one paper per line: identifier, title, year, and `included: true` or `false`.

**What we publish:** identifiers, titles, years, our labels, and findings in our own words. **What we don't:** abstracts, PDFs or copied text. A script downloads the abstracts from OpenAlex, as SYNERGY+ does with its Python package.

## How any system can take part

A submission is one folder with a small file per task. Nothing in it depends on our pipeline.

| File | Contents |
|---|---|
| `system.yaml` | Name, version, models and their cutoff dates, settings, and whether the blocked papers were blocked |
| `<item>/search.jsonl` | One paper per line: `doi`, `title`, `year` |
| `<item>/screening.jsonl` | One paper per line: `id`, `keep` (true or false), and an optional `score` |
| `<item>/brief.md` and `sources.json` | The answer, and which paper each citation points to |

Papers are matched by DOI, then by title with punctuation and capitals ignored, if the years are at most one apart. Title matching matters: in our local test runs, only about 60% of papers came with a DOI. Near misses are listed for a person to check, never counted silently.

## What has to change in the code

Two things in the pipeline would give wrong scores if we ran it as it is today:

- **The oldest allowed year.** `configs/pipeline.rcp.yaml` sets `min_year: 2020`, which skips older papers. Most of these reviews include studies from before 2020, so the benchmark needs its own config without it.
- **No end date.** The search can't stop at a given year, and each source returns at most 25 papers per query. Recent papers take places that older ones need, which lowers recall unfairly. Removing them afterwards is enough for a first test. The real fix is a date limit in mmore's search.

| Change | Where | Phase |
|---|---|---|
| Read and check the item files | `src/chitchat/benchmark/` | 1 |
| Score a submission for Tasks 1 and 2, with tests on a small made-up example | `src/chitchat/benchmark/` | 2 |
| Search end date, per source | mmore, then `search` settings | 2 |
| Block listed papers | After `discover`, before `sanitize` | 2 |
| Benchmark config: no `min_year`, and no Google Scholar, since its results can't be repeated | `configs/pipeline.benchmark.yaml` | 2 |
| Screen a given list of papers, without searching | `screen` stage | 2 |
| Run the pipeline on every item and write a submission | `src/chitchat/benchmark/` | 3 |
| Score briefs, reusing the judge from `evaluate` | `src/chitchat/benchmark/` | 4 |

There would be three commands:

```bash
uv run chitchat benchmark check               # are the item files complete and correct?
uv run chitchat benchmark run -c <config>     # run our pipeline on every item
uv run chitchat benchmark score <submission>  # score any system's folder
```

The data goes in `benchmarks/humani-tbench/`, with one folder per review, and the published results in `benchmarks/results/`.

## Systems to compare in the first results

| System | Tasks | What it tells us |
|---|---|---|
| The pipeline, deep search | 1, 2, 3 | Our main result |
| The pipeline, shallow search | 1 | What the deep search adds |
| One plain keyword search in OpenAlex | 1 | The least any system should beat |
| Keep every paper | 2 | Perfect recall and no work saved: the floor |
| One yes/no prompt per paper | 2 | What our criteria and rules add |
| One search and one answer (the current baseline in `evaluate`) | 3 | What the four agents add |
| An outside system | Those it supports | That the benchmark isn't built around us |

Once these work, the same setup can test single choices: the model, thinking on or off, and with or without the Critic. Settings are tuned on the pilot reviews only, never on the reviews held back for version 1.0.

## Phases

Each phase ends with a check, and we only go on if it passes. There are no dates yet: nobody has timed the manual work, so Phase 1 measures it on one review and we plan the rest from that.

| Phase | Work | Finished when | Owner |
|---|---|---|---|
| **0. Agree** | Settle the seven decisions. Check properly for existing humanitarian benchmarks | Decisions written into this file | *to fill in* |
| **1. One review** | Build the cash transfers item by hand, and time it. Write `benchmark check`. Find out how many of its 23 studies are in open sources | Two people agree on the item, and we know the time per review and the reachable share | *to fill in* |
| **2. Five reviews** | Build the other four and the Task 2 lists. Write `benchmark score`. Make the pipeline changes | All five pass `check`, and the scores match a hand calculation on one review | *to fill in* |
| **3. First results** | Run our pipeline and the simple baselines on RCP, three times each. Add one outside system | One table for Tasks 1 and 2, and someone else can reproduce it from the docs | *to fill in* |
| **4. Briefs** | Write the reference findings. Add the judge and the human marking | Judge and human agreement is measured and published | *to fill in* |
| **5. Version 1.0** | Grow to about 20 reviews. Publish the dataset, results and paper | See the checklist below | *to fill in* |

**When to stop or change course**

- **Phase 1:** if fewer than half of a review's studies are in open sources, replace that review. If this happens with most of them, the search task needs other sources, such as ReliefWeb, before we go further.
- **Phase 2:** if more than 1 in 10 of the sampled "not included" papers turn out to be relevant, fix the lists before publishing any precision score.
- **Phase 4:** if the judge model and people often disagree, publish human scores only.

These limits are proposals. Please challenge them.

### Checklist for version 1.0

- [ ] About 20 reviews, each checked by two people
- [ ] The README opens with the tasks, the dataset, how to take part and the results; the pipeline moves down as the reference system
- [ ] A results table, with the score for each review, the spread, and the date of each run
- [ ] The dataset on Hugging Face, with a page on how it was made, its licence and its limits
- [ ] `CITATION.cff`, a tagged release and a DOI from Zenodo
- [ ] Instructions for sending in results, and a rule for fixing errors: corrections make a new version, and old scores keep their version number

## Risks

| Risk | What we do about it |
|---|---|
| Much humanitarian evidence is in reports by NGOs and agencies, not journals | Report reachable recall, and mark each item that relies on grey literature |
| Published reviews miss studies and make mistakes too | Call the list "what the experts included", not the truth. Review a sample of the papers they didn't include |
| The topics lean towards health, because health reviews are the best documented | Choose the next reviews from protection, shelter, food security and education |
| Open sources change, so a search run next year gives other results | Publish each system's returned list with its date. Scores are always computed from the saved list |
| The reviews are public, so nobody's test set is truly secret | Hold back the list until version 1.0, report by model cutoff date, and add new reviews with each version |
| A good score is read as "safe to use without people" | State on the results page that the benchmark measures agreement with past reviews, not fitness for decisions in the field |
| We set the test and take part in it | Publish the scoring code, the outputs and at least one outside system, and invite corrections |

## Next step

Comment on the [seven decisions](#what-we-need-from-you). Phase 1 needs only decisions 1 and 3, so it can start as soon as those two are settled.
