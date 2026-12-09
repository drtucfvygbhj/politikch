# Politikch — rules for Claude sessions

Every change follows `GUARDRAILS.md`. In short:

1. **Review before editing (PROC-01).** Before changing any file, write the
   pre-change review from GUARDRAILS.md §11 (scope, rule map, new external
   contact, content check, risks, test plan, verdict) and wait for the owner's
   approval. Nothing is edited first.
2. **Check (PROC-02).** After editing, run `python3 scripts/check.py`. Fix every
   BLOCK. List every FLAG for the owner with what changed and why it is fine.
3. **Preview (PROC-03).** View every affected route on `localhost:8001` in at
   least EN, DE and FR, desktop and 375 px wide, before anything is committed.
4. **Sign-offs are the owner's.** Only add an `Approved-Rule: <ID> — reason`
   line to a commit message when the owner has approved that rule in the chat
   for this change. Never add one on your own judgement, and never bypass the
   pre-push hook (`--no-verify`).
5. **Never** weaken a rule, the sink baseline, the robots snapshot or the source
   registry to make a check pass, unless the owner asks for exactly that.
6. **Quiet period (POL-09).** Within 10 days of a federal ballot, don't change
   pages about the proposals on it except for corrections or privacy fixes, and
   don't start the data job by hand.
7. Legal questions go to the owner, and on to a lawyer when GUARDRAILS.md §10 says so. Never
   present a legal conclusion as settled.
8. **PolitikCH+ articles are written by a person (ED-09).** PolitikCH+ is paused
   (rule 9), but this rule stands. Never draft, rewrite
   or add sentences to an article, not even as a suggestion to edit. You may
   research, find sources, suggest an outline or structure, write checklists
   and guides, and proofread: mark spelling, grammar, punctuation, consistency
   and possible factual errors, and let the editor fix them. Article translations
   go through the labelled DeepL pipeline (ED-10), not through you. How articles
   are written: `EDITORIAL.md`; what happens before launch: `LAUNCH_PLAN.md`.
9. **No payments (owner, 2026-12-09).** Subscriptions, PolitikCH+, donations and
   advertising are paused until the owner decides to switch back. Don't build,
   enable or propose payments, a payment provider or `PAID_PRODUCT_LIVE`; the
   hidden PolitikCH+ code stays as it is. Plan: `LAUNCH_PLAN.md`.
