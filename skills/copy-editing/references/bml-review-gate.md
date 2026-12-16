> **BML-owned file** (Baker Labs fork): the review gate for copy-editing. Not part of upstream; upstream syncs never touch it.

# Copy Editing — BML review gate

The step between a finished draft and Baker Labs' internal review. The gate checks a page meant to rank against the seven search-quality checks, fixes what an editor may fix, and hands the BML reviewer a report: what passed, what is blocked, and what still needs a person. The reviewer should be able to read the report in two minutes and know whether to start, what to look at first, and what to send back.

Paths are relative to this file. Read, in this order:

1. `../../../bml/context-rules.md` ("context rules"), for a client
2. [bml-copy-editing.md](bml-copy-editing.md) ("the client layer"), for a client. Its scope gate, mode ownership, claims, segment gates, guardrails, output and footer rules all apply inside the gate
3. `../../../bml/search-quality.md` ("search-quality rules")

If a file you are told to read cannot be read, stop and say the gate did not run. Do not run a partial gate from memory.

## When it runs

Run the gate when all three are true:

1. The work is for a BML client, or the user says it is BML's own content. For any other non-client work, run it only when asked.
2. The piece is a page in scope under the search-quality rules: a blog post or article, a service page, a location page, or a resource, guide or FAQ page.
3. The draft is complete and headed to `internal review`, or the user asks for the gate ("run the review gate," "pre-review check," "is this ready for internal review").

Otherwise edit as usual under the client layer. A request to improve part of a draft is an edit, not the gate. A point edit stays a point edit.

**For BML's own content**, the context rules and the client layer do not apply. Skip the client steps and the context footer, and leave the client code out of the report. "The record" is the product marketing context plus what the user supplied.

## Step 1. Set up

1. For a client, do the client layer's §1: confirm the staged context names this client, and apply the scope gate (the `Blog content` line on page 00). Out of scope means stop.
2. Collect what you were given: the draft, the brief or task, the page type, and whether this is a new piece or a refresh of a published one. Use what the user supplied, the staged context, and for a client the router and the Monthly Context Brief (client layer §1). Do not browse Drive or search ClickUp for more.
3. Record four things for the report header:
   - **Page type.**
   - **Page class,** with the reason (search-quality rules §2).
   - **Target search,** as a full sentence, split into parts marked `core`, `must` or `nice`, taken from the sources in the order search-quality rules §4 gives. If you had to reconstruct it, mark it `reconstructed, confirm` and carry on.
   - **Source:** new copy from `copywriting`, an author's own draft, or a refresh of a published page.
   - **Mode.** The gate works in mode B: restore the draft, keeping its argument, vocabulary and emphasis.

**If the draft needs a rebuild, stop here.** A draft with no argument of its own to restore (generic company-speak, no point of view) is mode A, which `copywriting` owns (client layer §1a). Make no edits. Fill the report header, set `Rebuild: yes → copywriting` and the verdict to `Not ready`, and score only the checks you can read off the draft as it stands. A draft that has an argument but lacks specifics is not a rebuild: carry on, and it will score SQ-7 Revise.

## Step 2. Read the draft against the checks

Read the whole draft once without editing. For each of SQ-1 to SQ-7 (search-quality rules §7), and for a location page or a single-location service page the profile pair (§5), note what you find and where. For a client, also note any guardrail or segment-rule problem (client layer §5 and §7). These are working notes. You score after editing.

## Step 3. Edit within your authority

Run the Seven Sweeps and the AI-Tell Check. For a client, the client layer's §3 to §9 govern every sweep. Then make the fixes the gate may make.

| The gate may fix | Needs a person (role) |
|---|---|
| Clarity, grammar, AI tells, voice drift | A `core` or `must` part with no fact in the record (client, through the account lead) |
| Answer placement: move the main answer into the first paragraph under the main heading | A claim the record cannot support (client, through the account lead) |
| A title or description that does not match the page | A missing author or reviewer; provider review of clinical claims (account lead, provider) |
| An unsupported claim: cut it, replace it with the closest claim the record supports, or mark it as a proof request. Say which | A piece that fails the swap test (writer) |
| A `core` or `must` part the draft leaves out, when the record holds the fact: add one plain sentence stating it, and give the row ID in the report. One sentence is a revision, so an "edits only" qualifier allows it | A profile pair mismatch (account lead; the client where no approved row decides it) |
| A statistic whose source is in the record but whose year or source is not shown | Whether a published page's date should change (account lead) |
| | A part that would need a new section under an "edits only" qualifier: leave it out and score SQ-1 Revise (account lead, as a scope question) |

The gate never:

- adds a fact, number, quote, credential, price or hour that is not in the record. A fact the task states but the record does not hold is a proof request, and the report lists it under Task-stated facts
- adds a belief or a proof point the writer did not use
- changes a published or updated date, or a year in a title, on its own
- clears a problem by rewording an unsupported claim into a different unsupported claim
- changes the writer's argument or angle
- changes a task status, posts a comment, publishes or sends anything, or calls a write action on any connector

