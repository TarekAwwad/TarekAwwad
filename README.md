# Tarek Awwad

**CTO & AI Architect working on agent governance, permissions and evaluation**

[Website](https://tarekawwad.com) · [LinkedIn](https://www.linkedin.com/in/tarekawwad) · [Writing](https://tarekawwad.com/writing/) · `hello@tarekawwad.com`

---

I'm a computer scientist by training and a product builder in practice. For over a decade I've worked on one question in different guises: how do you trust the output of a system built from many unreliable actors?

My PhD answered it for crowds of people: selecting reliable workers and controlling the quality of what they produce at scale. In blockchain, I answered it for machines, designing the Proof of Reputation validator-selection protocol. Now, at [Authrty](https://authrty.ai), I'm asking it of AI agents: what did an agent do, which tools did it use, what did it cost, and can you prove any of it?

## What I'm working on

### [Authrty](https://authrty.ai)

Trust infrastructure for AI agents: observability, verifiable identity and audit trails, so that teams can see and prove what their agents are doing. I'm co-founder and CTO, and I shape the product and its roadmap as much as the technology.


## Tools for coding agents

I use coding agents every day and trace every session in Langfuse. A few tools I built along the way:

| Project | What it is |
|---|---|
| [Check Your Agent](https://checkyouragent.dev/) | Local dashboard that shows Claude Code users their agent's activity, errors, context use and estimated costs, and helps them find out why a session got expensive. No account, no telemetry. Source-available ([repo](https://github.com/TarekAwwad/checkyouragent)); try it with `uvx checkyouragent --demo`. |
| [claude-ux-framework](https://github.com/TarekAwwad/claude-ux-framework) | Claude Code skill that makes agents do the UX work before writing UI code. Tested by building the same dashboard with and without it, then scoring both against a [30-check audit](https://github.com/TarekAwwad/claude-ux-framework/blob/main/docs/validation.md). |
| [langfuse-agent-tracing](https://github.com/TarekAwwad/langfuse-agent-tracing) | One installer to trace Claude Code, Codex and Antigravity CLI with Langfuse, self-hosted or cloud. |
| [model-tint](https://github.com/TarekAwwad/model-tint) | Colours your terminal background by the active Claude Code or Codex model, so you can see at a glance which model is running in each tab. |

## Writing & research

Essays (also on [my website](https://tarekawwad.com/writing/)):

- [Here is where $2K of my own Claude Code usage actually went](https://authrty.ai/blog/we-ran-a-forensic-audit-on-10-weeks-of-our-ctos-claude-code-usage-heres-where-2155-actually-went/) (2026): ten weeks of sessions run through Check Your Agent. Of $2,155 at API prices, $269 went on context I paid to carry but never needed.
- [Refine: Bringing Transparency to AI-Assisted Writing](https://tarekawwad.com/writing/refine-transparency-in-ai-assisted-writing/) (2025): measuring and disclosing how much an LLM contributed to a text, paragraph by paragraph.
- [Who are the dumpers? The Token-as-a-Product paradigm](https://tarekawwad.com/writing/token-as-a-product/) (2025): using churn analysis to find out who is dumping a token and why.
- [Fixing Cosmos Governance With Fully Homomorphic Encryption](https://tarekawwad.com/writing/fixing-cosmos-governance-with-fhe/) (2025): keeping votes secret while tallies stay verifiable.

Publications and technical reports (full list on [my website](https://tarekawwad.com/work/)):

- [CrowdED and CREX: Towards Easy Crowdsourcing Quality Control Evaluation](https://doi.org/10.1007/978-3-030-28730-6_18) (ADBIS 2019): an evaluation dataset of 300K+ contributions from 400 workers, and a framework for building and extending such datasets ([dataset](https://github.com/TarekAwwad/CrowdED), [framework](https://github.com/TarekAwwad/CREX)).
- [The Proof of Reputation protocol](https://github.com/KiFoundation/ki-yellowpapers/blob/master/KIYP3-PoR/KYP3_PoR_v0.1.pdf) (yellow paper, 2019): weights blockchain validators by earned, context-dependent reputation rather than stake alone. With J. Guyomard and R. Berrehili ([simulator](https://github.com/KiFoundation/ki-simulator)).
- [Assessing decentralization in DPoS environments](https://github.com/KiFoundation/ki-yellowpapers/blob/master/KIYP2-Decentralization/KIYP2-P1/main.pdf) (yellow paper, 2019): a quantitative look at how decentralized delegated proof-of-stake networks actually are. With J. Guyomard and R. Berrehili.
- [Context-aware worker selection for efficient quality control in crowdsourcing](https://theses.fr/2018LYSEI099) (PhD thesis, 2018): learns which worker profiles are reliable for which task types, then selects workers online from the available crowd.
- [Efficient Worker Selection Through History-Based Learning in Crowdsourcing](https://doi.org/10.1109/COMPSAC.2017.275) (COMPSAC 2017): uses past tasks to choose workers for new ones, with comparable and in some cases better quality for less time and budget.
- [Task Characterization for an Effective Worker Targeting in Crowdsourcing](https://doi.org/10.1109/HASE.2016.20) (HASE 2016): clusters tasks, then selects the most reliable group of workers for each type.

## Background

- **Interim CTO**, [Cheqd](https://cheqd.io) (2025–2026): steered the product and technical roadmaps of a decentralized identity network through a CTO transition.
- **Founder**, [Sydyk](https://sydyk.io) (since 2023): my consulting practice, advising technology companies on architecture, product scope and technical strategy.
- **Co-founder**, Invicta Stake (2021–2023): built a Cosmos validator operation; delegated funds reached $18M across three chains.
- **Chief Blockchain Architect** (2018–2025): designed Proof of Reputation and led the KiChain launch with the CTO, through public testnet and mainnet. The incentivized testnet drew 1,000+ entries and ran with 800+ concurrent validators.
- **Guest expert**, INSA Lyon (2019–2023): the computer science department's blockchain course, every year.
- **Teaching and research assistant**, University of Lyon 1 (2017–2018): taught software engineering.
- **PhD in computer science**, INSA Lyon and University of Passau (2014–2018): quality control in crowdsourcing systems.

<details>
<summary><strong>Earlier open-source work</strong></summary>
<br>

- [ki-desktop-wallet](https://github.com/KiFoundation/ki-desktop-wallet): desktop wallet for the KiChain, with staking, transaction signing and multisig.
- [ki-testnet-challenge](https://github.com/KiFoundation/ki-testnet-challenge): scripts and resources for the incentivized testnet.
- [ki-monitor](https://github.com/KiFoundation/ki-monitor): missed-block and node-sync monitoring for validators, with Slack alerts.
- [ki-networks](https://github.com/KiFoundation/ki-networks): resources for joining the KiChain testnet and mainnet.
- [CrowdED](https://github.com/TarekAwwad/CrowdED): crowdsourcing evaluation dataset, with 300K+ contributions from 400 workers over 500+ tasks, plus worker profiles and self-evaluations.
- [CREX](https://github.com/TarekAwwad/CREX): code base for building and extending crowdsourcing datasets, with task clustering and selection in Python and campaign-site generation in JavaScript.

</details>

If you're working on similar questions, or think I got something wrong, I'd like to hear from you: `hello@tarekawwad.com` or [LinkedIn](https://www.linkedin.com/in/tarekawwad).
