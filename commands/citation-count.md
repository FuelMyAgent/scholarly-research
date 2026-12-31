---
name: citation-count
description: Get citation counts for one or more DOIs from OpenCitations, list who cites a paper, or check that references match their DOIs
argument-hint: <DOI or PMID> [more DOIs] [who cites it | its references | check my list]
---

Check citations using the `citation-check` skill from this plugin for: $ARGUMENTS

Work out the identifiers and the job: counts (OpenCitations `counts` plus `metadata`, so each count shows its title), citing papers or references with titles (Semantic Scholar), or a reference check. Always send `maxResults` to OpenCitations, because its default is 1,000 rows. If only a title is given, find the DOI first and let the user confirm it; never supply a DOI from memory. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait, read the `SUMMARY` or `OUTPUT` record, and present each count with its source and date in its own column, identifiers with no record listed as such and not as 0, and the Apify cost line. If no identifier or title is given, ask for one.
