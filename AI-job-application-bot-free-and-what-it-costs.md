# AI job application bot free, and what it costs

AIHawk is free in the sense that matters for the code: MIT licence, no account with the project, no plan, nothing that runs on the project's servers. It is not free in the sense that the models are: every search and every form is a few model calls, and you pay the model's provider for them. This page puts the two together, with the numbers the repository has measured, so that "free" means something.

## What costs nothing

- **The program.** MIT licensed, on GitHub, installed and run on your own computer with one command. There is no hosted version and no subscription.
- **The job database.** About 10 million postings from 24 public sources, rebuilt every five hours by a workflow in the repository and published as a release. AIHawk downloads it and searches it locally. Which sources, and under which licences, is in `docs/data-sources.md`.
- **The search itself.** The title search runs in DuckDB on your machine, with no call to anyone.
- **The browser.** A Firefox that comes with the package.

## What costs money

Model calls, through OrcaRouter, with a key you create there. There are three kinds:

| Call | When | Measured cost |
|---|---|---|
| The search plan from your CV | Once per resume | Not measured separately; one short call. |
| The shortlist and the scores | Per search: a decision model reads 100 postings, a chat model scores 25 | Not measured separately. |
| The form | Per job you selected | **0.4 to 3.3 cents** per form, on real sites, 3 to 27 minutes each. |

The form figure is from `docs/sites.md` on 2026-11-06, with the default model, DeepSeek v4.1 flash, whose published rate on OrcaRouter that day was $0.15 per million input tokens and $0.60 per million output tokens.

So, at the measured range: twenty applications in a week cost between 8 cents and 66 cents in forms. A hundred in a month, which is more than the sites would let through (see below), stay under four dollars. If you change the form model to a dearer one, multiply; [Automate job applications with Claude](Automate-job-applications-with-Claude) does that arithmetic for the Claude models.

One disclosure. The README's link to OrcaRouter carries a referral code, and the project receives a share of what is spent through it. The rate you pay is the provider's published rate; OrcaRouter's FAQ says it adds no markup. You can create the key without the referral link and AIHawk works the same.

## What the cost does not buy

A sent application. The cents above are what it costs to fill a form, and a filled form is not a received one. On the sites measured so far, six have a confirmed send, three reach the send button without a confirmed send, three stop at a captcha most of the time, and two need an account. [Sites and plugins](Sites-and-plugins) has the table with the postings each site holds. A form that stops at a captcha puzzle has still spent its cents.

Nor does it buy a good application. The model fills every required field from your CV and what it implies, and writes "see the attached CV" where it has nothing. That is cheap, and it is also the reason AIHawk makes you select each job before it sends: [How to mass apply for jobs, and why AIHawk makes you pick](How-to-mass-apply-for-jobs-and-why-AIHawk-makes-you-pick) explains the trade.

## The free alternatives, and what they are

Other free job application bots on GitHub fall into two kinds. The first drives LinkedIn's "Easy Apply" with a browser script, and the earlier AIHawk, in 2024, was one of them; it was retired because that is against LinkedIn's terms and because Easy Apply is not where most companies take applications. The second generates resumes and cover letters and leaves the form to you. The present AIHawk is neither: it applies on the company's own form and sends nothing without your yes. The hub page, [Automated job application bot](Automated-job-application-bot), lists what it does and does not do.

## Sources

- `README.md`, `LICENSE`, `docs/sites.md`, `docs/data-sources.md`, `docs/configuration.md`, `CHANGELOG.md` and `src/aihawk/config.py` of [feder-cr/Jobs_Applier_AI_Agent](https://github.com/feder-cr/Jobs_Applier_AI_Agent) at commit `0212a10`, read on 2026-11-06.
- [OrcaRouter](https://www.orcarouter.ai/), homepage and FAQ, and its model list at `api.orcarouter.ai/v1/models`, read on 2026-11-06, for the DeepSeek rate and the statement on markup.
