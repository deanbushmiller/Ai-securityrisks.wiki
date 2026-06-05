# Appendix D — Gap Analysis Worksheet

Template for the Section 4 gap analysis exercise. Learners apply this worksheet against the deployment described in [[C — Fictional Deployment Profile for Section 4 Gap Analysis]].

## Worksheet

| ATLAS Technique (ID + name) | Likelihood (unlikely 1–5 certain) | Impact (nuisance 1–5 mission fail) | Current coverage (None/Partial/Full) | Risk score | Recommended mitigation(s) (`AML.M` IDs) | Notes |
|---|---|---|---|---|---|---|
| [AML.T0051](https://atlas.mitre.org/mitigations/AML.M0051) LLM Prompt Injection — direct | | | | | | |
| [AML.T0051](https://atlas.mitre.org/mitigations/AML.M0051) LLM Prompt Injection — indirect (via summarized email) | | | | | | |
| [AML.T0054](https://atlas.mitre.org/mitigations/AML.M0054) LLM Jailbreak | | | | | | |
| [AML.T0024](https://atlas.mitre.org/mitigations/AML.M0024) Extract ML Model | | | | | | |
| [AML.T0020](https://atlas.mitre.org/mitigations/AML.M0020) Poison Training Data | | | | | | |
| [AML.T0010](https://atlas.mitre.org/mitigations/AML.M0010) / [AML.T0048](https://atlas.mitre.org/mitigations/AML.M0048) ML Supply Chain Compromise (model artifact) | | | | | | |
| [AML.T0010](https://atlas.mitre.org/mitigations/AML.M0010) / [AML.T0048](https://atlas.mitre.org/mitigations/AML.M0048) ML Supply Chain Compromise (data corpus) | | | | | | |
| [AML.T0015](https://atlas.mitre.org/mitigations/AML.M0015) Evade ML Model | | | | | | |
| [AML.T0040](https://atlas.mitre.org/mitigations/AML.M0040) AI Model Inference API Access | | | | | | |
| [AML.T0018](https://atlas.mitre.org/mitigations/AML.M0018) Backdoor ML Model | | | | | | |

## Scoring instructions

For each technique row:

1. **Likelihood (1–5).** How likely is an adversary to attempt this against this system, given its exposure and value? 5 = near-certain attempt in the next 12 months; 1 = theoretical.
2. **Impact (1–5).** If the attack succeeded, what is the business harm? 5 = mission failure; 1 = nuisance.
3. **Current coverage.** Read [[C — Fictional Deployment Profile for Section 4 Gap Analysis]] and judge whether the team has **None**, **Partial**, or **Full** coverage of this technique today.
4. **Risk score.** Multiply Likelihood × Impact for a raw score (1–25). Reduce by 50% for Partial coverage, by 80% for Full coverage. The result is the adjusted risk.
5. **Recommended mitigations.** Look up the technique on [atlas.mitre.org/techniques](https://atlas.mitre.org/techniques), follow through to the listed mitigations, and capture the relevant `AML.M` IDs. Where ATLAS lists more than one, pick the highest-leverage option for this specific deployment.
6. **Notes.** One line on why this technique ranked where it did, or any caveats.

Sort by adjusted risk descending. The top 3 are the funded remediations for next quarter.

> **There is no single correct ranking.** Two reasonable groups will produce different priority orders. The discipline being practiced here is *making the reasoning visible* — sign-off should be on the documented rationale, not on a numerical truth.

## Reference: common mitigations

The mitigations most commonly cited in the answer key for this deployment, with their ATLAS IDs:

| ID | Mitigation | Most relevant against |
|---|---|---|
| [AML.M0000](https://atlas.mitre.org/mitigations/AML.M0000) | Limit Public Release of Information | Reconnaissance |
| [AML.M0001](https://atlas.mitre.org/mitigations/AML.M0001) | Limit Model Artifact Release | Reconnaissance, Resource Development |
| [AML.M0002](https://atlas.mitre.org/mitigations/AML.M0002) | Passive Output Obfuscation | Model extraction, membership inference |
| [AML.M0004](https://atlas.mitre.org/mitigations/AML.M0004) | Restrict Number of AI Model Queries | Extraction, evasion development |
| [AML.M0005](https://atlas.mitre.org/mitigations/AML.M0005) | AI Model Access Control | Many — foundational control |
| [AML.M0015](https://atlas.mitre.org/mitigations/AML.M0015) | Adversarial Input Detection | Evasion, jailbreak, resource-exhaustion |
| [AML.M0020](https://atlas.mitre.org/mitigations/AML.M0020) | AI Guardrails | Prompt injection, harmful output |
| [AML.M0024](https://atlas.mitre.org/mitigations/AML.M0024) | AI Telemetry | All — detection and post-incident investigation |
| [AML.M0026](https://atlas.mitre.org/mitigations/AML.M0026) | Principle of Least Privilege | Agentic tool abuse |

For the complete and current list, see [atlas.mitre.org/mitigations](https://atlas.mitre.org/mitigations).

## See also

- [[A — ATLAS Tactics Quick Reference]] — the tactics the techniques on this worksheet roll up to
- [[C — Fictional Deployment Profile for Section 4 Gap Analysis]] — the deployment this worksheet is applied to
- [MITRE ATLAS Navigator](https://atlas.mitre.org) — useful for visualizing the coverage layer once the worksheet is complete