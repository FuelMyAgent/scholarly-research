---
name: open-books
description: Find free open access academic books on a subject in the Directory of Open Access Books, with ISBN, DOI, license and full-text link
argument-hint: <subject | DOAB handle> [language] [since <year>]
---

Find open access books using the `open-access-books` skill from this plugin for: $ARGUMENTS

Work out the subject or the DOAB handle, and any language, years or license needs. Send `query` or `handle`, never both, with the cap, as the skill's contract says. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait, read the dataset, the status message and the `SUMMARY` record, apply the language, year and license filters to the rows, and present the table with the license as given, the full-text link, the DOI or DOAB record, the fetched time and the Apify cost line. List only books in the fetched rows. If the subject is missing, ask for it.
