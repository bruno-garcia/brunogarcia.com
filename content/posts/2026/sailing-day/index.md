---
title: "sailing.day: scope creep by design"
description: "A site for sailing San Francisco Bay: wind, current and tides, places, races and a logbook. For now."
date: 2026-12-28T12:00:00-08:00
tags: ["Sailing", "AI", ".NET", "Side Projects"]
author: "Bruno Garcia"
showToc: false
draft: false
hidemeta: true
comments: false
type: posts
cover:
    image: "bay-today-light.webp"
    imageDark: "bay-today-dark.webp"
    relative: true
    hiddenInSingle: true
    alt: "The front page of sailing.day playing an evening forward: wind and current around the Golden Gate, with a red patch where the wind blows against the ebb"
---

This summer I moved to the San Francisco Bay Area. By October, after a lot of moving, unpacking and chores I was finally getting out on the water. After the second regatta I really missed a logbook, built for my wants and needs (it must have a map!).

I wanted to keep notes: which regatta, the boat, the skipper and the crew, and what I had learned. I was taking in so much new information that it was hard to keep it all in my head, and I wanted somewhere to organize it and go back to. And then there are the pictures. This place is beautiful, and after a few clear-sky days out on the Bay I had a lot of them. I was collecting a photo album per regatta, sharing with the crew by email. And that was detached from everything else about the race.

![The view from the foredeck of Hana during the race: the jib, the teak deck running to the bow, and the Golden Gate Bridge ahead](regatta-golden-gate.jpg)

*My first regatta: aboard Hana during the Jessica Cup, October 17, 2026.*

