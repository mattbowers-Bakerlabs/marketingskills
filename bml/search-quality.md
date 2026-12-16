# BML Search Quality Rules

> **BML-owned file** (Baker Labs fork). Not part of upstream; upstream syncs never touch it.

Shared rules for a skill that writes, edits or audits a **page in scope**: a page meant to be found in search or cited by AI search.

- In scope: blog posts and articles, service pages, location pages, and resource, guide or FAQ pages.
- Out of scope: ads, emails, social posts, decks and internal documents.

Read this file before the skill's own instructions whenever the work is a page in scope. If this file cannot be read, stop and say so. Do not work from memory of it.

**Precedence.** Where these rules conflict with a skill's own defaults, examples or templates, these rules win. For BML client work, `context-rules.md` (same folder) decides what is true about the client and what may be said, and it wins over this file; so does the skill's own BML reference (`references/bml-<skill>.md`) on scope, modes, output and approvals. Where two rules conflict, the more cautious one applies.

**Basis and limits.** These rules are built on Google's Search Quality Rater Guidelines, version of 10 December 2026. Section numbers refer to that version. The rules, checks and thresholds here are BML's own, set to meet a search-quality bar; Google does not publish them. Rater scores do not rank pages. Google uses them to evaluate its ranking systems. Never promise a ranking, traffic or citation result from following this file.

**"The record"** means, for a BML client, the staged page 13 and the rows it cites, used at the status `context-rules.md` §2 allows. For BML's own marketing or a non-client project, it means the product marketing context file plus what the user supplied in the conversation, and `context-rules.md` does not apply.

**Facts stated in the task.** For a client, a fact the task or the user states but the record does not hold is not yet a fact (`context-rules.md` §4). In the draft it is a proof request like any other gap, with the usual `[NEEDS PROOF: ...]` marker. In the report, list it under "Task-stated facts" with the row it belongs to, so the account lead can file it under `context-rules.md` §8. "Task-stated" is a report label, never a second inline marker.

---

## 1. Dates

Guideline 9.4 rates pages with fake dates, which make old content look new, Low or Lowest. It also says updating a page often does not make it high quality, and never updating it does not make it low quality.

- Never change a published date.
- Recommend a new updated date, or a new year in a title, heading or URL, only when the content changed in substance.
- When a date should change, list what changed in the handoff so it can be recorded on the task.
- Never recommend a "Last updated" label or a current-year reference as a tactic, and never recommend changing dates on a schedule.
- Reviewing a Living page on a schedule is right (section 2). Changing its date on a schedule is not. The date moves only when the review changes the content.
- A new piece carries its published date only.
- Every statistic carries its source and year in the sentence or beside it.

| Counts as a substantive change | Does not count |
|---|---|
| A fact corrected, added or removed | Typo, grammar or formatting fixes |
| A section added, removed or rewritten with new information | Rewording that carries the same information |
| A recommendation or instruction changed | A different year in a title or heading |
| New data replacing old data | Re-saving the page, new images, new internal links |

## 2. Page class

Guideline 9.4 starts from the page's purpose. Class a page before recommending a refresh, a date or a rewrite.

| Class | What it is | Upkeep | Date handling |
|---|---|---|---|
| **Living** | Must be true today: services, locations, providers, pricing, policies, current how-to or health guidance | Review when a fact changes, and on the review cadence the retainer allows. A recurring review is proposed as a scheduled task, never run as an in-session loop | Updated date moves with each substantive change |
| **Dated** | True when published and meant to stay fixed: news, announcements, event recaps, dated articles | Correct factual errors only, with a correction note | Never re-dated |
| **Archive** | Kept as a record and no longer maintained | None | Recommend a visible note that the page is a record and is not maintained |

- A new piece is Living or Dated. Archive applies only to pages already published.
- Health, safety, legal or financial guidance a reader could act on is Living for as long as it is offered as guidance. If it will no longer be maintained, recommend removing it, redirecting it or marking it clearly as a record. Outdated guidance left looking current is the guideline's own example of a Low or Lowest page.
- An old page that is clearly marked as a record, and was good for its original purpose, can still rate High. Labelling a page, or leaving it alone, is a valid outcome of a refresh review.

## 3. Claims

Guideline 5.2.3 rates content Low when it misleads in mild ways, such as clearly exaggerated claims about a harmless product. Harm is not required. Guideline 5.6 rates overstated expertise or experience Low.

A **claim that needs a source** is any of these: a superlative; a quantified statement about the business, its customers, its results or its market; an outcome or guarantee; a comparison with competitors; a credential, licence or length of experience. The number of steps in a process, the items in a list and general knowledge are not claims in this sense.

