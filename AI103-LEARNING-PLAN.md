# AI-103 learning plan

Use this file as the persistent study context for future sessions in this workspace. The learner wants to work through the topics step by step. Resume at the first unchecked topic, explain concepts clearly, use practical examples and short knowledge checks, and update the checkbox only when the learner has covered the topic. For each completed topic, create a concise Markdown support file with the key concepts and quick explanations, then link it from that topic's checklist item. Keep examples aligned with current Azure AI / Microsoft Foundry terminology; verify changeable product details against official Microsoft documentation.

## Progress

- [ ] Current position: Topic 12. Update this marker as we progress.

Exam cheatsheet: [AI-103 exam cheatsheet](AI103-EXAM-CHEATSHEET.md). Add one-line summaries of concepts covered at the end of every study session.

## Exam domains and topic checklist

### 1. Plan and manage an Azure AI solution (25–30%)

- [x] 1. Choose a model for a task: identify required inputs and outputs; distinguish LLMs/SLMs by scale, text/multimodal by supported modalities, and general-purpose models from task-specific models and Foundry Tools; compare candidates for quality, latency, cost, and deployment fit. Quick reference: [Model categories](MODEL-CATEGORIES-QUICK-REFERENCE.md).
- [x] 2. Choose Foundry services: map generation, grounding, vector search, agent workflows, and multimodal processing to the right components; know which component generates, retrieves, indexes, orchestrates, or processes. Quick reference: [Foundry services](FOUNDRY-SERVICES-QUICK-REFERENCE.md).
- [x] 3. Choose retrieval and indexing methods: documents, chunks, embeddings, indexes; keyword, vector, semantic ranking, and hybrid search; evaluate relevance. Quick reference: [Retrieval and indexing](RETRIEVAL-INDEXING-QUICK-REFERENCE.md).
- [x] 4. Choose agent memory, tools, and knowledge integrations: conversation state vs. durable memory; callable tools vs. knowledge sources; decide what to store, retrieve, or pass each turn. Quick reference: [Agent memory, tools, and knowledge](AGENT-MEMORY-TOOLS-QUICK-REFERENCE.md); setup guide: [Foundry memory store setup](AGENT-MEMORY-STORE-SETUP.md).
- [x] 5. Design infrastructure for AI apps and agents: plan app, model, data, search, identity, networking, monitoring, dependencies, regions, boundaries, scaling, and connections. Quick reference: [AI infrastructure design](AI-INFRASTRUCTURE-DESIGN-QUICK-REFERENCE.md).
- [x] 6. Choose deployment options: model deployment vs. agent deployment; configure capacity, access, availability, environment, and application connection. Quick reference: [AI model and agent deployments](AI-MODEL-AGENT-DEPLOYMENTS-QUICK-REFERENCE.md).
- [x] 7. Integrate Foundry projects with CI/CD: source control, build/release stages, environment settings, secrets, repeatable deployment, and validation. Quick reference: [Foundry CI/CD](CI-CD-FOUNDRY-QUICK-REFERENCE.md).
- [x] 8. Manage capacity and cost: quotas vs. rate limits, throughput, token costs, capacity, scaling, consumption tracking, and budgets. Quick reference: [Capacity and cost](CAPACITY-COST-QUICK-REFERENCE.md).
- [x] 9. Monitor AI systems and data: latency, errors, drift, safety, grounding, ingestion failures, index health, and search relevance. Quick reference: [AI monitoring](AI-MONITORING-QUICK-REFERENCE.md).
- [x] 10. Secure AI systems: managed identity, keyless auth, private networking, least privilege, RBAC, and secret handling. Quick reference: [Secure AI systems](AI-SECURITY-QUICK-REFERENCE.md).
- [x] 11. Apply responsible AI controls: moderation, risk detection, evaluators, safety, explanations, traces/provenance, approvals, agent constraints, and tool access controls. Quick reference: [Responsible AI controls](RESPONSIBLE-AI-CONTROLS-QUICK-REFERENCE.md).

### 2. Implement generative AI and agentic solutions (30–35%)

