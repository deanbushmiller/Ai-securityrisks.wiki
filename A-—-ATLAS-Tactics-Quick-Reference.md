[Tactic](https://atlas.mitre.org/tactics) - What the adversary is trying to do\
[Reconnaissance](https://atlas.mitre.org/tactics/AML.TA0002)  Gather information about the AI system, its data, its architecture\
[Resource Development](https://atlas.mitre.org/tactics/AML.TA0003) Build or acquire the tools, infrastructure, datasets, or proxy models needed\
[Initial Access](https://atlas.mitre.org/tactics/AML.TA0004) Gain a foothold — via supply chain, prompt injection, exploit, or valid account\
[Ai Model Access](https://atlas.mitre.org/tactics/AML.TA00005) Reach the model directly (API, on-device, physical environment) \
[Execution](https://atlas.mitre.org/tactics/AML.TA0006) Run adversary-controlled code or instructions on the system\
[Persistence](https://atlas.mitre.org/tactics/AML.TA0012) Maintain access across sessions, restarts, or model retrainings\
[Privilege Escalation](https://atlas.mitre.org/tactics/AML.TA0007) Gain higher privileges within the AI system or its host\
[Defense Evasion](https://atlas.mitre.org/tactics/AML.TA0013) Avoid detection by guardrails, classifiers, or human reviewers\
[Credential Access](https://atlas.mitre.org/tactics/AML.TA0008) Steal credentials usable against the AI system or its surrounding infrastructure\
[Discovery](https://atlas.mitre.org/tactics/AML.TA0015) Learn about the AI system from inside (model family, ontology, system prompt) \
[Collection](https://atlas.mitre.org/tactics/AML.TA0009) Gather data of interest — training data, system prompts, conversation history\
[Ai Attack Staging](https://atlas.mitre.org/tactics/AML.TA0001) Prepare the adversarial payload (craft adversarial examples, train poisoned models) \
[Command and Control](https://atlas.mitre.org/tactics/AML.TA0014) (For agentic systems)  Direct ongoing behavior of compromised AI agents\
[Exfiltration](https://atlas.mitre.org/tactics/AML.TA0010) Steal data out — through the inference API, side channels, or stolen artifacts\
[Impact](https://atlas.mitre.org/tactics/AML.TA0011) The end goal — integrity erosion, IP theft, denial of service, fraud, harm

## How to use this reference

When mapping a known AI incident to the matrix:

1. Read the incident summary and walk through the adversary's actions in approximate chronological order.
2. For each action, pick the closest tactic above.
3. Drill into [techniques](https://atlas.mitre.org/techniques) under that tactic to find the specific `AML.TXXXX` ID.
4. Capture the end state under Impact — that's the answer to "what did they actually get".

The same matrix is used in reverse for defensive coverage analysis. Walk the tactics, list current controls under each, and the gaps are where the next investment goes.

## Section 2 Assignment
### Just read your case study based upon your team

> 1 [Clearview Ai Compromise](https://atlas.mitre.org/studies/AML.CS0006)\
> 2 [AI ClickFix](https://atlas.mitre.org/studies/AML.CS0055)\
> 3 [ChatGPT Plugin Privacy Leak](https://atlas.mitre.org/studies/AML.CS0021)\
> 4 [PoisonGPT](https://atlas.mitre.org/studies/AML.CS0019)\
> 5 [Tay Poisoning](https://atlas.mitre.org/studies/AML.CS0009)\

> Extra Advanced [Grok Morse Code Crypto Heist](https://neuraltrust.ai/blog/grok-morse-code)
