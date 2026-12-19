# LinkedIn editorial workflow prototype

I designed a workflow for collecting technology headlines, checking the sources and preparing LinkedIn posts for review. The repository combines a Python collector with editorial prompts and a manual publishing process.

## From headline to draft

1. The [news collector](scripts/collect_news.py) uses NewsAPI. It requires a configured `NEWS_API_KEY`. The [GitHub Actions workflow](.github/workflows/daily-news.yml) runs on manual request. Its schedule is disabled.
2. The [news review prompt](prompts/news_analysis.md) helps organize candidate stories. An editor checks the original source, date and context.
3. The [draft helper](scripts/generate_daily_post.py) and [writing prompt](prompts/daily_post_generation.md) provide a starting point for a post. The editor reviews the text and decides whether to publish manually.
4. The [tracking template](analytics/engagement_tracking.md) provides a place to record actual performance after publication.

## Design and limits

The [workflow notes](workflows/daily_content_pipeline.md) describe the proposed process. The [editorial guidelines](skills/cis-growth-engine/) and [visual design notes](skills/cis-growth-engine/canva_design_rules.md) are reference materials. This prototype has no verified unattended publishing runs or measured audience-growth results.
