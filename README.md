# When is a swarm of agents worth it

Three ways to organise the same verification job, measured against each
other on the same task with the same checks.

The short answer: it depends on where the cost is, and in one regime
the coordination loses outright.

## The task

A five layer evidence pipeline ranks about 16,000 genes as cancer drug
targets. A real defect survived three phases of my own review: the
score renormalised the layer weights over whichever layers a gene
happened to have, so a gene with two layers could outrank a gene with
five. Every single one of the top 20 genes was missing the dependency
layer, and I read that table many times without seeing it.

Both rankings are kept, the broken one and the fixed one, so the checks
can be run against each and the difference measured rather than
asserted.

The verification job is nine judgments drawn from three narrow
specialists plus one cross-check that reads what the others produced:

| Agent | What it asks |
| --- | --- |
| `layer-balance` | Is the top of the list systematically missing a layer the rest of the list has? |
| `controls` | Do the checks fixed before the ranking ran still pass? |
| `card-fidelity` | Do the written reason cards match the table they came from? |
| `cross-check` | Is there one cause behind separate failures? |

Tools return numbers and never a judgment. The judgment is a separate
backend, so the same tool output can be judged by thresholds or by a
model without changing anything else. That separation is what makes the
three orchestrations comparable: they differ only in how the work is
divided, not in what the work is.

## The three orchestrations

- **single pass**: one agent runs all nine judgments in sequence.
- **decomposed**: one thread per specialist. This is the shape most
  multi-agent write-ups describe.
- **flat parallel**: one worker per judgment, ignoring the agent
  boundaries, with the cross-check run after.

## The result

20 repeats per cell. The per-check latency is swept because the answer
turns out to depend entirely on it.

The wall clock figures move by a few percent between runs depending on
what else the machine is doing, so read them as the shape rather than
as constants. The two ceilings, 1.8x and 9x, are arithmetic from the
work split and do not vary.

| ms per check | single pass | decomposed | flat parallel | agent-level speedup | judgment-level speedup |
| --- | --- | --- | --- | --- | --- |
| 0 | 0.006 s | 0.006 s | 0.006 s | **0.97x** | **0.99x** |
| 1 | 0.017 | 0.007 | 0.007 | 2.38x | 2.42x |
| 10 | 0.123 | 0.062 | 0.023 | 1.97x | 5.33x |
| 50 | 0.503 | 0.267 | 0.067 | 1.88x | 7.49x |
| 100 | 0.948 | 0.522 | 0.127 | 1.82x | 7.44x |
| 500 | 4.553 | 2.525 | 0.527 | 1.80x | **8.64x** |

Three things worth saying about this.

**Splitting by agent caps out near 1.8x, and the ceiling is structural.**
The work divides 5, 4, 0 across the three specialists. The critical path
is therefore the busiest one, which does 5 of the 9 judgments, giving a
ceiling of 9/5 = 1.8x no matter how fast the machine is or how many
cores it has. The measurement reaches 1.80x at 500 ms, which is the
ceiling, so the implementation is not the limit. The design is.

**Splitting by judgment reaches 8.6x, because the ceiling is the
judgment count.** Same work, same checks, same results, roughly five
times the throughput, purely from ignoring the agent boundaries when
dispatching. The agent boundaries are useful for deciding what to
check; they are a liability for deciding what to run in parallel.

**When the checks are cheap, coordination is a net loss.** At zero added
latency the checks are arithmetic on a dataframe, a few milliseconds
each, and both parallel forms come in slower than the single pass:
0.97x and 0.99x. The thread pool, the dispatch and the result
collection cost more than the work. This is the regime most people's
verification actually lives in, and it is the case where the honest
recommendation is to not build a swarm at all.

So the condition for coordination paying off is not the number of
agents or the complexity of the task. It is whether the per-judgment
cost is large relative to the dispatch cost, which in practice means
whether each judgment is a model call or a local computation.

## The detection result, which is separate

Speed is not the only axis, and a faster wrong answer is worthless.
Across the Phase 3 fix, critical findings went from **6 before** to
**1 after**, and the one survivor is a genuine residual rather than a
false positive.

One finding appeared only in the decomposed run and not in the single
pass: that two independent checks failing together points at how the
score is constructed rather than at the data. That finding cannot exist
without decomposition, because a single agent producing one flat list
has nothing independent to cross-check. So decomposition buys something
real, it is just not throughput.

## Reproducing

```
python run_experiment.py
```

Writes `results/verification-experiment.json`. The backend defaults to
rules; set `VERIFY_BACKEND=llm` with an API key to judge the same tool
output with a model instead. No GPU, no network in the default path.

## What this is not

It is a single task with nine judgments on one machine. The 1.8x figure
is specific to a 5/4/0 work split and would change with a different
one, though the structural point that the busiest specialist sets the
ceiling does not. The latency sweep is simulated with a sleep rather
than measured against real model calls, so it isolates the
orchestration cost and deliberately does not capture variance in model
response time. Running it against real calls is the obvious next step
and it would cost money I did not spend.
