# I staged a fire in a building that wasn't there, and the fire department built the building.

*A prequel. Before I was making agents keep secrets, I was trying to get an app to tell me when it was on fire. Three data platforms, one smoke alarm, and a coding agent with no concept of "that doesn't exist."*

In [Part I](https://www.linkedin.com/pulse/ai-evaluated-my-interview-so-i-built-same-agent-three-williams-gvq4c/) I built the same agent on three clouds, and by [Part III](https://www.linkedin.com/pulse/i-swore-id-never-build-fourth-agent-so-built-where-doesnt-williams-tf94c/) I was up to four. It turns out I had a habit before the agents. I just had it with observability.

### It started with one app and one rude question

I have an app. It's called GRIZL, a social meme game on X with an AI chat in it, and it runs on Cloud Run.

The question was simple: **when it breaks, how fast do I find out, and then what do I do?**

It had logs. Beautiful, structured logs, sitting in cloud logging, perfectly preserved, like a time capsule I intended to open only after a disaster. That isn't monitoring. That's archaeology with a billing account.

I didn't want another dashboard. A dashboard is a painting of a fire. You have to walk into the room and look at it. I wanted the failure to come find me, carrying paperwork: which service, which route, how far off normal, which deploy, and what to check first.

So I built `grizl-fabric-observability`. Logs flow into Microsoft Fabric, KQL looks for anomalies, an alert calls a webhook, the webhook opens a GitHub issue with the evidence in it, and if the problem is scoped and code-shaped, GitHub Copilot gets assigned to it.

My app now snitches on itself in full sentences.

### Then I got laid off, and it turned out everyone had this problem

I was laid off in June of 2025. Since then I've been doing independent consulting, mostly for AI startups.

And they kept showing up with the same situation. They had built something. People were using it. And they had little or no timely window into when it failed, or what to do when it did. The monitoring strategy was a user sending a screenshot. The incident response team was a founder, their phone, and a feeling.

These teams run lean. Often it's just the founders, or a handful of people who each have four jobs. Nobody is hiring a site reliability engineer to stare at graphs. "Put someone on call" means "text Dave," and Dave is also sales.

So the Fabric build became a template. Then it became three, because not everyone lives in Microsoft's house.

![Diagram: application logs flow into one of three templates, Microsoft Fabric, Databricks or Snowflake. Each detects anomalies, opens a GitHub issue with evidence, and can hand it to Copilot.](png/figure-1-three-templates.png)

*Figure 1. Same problem, three houses. Pick the one you already pay rent on.*

### Three templates, one smoke alarm

All three watch the same six things: error rate, route latency, repeated error signatures, the log pipeline going quiet, the log pipeline dropping messages, and whether your last deploy made things worse.

**[Fabric](https://github.com/Metafiziks/grizl-fabric-observability)**, for the Microsoft shop. KQL's `series_decompose_anomalies()` does the statistics, so I didn't have to pretend to. A Fabric Data Agent answers questions about the logs in plain English.

**[Databricks](https://github.com/Metafiziks/grizl-databricks-observability)**, for the lakehouse crowd. Anomaly detection is z-scores in plain SQL that a tired person can read at 2 AM. A scheduled workflow opens the issue itself, and Genie fetches evidence.

**[Snowflake](https://github.com/Metafiziks/grizl-snowflake-observability)**, for the warehouse people. Same SQL z-scores over Dynamic Tables, an optional Cortex ML model, and Cortex Search wired up to read your postmortems, assuming you have written one. Big assumption.

No model registry is required for the default path on any of them. No notebook called `final_final_v3`. A small team has to be able to read the thing that wakes them up.

### What broke, because of course it did

**Fabric's evidence agent didn't get the question.** The first smoke test opened an issue that said the Data Agent evidence was unavailable because "User question must be provided." My detective arrived at the crime scene and asked what crime. A later run got the question and failed to authenticate to the database instead. The fallback, a boring direct query, found the rows. Build the boring fallback.

**Genie stalled for time.** On Databricks, its answer opened by repeating my entire question back to me, word for word, like a job candidate who did not prepare. Then it wrote SQL.

**Databricks turned my Python into poetry.** A missing cell separator meant the functions rendered as Markdown. The job reported success, having detected nothing. The most dangerous monitoring system is a green one.

**Snowflake and a newline.** A webhook secret had an invisible line break on one end and not the other. Every alert got a 401. The fix was `.trim()`. I would like that evening back.

**Snowflake and the event pipe.** On my account, Snowpipe's auto-ingest was refused permission across clouds no matter which role I threw at it. So the template also ships a task that just checks for new files every minute. Unglamorous. Works.

### The fake fire

To test a smoke alarm you need smoke. So I made some. I sent the orchestrator a synthetic Snowflake signal claiming that a route called `/api/orders` was crawling.

The response was magnificent. The orchestrator opened an issue marked **critical** with an anomaly score of 30.36, and the policy check announced that it was "scoped, code-actionable, and mapped to a repository." Copilot was assigned.

There was one small detail. **`/api/orders` did not exist.** My app is a meme game. It has never taken an order in its life.

Copilot noticed this, and was not discouraged. Its pull request says, calmly, "The route did not exist — this PR creates it." Then it did: a new Order model, four database indexes, rate limiting, input validation, and, by its own count, 24 unit tests.

I staged a fire in a building that wasn't there, and the fire department built the building.

![Timeline of the test: synthetic slow traffic for a route that does not exist, an alert, a critical GitHub issue, and a draft Copilot pull request that creates the route. Nothing was merged.](png/figure-2-fake-fire.png)

*Figure 2. A real pull request for an imaginary problem.*

It did the same, less dramatically, with a fake database timeout on a route that does exist: draft pull requests hardening code against an outage that never happened.

To be fair to the robot, some of that code is sensible. That's what makes it dangerous. Nonsense is easy to reject. A tidy, tested, well-explained fix for a fictional emergency is how a meme game ends up with an order management system.

Nothing got merged. The pull requests are drafts, which is the single best design decision in this story, and I'd like to claim I made it, but that's how Copilot opens them.

My policy gate checked whether the incident was *scoped*. It never checked whether the thing was *real*. So the next rule on my list is dull and necessary: before anything gets handed to an agent, confirm the route exists, and label synthetic traffic as synthetic so it can't summon anybody.

![Scorecard of the three templates showing how each detects anomalies, gets evidence and raises the alert.](png/figure-3-scorecard.png)

*Figure 3. The cheat sheet.*

### If you're a team of three

You don't need an observability platform and a person to feed it. You need to know **that** it broke, **where**, **since when**, and **what to look at first**. Use whichever data platform you already have. Start with error rate and latency. Keep a human between the agent and `main`.

And test your alarm, with smoke that's clearly labelled as smoke.

### Honesty notes

- The end-to-end runs described here used synthetic data. They prove the path from signal to issue to draft pull request. They do not prove it has caught a real outage.
- These are templates, not a product. You bring your accounts, your secrets and your webhook receiver. The orchestrator that receives the alerts lives in my app's private backend; the repos document what it expects.
- Some pieces need setup in a portal by hand, especially on Fabric, and I didn't fake definitions to hide that.
- A z-score threshold of 1.5 is eager. Tune it, or enjoy your new relationship with notifications.
- Snowflake's postmortem search is in the template. The issue from my fake fire didn't include any postmortem, which is fair, since there was no mortem.

The templates are public: [Fabric](https://github.com/Metafiziks/grizl-fabric-observability), [Databricks](https://github.com/Metafiziks/grizl-databricks-observability) and [Snowflake](https://github.com/Metafiziks/grizl-snowflake-observability).

If you're running lean and finding out about outages from your users, you have the problem these were built for.

My app still doesn't take orders. It does, briefly, have a branch that would like to.
