# CIS Authority Engine — LinkedIn Content Workflow Prototype

A **repository of prompts, editorial guidelines, scripts, and a GitHub Actions scaffold** for researching business-technology and cybersecurity news, preparing LinkedIn drafts, and reviewing them before publication.

**Status:** Workflow prototype / documentation. **No unattended daily collection, automatic post generation, LinkedIn publishing, or measured audience-growth outcomes are verified here.** This is a content-workflow experiment, not an enterprise application or a production news system.

## What is actually included

| Component | Current repository evidence | Status |
| --- | --- | --- |
| News collection | [Python NewsAPI collection script](scripts/collect_news.py); requires `NEWS_API_KEY` and Python dependencies. | Source present; runtime results not validated in this README. |
| GitHub Actions | [Daily News Collection workflow](.github/workflows/daily-news.yml) with `workflow_dispatch`. | **Manual trigger only.** The scheduled trigger is commented out. |
| Draft preparation | [Draft-file helper](scripts/generate_daily_post.py) and [editorial prompts](prompts/). | Scripts/prompts present; post content requires human work and review. |
| Editorial guidance | [Skill and brand resources](skills/cis-growth-engine/) and [workflow description](workflows/daily_content_pipeline.md). | Guidance/template material, not evidence of verified news or engagement. |
| Visuals and analytics | [Canva design rules](skills/cis-growth-engine/canva_design_rules.md), [analytics templates](analytics/). | Templates only; no independently validated visual campaign or performance measurement is claimed. |

## Intended workflow

1. **Collect candidates** with the script only after configuring NewsAPI access; use the existing manual Actions trigger or execute it locally.
2. **Verify news independently.** Raw headlines are research leads, not verified facts, and require source/date/context checks.
3. **Draft using the provided prompts.** Do not confuse generated text with published posts.
4. **Edit and approve manually.** Review relevance, attribution, tone, audience value, and privacy.
5. **Publish manually, if approved.** The repository does **not** automatically post to LinkedIn.
6. **Measure results only with actual platform analytics.** No growth or reach statistics are asserted in this repository.

## Configuration and limitations

The news collector uses **NewsAPI**, not a preconfigured live RSS service. The GitHub Actions schedule remains disabled in [the workflow file](.github/workflows/daily-news.yml); having a workflow file does not prove successful scheduled runs. The script needs a valid `NEWS_API_KEY` and access to its dependency and provider endpoints. Setup directions and runtime behavior should be confirmed before relying on the collector.

This public repository does not publish credentials, secrets, platform tokens, private analytics, or customer information. Content decisions are separate from the technical HomeLab portfolio. The [HomeLab case studies](https://github.com/Ramez-Khalil/enterprise-it-cybersecurity-homelab) remain the stronger source for demonstrated hands-on infrastructure work.

## Author and professional scope

Ramez Khalil · Computer Information Systems, Cal Poly Pomona (expected December 2026). Academic and self-directed work; no official CCNA or AWS certification is claimed.

[GitHub profile](https://github.com/Ramez-Khalil) · [LinkedIn](https://www.linkedin.com/in/ramez-khalil/)
