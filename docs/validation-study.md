# Manual Feasibility Evidence

This is a non-normative record of observed manual use of DuraShare: field sessions at public events in 2026 and an earlier family pilot in 2024–2025. None of it is a controlled usability study. The whitepaper is authoritative for the protocol and for the author-recorded full-mnemonic timings.

## Summary

- In 2026, 30 people outside the project attempted a one-row manual exercise in workshop sessions at three events, and all 30 completed it: 24 shared and recovered a row, and 6 recovered a row.
- At the Bitfest 2026 challenge, three more people learned the recovery from a recorded video tutorial alone, without attending the workshop exercise, and completed it within 20 minutes.
- Andrew Poelstra finished the TABConf 8 challenge. He had not attended the TABConf 8 workshop. The author presented DuraShare to him, and he entered the challenge. His finish was not timed.
- Those four people are outside the workshop count. With the 30 workshop finishers, 34 people completed a one-row recovery. Two other people started the TABConf 8 challenge and stopped before finishing. That attempt is neither a success nor a failure. Whether they had also attended the workshop is not recorded, so they are not added as further finishers.
- The row checksum caught human mistakes twice: a live transcription error during the TABConf 8 workshop, and a Bitfest challenge entrant's own mistakes, which the entrant then fixed before handing in a correct sheet.
- At Casa21, four participants also audited a single share by hand with a Manual Authentication Tag (MAT).
- No recorded session covered a full mnemonic, except the author's own runs. No session was controlled, and no per-participant error rates exist.

## Terms used here

- **One-row exercise:** one row of a 3-of-5 backup, made of three BIP39 word indices plus their row checksum. Event materials call it a "toy model". The arithmetic is the real protocol arithmetic over `GF(2053)`; only the length is reduced. A 12-word mnemonic has 4 rows; a 24-word mnemonic has 8.
- **Sharing:** for each word, the participant evaluates its degree-2 sharing polynomial at x = 1 to 5 by hand, reduces mod 2053, computes the row checksum, and validates it on each of the five shares.
- **Recovery:** the participant combines three shares with precomputed Lagrange coefficients, reduces mod 2053 on a calculator, and verifies the recovered row checksum.
- **Completed:** the recovered row matched the original and its row checksum verified.

Participants worked with pen, printed templates, and a calculator. The TABConf 8 and Bitfest 2026 templates are published in [`Template_Manual_TABConf8/`](Template_Manual_TABConf8/) and [`Template_Manual_Bitfest2026/`](Template_Manual_Bitfest2026/).

## Field sessions (2026)

### Workshops

All workshops were facilitated by the author. Participants are the people who attempted the hands-on exercise. The 30 participants in the summary come from this table.

| Date | Event | Task | Participants | Completed | Session length |
|---|---|---|---|---|---|
| 2026-09-10 | Casa21 (Vinteum) | Sharing, single-share MAT audit, recovery | 4 | 4 | About 3 h, including an introduction to Shamir sharing and a protocol deep dive |
| 2026-10-13 | TABConf 8 | Sharing of one row into five shares, recovery from three shares | 20 | 20 | 90 min, including the introduction; the guided recovery took about 10 min |
| 2026-11-21 | Bitfest 2026 | Recovery from three shares, after a live demo of the HTML tool | 6 of 10 attendees | 6 | 40-min slot; the guided recovery took about 10 min |

At Bitfest, the other 4 attendees watched without attempting the exercise and are not counted.

### Challenges

Challenges were races on the one-row recovery, run separately from the workshops. They are not part of the workshop count.

| Date | Event | Conditions | Started | Result |
|---|---|---|---|---|
| 2026-10-15 | TABConf 8 | Informal, announced the same day; $100 prize for first place | 3 | 1 finished first (not timed). 2 stopped before finishing to discuss entropy generation and protocol design; they count as neither successes nor failures |
| 2026-11-21 | Bitfest 2026 | Announced in advance; prizes for the three fastest correct sheets; phone calculators allowed | 5 | All 5 completed within 20 min. Only the first three were timed: 11 min 38 s, 12 min 22 s, 15 min 10 s |

