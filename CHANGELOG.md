---
version: 0.4.0
---

# Changelog

## 0.4.0 (2026-11-27)

- Plain words, for a reader with no background. The page opens on "Start here": the story in four sentences and a glossary of 18 terms (model, research assistant, PhD, trustworthy AI, incumbent and challenger, retraining, and more); each paper card adds an "In plain words" row and each question a plain line; jargon in the answers is said in plain words first. All eight videos are re-voiced: lessons 1–3 change too (they used to repeat the page word for word), each paper lesson opens on its idea in plain words and explains its hard terms where they first appear, and paper sentences readers kept stumbling on are reworded with their anchors kept.
- Checked two ways. Simulated no-background readers (one Sonnet agent per part, not blind, eight rounds) against a written pass bar: the original bar (no core term marked a blocker) was never met by all five parts in the same round, so it was amended after round 7 to count a blocker only when the reader's answer to its question is wrong; in the final round all five parts pass the amended bar, scoring 6, 5.5, 6, 6 and 6 of 6. Independent fact-checks of every plain-words line against the papers and of lessons 1–5 against the page and papers fixed 12 overclaims, including the Challenger's drop rule (a final switch-or-discard check, not an automatic drop), the faster retraining method (no guarantee), the frontier (a fitted curve), and HealthBench (mostly synthetic conversations, scored by an AI grader against doctors' checklists). Sixteen lines changed after the final reader round (the HealthBench fix, speech-check and subtitle-timing rewordings) and were not re-read by a cold reader.

## 0.3.0 (2026-11-27)

- "The papers, in depth": three more lessons, one per paper, made from each paper's own saved text and covering every numbered main-text section (`prep.py` fails if a section has no line anchored in it). Lesson 4 now names the form's timeline options, project types and answer types, and lesson 5 gives each step's proposed dates and walks "Still to decide"; lessons 1–3 are unchanged. Appendix sections, proofs and tables are not covered.

## 0.2.0 (2026-11-27)

- "Watch it first": a five-lesson course section under the hero (7.8 min of video in `videos/`), one lesson per page section, with captions in the picture, a synthetic voice and a full transcript. Made from the page's own text in `~/digalakis-course`; `publish.py` writes `videos/course.json`, which build.py reads.

## 0.1.0 (2026-11-26)

- First page: who he is, three papers to read (quotes cut from their sources), three questions, how he takes RAs (email, form questions, PhD route and Jan 8 deadline), a six-step plan and the open decisions.
