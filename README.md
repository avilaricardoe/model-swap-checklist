# Model Swap Checklist

A runbook for swapping or upgrading the model behind a production AI feature.

Every team running on a hosted model does this at least once a year, usually because the vendor deprecated the model underneath them. Most teams treat it as a config change. It is a release. The prompt that behaves on one model misbehaves on the next: different formatting habits, different tool-call behavior, different refusal lines, different token economics. None of that shows up in a smoke test.

I run this checklist on every swap. It assumes you already have some form of eval set; if you do not, that is step zero and the swap is your reason to build one.

## The eight phases

1. **Inventory.** Every prompt, feature, and code path that touches the model, including the ones nobody remembers. Scheduled jobs and background summarizers are the classic hidden dependents.
2. **Baseline.** Freeze the current model's scores on your eval set, plus real cost per interaction and p95 latency. You cannot call the new model better or worse without this.
3. **Candidate eval.** Same set, new model. Diff the failures by name, not the averages. Same pass rate with a different failing set is a behavior change.
4. **Prompt regression.** Prompts accumulate tuning for the old model's quirks. Check output length, formatting, tool-call reliability, and the system prompt lines that existed to patch old behavior and now cause new behavior.
5. **Cost and latency delta.** Price it on your real token mix, not the list price. A cheaper model that writes longer answers can cost more.
6. **Staged cutover.** Shadow, then a pilot slice, then full traffic. Keep the old model callable until the watch window closes.
7. **Rollback gate.** A defined metric threshold and a tested switch back. Decide the threshold before the cutover, when nobody is defending the migration.
8. **Post-swap watch.** A named owner, a defined window, and the user-facing complaint channel read daily. Eval suites miss things real users catch in a day.

The full checklist with per-phase items: [CHECKLIST.md](CHECKLIST.md). A fill-in copy for your swap: [worksheet.md](worksheet.md).

## Related

- [ai-release-readiness-framework](https://github.com/avilaricardoe/ai-release-readiness-framework): the gate process this checklist plugs into.
- [eval-gated-ci](https://github.com/avilaricardoe/eval-gated-ci): keep the regression from happening between swaps too.

Maintained by Ricardo Avila. I work as an AI delivery lead and senior TPM in Austin, TX; more at [512ai.co](https://512ai.co).
