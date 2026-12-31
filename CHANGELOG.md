# Changelog

## 1.0.1 (2026-12-31)

- Works with one shared Apify connector. In the Claude app (chat and Cowork) you add the FuelMyAgent connector once, `https://mcp.apify.com/?tools=call-actor,fetch-actor-details`, and sign in to Apify. That one connector serves every FuelMyAgent plugin. The README's set-up step says how. In Claude Code and the other apps nothing changes: the plugin brings its Apify server as before.
- Every skill has a new section, "How to start an Actor": it starts each Actor with the Actor's own tool where the plugin's server is connected, and otherwise with `call-actor` on any connected Apify connector, with a spending limit. It uses only this plugin's Actors and starts each run once.

## 1.0.0 (2026-12-31)

- First release, wrapping 8 Apify Actors through Apify's hosted MCP server (`scholarly-data`).
- Papers by topic, author, DOI or arXiv ID on OpenAlex, Semantic Scholar and Google Scholar, with abstracts or snippets, citation counts and open-access links.
- Citation counts, citing papers and references by DOI from OpenCitations and Semantic Scholar, and a check that references match their DOIs.
- Literature overviews with stated inclusion rules, a numbered source for each claim, counts for every step and a search log that can be repeated. They are not systematic reviews, and they say so.
- Open access books from DOAB, public NASA technical reports, HGNC gene symbols and IDs, and Open Targets records.
- One shared set of citation rules: only fetched works are cited, each with a DOI or link; nothing is completed from memory; citation counts name their source and date and are never mixed; answers say when only abstracts were read.
- Seven skills (paper-search, citation-check, literature-review, open-access-books, nasa-report-search, gene-target-research, scholarly-cost-estimate), six commands (find-papers, citation-count, lit-review, open-books, nasa-reports, gene-targets) and the literature-review-writer agent.
- Every skill names the Actor as the plugin author's paid Actor, shows the estimate and waits for a yes before the first paid run in a conversation.
- Actor inputs, outputs, prices and READMEs were read from the public Apify API on 2026-12-31; no Actor was run through the plugin before release.