- A claim that needs a source must trace to the record.
- With no source: cut it, write the closest claim the record does support, or mark it. Cut a claim the piece does not need, such as puffery or a stray superlative. Mark a claim the piece needs to make its point, or one the client is likely to be able to support. For BML client work the marker is `[NEEDS PROOF: <row ID>]`, or `[NEEDS PROOF: new — <what>]` when no row fits (`context-rules.md` §4). Otherwise use `[NEED: <what>]`.
- Do not add intensity, urgency, emotion or specifics that enlarge a claim beyond the record.
- Figures, customer counts, results and quotes in any skill's examples or templates are illustrations. Never copy one into a deliverable or use one to justify a recommendation.
- State credentials and experience exactly as the record gives them.
- A market statistic may cite a named, dated public source where the skill's BML reference allows it. It carries that source and year, and never implies the client's own results.
- When you cannot tell whether a clinical claim comes from the client's approved published copy, mark it as a proof request and flag it for provider review.

## 4. Query parts

Guideline 12.7.6 describes multi-part queries: one search that combines several related details, where the searcher wants one result that matches all of them. Needs Met ratings (13.3 to 13.6) then turn on coverage. All parts covered can reach Highly Meets. Missing the most important parts is Fails to Meet. How BML applies this to a page is BML's inference, not Google's instruction.

1. **Write the target search as a full sentence** a customer would type or say. A keyword is not enough.
2. **Split it into parts.** A part is one condition: the service or topic, the place, a time, a price or payment condition, who it is for, a qualifier such as licensed or same-day.
3. **Mark each part.**
   - `core`: without it the page does not answer the search at all. The service or topic is always core. So is the place when the search names one, and the one condition the brief names as the reason for the piece.
   - `must`: a condition that decides the searcher's choice.
   - `nice`: helpful detail.
4. **Attach a fact from the record to every core and must part.** A part with no fact is a question for the client. It is never a sentence to write.
5. **Check the page answers every core and must part in text.** BML's rule: a condition the page leaves implied, puts only in an image, or leaves to a widget counts as not answered.

Where the target search comes from, in this order: the brief or task; real searches on record (for a BML client, rows A-2 and L-3); the page's own title and main heading. If it had to be reconstructed from the page, mark it `reconstructed, confirm`, carry on, and ask the reviewer to confirm it.

## 5. Two-intent searches

Guideline 13.2.3 (Highly Meets+) covers searches with two strong intents under one meaning. Every example pairs a visit-in-person result with the official website. The Fully Meets standard for a visit asks for a map, address, phone, directions and hours.

For a location page, and for a service page of a single-location client, treat the Business Profile and the page as a pair and report the **profile pair** as `Match`, `Mismatch` or `Not checked`. For any other page it is `n/a`. Profile data means rows A-6 and A-11, plus Business Profile data supplied in the conversation or read through a connector the skill's BML reference allows (read only). A service-area business with no public address shows its service area in place of an address.

- `Match`: name, address, phone and hours on the page agree with the profile data you were given.
- `Mismatch`: they disagree. Name the fields. Where an `APPROVED` row decides the fact, the side that disagrees with the row is a fix-now finding for the account lead. Where no approved row decides it, which side is right is a question for the client.
- `Not checked`: you have no profile data. Never assume a match.
- For a multi-location client, compare each location's profile with its own location page. Never mix locations.

## 6. Titles and descriptions

Guideline 5.2 counts the title as main content and rates exaggerated or shocking titles Low. Guidelines 12.8 and 13.1 rate a result block and its landing page together when people are likely to click.

- Write or review the title and meta description last.
- Both describe what the page delivers. Neither promises something the page does not contain.
- No superlative, number or year in a title unless sections 1 and 3 allow it.

## 7. The seven checks

Any review of a page in scope reports these seven checks. Each result is `Pass`, `Revise`, `Block` or `Not checked` (with the reason). Exactly one applies: test Block first, then Revise, then Pass.

**Score the page as it stands when you hand it over.** In a review that also edits, a problem you fixed no longer counts against its check. A check scores Block only when clearing it needs something the reviewer has no authority to supply: a fact, a client decision, or a change to the piece's argument. When you are not editing (an audit, or a writer's self-check), a problem you found and left in place scores Revise unless its Block cell applies.

