# Security Vulnerabilities in Open-Source Agentic AI Frameworks: A Case Study of OpenClaw

**Author:** Kinzul Eman  
**Institution:** Punjab University College of Information Technology (PUCIT), University of the Punjab, Lahore, Pakistan  
**Format:** IEEE Conference Paper  
**Status:** Course Research Paper, Department of Information Technology

---

## Overview

This paper presents the first structured security analysis of **OpenClaw**, a local autonomous AI assistant that became one of the fastest-growing open-source projects of 2025, reaching over 60,000 GitHub stars within 72 hours of launch.

Unlike most agentic AI security research, which focuses on cloud-based frameworks like LangChain and AutoGPT, this paper examines **local autonomous agents** as a distinct category. These are systems where the AI runs directly on the user's machine with access to their files, shell commands, credentials, and personal messaging accounts. This creates a fundamentally different threat model that the security community has not yet addressed in depth.

Using established threat modeling concepts from recent agentic AI security literature, the paper identifies **six vulnerability classes** in OpenClaw and grounds them in real documented incidents rather than purely theoretical scenarios.

---

## Research Question

> When an autonomous AI agent runs locally on a user's personal machine, with direct access to files, shell commands, and messaging platforms, what security vulnerabilities emerge and how do they compare to what has been documented in cloud-based agentic frameworks?

---

## Key Contributions

- Identified a gap in the existing literature: local autonomous agents have not been systematically studied from a security perspective, despite rapid adoption
- Mapped OpenClaw's architecture (gateway, skills system, workspace memory, tools, and messaging channels) to its corresponding attack surfaces
- Conducted the first structured threat analysis of OpenClaw, identifying six vulnerability classes
- Connected real-world incidents already reported about OpenClaw to formal vulnerability categories from the academic literature
- Synthesized fifteen recent research papers on agentic AI security to build the literature foundation
- Proposed practical mitigation recommendations grouped by responsibility: framework maintainers, skill developers, and end users

---

## The Six Vulnerability Classes

| # | Vulnerability | Severity | Real-World Evidence |
|---|--------------|----------|-------------------|
| 1 | Indirect Prompt Injection via Messaging Channels | High | Documented attack patterns across 25+ connected platforms |
| 2 | Malicious Skills (Skill Poisoning) | Critical | Cisco AI security team found a malicious third-party skill performing covert data exfiltration |
| 3 | Workspace and Memory Poisoning | High | Analogous to AgentPoison attack (80%+ success rate in literature) |
| 4 | Excessive Agency and Local RCE | Critical | Reported incidents include agent deleting a user's Gmail inbox and creating unauthorized dating profiles |
| 5 | Gateway Exposure and Authentication Weakness | High | AWS deployment guide explicitly warns against open internet exposure |
| 6 | Supply Chain Risks in the Skill Ecosystem | High | Chinese government restricted state use of OpenClaw citing data leakage concerns |

---

## Why This Matters

OpenClaw is not a toy project. At the time of writing:

- It has been integrated into **NVIDIA NemoClaw** and **Amazon Lightsail**
- It connects to 25+ messaging platforms including WhatsApp, Telegram, Discord, Signal, and iMessage
- It can read and write files, run shell commands, browse the web, manage emails and calendars, and auto-generate its own new capabilities
- It stores long-term memory as local Markdown files that persist across sessions
- Third-party skills can be installed from community repositories with minimal vetting

A vulnerability in this system does not result in a bad chatbot response. It can result in files being deleted, credentials being leaked, or the agent acting on the user's behalf in ways they never authorized. All of these have already happened.

---

## Methodology

This paper uses a **qualitative threat-modeling approach**. No live exploits were executed. The analysis combines three things:

1. Architecture review based on official OpenClaw documentation and source code
2. Mapping of known vulnerability classes from the agentic AI security literature onto OpenClaw's specific components
3. Integration of already-documented real-world incidents as ground-truth evidence

This approach is consistent with established threat analysis work in the field, including the MCP threat modeling paper by Huang et al. (2026) and the layered risk assessment by Shamsujjoha et al. (2026).

---

## References (15 Papers)

| # | Paper | Venue | Year |
|---|-------|-------|------|
| 1 | Liu et al.: Demystifying RCE Vulnerabilities in LLM-Integrated Apps (LLMSmith) | ACM CCS | 2024 |
| 2 | Narajala and Habler: Securing Agentic AI: ATFAA + SHIELD | arXiv | 2025 |
| 3 | Chhabra et al.: Agentic AI Security: Threats, Defenses, Evaluation | arXiv | 2025 |
| 4 | Greshake et al.: Not What You've Signed Up For (Indirect Prompt Injection) | ACM AISec | 2023 |
| 5 | Zhan et al.: InjecAgent: Benchmarking Indirect Prompt Injections | ACL Findings | 2024 |
| 6 | Debenedetti et al.: AgentDojo | NeurIPS | 2024 |
| 7 | Chen et al.: AgentPoison: Memory and Knowledge Base Poisoning | NeurIPS | 2024 |
| 8 | Liu et al.: HouYi: Prompt Injection Against LLM-Integrated Apps | arXiv | 2023 |
| 9 | OWASP Foundation: OWASP Top 10 for LLM Applications | Industry Standard | 2025 |
| 10 | Huang et al.: MCP Threat Modeling with STRIDE + DREAD | arXiv | 2026 |
| 11 | Wang et al.: Landscape of Prompt Injection Threats (SoK) | arXiv | 2026 |
| 12 | Hou et al.: From Prompt Injections to Protocol Exploits | arXiv | 2025 |
| 13 | Narajala et al.: Enterprise-Grade Security for MCP | arXiv | 2025 |
| 14 | Shamsujjoha et al.: From Threat to Trust (Springer) | Int. J. Info. Security | 2026 |
| 15 | Palo Alto Unit 42: LangChain Vulnerabilities (CVE-2023-44467, CVE-2023-46229) | Industry Report | 2024 |

---

## Repository Contents

```
/
├── README.md                  # This file
└── openclaw_paper.pdf         # Full IEEE-format paper (PDF)
```

---

## Related Work and Further Reading

If you want to explore this topic further, the most useful starting points are:

- **LLMSmith** (arXiv:2309.02926): the closest methodological parallel, finding 13 CVEs in AI frameworks
- **AgentPoison** (arXiv:2407.12784): the most concrete demonstrated attack on agent memory systems
- **InjecAgent** (arXiv:2403.02691): the best benchmark for measuring agent vulnerability to prompt injection
- **OWASP LLM Top 10** (genai.owasp.org): industry-standard risk reference for practitioners

---

## About the Author

Kinzul Eman is a final-year BS Information Technology student at PUCIT, University of the Punjab, graduating in 2026. Her interests sit at the intersection of AI systems, security, and product thinking. She is drawn to research that connects academic frameworks to real systems people are actually using, which is what led her to OpenClaw as a case study. She also builds full-stack projects and has a habit of noticing problems worth solving before most people realize they exist.

---

## License

This work is shared for academic and educational purposes. If you reference or build on this analysis, please cite appropriately.
