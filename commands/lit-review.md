---
name: lit-review
description: Write a literature overview on a research question with numbered sources, stated inclusion rules and a search log, saved as Markdown and CSV
argument-hint: <research question> [since <year>] [standard | wide] [budget in USD]
---

Write a literature overview using the `literature-review` skill from this plugin for: $ARGUMENTS

First show the plan: the question, the queries, the sources with their caps, the limits, the inclusion and exclusion rules, and a table of runs with the total cost. Say that the Actors are paid Actors published by this plugin's author and billed to the user's Apify account, and wait for a yes; never exceed the budget the user gives. Then run the searches, log each one, merge duplicates, screen titles and abstracts against the rules, and write `lit-review-<topic>-<YYYY-MM-DD>.md` and `lit-review-<topic>-<YYYY-MM-DD>.csv` in the working folder, or as downloadable files in chat. Every finding ends with the number of a fetched work, and every work has its DOI or link. Say near the top that this is a rapid overview of a capped search, not a systematic review, and that only abstracts were read. Finish with the main findings, the counts, the cost and the file paths. For an unattended review, hand the approved plan and budget to the `literature-review-writer` agent. If the question is missing, ask for it.
