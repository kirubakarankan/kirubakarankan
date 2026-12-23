## Hi there 👋

# I build cloud platforms that recover when things break

I'm a senior infrastructure and platform engineer in the Netherlands. I work on production AWS at Elsevier: Kubernetes, Terraform, networking and databases. I'm also on the on-call rotation, so I live with what I build.

In my own time I build AI agents for operations work. The model can suggest anything, but ordinary code decides what may run, and a person approves every change.

**[See my portfolio](https://kirubakarankan.github.io)** or **[message me on LinkedIn](https://www.linkedin.com/in/kirubakaran-kannan)**.

## Projects

| Project | What it does | What I measured |
|---|---|---|
| [deployment_pipeline](https://github.com/kirubakarankan/deployment_pipeline) | Releases on Kubernetes that check themselves, with Argo Rollouts and Prometheus | A broken release rolled back in 47 seconds |
| [sre-copilot-agents](https://github.com/kirubakarankan/sre-copilot-agents) | An on-call agent that reads runbooks and proposes rollbacks, then waits for approval | 20 of 30 on questions I hadn't tuned it for |
| [sre-hybrid-rag](https://github.com/kirubakarankan/sre-hybrid-rag) | Finds the right runbook when you describe the problem in your own words | In the top five for 77% of questions, up from 50% with keywords |
| [llm-semantic-cache](https://github.com/kirubakarankan/llm-semantic-cache) | Recognizes a repeated question and skips the model | Half the model calls saved, with 3% wrong matches |
| [safe-text-to-sql](https://github.com/kirubakarankan/safe-text-to-sql) | Turns plain English into SQL and checks it before it runs | All 46 attack queries in the test suite blocked |
| [homelab](https://github.com/kirubakarankan/homelab) | A voice assistant that runs without a cloud service | Everything on one Raspberry Pi 5 |

The search, the cache and the SQL guard are all parts of the on-call agent. These are personal projects, tested on my own machine and in GitHub Actions. The four AI projects explain in their READMEs how I measured them and where they fall short.

## Tools I work with

- **Cloud and containers:** AWS, EKS, Kubernetes, Helm, Karpenter, KEDA
- **Infrastructure as code:** Terraform, CloudFormation, Ansible
- **Delivery:** GitHub Actions, Argo Rollouts, Jenkins, Python
- **Monitoring:** Prometheus, New Relic, OpenTelemetry, Datadog
- **AI for operations:** MCP servers, Amazon Bedrock, LangGraph, Langfuse, Ollama
