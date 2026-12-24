# I build cloud platforms that recover when things break

I'm a senior infrastructure and platform engineer in the Netherlands. These days I work on production AWS at Elsevier in Amsterdam: Kubernetes, Terraform, networking and databases. I'm on call too, so I live with what I build.

In my own time I build AI agents for operations work. They can suggest anything. But ordinary code decides what may run, and nothing changes until a person says yes.

**[See my portfolio](https://kirubakarankan.github.io)** or **[message me on LinkedIn](https://www.linkedin.com/in/kirubakaran-kannan)**.

## Projects

| Project | What it does | What I measured |
|---|---|---|
| [deployment_pipeline](https://github.com/kirubakarankan/deployment_pipeline) | Releases on Kubernetes that check themselves, with Argo Rollouts and Prometheus | A broken release rolled back in 47 seconds |
| [sre-copilot-agents](https://github.com/kirubakarankan/sre-copilot-agents) | An on-call agent that reads runbooks and proposes rollbacks, then waits for approval | 20 of 30 on questions I hadn't tuned it for |
| [sre-hybrid-rag](https://github.com/kirubakarankan/sre-hybrid-rag) | Finds the right runbook when you describe the problem in your own words | In the top five for 77% of questions, up from 50% with keywords |
| [llm-semantic-cache](https://github.com/kirubakarankan/llm-semantic-cache) | Recognizes a repeated question and skips the model | Half the model calls saved, with 3% wrong matches |
| [safe-text-to-sql](https://github.com/kirubakarankan/safe-text-to-sql) | Turns plain English into SQL and checks it before it runs | All 46 attack queries in the test suite blocked |
| [evals-from-traces](https://github.com/kirubakarankan/evals-from-traces) | Turns the on-call agent's own traces into regression tests | Caught the three questions that one old tool description broke |
| [lora-alert-triage](https://github.com/kirubakarankan/lora-alert-triage) | A small model I fine-tuned to sort alerts by severity and area | Both right on 85 of 152 new alerts, up from 65. On severity it only ties with keyword rules |
| [homelab](https://github.com/kirubakarankan/homelab) | A voice assistant that runs without a cloud service | Everything on one Raspberry Pi 5 |

The search, the cache and the SQL guard are all parts of the on-call agent. The regression tests check it, and the triage model can sit in front of it to decide which alerts it sees. All eight are personal projects, tested on my own machine and in GitHub Actions. If you want to know how I measured the six AI ones and where they fall short, it's in their READMEs.

## Tools I work with

- **Cloud and containers:** AWS, EKS, Kubernetes, Helm, Karpenter, KEDA
- **Infrastructure as code:** Terraform, CloudFormation, Ansible
- **Delivery:** GitHub Actions, Argo Rollouts, Jenkins, Python
- **Monitoring:** Prometheus, New Relic, OpenTelemetry, Datadog
- **AI for operations:** MCP servers, Amazon Bedrock, LangGraph, Langfuse, Ollama
