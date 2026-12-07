# Model categories and selection: quick reference

Model labels describe different things and can overlap. For example, one model can be small, multimodal, and designed for a specific task. Use the model card and documentation to verify capabilities; do not rely on the name alone.

## Recognize the model category

| Category | What it tells you | What to check |
| --- | --- | --- |
| **LLM or SLM** | Approximate model scale. LLM means large language model; SLM means small language model. | Look for an explicit size description or parameter information in the model details. Catalogs do not always apply a universal LLM/SLM label. If size is not stated, do not guess from the name. |
| **Text or multimodal** | The kinds of data the model can accept or produce. | Check the listed input and output types: text, image, audio, video, or combinations. “Multimodal” does not mean every modality is supported. |
| **Language or code model** | The kinds of tasks the model is optimized to handle. | Check whether its documented capabilities fit conversation, summarization, reasoning, code generation, code completion, or another language/code task. |
| **General-purpose model** | A model intended to handle a range of tasks through prompts. | Check the supported tasks, output formats, context limits, and features such as tool calling. General-purpose does not mean best at every task. |
| **Task-specific model or Foundry Tool** | A component built for a narrower job or defined operation. | Check its exact task: for example, embeddings for vector search, speech recognition, translation, or image generation. Choose it when that operation matches the need; it is not interchangeable with a chat model. |

These are separate dimensions. A small model can be multimodal; a large model can be text-only; a code model can also be a general-purpose language model. Foundry Tools are service capabilities, while Foundry Models are models you select and deploy or access for inference.

## Compare candidates against the task

First rule out any candidate that cannot accept the required input or produce the required output. Then compare the remaining candidates on these five criteria:

| Criterion | Ask | How to evaluate |
| --- | --- | --- |
| **Input and output** | Can it accept what the app sends and return the form the app needs? | Check inference task, supported data types, context window, and output features in the model card. For example, image input is required to answer questions about a photo; embeddings output is needed to create vectors for semantic search. |
| **Quality** | Does it meet the task's accuracy and usefulness requirement? | Test representative examples from your own workload. Define what counts as correct, include difficult or ambiguous cases, and compare results. Public benchmarks can help narrow choices, but do not guarantee quality on your data. |
| **Latency** | Is it fast enough for the person or process waiting? | Measure response time with realistic input and output sizes and expected traffic. Prompt length, output length, load, and deployment choice can affect observed latency. Treat catalog benchmarks as a guide, not a guarantee. |
| **Cost** | Is the expected quality affordable at the planned usage? | Check current pricing and estimate typical input/output tokens or other billable units multiplied by expected request volume. Compare candidates using the same workload; long prompts and responses can change the estimate. |
| **Deployment fit** | Can it run under the app's region, data-processing, capacity, and traffic requirements? | Check model and region availability, supported deployment options, data residency, throughput, and operational requirements. Match the option to traffic: variable requests, steady high volume, or asynchronous batch work. |

## A practical selection sequence

1. Describe the task and the data it receives.
2. Specify the required output and any format constraints.
3. Filter the catalog by inference task, supported inputs/outputs, and required features.
4. Remove candidates unavailable for the required region or deployment arrangement.
5. Test a small set of candidates on the same representative examples.
6. Compare task quality, measured latency, expected cost, and deployment fit. Choose the least costly and operationally suitable candidate that meets the quality requirement.

## Example: classify support tickets

The app receives short text tickets and returns one label from a fixed category list. Start by looking for a text model or classification capability that can return the required label format. Test real and ambiguous tickets, measure how quickly it responds, estimate cost at expected ticket volume, and confirm its deployment is available where required. A multimodal model is unnecessary unless the tickets also include images or other media.

## Foundry catalog cues

Use the model's details to verify supported data types, tasks, and features; use benchmarks as one comparison signal when available; and check deployment options and regional availability before settling on a candidate. Some fields and benchmarks are not available for every model, so validate candidates with your own workload.

For current catalog fields and comparisons, see [Microsoft Learn: model catalog](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/model-catalog-overview) and [Microsoft Learn: compare models](https://learn.microsoft.com/en-ie/azure/ai-foundry/how-to/benchmark-model-in-catalog). For deployment fit, see [Microsoft Learn: deployment types](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types).
