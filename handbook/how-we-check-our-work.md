# Agreement is not truth

When several AI models give you the same answer, that does not make it true. Models can agree on the same mistake. Language models make research faster, and they also make it possible to be wrong faster, with confidence. So we grade every claim against its source before a client sees it, and the step that writes a claim never grades it.

We learned this from our clients, twice.

## What happened

In 2025 a client read an early delivery from our AI-assisted research pipeline. They found statistics that did not exist, generic sources, and invented data. They told us plainly, and they were right. Later that year, a public-sector team trying Signals found that a large share of the signals it produced pointed to things that did not exist. It also missed the academic literature, where new work often appears first.

Neither was a small error. Both came from one assumption: that a well-written signal with a citation is true. It is not.

## What we changed

**Every claim gets a grade.** We grade each signal on a five-step scale before it reaches a client:

| Grade | Meaning |
| --- | --- |
| 5 Grounded | The source exists and says what we claim. |
| 4 Speculative | The source exists; the claim reads beyond it. |
| 3 Indicative | A pattern across sources, not one statement. |
| 2 Dubious | The source is weak or does not clearly support the claim. |
| 1 Fabricated | We cannot find the source, or it does not say this. |

Fabricated signals do not ship. Dubious ones ship only with a label.

**We say convergence, not confidence.** When several models agree, we no longer call it "confidence". We call it **convergence**, because models can agree on the same mistake.

**Demos and deliveries are different products.** A quick demo shows what the pipeline does, without full verification, and says so. A paid delivery is fully verified. We never let a demo pass as a delivery.

**Local context needs local sources.** When research is for a specific country or region, every signal needs at least one local source. The team checks it with the client before sharing.

**Writing and checking are separate steps.** The step that writes signals does not search the web. A separate verification step does the searching and grades what came back. One step cannot grade its own work.

## The rule behind it

A client who tells us our work is wrong gives us the most useful feedback we will get that month. We answer with a change to the pipeline, not an apology. Both clients above stayed in contact after we fixed it.

This is the [needed twice](lanes-and-seams.md#needed-twice) rule in practice. The first complaint gave us the grading scale. The second came from a trial that ran without full verification. It showed that a client reads a demo as our work all the same.

The research line that keeps our public hubs current is described in [How we keep our research current](https://www.envisioning.com/research/method). The methods behind our client work are in [How we do foresight](https://www.envisioning.com/how#foresight).
