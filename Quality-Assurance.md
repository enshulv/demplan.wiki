# Quality assurance

This page is for anyone deciding how far to trust demplan's results. It describes how demplan
tries to earn trust instead of asserting it, and where it still falls short.

A research library is only useful if its results can be trusted, and in this field a wrong
result rarely announces itself. A coordination procedure with a bug does not crash. It
converges to a plan that looks reasonable, passes every structural check, and ends up in a
paper.

The reproduction work behind demplan found how easily such a difference slips through in the
published literature. The published round counts come from a price-update rule that differs
from the rule printed in the book in two details: which round's imbalance multiplies the step,
and a floor of 0.001 on the step. With the printed rule, the first five experiments converge one
or two rounds early. [Limitations of Existing Implementations](Limitations-of-Existing-Implementations)
has the evidence.

| Section | What it covers |
|---|---|
| [The principle](#the-principle-a-passing-test-suite-is-a-claim-that-has-to-be-proven) | Why a green test suite is not enough |
| [How a change is made](#how-a-change-is-made) | Decisions first, tests from the contract, mutation testing, independent review, regression tests |
| [How results are anchored](#how-results-are-anchored) | Published round counts, reference implementations, fingerprints, determinism |
| [How the design is kept honest](#how-the-design-is-kept-honest) | Theory-neutrality reviews, stated limitations, periodic reviews |
| [Mathematical rigour](#mathematical-rigour) | Formal proofs, planned |
| [The role of AI](#the-role-of-ai) | How AI-assisted work is checked |
| [Critical review is welcome](#critical-review-is-welcome) | How to report a problem |

## The principle: a passing test suite is a claim that has to be proven

A green test suite says only that the tests passed. Whether the tests could have failed is a
separate question, and it is the one that matters. Most of the practices below exist to answer
it.

## How a change is made

Five practices, in the order a change meets them.

### 1. Decisions are settled before code is written

Every design choice is settled and written down before implementation starts: what is decided,
why, and which alternatives were rejected and why. A specification that still says "decide
during implementation" is not ready to be built.

The records are public in
[`docs/decisions/`](https://github.com/enshulv/demplan/tree/master/docs/decisions), including
every rejected proposal in `docs/decisions/rejected/`, so a reader can check the reasoning
behind a rule instead of taking it on trust.

### 2. Tests are written from the contract, before the implementation

The behaviour is first written out as a contract: inputs, behaviour and outputs, boundary
conditions, failure paths, and the provenance of every input. Tests are laid down from that
contract before the implementation exists.

A test is never edited to fit the implementation. If a test turns out to be wrong, the change
and its reason are recorded, and the test is reviewed again.

### 3. Every key assertion is shown to be able to fail

For each assertion that protects something important, the implementation is deliberately
broken in the way the assertion is meant to catch, the tests are run, and the test must turn
red. This is mutation testing.

A mutant that survives means either the test is not testing what it claims or the coverage has
a gap, and it blocks the change until fixed. Mutation tables and their results are kept as
evidence in
[`docs/reviews/evidence/`](https://github.com/enshulv/demplan/tree/master/docs/reviews/evidence).

### 4. An independent adversarial review before merging

Before a body of work is merged, a separate review pass examines it with no access to how the
implementation was reasoned out. It is given the contract and the code, not the story of how
the code came about.

- It starts from a presumption of guilt: the implementation is assumed to be wrong and the
  passing tests are assumed to be hollow, and its job is to find where.
- It reviews the tests first and the code second, because a review of code against
  untrustworthy tests proves nothing.
- A review that reports "no problems found" must list every attack it tried and why each one
  failed; a review without that list counts as not done.

In one review round, the independent review found nine blocking defects that the
implementation's own mutants could not have caught.

<details>
<summary>That review round in numbers, and the lessons recorded from it</summary>

The implementation had been checked with 72 mutants, of which 71 were killed. The independent
review found nine blocking defects, none of which those mutants could have caught, and 17 of its
own 61 mutants survived. All nine defects were fixed, all 17 surviving mutants were turned into
killed ones, and each fix came with a regression test shown to fail before the fix.

The lessons recorded from that round:

- inequality assertions cannot prove a format;
- a test whose expected value comes from the implementation's own output proves nothing;
- mutation testing is blind to properties that no test touches at all.

</details>

### 5. Every confirmed defect gets a regression test that fails first

A fix without a test means the same class of problem has to be rediscovered by a person next
time. Where a defect cannot be tested, the delivery notes say so; an example is a defect that
appears only under specific timing.

## How results are anchored

Results are checked against published numbers, independent implementations, their own earlier
output and generated inputs.

- **Published results as regression targets.** The prefab of the book's procedure must keep
  producing the round counts of the original program's output on dep1ex01 to 05: 12, 12, 12, 12
  and 12 rounds at the 5% threshold, the values Table 9.1 of Hahnel (2021) prints for experiments
  1 to 5, and 19, 20, 19, 19 and 19 at 3%. The book lists all 40 experiments individually. How the
  prefab compares with it on all 40, including the four cells where the printed tables differ from
  the original's output, is in the README, on the
  [Limitations](Limitations-of-Existing-Implementations#2-four-cells-of-the-books-tables-differ-from-the-programs-output)
  page and in `docs/research/reproduction.md`.
- **Independent reference implementations.** `tests/reference/` holds numpy implementations of
  the published model, written separately from the library. The Rust loader is tested against
  them bit for bit; the prefab is tested against their round counts exactly and their final
  prices to a relative tolerance of 1e-9.
- **Bit-identical refactors.** Every plan array on dep1ex01 to 05 is fingerprinted. A change
  that is not meant to alter results must leave every fingerprint unchanged, compared byte for
  byte, not within a tolerance.
- **Property-based tests.** Mathematical properties, such as the optimality conditions of the
  linear-programming reference solution, are tested with Hypothesis over generated inputs
  rather than only on hand-picked examples.
- **Exact determinism.** `check_determinism` compares repeated runs byte for byte. A one-ulp
  difference in one period grows over a multi-period trajectory, so a tolerance would hide the
  thing it is meant to find.
- **Executable documentation.** The code examples in the README are run by the test suite, so a
  documented example that stops working fails the build.

## How the design is kept honest

Dedicated reviews look for theory built into the base layer, and a public list states what the
library does not yet do.

- **Theory-neutrality reviews.** The base layer is not supposed to assume any economic theory.
  A dedicated design review looks for places where it does anyway:
  - claims the library makes but does not enforce;
  - assumptions carried into paths a researcher cannot avoid;
  - commitments that are real but not stated where a researcher would read them.

  The first such review found eighteen issues; they are listed, with their status, in
  `docs/reviews/evidence/design-review-theory-neutrality-2026-09-05.md` and in the
  [status list](Home#status).
- **Stated limitations.** What the library does not yet do, and what its results do not yet
  support, is listed under [Status](Home#status) and kept current. A comparison that cannot be
  quoted yet says so.
- **Periodic reviews.** The repository has a place for two recurring reviews: a short one of
  whether the documentation still matches the code, and a longer one of architecture drift and
  test strength, scored on a fixed ten-point scale where every score is tied to a measured
  number. The first scheduled reviews have not run yet.

## Mathematical rigour

No Lean proofs exist in the repository yet; this section will list them as they are added.

Some claims are mathematical rather than empirical: that two closed-form expressions are
equivalent, that an update rule preserves an invariant, that a procedure converges under stated
conditions. Tests can refute such claims but cannot establish them. Where a result of the
library depends on one of these claims and testing is not enough, the plan is to prove it
formally, using the Lean proof assistant where the effort is justified.

## The role of AI

Much of the implementation and review work on demplan is done with AI assistance, under the
maintainer's direction.

- The maintainer settles the specification and makes the decisions.
- Implementation and independent review are run as separate passes that do not share their
  reasoning.
- The maintainer checks the results, including by re-running the reported mutants, before
  anything is merged.

The practices on this page exist largely because work produced this way can look right without
being right. The same rules apply to outside contributions; see
[CONTRIBUTING.md](https://github.com/enshulv/demplan/blob/master/CONTRIBUTING.md).

## Critical review is welcome

If you find a problem, please [open an issue](https://github.com/enshulv/demplan/issues) as soon
as you find it. Reported problems are fixed with priority.

The library is meant for academic work, so it should be held to academic standards. Critical
review of its methods, its assumptions and its results is welcome, and the more specific the
better: a wrong number, an unstated assumption, a flawed test or a misreading of the literature.

demplan is developed by an independent developer out of a long-standing interest in democratic
economic planning. It has no funding from any organisation and no commercial purpose, and it
will be maintained for the long term.
