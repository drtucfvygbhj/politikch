# Data sources — reuse & commercial-use compliance

PolitikCH is independent and, since 2026-12-09, takes no payments (the owner
paused PolitikCH+ and every paid product, `LAUNCH_PLAN.md`). The commercial-use
findings below are kept for if that changes. This file records, per source,
**how the data is retrieved** and **whether it may be reused commercially**, so
nothing has to be re-derived later. Verified 2026-09-18 against each source's own
terms.

**Conclusion: the current use case *and* commercial operation are permitted for
every source in use, with attribution.** The whole pipeline is therefore fully
automatic — there are no required manual data steps (one optional one remains:
native Italian brochures, below).

Two rules cover almost everything: **(1)** official Swiss authority texts (laws,
decisions, vote results, the Federal Council's voting explanations) are **not
copyrighted** (Art. 5 URG) and may be reused, including commercially; **(2)** open
government data on opendata.swiss carries one of: `terms_open` (reuse freely),
`terms_by` (reuse freely, **cite the source**), `terms_ask` (commercial use needs
the owner's permission) — plus CC BY (reuse incl. commercial, attribution).

## Per-source status

| Source | Data used | Retrieval | Licence / terms | Commercial |
|---|---|---|---|---|
| **parlament.ch** OData | session votes, tallies, **"what this vote is about"** | automatic | opendata.swiss `terms_by` | ✅ cite source |
| **Federal Council brochure** via **Swissvotes** | vote **for / against** arguments (DE/FR) | automatic (robots-permitted, `Crawl-delay 10` honoured) | Art. 5 URG (public domain) **+** Swissvotes **CC BY 4.0** | ✅ |
| **Swissvotes** dataset | party recommendations (Parolen), EN short titles | automatic (CSV) | **CC BY 4.0** | ✅ attribution |
| **BFS** election results | National Council / canton results | automatic | **CC BY 4.0** | ✅ attribution |
| **BFS** geo / municipality register | maps, counts | automatic | `terms_open` | ✅ |
| **LINDAS** (Chancellery) | pending / upcoming initiatives | automatic (SPARQL) | `terms_by` / CC BY | ✅ cite source |
| **EFK** register | party / campaign financing (organisations named; private individuals anonymised) | automatic | opendata.swiss `terms_open` (verified 2026-09-24) | ✅ |
| **VoteInfo** (BFS) | federal **vote results & titles** (real-time feed) | automatic | `terms_ask` — see note | ✅ *(via the two routes below)* |

Attribution is surfaced in-app for every source (see `NOTICE.md` and the
`rec.source` / `financing.source` / `canton.sources` i18n strings) — keep it.

## Machine translation (DeepL)

Texts with no official version in a site language are machine-translated by
**DeepL** at build time (`scripts/translate.py` → `data/mt.json`): into **English**
the session vote titles, session summaries and for/against arguments; into
**Italian** the for/against arguments (the brochure is fetched automatically only
in DE/FR; an official Italian brochure, when added, always takes precedence).
Both sides of a vote are translated together and stored only when both are
complete. Everything is labelled "machine translation" on the site with a link
to the official source. Commercial status:

- **Output ownership:** DeepL's terms grant the customer full, unrestricted
  rights to use the translations, including commercially — DeepL claims no
  copyright over them. ✅
- **Input data:** we send only **public official texts** (no personal or
  confidential data). The **free** API tier may use input to improve DeepL's
  models — immaterial here, because the inputs are already public. So there is
  no confidentiality reason to pay.
- **Cost — guaranteed zero.** We use the **DeepL API free tier** on an account
  with **no payment method**, so DeepL *cannot* bill us — when the free allowance
  is used the API simply refuses (HTTP 456) and stops. Note DeepL changed the
  free allowance: new "Developer" accounts get **1,000,000 characters one-time**
  (not monthly); legacy "API Free" (`:fx`) accounts get 500,000/month recurring.
  Either way `scripts/translate.py` reads the real remaining quota and stays
  under it. Our volume (~207k chars once, then ~150k/year: ~37k session texts,
  ~56k arguments into English and ~56k into Italian, at ~10 federal proposals a
  year) makes the one-time million last **about 5 years** (English-only would be
  ~8); when exhausted, texts fall back to the official language (no charge). Four safety layers (see the script header): the
  no-payment-method account (the real guarantee), refusing a billable (non-`:fx`)
  key, the `/v2/usage` cap minus a safety margin, and a per-run cap that only
  writes fully-translated items.
- **Labelling:** each machine translation carries a badge and links to the
  authoritative source, so it is never presented as official. ✅
- **Attribution:** DeepL's API terms require crediting DeepL to end users; the
  on-page MT disclaimer names "DeepL" and `NOTICE.md` records it.
- Romansh is **not** machine-translated (DeepL has no Romansh); RM keeps the
  official DE/FR/IT fallback. The only quality Romansh MT engine is Supertext —
  a possible future add if native RM is wanted.

## The one nuance: VoteInfo results (`terms_ask`) — still fine, two ways

The **real-time** voting-day feed we use (`echtzeitdaten-am-abstimmungstag-…`) is
`terms_ask`, i.e. its dataset terms ask permission for commercial use. That does
**not** make the use case impermissible, because the same official results are
available commercially two other ways:

1. **The results are Art. 5 URG facts.** Vote results (percentages, pass/fail,
   cantons) are official decisions and plain facts — not copyrightable — so
   displaying them commercially is permitted regardless of a dataset's terms.
2. **BFS also publishes the same results under `terms_by`** (commercial-OK with
   attribution): `eidgenossische-volksabstimmungen-detaillierte-ergebnisse` and
   `volksabstimmungen-ergebnisse-ebene-kanton-seit-1866`. Switching
   `fetch_initiatives.py`'s *results* source to one of these removes all doubt
   (trade-off: those are final results, not the real-time voting-day feed).

**Recommended before commercial launch (belt-and-suspenders, not blocking):**
send a one-line courtesy permission request for the real-time feed to the dataset
owner **poku@bfs.admin.ch**, *or* switch the results source to the `terms_by`
dataset above. Either fully settles it; until then the Art. 5 basis holds.

## Also worth a one-line confirmation
- **Swissvotes licence.** swissvotes.ch/page/dataset states **CC BY 4.0** for the
  dataset + codebook (an earlier project note said "CC BY-NC-SA" — that was
  wrong). Before commercial launch, confirm once with
  **info@anneepolitique.swiss** and keep the reply. If it ever turned out to be
  NC, only the party recommendations and EN short titles would be affected.

## Not a concern
- Everything is retrieved from official open-data APIs or robots-permitted,
  openly-licensed sources; **admin.ch (which blocks bots) is never scraped**.
- The Federal Council brochure is auto-fetched from Swissvotes (DE/FR); native
  Italian is the one *optional* manual add (Swissvotes has no IT) — see
  `data/brochures/README.md`. Skipping it just falls back to DE/FR.
- Re-confirm a dataset's `terms_*` code hasn't changed when BFS/LINDAS republish
  it (tiers can change); all current ones are open except VoteInfo (above).

---

# Personal data: processors, record of processing, DPIA

Added 2026-10-16 to close `GUARDRAILS.md` §10 Q5 and Q10. Research, not legal
advice. Lines marked **confirm** are for the owner to check in each provider's
own terms or dashboard once; record the date here when done.

## Processors (revFADP Art. 9 and 16, HOST-02)

| Provider | What it does for us | Personal data it sees | Agreement | Data location / transfer basis | Status |
|---|---|---|---|---|---|
| GitHub, Inc. (USA) | Hosts the site (GitHub Pages) and the repository | IP address, page requested, time, browser type, to deliver pages | GitHub Data Protection Agreement (part of its terms) | USA: Swiss–U.S. Data Privacy Framework if GitHub is certified, otherwise the agreement's standard contractual clauses | **confirm** certification on dataprivacyframework.gov |
| Cloudflare, Inc. (USA) | Runs the visit statistics (Worker + D1 database) | IP address briefly, to deliver the request; stores only the fields on the Privacy page (no IP, no city) | Data processing addendum in Cloudflare's terms | Database in the EU (`--jurisdiction eu`); company certified under the Swiss–U.S. Data Privacy Framework | **confirm** EU location in the dashboard (§13.4) |
| Hostpoint AG (Switzerland) | Domains, DNS, email for contact@ | Senders' email addresses and messages | Hostpoint's terms and data processing terms | Switzerland | **confirm** the data processing terms apply to the plan in use |
| DeepL SE (Germany) | Translates public official texts at build time | None: only public official texts are sent (OPS-09) | Not a processor of personal data | EU (adequate, DSV Annex 1) | ✅ |

The Report form sends nothing to a server: it opens a draft in the visitor's
own email app, addressed to contact@ (see Hostpoint).

## Record of processing (revFADP Art. 12)

Kept voluntarily: with fewer than 250 staff and no high-risk processing, a
record isn't required (DSV Art. 24), but it costs nothing and keeps the
Privacy page honest.

| Purpose | Whose data | Which data | Recipients | Kept for | Abroad |
|---|---|---|---|---|---|
| Delivering the site | Visitors | Technical request data (IP, page, time, browser) | GitHub | GitHub's own log retention | USA (see above) |
| Visit statistics | Visitors who haven't opted out (no GPC/DNT) | Page, time, referring host, country (canton for Swiss visitors), device/browser/OS from the user-agent header, site language, named actions, a daily one-way visitor code | Cloudflare | Detailed rows 7 days, then anonymous daily totals only | Company USA, database EU |
| Answering email and reports | People who write to contact@ | Email address, message, anything they include | Hostpoint | Until the matter is closed (owner to set a fixed period) | No |
| Political financing figures | Private donors | **None stored**: the fetcher drops names and places (PRIV-08) | — | — | — |

Controller: the operator named on the Privacy page (the Verein once founded,
`LAUNCH_PLAN.md` B7). Security: HTTPS only, no accounts, statistics dashboard
behind a password with lockout, no IP stored (§13.4).

## DPIA (revFADP Art. 22)

**Not required for the free site.** No sensitive data is processed on a server:
votes, profile and party alignment stay in the visitor's browser (PRIV-01,
PRIV-11), private donors are never stored (PRIV-08), and the statistics can't
recognise anyone from one day to the next. **Redo this assessment** before
`POLL_API`, accounts or subscriptions are turned on: a subscriber list of a
political publication may hint at political views (`LAUNCH_PLAN.md` D7).
