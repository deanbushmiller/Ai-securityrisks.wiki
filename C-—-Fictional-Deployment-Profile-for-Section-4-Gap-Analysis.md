## Same architecture from B\

# Fictional Deployment Profile

Extends the architecture from [[B — Architecture Diagram for Section 2 Exercise]] with the operational security context needed for the Section 4 gap analysis exercise.

The architecture is unchanged — same components, same data flow. What's added here is ACME's current security posture, which determines the *coverage* score in the gap analysis worksheet.

## ACME's current security posture for the chatbot

### Identity, rate, and content controls

- The model endpoint is behind the standard corporate auth gateway.
- Per-user rate limit: 1,000 messages per day.
- A basic input filter blocks profanity and a list of about 50 known jailbreak patterns.
- An output filter strips obvious PII (SSNs, credit cards) before responses are shown to users.

### Telemetry and monitoring

- All conversations are logged and retained for 90 days.
- No automated analysis of the logs is performed.

### Supply chain

- The base model was downloaded once, six months ago.
- There is no record of its hash; the team would not currently detect substitution.
- The vector database is re-populated from the public corpus weekly with no provenance verification.

### Agentic surface

- The `summarize_email` tool is enabled for all authenticated users with no per-action confirmation.
- The `lookup_order` tool has the same posture — no per-action confirmation.

### Governance

- The team has not previously performed an AI-specific security review.

## How to use this page

In Section 4, learners gap-analyze this system using [[D — Gap Analysis Worksheet Template (Section 4 Exercise)]]. For each ATLAS technique on the worksheet, the posture above determines whether coverage is **None**, **Partial**, or **Full**.

The exercise deliberately leaves obvious gaps. Among them:

- No model hash pinning or signature verification.
- No extraction-tuned rate limit (the 1,000/day cap is volume-tuned, not extraction-tuned).
- No per-action confirmation on agentic tools.
- No provenance check on the vector DB corpus.
- No automated analysis of the conversation logs.
