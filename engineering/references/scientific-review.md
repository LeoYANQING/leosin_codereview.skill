# Scientific code review

English · [简体中文](scientific-review.zh-CN.md)

Use this guide with the existing P0–P4 checks when writing or reviewing code that supports a scientific result. Keep reviews read-only by default. Skip unrelated sections, including publication checks outside the requested scope.

## Start from the claim

Identify the output at risk, the population or quantity it describes, and the information available when the method is used. Trace one affected result backward from figure or metric to code, fitted state, and inputs. If the claim is unclear, state the assumption that would change the verdict.

Choose the smallest example on which a plausible mistake changes the conclusion even though the program runs. Predict the expected outcome independently. For implementation, turn it into a regression test where useful. For review, give a reproducible check or a verified static path and say which you used.

## 1. Data integrity

- Track observation and feature IDs through joins, filtering, concatenation, and conversion. Check ordering, duplicates, missing modalities, and the distinction between an unmeasured value and a measured zero.
- Verify units and transformations at each boundary. For AnnData, inspect what this project stores in `X`, `raw`, and `layers`. For pretrained models, check that the weights, feature vocabulary, special tokens, and unknown-feature policy agree.
- **Probe** — Reorder one modality while retaining IDs. Expect correct realignment or an explicit rejection under the input contract. Swap two token IDs in an equal-sized vocabulary to expose checks that only compare shapes.

## 2. Information leakage and generalization

- Identify what must be unseen, such as a donor, section, spatial block, time point, or gene. Check overlap at that level and trace training, tuning, checkpoint selection, and final scoring separately. A held-out gene test alone cannot establish generalization to new donors.
- Trace learned preprocessing, feature selection, graphs, priors, caches, and pretraining overlap. For inductive evaluation, fit data-dependent transforms on the permitted training data. For transductive tasks, document which unlabeled inputs may be shared and which targets must remain hidden.
- **Probe** — Fix the split and randomness. Perturb only forbidden held-out values and compare the inputs to fitting, including derived totals and cached state. If these change, identify the path and check the protocol before reporting leakage. Mark unavailable training provenance as unknown.

## 3. Statistical validity

- Identify the independent experimental unit, the prediction unit, and how observations are weighted. Trace pairing, repeated measurements, nested samples, exclusions, missing values, and denominators. Check uncertainty estimates, resampling, and multiple-testing correction against the design. Repeated seeds do not add biological replicates.
- **Probe** — Donor A has 90 correct predictions out of 90 cells and B has 0 out of 10. Pooled accuracy is 90%. Equal weighting of donors gives 50%. Verify the advertised quantity and label. Use an approach that accounts for within-donor dependence when drawing donor-level inference.

## 4. Spatial correctness

- Follow coordinates through axis order, origin, units, pixel size, resolution levels, cropping, and transform direction. Verify that each spatial object still matches its annotations. Check graph rules for self-edges, direction, and allowed connections between samples.
- **Probe** — Use an asymmetric landmark with a hand-computed destination. A matching inverse can conceal a shared axis error. Interleave two sections with overlapping local coordinates. If sections must be independent, inspect every nonzero edge for matching section IDs and compare within-section graphs after realignment. For cross-section registration, test known correspondences instead.

## 5. Algorithm correctness and fair benchmarks

- Check an independent reference, known solution, negative control, or mathematical invariant. For a transition matrix, check finite nonnegative probabilities, row sums within tolerance, and a known transition direction. Respect the specified behavior for isolated states. For stochastic results, justify the tolerance or compare distributions across repeats.
- Compare the same task, eligible test IDs, accessible information, metric definition, and comparable tuning budgets. Inspect failures and excluded runs per method. Check relevant baselines, ablations, and independent or real-data validation in proportion to the claim. For speed comparisons, align preprocessing, warmup, caching, hardware, and timing boundaries.
- **Probe** — Recompute a tiny score from raw predictions. Check whether an apparent advantage depends on dropping failed cases or timing only one method's preprocessing. Agreement between implementations alone cannot establish accuracy against a reference.

## 6. Scientific reproducibility

- Trace the affected figure panel or table entry to its script, parameters, seed, data version, split, weights, code revision, and environment. Inspect cache keys and notebook execution order. Distinguish rendering saved output, running inference, retraining, and regenerating a result from inputs. Check what CI actually executed or skipped.
- **Probe** — When execution is in scope, use a clean, isolated output location and a small example. Compare a numerical result with its expected value or tolerance. Preserve existing artifacts. If execution is unavailable, identify the missing input or environment and the shortest verification path.
- For a release or submission review, check the versioned archive, license and access conditions, tested dependencies and hardware, install instructions and typical duration, example data, demo command, expected output and runtime, and how to substitute user data. Respect controlled access and use shareable examples. Apply venue-specific requirements only when relevant.

## Report by evidence

Follow the usual review format and order by impact. Include the affected claim, location, trigger, consequence, proposed correction, and verification for a confirmed defect. Base merge decisions on the demonstrated impact and project policy.

- **Confirmed defect** — A reachable path violates a stated contract or produces a result inconsistent with the claim. Show the counterexample and expected outcome.
- **Validation gap** — Name the unsupported claim, missing evidence, and smallest check that would resolve it. Avoid assuming an error from an unavailable dataset or skipped test.
- **Submission gap** — Identify missing materials when delivery is in scope. Treat them as blockers only when required for the requested deliverable.

State what actually ran and what remains uncertain. Omit empty categories.
