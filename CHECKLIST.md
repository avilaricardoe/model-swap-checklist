# The checklist

Work top to bottom. Phases 1 and 2 can start the day the deprecation email arrives. Nothing in phase 6 starts until 1 through 5 are done.

## Phase 1: Inventory

- [ ] List every feature that calls the model, with the prompt file and owner for each.
- [ ] Search the codebase for the model id string. Trust the search, not memory.
- [ ] Include scheduled jobs, background workers, internal tools, and anything a contractor built.
- [ ] Note which call sites pin a model version and which float on an alias. Floating aliases are how you get swapped without deciding to.
- [ ] Record each feature's blast radius: customer-facing, internal, or offline.

## Phase 2: Baseline

- [ ] Run the full eval set against the current model and store the results with versions pinned.
- [ ] Capture cost per interaction from real traffic, not an estimate.
- [ ] Capture p50 and p95 latency from real traffic.
- [ ] Save 20 to 50 real transcripts or outputs as a qualitative reference. Numbers miss tone.

## Phase 3: Candidate eval

- [ ] Run the identical set against the candidate model. Change nothing else.
- [ ] List every case that flipped, in both directions.
- [ ] Classify each new failure: prompt problem, model problem, or eval problem.
- [ ] Zero tolerance on must-never cases, whatever the averages say.

## Phase 4: Prompt regression

- [ ] Review system prompts for lines that patch old-model behavior. Test with and without them.
- [ ] Check output length drift. Longer answers change UX and cost at the same time.
- [ ] Check formatting contracts: JSON validity, markdown behavior, field ordering.
- [ ] Check tool-call behavior: call rate, argument quality, parallel-call handling.
- [ ] Check refusal behavior on the adversarial set. Models draw the line in different places.

## Phase 5: Cost and latency delta

- [ ] Price the swap on your real input-output token mix.
- [ ] Re-measure latency on production-length prompts, not toy ones.
- [ ] If cost rises, get the number approved before cutover, not discovered after.

## Phase 6: Staged cutover

- [ ] Shadow the candidate on real traffic; review disagreements.
- [ ] Pilot on a small named slice with a human reading outputs.
- [ ] Cut over fully only after the pilot window closes clean.
- [ ] Keep the old model callable behind a flag until phase 8 ends.

## Phase 7: Rollback gate

- [ ] Write the rollback threshold down before cutover: which metric, what value, who decides.
- [ ] Test the rollback switch in staging, then once in production during a quiet hour.
- [ ] Confirm rollback does not lose in-flight state (queued jobs, open conversations).

## Phase 8: Post-swap watch

- [ ] Name the owner and the watch window. Two weeks is my default for customer-facing features.
- [ ] Read the complaint channel daily during the window.
- [ ] Add every real-world miss to the regression set before closing the swap.
- [ ] Close out: remove the old model flag, update the inventory, archive the worksheet.
