```
  Proposal: 0001
  Title: Complete Lagrange sanity check
  Authors: Renato Schiavinato Lopez <@renatoslopes>
  Status: Draft
  Type: Specification
  Target: manual_spec
  Assigned: 2026-12-21
  License: MIT
  Version: 0.1.0
```

## Abstract

Manual Recovery validates the Lagrange coefficients with one test: `sum(gamma_j * x_j) mod 2053 = 0`. When the threshold is 3 or more, some wrong rows of the coefficient table pass that test. A recovery that uses one of them produces wrong words, and every row, column and GIC check still passes. This proposal replaces the single test with `k - 1` tests, one for each power of the share index from 1 to `k - 1`. When the coefficients are computed instead of copied from a verified table, it also requires them to sum to 1. Together, these tests accept only the correct coefficients, for every threshold the spec allows. Threshold-2 recovery is unchanged.

## Motivation

### How this was found

At the São Paulo BitDevs 51 challenge (2026-12-17), entrants recovered one row of a 3-of-5 backup from Shares 2, 3 and 4. One entrant copied the coefficients for Shares {1,2,3} instead of {2,3,4}. No version of the manual Recovery templates has included the sanity check, so nothing stopped the mistake before recovery. The row checksum failed only because of a separate multiplication error. See [Manual Feasibility Evidence](../docs/validation-study.md).

The current test would have caught that mistake: `3*2 + 2050*3 + 1*4 = 6160`, and `6160 mod 2053 = 1`. Testing whether it catches every such mistake showed that it does not.

### The problem

In a 3-of-5 scheme, the coefficients for Shares {2,3,5} are `(5, 2048, 1)`. They pass the current test with two other sets of Shares:

| Shares held | Row used by mistake | Current test | Result |
|---|---|---|---|
| 1, 2, 5 | {2,3,5} | `5*1 + 2048*2 + 1*5 = 4106 = 2 * 2053` | 0, passes |
| 3, 4, 5 | {2,3,5} | `5*3 + 2048*4 + 1*5 = 8212 = 4 * 2053` | 0, passes |

Example with test data: row 2 of a mnemonic, original values `42, 1338, 279`, row checksum `1661`.

| Share | Word 1 | Word 2 | Word 3 | Row checksum |
|---:|---:|---:|---:|---:|
| 1 | 149 | 1549 | 592 | 239 |
| 2 | 270 | 1782 | 931 | 932 |
| 5 | 717 | 560 | 51 | 1330 |

| Coefficients used | Recovered words | Recovered checksum | Row check |
|---|---|---:|---|
| {1,2,5}: `(1029, 1367, 1711)` | 42, 1338, 279 | 1661 | passes |
| {2,3,5}: `(5, 2048, 1)` | **112, 1448, 409** | 1971 | **passes** |

Why the later checks miss it:

- **Row and column checksums:** each checksum cell is the sum of its word cells plus a fixed tag, and the same coefficients are applied to every cell. Every row of the coefficient table sums to 1, so the tag also comes out unchanged.
- **GIC:** its share-index term cancels whenever the current test passes.

What remains is the BIP39 checksum, which a random wrong mnemonic passes 1 time in 16 (12 words) or 1 in 256 (24 words). The RVA also helps, if one was recorded. Neither can be checked by hand.

