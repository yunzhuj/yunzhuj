### Hi, I'm Yun (Julia) Zhu 👋

MS student at **Carnegie Mellon University** (Software Network & System, Dec 2026). I build **LLM agents, LLM serving systems, and cloud infrastructure**: tools, skills and MCP servers for agents, KV-cache and multi-LoRA work in vLLM and SGLang, and scalable distributed services.

- 🤖 **AWS — SDE Intern** (SageMaker Unified Studio): shipped an agent skill and tools on Bedrock AgentCore that turn natural-language requests into deployable infrastructure blueprints
- ☁️ **eBay — Software Engineer Intern** (Cloud Infrastructure): built horizontally scalable microservices for distributed trace analysis (60K+ traces/day, 500+ service dependencies) that cut root-cause debugging time by 60%; my real-time dependency-tracing service was approved for org-wide integration into eBay's Sherlock monitoring
- 🎓 **Teaching:** TA for Cloud Computing at CMU (Fall 2026)
- 📫 **Reach me:** [LinkedIn](https://www.linkedin.com/in/zhuyunj)

#### 📌 Featured projects

| Project | What it does | Stack |
|---|---|---|
| [**sglang-toolkv**](https://github.com/yunzhuj/sglang-toolkv) | Tool-aware KV-cache retention for agentic LLM serving. Cuts resume recomputation by 16–33% vs. LRU on 234 real agent traces. *(team project, CMU 11-768)* | Python, SGLang, LightGBM |
| [**dynamic-multi-lora**](https://github.com/yunzhuj/dynamic-multi-lora) | Popularity-aware multi-LoRA serving: merges the hottest adapter into the base weights. 2.0× lower latency than vanilla multi-LoRA after traffic shifts. | Python, vLLM, FastAPI |
| [**KIVI**](https://github.com/yunzhuj/KIVI) | Benchmarking and profiling KV-cache quantization. Traced a 2.2× decode slowdown to dequantization running outside the fused kernel. | PyTorch, CUDA/Triton |

#### 🧰 Tech
**AI / LLM:** Python · PyTorch · vLLM · SGLang · FastAPI · Bedrock AgentCore · MCP
**Infra:** Go · Java · Spring Boot · Kafka · RabbitMQ · Redis · Docker · Kubernetes · AWS · distributed tracing
