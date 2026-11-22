[← Back to Saurav Singla’s main GitHub profile](./README.md)

# Open-Source Contributions — NVIDIA RAPIDS cuGraph, cuDF, pandas, NumPy & SciPy

This page highlights my upstream open-source work across **NVIDIA RAPIDS cuGraph**, **NVIDIA RAPIDS cuDF**, **pandas**, **NumPy**, and **SciPy**. In cuGraph, this includes authored and merged graph-algorithm fixes, regression coverage, and production-driven GPU cycle-enumeration requirements and API design. In cuDF, I reported and diagnosed an iterable-handling correctness bug that was subsequently closed as completed. In pandas, NumPy, and SciPy, I reported and investigated reproducible correctness bugs that were subsequently resolved through fixes authored by other contributors. Code authorship, issue reporting, and requirements contributions are distinguished explicitly below.

---

## NVIDIA RAPIDS cuGraph — Upstream Contributions

### PR #5679 — Fix edge betweenness scaling for sampled sources

**Status:** Merged into the official `rapidsai/cugraph` repository on **September 30, 2026**  
**Pull request:** [rapidsai/cugraph#5679](https://github.com/rapidsai/cugraph/pull/5679)  
**Related issue:** [rapidsai/cugraph#5358](https://github.com/rapidsai/cugraph/issues/5358)

This contribution fixes a scaling inconsistency in sampled-source **edge betweenness centrality**. For directed, unnormalized edge betweenness with `k < n`, cuGraph was not applying the sampled-source correction that is required to scale results from the sampled source set to the full graph.

My contribution addressed this by:

- applying the missing `n / k` scaling for directed, unnormalized sampled-source edge betweenness;
- updating the CPU reference rescaling logic to reflect the corrected behavior;
- removing the legacy test-side NetworkX rescaling workaround and comparing directly with NetworkX 3.6+ behavior;
- adding deterministic explicit-source regression coverage at both the C API and Python levels;
- covering one source, a subset of sources, and all sources across normalized and unnormalized cases;
- preserving full-source behavior without changing the Brandes shortest-path accumulation algorithm;
- maintaining public API and ABI compatibility.

The merged pull request contained **5 commits**, changed **4 files**, and resulted in **75 additions and 24 deletions**.

---

### PR #5584 — Fix multi-seed `ego_graph` offset handling

**Status:** Merged into the official `rapidsai/cugraph` repository on **August 4, 2026**  
**Pull request:** [rapidsai/cugraph#5584](https://github.com/rapidsai/cugraph/pull/5584)  
**Related issue:** [rapidsai/cugraph#4191](https://github.com/rapidsai/cugraph/issues/4191)

**Official release recognition:** This contribution is explicitly credited to `@sauravsingla` in the **Improvements** section of [NVIDIA RAPIDS cuGraph v26.10.00 release notes](https://github.com/rapidsai/cugraph/releases/tag/v26.10.00), released **October 8, 2026**. The release notes list PR #5584 for the multi-seed `ego_graph` offset fix, confirming its inclusion in an official upstream software release.

The lower-level `pylibcugraph.ego_graph` API already returned subgraph offsets for multiple seed vertices, but the higher-level Python wrapper discarded those offsets. This created ambiguous output when multiple seed vertices were supplied.

My contribution addressed this by:

- preserving existing single-seed behavior;
- exposing offsets for multi-seed calls through `return_offsets=True`;
- preventing ambiguous composite output when multiple seeds are supplied without offsets;
- adding regression coverage for multi-seed behavior;
- adding weighted-graph and renumbered-graph coverage;
- extending test coverage across directed and multi-column graph cases during the review cycle.

The merged pull request contained **13 commits**, changed **2 files**, and resulted in **225 additions and 54 deletions**.

---

### Issue #2462 — Production requirements and API design for GPU `simple_cycles`

**Status:** Completed upstream; issue closed on **October 5, 2026**  
**Issue:** [rapidsai/cugraph#2462](https://github.com/rapidsai/cugraph/issues/2462)  
**Core implementation:** [rapidsai/cugraph#5644](https://github.com/rapidsai/cugraph/pull/5644)  
**C API / pylibcugraph implementation:** [rapidsai/cugraph#5669](https://github.com/rapidsai/cugraph/pull/5669)

This contribution focused on converting a broad request for NetworkX-compatible `simple_cycles` support into a concrete, production-driven GPU requirement. In an existing graph workflow, graph construction and neighborhood traversal could remain on GPU with cuGraph, but cycle enumeration required a fallback to NetworkX, introducing GPU-to-CPU conversion, memory movement, and a significant CPU bottleneck.

My contribution to the upstream design and requirements process included:

- proposing bounded GPU cycle enumeration equivalent to `nx.simple_cycles(G, length_bound=k)` as a practical first scope instead of unrestricted simple-cycle enumeration;
- defining the operational requirement around short directed cycles of **3–6 hops** (`k <= 6`) on already filtered candidate subgraphs;
- supplying representative workload measurements covering **252 candidate partitions**, an average of approximately **26.6K vertices / 46.5K edges**, and a largest partition of approximately **1.35M vertices / 3.79M edges**;
- documenting a representative performance gap in which cycle enumeration took approximately **40 minutes**, while the remainder of the GPU-based processing completed in under a minute;
- providing additional execution characteristics, including **27,375 start-node enumerations** across the candidate partitions and a slowest individual partition of approximately **25.8 seconds**;
- participating in the design discussion around SCC decomposition and bounded Johnson-style cycle enumeration, including the measurements needed to assess tractability;
- validating the proposed API shape based on a graph view, a cycle-length bound, and an optional seed-vertex list;
- reviewing the proposed API when requested by the cuGraph maintainers and confirming that bounded cycle enumeration and optional seed filtering met the production requirement.

This was a **requirements, workload-validation, and API-design contribution rather than authorship of the core implementation**. The cuGraph team subsequently implemented the functionality upstream: PR #5644 added single-GPU and multi-GPU C++ `simple_cycles` support, and PR #5669 added the C API and pylibcugraph exposure with `length_bound` and optional `seed_vertices`. PR #5669 closed issue #2462 after merging on **October 5, 2026**.

The resulting upstream implementation spanned **29 commits across PRs #5644 and #5669**, with approximately **3,982 lines added and 195 lines removed (4,177 total line changes)** across the C++, C API, pylibcugraph, and test layers.

---

## NVIDIA RAPIDS cuDF — DataFrame Correctness Bug Report and Upstream Resolution

### Issue #24818 — `cudf.concat` fails for generators of empty DataFrames while list inputs succeed

**Contribution:** Original bug report, runtime reproduction, root-cause investigation, and proposed fix direction (`@sauravsingla`)  
**Issue:** [NVIDIA/cudf#24818](https://github.com/NVIDIA/cudf/issues/24818) — opened **October 24, 2026**; closed as completed **November 12, 2026 (UTC)**  
**Affected version:** cuDF 26.10.02

I identified and reported inconsistent behavior in `cudf.concat()` when the same empty DataFrames were supplied through different iterable types. Lists and tuples returned an empty DataFrame with shape `(0, 0)`, whereas generators, list iterators, and `map` raised `ValueError: All objects passed were None`, even though neither object was `None`.

A minimal reproducer from my report:

```python
import cudf

frames = [cudf.DataFrame(), cudf.DataFrame()]
print(cudf.concat(frames, ignore_index=True).shape)  # (0, 0)
cudf.concat((df for df in frames), ignore_index=True)
# Reported: ValueError: All objects passed were None
```

My contribution included:

- reproducing the failure against the installed cuDF 26.10.02 package, without mocks or extracted functions;
- comparing lists, tuples, generators, list iterators, and `map` with identical DataFrame inputs;
- identifying the apparent root cause in [`python/cudf/cudf/core/reshape.py`](https://github.com/NVIDIA/cudf/blob/v26.10.02/python/cudf/cudf/core/reshape.py#L324): metadata processing materializes `list(objs)`, exhausting single-use iterators, before passing the original iterable to `_concat_impl()`;
- proposing reuse of the materialized list for non-dictionary inputs while preserving dictionary keys and handling;
- documenting the expected behavior and the testing environment, including its limitations.

**Outcome:** GitHub records issue #24818 as closed with reason **completed**. This is an upstream issue-reporting and technical-diagnosis contribution; no merged implementation or code authorship is claimed here.

**Validation scope:** The empty-DataFrame reproducer ran against the published cuDF CUDA 12 package. The environment had no NVIDIA GPU or host driver, so the report did not claim runtime validation of non-empty DataFrames.

---

## pandas — Numerical-Precision Bug Report and Upstream Resolution

### Issue #71288 — `interval_range` loses precision for large integer endpoints

**Contribution:** Original bug report, reproducible example, root-cause investigation, expected behavior, and suggested fix direction (`@sauravsingla`)  
**Issue:** [pandas-dev/pandas#71288](https://github.com/pandas-dev/pandas/issues/71288) — opened **October 18, 2026**; closed as completed **October 23, 2026**  
**Upstream fix:** [pandas-dev/pandas PR #71457](https://github.com/pandas-dev/pandas/pull/71457) — merged **October 23, 2026**

I identified and reported an integer-precision failure in `pd.interval_range()` near and above the `2**53` boundary, where floating-point arithmetic cannot reliably represent consecutive integer values. The reproducer was:

```python
import pandas as pd

result = pd.interval_range(start=2**53, end=2**53 + 4, freq=1)
print(len(result), result.is_empty.tolist())
```

The reported result was **three zero-width (empty) intervals**, rather than **four consecutive width-one intervals**. My report:

- documented the exact input, observed incorrect output, and expected interval boundaries;
- identified a likely root cause in the float-valued endpoint adjustment used in `np.arange(start, end + (freq * 0.1), freq)`;
- explained the risk of silent boundary collapse and incorrect interval counts for large integer values;
- suggested preserving exact integer arithmetic when integer endpoints and frequency are provided;
- recommended regression tests for interval counts, boundary precision, and nonempty intervals near and above `2**53`.

**Outcome:** The independently authored and merged PR #71457 updated integer-based interval generation to use exact integer arithmetic where applicable, including precise break-count calculation, while retaining the float path where necessary. It also added tests and a release-note entry. The merge closed issue #71288 as completed.

**Attribution:** My upstream contribution here was **bug discovery, documentation, reproduction, and technical diagnosis**. The code fix was implemented upstream by another contributor.

**Official development release-note recognition:** The fix is documented in the [pandas 3.2.0 development release notes — Interval bug fixes](https://pandas.pydata.org/docs/dev/whatsnew/v3.2.0.html#interval), which explicitly reference my original issue **GH #71288** and describe incorrect interval counts, empty intervals, and incorrect spacing caused by floating-point precision loss for large integer endpoints. This independently documents the upstream resolution of my bug report. As of November 14, 2026, these are development release notes, not confirmation of a stable pandas 3.2.0 release.

---

## NumPy — Unicode and Numerical-Precision Bug Reports and Upstream Resolutions

### Issue #33125 — StringDType stripping misses ASCII characters after multibyte Unicode

**Contribution:** Original bug report, reproducible examples, comparison with Python string semantics, and root-cause investigation (`@sauravsingla`)  
**Issue:** [numpy/numpy#33125](https://github.com/numpy/numpy/issues/33125) — closed as completed **October 23, 2026 (UTC)**  
**Upstream fix:** [numpy/numpy PR #33133](https://github.com/numpy/numpy/pull/33133) — merged **October 23, 2026 (UTC)**

I identified and reported incorrect results in `np.strings.strip()`, `lstrip()`, and `rstrip()` for StringDType arrays when the `chars` argument contains a multibyte Unicode character followed by an ASCII character. A minimal reproducer was:

```python
import numpy as np

a = np.array(["a"], dtype="T")
print(np.strings.strip(a, "éa").tolist())
# Reported result: ['a']; expected: ['']
```

My report:

- demonstrated that changing the order of the same characters in `chars` changed the result, contrary to Python string semantics;
- reproduced the behavior across all three stripping operations, with two-, three-, and four-byte Unicode characters;
- compared StringDType results with Python's built-in methods and fixed-width Unicode controls;
- traced the likely cause to a byte-oriented search bounded by Unicode code-point count instead of UTF-8 byte length;
- supplied regression examples and explained the potential impact on multilingual text normalization.

**Outcome:** Merged PR #33133 corrected the search bound to use byte length and closed issue #33125. The PR explicitly acknowledges my diagnosis: “Thank you @sauravsingla for diagnosing!”

**Attribution:** My contribution was **bug discovery, reproduction, and technical diagnosis**. The code fix was implemented upstream by another contributor.

### Issue #33173 — `np.gradient` loses precision with large integer timestamps

**Contribution:** Original bug report, reproducible example, numerical-correctness investigation, and explanation of time-series anomaly-detection implications (`@sauravsingla`)  
**Issue:** [numpy/numpy#33173](https://github.com/numpy/numpy/issues/33173) — opened **October 29, 2026**; closed as completed **November 22, 2026 (UTC)**  
**Upstream fix:** [numpy/numpy PR #33174](https://github.com/numpy/numpy/pull/33174) — merged **November 22, 2026 (UTC)**, authored by another contributor (`@dave123981`)

I identified and reported a numerical-precision bug in `np.gradient()` when integer coordinate arrays contain large absolute values, such as nanosecond-resolution Unix timestamps. The implementation converted integer coordinates to `float64` **before** calculating their differences, rounding away meaningful small time intervals and potentially producing incorrect derivatives or infinities.

A minimal reproducer from my report:

```python
import numpy as np

elapsed = np.array([0, 1000, 3000, 6000], dtype=np.int64)
timestamps = 1767225600000000000 + elapsed
values = elapsed.astype(np.float64)

print(np.gradient(values, timestamps))
# Reported: [0.9765625  0.9765625  1.01394288 1.06534091]
print(np.gradient(values, elapsed))
# Expected: [1. 1. 1. 1.]
```

My report:

- demonstrated silent derivative errors for mathematically linear data when using large integer timestamp coordinates;
- highlighted that smaller intervals can become indistinguishable after conversion to `float64`, producing infinite results;
- isolated the issue by comparing absolute timestamp coordinates with equivalent elapsed-time coordinates;
- described potential consequences for time-series anomaly detection, while explicitly **not claiming confirmed production impact**;
- identified the earlier integer-conversion change as relevant background and offered to contribute a fix once the issue was confirmed.

**Independent validation:** Another contributor reproduced the problem on NumPy 2.5.4, explained the premature rounding, and shared a workaround that subtracts the timestamp origin **while the values are still integers**. They also discussed an integer-difference-first approach to a permanent fix. See the [technical confirmation and proposed approach](https://github.com/numpy/numpy/issues/33173#issuecomment-6491687254).

**Outcome:** PR #33174 changed the handling of integer coordinate differences and added regression coverage. It was merged into NumPy's `main` branch on November 22, 2026, closing issue #33173 as completed. This confirms upstream resolution in the source repository; it does not by itself establish availability in a published NumPy release.

**Attribution:** My contribution was **bug discovery, reproduction, and technical reporting**. The merged implementation was authored by **another contributor**, not by me.

---

## SciPy — Distance-Correctness Bug Report and Upstream Resolution

### Issue #26486 — Canberra distance returns negative and asymmetric results for int64 inputs

**Contribution:** Original bug report, minimal reproducer, mathematical correctness checks, root-cause investigation, and suggested fix direction (`@sauravsingla`)  
**Issue:** [scipy/scipy#26486](https://github.com/scipy/scipy/issues/26486) — closed as completed **October 25, 2026**  
**Upstream fix:** [scipy/scipy PR #26492](https://github.com/scipy/scipy/pull/26492) — merged **October 25, 2026**

I identified and reported an integer-overflow failure in `scipy.spatial.distance.canberra()` at the minimum signed 64-bit integer:

```python
import numpy as np
from scipy.spatial.distance import canberra

u = np.array([np.iinfo(np.int64).min], dtype=np.int64)
v = np.array([0], dtype=np.int64)
print(canberra(u, v), canberra(v, u))
# Reported result: -1.0 1.0; expected: 1.0 1.0
```

My report:

- demonstrated violations of non-negativity and symmetry, two fundamental properties of Canberra distance;
- compared both argument orders with the correct result from `cdist(..., metric="canberra")` and explicitly converted floating-point inputs;
- traced the failure to asymmetric dtype handling: the first input retained its integer dtype while the second was converted to `float64`;
- explained how taking the absolute value of the minimum signed int64 overflowed and produced a negative denominator;
- recommended consistent input conversion and regression tests covering both argument orders.

**Outcome:** Merged PR #26492 converted the first input to `float64`, matching the existing handling of the second input, and added a regression test for both argument orders at the int64 limit. The merge closed issue #26486 as completed.

**Attribution:** My contribution was **bug discovery, reproduction, and root-cause analysis**. The code fix was implemented upstream by another contributor.

---

## Technical Context

### Edge betweenness centrality

Edge betweenness centrality measures how frequently an edge lies on shortest paths between vertices. When only a sample of source vertices is used, the computed values need appropriate rescaling so that sampled-source results remain consistent with the intended full-graph interpretation.

PR #5679 corrects this behavior for the directed, unnormalized sampled-source case while preserving existing full-source behavior and API compatibility.

### Multi-seed ego graphs

`ego_graph` computes the neighborhood-induced subgraph around one or more seed vertices. When multiple seeds are processed, offsets are required to identify where the result for one seed ends and the next begins.

PR #5584 improves the high-level Python API by preserving that structural information instead of discarding it, making multi-seed results safer and easier to interpret while maintaining backward compatibility for single-seed usage.

### Bounded GPU simple-cycle enumeration

Simple-cycle enumeration identifies directed cycles in which vertices are not repeated. Unrestricted enumeration can become computationally expensive, making a bounded cycle length particularly useful for production workloads that only need short cycles.

Issue #2462 evolved into support for bounded GPU cycle enumeration with an optional seed-vertex filter. The resulting upstream implementation exposes a `length_bound` and optional `seed_vertices`, enabling applications to keep more of the graph-analysis workflow on GPU rather than falling back to CPU-based NetworkX cycle enumeration.

---

### Numerical stability in pandas

Accurate interval boundaries are important for applications that operate on large integer timestamps, identifiers, and numeric ranges. The pandas issue demonstrates how implicit floating-point conversion can silently corrupt discrete integer boundaries, and why exact-integer code paths and regression tests matter for data correctness.

---

## Open-Source Focus

My open-source interests include:

- Graph AI and graph analytics
- GPU-accelerated data science
- NVIDIA RAPIDS, cuGraph, and cuDF
- scalable graph algorithms
- graph centrality and neighborhood algorithms
- bounded cycle enumeration and graph traversal
- production-quality regression testing
- Python/CUDA interoperability
- cuDF DataFrame concatenation and iterator correctness
- pandas interval handling and numerical precision
- NumPy Unicode string-processing correctness
- NumPy numerical stability for integer timestamp gradients
- SciPy distance metrics and integer-overflow analysis
- reproducible bug reporting and upstream issue triage

---

### Links

- [Merged cuGraph PR #5679 — Edge betweenness scaling](https://github.com/rapidsai/cugraph/pull/5679)
- [cuGraph issue #5358](https://github.com/rapidsai/cugraph/issues/5358)
- [Merged cuGraph PR #5584 — Multi-seed ego graph](https://github.com/rapidsai/cugraph/pull/5584)
- [cuGraph issue #4191](https://github.com/rapidsai/cugraph/issues/4191)
- [cuGraph issue #2462 — Support for simple_cycles](https://github.com/rapidsai/cugraph/issues/2462)
- [Merged cuGraph PR #5644 — C++ simple_cycles](https://github.com/rapidsai/cugraph/pull/5644)
- [Merged cuGraph PR #5669 — C API for simple_cycles](https://github.com/rapidsai/cugraph/pull/5669)
- [NVIDIA RAPIDS cuGraph](https://github.com/rapidsai/cugraph)
- [NVIDIA cuDF issue #24818 — DataFrame concatenation with generators](https://github.com/NVIDIA/cudf/issues/24818)
- [pandas issue #71288 — Large-integer interval precision](https://github.com/pandas-dev/pandas/issues/71288)
- [Merged pandas PR #71457 — Integer-precision fix](https://github.com/pandas-dev/pandas/pull/71457)
- [NumPy issue #33125 — StringDType Unicode stripping](https://github.com/numpy/numpy/issues/33125)
- [Merged NumPy PR #33133 — UTF-8 search-bound fix](https://github.com/numpy/numpy/pull/33133)
- [NumPy issue #33173 — Large integer timestamp gradient precision](https://github.com/numpy/numpy/issues/33173)
- [Merged NumPy PR #33174 — Integer coordinate precision fix](https://github.com/numpy/numpy/pull/33174)
- [SciPy issue #26486 — Negative and asymmetric Canberra distance](https://github.com/scipy/scipy/issues/26486)
- [Merged SciPy PR #26492 — Canberra dtype fix](https://github.com/scipy/scipy/pull/26492)

---

[← Back to Saurav Singla’s main GitHub profile](./README.md)
