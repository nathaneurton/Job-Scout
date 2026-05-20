# Job Scout V1

A multi-node AI pipeline that automatically pulls job listings, scores them against a candidate profile, and surfaces only the best matches.

## What It Does

- Pulls remote job listings from an external API
- Cleans raw HTML using custom JavaScript
- Scores each listing against a candidate profile using Claude
- Filters automatically to surface only high-fit results (score 6+)
- Runs end-to-end without manual intervention

## Built With

- n8n — workflow automation
- Claude API — LLM-powered scoring and evaluation
- JavaScript — HTML cleaning and data transformation

## Why I Built It

Manually reviewing job listings is inefficient and inconsistent. This pipeline automates the filtering process using AI scoring — a practical example of how LLMs can replace repetitive human judgment calls inside a real workflow.
