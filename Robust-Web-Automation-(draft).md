Problem statement:
LinkedIn is becoming more stringent on their website being automated by making their site more automation unfriendly.
towards that step - they started performing class obfuscating class names with some hash code / random strings


https://github.com/AIHawk-FOSS/Auto_Jobs_Applier_AI_Agent/pull/957


https://medium.com/geekculture/bypass-scraping-websites-that-has-css-class-names-change-frequently-d4877ecd6d8f shared by feder-cr


Note: Ask AI - share html element code, ask AI to what rely on for making it robust.

List of interactions -> way to take

get_jobs_form_page()-> 1. Find easy apply inside `<ul>`, find all ul, (which is wrapped with scrolable parent), 
What if there are many? -> 

alternate -> position: static, flex, flex direction


-------------

job_tile_to_job() -> we populate job object-based UI
must -> 
we need job link -> find visible `<a>`, extract title & link for that
we need title -> ""
we need company -> 
is Easy Apply -> search for "visible" string Easy Apply

other thigs:
location
we need 