## Step 4. Score the draft you are handing over

Score SQ-1 to SQ-7 on the edited draft, using the Block, Revise and Pass definitions in search-quality rules §7. A problem you fixed is listed under Changes and no longer counts against its check. A claim you marked as a proof request scores Revise. A check scores Block only when clearing it needs a fact, a client decision or a change to the argument.

Then set the verdict by the precedence in §7: `Not ready`, `Ready with notes` or `Ready`. The profile pair and, for a client, the guardrails result count toward it exactly as §7 says.

## Step 5. Write the report

In your reply, put the report first, then the edited draft, then (for a client) the full context footer. Fill the footer's Needs proof, Guardrails and Distinctiveness lines from the report so the two agree. The report is an agency artifact in Baker house style; the edited draft stays in the client's voice. When the piece is saved, the report is a separate file beside the draft, so the client-facing file never opens with internal notes.

```
REVIEW GATE · [ABC] · <piece title> · <date run>
Verdict: Ready | Ready with notes | Not ready   (for internal review)
Page type: <type> · Class: <Living | Dated | Archive> (<reason>) · Source: <new copy | author draft | refresh>
Rebuild: <no | yes → copywriting>
Target search: "<full sentence>" (<from brief | from record | reconstructed, confirm>)
Parts: <part> [core] · <part> [must] · <part> [nice]

| ID | Check | Result | Evidence | Fix made, or who it needs |
|---|---|---|---|---|
| SQ-1 | Parts coverage | | | |
| SQ-2 | Claims | | | |
| SQ-3 | Title and description | | | |
| SQ-4 | Dates and currency | | | |
| SQ-5 | Who stands behind it | | | |
| SQ-6 | Answer placement | | | |
| SQ-7 | Originality | | | |

Profile pair: <Match | Mismatch: fields | Not checked: reason | n/a>
Guardrails: <pass | fixed: what | blocked: row ID or "segment rule">   (client work)
Distinctiveness: <belief ID + proof ID | FAIL: rows to fill>          (client work)
Client-ready: <yes | no, until: what must clear>                      (client work)
Date recommendation: <keep | change: what changed in substance>       (refresh only)

Blocks: <each Block, what clears it, and the role it needs, or "none">
Proof requests: <marker and what is missing, or "none">
Task-stated facts: <fact → row ID, or "none">                         (client work)
Questions for the client: <each, with its row ID, or "none">          (client work)
Changes: <claim, fact, title and date changes, one per line with its reason>
         <line edits grouped: "clarity: n · AI tells: n · filler: n">
For the reviewer: <what the gate could not judge>
```

Rules for the report:

- **Evidence** follows search-quality rules §7. Never quote a line that names a patient, customer or reviewer, or that carries a health or other personal detail; give its location. Name roles, except the approver (J-1) and the reviewing provider, whom the client layer says to name. The same holds for the drafted task comment.
- **Client-ready.** The verdict is about internal review only. `Client-ready` is `no` while anything the client layer or the context rules hold back is still open: a `[NEEDS PROOF]` or `[VERIFY WITH CLIENT]` marker, a `[COMPLIANCE REVIEW]` flag, copy built on a `DRAFT` row, a clinical claim awaiting provider review, or a profile pair Mismatch. `Distinctiveness: FAIL` also makes it `no` when the source is new copy or a refresh. For an author's own draft, Distinctiveness is reported and does not by itself hold the piece back (client layer §8).
- **Date recommendation.** Whether a published page's date changes is the account lead's call. The report only recommends, with the substantive changes listed.
- **Changes** lists every change to a claim, fact, title or date singly. Group line edits by kind with a count. Revert any change you cannot give a reason for.
- **For the reviewer** always names what a person still owns: whether the voice sounds like the client, facts that need local or clinical knowledge, the provider review for clinical claims, confirming a reconstructed target search, and the call on anything marked Revise.
- Keep the report to one screen. Detail belongs in the edited draft, not the report.

## Step 6. Hand off

Follow the client layer's §12 for where the piece is saved, how a task is drafted, and what is never published.

- Draft a one-paragraph task comment with the verdict, the Blocks and the proof requests, for a person to post. The gate does not post it.
- A person moves the task to `internal review`. A `Not ready` piece does not move: each Block goes to the role that can clear it (writer, account lead, or the client through the account lead).
- If the client later edits or rejects the piece, follow the client layer's §10. Do not edit rows or the staged file.

## Gate checklist

- [ ] Target search written as a full sentence, parts marked core, must or nice
- [ ] Draft read against SQ-1 to SQ-7 before editing
- [ ] Edits stayed within the gate's authority: no fact, belief, date or argument added or changed
- [ ] Every unsupported claim cut, replaced with a supported one, or marked as a proof request
- [ ] SQ-1 to SQ-7 scored on the edited draft, with evidence for anything that is not Pass
- [ ] No quoted evidence names a person or carries a personal detail
- [ ] Report written: verdict, Blocks, proof requests, changes, and what is left for the reviewer
- [ ] Context footer added and consistent with the report (client work)
