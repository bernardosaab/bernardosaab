<a href="https://www.saabai.uk"><img src="banner.svg" width="100%" alt="Bernardo Azevedo, Lead AI Engineer. The model proposes. The harness decides."></a>

I build LLM and agent systems for places where a wrong answer has consequences. I have spent around 15 years in data and machine learning, across financial services, healthcare and the public sector, and the last three on production LLM and agent systems.

Most agent failures I see are failures of the system around the model, so that is what I work on: what an agent may read, what it may change, what it costs, and how you know it worked.

### Measured results

| Project | Result | Measured on |
|---|---|---|
| [**Graphloop**](https://github.com/bernardosaab/graphloop-causal-rca-agent)<br>Incident root-cause agent | **0** wrong writes, against 44 for a ReAct loop ([live report](https://bernardosaab.github.io/graphloop-causal-rca-agent/)) | 100 simulated incidents, simulated model |
| [**Recursive self-improvement**](https://github.com/bernardosaab/recursive-self-improvement-agents)<br>Agent that improves its own harness | Accuracy from **7.5% to 60%** | 80 sealed tasks, small local models |
| [**Multi-harness RL**](https://github.com/bernardosaab/multi-harness-rl-governed-agents)<br>RL for agents that write to a ledger | Followed **0 of 32** planted instructions, against 13 of 32 before training ([live report](https://bernardosaab.github.io/multi-harness-rl-governed-agents/)) | Small test split; accuracy gains did not carry over to an unseen harness |
| [**Enterprise Genome**](https://github.com/bernardosaab/agentic-enterprise-genome)<br>Transfers workflow structure, never authority | **38 of 40** scenarios correct, 0 unsafe writes | Synthetic data, 7B local model |

To test your own agents, start with [**Assayer**](https://github.com/bernardosaab/assayer-agent-eval-harness), my eval harness. It scores what was written, not what the agent claims, and runs offline for free.

### How I work

- **Use a model only where you need one.** If a rule can do the job, write the rule.
- **Check the result, not the claim.** Read the system back after every write.
- **Fail closed.** No valid approval, no write.
- **Publish the limits with the numbers.**

### Course

[**Production AI in regulated industries**](https://www.saabai.uk/course/) is a self-paced course for engineers taking LLM and agent systems from prototype to production. It is in development, and the waitlist is open.

[Case studies](https://www.saabai.uk/projects) · [LinkedIn](https://www.linkedin.com/in/bernardo-s-m-azevedo) · [Contact](https://www.saabai.uk/contact)
