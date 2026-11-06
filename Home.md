# AIHawk

AIHawk finds the jobs that fit your CV and fills in the application forms of the ones you pick. You give it a resume; it lists the postings that fit best in your terminal. You select the ones you want, and it fills each form in a visible browser window. It asks before anything is sent. Needs Python 3.11 or newer.

Windows, in PowerShell:

```powershell
irm https://raw.githubusercontent.com/feder-cr/Jobs_Applier_AI_Agent/main/run.ps1 | iex
```

Linux:

```bash
curl -LsSf https://raw.githubusercontent.com/feder-cr/Jobs_Applier_AI_Agent/main/run.sh | sh
```

Everything else is on the screen, and `e` opens the settings.

The [README](https://github.com/feder-cr/Jobs_Applier_AI_Agent#readme) covers what to know before you send. These pages go a little further:

- [Automated job application bot](Automated-job-application-bot): what AIHawk does, what it does not do, and what has been measured.
- [How matching works](How-matching-works): how a posting is found and ranked, and how to edit the search plan.
- [Sites and plugins](Sites-and-plugins): which application forms AIHawk can fill, what happened on each site, and how a site is added.
- [Limits](Limits): what is not verified, and where a person has to step in.
- [How to automate job applications with Python](How-to-automate-job-applications-with-Python): what the program is made of, running it from source, and the three things to change.
- [Automate job applications with Claude](Automate-job-applications-with-Claude): running it on a Claude model, with the cost per form.
- [AI job application bot free, and what it costs](AI-job-application-bot-free-and-what-it-costs): what is free, what is model calls, and the measured cents per form.
- [How to mass apply for jobs, and why AIHawk makes you pick](How-to-mass-apply-for-jobs-and-why-AIHawk-makes-you-pick): how 10 million postings become 25, and why there is no "apply to all".

The earlier pages of this wiki, about Dots, moved to [feder-cr/invisible_dots](https://github.com/feder-cr/invisible_dots).
