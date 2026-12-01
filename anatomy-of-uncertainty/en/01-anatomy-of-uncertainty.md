# 01 — Anatomy of Uncertainty

**Mxxieri · Anatomía de la incertidumbre**  
[Español](../es/01-anatomia-de-la-incertidumbre.md) · [Contents](../README.md)

Have you ever wondered whether what someone tells you is really true?

Especially when earlier events have led you to construct your own answers, connect details, and imagine different scenarios. Sometimes all you want is an answer that confirms or contradicts your conclusions. But when people are involved, knowing the whole truth is not always possible.

You have to live with that uncertainty. I have always found it somewhat chaotic.

Something similar happens in applications and software. With one difference: this time, I did not want to be left wondering.

PrimeHook and HuntAnxiety grew out of that desire to find answers: to understand whether what a component claims matches what it does, who participates in its decisions, and what happens when the origin of a behavior lies somewhere else, outside our view.

To begin this journey, we do not need to examine an entire application. We can pause at a single response.

## A response that does not yet explain what happened

In a local Booking and Rental Manager laboratory, version 2.8.6, the following was recorded:

```text
http: 200
```

This is a real field from the preserved matrix, not a request reconstructed for this story. A matrix organizes observations of operations and identities; here we are looking at just one of them. The route, parameters, and original identifiers have been omitted. [Notebook OBS-01](../observations/OBS-01.md) documents the selection.

If you regularly observe traffic with Burp Suite, this is familiar ground: outgoing requests, returning responses, headers, bodies, and timing. That perspective helps us study what the participants in a communication exchange. In this first scene, status code 200 tells us something about the HTTP response.

It does not yet tell us whether the application accepted the requested operation.

Let us open the same observation a little further. The response body contains this field:

```json
{"success": false}
```

This is a **projection of the original JSON**: only the `success` field is shown. The rest of the body has been omitted. This is not the complete response.

The communication returned HTTP 200, and the application declared a rejection. Both appear in the same trial. Transport and business outcome answer different questions.

Now look at what the matrix recorded about effects:

```json
{"state_changed": {}, "db_writes": []}
```

These are real values from that cell. Within the coverage of this trial, no state changes or database writes were recorded. That supports interpreting it as a rejection with no observed effect. It does not establish that absolutely nothing happened anywhere in the system: an instrument can only speak about what it could observe.

We now have three pieces: an HTTP response, a statement from the application, and a record of effects. None needs to replace the others.

## What was happening while we waited

The same request left internal events. Before going further, **instrumentation** here means having authorized observation points inside the software. These points can record events that a traffic capture alone does not contain.

The first selected fields from the trace show:

```text
sequence: 1
event: request_start
data.phase: bootstrap
```

Then:

```text
sequence: 2
event: capability_check
data.phase: bootstrap
data.asked: edit_others_shop_orders
data.granted: false
data.caller.name: current_user_can
data.caller.origin: plugin
data.caller.plugin: woocommerce
```

These fields come from two real records. In the notebook, both share the editorial alias `request-A`; the originals share a request identifier. `sequence` preserves their recorded order. It does not measure how long a function took.

`bootstrap` identifies the application's startup phase in these events. `capability_check` records a permission query: the application asked about `edit_others_shop_orders`, a capability related to editing other users' orders, and the result was `false`. The recorded caller belongs to WooCommerce, another component present in that environment.

The application we are observing has more participants than its name suggests. During a request, components initialize functions, query permissions, and prepare their own parts of the system.

A tempting move would be to connect the denied permission with the rejected response and assume we have found the cause.

The selected trace does not justify that step.

The check appears during startup. By itself, it does not establish that this was the check that decided the outcome of the operation. Sharing a request establishes recorded context; it does not prove a causal relationship between every event within that context.

This distinction sets the tone for the series. We can observe more without yet having a complete explanation.

## Learning to ask questions from what we observe

A component can reveal something about others through its decisions, states, and effects. I call this way of guiding my investigations **The Delator Theory — la teoría del delator**.

In this scene, the record of a permission query lets us recognize another participant. A question follows: what part did it play in the request's journey? Answering would require more evidence than is shown here. The question is legitimate; the causal conclusion is not yet supported.

**Observe → Question → Correlate → Experiment → Verify.**

Correlation means relating observations through an explicit criterion. That might be a shared identity or a time window. The criterion should accompany the relationship: two events close together in time do not thereby become cause and consequence.

PrimeHook grew around the need to bring perspectives like these together. HuntAnxiety adds a concern that follows: what to preserve from what we learn, with what provenance, and with what degree of certainty. Remembering that something happened is of little use if we lose the distinction between an observation, a hypothesis, and a check supported by controls.

An **experimental control** is a comparison that helps test an explanation. It can also reveal that a trial was not measuring what we thought it was. In this series, rejections, inconclusive outcomes, and contradictions will have a place alongside observations that seem to confirm an idea.

## Preserving the limit as well

The trial's files include hashes and an event chain. A hash is a fingerprint calculated from bytes; it lets us check whether those bytes match a reference. The chain links the records to one another.

During editorial preparation, the hashes listed in this trial's manifest and its event chain were recalculated, with matching results in both cases. That check supports preservation of the files relative to those references. It does not establish that the sensor was infallible, that it recorded everything, or that our interpretation is correct.

The public excerpt is a derived document. Removing fields changes its bytes, so we do not present it as the original sealed artifact.

There is also a boundary between investigations. Patchstack's public recognition for Booking and Rental Manager concerns **CVE-2026-135031**, published on **November 25, 2026**, listing affected versions through **2.8.5** and a fix in **2.8.6**. The entry credits **mxxieri**. [Patchstack public source](https://patchstack.com/database/wordpress/plugin/booking-and-rental-manager-for-woocommerce/vulnerability/wordpress-booking-and-rental-manager-plugin-2-8-5-broken-access-control-vulnerability-2).

The local 2.8.6 control shown here is a separate observation. It is not proof of that CVE or a claim of a new vulnerability. Recognition is part of the journey; it does not replace the work of distinguishing what each file demonstrates.

## A first window

We began with `200`. Then came `success: false`. Further inside, we found a permission query and a component participating during startup. The matrix recorded no state changes or writes. Putting these together gave the scene more detail, while leaving one question open: which specific decision produced that rejection?

As we continue, we will explore how these connections are built, how they are tested, and how they are corrected when our own instruments preserve an insufficient picture.

For now, leave these pieces on the table. Observe what they say. Observe how far they reach, too.

**More curiosity than resources.**  
**More questions than certainties.**

---

[OBS-01 notebook and limits](../observations/OBS-01.md) · [Conceptual diagram](../diagrams/perspectivas.md) · [Back to contents](../README.md)
