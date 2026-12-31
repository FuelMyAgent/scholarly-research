---
name: find-papers
description: Find scholarly papers on a topic, by an author or by DOI on OpenAlex, Semantic Scholar or Google Scholar, with citation counts and links
argument-hint: <topic | author | DOI or arXiv ID> [since <year>] [most cited | newest] [open access]
---

Find scholarly papers using the `paper-search` skill from this plugin for: $ARGUMENTS

Work out the topic, author or identifier, the years, the type and the order. Pick the source with the skill's routing (OpenAlex by default for a topic), and always send the search field and the cap. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait, read the dataset, the status message and the `OUTPUT` record, merge duplicates, and present the table with DOI or link, each citation count with its source and date, a short summary with a paper number on each claim, the note that only abstracts or snippets were read, and the Apify cost line. Cite only papers in the fetched rows, and never complete a citation from memory. If the topic is missing, ask for it.