So I started building a personal logbook. The scope crept quickly. It's a hobby project and I was enjoying building with agents, so I let it. Hence 'by design'. Here's the result: [sailing.day](https://sailing.day).

## What it is today

sailing.day is a resource for sailing the San Francisco Bay. Everything but the logbook is public, no account needed.

### The Bay today

The front page shows the wind, the current and the tide on the Bay for today and the next two days. You can play the day forward and watch them change, and it tells you when the wind will blow against the current, which is when it can get uncomfortable, with short steep chop.

{{< themed-img light="bay-today-light.webp" dark="bay-today-dark.webp" alt="The front page of sailing.day playing an evening forward, from 16:00 to 22:00: the map zoomed in on the Golden Gate and the central Bay, with a red patch spreading in from the Gate while the wind blows against the ebb, then fading" >}}

### Places

The marinas, harbors, yacht clubs and anchorages around the Bay, on one map and each with a page of its own. I haven't used the anchorages yet and I'll definitely be using a real chartplotter when I do, but it's neat to explore the Bay this way.

{{< themed-img light="places-light.jpg" dark="places-dark.jpg" alt="The places page: a map of the Bay with a pin for each of 57 places, next to a list of them" >}}

Each place opens on an aerial photo. Zoom or drag it and it turns into a map with the wind and current for the area.

{{< themed-img light="place-light.webp" dark="place-dark.webp" alt="The page of the Corinthian Yacht Club in Tiburon, switching from an aerial photo of its harbor to a map with the wind and current moving across it" >}}

### Races

The races that come round every year, who runs each and where it starts, and the regattas coming up. Still a bit rough, but I'll keep improving it.

{{< themed-img light="races-light.jpg" dark="races-dark.jpg" alt="The races page: the races coming up, then the list of recurring races by name" >}}

### The logbook

Now the part that started it all: the logbook. While everything above is public, the logbook is private by default. You can share a sail with your crew, and eventually I'll build full public sharing. A sail has the basics: a date, a boat, the people aboard and their roles. It also has photos, pinned on the map where they were taken, and the track if you upload a GPX file. For now the logbook is by invitation: ask for one from the sign-in page.

{{< themed-img light="logbook-light.webp" dark="logbook-dark.webp" alt="A sail in the logbook: a race out of the Corinthian Yacht Club aboard Salty Hotel, with photos, the track on a map with a pin for each photo, and the boat's speed through the day" >}}

As you can tell from the number of maps on sailing.day, and from the [travel map](/travel/) on this site, I love maps!

Adding a sail is still pretty rough. Even though it's what I started on, it's the part I've worked on the least. There's a lot more I want to do with it.

I shipped the site last night. This morning I shared it in the sailing channel on the [Sentry](https://sentry.io) Slack, and this is what Neil, who got me onto my first regatta, had to say:

![My message in the sailing channel sharing sailing.day, and Neil's reply: "Dude this is dope. The map is amazing and super relevant, along with tides. And a logbook bammmm"](slack-neil.png)

> Dude this is dope. The map is amazing and super relevant, along with tides. And a logbook bammmm

Sounds like I'm on the right tack.

## How I ended up with scope creep

It all started with the basics, then photos, then the track. And once I had tracks I wanted to trim them: I often forget to stop the recording, so my walk to the pub after the race was always part of the sail.

Then I wanted the weather for that day. Then, for a race, the yacht club it started from, so I began collecting places. And if the race was part of a regatta, I wanted that information too. And sailing conditions turned into gathering wind and current, and the scope kept creeping.

Then I wanted to see wind against current. I've used [PredictWind](https://www.predictwind.com) for years and their visualization is beautiful. I wanted something like that, public, and just for the Bay, next to its places and races.

At some point the logbook was the smallest part of the site.

## The stack

I went with simple server-rendered pages, so most content is easy to index and light on the phone. That was before I added a bunch of maps and weather data. It also matters because reception is sometimes not great in marinas or on the water, and not everyone I sail with carries the latest phone. Some bring an older backup on the boat in case it goes overboard, which is a good idea. I just bought an iPhone Duo, and the thought of dropping it in the water makes me want to cry. So I kept my old iPhone, that's the one coming sailing with me, and I want the site to load quickly on it.

The rest is what I know: C# and ASP.NET Core, Postgres, and GCP, declared with Pulumi in C#, the same as [NuGet Trends](https://nugettrends.com). There's some TypeScript and two JavaScript libraries. No Node.js. Pretty simple stuff.

## Where the data comes from

The wind comes from NOAA's HRRR model, the current from NOAA's San Francisco Bay model, and the tides from NOAA's stations. Places come from OpenStreetMap, drawn with MapLibre on OpenFreeMap's tiles.

HRRR reaches 48 hours at best, so the wind runs out before the third day does. I'll be blending in other models to extend it. The keyword is forecast: it comes from models, not live sensors. And it's not for navigation.

## Building it with agents

[Last holiday season I built a lot of new things into NuGet Trends with a coding agent](/posts/2026/nuget-trends-framework-adoption/). I was in awe of Opus 4.5 and what it could do. A year later, the tools are noticeably faster and better.

The models are now good enough that I can brainstorm an idea and get back something close to ready to go. I built this on evenings and weekends, and not even every weekend: if I'm out sailing all day, nobody is driving the agents. Maybe one day I'll be a good enough sailor to dictate to my agents during a regatta.

Some things don't change, though. As the project grew, running all the checks got in the way of iterating quickly. There are over 2,000 tests now, many of them driving a real browser, and writing and running them takes time. So I went back to an older order of work:

1. **Design first.** I look at a design and iterate on it quickly, before any code.
2. **Then the implementation,** where I can click around. I dictate most of my feedback: I say what's wrong, the page refreshes with the new version, I click around again.
3. **Only then the tests,** and merging with the other branches, and resolving the conflicts, and all the rest.

Unrelated pieces are built in parallel, each on its own branch. I bring them together on one branch, check the result by eye, and land that on main once. That's where the full check runs, and when it passes, the push publishes the site.

There's no CI. Git hooks run everything, on my machine or in the cloud where an agent is working: a fast check on every commit, a bigger one on a push to a branch, the full one before main. The agents aren't allowed to skip a hook, weaken a test, or change the rules in the same commit as a feature, and a hook blocks the usual ways of trying.

## Where's the code?

Sorry, not public. At least not yet. I'm iterating quickly. I might open it up one day.

## What's next

I love building things for myself. I still use NuGet Trends, seven years after building it. And I [killed codereviewtrends.com](/posts/2026/code-review-trends/) as soon as it stopped being relevant to me. I'm excited to be working on a project related to a hobby this time around. I've been into sailing for a decade, so this one is here to stay. My goal is to use this as a logbook I can go back to for years, extract some statistics, see personal improvements over time and hopefully turn it into something that can be useful to many other people.

If you sail the Bay and have ideas, I'd like to hear them. My email is my first name at this domain.

![A red sunset over South Beach Harbor in San Francisco, with the masts of the marina and the ballpark behind](south-beach-sunset.jpg)

*Arriving back at South Beach Yacht Club aboard Envolée after the Seaweed Soup regatta at Golden Gate Yacht Club, December 5, 2026. The orange of Oracle Park is camouflaged by the incredible sky.*
