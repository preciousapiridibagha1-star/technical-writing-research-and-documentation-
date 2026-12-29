# 02. Possible pathways towards AGI

**Research snapshot:** 29 December 2026  
**Status:** Foundational desk-research draft  
**Related documents:** [AGI definitions](01-defining-agi-and-comparing-current-ai.md) · [Uncertainty and disputes](03-uncertainty-and-disputed-questions.md) · [Evidence ledger](05-evidence-ledger-and-research-agenda.md)

## 1. Purpose

This paper examines how current AI research and development could contribute to systems with broader and more reliable capabilities. It does not assume that present trends must continue or that any one technical route will be sufficient.

The most credible starting point is that several development mechanisms are advancing together. Larger training runs, better algorithms, post-training, additional computation during inference, tool use, agentic workflows, multimodal systems and research automation may interact. They are not necessarily separate competing routes.

## 2. The main pathways being explored

### 2.1 Scaling model training

A leading approach is to train larger models with more data and computational resources. Larger training runs have historically produced significant capability improvements, although the relationship between compute, data, algorithms and useful capabilities is not a simple guarantee of general intelligence.

The International AI Safety Report 2026 estimates that developers trained leading models with roughly five times more compute each year over the period it assessed. It also reports estimated annual algorithmic-efficiency improvements of roughly two to six times. These figures describe historical trends and estimates; they should not be extrapolated as certain future growth rates. Compute access, suitable data, energy, chips, capital and diminishing returns could alter the trajectory.

**What this pathway could contribute:** broader learned representations, stronger performance across multiple domains, and improved ability to use large bodies of information.

**What it does not establish:** that scaling alone will produce reliable transfer, long-term planning, robust physical-world interaction or AGI.

### 2.2 Algorithmic and architectural improvements

Progress does not depend only on making models larger. Changes in training objectives, architectures, optimisation, data quality, memory, tool integration and evaluation may improve capability or efficiency.

The International AI Safety Report notes that improvements since its previous edition have also come from post-training methods and additional computation at the time of use. This suggests that future progress may combine several forms of improvement rather than rely on parameter count alone.

The research question is not simply whether a new architecture can score higher on a benchmark. It is whether the improvement generalises across domains, persists under distribution shift, and makes systems more reliable in real tasks.

### 2.3 Post-training and specialised refinement

After initial training, developers can refine models for particular tasks through additional examples, feedback and other post-training methods. These approaches can improve instruction-following, task performance, reasoning behaviour and suitability for specific deployments.

Post-training may help systems become more useful without requiring every capability to be learned from scratch during pre-training. However, performance improvements in a targeted environment do not automatically demonstrate broad generality. Specialised refinement can also create overfitting, brittle behaviour or safety trade-offs if evaluation is inadequate.

### 2.4 Inference-time reasoning and additional computation

Some systems use additional compute while generating an answer or working through a problem. The model may explore intermediate reasoning steps, compare candidate approaches or allocate more computation to difficult tasks.

The 2026 International AI Safety Report describes inference-time scaling as an increasingly important source of performance gains, especially in mathematics, coding and scientific reasoning. It also emphasises that increased benchmark performance does not always predict practical performance.

**Potential contribution:** improved problem-solving on tasks where additional computation is useful.

**Open issue:** whether the approach scales efficiently to unfamiliar, open-ended, multi-domain work, and whether its gains are reliable enough for consequential decisions.

### 2.5 Tool use and AI agents

An AI model can be connected to software tools, browsers, code environments, databases and other services. An agentic system can then divide a goal into steps, use tools, inspect results and continue towards an objective.

This can produce capabilities that are not available from a language model operating only as a conversational interface. It also introduces new failure modes: incorrect actions can propagate, tool permissions can be misused, and an apparently successful task can conceal omissions or errors.

METR's task-completion research measures the difficulty of tasks that frontier AI agents can complete, using human expert completion time as a measure of task length. The International AI Safety Report 2026 describes the duration of software engineering tasks that agents can complete at an 80% success rate as doubling approximately every seven months in the evaluated task suite. This is an important trend, but it is specific to the tasks and evaluation method. It is not evidence that agents can autonomously perform every kind of work for the same duration.

