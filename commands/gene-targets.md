---
name: gene-targets
description: Look up approved human gene symbols and IDs in HGNC, and target, disease, drug or variant records in Open Targets, for research
argument-hint: <gene symbol, alias or ID | disease | drug> [more genes]
---

Look up genes and drug targets using the `gene-target-research` skill from this plugin for: $ARGUMENTS

Work out whether each input is a gene, a disease, a drug or an identifier. Use HGNC for symbols, aliases and IDs, and Open Targets for target, disease, drug, variant and study records. Always send the search field and the cap. Before the first paid run in this conversation, name the Actors, say they are paid Actors published by this plugin's author and billed to the user's Apify account, give the estimate from the price table (a list of genes is one HGNC run each) and wait for a yes. Then run, wait, read the dataset, the status message and the summary record, keep only exact matches, and present the IDs with their links, the read time or data release and the Apify cost line. Say that an Open Targets search score is text relevance, not evidence of a link. This is research information, not medical advice; never interpret a personal genetic test or recommend a drug. If nothing to look up is given, ask for it.
