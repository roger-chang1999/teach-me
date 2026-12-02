# Example session (condensed)

A real session, translated to English and shortened. The learner was strong in computer vision and federated learning, and the goal was "transformer → GPT → tokens → LLM inference → vLLM plugins → prefill/decode disaggregation". Use it to calibrate format, lesson density, and grading strictness. Don't copy the content.

## Claim list agreed at setup

| ID | Line | Claim |
|---|---|---|
| H1 | L1 | Explain self-attention Q/K/V with a worked example, and why we divide by √d |
| H2 | L1 | Explain a transformer block (multi-head, FFN, residual, LayerNorm, positional encoding) |
| H3 | L1 | Explain GPT = decoder-only + causal mask + next-token prediction, and how autoregressive generation works |
| H4 | L1 | Explain tokens / BPE and why token counts differ by language |
| H5 | L2 | Explain prefill vs decode and the KV cache, and estimate KV-cache memory |
| H6 | L2 | Explain vLLM core (PagedAttention, continuous batching) and its plugin system (entry points) |
| H7 | L2 | Explain PD disaggregation: why, how KV is transferred, cost, when to use it |

## Lesson excerpt: worked example style (H1)

> "The cat sat on the mat because **it** was tired." What does *it* refer to?
>
> Suppose `Q(it) = [1, 0]`, with keys and values:
>
> | token | K | V |
> |---|---|---|
> | cat | [2, 0] | [1, 0] |
> | mat | [0, 2] | [0, 1] |
> | on | [0.5, 0.5] | [0, 0] |
>
> 1. dot products: 2, 0, 0.5 → 2. ÷√2: 1.41, 0, 0.35 → 3. softmax: 0.63, 0.15, 0.22 → 4. weighted V: [0.63, 0.15]. Most of *cat*'s information has flowed into *it*.

Every step can be checked by hand. The formula comes only *after* this.

## Grill excerpt (H1): the layered question types

- **Q1 (why)**: Why are K and V separate vectors? What breaks if one vector does both jobs?
- **Q2 (apply)**: Without ÷√d, do the weights get sharper or flatter? If d = 4096, what happens to the softmax and to training?
- **Q3 (blind spot)**: Does *it* attend most strongly to itself? Why?
- Plus: "What's your background: matrix multiplication, softmax, PyTorch?"

## Grading excerpt: strictness calibration

| Q | Verdict | Explanation |
|---|---|---|
| Q1 | 🟡 | You described each role correctly, but the question asked **why separate them**: "what makes me easy to find" (K) is not "what I should contribute" (V). Also, QKᵀ is an n×n **score** matrix, not a feature matrix. |
| Q2 | 🟢 mostly | Saturation and vanishing gradients: correct. Missing: (1) the weights get **sharper**, approaching one-hot; (2) why √d exactly: q·k sums d unit-variance terms, so its variance is d. |
| Q3 | 🟢 good doubt | You noticed Wq ≠ Wk. That's the key. Answer: **not necessarily**. x·Wq·Wkᵀ·xᵀ can be small or negative. If Q = K, the self-score would be ‖q‖² ≥ 0, which pushes the model to look at itself. That's another reason Q and K are separate. |

## A major misconception and its re-test (H5)

Lesson 5 taught the roofline: prefill is compute-bound, decode is memory-bound. In the grill, the learner wrote:

> "Prefill is memory-bound, and decode is compute-bound because of the KV cache."

The grade was ❌ **reversed**. The re-teach did **not** repeat the lesson. It used a new angle, "who shares the weight read?":

```
Prefill: read W (14GB) once → multiply 2000 tokens → ~2000 FLOP/byte → compute-bound
Decode:  read W (14GB) once → multiply 1 token     → ~1 FLOP/byte    → memory-bound
```

| Read | Shared across the batch? | Consequence |
|---|---|---|
| weights | ✅ | larger batch → higher intensity |
| KV cache | ❌ only its own query reads it | attention stays ~1 FLOP/byte regardless of batch |

Then the re-test, with **new numbers**:

- **R1**: Fill in: prefill is ___-bound because ___; decode is ___-bound because ___; batching helps which one, and which part of it?
- **R2**: Batch 64, 1000-token contexts, LLaMA-2-7B on A100: bytes read per step, step time, throughput, and the speedup over batch 1. Why isn't it 64×? (Answer: 14 + 32 = 46 GB → 23 ms → ≈2780 tok/s → ≈19.5×, because KV reads are not shared.)
- **R3**: With only one GPU, how do you stop a 32k prompt from freezing 30 decoding users for about 4 s? What does it cost? (The learner reinvented chunked prefill but missed the main cost: the long request's own TTFT grows.)

The learner passed R1 and R2, so H5 moved to `confirmed`, with a note on the missed cost in R3.

## Cross-claim weakness

The learner treated "prefill = compute-bound" as a fixed rule. With N = 50 tokens (prefix-cache hit), prefill is memory-bound (≈7 ms, one weight read), and they missed this twice (R5, Q24b). It was recorded as **W1** and re-tested at the end:

> **W1 re-test**: LLaMA-3-8B (16 GB) on A100: above what N does prefill become compute-bound? How long does prefill take at that N?
> Answer: N ≈ 157, ≈ 8 ms. Passed → W1 closed.

## Breaking a mechanism down with a lab (H6)

The learner said: "I don't understand Python entry points." The response:
1. The problem: the host can't `import` plugins it has never heard of. The analogy is a socket name versus a plug.
2. The plugin's `pyproject.toml` declares `[project.entry-points."mini_vllm.general_plugins"]`.
3. `pip install` writes this into `site-packages/<pkg>.dist-info/entry_points.txt`, which acts like a phone book.
4. The host calls `importlib.metadata.entry_points(group=...)`, then `ep.load()`, then calls the loaded function.
5. A **runnable lab** (`labs/01_entry_points/`, with `mini_vllm` and `my_plugin`) was built and run three ways: default, with a fake device env var, and with a `VLLM_PLUGINS` allow-list. The real output was shown to the learner.

The learner answered the plugin-design question fully afterwards.

## Log entry example (note, after the re-test)

```markdown
| Q20b bottleneck | "prefill memory-bound, decode compute-bound because of KV cache" | ❌ **reversed** | Prefill: N tokens share one weight read → compute-bound. Decode: 1 token per step, KV reads unshared → memory-bound. |

## Update (2026-12-02): re-test R1–R3
| R2 | 46 GB → 23 ms → 2783 tok/s → 19.5×, KV not shared | 🟢 | transfer with new numbers |
**H5 → `confirmed`**
```

## Wrap-up table example

| Claim | Status | Misconceptions caught and fixed |
|---|---|---|
| H1 | confirmed | confused N (tokens) with d (dims) |
| H5 | confirmed | compute- vs memory-bound reversed; KV reads assumed shared |
| H6 | confirmed | prompt and output KV assumed stored separately; prefix caching assumed to help TPOT (it helps TTFT) |

Open: W2 unit conversions (GB vs GB/s).
