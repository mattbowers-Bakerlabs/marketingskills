<!-- BML file: this whole file is a Baker Labs (BML) addition to the copywriting skill; it is not upstream content. -->
# Copywriting: pages meant to rank (BML)

How to write a new blog post or article, service page, location page, or resource, guide or FAQ page for Baker Labs (BML) work. SKILL.md is built for conversion pages: a hero, a proof stack, a CTA. A page meant to rank is built the other way round. It starts from the search it answers.

Paths are relative to this file. Read `../../../bml/search-quality.md` ("search-quality rules") before writing. For a client, read `../../../bml/context-rules.md` ("context rules") and [bml-copywriting.md](bml-copywriting.md) ("the client layer") first. Its scope gate, routing, claims, segment gates, CTA and output rules all apply here, and where it or the context rules conflict with this file, they win. If a file you are told to read cannot be read, stop and say so.

This file covers new copy and rebuilt pages, which this skill owns for BML clients. Restoring a rough draft and point edits go to **copy-editing** (client layer §1, Routing). The draft this produces goes next to copy-editing's review gate, then to internal review. Write so the gate has nothing to block.

## Step 1. Write the brief before the draft

Fill this in from the task, the user's request and the record. Show it at the top of the internal notes, then go straight on to the draft unless the brief gate below stops you.

```
BRIEF · [ABC] · <working title>
Page type: blog post | service page | location page | resource page
Page class: Living | Dated (<reason>)
Target search: "<the full sentence a customer would type or say>" (<from task | from record>)
Parts:
  1. <part> [core | must | nice] · fact: <the fact> (<row ID>, <row status>)
  2. <part> [core | must | nice] · fact: <the fact> (<row ID>, <row status>)
  3. ...
Belief: <F row ID and one line> | none on record
Proof: <G row ID, or citable A row, and one line> | none on record
Author or reviewer: <role and row, from B-12 or G-11> | none on record
Primary action: <call, booking or form, in the CTA language the client layer §5 gives>
Open questions: <row ID and question, or "none">
```

How to fill it:

- **Target search and parts** follow search-quality rules §4, including how to mark a part `core`, `must` or `nice`. Take the search from the task, or from rows A-2 or L-3. Do not run new keyword research for a copy task (client layer §1). If neither gives a search, say so under Open questions and build the brief on the page's stated purpose.
- **Facts** come from the rows in search-quality rules §8. Give each fact its row ID and status. Only a row at a status the context rules §2 allow may be stated as fact, and never one marked `⚠ UNVERIFIED`.
- **A fact the task states** but the record does not hold is not yet a fact. Treat the part as having no fact, mark it in the draft with the usual `[NEEDS PROOF: ...]` marker (client layer §1 and §2), and list it under Open questions with the row it belongs to.
- **Belief and proof** are the distinctiveness rule (client layer §2). If the record has none for this topic, write `none on record` and list the rows to fill. Never construct one.
- **For a location page, or a service page of a single-location client,** carry the name, address, phone and hours as the record gives them, so the profile pair can be checked (search-quality rules §5). A service-area business with no public address states its service area.

**The brief gate.** If a `core` part has no fact, stop and return the brief with the open question. Do not draft around the gap. If a `must` part has no fact, draft, and put `[NEEDS PROOF: <row ID>]` where the answer would go.

For BML's own content or a non-client project, the same brief applies without row IDs: say where each fact came from, and skip the context rules and the client layer. A figure the user has not supplied may come from a named, dated public source that you cite; never state one without a source.

## Step 2. Draft to the parts

- **Answer first.** The first paragraph under the main heading states the main answer to the target search in plain words. No scene-setting introduction.
- **One section per core and must part**, in the order a searcher would care about. Use the searcher's words in headings. For a service or location page, fit these sections into the structure in the client layer §6.
- **State each part's fact in text**, from a row whose status allows it. A condition the page leaves implied does not count as answered.
- **Say the one thing only this client can say.** Build a section on the belief and the proof point. Leave out the claims every competitor repeats (rows E-8 and L-6).
- **Claims follow search-quality rules §3** and the client layer §2. Nothing that needs a source goes in without one.
- **No filler.** Cut any sentence that would be equally true on a competitor's page and adds no fact.
- **One next step.** End with the primary action from the brief. A post is not a landing page: no stacked CTAs, urgency lines or risk-reversal block unless the record supports them and the segment gates allow them (client layer §3).
- **SKILL.md still applies** at line level: the three-question gate, No AI Tells, and the leave-it-alone test.

Length follows the parts. Stop when every core and must part is answered and the belief and proof are made. Do not write to a word count.

## Step 3. Write the title and description last

Follow search-quality rules §6.

- The title says what the page delivers, in the searcher's words.
- No "best", "top", "#1", "ultimate" or "guaranteed" unless a row supports it.
- No year unless the content is specific to that year and true.
- The meta description states the answer and the place or audience. It promises nothing the page does not contain.
- Offer two or three title options. Every option must pass these rules.

A new piece carries its published date only. Never add an "updated" label to a new piece.

## Step 4. Self-check before handing off

Score your own draft on the seven checks in search-quality rules §7 and include the table in the internal notes. This does not replace the review gate. It means the gate starts from a draft that already passes what the writer can control.

```
SELF-CHECK
| ID | Check | Result | Note |
|---|---|---|---|
| SQ-1 | Parts coverage | | |
| SQ-2 | Claims | | |
| SQ-3 | Title and description | | |
| SQ-4 | Dates and currency | | |
| SQ-5 | Who stands behind it | | |
| SQ-6 | Answer placement | | |
| SQ-7 | Originality | | |
```

Fix every Revise you can fix from the record. A Revise or Block you cannot fix stays visible: say what would clear it and which role it needs.

## Step 5. Output

Use the deliverable layout in the client layer §8: client-facing copy, then internal notes, then the context footer. For a page meant to rank:

1. **Client-facing copy:** the draft, title options and meta description. Omitted if the brief gate stopped you.
2. **Internal notes:** the brief, the self-check table, open proof requests and questions for the client, each with its row ID.
3. **The context footer** (client work).

Saving, the ClickUp task, approvals and publishing follow the client layer §8 unchanged. Suggest `internal review` as the next status, and name the **copy-editing** review gate as the step before it.
