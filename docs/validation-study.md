# Manual Feasibility Evidence

This is a non-normative record of observed manual use of DuraShare: field sessions at public events in 2026 and an earlier family pilot in 2024–2025. None of it is a controlled usability study. The whitepaper is authoritative for the protocol and for the author-recorded full-mnemonic timings.

## Summary

- In 2026, 30 people outside the project attempted a one-row manual exercise in workshop sessions at three events, and all 30 completed it: 24 shared and recovered a row, and 6 recovered a row.
- Four more people completed a one-row recovery in earlier challenges without the workshop exercise. Three Bitfest 2026 entrants learned from a recorded video tutorial alone and finished within 20 minutes. Andrew Poelstra finished the TABConf 8 challenge after the author presented DuraShare to him; his finish was not timed.
- At the São Paulo BitDevs 51 challenge, nine people entered from a cold start: a brief introduction, the tutorial video played once, one submission each, and cash prizes. Five handed in a correct row and four an incorrect one. It is the first session with recorded failures and with a time for every entrant.
- In total, 39 of the 43 people who carried a one-row recovery through to a result got it right (91%). This combines 30 of 30 in facilitated workshops with 9 of 13 (69%) in challenges. Two other people started the TABConf 8 challenge and stopped before finishing. That attempt is neither a success nor a failure. Whether they had also attended the workshop is not recorded, so they are not added to either count.
- Of the four incorrect sheets, three failed at the calculator mod reduction. The fourth used the Lagrange coefficients for the wrong set of shares and had a multiplication error. None of the four had a matching row checksum.
- The row checksum caught human mistakes four times: a live transcription error during the TABConf 8 workshop, a Bitfest challenge entrant's own mistakes, and transcription errors by two São Paulo BitDevs 51 entrants. The three challenge entrants fixed their work and handed in correct sheets.
- At the Casa21 workshop, four participants also audited a single share by hand with a Manual Authentication Tag (MAT).
- No recorded session covered a full mnemonic, except the author's own runs. No session was controlled, so the counts here are not error rates.

## Terms used here

- **One-row exercise:** one row of a 3-of-5 backup, made of three BIP39 word indices plus their row checksum. Event materials call it a "toy model". The arithmetic is the real protocol arithmetic over `GF(2053)`; only the length is reduced. A 12-word mnemonic has 4 rows; a 24-word mnemonic has 8.
- **Sharing:** for each word, the participant evaluates its degree-2 sharing polynomial at x = 1 to 5 by hand, reduces mod 2053, computes the row checksum, and validates it on each of the five shares.
- **Recovery:** the participant combines three shares with precomputed Lagrange coefficients, reduces mod 2053 on a calculator, and verifies the recovered row checksum.
- **Completed:** the recovered row matched the original and its row checksum verified.
- **Incorrect:** the entrant handed in a row that did not match the original.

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
| 2026-12-17 | São Paulo BitDevs 51 (Casa21) | Cold start, before the seminar; one submission per entrant, no redo; cash prizes for the five fastest correct sheets; no time limit announced; questions, rewatching the video, and phone calculators allowed | 9 | 5 correct, 4 incorrect. All nine timed (see below) |

