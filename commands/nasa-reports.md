---
name: nasa-reports
description: Search the NASA Technical Reports Server for public reports by topic, center, type, report number or date, with record and PDF links
argument-hint: <topic | report number> [center] [document type] [since <year>]
---

Search NASA technical reports using the `nasa-report-search` skill from this plugin for: $ARGUMENTS

Work out the topic or number, the NASA center, the document type and the dates. Always send `query` and `maxResults`, with an empty `query` only when citation IDs or filters are sent. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait, read the dataset, the status message and the `SUMMARY` record, and present the table with type, center, date, report number, record link and PDF link, a short summary from the abstracts with a report number on each claim, the fetched time and the Apify cost line. Leave empty fields empty. If nothing to search for is given, ask for a topic.
