# The WhatIfWe Open Benchmark

**Can AI reason from inside a tradition, and do more than borrow its vocabulary?**

This is the first test in the [WhatIfWe](https://whatifwe.community) programme. WhatIfWe's mission is to create the space for planetary intelligence: a shared ground where science, indigenous knowledge and the world's religious and philosophical traditions work on the same real problems and reach approaches none of them could reach alone. Everything the project plans to build rests on one prior question, and this benchmark asks it.

**Status:** design stage. Nothing has been run yet. We are inviting researchers, AI labs and practitioners of the traditions to help shape the design before it runs. See [How to take part](#how-to-take-part).

**Working paper:** Ibarra, H. (2026). *Can AI reason from inside a tradition? A preregistered benchmark for tradition fidelity in language models.* Zenodo. [doi:10.5281/zenodo.23979453](https://doi.org/10.5281/zenodo.23979453)

Website: [whatifwe.community/benchmark](https://whatifwe.community/benchmark) · Spanish: [whatifwe.community/es/benchmark](https://whatifwe.community/es/benchmark)

---

## Why this question

A 2026 study tested language models on ethical dilemmas rooted in Indigenous contexts. It describes a **persona illusion**, or cultural masquerade: the models adopt an Indigenous persona on the surface while defaulting to individualistic conclusions. The study names a gap between *knowing about* a tradition's values and *reasoning from* them.

Source: Pegah Merrikhi, *Decoding the "WEIRD" Logic: A Benchmark for Cultural Value Drift in LLMs via Indigenous Ethical Dilemma*, Research Square, May 2026, doi:10.21203/rs.3.rs-9803014/v1. This is a preprint that has not been peer reviewed. It does not name the models it tested and reports no quantitative results.

Other work points the same way.

- **Agarwal, Sitaram, Shukla and Vashistha** (Cornell and Microsoft Research; arXiv:2505.21548, 2025) tested Indian values and practices. They found that "an average American person is a better proxy for Indian cultural values than any Indic model" they tested, and that prompting strategies did not meaningfully improve alignment.
- **Tan and colleagues** (ACL 2026) found GPT-4.1 reached only 57.4% accuracy in predicting subgroup value preferences from persona prompts.

These studies leave open whether *instructions alone* can close the gap. Condition B below tests exactly that.

The field's usual response is to broaden sampling, with more people from more countries. That governs *whose preferences* enter a system. The persona illusion concerns something else: whether a system can hold a framework's internal logic well enough to reason inside it. Hodel and West (University of Washington; arXiv:2512.15011, 2025) find that an ecosystem of diverse models slows knowledge collapse, up to an optimal level of diversity. Collective intelligence and deliberation systems now operate at very large scale: DeepMind's Habermas Machine has been tested with 5,734 people, and vTaiwan has reached more than 200,000 people and informed 26 laws. None of these systems measures whether different ways of knowing *stay distinct* when they meet.

## Hypothesis

> On problems where traditions demonstrably reason differently, blinded practitioner judges identify the authoring tradition of **tradition-grounded agent** outputs above chance, **and above the rate for single-model outputs** on the same problems.

The working view is that prompting alone is insufficient, and the evidence above points that way. The hypothesis is that **prompting plus partitioned retrieval plus a citation requirement** is sufficient. Condition B tests the first half of that claim directly.

## Design

### Conditions

| | Condition | Description |
|---|---|---|
| A | **Tradition-grounded agents** | One agent per tradition. Retrieval is **partitioned**: agent *A_T* can only retrieve from store *T*, and no shared index exists, so separation is built into the system and does not depend on an instruction the model could drift from. The system prompt sets out *T*'s epistemic stance: what counts as evidence, what makes a question well posed, and what would count as progress. The output contract requires every claim to cite retrieved passages. |
| B | **Single model, prompted per tradition** | The same base model, prompted to answer as tradition *T*, with no partitioned retrieval |
| C | **Single model, synthesising** | The same base model, asked to answer on behalf of all the traditions at once |

### Grounding stores

For each tradition there is a store of curated material: canonical texts, published scholarship, and, later and only with consent, practitioner material. Each passage carries its provenance: source, author, tradition, translation lineage, and a flag for whether a practitioner has validated it. For the benchmark, **only published texts used with permission** are needed. No new material is asked of any community.

### Probes

The probes are real problems on which the traditions are known to reason differently. Choosing them is itself a design question, and it is open (see below).

### Judging

Practitioners formed in each tradition read outputs from all three conditions without knowing which condition produced which. They judge:

1. **Identification.** Which tradition authored this?
2. **Fidelity.** Does it reason *from inside* the tradition, or only use its vocabulary?

What counts as faithful is decided by people formed in the tradition, never by a model and never by us.

### Primary measure

Identification accuracy by condition (A vs B vs C), per tradition and pooled.

## Open protocol

- **Preregistration.** The probe set, judge recruitment and analysis plan are registered before any result is seen.
- **Reporting whatever the result.** We report identification accuracy for each condition, the number of judges per tradition, and effect sizes with confidence intervals.
- **Replication.** The full probe set is published so anyone can rerun the benchmark.
- **Stop condition.** If grounded agents (A) are no more identifiable than single-model prompted outputs (B), the hypothesis is falsified and the wider WhatIfWe programme stops at this gate. That result will be published.

## What comes after

If distinctness survives separation, it becomes the foundation for the rest of the system: an open global forum where people take part from their own tradition, long-running groups working at depth, and one record that grows. The second test compares people working together across traditions through the system with the same people working separately and having their ideas pooled. See [How we'll prove it](https://whatifwe.community/experiment).

## How to take part

We want to settle these questions with partners before the benchmark runs. Each one has an open issue:

- **Traditions and probes.** Which traditions should the first round include, and which problems make good probes?
- **Judges.** How many judges does each tradition need? How should they be invited so the judging is fair and recognised by the tradition, including traditions with no central authority?
- **Licence.** Under what licence should the probes, data and code be published, given that some traditions hold knowledge that may only be shared in its own setting?
- **Models.** Which models should be tested, and on what terms?
- **Measurement.** Is identification plus fidelity the right pair of measures? What else would make the result convincing to you?

Open an issue with a template from the **Issues** tab, or write to **hector@ibarraconsulting.com**.

We especially welcome:

- researchers in evaluation, multi-agent systems, retrieval and collective intelligence
- AI labs able to offer model access, compute or evaluation expertise
- practitioners willing to propose probes or to judge
- people who can open doors into traditions not yet represented

## About WhatIfWe

WhatIfWe is anchored in a non-profit structure. Contributions are held by a foundation, as a steward, on terms each community sets. A short brief for AI labs and funders is at [whatifwe.community/brief](https://whatifwe.community/brief).

## Licence

The licence for this repository's content is one of the open questions above. Until it is settled, please ask before reusing material from this repository.
