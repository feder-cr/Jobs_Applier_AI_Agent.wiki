# Sites and plugins

AIHawk fills an application only where it has a plugin for the site. These sites have one:

- Ashby
- BambooHR
- Breezy
- Greenhouse
- JazzHR
- Lever
- Paylocity
- Personio
- Recruitee
- SmartRecruiters
- Teamtailor
- Workable

Postings on any other site are listed for applying by hand, with their link.

## What a plugin is

A plugin is a Markdown file. Its front matter, between two `---` lines, says which sites it is for and, optionally, where the form is:

- `hosts`: the sites the plugin applies to, such as `greenhouse.io`.
- `apply_path`: a path added to the posting's link to reach its form, when the form is not on the posting's own page.

The body is a prompt. It is added to the instructions of the model that fills the form on that site, and it explains that site's form. A plugin explains; it does not decide what is sent. The rules that protect you stay in the code: the model is told not to send the form, clicks on what would send it are refused (a script the model may run as a last resort is not checked this way, see [Limits](Limits)), it writes only what your CV and answers say, and it does not get around a captcha or a login.

The bundled plugins are in `src/aihawk/plugins/` in the repository. A file in `plugins/` next to your `aihawk.yaml` (in `~/.aihawk/` by default) wins over a bundled one with the same name, and a new file there adds a site with no code.

## Mail

Two plugins, for Gmail and Outlook, apply to every form rather than to one site. They tell the model to use the mailbox only when a form, or the site it belongs to, asks for a code or a confirmation link that was sent by email, and to take that code or link only from a message sent by the site it is applying to and received in the last few minutes. It may not send, delete, archive, move or reply to anything else. A mailbox that shows a sign-in page stops the form; press `l`, sign in, and then press Enter in the terminal when done. The Gmail and Outlook plugins have not been tried on a real mailbox.

## Writing a plugin

The guide is [docs/plugins.md](https://github.com/feder-cr/Jobs_Applier_AI_Agent_AIHawk/blob/main/docs/plugins.md) in the repository. It is complete; it reaches main with the next merge.
