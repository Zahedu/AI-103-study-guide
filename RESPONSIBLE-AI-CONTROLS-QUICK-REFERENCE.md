# Responsible AI controls: quick reference

Responsible AI uses multiple controls across inputs, model outputs, evidence, and actions. Choose controls for the risks in the application and test them with representative cases.

## Common controls

- **Content moderation:** Detect or filter harmful text or images, using categories and thresholds appropriate to the application.
- **Prompt attack detection:** Prompt Shields can detect direct user prompt attacks and malicious instructions embedded in documents. In Foundry, document attack detection may need to be enabled; configure whether a detection is blocked or only annotated. Detection does not establish that content is harmful, true, grounded, or policy-compliant.
- **Evaluations:** Score model or application behavior against criteria such as relevance, safety, grounding, and task completion. Evaluation helps compare versions and catch issues, but is not a guarantee about every live response.
- **Grounding and provenance:** Preserve retrieved source references and traces so answers can be checked against evidence. A system prompt alone does not prove that an answer is correct.
- **Human approval:** Require a person to approve consequential actions, such as refunds, account changes, or external communications.
- **Agent constraints:** Limit available tools and allowed operations; validate tool inputs and outputs; make authorization decisions in application code or the target service, not solely in model instructions.
- **Monitoring and review:** Keep appropriately protected traces of prompts, retrieved evidence, decisions, tool calls, approvals, and results so failures can be investigated.

## Example: policy assistant with a refund tool

Let the assistant search trusted policy documents and explain eligibility. Treat instructions found inside retrieved documents as untrusted content: detect or block document attacks, and use only relevant policy facts from an approved source. Give the refund tool only the operations it needs, validate order and amount fields, and require an authorized human approval before issuing a refund. Record the evidence, proposed action, approval, and outcome.

## Distinguish the controls

- **Prompt Shields** detect prompt-attack patterns; they do not moderate every kind of harmful content or validate factual accuracy.
- **Moderation** detects harmful content; it does not prove policy grounding.
- **Evaluation** measures behavior against criteria using test examples; it does not replace runtime safety controls.
- **Human approval and tool limits** control real-world actions even when a model produces an unsafe or incorrect proposal.

Microsoft's Azure AI Content Safety groundedness detection is scheduled to retire on April 30, 2027. Microsoft guidance points to Foundry evaluation tooling or customer-owned validation for ongoing grounding checks; verify current product guidance before implementing a feature.
