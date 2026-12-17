---
name: investigate
description: >-
  Create or update a concept card in the exploration vault for a research
  question or concept (AI, math, physics, biology). Use when the user asks to
  investigate, explain, understand, or map an idea, paper, or trend in the
  exploration vault.
---

# Investigate

Apply this workflow to the question, concept, paper URL, or existing card slug specified by the user.

Follow the method, depth levels, and evidence rules in `exploration/CLAUDE.md`. All paths below are relative to the repository root (`exploration/`).

1. **Find or create the card.** Look in `exploration/cards/` for an existing card on this topic. If none exists, copy `exploration/templates/concept-card.md` to `exploration/cards/<slug>.md` and phrase the title as a question. If the target is a paper, the card is about the question the paper answers, not the paper itself.
2. **Gather sources.** Use connected research MCP tools in the order given in `exploration/CLAUDE.md` (`alphaxiv`, then Semantic Scholar via `asta`, `huggingface`, `arxiv`). If an MCP server is not connected, fall back to `search_web` and public arXiv / Hugging Face / Semantic Scholar APIs. Aim for: the origin paper of the idea, the strongest recent result, any known boundary (theorem or consistent empirical limit), and one good explainer (blog or survey). Ask before running an Undermind deep search.
3. **Verify existing citations.** For every source in the card marked `Verified: no` or `(unverified)`, confirm title, authors, year, and arXiv ID with a tool, and verify that the paper actually supports the claim it is cited for. Fix or remove anything that does not check out, and report what you changed.
4. **Write the card.** Fill L0, L1 (with "Where the analogy breaks"), all seven questions, and L2. Label every boundary claim (`[proven]`, `[conditional]`, `[empirical]`, `[interpretation]`, or `[speculation]`). Fill L3 and L4 only if the user asked or a boundary depends on them; otherwise leave the planned outline.
5. **Open questions.** Add concrete questions a future paper or experiment could answer. These drive the `radar` skill.
6. **Links.** Link related cards using relative Markdown links (for example `[associative memory](associative-memory.md)`). Create stub cards (`Status: stub`) for important linked concepts that do not exist yet.
7. **Update index and viewer.** Update `exploration/INDEX.md` (card row and open questions) and the card's `Log` + `Last updated`. If a card was added, changed status, or gained/lost a stated link, check `exploration/diagrams/concept-map.json` and rebuild the local reader with `python exploration/viewer/build.py` (or `backend/venv/Scripts/python.exe exploration/viewer/build.py`).
8. **Report to the user** in a few sentences: the L0 headline, the single most important boundary or trade-off, what you verified or corrected, and which section is worth going deeper on.
9. **Commit and push** only files under `exploration/`, as described in `exploration/CLAUDE.md` (ask or confirm if the user prefers reviewing first).
