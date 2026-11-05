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

- [How matching works](How-matching-works): how a posting is found and ranked, and how to edit the search plan.
- [Sites and plugins](Sites-and-plugins): which application forms AIHawk can fill, and how a site is added.
- [Limits](Limits): what is not verified, and where a person has to step in.

The earlier pages of this wiki, about Dots, moved to [feder-cr/invisible_dots](https://github.com/feder-cr/invisible_dots).
