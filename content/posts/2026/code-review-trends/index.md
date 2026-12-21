---
title: "Bye Code Review Trends"
description: "AI bots went from 0.1% to 38% of pull request reviews on public GitHub in three years. Then the data source broke."
date: 2026-12-20T12:00:00-08:00
tags: ["AI", "Code Review", "GitHub", "Open Source"]
author: "Bruno Garcia"
showToc: true
TocOpen: false
draft: false
hidemeta: true
comments: false
type: posts

cover:
    image: "site-home-light.png"
    imageDark: "site-home-dark.png"
    relative: true
    alt: "The Code Review Trends homepage, showing AI's share of code reviews on GitHub over time."

resources:
- src: 'site-home-dark.png'
- src: 'site-home-light.png'
- src: 'ai-share-dark.png'
- src: 'ai-share-light.png'
- src: 'data-collapse-dark.png'
- src: 'data-collapse-light.png'
- src: 'site-compare-dark.png'
- src: 'site-compare-light.png'
- src: 'site-status-dark.png'
- src: 'site-status-light.png'
- src: 'site-org-dotnet-dark.png'
- src: 'site-org-dotnet-light.png'
- src: 'site-products-light.png'
- src: 'site-products-dark.png'
- src: 'site-orgs-light.png'
- src: 'site-orgs-dark.png'
- src: 'site-repos-light.png'
- src: 'site-repos-dark.png'
- src: 'site-org-light.png'
- src: 'site-org-dark.png'
- src: 'code-review-trends-broken-tweet.jpg'
- src: 'light-table-reviews.jpg'
- src: 'dark-table-reviews.png'

---

I'm shutting down [Code Review Trends](https://codereviewtrends.com). This post will cover why I originally created it and why I'm shutting it down.

## TL;DR