Across all schemes from 2-of-3 to 7-of-8, 282 of 16,840 possible wrong pairings pass the current test (see [Extent](#extent)).

## Specification

### Coefficient validation

Before recovery, the Lagrange coefficients MUST be validated against the share indices of the recovery set. For a recovery set of `k` Shares with indices `x_1 ... x_k` and coefficients `gamma_1 ... gamma_k`:

```text
for every m from 1 to k - 1:
sum(gamma_j * x_j^m) mod 2053 = 0
```

When the coefficients were computed instead of copied from a verified table, the following MUST also hold:

```text
sum(gamma_j) mod 2053 = 1
```

The indices `x_j` MUST be read from the physical Shares, not from the coefficient table. Any failure is STOP.

### Calculator-friendly execution

```text
P_j = gamma_j
For each round m = 1 .. k-1:
  P_j = P_j * x_j
  (sum of all P_j) mod 2053 = 0
```

Each round multiplies the previous round's products by the share index again, so no powers are computed by hand. Each `P_j` MAY be reduced mod 2053 before the next round; the result of the check is the same. With that reduction, every product is at most `2052 * 2052 = 4,210,704`, which fits an eight-digit calculator.

### Sections this replaces or extends

- `manual_spec`, Lagrange Coefficients: replaces the single check.
- `manual_spec`, Manual Recovery, Step 2: refers to the check above.
- Whitepaper, Recovery Step 2: Equation `eq:lagrange-sanity` becomes

  ```latex
  \sum_{j=1}^{k} \gamma_j \cdot x_j^{m} \equiv 0 \pmod{2053},
  \qquad m = 1, \ldots, k-1
  ```

  with `\sum_{j=1}^{k} \gamma_j \equiv 1 \pmod{2053}` for computed coefficients.

The GIC cancellation in Recovery Step 4 relies on the `m = 1` case, which remains.

## Rationale

### Why the current test is incomplete

Interpolating `g(x) = x^m` at `x = 0` gives 0 for every `m` from 1 to `k - 1`, so the correct coefficients satisfy all `k - 1` equations. The current test uses only `m = 1`: one equation cannot pin down `k` unknown coefficients once `k >= 3`. Threshold 2 has a single such equation, which is why it is unaffected.

### Why the check is complete

1. The share indices are distinct and nonzero, so the `k - 1` checks are independent equations in `k` unknowns. Only the correct coefficients, or all of them multiplied by one common factor, satisfy every check.
2. Every row of the coefficient table sums to 1, because interpolating `g(x) = 1` gives 1. A multiplied set sums to that factor, so for a table row the factor must be 1.
3. A wrong table row therefore always fails at least one check, for every `(k, n)` the spec allows. No subset of these checks has that guarantee in general.

### Why the sum check applies only to computed coefficients

A row copied from a verified table always sums to 1, so the sum check cannot fail in that workflow. Its only use is for coefficients computed by hand, where an error can multiply every coefficient by the same factor. For example, `(2051, 1)` for Shares {1,2} has both signs flipped and passes every power check, but sums to 2052. Such an error would also fail the first row checksum, because the row tag would come out multiplied; the sum check catches it before recovery starts.

Copying errors that leave at least one coefficient correct are always caught by the power checks.

### Extent

This counts every case of holding one set of Shares and using another set's row. Rows with identical coefficients are excluded, because they recover the correct words.

| Scheme | Wrong pairings | Missed by current test | Missed by proposed tests |
|---|---:|---:|---:|
| 2-of-3 | 6 | 0 | 0 |
| 2-of-4 | 28 | 0 | 0 |
| 2-of-5 | 88 | 0 | 0 |
| 2-of-6 | 200 | 0 | 0 |
| 2-of-7 | 410 | 0 | 0 |
| 2-of-8 | 736 | 0 | 0 |
| 3-of-4 | 12 | 0 | 0 |
| 3-of-5 | 90 | **2** | 0 |
| 3-of-6 | 378 | **12** | 0 |
| 3-of-7 | 1188 | **28** | 0 |
| 3-of-8 | 3072 | **44** | 0 |
| 4-of-5 | 20 | **2** | 0 |
| 4-of-6 | 210 | **10** | 0 |
| 4-of-7 | 1190 | **28** | 0 |
| 4-of-8 | 4828 | **82** | 0 |
| 5-of-6 | 30 | 0 | 0 |
| 5-of-7 | 420 | **14** | 0 |
| 5-of-8 | 3080 | **36** | 0 |
| 6-of-7 | 42 | **2** | 0 |
| 6-of-8 | 756 | **20** | 0 |
| 7-of-8 | 56 | **2** | 0 |
| **Total** | **16840** | **282** | **0** |

These are possible mix-ups, not the probability of someone making one. Of the schemes in the published coefficient table (2-of-3, 2-of-4, 3-of-5), only 3-of-5 is affected.

<details>
<summary>Collisions for 3-of-5, 3-of-6, 4-of-5, 4-of-6, 6-of-7 and 7-of-8</summary>

| Scheme | Shares held | Wrong rows that pass the current test |
|---|---|---|
| 3-of-5 | {1,2,5} | {2,3,5} |
| 3-of-5 | {3,4,5} | {2,3,5} |
| 3-of-6 | {1,2,5} | {2,3,5}, {3,4,6} |
| 3-of-6 | {1,3,6} | {1,2,3}, {2,3,4}, {2,4,6} |
| 3-of-6 | {1,4,6} | {1,3,4} |
| 3-of-6 | {2,5,6} | {1,3,4} |
| 3-of-6 | {3,4,5} | {2,3,5}, {2,3,6} |
| 3-of-6 | {3,5,6} | {1,2,3}, {1,2,4}, {2,4,6} |
| 4-of-5 | {1,2,3,5} | {1,3,4,5} |
| 4-of-5 | {2,3,4,5} | {1,2,4,5} |
| 4-of-6 | {1,2,3,4} | {1,3,5,6}, {2,3,4,6} |
| 4-of-6 | {1,2,3,5} | {1,3,4,5}, {1,4,5,6} |
| 4-of-6 | {1,3,5,6} | {1,2,3,4}, {2,3,4,6} |
| 4-of-6 | {2,3,4,5} | {1,2,4,5}, {1,2,5,6} |
| 4-of-6 | {2,3,4,6} | {1,2,3,4}, {1,3,5,6} |
| 6-of-7 | {1,2,3,4,5,7} | {1,3,4,5,6,7} |
| 6-of-7 | {2,3,4,5,6,7} | {1,2,3,4,6,7} |
| 7-of-8 | {1,2,3,4,5,7,8} | {1,2,3,5,6,7,8} |
| 7-of-8 | {1,3,4,5,6,7,8} | {1,2,3,5,6,7,8} |

</details>

<details>
<summary>Script that reproduces the table (Python 3.8+, no dependencies)</summary>

```python
from itertools import combinations
P = 2053

def coefficients(shares):
    out = []
    for a in shares:
        num = den = 1
        for b in shares:
            if b != a:
                num, den = num * b % P, den * (b - a) % P
        out.append(num * pow(den, -1, P) % P)
    return out

def passes(coeffs, shares, power):
    return sum(c * x**power for c, x in zip(coeffs, shares)) % P == 0

for k in range(2, 8):
    for n in range(k + 1, 9):
        sets = list(combinations(range(1, n + 1), k))
        table = {s: coefficients(s) for s in sets}
        wrong = [(held, row) for held in sets for row in sets if table[held] != table[row]]
        today = [(h, r) for h, r in wrong if passes(table[r], h, 1)]
        proposed = [(h, r) for h, r in wrong if all(passes(table[r], h, m) for m in range(1, k))]
        print(f"{k}-of-{n}: {len(wrong)} wrong pairings, missed today {len(today)}, missed with proposal {len(proposed)}")
```

</details>

### Cost

The check runs once per recovery, before any word is recovered.

| Threshold | Checks | Multiplications |
|---:|---:|---:|
| 2 | 1 (same as today) | 2 |
| 3 | 2 | 6 |
| 4 | 3 | 12 |
| k | k-1 | k × (k-1) |

## Rejected Ideas

- **Rely on matching the share indices to the table row.** This is the instruction the entrant at São Paulo BitDevs 51 failed to follow. It depends on attention and leaves no arithmetic evidence on the sheet. It remains good practice, but it does not replace a check that fails when the row is wrong.
- **Keep the single test and avoid the affected share sets.** This would restrict which Shares a holder may use, and the affected sets differ in every scheme, with 282 cases across the schemes tested.
- **Use only the squared check.** Across the schemes tested with threshold 3 or more, it misses 21 wrong pairings. In 3-of-5, Shares {3,4,5} with the {1,2,5} row pass it.
- **One check with custom multipliers per scheme.** For 3-of-5, multiplying each coefficient by `x(x+4)` (5, 12, 21, 32, 45) catches all 90 wrong pairings in a single round. The multipliers have to be found and verified per scheme, and there is no general guarantee behind them.
- **Always run the sum check.** With a verified table it cannot fail, so it adds a round with no detection value. It is kept for computed coefficients, where it can fail.

## How to Teach This

The check passes when dividing each round's total by 2053 gives a whole number. This avoids the mod reduction entirely; at São Paulo BitDevs 51, three of the four incorrect sheets failed at the mod reduction.

Steps for 3-of-5, with Shares 2, 3 and 4:

1. Write down the share numbers printed on the physical Shares: 2, 3, 4.
2. Copy the coefficients for that set from the table: 6, 2045, 3.
3. **Round 1:** multiply each coefficient by its share number: 12, 6135, 12. Add them: 6159. Divide by 2053: **3**, a whole number.
4. **Round 2:** multiply each result from round 1 by its share number again: 24, 18405, 48. Add them: 18477. Divide by 2053: **9**, a whole number.
5. Both rounds gave whole numbers, so recovery can start. Any decimals mean STOP: go back to step 1.

With the wrong row for the same Shares (3, 2050, 1), round 1 gives 6160, and `6160 / 2053 = 3.0004...`, so STOP.

For threshold 2, only round 1 is needed. Each additional threshold step adds one round.

Template layout: one sheet per threshold. Each sheet has a column for share numbers, a column for coefficients, and one column per round, headed "previous column × share number", with a total and a whole-number box under each round.

## Backward Compatibility

- Existing Shares, Manifests, payloads and coefficient tables remain valid. Nothing needs to be reissued.
- Recovery results are unchanged whenever the coefficients are correct.
- For `k >= 3`, manual Recovery gains STOP conditions that the current spec does not have.
- Threshold 2 is unchanged: `k - 1 = 1` is the current test.
- Software that computes the coefficients from the share indices cannot use a wrong table row. It MAY run the full check.

## Security Implications

- Confidentiality is unaffected. The change touches only public coefficients and share indices.
- Correctness improves. A wrong coefficient row can no longer produce a wrong mnemonic that passes every manual check.
- Assumption made explicit: the check proves the coefficients match the share indices written down, so those indices must come from the physical Shares.

## Reference Implementation and Test Vectors

```python
P = 2053

def lagrange_checks(coeffs, shares, computed=False):
    """Return True if the coefficients pass every check for these shares."""
    if computed and sum(coeffs) % P != 1:
        return False
    products = list(coeffs)
    for _ in range(1, len(shares)):
        products = [p * x % P for p, x in zip(products, shares)]
        if sum(products) % P != 0:
            return False
    return True
```

| Shares | Coefficients | Computed | Round totals mod 2053 | Sum mod 2053 | Expected |
|---|---|---|---|---:|---|
| {1,3} | (1028, 1026) | No | 0 | 1 | Pass |
| {2,3,4} | (6, 2045, 3) | No | 0, 0 | 1 | Pass |
| {2,3,4} | (3, 2050, 1) | No | **1**, 1 | 1 | Fail in round 1 |
| {1,2,5} | (5, 2048, 1) | No | 0, **10** | 1 | Fail in round 2; passes the current test |
| {3,4,5} | (5, 2048, 1) | No | 0, **2043** | 1 | Fail in round 2; passes the current test |
| {1,2} | (2051, 1) | Yes | 0 | **2052** | Fail on the sum; passes every power check |

These vectors are added to `test_vectors/` when this proposal is Complete. The schema is an open issue.

## Open Issues

1. **Version:** patch or minor bump of the spec? This adds STOP conditions without changing any format.
2. **Vectors schema:** keep `lagrange_sanity` as a single value for `k = 2` and use a list for `k >= 3`, or use a list everywhere?
3. **Software:** should `software_spec` require the full check, or leave it to implementations?
4. **Computed coefficients:** should the sum check be required whenever coefficients are computed by hand, or also when software computes them?

## Changelog

- **0.1.0** (2026-12-21): Initial draft.

## Copyright

This proposal is licensed under the MIT License.