| ID | Check | Block | Revise | Pass | Basis |
|---|---|---|---|---|---|
| SQ-1 | Parts coverage | A `core` part has no fact in the record, so it cannot be answered; or no target search could be established or reconstructed | A `must` part has no fact in the record and stands as a proof request; or a `core` or `must` part is left out though the record holds the fact; or the target search is `reconstructed, confirm` | Every `core` and `must` part is answered in text. A missing `nice` part is a note, not a fault | 12.7.6, 13.3–13.6 |
| SQ-2 | Claims | The title or the main answer depends on a claim with no source, so cutting or marking it leaves the page without its point | One or more claims stand as proof requests; or unsupported claims remain stated | Every claim that needs a source traces to the record | 5.2.3, 5.6 |
| SQ-3 | Title and description | none | The title or description is missing, promises what the page does not deliver, or needs a fact that is a proof request | Both describe what the page delivers | 5.2, 12.8, 13.1 |
| SQ-4 | Dates and currency | The only change asked for or made is to a date or a year; or Living content is out of date and the record does not hold the current fact | A statistic lacks its source or year; or an out-of-date statement the record can correct is left in; or the class could not be decided from what you were given | The class is stated with its reason, dates follow section 1, and statistics carry source and year | 9.4, 18 |
| SQ-5 | Who stands behind it | none | No author or reviewer on record for a page type that calls for one; or a credential is stated differently from the record; or the page makes clinical outcome, efficacy or results claims, which need the client's provider to review them before client review (`context-rules.md` §7) | An author or reviewer role from the record stands behind the page where the page type calls for one, credentials match the record, and no clinical claim awaits provider review | 5.5, 5.6 |
| SQ-6 | Answer placement | none | The main answer is not in the first paragraph under the main heading | The first paragraph under the main heading states the main answer | 5.2.2 |
| SQ-7 | Originality | none | Every substantive statement would be equally true on a competitor's page (the swap test) | The page states at least one thing from the record that is specific to this business. A specific statement that is not from the record is an SQ-2 matter | 5.2.1 |

Notes:

- **Basis key:** 5.2.1 low effort and originality; 5.2.2 filler; 5.5 information about who is responsible for the page; 5.6 overstated creator claims; 18 up-to-date information.
- **SQ-3, SQ-5, SQ-6 and SQ-7** have no Block: an editor can fix them, or they wait on a person without stopping internal review.
- **SQ-5:** blog posts, articles and guidance pages call for an author or reviewer. Service and location pages do not need a byline.
- **SQ-7 for a BML client** is the distinctiveness rule in `context-rules.md` §6: at least one belief (F row) and one proof point (G row, or a citable A row). `Distinctiveness: FAIL` scores Revise here. Whether it also holds the piece back from the client follows the skill's own BML reference. Leave out the claims every competitor repeats (rows E-8 and L-6).

**Overall verdict**, in this order of precedence:

1. `Not ready`: any check is Block, a guardrail is `blocked`, or the review finds the piece needs a rebuild.
2. `Ready with notes`: no Block, and any check is Revise or Not checked, or the profile pair is `Mismatch` or `Not checked`.
3. `Ready`: all seven Pass, and the profile pair is `Match` or `n/a`.

**Guardrails in a review** (client work, `context-rules.md` §5 and §7): `pass` when nothing is violated; `fixed` when you removed a violation, listed with your changes; `blocked` when a violation cannot be removed without changing the piece's argument or purpose. Name the row, or write `segment rule` when the rule sits in §7. A clinical claim that is not from approved published copy is a segment-rule violation: cut or mark it.

**Evidence.** For every result that is not Pass, give the line in question, quoted in one line or less, and where it sits. Never quote a line that names a patient, customer or reviewer, or that carries a health or other personal detail: give its location instead. Name owners by role (writer, account lead, client, provider). The client's approver (J-1) and the reviewing provider may be named where the skill's BML reference says to name them.

## 8. Row map for BML client work

Use these question-bank rows when a check needs a fact. A row may be stated as fact only at the status `context-rules.md` §2 allows, and never when it is marked `⚠ UNVERIFIED`.

| Need | Rows |
|---|---|
| Real searches and local demand (targeting and planning only) | A-2, L-3 |
| Services, who each is for, how long it takes | D-1, D-2 |
| Service area | B-8, L-1 |
| Price, and whether it may be published | D-4 |
| Guarantees, warranties, financing | D-5, D-7 |
| Booking and lead handling | I-9, I-3 |
| Credentials, licences, years, awards | G-1 |
| Citable numbers and stories | G-2, G-3 |
| Reviews and testimonials, with permission | G-5, J-6 |
| Who can be bylined or quoted | B-12, G-11 |
| Voice, never-use words, required CTA language | Page 01 and the H rows (H-5 never-use words, H-8 whose voice), as carried in the staged file. If the staged file does not carry them, leave the writer's wording and note it |
| Claims that must never be made, regulatory rules | J-2, J-3 |
| Who approves content | J-1 |
| Business Profile and listing consistency | A-6, A-11 |
| Claims every competitor repeats (to avoid) | E-8, L-6 |

Hours and other fast-changing facts come from the staged file's "Volatile facts" block and carry "⚠ confirm before publishing".

## 9. Keeping this file current

This file is tied to one version of Google's guidelines. When Google publishes a new version, update this file first, then check each skill that points to it.

- Skills that point here: `copywriting`, `copy-editing`, `ai-seo`.
- Skills that touch pages in scope and do not yet point here: `seo-audit`, `content-strategy`, `programmatic-seo`, `site-architecture`.
