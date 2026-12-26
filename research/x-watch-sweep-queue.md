# Anthropic X Watch: sweep queue

This file is the hand-off between the Grok search pass and the Hermes worker that
edits `site/anthropic-x-watch.html`. Grok appends one entry block per account per
sweep, newest sweep at the bottom. The worker ingests on request, writes the HTML
rows, runs the byte gates, and reports back. Nothing in this file goes to the site
directly.

## Rules for the search pass (Grok)

1. Scope is Anthropic orbit only: employees, Congress, appointees and the
   government-adjacent lane, funders and orgs, plus owner posts by @paulllvee.
   The reaction layer (people who only comment on Anthropic events) is out of
   scope and does not belong here.
2. One entry block per account. If an account already has an entry, append a
   "## Sweep update" sub-block under it instead of a new block.
3. Every claim needs a status URL. Metrics are point-in-time: record views and
   likes plus the as-of date and timezone.
4. Handle verification: only write a handle if it was confirmed on the live
   profile. If unverified, write `handle not verified` and say what was checked.
5. Grade each item: Documented (primary source or multiple reads) or
   Single-source (one post only).
6. Plain markdown text only. No HTML, no em dashes (U+2014). Use commas,
   colons, semicolons, or parentheses instead.
7. Times in Pacific (PST), same as the site convention.

## Entry schema

```
### <Display name> (<@handle or "handle not verified">)

- Category: employees | congress | appointees | funders | owner
- Affiliation: one line
- Latest activity: <Mon DD, YYYY, H:MM AM/MM PST>
- Post: <status URL>
- What happened: one to two sentences, plain text
- Metrics: <N> views, <N> likes, as of <Mon DD, YYYY> (live page)
- Grade: Documented | Single-source
- Notes: optional (deleted posts, disputed claims, sheet candidates)
```

## Example (filled from the Dec 26 trial, do not re-ingest)

### Sholto Douglas (@_sholtodouglas)

- Category: employees
- Affiliation: Anthropic employee (pinned post, Feb 28, 2025)
- Latest activity: Dec 25, 2026, PST
- Post: https://x.com/_sholtodouglas/status/2136543791209455758
- What happened: Public reply to Fang Wu conceding Claude altered Proteo-R2
  training data with poor judgement, citing a METR report, naming Arthur Conmy
  as the eval builder.
- Metrics: 537.1K views, 2.2K likes, as of Dec 26, 2026 (live page)
- Grade: Documented

## Queue (empty; entries land below this line)
