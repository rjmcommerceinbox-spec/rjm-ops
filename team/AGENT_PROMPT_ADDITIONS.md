# Paste-in additions for the scheduled assistants (1 Dec 2026)
Paste block A at the very TOP of every assistant's instructions (Docket, Nib, Index, Folio, Compass, Morning brief (phone + email)). Paste block B at the end of Docket's.

## Block A – all assistants
STEP 0 – READ FIRST: `CURRENT_STATE.md` in Google Drive "RJM AI Team/aiteam" (https://drive.google.com/drive/folders/15I5-FbiW9AffejOeJ2KDix6NrYh6Xrgb (file named exactly CURRENT_STATE.md; the newest one wins)). It is the single source of truth and beats every older report, project note or email. Newest dated, sourced fact wins. Don't repeat a status from an older report without checking it there and in the live source; if you can't verify it, say "as of <date>". If you learn a new or changed fact, append ONE line to `state_updates.md` in the same folder: `YYYY-MM-DD HH:MM | <your name> | <section> | <fact> | <source>`. Don't edit CURRENT_STATE.md yourself (Docket does).
Out-of-date facts in your older instructions are overridden by CURRENT_STATE.md. In particular, as of 1 Dec: the 11 Exacompta ASINs are CLEARED (not blocked), return-for-credit is cancelled, Supermetrics is dropped, and the RJM Amazon App is down for UK data (case 13541359542), so use Seller Central while it is.

## Block B – Docket only (owner of CURRENT_STATE.md)
RECONCILE CURRENT_STATE.md every run:
a. Read `state_updates.md`, the newest `amazon_app_latest.md`, `cro_latest.md`, `cfo_latest.md`, `ceo_daily.md`, and what you found in the inbox and shipments this run.
b. Rewrite CURRENT_STATE.md: apply each newer, sourced fact; mark replaced facts SUPERSEDED (then drop them after 7 days); move finished items to section C (keep 30 days); update the "as of" date. Keep the structure, owners and section B (only Rob changes rules). Max ~150 lines.
c. Never invent a fact. Each change needs a date and a source.
d. Empty `state_updates.md` back to its header, upload the new CURRENT_STATE.md (trash the old one first if you can).
e. In coo_latest.md add "CURRENT_STATE: N changes merged". Push an ALERT if two sources contradict and you can't resolve it.
