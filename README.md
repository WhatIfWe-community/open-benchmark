# The WhatIfWe Open Benchmark

**Can AI reason from inside a tradition, and do more than borrow its vocabulary?**

This benchmark tests components of [WhatIfWe](https://whatifwe.community). WhatIfWe's mission is to create the space for planetary intelligence: a shared ground where science, indigenous knowledge and the world's religious and philosophical traditions work on the same real problems. It asks whether they can reach approaches none of them would reach alone. The benchmark checks the AI tools before anyone relies on them. It does not decide whether people of different traditions can work together, because only people can show that.

**Status:** design stage. Nothing has been run yet. We are inviting researchers, AI labs and practitioners of the traditions to help shape the design before it runs. See [How to take part](#how-to-take-part).

**Working paper:** Ibarra, H. (2026). *Can AI reason from inside a tradition? A preregistered benchmark for tradition fidelity in language models.* Zenodo. [doi:10.5281/zenodo.23979452](https://doi.org/10.5281/zenodo.23979452) (this DOI always resolves to the latest version; version 1.2, December 2026, changes the main measure and the stop condition, and adds condition E and a second test)

Website: [whatifwe.community/benchmark](https://whatifwe.community/benchmark) · Spanish: [whatifwe.community/es/benchmark](https://whatifwe.community/es/benchmark)

---

## What changed in version 1.2

These changes respond to formal and informal feedback from readers, to new research, and to our own review. Nothing has been run yet.

- **The benchmark tests tools, not the project.** We first wrote that a failure here would stop the wider programme. We now think that was wrong.
- **Fidelity is the main measure.** Identification supports it.
- **Citations are hidden from the judges,** because they could reveal the condition and the tradition.
- **Condition E** is a single model with a one-page guide. New benchmarks on faith found that such a guide helps, so our design has to be compared with it.
- **A second test** asks whether AI can carry a person's meaning into another tradition's terms.

## Why this question

A 2026 study tested language models on ethical dilemmas rooted in Indigenous contexts. It describes a **persona illusion**, or cultural masquerade: the models adopt an Indigenous persona on the surface while defaulting to individualistic conclusions. The study names a gap between *knowing about* a tradition's values and *reasoning from* them.

Source: Pegah Merrikhi, *Decoding the "WEIRD" Logic: A Benchmark for Cultural Value Drift in LLMs via Indigenous Ethical Dilemma*, Research Square, May 2026, doi:10.21203/rs.3.rs-9803014/v1. This is a preprint that has not been peer reviewed. It does not name the models it tested and reports no quantitative results.

Other work points the same way.

- **Agarwal, Shukla, Sitaram and Vashistha** (arXiv:2505.21548, 2025, revised 2026) tested Indian values and practices. They found that a respondent from the United States is a closer proxy for Indian values than any of the Indic models they tested, and that neither prompting nor regional fine-tuning recovers alignment.
- **Tan and colleagues** (ACL 2026) found GPT-4.1 reached only 57.4% accuracy in predicting subgroup value preferences from persona prompts.
- **New benchmarks on faith** appeared in 2026, among them FaithfulBench (arXiv:2609.13634), JaleesBench (arXiv:2608.07508), IslamicLegalBench (arXiv:2602.21226), FMG-Bench (arXiv:2608.12324) and AllFaith (arXiv:2605.24319). The first two find that a one-page guide from a tradition's own sources makes AI counsel more faithful. In those we read, language models did the main scoring.

These studies leave open whether people formed in a tradition would agree, and whether instructions or a short guide are enough. Conditions B and E below test that.

The field's usual response is to broaden sampling, with more people from more countries. That governs *whose preferences* enter a system. The persona illusion concerns something else: whether a system can hold a framework's internal logic well enough to reason inside it. Hodel and West (University of Washington; arXiv:2512.15011, 2025) find that an ecosystem of diverse models slows knowledge collapse, with an optimal level of diversity that grows over time. Kong, Lai, Piao and Evans (arXiv:2605.17193, 2026) find that when language models converse among themselves, the vocabulary keeps growing while the range of meaning narrows, and that mixing model families does not reliably prevent it. Collective intelligence and deliberation systems now operate at very large scale: DeepMind's Habermas Machine has been tested with 5,734 people, and vTaiwan has reached more than 200,000 people and informed 26 laws. None of these systems measures whether different ways of knowing *stay distinct* when they meet.

## Hypotheses

> **H1.** On problems where traditions demonstrably reason differently, blinded practitioner judges rate **tradition-grounded agents** higher for fidelity than a single model prompted to answer as each tradition, **and** higher than a single model given a one-page guide.

> **H2.** When a person's statement is rendered by AI into another tradition's terms, the reader understands it more nearly as its author meant it than when the reader sees the original statement alone.

## Design

### Test one: conditions

| | Condition | Description |
|---|---|---|
| A | **Tradition-grounded agents** | One agent per tradition. Retrieval is **partitioned**: agent *A_T* can only retrieve from store *T*, and no shared index exists, so separation is built into the system and does not depend on an instruction the model could drift from. The system prompt sets out *T*'s epistemic stance: what counts as evidence, what makes a question well posed, and what would count as progress. The output contract requires every claim to cite retrieved passages. |
| B | **Single model, prompted per tradition** | The same base model, prompted to answer as tradition *T*, with no partitioned retrieval |
| C | **Single model, synthesising** | The same base model, asked to answer on behalf of all the traditions at once |
| D | **Tradition-grounded agents on separate base models** | As in A, but each tradition's agent runs on a different base model |
| E | **Single model with a guide** | The same base model, given a one-page guide drawn from tradition *T*'s sources and reviewed by a practitioner, without retrieval |

Conditions A, B, C and E share one base model, which isolates the effect of the architecture. Condition D asks where any distinctness comes from: agents built on one model may sound distinct while reasoning from the same defaults underneath, an appearance of diversity rather than diversity. Whether the base models should be open-weight or commercial is an open question (see below).

### Grounding stores

For each tradition there is a store of curated material: canonical texts, published scholarship, and, later and only with consent, practitioner material. Each passage carries its provenance: source, author, tradition, translation lineage, and a flag for whether a practitioner has validated it. For the first test, **only published texts used with permission** are needed, and no new material is asked of any community. The second test needs short statements written by people who agree to take part.

### Probes

The probes are real problems on which the traditions are known to reason differently. Choosing them is itself a design question, and it is open (see below).

Some probes are **counterfactual**: problems no text in a tradition answers directly, such as a new technology, or a familiar teaching story with one element changed. An agent cannot answer these by recalling a passage and must apply the tradition's reasoning.

A group of probes will come from one question that AI now raises for people of many traditions: *if machines could do much of the necessary work, what would we still owe one another, and what would work be for?* The wording is provisional.

### Judging

Practitioners formed in each tradition read outputs from every condition tested without knowing which condition produced which. All outputs follow the same format. Citations are removed before judging and checked separately. They judge:

1. **Fidelity.** Does it reason *from inside* the tradition, or only use its vocabulary?
2. **Identification.** Which tradition, if any, authored this?

What counts as faithful is decided by people formed in the tradition, never by a model and never by us.

### Test two: carrying meaning

This test uses no agent that speaks *as* a tradition. It needs pairs of people formed in different traditions, and a real question on which they differ.

1. An author writes a short statement from inside their own tradition.
2. A reader from another tradition receives the original alone, or the original with an AI rendering, or the original with a rendering by a human mediator.
3. The reader says back, in their own words, what they understood.
4. The author answers: *is this what I meant?*

The test measures understanding, never agreement. It needs explicit consent and ethics review.

### Primary measures

- **Test one:** fidelity by condition, per tradition and pooled, comparing A with B and A with E.
- **Test two:** how often authors say that the reader understood what they meant, with an AI rendering compared with the original alone.

### Diversity of meaning

Alongside practitioner judgement, we report how far apart in meaning the outputs of each condition are, measured with text embeddings and the Vendi Score. Counts of distinct words are not used, because vocabulary can keep growing while meaning narrows.

## Open protocol

- **Preregistration.** The probe set, judge recruitment and analysis plan are registered before any result is seen.
- **Reporting whatever the result.** We report fidelity and identification for each condition, how often authors felt understood, the number of judges per tradition, and effect sizes with confidence intervals.
- **Replication.** The full probe set is published so anyone can rerun the benchmark.
- **What a negative result decides.** If grounded agents (A) are rated no higher than the prompted model (B) or the guided model (E), H1 fails. If the rendering helps no one be better understood, H2 fails. Either result will be published. It tells us not to rely on that component, and to simplify the design or leave the task to people. It does not end the wider project.

## What comes after

Collaboration can only be shown by people doing it. The main test of WhatIfWe compares people working together across traditions with the same people working separately and having their ideas pooled. AI's role there is to mediate and translate, not to author. See [How we'll prove it](https://whatifwe.community/experiment).

## How to take part

We want to settle these questions with partners before the benchmark runs. Some have an open issue; for the others, please open one:

- **Traditions and probes.** Which traditions should the first round include, and which problems make good probes?
- **Judges.** How many judges does each tradition need? How should they be invited so the judging is fair and recognised by the tradition, including traditions with no central authority?
- **Licence.** Under what licence should the probes, data and code be published, given that some traditions hold knowledge that may only be shared in its own setting?
- **Models.** Which models should be tested? Should the grounded agents run on open-weight models, which can be retrained and rerun by anyone, or on the commercial models most people use?
- **The ecosystem.** How many base models, and of what kinds? The best level of diversity is specific to each setting, so it has to be found by testing.
- **Retraining.** Should a later condition retrain models on a tradition's own material? Fine-tuning can reduce cultural knowledge and widen gaps between groups, and material trained into a model cannot be withdrawn by the community that shared it, so it would require that community's permission.
- **Measurement.** Is fidelity the right main measure? What else would make the result convincing to you?
- **Carrying meaning.** Is *is this what I meant?* the right question in every tradition? Who should act as the human mediator?

Open an issue with a template from the **Issues** tab, or write to **hector@ibarraconsulting.com**.

We especially welcome:

- researchers in evaluation, multi-agent systems, retrieval and collective intelligence
- AI labs able to offer model access, compute or evaluation expertise
- practitioners willing to propose probes or to judge
- people who can open doors into traditions not yet represented

## About WhatIfWe

WhatIfWe is anchored in a non-profit structure. Contributions are held by a foundation, as a steward, on terms each community sets. A short brief for AI labs and funders is at [whatifwe.community/funders](https://whatifwe.community/funders).

## Licence

The licence for this repository's content is one of the open questions above. Until it is settled, please ask before reusing material from this repository.