- [ ] 12. Deploy and consume models: model types, endpoint/configuration, authentication, SDK/API request-response flow, errors, and limits.
- [ ] 13. Build RAG applications: ingest/index, retrieve passages, ground generation, return answers with source metadata; chunking, embeddings, citations, relevance, and incomplete/wrong evidence.
- [ ] 14. Design workflows: sequence and branch model calls, tools, and processing; multi-step flows, failure handling, and when fixed workflows suit better than agents.
- [ ] 15. Evaluate models and applications: representative tests, references/criteria, hallucination, relevance, quality, safety, metrics; model-level vs. app-level evaluation.
- [ ] 16. Integrate Foundry into applications: SDKs/connectors, project settings, credentials, endpoints, and app configuration.
- [ ] 17. Define an agent: role, goal, conversation handling, task boundaries, and clear tool names/descriptions/input/output schemas.
- [ ] 18. Build agents with retrieval, tools, and memory: connect retrieval/functions, manage context, choose tools, respect memory limits, validate inputs/outputs.
- [ ] 19. Integrate agent tools: APIs, search, knowledge stores, Content Understanding, custom functions; schemas, permissions, errors, outputs, least access.
- [ ] 20. Orchestrate multiple agents: roles, handoffs, shared context, coordination patterns/overhead, monitoring, and failure points.
- [ ] 21. Control agent autonomy: constraints, approvals, restricted tools, checkpoints; autonomous vs. semiautonomous behavior and oversight.
- [ ] 22. Monitor and evaluate agents: traces/tool calls, representative scenarios, task completion, errors, and post-deployment monitoring.
- [ ] 23. Tune generation: prompt structure/instructions and supported parameters such as temperature; effects on consistency, creativity, and length.
- [ ] 24. Use reflection and self-critique: critique/check/revise loops, criteria, added latency/cost; self-review does not prove correctness.
- [ ] 25. Observe and troubleshoot generative AI: traces, token analytics, latency breakdown, safety events, stage correlation, privacy-aware logs.
- [ ] 26. Combine models and rules: route tasks to models or deterministic rules; orchestration, reliability, predictability, and complexity trade-offs.

### 3. Implement computer vision solutions (10–15%)

- [ ] 27. Generate images: text prompts and reference media, supported controls, output handling, and safety.
- [ ] 28. Generate and edit videos: prompts/reference media, editing stages, platform controls, processing time/cost, and output review.
- [ ] 29. Edit images: prompts, masks, inpainting, reference images, and unintended changes outside intended regions.
- [ ] 30. Control image/video generation: choose supported controls and understand prompt/reference/mask/settings effects.
- [ ] 31. Understand images with multimodal models: image-grounded answers, concise/detailed captions, multiple images, accessibility, and limitations.
- [ ] 32. Use Content Understanding for visual content: configure analyzers, schemas, inputs/outputs; structured extraction vs. free-form responses.
- [ ] 33. Analyze video: segmentation, temporal context, visual/audio information, and differences from still-image analysis.
- [ ] 34. Identify visual elements: classification vs. detection/localization, labels/regions/boxes, confidence, image/video use cases.
- [ ] 35. Apply responsible AI to visual content: moderation, indirect prompt injection in image text, watermark/brand checks, prohibited or inappropriate content, policy actions.

### 4. Implement text analysis solutions (10–15%)

- [ ] 36. Extract information from text: entities/topics, summaries, structured JSON, prompts, validation, and unsupported/missing fields.
- [ ] 37. Detect text characteristics and risks: sentiment vs. tone, safety, sensitive content, classification, false positives/negatives.
- [ ] 38. Translate text: Azure Translator vs. LLM workflows; language direction, context, terminology, and quality checks.
- [ ] 39. Customize language model outputs: domain instructions/examples/constraints for compliance summaries or extraction; validation and unsupported-claim avoidance.
- [ ] 40. Build speech workflows: speech-to-text, text-to-speech, custom speech, audio reasoning, agent modality, speech translation, latency, and choosing speech vs. text.

### 5. Implement information extraction solutions (10–15%)

