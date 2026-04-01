# AgentFactory Business Plugins

![License](https://img.shields.io/github/license/panaversity/agentfactory-business-plugins)
![Stars](https://img.shields.io/github/stars/panaversity/agentfactory-business-plugins)
![Issues](https://img.shields.io/github/issues/panaversity/agentfactory-business-plugins)

🚀 **Marketplace of domain-specific plugins for building enterprise AI agents.**

Enable AI agents to perform **finance, banking, legal, sales, HR, supply chain, product, operations, and innovation workflows** using modular domain plugins.

AgentFactory Business Plugins extends AI agents with **specialized skills, commands, and workflow logic** for real-world enterprise environments.

Part of the **AgentFactory ecosystem**.

---

## Why AgentFactory Business Plugins?

Most AI agent frameworks provide general capabilities but lack **domain expertise** required for real-world enterprise workflows.

AgentFactory Business Plugins solves this by providing **domain-specific agent skills** that allow AI agents to operate safely and effectively in regulated business environments.

These plugins encode **business rules, regulatory knowledge, and workflow automation** that agents can execute autonomously.

---

## ✨ Features

* 🧠 Domain-specific **AI agent skills**
* 🧩 Modular **plugin architecture**
* ⚡ Designed for **agentic AI workflows**
* 🏢 Built for **enterprise business automation**
* 🔌 Easy integration with AI agent frameworks
* 📦 Expandable marketplace of plugins

---

## 📦 Available Plugins

The repository includes plugins across multiple business domains.

### Finance & Banking

| Plugin | Description | Version | Install |
| ------ | ----------- | ------- | ------- |
| **[islamic-finance](./islamic-finance/)** | 12 product skills, 13 jurisdiction overlays, 4 domain commands for Islamic finance accounting across AAOIFI, IFRS, and local standards | v3.0.0 | `claude plugin install islamic-finance@agentfactory-business` |
| **[idfa-financial-architect](./idfa-financial-architect/)** | Intent-Driven Financial Architecture (IDFA) — four guardrails, three layers, two skills for audit-proof financial models | v2.0.0 | `claude plugin install idfa-financial-architect@agentfactory-business` |
| **[banking](./banking/)** | 16 product skills, 7 jurisdiction overlays for banking regulatory compliance across IFRS 9, Basel III/IV, AML/KYC/sanctions | v2.0.0 | `claude plugin install banking@agentfactory-business` |

### Legal & Sales

| Plugin | Description | Version | Install |
| ------ | ----------- | ------- | ------- |
| **[legal-ops](./legal-ops/)** | 6 skills, 6 jurisdiction overlays, 1 orchestrator agent for contract review, IP protection, regulatory monitoring, DSAR management | v3.0.0 | `claude plugin install legal-ops@agentfactory-business` |
| **[sales-revops-marketing](./sales-revops-marketing/)** | 14 product skills, 5 autonomous agents, 4 jurisdiction overlays for prospect research, lead scoring, outreach, pipeline analysis, content creation | v1.0.0 | `claude plugin install sales-revops-marketing@agentfactory-business` |

### Operations & Productivity

| Plugin | Description | Version | Install |
| ------ | ----------- | ------- | ------- |
| **[supply-chain](./supply-chain/)** | 8 skills, 5 persistent agents for vendor assessment, invoice reconciliation, supplier risk, logistics optimization, spend analytics | v1.0.0 | `claude plugin install supply-chain@agentfactory-business` |
| **[operations-intelligence](./operations-intelligence/)** | 4 skills, 4 persistent agents for process audit, contract management, incident response, operational metrics | v1.0.0 | `claude plugin install operations-intelligence@agentfactory-business` |
| **[agentic-office](./agentic-office/)** | 10 skills, 4 persistent agents for workplace memory, task prioritisation, daily digests, meeting intelligence, executive dashboards | v1.0.0 | `claude plugin install agentic-office@agentfactory-business` |

### Product, HR & Innovation

| Plugin | Description | Version | Install |
| ------ | ----------- | ------- | ------- |
| **[product-strategy](./product-strategy/)** | 6 skills, 3 agents for discovery briefs, PRDs, RICE prioritisation, sprint retrospectives, user story generation | v1.0.0 | `claude plugin install product-strategy@agentfactory-business` |
| **[hr-operations](./hr-operations/)** | 5 skills, 4 persistent agents for job descriptions, talent matching, knowledge management, offboarding workflows | v1.0.0 | `claude plugin install hr-operations@agentfactory-business` |
| **[innovation](./innovation/)** | 10 skills, 4 persistent agents for business model canvas, customer discovery, go-to-market strategy, ideation, design sprints | v1.0.0 | `claude plugin install innovation@agentfactory-business` |

> Individual plugins may have their own license terms. See each plugin's LICENSE file for details.


---

## 🤖 Example Agent Workflow

User request:

```
Analyze this financial report and summarize risks
```

Agent workflow:

1. Detect **financial analysis intent**
2. Route request to **Finance Plugin**
3. Execute domain-specific financial analysis
4. Return structured insights

Example result:

```
Risk Summary:
• Revenue concentration risk
• Liquidity exposure
• Debt covenant breach risk
```

Each plugin contains domain-specific **skills and commands** that agents can execute.

---

## 🚀 Getting Started

### Option A: Install via Claude Code CLI (Recommended)

```bash
# Install a plugin (pick any)
claude plugin install islamic-finance@agentfactory-business
claude plugin install idfa-financial-architect@agentfactory-business
claude plugin install banking@agentfactory-business
claude plugin install legal-ops@agentfactory-business
claude plugin install sales-revops-marketing@agentfactory-business
claude plugin install supply-chain@agentfactory-business
claude plugin install product-strategy@agentfactory-business
claude plugin install hr-operations@agentfactory-business
claude plugin install operations-intelligence@agentfactory-business
claude plugin install agentic-office@agentfactory-business
claude plugin install innovation@agentfactory-business

# Verify installation
claude --list-plugins
```


### Option B: Install via Cowork (Claude.ai)

1. Sidebar → Customize → Browse plugins → +
2. Add marketplace from GitHub → `panaversity/agentfactory-business-plugins`
3. Select and install the plugin you need

### Option C: Clone the repository

```
git clone https://github.com/panaversity/agentfactory-business-plugins
```

Explore available plugins

```
claude --plugin-dir ./agentfactory-business-plugins/islamic-finance
claude --plugin-dir ./agentfactory-business-plugins/idfa-financial-architect
claude --plugin-dir ./agentfactory-business-plugins/banking
claude --plugin-dir ./agentfactory-business-plugins/legal-ops
claude --plugin-dir ./agentfactory-business-plugins/sales-revops-marketing
claude --plugin-dir ./agentfactory-business-plugins/supply-chain
claude --plugin-dir ./agentfactory-business-plugins/product-strategy
claude --plugin-dir ./agentfactory-business-plugins/hr-operations
claude --plugin-dir ./agentfactory-business-plugins/operations-intelligence
claude --plugin-dir ./agentfactory-business-plugins/agentic-office
claude --plugin-dir ./agentfactory-business-plugins/innovation
```

#### Marketplace Structure

```
agentfactory-business-plugins/
├── marketplace.json          # Plugin catalog
├── islamic-finance/          # Islamic Finance Domain Agents plugin
│   ├── .claude-plugin/       # Plugin manifest
│   ├── skills/               # 13 domain skills (auto-loaded)
│   ├── commands/             # 4 slash commands (auto-loaded)
│   ├── hooks/                # Session + validation hooks (auto-loaded)
│   ├── scripts/              # Test harness
│   ├── evals/                # Golden-file tests
│   ├── exercises/            # Exercise data (download as zip)
│   ├── workflow-recipes/     # Operational playbooks (download as zip)
│   └── references/           # Lookup tables
├── idfa-financial-architect/ # IDFA Financial Architect plugin
│   ├── .claude-plugin/       # Plugin manifest
│   ├── skills/               # 2 domain skills (auto-loaded)
│   ├── evals/                # Two-tier eval harness
│   ├── tests/                # Unit tests
│   └── examples/             # Reference models
├── banking/                  # Banking Regulatory Compliance plugin
│   ├── .claude-plugin/       # Plugin manifest
│   ├── skills/               # 16 product skills (auto-loaded)
│   ├── commands/             # 4 slash commands (auto-loaded)
│   ├── hooks/                # Session + validation hooks (auto-loaded)
│   ├── evals/                # Golden-file tests
│   └── exercises/            # Exercise data (download as zip)
├── legal-ops/                # Legal Operations and Compliance plugin
│   ├── .claude-plugin/       # Plugin manifest
│   ├── skills/               # 9 skills (auto-loaded)
│   ├── commands/             # 4 slash commands (auto-loaded)
│   ├── hooks/                # Session + validation hooks (auto-loaded)
│   ├── scripts/              # Test harness
│   ├── evals/                # Golden-file tests
│   ├── exercises/            # 8 exercises (download as zip)
│   └── workflow-recipes/     # 4 operational playbooks (download as zip)
├── sales-revops-marketing/   # Sales, RevOps & Marketing plugin
├── supply-chain/             # Supply Chain & Procurement plugin
├── product-strategy/         # Product Strategy plugin
├── hr-operations/            # People & HR Operations plugin
├── operations-intelligence/  # Operations Intelligence plugin
├── agentic-office/           # Agentic Office / Productivity plugin
└── innovation/               # Intrapreneurship & Innovation plugin
```

Integrate plugins with your AI agent framework.

---

## For Learners

Each plugin is a companion to a specific chapter in The AI Agent Factory:

| Plugin                   | Chapter                                     | What You Learn                                                                       |
| ------------------------ | ------------------------------------------- | ------------------------------------------------------------------------------------ |
| islamic-finance          | Ch 20: Islamic Finance Domain Agents        | Build jurisdiction-aware Islamic finance agents using 3 accounting regimes           |
| idfa-financial-architect | Ch 18: Intent-Driven Financial Architecture | Build audit-proof financial models using Named Ranges, four guardrails, three layers |
| banking                  | Ch 21: Banking Regulatory Compliance        | Build jurisdiction-aware banking regulatory agents for IFRS 9, Basel III/IV, AML/KYC |
| legal-ops                | Ch 22: Legal Operations and Compliance      | Build legal operations agents for contract review, NDA triage, IP protection, DSAR   |
| sales-revops-marketing   | Ch 23: Sales, RevOps & Marketing            | Build sales automation agents for prospecting, outreach, pipeline analysis, content   |
| supply-chain             | Ch 35: Supply Chain & Procurement           | Build procurement agents for vendor assessment, invoice reconciliation, logistics     |
| product-strategy         | Ch 36: Product Strategy                     | Build product management agents for PRDs, prioritisation, retrospectives             |
| hr-operations            | Ch 37: People & HR                          | Build HR agents for job descriptions, talent matching, offboarding workflows         |
| operations-intelligence  | Ch 38: Operations Intelligence              | Build operations agents for process audit, incident response, metrics dashboards     |
| agentic-office           | Ch 39: Agentic Office                       | Build productivity agents for task delegation, meeting intelligence, daily digests   |
| innovation               | Ch 40: Intrapreneurship & Innovation        | Build innovation agents for business model canvas, customer discovery, design sprints |

### Downloading Exercise Data

After installing a plugin, download the exercise data:

1. Go to the [Releases page](https://github.com/panaversity/agentfactory-business-plugins/releases/latest)
2. Download the zip you need:

| Download                                | What's Inside                   | Use With                  |
| --------------------------------------- | ------------------------------- | ------------------------- |
| `islamic-finance-full.zip`              | Everything                      | Complete setup / capstone |
| `islamic-finance-exercise-data.zip`     | 14 exercises + reference tables | Chapter exercises         |
| `islamic-finance-workflow-recipes.zip`  | 4 operational playbooks         | Production workflows      |
| `idfa-financial-architect-full.zip`     | Plugin + examples + evals       | Complete setup            |
| `idfa-financial-architect-examples.zip` | Example models (GP Waterfall)   | Quick start               |
| `banking-full.zip`                      | Everything                      | Complete setup / capstone |
| `legal-ops-full.zip`                    | Everything                      | Complete setup / capstone |
| `legal-ops-exercise-data.zip`           | 8 exercises                     | Chapter exercises         |
| `legal-ops-workflow-recipes.zip`        | 4 operational playbooks         | Production workflows      |

3. Unzip into your project:

```bash
unzip islamic-finance-exercise-data.zip -d my-project/
```

---

## For Other AI Agents

Only Claude Code / Cowork get full plugin functionality (auto-routing, commands, hooks). For other platforms, copy the skill content as custom instructions:

| Agent           | Instructions Path                 | What to Copy                              |
| --------------- | --------------------------------- | ----------------------------------------- |
| GitHub Copilot  | `.github/copilot-instructions.md` | Router SKILL.md + relevant product skills |
| VS Code Copilot | `.vscode/copilot-instructions.md` | Same                                      |
| Cursor          | `.cursorrules`                    | Same                                      |
| Codex           | `AGENTS.md` or system prompt      | Same                                      |


## 🤝 Contributing

We welcome contributions!

You can contribute by:

* Adding new domain plugins
* Improving existing skills
* Expanding documentation
* Building integrations with agent frameworks

This marketplace is maintained by [Panaversity](https://github.com/panaversity). Open a pull request to contribute.

---

## 🌍 AgentFactory Ecosystem

This project is part of the **AgentFactory ecosystem** for building agentic AI systems.

Learn more at **[The AI Agent Factory](https://agentfactory.panaversity.org)** — the complete guide to building and monetizing Digital FTEs.

Maintained by [Panaversity](https://github.com/panaversity).

---

## License

Repository-level: Apache-2.0 — see [LICENSE](./LICENSE). Individual plugins may have their own license terms (see each plugin's LICENSE file).


## Keywords
AI agents, agentic AI, autonomous agents, enterprise AI, business automation, AI workflows, financial AI, banking AI, legal AI, sales automation, AI plugins, LLM agents, digital employees, claude code plugins, islamic finance AI, regulatory compliance AI, MCP plugins, agent skills.
