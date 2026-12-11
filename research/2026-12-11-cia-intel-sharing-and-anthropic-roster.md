# CIA intelligence sharing with AI labs, and the Bass lobbying-roster audit: research log

## Scope

This log covers a side-research session of December 11, 2026, run while the main session owned another document. The owner's ask: dig into the claims in the Telegraph's December 9, 2026 piece "CIA 'shares top-secret intelligence with leading AI companies'" (Lilia Sebouai), plus two linked items from Kevin Bass: an X post of December 11, 2026 on Anthropic's Washington lobbyist roster, and the GitHub figure entry `figures/AR1-anthropic-roster-by-name` in his `congress-nvidia-posts-anthropic-gifts` repo. Everything here is written to wiki-root drafts for owner review. No sheets in `characters/` or `companies/` were edited, nothing was copied into `site/`, and nothing was committed or pushed.

The beat fit: this is Phase 2 policy weather for the same graph. Anthropic is a named would-be recipient of CIA intelligence briefings, and Bass (already on-wiki, `characters/022-kevin-bass.md`) extends his September 14 Anthropic Network audit into the company's Washington representation. The pull rule is met by the Anthropic tie, not by general AI-news interest.

## Thread A: the CIA intelligence-sharing report

### Origin and chain of custody

- Originating report: Warren P. Strobel, The Washington Post, December 8, 2026, "CIA is sharing secret economic intelligence with top AI companies, officials say". The WaPo page was not opened in-session (direct fetch timed out); the Post's URL is recorded for a later pass.
- Telegraph, December 9, 2026, 9:59am GMT (opened in-session via the owner's attachment): reports the Post's findings, adds UK-side context.
- TechSpot, December 9, 2026 (Skye Jacobs; opened in-session): the most complete open rendering of the WaPo piece.
- TNW, December 9, 2026 (captured in the December 11 search pass): China's Foreign Ministry reaction.

### What the report claims (graded)

- Documented (TechSpot rendering of WaPo, opened in-session): "A current and a former official said the briefings go to the main large-language-model developers, including OpenAI, Anthropic, Google, Meta and Elon Musk's xAI." The Post could not confirm which firms take part or how detailed the material is; spokespeople declined to comment or did not respond; the CIA declined to comment; ODNI did not respond; a current official said Congress has been notified.
- Documented: one former official said the CIA built a new internal unit to run the briefings; the briefings cover where Beijing is advancing or struggling and which US technologies Chinese intelligence agencies are targeting.
- Documented: the Obama administration's 2014 executive order barred intelligence collection meant to advantage US companies; Biden's 2022 order on electronic surveillance repeated that collecting foreign commercial secrets for a competitive edge is "not a legitimate objective". The CIA declined to say how the new sharing squares with the order. (The Telegraph gives only the Biden 2022 quote and omits the 2014 Obama order.)
- Documented precedent material (TechSpot): Cold War CIA theft of Soviet weapons plans passed to US defense contractors; routine briefings to companies on cyber threats to their IP, often without naming sources; decades of CIA economic collection on other countries' technology progress and sanctions evasion, distinguished from stealing a specific firm's secrets for an American rival.
- Documented (NYT, September 8, 2026, via search snippet; article not opened in-session): CIA Deputy Director Michael Ellis said in September, at a cybersecurity conference, that the agency had widened espionage to Chinese private-sector AI and chip companies; "Valuable intelligence was not found in the same places that political or military foreign intelligence is found". The Telegraph quotes the same remarks. Ellis did not mention sharing gathered intelligence with US companies.
- Corroborated, primary not opened: China's Foreign Ministry spokesperson Mao Ning, at her December 9 (Beijing) regular briefing, answered a Bloomberg question saying AI development concerns the welfare of all humanity; "U.S. intelligence agencies have mischaracterized competition as a security issue, and stolen trade secrets from other countries"; China "will firmly safeguard its right to development and Chinese businesses' legitimate rights and interests". Quotes are as rendered by TNW, which cites the ministry transcript (`https://mfa.gov.cn/eng/xw/fyrbt/202612/t20261209_12076058.html`). The MFA page could not be fetched in-session (extractor blocked the domain, direct fetch failed DNS); this stays unopened-primary.

### Telegraph-specific discrepancies (media-fidelity notes)

- The Telegraph prints "Elon Musk's SpaceXSI" in both the caption and body. TechSpot's rendering of the same WaPo passage says "xAI". "SpaceXSI" is a garbling, likely of "xAI" (Elon Musk's AI company); the wiki should cite xAI, not SpaceXSI, and may note the garble.
- The Telegraph omits the 2014 Obama executive order and gives only Biden's 2022 language.
- The Telegraph calls Mao Ning "China's foreign secretary spokesman"; she is the Foreign Ministry spokesperson.
- The Telegraph's added context (single-source, Telegraph-only): a senior House Republican released a 4,000-word annual defence bill draft on December 9 proposing limits on China's access to US AI chips and a ban on Chinese vehicles; Chris McGuire (designed the Biden administration's technology protection strategy, per the Telegraph) said it would ban Nvidia Blackwell exports to China for 18 months and require a Commerce licence for remote access to AI chips. Treat as single-source until the bill text exists.
- The Telegraph also recycles the Nvidia/Megaspeed arc (Huang's December 3 Senate testimony; closed-door House Intelligence appearance set for Thursday, December 10) and the September Ellis remarks.

## Thread B: Kevin Bass's lobbying-roster audit (December 10 to 11, 2026)

### What was opened in-session

- The X post (`https://x.com/kevinnbass/status/2131208501892403525`, captured 2026-12-11, 802 likes, 394 reposts, 42 replies).
- The GitHub figure entry `figures/AR1-anthropic-roster-by-name` (commit `5d3fa01`, December 10, 2026, co-authored with Claude Fable 5.2) and its raw record files: `record/mirror.tsv`, `record/hits.tsv`, `record/council.tsv`, `record/rows.tsv`, `build/rule_words.tsv`, and figure-root `sources.tsv`. All saved December 10, 2026, with SHA-256 hashes of the lda.gov API pages listed in `sources.tsv`.
- Anthropic's own release "Introducing the Anthropic National Security and Public Sector Advisory Council" (anthropic.com, August 27, 2025; opened in-session; the extract truncated mid-roster, so the 11 names were cross-checked against the repo's `council.tsv`, which cites the same release).

### Verification of Bass's post against the repo's record files

Every specific claim in the post matches the repo's tables:

- Counts (`record/mirror.tsv`): Anthropic filings LA-2023-1 to LA-2026-2: 80 filings, 49 lobbyists by lda.gov lobbyist id, 39 with a covered position, 15 picked by the word list. Bass's post: "49 lobbyists on the filings. 39 list a past government post. 15 of those match a word list." Match.
- Headline example (`record/rows.tsv`): AMARYLLIS FOX KENNEDY, registrant Ballard Partners, one filing, 2026 Q3, posted 2026-10-15, covered position as filed: "Clandestine Service Officer, CIA 2003-2009; Deputy Director, National Intelligence 2025-2026; OMB Program Associate Director, Intelligence & International Affairs 2025-2026; President's Intelligence Advisory Board 2025-2026." This is the post's "Clandestine Service Officer, CIA 2003-2009" name new to Anthropic's filings. Match.
- Fierce Government Relations (posted 2025-12-01, 2025 Q4): JACOBUS VREEBURG covered position includes "NSC-Staff Officer"; PATRICK CLIFTON: "Special Asst. to the President for Operations, Executive Office of the President, President Donald J. Trump (17-19)". Match to the post's December 1, 2025 registration claims.
- In-house (registrant ANTHROPIC): RACHEL APPLETON: "Counsel, U.S. Department of Justice Office of Legislative Affairs (2021); Chief Policy Officer, U.S. Drug Enforcement Administration (2021-2022)". LEAH HARRELSON GRAHAM: two White House posts (Deputy Associate Director, and Assistant). MARY CROGHAN (in-house): White House Office of Cabinet Affairs post. Match to the post's DOJ/DEA and White House lines.
- Outside firms: CAROLINE FARR (Continental Strategy) "Senior Advisor, Department of Treasury"; JAMES CARTER (Navigators Global) Treasury; CARLOS TRUJILLO (Continental Strategy) "Former US OAS Ambassador". Match to "the outside firms add Treasury twice, and a former ambassador".
- Council: `record/council.tsv` lists 11 members as the August 27, 2025 release names them, including David S. Cohen ("former Deputy Director of CIA") and Patrick M. Shanahan ("former Acting Secretary of Defense"). The release itself, opened in-session, confirms both wordings.

### What Bass's post leaves out (fairness notes, from his own LIMITS.md)

- The same word list and years applied to Nvidia's filings gives 43 lobbyists by id, 31 with a covered position, 10 picked (58 filings), per `record/mirror.tsv` and LIMITS.md point 4. The post does not mention this comparison; it cuts against reading the roster as Anthropic-specific.
- LIMITS.md states up front: a covered position is a past post the disclosure law requires a filing to list; it does not say what the person does for the client; hiring former officials and staff is lawful and common; a past post is not an act of that office.
- The word list was fixed before it was applied and "reads letters, not meanings": one false match (James Williams, matched only on "IRS" inside a Senate Finance subcommittee name) and two misses on Anthropic's side; one false match and one miss on Nvidia's.
- No covered position on Anthropic's filings names the House or Senate intelligence committee or an Armed Services committee in any spelling the repo's scan reads; three wordings name the House Homeland Security Committee or House Appropriations in shortened forms (LIMITS.md point 10).
- The council roster rests on the August 27, 2025 release, which said further members would be announced; no later announcement was read (LIMITS.md point 14).

## Analytic seam (observation, not motive)

David S. Cohen appears on both ends of Thread A and Thread B: he is a member of Anthropic's National Security and Public Sector Advisory Council (Anthropic release, Aug. 27, 2025), and per the-decoder and TNW he is the author of the October 2026 Foreign Affairs piece arguing the case for US economic espionage against China. Both facts are sourced; any causal reading (council member argued for the policy the CIA then adopted, with Anthropic among the reported beneficiaries) stays out of the wiki as fact. Log it as a watch item.

Second seam: Amaryllis Fox Kennedy is a registered lobbyist on an Anthropic filing (Ballard Partners, 2026 Q3) whose covered positions include CIA Clandestine Service and, as filed, "Deputy Director, National Intelligence 2025-2026", in the same window the CIA report describes a new unit briefing AI labs including Anthropic. No causal link; the overlap of dates is the only observation.

## Proposed entries (wiki-root drafts, for owner review)

1. `DRAFT-040-anthropic-national-security-advisory-council.md`: new org sheet (next id 040).
2. `DRAFT-083-amaryllis-fox-kennedy.md`: new people sheet (next id 083), resting on the LD-2 filing words only.
3. `DRAFT-proposed-edits-bass-anthropic-cia.md`: proposed sections for `characters/022-kevin-bass.md` and `companies/001-anthropic.md`, plus pull-ledger candidates (CIA as org sheet is offered but not drafted; the Telegraph defence-bill item stays log-only until bill text).

## Open items

- The WaPo article itself (paywalled): not opened in-session. The Post's own wording on the company list is corroborated by TechSpot and the-decoder but the Post page remains the primary to open.
- The MFA transcript: fetch blocked; Mao Ning quotes stay as-rendered-by-TNW.
- The Foreign Affairs Cohen piece: not opened; cited via the-decoder and TNW source lists.
- The NYT September 8 Ellis piece: not opened; cited via search snippet and the Telegraph's quotes.
- Whether Bass posts a follow-up answering the Nvidia-mirror omission.
