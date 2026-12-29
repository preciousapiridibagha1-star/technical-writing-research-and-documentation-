# 01. Defining AGI and comparing it with current AI

**Research snapshot:** 29 December 2026  
**Status:** Foundational desk-research draft  
**Related documents:** [Research overview](README.md) · [Development pathways](02-pathways-towards-agi.md) · [Evidence ledger](05-evidence-ledger-and-research-agenda.md)

## 1. Why the definition matters

Claims that AGI is close, already present, or still far away cannot be evaluated until the target is specified. A system may outperform people in mathematics, coding or language while remaining unreliable at other tasks. Another definition may focus on whether it can carry out most economically valuable work. These definitions describe overlapping but different thresholds.

The term is also used in public debate to mean several things: human-level general intelligence, highly capable autonomous agents, systems that can automate a broad range of jobs, or intelligence that substantially exceeds human abilities. These should not be treated as interchangeable.

A useful definition should make it possible to ask: what can the system do, across how many domains, at what level of performance, under what conditions, with what reliability, and with how much human direction?

## 2. A working definition

For this project, AGI means an AI system, or integrated system, with broad cognitive versatility to learn, reason, plan and perform a wide range of substantially different tasks at a level comparable to a capable adult human, including on unfamiliar tasks, with robust rather than merely isolated performance.

This definition is provisional. It is designed to make the research testable, not to settle the wider debate.

The definition has five practical elements:

1. **Breadth:** capability across substantially different domains, not merely many variations of one task.
2. **Depth:** performance at a meaningful level of competence, not superficial completion.
3. **Transfer:** ability to apply learning to unfamiliar problems, environments and instructions.
4. **Reliability:** performance that is robust across ordinary variation, errors and changing context.
5. **Adaptability:** ability to plan, learn or revise strategies when circumstances change.

The system does not have to copy the human brain or use the same internal mechanisms as a person. The definition does not require consciousness. Physical embodiment is relevant to some definitions and economic tasks, but is not required for every cognitive definition of AGI.

## 3. Definitions used by important organisations and researchers

| Source | How the source frames AGI | What the framing emphasises | Important limitation |
|---|---|---|---|
| OpenAI Charter | Highly autonomous systems that outperform humans at most economically valuable work | Economic task performance and autonomy | A company mission definition; not a universal scientific standard |
| Morris et al. (ICML 2024) | A staged framework for classifying AGI and precursors through performance, generality and autonomy | Measuring progress across dimensions rather than using one binary threshold | A framework for operationalisation, not a universally adopted certification test |
| Hendrycks et al. (2025 preprint) | Proposes matching the cognitive versatility and proficiency of a well-educated adult | Broad cognitive domains and psychometric measurement | A proposed research framework; it is not a settled consensus definition |
| International AI Safety Report (2026) | Focuses primarily on general-purpose AI: systems that can perform many kinds of tasks | Broad task applicability and current capabilities | General-purpose AI is not automatically AGI |

