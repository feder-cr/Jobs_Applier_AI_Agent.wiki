# Limits

What AIHawk does not do, what nobody has checked, and where you have to step in.

## Not verified

- **How well the ranking fits you.** The title search and the two readings of the postings are heuristics. This wiki records no measurement of how often the shortlist holds the jobs a person would pick. The repository's tests use fake models; the browser test uses a scripted model against a local form (`tests/test_real_browser.py`).
- **Each site, as it is today.** A plugin is a prompt written against one site's form. Sites change their forms. This wiki records no run against the live sites, so whether a given plugin still fills its form is not verified here. A form that no longer matches its plugin can leave the model stuck or filling the wrong field; check the form before you say yes.
- **Field contents.** AIHawk does not compare each field with your CV in code. The model is told to write only what the CV and your answers say, and to ask you for anything else.
- **Whether a send went through.** After a send, the model reads the page and says whether it was submitted, rejected or unknown. "Unknown" is what it says when the page does not show either. What the page said after a send is kept in `applied.csv` and `data/proofs/`; `s` lists them.
- **The job database.** It merges public job sources, and each posting belongs to its employer; the sources and licences are in NOTICE. The daily refresh starts once its workflow is on main. Postings older than 60 days are left out by default.

## What the script cannot stop

- **A form can be sent.** The model is told not to send, and a click on a control that would send is refused. The model may also run a script in the page as a last resort, and that refusal does not check a script. A script could send a form without your yes. Only the selection and the Enter key are the yes.
- **Captchas.** A captcha ends the form as blocked. AIHawk does not get around it, so that form is left for you.
- **Accounts.** A login wall on a site where you have not signed in is blocked. Press `l`, sign in in the browser that opens, and then press Enter in the terminal when done; the browser profile is kept in your AIHawk folder. A site that needs an account you do not have cannot be applied to.
- **Questions only you can answer.** What the CV and your answers do not say comes back as a question. AIHawk puts it to you and remembers your answer.
- **Sites with no plugin.** AIHawk lists them with their link. Apply to those by hand.

## Postings with little to read

- **No description.** Some sources publish none. Such a posting is judged on its title and location alone, and the judge is told its requirements and seniority are "unclear". Its score says less than a score from a full posting.
- **The decision model fails.** A posting it cannot read is ranked by its title alone, and the log says so.
- **Titles that score low.** Each `m` reads the next 100 postings by title, so a posting whose title matches your plan poorly is read only after the better-titled ones.
