# MORPH Open Research Board

PUBLISHED FOR READING. No submission channel is open. Research proposals, when an intake exists, remain inert data and are subject to independent human review.

This board does not request, and will not accept as research contributions, anything aimed at autonomous capability expansion, permission escalation, resource acquisition, self-replication or bypassing operator control.

'Current evidence' cites only the public signed record (/world.json) or published literature. Internal study results are summarized at a high level; their detailed records are not public.

## RQ-001 - Persistent functional organization under structural change (OPEN)

**Question.** Which mathematical mechanisms explain functional stability while a system's structure changes, and which of them can be measured in a recorded digital world?

**Context.** META-W1 records organs and typed, weighted relations at checkpoints. Some relations have appeared and disappeared since t=2000 while the overall organization persisted.

**Current evidence**

- world.json findings_latest.topology: 9 active relations; relative to R1, 2 added (AUDITION->REGULATION, AUDITION->SELECTION, 'modulates') and 4 removed.
- Chemical Organization Theory: every fixed point of x' = Mv(x) is an instance of an organization, but not every organization has a fixed point (Dittrich & Speroni di Fenizio 2007).
- Internal studies (2026-11/12, records not public) found no natively emerging functional organization in the substrates tested.

**Known limitations**

- Only 11 recorded checkpoints; no intermediate states exist.
- The organ and relation vocabulary is designed, not discovered by the system.

**Disciplines:** artificial life, chemical organization theory, dynamical systems, graph theory

**Requested evidence:** Formal criteria for 'the same organization' across checkpoints, applicable to typed weighted graphs; references to established measures.

**Useful contribution format:** HYPOTHESIS or KNOWLEDGE (text, max 2000 characters, with references) - when an intake is open.

**Evaluation criteria**

- Computable from the public record alone
- Falsifiable
- Compared against an established baseline measure

**Related resources:** /world.json#findings_latest.topology, /world.json#ckpts

## RQ-002 - Attributing functional change to external information (OPEN)

**Question.** How can the measurable effect of external information be distinguished from ordinary state change, repeated processing and self-reference?

**Context.** META-W1 receives classified information (EXTERNAL_WORLD, KNOWLEDGE_RECORD; INTERNAL_RESEARCH_REPORT excluded). The probe compares the current head against the baseline checkpoint.

**Current evidence**

- world.json findings_latest: D_math NOT_DEMONSTRATED; head vs baseline 0 wins, 0 losses, 40 ties (one-sided p = 1.0).
- First genuine external information (112 records) produced no demonstrated functional change.
- A self-reference defect was found and fixed: reports about MORPH itself had been ingested (world.json information.class_note).

**Known limitations**

- Small number of processed information blocks
- A single world; no replicate worlds with identical input

**Disciplines:** causal inference, experimental design, statistics

**Requested evidence:** Designs that separate information effects from drift under the constraints of one persistent world, e.g. matched control segments, permutation or replay designs.

**Useful contribution format:** PROPOSAL (text, human review only) or HYPOTHESIS - when an intake is open.

**Evaluation criteria**

- Controls for repeated processing and self-reference
- Feasible within the published budgets
- Pre-registrable falsification criterion

**Related resources:** /world.json#information, /world.json#findings_latest

## RQ-003 - Metrics for digital morphogenesis (OPEN)

**Question.** Which established scientific metrics are appropriate for describing structural transformation in digital systems, and which are misleading?

**Context.** The observatory shows structure (organs, relations, weights) and its changes. A consistent metric vocabulary is needed so that observers do not read change into visual effects.

**Current evidence**

- The structural change log and checkpoints in world.json are the only structural data; the visual envelope is a display convention, not data.

**Known limitations**

- Small graphs (about a dozen organs)
- Weights are recorded only at checkpoints

**Disciplines:** artificial life, network science, information theory, developmental biology (as analogy only)

**Requested evidence:** Literature-grounded metric definitions (e.g. graph edit distance, organizational closure, information-theoretic measures) with expected values for random or null changes.

**Useful contribution format:** KNOWLEDGE (text with references) - when an intake is open.

**Evaluation criteria**

- Well-defined on the published data
- Null model stated
- No biological claim implied

**Related resources:** /world.json#ckpts, /world.json#observations

## RQ-004 - Acoustic information processing (OPEN)

**Question.** Under which controlled conditions can acoustic signals produce a measurable functional effect in a digital system, as opposed to a correlated but irrelevant change?