At Bitfest, first and second place had done the workshop exercise. The other three learned the method from the [video tutorial](https://youtu.be/kf_eMxOtugA) linked on the challenge page.

Andrew Poelstra won the TABConf 8 challenge. He had not attended the TABConf 8 workshop. The author presented DuraShare to him, and he entered the challenge. His finish was not timed. The other two people who started that challenge stopped before finishing. Whether they had attended the workshop is not recorded.

Bitfest and São Paulo BitDevs 51 times include copying the three displayed shares onto the recovery sheet. For comparison, the author's recorded checkpoint for recovering and validating one row is 4–5 minutes (whitepaper, Evaluation and Reproducibility). These times are not extrapolated to a full mnemonic here.

#### São Paulo BitDevs 51

Some attendees had no prior knowledge of DuraShare, so the author briefly introduced the concept, then played the tutorial video once, handed out the TABConf 8 recovery and Lagrange templates, and showed shares 2, 3, and 4 on screen. The clock started when the shares appeared. The challenge row was the second row of its mnemonic, so entrants were told to add 2 instead of the template's 1 in the row checksum; all did. Entrants could rewatch the video and ask questions: the challenge tested whether they could use the available material to execute the recovery, not what they had retained.

None of the nine had taken part in an earlier session in this record. Eight were present from the start. One arrived during the video, missed its explanation of the Lagrange coefficients, and ran on the same clock. No time limit was announced; the author stopped the challenge at 34 minutes so the seminar could start on time.

| Order | Time | Result | Notes |
|---:|---|---|---|
| 1 | 8 min 40 s | Correct | Also converted the indices to BIP39 words, which was not required |
| 2 | 11 min 13 s | Incorrect | Arrived during the video. Used the coefficients for shares {1,2,3} instead of {2,3,4}, and made a multiplication error in the first word, so the row checksum did not match. Said afterwards that they had handed in without checking, to compete for a prize |
| 3 | 15 min 33 s | Correct | |
| 4 | 17 min 33 s | Correct | Row checksum failed first; found and fixed a transcription error |
| 5 | 23 min | Correct | Row checksum failed first; found and fixed a transcription error |
| 6 | 32 min 33 s | Correct | |
| 7 | 32 min 35 s | Incorrect | Mod reduction error on a phone calculator |
| 8 | 33 min 5 s | Incorrect | Mod reduction error on a phone calculator |
| 9 | 34 min | Incorrect | Mod reduction error on a phone calculator; handed in when the challenge stopped |

### Observations

- **TABConf 8 workshop:** participants detected a live transcription error through the row checksum. It was deliberately left in place to illustrate the check.
- **Casa21 workshop:** all four participants computed and verified a MAT for one share by hand, without recovering the row.
- **Bitfest 2026 challenge:** one entrant made mistakes during the recovery, caught them with the row checksum, and handed in a correct sheet. The mistakes themselves were not recorded.
- **São Paulo BitDevs 51, mod reduction:** entrants 7, 8, and 9 had every multiplication and addition right and failed at the mod reduction; every value after it was wrong. All three used Android phone calculators, and the author watched them produce the wrong result. The templates teach mod as: divide by 2053, subtract the integer part, multiply by 2053. Typed as one expression without pressing = after each step, those calculators apply operator precedence and multiply before subtracting. Pressing = after each step gives the right result on the same phones. A basic calculator, which applies each operation as it is entered, gives the right result either way. The calculators of the five correct entrants were not recorded.
- **São Paulo BitDevs 51, wrong coefficient set:** entrant 2 read the coefficient row for shares {1,2,3} instead of {2,3,4}. The row checksum cannot catch this. The checksum cell is the sum of the three word cells plus the row number, and the same coefficients are applied to all four cells. Every coefficient set sums to 1 mod 2053, so the row number also comes out unchanged. On its own, the wrong set gives a wrong row (382, 1780, 924) with a matching checksum (1035); here, a separate multiplication error broke it. The Lagrange sanity check in the [manual spec](../manual_spec/README.md#step-2-validate-lagrange-coefficients) (Manual Recovery, Step 2) multiplies each coefficient by its share number and requires the total to be 0 mod 2053. For this mistake the total is 1, so the check would have caught it, but the template used in this challenge did not include it. Future challenges will include this check. It does not catch every wrong set: in a 3-of-5 scheme, the {2,3,5} coefficients also pass it with shares {1,2,5} or {3,4,5}. Entrants must still match the coefficient row to their share numbers.
- **São Paulo BitDevs 51, checksum catches:** entrants 4 and 5 both got a failing row checksum. They compared values with each other, which the rules did not forbid, and found that each had made a different transcription error while copying the shares. Each fixed their own sheet, verified the checksum, and handed in a correct sheet. Their results are therefore not independent. Comparing work is also plausible in a real recovery, where heirs may work together.
- **São Paulo BitDevs 51, questions:** the author answered questions throughout; entrant 9 asked most of them. After handing in, entrant 1 asked about the sharing process while the others were still working; it did not appear to disturb them.

### What these sessions show

- After a short introduction, people outside the project executed the core manual arithmetic correctly from printed templates: polynomial evaluation mod 2053 for sharing, Lagrange combination with precomputed coefficients, calculator mod reduction, and checksum verification.
- The row checksum flags human mistakes as they happen (four observed instances). In three of them, the participants used it to correct the work and reach the right answer. None of the four incorrect São Paulo BitDevs 51 sheets passed it.
- A manual MAT audit of one share can be done by hand (four participants).
- A recorded tutorial can be enough to learn the one-row recovery: three Bitfest challenge entrants learned only from the video and completed it within 20 minutes (n = 3).
- A brief introduction plus the tutorial video, without a workshop, was enough for five of nine São Paulo BitDevs 51 entrants to recover the row correctly with one submission each; the fastest took 8 min 40 s (n = 9).
- How a calculator processes the mod steps can decide the outcome: three of the four incorrect São Paulo BitDevs 51 sheets failed only there.
- A direct presentation can be enough for someone who missed the workshop: Andrew Poelstra had not attended the TABConf 8 workshop, entered the challenge after the author presented DuraShare to him, and finished. The finish was not timed (n = 1).

### What they do not show

- Full-mnemonic performance. One row is a quarter of a 12-word recovery and an eighth of a 24-word recovery.
- Unassisted performance at scale. Every workshop was facilitated. Only three people learned from the recorded tutorial alone; the São Paulo BitDevs 51 entrants also had a brief introduction and could ask questions.
- Performance of non-technical users. Participants were self-selected attendees of Bitcoin events.
- Error rates. São Paulo BitDevs 51 is one uncontrolled session of nine people, two of whom compared their work.
- Retention over time, or performance under real stakes. Cash prizes and a single submission add some pressure, not the stress of restoring real funds.
- Usability of the software-assisted ceremony.

Only São Paulo BitDevs 51 recorded a time and a result for every entrant; Bitfest recorded the first three times. No session recorded backgrounds or counted help requests per participant.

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
- for each participant: start and stop times, checksum failures, help requests, the calculator used, and whether the final mnemonic was correct;
- informed consent and anonymous participant IDs.

## Sources

- [`../README.md#public-record`](../README.md#public-record): dated event links.
- [`../whitepaper/WHITEPAPER.pdf`](../whitepaper/WHITEPAPER.pdf): Evaluation and Reproducibility (author-recorded timings) and Falsifiability Criteria (F2).
- [`Template_Manual_TABConf8/`](Template_Manual_TABConf8/) and [`Template_Manual_Bitfest2026/`](Template_Manual_Bitfest2026/): templates used in the sessions.
- [Bitfest 2026 challenge page](https://grifortis.com/pages/bitfest): challenge rules.
- [DuraShare Toy Recovery Tutorial](https://youtu.be/kf_eMxOtugA): the recorded one-row recovery tutorial used by three Bitfest challenge entrants.
