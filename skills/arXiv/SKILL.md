---
name: arXiv
description: Fetch today's new astro-ph papers from arXiv and produce an HTML summary table, prioritizing dark energy and flux calibration papers.
context: fork
agent: general-purpose
allowed-tools: WebFetch, Write, Bash, Read
---

# Summarize Today's New astro-ph Papers

## Step 1: Fetch the Listings

The arXiv listing page is very long (100+ papers) and a single WebFetch request will truncate it. You MUST fetch the page in multiple passes to get all papers.

**Strategy:** Use the arXiv RSS feed and the listing page together:

1. First, fetch https://rss.arxiv.org/rss/astro-ph to get a machine-readable list of all new paper IDs and titles.
2. Then fetch https://arxiv.org/list/astro-ph/new and ask specifically for the **total counts** shown at the top of the page (e.g., "Showing 107 entries") and the list of arXiv IDs for new submissions and cross-lists.
3. Cross-check: if the RSS feed and the listing page give different ID counts, fetch the listing page again asking specifically for IDs you may have missed.

The listing page has three sections: **New submissions**, **Cross-lists**, and **Replacements**. Include papers from both **New submissions** and **Cross-lists**. Skip Replacements entirely.

Once you have the complete list of arXiv IDs, fetch abstracts in batches by going to https://arxiv.org/abs/<id> for each paper. You can process multiple papers per WebFetch call by asking for specific information.

For each paper, extract:
- **arXiv ID** (e.g., 2503.12345)
- **Title**
- **Abstract**
- **Authors** (first author + "et al." if more than two)

**Important:** Before proceeding to Step 2, verify your paper count matches the total shown on the arXiv page (minus replacements). If you are missing papers, go back and fetch the ones you missed.

## Step 1b: Filter Out Irrelevant Topics

Exclude papers whose primary topic is any of the following:
- **Exoplanets / extra-solar planets** (detection, atmospheres, habitability, planetary formation around other stars)
- **Intergalactic medium** (IGM, Lyman-alpha forest, CGM, gas in galaxy clusters unless directly tied to cosmology)
- **Stellar evolution** (stellar structure, nucleosynthesis, HR diagram evolution, variable stars, stellar populations unless directly tied to cosmological distance measurements)

These papers should not appear in the output at all.

## Step 2: Summarize Each Abstract

For every paper, write a **one-sentence summary** of the abstract — terse and factual, no filler. Aim for 10–20 words. Focus on the main result or method, not background motivation.

## Step 3: Prioritize Key Topics

Identify papers whose title or abstract relates to:
- **Dark energy** (including cosmological constant, equation of state w, BAO, supernovae as distance indicators, cosmic acceleration)
- **Astronomical flux calibration** (including photometric calibration, spectrophotometric standards, throughput, bandpass calibration)
- **Generative AI / large language models** (including machine learning applied to astronomical data, LLMs, foundation models, neural networks for science, AI-assisted analysis)

Flag these papers and place them at the top of the table in a highlighted section.

## Step 4: Generate the HTML Page

Write an HTML file to **/Users/christopherstubbs/Desktop/arxiv_today.html**, overwriting any previous version. The page should:

1. Have a clean, readable black-and-white style (no external dependencies)
2. Include a header showing today's date and "New astro-ph Papers"
3. A **highlighted section** at the top for ALL priority papers (dark energy, flux calibration, AND AI/ML), with a light yellow background on those rows
4. A **main table** for all remaining papers below
5. Table columns:
   - **Title** — clickable link to the arXiv abstract page (https://arxiv.org/abs/<id>)
   - **Authors** — first author et al.
   - **Summary** — the one-sentence summary
6. Keep the HTML self-contained (inline CSS, no JavaScript needed)

## Step 5: Open and Report

After saving the file, open it in the default browser:

    open /Users/christopherstubbs/Desktop/arxiv_today.html

Then report:
- Total number of papers listed (after filtering)
- How many were excluded by the topic filter
- How many were flagged as priority (dark energy / flux calibration)
- The filename and path
