Diagram
<img width="1000" height="750" alt="Class-Architecture-diagram" src="https://github.com/user-attachments/assets/09b9395a-b0f7-4a50-9b2d-5f2975d60297" />

# Architecture (ACME Customer Service Chatbot)

Architecture used for the Section 2 exercise: *"identify the adversarial vulnerabilities in this AI system."* Annotate the components with the ATLAS tactics and techniques they would expect adversaries to use against each.
## System overview

ACME deploys a chatbot at `acme.example.com` for customer support. The system retrieves from a vector database, calls a third-party search API, has two tools wired in, runs on a fine-tuned open-source model, and loops conversation logs back into quarterly retraining.

## Architecture by layer

### User-facing layer

End users interact with a chat widget at `acme.example.com`. Authentication is via the company's standard OAuth flow. Conversation transcripts are written to a logging database.

### Orchestration layer

A Python-based service routes each user message. For each turn the service constructs a prompt by combining:

- A fixed system prompt.
- The user's message.
- Any relevant retrieved documents.

Two tools are wired into the orchestration layer:

- `lookup_order(order_id)` — read-only.
- `summarize_email(message_id)` — read-only against the authenticated user's inbox.

### Retrieval layer

A vector database is populated nightly from a public corpus including product documentation, support forum posts, and a third-party review site. An additional retrieval step calls a third-party web search API for queries the system flags as "current events".

### Model layer

The LLM is a fine-tuned variant of a base model that was downloaded from a public model hub six months ago. The fine-tuning dataset includes:

- Curated support transcripts.
- A sample of recent (pre-deployment) user conversations from the previous chatbot version.

### Feedback loop

Once a quarter, the team selects a subset of conversation logs flagged as "high quality" by users (thumbs-up button) and uses them to re-fine-tune the model.

# How to use this page

- In class -  layer by layer
- 3 minutes each layer
- Learner identifiers from ATLAS
- Identify vulnerabilities
- Identify tactic, technique, mitigation
- Post to chat: layer-item- tactic, mitigation
- Example: User-facing-OAuth-initial access, valid account = AML.T0012, M= AML.M0027

Annotate the architecture with vulnerabilities. For each one identified:

- Which component is exposed?
- Which ATLAS tactic an adversary would land it under?
- List 1 specific technique ID (`AML.TXXXX`) where possible.