At Bitfest, first and second place had done the workshop exercise. The other three learned the method from the [video tutorial](https://youtu.be/kf_eMxOtugA) linked on the challenge page.

Andrew Poelstra won the TABConf 8 challenge. He had not attended the TABConf 8 workshop. The author presented DuraShare to him, and he entered the challenge. His finish was not timed. The other two people who started that challenge stopped before finishing. Whether they had attended the workshop is not recorded.

Bitfest times include copying the three displayed shares onto the recovery sheet. For comparison, the author's recorded checkpoint for recovering and validating one row is 4–5 minutes (whitepaper, Evaluation and Reproducibility). These times are not extrapolated to a full mnemonic here.

### Observations

- **TABConf 8 workshop:** participants detected a live transcription error through the row checksum. It was deliberately left in place to illustrate the check.
- **Casa21:** all four participants computed and verified a MAT for one share by hand, without recovering the row.
- **Bitfest 2026 challenge:** one entrant made mistakes during the recovery, caught them with the row checksum, and handed in a correct sheet. The mistakes themselves were not recorded.

### What these sessions show

- After a short introduction, people outside the project executed the core manual arithmetic correctly from printed templates: polynomial evaluation mod 2053 for sharing, Lagrange combination with precomputed coefficients, calculator mod reduction, and checksum verification.
- The row checksum flags human mistakes as they happen (two observed instances). In one of them, the participant used it to correct the work and reach the right answer.
- A manual MAT audit of one share can be done by hand (four participants).
- A recorded tutorial can be enough to learn the one-row recovery: three Bitfest challenge entrants learned only from the video and completed it within 20 minutes (n = 3).
- A direct presentation can be enough for someone who missed the workshop: Andrew Poelstra had not attended the TABConf 8 workshop, entered the challenge after the author presented DuraShare to him, and finished. The finish was not timed (n = 1).

### What they do not show

- Full-mnemonic performance. One row is a quarter of a 12-word recovery and an eighth of a 24-word recovery.
- Unassisted performance at scale. Every workshop was facilitated; only three people learned from the recorded tutorial alone.
- Performance of non-technical users. Participants were self-selected attendees of Bitcoin events.
- Error rates, retention over time, or performance under stress.
- Usability of the software-assisted ceremony.

No session recorded per-participant times, error counts, or backgrounds. The only individual times are those of the first three Bitfest challenge finishers.

## Earlier pilot: family trials (2024–2025)

Four family members of the author worked through manual recovery on an earlier version of the scheme, in two informal home sessions 13 months apart. They were aged 28 to 72: two shop owners (70 and 72), an engineer (36) who held Bitcoin only on an exchange, and a lawyer (28). None had self-custody experience.

The configuration differs from the current protocol:

- 4-of-16 threshold, using shares 1, 3, 5, and 10.
- Lagrange coefficients computed by hand from modular-inverse tables. Precomputed coefficients did not exist yet.
- No checksums. A known test word (index 1234, "olive") confirmed the procedure.
- Participants worked individually and compared results after each step. That cross-checking caught their arithmetic slips.

| | Trial 1 (September 2024) | Trial 2 (October 2025) |
|---|---|---|
| Materials | One process slide, blank paper | Color-coded worksheets with printed instructions: two pages for the Lagrange coefficients, one page per word |
| Guidance | Supervision needed between phases | No verbal instruction; brief help applying the coefficients to the first word |
| Lagrange coefficients | 60 min | 45 min |
| First word | 15 min | 15 min |
| Second word | 5–7 min | 5–7 min |
| Later words | 3–5 min each | 2–3 min each |
| Words recovered | 5 | Not stated in the original notes |

At the second trial, participants recalled none of the procedure. All timings were estimates.

### What the pilot changed in the design

- Lagrange coefficients depend only on the share indices and hold no secret, so standard schemes now use precomputed coefficient tables. This removes the 45–60 minute phase.
- Each phase gets its own worksheet, with instructions printed on the sheet.
- Intermediate checkpoints proved valuable. The row, column, and GIC checks now provide them.

### Limits

- n = 4, one family, author present, informal timing estimates.
- Participants recovered individual words, not a full mnemonic.
- Trial 2 combined better materials with a second exposure, so its faster times cannot be attributed to the materials alone.
- The pilot predates the current checksum architecture and precomputed coefficients, so it does not represent current workflow performance.

## Toward a controlled study

The whitepaper's falsifiability criterion F2 calls for a controlled study with at least 20 participants. A success rate below 50% for manual recovery would falsify the manual-feasibility claim. The sessions above are not controlled and do not test F2.

A study that can test F2 needs:

- a complete 12- or 24-word recovery;
- fixed printed materials and a fixed facilitator script, with every intervention logged;
- participants recruited beyond Bitcoin-event audiences, each with a self-rated background;
- for each participant: start and stop times, checksum failures, help requests, and whether the final mnemonic was correct;
- informed consent and anonymous participant IDs.

## Sources

- [`../README.md#public-record`](../README.md#public-record): dated event links.
- [`../whitepaper/WHITEPAPER.pdf`](../whitepaper/WHITEPAPER.pdf): Evaluation and Reproducibility (author-recorded timings) and Falsifiability Criteria (F2).
- [`Template_Manual_TABConf8/`](Template_Manual_TABConf8/) and [`Template_Manual_Bitfest2026/`](Template_Manual_Bitfest2026/): templates used in the sessions.
- [Bitfest 2026 challenge page](https://grifortis.com/pages/bitfest): challenge rules.
- [DuraShare Toy Recovery Tutorial](https://youtu.be/kf_eMxOtugA): the recorded one-row recovery tutorial used by three Bitfest challenge entrants.
