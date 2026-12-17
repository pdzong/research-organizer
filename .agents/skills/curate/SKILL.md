---
name: curate
description: >-
  Propose and apply non-destructive clean-ups of exploration vault cards to
  keep the reading layer short and on topic. Judges each unit against core
  ideas and evidence strength, moving weak, off-topic, or disproved material to
  the card's shelf instead of deleting it. Use when the user asks to clean up,
  prune, tidy, or curate cards, when a card is over budget, or after a radar
  update.
---

# Curate

Apply this workflow to a card slug or `all` (with optional `--challenge` adversarial review), or apply decisions from a prior curation report.

Follow `exploration/curation-policy.md` (verdicts, budgets, approval tiers) and the evidence rules in `exploration/CLAUDE.md`. Curation never deletes content. Run Python scripts from `exploration/` (or pass full paths using `backend/venv/Scripts/python.exe` / `python`).

## Mode 1: propose (`curate <slug>` or `curate all`)

1. **Measure.** Run `exploration/curation/measure.py <slug>` (or with no slug for the summary, then the detailed report for each card over budget or with weak items). For `all`, skip cards that are within budget, have no weak items, and were curated since their last update, unless the user asked for them.
2. **Spine.** Read the card in `exploration/cards/`. If it has no `## Core ideas` section, draft three to six core ideas from L0, the seven questions, and the open questions, each with its evidence label. If it has one, check whether new material since the last curation changes it.
3. **Judge each unit** at reading depth (L0, L1, the seven questions, L2, and extra sections), plus the open questions:
   - relevance to the spine (`central`, `supporting`, `peripheral`, `elsewhere`);
   - grounding (`strong`, `adequate`, `weak`, `contradicted`).
   Check grounding with tools, not memory: `exploration/viewer/papers.json` for metadata, `alphaxiv` `get_paper_content` / `answer_pdf_queries` to verify claims against sources, and `asta` `get_citations` for replications or contradictions (or `search_web` / public APIs if MCPs are not connected). Keep tool work proportional: check every weak central unit and every proposed Supersede; sample the rest.
4. **Assign verdicts** with the table in `exploration/curation-policy.md`. Look across cards too: units that answer another card's question better (`Move`), and papers cited by several cards explained in full in more than one (`Condense` into one card, link from the others).
5. **Apply the automatic tier** from the policy (duplicates, formatting, missing L4 rows, `Demote` and `Fold` that keep every sentence). Do not apply anything else.
6. **Optional keeper review.** If `--challenge` was requested, invoke a subagent with only the proposed `Supersede` and `Archive` units, the card's core ideas, and open questions (without your reasons). Ask it to argue for keeping each unit. Mark items it makes a good case for as "contested".
7. **Write the report** `exploration/curation/<YYYY-MM-DD>-<slug or all>.md` with the sections listed in the policy. Number every proposal. Quote at most a line of each unit; locate it by section.
8. **Rebuild the reader** (`exploration/viewer/build.py`) if the automatic tier changed anything, and present to the user:
   - how far each card was over budget and what that is after automatic changes;
   - the proposed core ideas;
   - the proposals, one line each, grouped by verdict;
   - how to answer ("approve 1-6, reject 7").
   Stop and wait for the answer.

## Mode 2: apply (`curate apply <report> <decisions>`)

Also used when the user answers a proposal in the same session.

1. Apply the approved items exactly as proposed, or as the user modified them:
   - **Supersede:** add an H3 entry under `## Superseded` with the claim, what replaced it, and why it still matters, then remove the unit from the reading layer (leave a one-line pointer if a central question depended on it).
   - **Archive:** add an H3 entry under `## Archive` with the text as it was and where it came from, then remove the unit from the reading layer.
   - **Move:** add it to the target card, leave a one-line link behind, and log it in both cards.
   - **Close:** check the open question off with the answer and source.
   - Create the `## Superseded` or `## Archive` section, between `## Open questions` and `## Log`, if it does not exist yet.
2. Add a log line to each touched card: `- YYYY-MM-DD: curated (report curation/<file>): ...`, listing what moved where. Update `Last updated`.
3. Update `exploration/INDEX.md`: one-line summaries if L0 changed, and the open questions list.
4. Record the decisions at the end of the report (`approved`, `rejected`, `modified`).
5. Run `exploration/curation/measure.py <slug>` again and report the new numbers.
6. Rebuild the reader (`exploration/viewer/build.py`).
7. Commit the whole run as one commit (`vault: curate <slug>`), body listing the decisions and any sources checked, and push (only files under `exploration/`).
