# How to mass apply for jobs, and why AIHawk makes you pick

In October 2024 a reporter used the first AIHawk to apply to 2,843 jobs, and wrote it up. Business Insider, TechCrunch, The Verge and 404 Media covered it, and most of the coverage asked the same question: what happens to hiring when everyone can do that. The present AIHawk is built by the same author, and it will not do that. This page says how it narrows the field instead, and why "mass apply" was taken out on purpose.

## What AIHawk does with 10 million postings

The database holds about 10 million postings from 24 public sources, rebuilt every five hours. Applying to all of them is not the goal; finding the 25 worth your time is. The narrowing is in four steps, and each one is on your machine or one model call away:

1. **Your CV becomes a search plan.** Titles, skills and places, as a small graph that AIHawk writes and you can edit.
2. **The plan finds the titles.** A title search over the database, scored by how telling each word is.
3. **The best 100 are read.** A decision model answers six closed questions about each posting and your CV: does the role fit, is every requirement in the CV, does the posting ask for something the CV lacks, does the seniority match, is it near your places.
4. **The best 25 are scored.** A chat model reads each one and writes a score from 1 to 5, with the gaps and the reasons.

Then the list is on your screen, and nothing happens until you select jobs and press `a`. The details of each step are on [How matching works](How-matching-works). Graded blind on real postings, the ranking scores nDCG@10 of 0.683, which means that on average the top ten holds about 0.4 postings a person would call wrong.

## Why there is no "apply to all"

Three reasons, and none of them is squeamishness.

**The form goes in your name.** AIHawk fills every required field from what the CV says and implies. Where it has nothing, it writes "see the attached CV", picks the closest option in a menu, and ticks the boxes a form requires, the right-to-work statement included. That is what a form needs to go through, and it is also a set of statements made on your behalf. Sent to 25 jobs you looked at, it is an application. Sent to 2,843 you did not, it is a liability. [Limits](Limits) spells out what the program does not check.

**Forms are slow and they stop.** On real sites a form takes 3 to 27 minutes, and a captcha puzzle, a sign-in page or a closed posting ends it. Six sites have a confirmed send; others reach the send button without a confirmed send. [Sites and plugins](Sites-and-plugins) has the table. A bot that fires at a thousand postings mostly produces a thousand stopped forms.

**The answer to volume is ranking, not more volume.** A reporter who applies to 2,843 jobs gets replies from the ones that fit, which is the handful the ranking would have put on top. The decision model exists to find that handful before anything is sent. The rest of the postings stay in the list, scored low, and `m` reads the next hundred if you want more.

## How to apply to many, then

If what you want is a steady stream rather than one batch, this is the way that fits the tool:

- Run a search, read the top 25, select what fits, send. Each form keeps the page it ended on and a screenshot; `s` lists them.
- Press `m` for the next 100 titles when the top of the list is done.
- Run it again in a few days. The database is rebuilt every five hours, and postings older than 60 days are left out, so the list turns over.
- Fix the plan when the titles are wrong. An arc in `filters.plan` can demote a neighbouring trade that shares words with yours.

The cost is small: 0.4 to 3.3 cents of model calls per form, measured, which [AI job application bot free, and what it costs](AI-job-application-bot-free-and-what-it-costs) adds up. The time is the real limit, and it is the form's time, not yours. The hub page, [Automated job application bot](Automated-job-application-bot), has the full picture.

## Sources

- `README.md`, `docs/sites.md`, `docs/configuration.md` and `CHANGELOG.md` of [feder-cr/Jobs_Applier_AI_Agent](https://github.com/feder-cr/Jobs_Applier_AI_Agent) at commit `0212a10`, read on 2026-11-06.
- The 2024 coverage is linked from the README: [TechCrunch](https://techcrunch.com/2024/10/10/a-reporter-used-ai-to-apply-to-2843-jobs/), [404 Media](https://www.404media.co/i-applied-to-2-843-roles-the-rise-of-ai-powered-job-application-bots/), [Business Insider](https://www.businessinsider.com/aihawk-applies-jobs-for-you-linkedin-risks-inaccuracies-mistakes-2024-11), [The Verge](https://www.theverge.com/2024/10/10/24266898/ai-is-enabling-job-seekers-to-think-like-spammers). The figure of 2,843 is from their headlines; the articles were not re-read for this page.