Sources: [OpenAI Charter](https://openai.com/charter/); [Morris et al., Proceedings of Machine Learning Research](https://proceedings.mlr.press/v235/morris24b.html); [Hendrycks et al., A Definition of AGI](https://arxiv.org/abs/2510.18212); [International AI Safety Report 2026](https://internationalaisafetyreport.org/publication/international-ai-safety-report-2026).

These definitions should be read as different operational choices. OpenAI's formulation gives economic usefulness and autonomy a prominent role. Morris and colleagues recommend separating breadth and depth of capability and considering autonomy explicitly. Hendrycks and colleagues propose a framework based on cognitive domains. The International AI Safety Report mainly assesses general-purpose AI capabilities and risks rather than declaring that a particular system has crossed an AGI threshold.

## 4. Distinguishing the main terms

### Artificial intelligence (AI)

The broad field of creating computational systems that perform tasks associated with perception, prediction, language, reasoning, decision support, learning or action. AI includes highly specialised systems and more flexible models.

### Narrow or specialised AI

A system designed or deployed for a relatively bounded task or domain. It may exceed human performance within that scope without being generally capable. High performance in one narrow domain is not evidence of AGI.

### General-purpose AI (GPAI)

A model or system that can be adapted to a wide range of tasks. General-purpose systems may process text, images, audio or video, write code, answer questions, and support work in multiple domains. This breadth is important, but it does not prove consistent human-level competence across the full range of cognitive tasks.

The 2026 International AI Safety Report describes general-purpose systems as capable of a wide range of well-scoped tasks, while also documenting uneven performance, hallucinations, difficulty with long-term planning and limitations in dynamic real-world settings.

### Frontier AI

A practical term for highly capable systems at or near the current technological frontier. It describes a position in the state of development, not a guarantee of general intelligence or a fixed AGI threshold.

### AI agent

A system configured to pursue an objective through multiple steps, often by using tools, software interfaces or external services. An agent can have substantial autonomy within a narrow task without possessing broad general intelligence. Autonomy is about how independently a system acts; generality is about how widely it can perform.

### Artificial general intelligence (AGI)

A proposed level or class of AI with broad, robust cognitive competence across many domains. Its exact threshold remains contested.

### Artificial superintelligence (ASI)

A hypothetical system or class of systems that substantially exceeds the best human capabilities across a broad range of important domains. ASI is not a synonym for AGI. A system could reach some definition of AGI without being superintelligent.

## 5. AGI is better assessed across separate dimensions

The project will avoid treating AGI as a single benchmark score. The following dimensions should be examined separately.

| Dimension | Research question |
|---|---|
| Generality | How many genuinely different tasks and domains can the system handle? |
| Performance | How well does it perform relative to competent humans and relevant professional standards? |
| Transfer | Can it solve unfamiliar tasks rather than repeat patterns represented in training or evaluation data? |
| Reliability | Does it perform consistently, recover from errors and communicate uncertainty? |
| Long-horizon planning | Can it maintain a coherent objective through many steps and unexpected obstacles? |
| Learning and memory | Can it acquire and retain useful new knowledge without repeated retraining or extensive external scaffolding? |
| Autonomy | How much direction, approval and monitoring does it require? |
| World interaction | Can it act safely and effectively in digital and, where relevant, physical environments? |
| Economic usefulness | Can it complete real work to the required quality, cost, speed and accountability standard? |

These dimensions should not be collapsed. High autonomy does not establish generality. Benchmark excellence does not establish real-world reliability. Economic capability does not establish consciousness. A system's performance can also differ depending on tools, context, compute and human assistance.

## 6. How today's systems compare

The International AI Safety Report 2026 documents substantial advances in general-purpose AI. Leading systems can perform tasks across language, code, image and video generation, mathematics and scientific assistance. It also reports that leading models have achieved gold-medal-level performance on some International Mathematical Olympiad questions and that coding agents can complete certain software tasks with limited human oversight.

However, the same report describes a persistent pattern of **jagged capabilities**: strong performance on difficult evaluations can coexist with failure on tasks that appear simple. Examples include counting objects in images, reasoning about physical space, recovering from errors during long workflows, and maintaining a coherent plan over extended tasks. Systems may also produce false information and perform less well in languages that are less represented in their training data.

The report also notes that current agents cannot yet complete the range of complex tasks and long-term planning required to fully automate many jobs. These findings are important because general competence requires more than impressive isolated demonstrations.

The 2026 Stanford AI Index provides another illustration. It reports that leading systems reached 50.6% on an analog-clock benchmark compared with a human baseline of about 90%, while computer-use agents reached 66.3% on OSWorld against a 72.35% human baseline. It also reports that robots succeeded in only 12% of real household tasks in the cited evaluation. These are particular tests, not universal measures of intelligence, but they show why capability should be assessed across different task types. [Stanford AI Index 2026 — Technical Performance](https://hai.stanford.edu/ai-index/2026-ai-index-report/technical-performance).

### Interim assessment

Today's leading systems are already general-purpose in an important practical sense: they can be applied to many kinds of tasks. They are also increasingly agentic when equipped with tools and workflows. But these descriptions do not settle whether any system meets a robust, human-comparable AGI definition.

Under the provisional definition used in this project, the available public evidence does not establish that current systems consistently combine broad cognitive versatility, reliable transfer, sustained planning, adaptation and robust performance across unfamiliar real-world contexts. This is a cautious assessment of the evidence available, not a declaration that no future or private system could meet a different threshold.

## 7. AGI does not mean consciousness

The question “Can an AI perform a broad range of cognitive tasks?” is different from “Does an AI have subjective experience?”

A system could, in principle, perform at a broadly human-comparable level without there being agreement that it is conscious. Conversely, a theory of machine consciousness might not require the system to outperform humans economically. Consciousness, moral status, intelligence and autonomy should therefore be maintained as distinct research questions.

This project will not use fluent language, self-reports, emotional expression or apparent personality as proof of consciousness.

## 8. What this section establishes

- AGI has multiple competing definitions and no single universally accepted operational threshold.
- A sound assessment should separate generality, performance, reliability, transfer, autonomy and real-world usefulness.
- General-purpose AI and AI agents are not automatically AGI.
- Current systems show powerful but uneven capabilities, with meaningful limitations in reliability and extended task execution.
- Consciousness is not assumed to be a prerequisite for AGI in this research.

## 9. Questions for the next revision

1. Which cognitive domains should be mandatory in a practical AGI assessment?
2. What level of reliability is sufficient for a capability to count as general rather than demonstrative?
3. Should a system need to learn continuously, or is broad competence after training sufficient?
4. How should human assistance, tools and external memory be counted?
5. Should economic performance be one dimension of AGI or the central criterion?

## Sources

See the [annotated bibliography](sources-and-annotated-bibliography.md), especially entries 1–5, for source details and limitations.
