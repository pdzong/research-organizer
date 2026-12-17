---
name: conference
description: >-
  Build or update a filtered guide to one AI conference (NeurIPS, ICML, ICLR,
  CVPR, ACL...) in the exploration vault: official awards and orals, invited
  talks, community attention and reception, as at most 40 tagged items rather
  than a summary. Use when the user asks what came out of a conference, which
  papers or talks from it matter, or to add a conference to the dashboard.
---

# Conference

Apply this workflow to the conference and year specified by the user (for example "NeurIPS 2026").

Follow the evidence rules in `exploration/CLAUDE.md`. All paths below are relative to the repository root. The reader wants a **filter, not a summary**: select and tag, and let them read the items themselves.

1. **Find or create the file** `exploration/conferences/<name>-<year>.md` (lowercase, for example `neurips-2026.md`) from `exploration/templates/conference.md`.
2. **Gather official data** (conference site, its blog, OpenReview): dates and sites, submission and acceptance counts, all awards (best paper, runners-up, test of time, prizes), oral papers, and invited talks with their abstracts. Note whether talk recordings are public.
3. **Gather attention and reception:** alphaXiv lists and votes, Hugging Face upvotes, early citations (Semantic Scholar), GitHub stars, and 8 to 15 recaps or commentaries. Classify every source as independent, vendor, aggregator or social. Vendor posts never count toward `echo`. Record debates and criticism with both sides.
4. **Select at most 40 items.** Score each candidate: award or prize 5, oral 3, spotlight 2, attention 2, each independent echo 1 (up to 3), touches a vault card 1. Keep the highest scores; break ties toward topic diversity. Talks are listed separately and do not count toward the 40.
5. **Verify every item** with a tool (title, authors, arXiv id or official link). Quote the claim line verbatim from the abstract or talk description; never paraphrase it into a verdict. Mark anything you could not check `Verified: no`.
6. **Tag topics** from the fixed list in the template so counts stay comparable across conferences. Fill `Cards:` only when the item bears on a card's open question or a claim in its seven questions.
7. **Do not edit cards.** If an item answers an open question or contradicts a card, list it in the report to the user as a suggested update.
8. **Rebuild** the reader with `python exploration/viewer/build.py`, add the conference to the "Conferences" section of `exploration/INDEX.md`, and log the change in the file's `## Log`.
9. **Report briefly:** how many items, the signal mix, which items touch cards, and which sources were unreliable or contradicted each other. Do not summarize the conference unless asked.
10. **Commit and push** only files under `exploration/` (ask or confirm if the user prefers reviewing first).