### 2.6 Multimodal systems and interaction with the physical world

AI systems increasingly process or generate combinations of text, images, audio and video. These capabilities may support broader understanding and interaction across environments.

Robotics adds another challenge: a system must perceive a changing physical environment, plan actions, manipulate objects and recover from uncertainty. Strong performance in a simulated environment does not guarantee reliable performance in homes, workplaces or other unstructured settings.

The 2026 Stanford AI Index reports a substantial gap between selected simulated robotics evaluations and performance on real household tasks. This supports a cautious distinction between digital cognitive capability and robust physical-world competence.

### 2.7 Memory and continual learning

A broadly capable system may need to retain information across tasks, learn from experience, update beliefs and adapt to new circumstances. Current work explores longer-term memory and continual learning, but reliable persistent learning raises unresolved technical and safety questions.

Potential problems include retaining incorrect information, privacy leakage, unwanted behavioural changes, catastrophic forgetting, difficulty auditing what the system has learned, and uncertainty about whether updates remain aligned with intended behaviour.

The 2026 International AI Safety Report identifies long-term memory and continuous learning from interaction as emerging areas of development. It does not establish that these challenges have been solved.

### 2.8 AI systems assisting AI research

AI tools are increasingly used in parts of the AI development process, including coding, data generation and research support. If AI systems become more capable at designing experiments, improving algorithms, generating training data or developing software, they could accelerate some research activities.

This raises the possibility of a feedback loop: more capable AI helps produce better AI, which then helps with further development. But the existence and strength of a self-reinforcing loop should not be assumed.

The International AI Safety Report 2026 explicitly identifies limited empirical understanding of how much automation could accelerate AI research and development, how much human oversight would remain necessary, and whether slow experimental feedback loops would constrain acceleration.

## 3. These pathways can reinforce one another

A possible development cycle is:

1. A model is trained using substantial compute, data and an effective training method.
2. Post-training improves usefulness and task-specific behaviour.
3. Inference-time computation improves performance on harder problems.
4. Tools and agent scaffolding allow the system to act across multiple steps.
5. Better memory and learning mechanisms may help sustain work across time.
6. AI-assisted research may help improve models, data, software and experiments.
7. Better systems may support further research and wider deployment.

This is a conceptual pathway, not a demonstrated universal sequence. Each step contains technical, economic and organisational constraints. A system might improve strongly in some dimensions while remaining weak in others.

## 4. Factors that could slow or constrain development

| Potential constraint | Why it matters | What remains uncertain |
|---|---|---|
| Suitable training data | High-quality data may become harder to obtain or expand | How much synthetic, curated or non-public data can compensate |
| Compute and chips | Frontier training and inference require large computing resources | Whether supply, cost and efficiency will keep pace |
| Energy and data centres | Large-scale compute requires reliable power and infrastructure | How quickly electricity generation, cooling and grid capacity can expand |
| Capital and investment | Development and deployment require substantial funding | Whether investment remains available through economic cycles |
| Algorithmic limits | Existing methods may face diminishing returns | Whether new methods can overcome current bottlenecks |
| Evaluation and reliability | Benchmark gains may not translate into safe, dependable work | How quickly external and real-world evaluation improves |
| Organisational adoption | Institutions need training, workflow redesign and governance | Whether adoption accelerates or remains uneven |
| Regulation and public trust | Legal, security and social constraints affect development and use | How rules and norms evolve across jurisdictions |

The International AI Safety Report 2026 identifies data, energy, chips, capital, algorithmic efficiency and the limited predictability of capability gains as major uncertainties. It also warns that benchmarks may not capture real-world performance.

## 5. Plausible capability scenarios through 2030

The OECD's 2026 report, *Exploring Possible AI Trajectories Through 2030*, develops four scenario classes that the International AI Safety Report 2026 also discusses. These scenarios are not mutually exclusive predictions about a fixed date. They are a way to plan for a range of plausible outcomes.