- AI bots went from **0.1%** of pull request review events on public GitHub in January 2023 to **38%** in February 2026. That share is inflated by bots reviewing again on every push, but the growth is real.
- The site's data source stopped capturing most GitHub events in March 2026, so anything after that is wrong.
- **Code:** [bruno-garcia/code-review-trends on GitHub](https://github.com/bruno-garcia/code-review-trends)
- **Data:** [bruno-garcia/code-review-trends on Hugging Face](https://huggingface.co/datasets/bruno-garcia/code-review-trends). About 1 GB of Parquet: weekly counts per bot, 7.8 million pull requests, 30 million bot comments.

---

## Why I built it

In late 2025 I got involved in AI code review at Sentry, as part of [Seer](https://sentry.io/product/seer/). Internally, we tracked how developers reacted to our bot's comments, the sentiment of their replies, and, most importantly, a **fix rate**: how often the commits after one of our comments addressed the bug we raised.

In my spare time I wanted to build a general tracker anyone could use, built on public data. So I built Code Review Trends on top of [GH Archive](https://www.gharchive.org/), which records public GitHub events, plus direct calls to the GitHub API for details on each repo and pull request.

## What the data showed

{{< themed-img light="ai-share-light.png" dark="ai-share-dark.png" alt="AI's share of pull request reviews on GitHub, rising from 0.1% in January 2023 to 38% in February 2026" >}}

In early 2023, AI review on public GitHub barely existed. By early 2026, more than a third of all pull request reviews came from a bot. And that's only the bots I tracked, on public repos.

A few stories stand out. CodeRabbit and GitHub Copilot, for example:

{{< themed-img light="site-compare-light.png" dark="site-compare-dark.png" alt="Weekly reviews by CodeRabbit and GitHub Copilot, June 2023 to February 2026" >}}

CodeRabbit was first to market. It took 14 months to go from 100 reviews a week to 10,000. Copilot did the same in four months, and passed CodeRabbit less than five months after it started. The power of distribution is pretty clear here.

The site also showed which tools were used by which organizations, and the volume. In this example you can see `dotnet`, home to [NuGet Trends](https://nugettrends.com), the first trends site I built. Since it's part of Microsoft, no surprise GitHub Copilot has pretty much a monopoly.

{{< themed-img light="site-org-dotnet-light.png" dark="site-org-dotnet-dark.png" alt="The dotnet organization on Code Review Trends: 107 repos, 12.9K pull requests with AI review, almost all by GitHub Copilot" >}}

The site had a lot more than that. A few other pages, as of February 2026:

{{< themed-gallery >}}
site-products | Weekly review volume for all 28 products
site-orgs | Organizations using AI code review, by GitHub stars
site-repos | Repositories using AI code review, by GitHub stars
site-org | Microsoft's AI code review activity
{{< /themed-gallery >}}

## The data source fell apart

GH Archive builds its archive by polling GitHub's public events feed, and since mid-2025 that's been getting worse. About a third of events went missing from May 2025. There was a five-day outage in October 2025. From March 2026, most events were simply gone.

My guess is it has to do with GitHub's reliability issues lately, and all the extra traffic agents are pushing through it.

{{< themed-img light="data-collapse-light.png" dark="data-collapse-dark.png" alt="Weekly human pull request reviews captured by GH Archive, falling from around 600,000 a week to almost none by mid-2026" >}}

I noticed something was off back in July, but I wasn't sure what I was looking at:

[![My tweet from July 15, 2026: "Either codereviewtrends.com is broken or the novelty is really ending. Might be broken though", with the site's total AI review volume chart dropping sharply in 2026](code-review-trends-broken-tweet.jpg)](https://x.com/brungarc/status/2077525853580517703)

Meanwhile, my status page was all green:

{{< themed-img light="site-status-light.png" dark="site-status-dark.png" alt="The Code Review Trends status page showing 207 of 207 weeks imported, all green" >}}

Every job ran. The GitHub API calls were based on the data from GH Archive, so every week got imported, but most of the data inside those weeks wasn't there. The site kept showing products declining when it was really just missing data.

## What the numbers don't tell you

Not everything shows up. Some bots post a clean review as a CI check, which never appears as a review. And some things count as reviews that really aren't, like quota warnings or a bot reviewing again on every push.

Every number needs a caveat. The site had plenty of metrics per product: reviews, comments, reactions, repos, orgs. Most needed a footnote. More comments doesn't mean better reviews. Some bots post a walkthrough or an architecture summary on every pull request, which in my opinion is mostly noise. I preferred Seer's focus on finding bugs, but I'm biased. So to be fair, reading a huge AI-generated pull request line by line on GitHub is hard, and tools trying to make that easier make sense. I'm just not sure review summaries or rewritten PR descriptions are the answer. They feel like a band-aid until GitHub, or a competing product like Linear or Cursor, comes up with a better way to review code.

And incomplete data does more harm than good. A falling chart looks the same whether usage dropped or the data went missing. This is the site's comparison table. Lots of numbers, and the Growth column shows every big product shrinking, which was the missing data, not real usage:

{{< themed-img light="light-table-reviews.jpg" dark="dark-table-reviews.png" alt="The Code Review Trends detailed comparison table, with around 25 metrics per product and negative growth for most large products" >}}

Fix rate is the number that matters. If a review is meant to change the pull request, the real question is whether the author acted on it. That's the fix rate I mentioned earlier. It's also the hardest to get. No event says "this commit addressed that comment". You'd have to read the commits that follow each comment and have a model judge whether they fixed the issue. At this scale that's an ongoing inference bill, which is hard to justify on a hobby project. But the main reason was data quality: with the basic counts already inaccurate, it didn't make sense to build on top of them.

## Why shut it down

By the end of 2026, Sentry was moving away from AI code review on Seer, which was the main reason I was interested in this data. On top of that, the data had more and more holes, so keeping the site up meant showing numbers I no longer trusted. And most of the traffic was crawlers anyway, roughly a thousand times more than people.

Before turning it off, I made the code and data public, with every known gap documented in the [dataset card](https://huggingface.co/datasets/bruno-garcia/code-review-trends).

## What's next

I'm now focused on other parts of Seer, but a lot of what we learned working on AI code review carries over. At Sentry, the engineering team has mostly moved to [Warden](https://github.com/getsentry/warden), an open-source review tool built in-house.

If you want to dig in, the code's on [GitHub](https://github.com/bruno-garcia/code-review-trends) and the data's on [Hugging Face](https://huggingface.co/datasets/bruno-garcia/code-review-trends).
