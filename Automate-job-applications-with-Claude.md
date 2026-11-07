# Automate job applications with Claude

You can run AIHawk on a Claude model. Whether you should depends on what you want to pay per form, and this page gives the arithmetic. It also clears up one confusion first.

## Claude the model, not Claude Code

AIHawk does not run inside Claude Code, and does not need it. It is its own program, in your terminal, with its own browser. What it needs is a model behind an OpenAI-compatible chat API, and it gets that through OrcaRouter, which serves Anthropic's models among about 200 others. So "automate job applications with Claude" means: tell AIHawk to use a Claude model for the calls it makes. Nothing else changes.

## The three calls, and which one is worth Claude

AIHawk makes three kinds of model call, each with its own setting in `aihawk.yaml` (`e` in the program opens it):

| Setting | What the model does | Default |
|---|---|---|
| `quick_model` | Reads your CV once and writes the search plan. | `google/gemini-3.5-flash` |
| `judge_model` | Scores each of the 25 shortlisted postings against your CV, with the gaps. | `deepseek/deepseek-v4.1-flash` |
| `model` | Fills the application form, reading the page and its screenshots, step by step. | `deepseek/deepseek-v4.1-flash` |

The form is where the tokens go. A form is read and written many times over 3 to 27 minutes, and it is the only call measured in cents on real sites. The plan is one call per resume, so a dearer model there costs almost nothing. The fourth setting, `decision_model`, is a decision model with closed questions, not a chat model, and the repository says to leave it as it is.

To use Claude for the form, set `model` to one of the ids below. The ids were read from OrcaRouter's model list on 2026-11-06:

```yaml
model: anthropic/claude-sonnet-5.5
```

Restart `aihawk` after editing the file by hand.

## What it costs, per form

AIHawk's measured figure is 0.4 to 3.3 cents of model calls per form, on real sites, with the default DeepSeek model. OrcaRouter's published rates on 2026-11-06, in dollars per million tokens, input and output:

| Model | Input | Output | Against the default |
|---|---|---|---|
| `deepseek/deepseek-v4.1-flash` (default) | 0.15 | 0.60 | 1x |
| `anthropic/claude-haiku-4.5` | 1.00 | 5.00 | 7x to 8x |
| `anthropic/claude-sonnet-5.5` | 2.00 | 10.00 | 13x to 17x |
| `anthropic/claude-opus-5.5` | 4.00 | 20.00 | 27x to 33x |
| `anthropic/claude-fable-5.1` | 10.00 | 50.00 | 67x to 83x |

Scaling the measured range by price, a form would cost roughly 3 to 27 cents on Haiku, 5 to 55 cents on Sonnet, and 11 cents to over a dollar on Opus. These are the DeepSeek numbers multiplied by the price ratio, not measurements: a different model takes a different number of steps on the same form, and AIHawk has not been run through a course of forms on any Claude model. The measured course of 100 hard forms, from `docs/sites.md`, scored DeepSeek v4.1 flash 87, GLM 83 and Gemini 81; no Claude model was on it. Cache reads are cheaper on every model in the table, and a form that reads the same page several times will hit the cache, so the real ratio is likely below the one printed.

OrcaRouter's FAQ states that it adds no markup to the providers' rates. AIHawk's README links to OrcaRouter with a referral code, and the project receives a share of what is spent through that link; the code says so, and so does this page.

## Where Claude helps, and where it does not

A stronger model helps where the form asks something the CV does not answer in so many words: a question a company added, a menu with the wrong options, a field that wants a number. The default model fills every required field from what the CV says and implies, and writes "see the attached CV" where it has nothing, so what you buy with Claude is better judgement on those fields, not more fields filled.

It does not help with the things that actually stop forms on the sites measured so far. A captcha puzzle stops the form whatever the model; a sign-in page on a site with no plugin, such as iCIMS, stops it whatever the model (on Workday the plugin makes the account itself); a posting that closed stops it. [Sites and plugins](Sites-and-plugins) lists what stopped each site on real forms, and none of the reasons was the model.

Whatever model fills the form, it goes out in your name. [Limits](Limits) says what nobody checks, and the hub page, [Automated job application bot](Automated-job-application-bot), says how the whole thing fits together.

## Sources

- [OrcaRouter](https://www.orcarouter.ai/), homepage and FAQ, and its model list at `api.orcarouter.ai/v1/models`, read on 2026-11-06, for the model ids, the rates and the statement on markup.
- `docs/configuration.md`, `docs/sites.md`, `README.md` and `src/aihawk/config.py` of [feder-cr/Jobs_Applier_AI_Agent](https://github.com/feder-cr/Jobs_Applier_AI_Agent) at commit `0212a10`, read on 2026-11-06.