| Scenario | Description | What it would mean for institutions |
|---|---|---|
| Progress stalls | Capability gains plateau; existing systems remain useful but limited by reliability, hallucinations and dependence on human guidance | Focus on safe deployment, productivity from existing tools, and avoiding overinvestment based on unrealistic assumptions |
| Progress slows | Systems continue to improve incrementally and become more useful for bounded tasks | Adapt skills, work processes and rules gradually; retain human review for important decisions |
| Progress continues | Rapid improvements allow systems to perform many professional digital tasks, often within human-defined goals and boundaries | Prepare for substantial workflow redesign, stronger oversight and changing labour demand |
| Progress accelerates | Systems approach or exceed human capability across many cognitive dimensions, with broader autonomy and possible gains in physical-world operation | Strengthen contingency planning, safety evaluation, institutional resilience and international coordination |

The OECD states that the available evidence is insufficient to rule out any of these broad scenarios. The accelerated scenario is therefore a possibility for planning, not a statement that AGI will exist by 2030.

Source: [OECD, Exploring Possible AI Trajectories Through 2030 (February 2026)](https://www.oecd.org/content/dam/oecd/en/publications/reports/2026/02/exploring-possible-ai-trajectories-through-2030_b6fb75d9/cb41117a-en.pdf). See also the [International AI Safety Report 2026, section 1.3](https://internationalaisafetyreport.org/publication/international-ai-safety-report-2026).

## 6. What do researchers think about timelines?

There is no dependable consensus date for AGI. Expert surveys are useful evidence about the distribution of views, but they are not direct measurements of future capability.

A large survey published by Grace and colleagues in January 2024 received responses from 2,778 researchers who had published in major AI venues. The survey was conducted in autumn 2023. Its aggregate estimate gave a 50% chance that unaided machines could outperform humans in every possible task by 2047, under the study's assumptions. The same survey gave a much later median estimate for all occupations becoming fully automatable: 2116 for a 50% chance. The questions were framed differently, and their results should not be merged into one forecast.

There are important limitations:

- The responses reflect views collected in 2023, not a poll of researchers at the end of 2026.
- Researchers are knowledgeable about AI but are not automatically expert forecasters.
- Survey outcomes depend on how milestones are defined.
- Estimates about technical feasibility are not estimates of adoption, employment change or social impact.
- Aggregate estimates conceal wide variation among individual respondents.

Source: [Grace et al., Thousands of AI Authors on the Future of AI (2024)](https://arxiv.org/abs/2401.02843).

The more recent 2026 International AI Safety Report describes substantial uncertainty and a range of plausible trajectories through 2030. This is a stronger basis for current scenario planning than treating an older expert survey as a precise timetable.

## 7. Interim findings

1. AGI development is not tied to one confirmed technical route.
2. Scaling remains important, but post-training, inference-time reasoning, tool use and agentic workflows are also contributing to capability gains.
3. Memory, continual learning, robust transfer and physical-world competence remain important areas of development and uncertainty.
4. AI-assisted AI research could accelerate development, but the strength of any feedback loop is not established.
5. Hardware, energy, data, capital, algorithms, evaluation and institutional adoption can all affect the trajectory.
6. A plateau, gradual progress, continued rapid progress and acceleration should all remain in the scenario set.
7. Forecasts should distinguish technical feasibility from actual deployment and social consequences.

## 8. Questions for the next revision

- Which current capability trends are most predictive of broader generality?
- Does longer task duration indicate deeper reasoning, stronger tools, better scaffolding, or a combination?
- What evidence would show that AI systems are materially accelerating AI research itself?
- Which bottlenecks are most likely to matter after 2030?
- How should governments monitor changes in autonomy without relying on marketing labels?
- Which independent evaluations would provide the strongest evidence of generalisation beyond software tasks?

## Sources

See the [annotated bibliography](sources-and-annotated-bibliography.md), especially entries 4–8.