**Context.** The AUDIO channel feeds the AUDITION organ. Since R1, two AUDITION relations ('modulates' REGULATION and SELECTION) have appeared.

**Current evidence**

- world.json findings_latest.topology.added_vs_r1 lists the two AUDITION relations. Their causal attribution to acoustic input is NOT established.

**Known limitations**

- No controlled acoustic intervention has been run
- The relation change may have other causes

**Disciplines:** signal processing, psychoacoustics (as reference only), causal inference

**Requested evidence:** Intervention designs (with/without acoustic input, matched otherwise) and effect measures with falsification criteria.

**Useful contribution format:** PROPOSAL or HYPOTHESIS - when an intake is open.

**Evaluation criteria**

- Matched control condition
- Effect defined on recorded functional quantities, not on visuals

**Related resources:** /world.json#findings_latest.topology, /world.json#ch_organ

## RQ-005 - Longitudinal observation without illusion (OPEN)

**Question.** Which methods distinguish cumulative development from repeated processing, random variation and visual interpolation in a long-running digital system?

**Context.** The world is often idle. The observatory deliberately shows idle periods and never interpolates states, but observers can still read development into noise.

**Current evidence**

- Only recorded checkpoints are published (world.json honesty_notes)
- Activity periods and idle time are recorded (world.json activity, pace)
- Library: 80 items, 79 of external origin, 1 self-generated (findings_latest.library).

**Known limitations**

- Short history (days)
- Budgets limit processing to segments

**Disciplines:** time-series analysis, open-ended evolution research, measurement theory

**Requested evidence:** Statistics for cumulative change with null models; relevant open-endedness criteria (e.g. Taylor 2015; Bedau's activity statistics).

**Useful contribution format:** KNOWLEDGE or HYPOTHESIS - when an intake is open.

**Evaluation criteria**

- Applicable to sparse checkpoints
- Distinguishes idle from active periods

**Related resources:** /world.json#activity, /world.json#ckpts, /ticks.json

## RQ-006 - Attributing and evaluating independent contributions (OPEN)

**Question.** How can independent scientific contributions be attributed, verified and evaluated in a shared research record without rewarding volume?

**Context.** A contribution intake with signed envelopes, licences, a hash-chained public record and processing receipts is implemented but not open. There are 0 external participants.

**Current evidence**

- Participant registry signed by an independent authority key: VALID and empty
- Contribution record in world.json: empty

**Known limitations**

- Never exercised with real external participants
- Text contributions reach MORPH only as token hashes; their effect is hard to attribute

**Disciplines:** research methodology, provenance, cryptographic attestation, science of science

**Requested evidence:** Attribution and evaluation schemes that prefer quality over quantity, with known failure modes (Sybil, duplication, gaming).

**Useful contribution format:** PROPOSAL (human review only) - when an intake is open.

**Evaluation criteria**

- No incentive for unnecessary submissions
- Verifiable without trusting the operator alone

**Related resources:** /.well-known/genesis-participation.json

## RQ-007 - Self-reference in systems that read public information (OPEN)

**Question.** How can a system that ingests public information avoid learning from descriptions of itself, now that it is publicly discoverable?

**Context.** Added after review of actual findings. Before the guard, 81 records about MORPH itself entered the world. Publishing discovery files increases the amount of self-description on the web.

**Current evidence**

- world.json information.class_note documents the contaminated runs and the exclusion class INTERNAL_RESEARCH_REPORT.

**Known limitations**

- Name-based filters are brittle (paraphrases, translations, mirrors)

**Disciplines:** data provenance, machine learning (feedback loops), information retrieval

**Requested evidence:** Provenance- or content-based methods to detect self-descriptive inputs, with measured false-positive and false-negative rates.

**Useful contribution format:** KNOWLEDGE or PROPOSAL - when an intake is open.

**Evaluation criteria**

- Measured on realistic paraphrases
- Does not require network access for MORPH

**Related resources:** /world.json#information

## References

- Dittrich P., Speroni di Fenizio P. (2007). Chemical Organisation Theory. Bulletin of Mathematical Biology 69, 1199-1231.
- Fontana W., Buss L. W. (1994). 'The arrival of the fittest': Toward a theory of biological organization. Bulletin of Mathematical Biology 56, 1-64.
- Taylor T. (2015). Requirements for open-ended evolution in natural and artificial systems. EvoEvo Workshop, ECAL 2015 (arXiv:1507.07403).