- [ ] 41. Ingest and index varied content: documents/images/audio/video, formats, metadata, processing, index lifecycle, and quality.
- [ ] 42. Configure search for grounding: keyword/vector/semantic/hybrid search, embeddings, ranking, filters, relevance, and retrieval tests.
- [ ] 43. Enrich indexed content: built-in/custom skills for text/image/layout, skillset inputs/outputs, enrichment pipeline, and searchability.
- [ ] 44. Build RAG ingestion flows: documents, OCR for scans, chunking, enrichment, metadata, index/update handling, and ingestion quality.
- [ ] 45. Connect retrieval to apps and agents: retrieval interfaces, passages/metadata, workflow/tool integration, permissions, grounding/citations.
- [ ] 46. Extract content from documents: OCR, layout (tables/lines/positions), field extraction, confidence, scanned vs. digital documents.
- [ ] 47. Prepare document outputs for AI: Content Understanding analyzers; grounded structured or Markdown output, schema, provenance, downstream use, validation.

## Session handoff

At the start of a study session, read this plan and briefly state the current topic. Teach one topic at a time: explain the idea, give a realistic example, ask a small check question, then correct/clarify before moving on. When a topic is complete, create its concise Markdown support file, add its link to the checklist item, update the checkbox, and advance the progress marker. At the end of every study session, update [AI103-EXAM-CHEATSHEET.md](AI103-EXAM-CHEATSHEET.md) with one-line descriptions of concepts covered; keep prior entries and merge duplicates. Prefer current official Microsoft Learn sources when Azure service names, SDKs, or capabilities may have changed.

### Session recap

At the end of each session, add a concise dated recap below this heading. Record the topics covered (with links to their references), anything to revisit, and the next topic or unfinished point to resume. Keep older recaps so the study history remains available.

#### 2026-12-07

- Covered Topic 11, responsible AI controls: [quick reference](RESPONSIBLE-AI-CONTROLS-QUICK-REFERENCE.md).
- Knowledge check: identified Prompt Shields for malicious instructions embedded in retrieved documents and treated those instructions as untrusted while preserving relevant trusted policy content.
- Revisit: configure document attack detection and choose whether the application blocks or flags detected content; Prompt Shields do not verify factual accuracy or policy compliance.
- Next starting point: Topic 12, deploy and consume models.

#### 2026-12-07

- Covered Topic 10, secure AI systems: [quick reference](AI-SECURITY-QUICK-REFERENCE.md).
- Knowledge check: distinguished the assistant's read-only managed identity from the indexer's write identity and chose narrow resource scopes for each role.
- Revisit: none noted.
- Next starting point: Topic 11, apply responsible AI controls.

#### 2026-12-07

- Covered Topic 8, capacity and cost: [quick reference](CAPACITY-COST-QUICK-REFERENCE.md).
- Knowledge check: identified `429` as request throttling, typically from RPM/TPM rate limits; quota controls capacity available to allocate to deployments.
- Covered Topic 9, monitoring AI systems and data: [quick reference](AI-MONITORING-QUICK-REFERENCE.md).
- Knowledge check: use traces and tool results, then inspect ingestion/indexing and compare retrieval evidence to diagnose a drop in answer accuracy.
- Revisit: none noted.
- Next starting point: Topic 10, secure AI systems.

#### 2026-12-07

- Covered Topic 7, Foundry CI/CD: [quick reference](CI-CD-FOUNDRY-QUICK-REFERENCE.md).
- Knowledge check: identified a post-deployment smoke test as the way to validate the deployed agent's response.
- Revisit: none noted.
- Next starting point: Topic 8, manage capacity and cost.

### Session-end checklist

- [ ] Record the topics covered and link their completed quick references from the checklist.
- [ ] Update topic checkboxes and the current-position marker; leave partially covered topics unchecked.
- [ ] Update the exam cheatsheet with one-line reminders for concepts actually covered, merging duplicates.
- [ ] Add a dated session recap with revisit notes and the next starting point.
- [ ] Check that the plan, reference links, cheatsheet, and recap agree.
