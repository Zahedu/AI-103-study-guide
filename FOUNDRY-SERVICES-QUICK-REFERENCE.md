# Foundry services: quick reference

Use this guide to match a task to the component responsible for it. A solution can combine several components; each has a distinct job.

## Component map

| Job | Component | What it does |
| --- | --- | --- |
| **Generate** | Foundry Models | A chat or generative model produces a response from instructions and context. An embeddings model instead converts content into vectors. |
| **Process content** | Foundry Tools, such as Content Understanding | Extracts or analyzes raw documents, images, audio, or video; Content Understanding can produce structured output such as fields or metadata. |
| **Index** | Azure AI Search | Stores prepared content and fields in a searchable index; vector fields can be included for vector retrieval. |
| **Retrieve** | Azure AI Search or a connected knowledge source | Finds relevant content for a query. Vector search is one retrieval method; keyword and hybrid search are also possible. |
| **Ground** | Application or agent pattern | Provides retrieved evidence to the model so its answer can be based on relevant source content. Grounding is a solution pattern, not necessarily one standalone service. |
| **Orchestrate** | Foundry Agent Service | Coordinates a model and tools across a task, including choosing or calling tools when needed. |

## Typical retrieval and grounding flow

1. **Process:** Extract usable text, fields, or structure from source material when needed.
2. **Index:** Store the content and metadata in Azure AI Search or another connected knowledge source.
3. **Retrieve:** Find the passages or records relevant to the user's question.
4. **Ground and generate:** Provide those results to a generative model as context for its answer.
5. **Orchestrate when needed:** Use an agent to coordinate search, model calls, and other tools when the task requires decisions or multiple steps.

Not every app needs every step. For example, a single model call may be enough for a general question that does not require private or current knowledge.

## Match common tasks

| Task | Best starting point |
| --- | --- |
| Answer using an internal handbook | Retrieve handbook passages with Search or a knowledge source, then provide them to a generative model for a grounded answer. |
| Create vectors for similarity search | Use an embeddings model to create vectors, then index and query those vectors with Azure AI Search. |
| Transcribe a recording | Use a speech recognition capability; Search and chat generation do not perform the transcription step. |
| Extract structured fields from varied documents or media | Use Content Understanding or another appropriate document-processing Foundry Tool. |
| Search information, then call a business API | Use an agent to coordinate retrieval and the API tool call; use a fixed workflow if the sequence is predetermined. |
| Describe an uploaded image in natural language | Use a model that supports image input and text output; use Content Understanding when the task is structured extraction or analysis. |

## Exam distinctions

- **Search retrieves; a generative model writes.** Search results can ground the model, but Search does not compose the final answer.
- **An index is a searchable representation of content, not the source files themselves.**
- **Vector search is a retrieval capability; embeddings are the vectors used to represent content and queries.**
- **Grounding describes how evidence is supplied to a model; it is not automatically a separate product.**
- **A workflow executes predefined steps and can include explicit branches; an agent interprets the task and chooses tools or steps dynamically.**
- **A multimodal model understands or generates supported modalities; a processing tool may be better for structured extraction.**

## Microsoft Learn

- [Azure AI Search vector search](https://learn.microsoft.com/en-us/azure/search/vector-search-overview)
- [Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)
- [Content Understanding overview](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/)
