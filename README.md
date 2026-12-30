![Web3 Security Tools Hub](https://v1xp5hnk8u.ufs.sh/f/5LqVy73WFfJVUAAYA2f6Sn54LtlV0mJ78oIfbEAKTkNZ91G3)

# Web3 Security Tools Hub

A curated list of AI tools for smart-contract security. Built and maintained by [pashov.com](https://pashov.com).

**How to choose:**
- 🛠️ **Want something you install and run yourself?** → [Free & Open Source](#free--open-source)
- 💼 **Want a managed platform or service?** → [Paid & Closed Source](#paid--closed-source)
- 🔤 **Looking for your language?** → jump straight from the Contents below.

![tools](https://img.shields.io/badge/tools-107-blue) ![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen) &nbsp; ⭐ = featured pick

## Contents

**Free & Open Source** — [Solidity / EVM (18)](#solidity--evm) · [Vyper (2)](#vyper) · [Rust / Solana (7)](#rust--solana) · [Move/Sui (5)](#movesui) · [ZK / Circom (1)](#zk--circom) · [NEAR (1)](#near) · [Cairo / Starknet (2)](#cairo--starknet) · [Multi-Language (32)](#multi-language)

**Paid & Closed Source** — [Solidity / EVM (10)](#solidity--evm-1) · [Rust / Solana (2)](#rust--solana-1) · [Multi-Language (27)](#multi-language-1)

---

## Free & Open Source

### Solidity / EVM

| Tool | What it does |
|------|--------------|
| ⭐ [pashov/skills](https://github.com/pashov/skills) | Full multi-pass Solidity audit skill |
| [0xsimao/0xsimao-ai](https://github.com/0xsimao/0xsimao-ai) | Accounting-first Solidity audit skill, 12 parallel lenses |
| [Archethect/sc-auditor](https://github.com/Archethect/sc-auditor) | Smart-contract security auditor skill |
| [auditmos/skills](https://github.com/auditmos/skills) | Smart-contract security audit skills |
| [cameronkarthik/base-audit-bot](https://github.com/cameronkarthik/base-audit-bot) | Audit bot tuned for Base contracts |
| [CDSecurity/cdsecurity-skills](https://github.com/CDSecurity/cdsecurity-skills) | Claude Code skills for contract security |
| [cholakovvv/foundry-poc-mainnet-fork](https://github.com/cholakovvv/foundry-poc-mainnet-fork) | Generates Foundry mainnet-fork PoCs |
| [Cyfrin/solskill](https://github.com/Cyfrin/solskill) | Secure-dev guardrails while you write Solidity |
| [DarkNavySecurity/contract-auditor](https://github.com/DarkNavySecurity/web3-skills/tree/main/contract-auditor) | Smart-contract audit skill |
| [GPTScan](https://github.com/GPTScan/GPTScan) | GPT + static analysis to catch logic bugs |
| [kadenzipfel/scv-scan](https://github.com/kadenzipfel/scv-scan) | Scans for common contract vulnerabilities |
| [Kann AI](https://github.com/Kann-Audits/model-alpha) | Web3 Security Model for Solidity Auditing |
| [KhomDev/priorart](https://github.com/KhomDev/priorart) | Checks findings against prior audits, scope and known issues |
| [melanke/defi-spec-driven](https://github.com/melanke/defi-builder-skills/tree/main/plugins/defi-spec-driven) | DeFi protocol design with threat-modeling |
| [monad-developers/ultrafuzz](https://github.com/monad-developers/ultrafuzz) | Agentic Solidity fuzzing and threat-hunting orchestrator with local dashboard and report |
| [quillai-network/qs_skills](https://github.com/quillai-network/qs_skills) | QuillAI security audit skills |
| [TarasBrilian/gebug-audit](https://github.com/TarasBrilian/gebug-audit) | EVM audit workflow for Claude Code with AI-driven findings and Foundry PoC validation |
| [zerocoolailabs/ZeroSkills](https://github.com/zerocoolailabs/ZeroSkills) | Vulnerability detector skill |

### Vyper

| Tool | What it does |
|------|--------------|
| [rafael-abuawad/fyzz](https://github.com/rafael-abuawad/skills/tree/main/fyzz) | Generates stateful Vyper fuzz suites with Hypothesis |
| [rafael-abuawad/vyper-auditor](https://github.com/rafael-abuawad/skills/tree/main/vyper-auditor) | Full multi-pass Vyper audit skill |

### Rust / Solana

| Tool | What it does |
|------|--------------|
| [0xCyrildev/dot](https://github.com/0xCyrildev/dot) | Agentic Solana upgrade blast-radius analysis from CPI traces, not source |
| [ChrisRanAn1/solana-spear-oss](https://github.com/ChrisRanAn1/solana-spear-oss) | 8 parallel agent python harness including judge, automatic merge result |
| [Frankcastleauditor/safe-solana-builder](https://github.com/Frankcastleauditor/safe-solana-builder) | Secure Rust/Solana development guardrails |
| [galacticcouncil/cl0wdit](https://github.com/galacticcouncil/hydration-node/blob/master/.claude/skills/security_audit/SKILL.md) | Rust AI auditor embedded in a node repo |
| [humblefool13/pashov-skills-solana](https://github.com/humblefool13/pashov-skills-solana) | Solana ports of Pashov skills: x-ray, auditor, and fuzzing |
| [SlotZeroSecurity/solana-token-extensions-security](https://github.com/SlotZeroSecurity/solana-token-extensions-security) | Evidence-first multi-agent audits of Solana Token-2022 integrations |
| [TodorBonchev/rust-auditor](https://github.com/TodorBonchev/rust-auditor) | Multi-agent audit skill for Solana programs (Anchor, native, Pinocchio) |

### Move/Sui

| Tool | What it does |
|------|--------------|
| [0xCyrildev/Chase](https://github.com/0xCyrildev/Chase) | Agentic dynamic analysis of executed Sui Move transactions |
| [exvulsec/sui-move-skill](https://github.com/exvulsec/sui-move-skill) | Autonomous Sui Move security audit skill for Codex |
| [kaveyjoe/SUIZERO](https://github.com/kaveyjoe/SUIZERO) | AI security audits for Sui Move |
| [pantheraudits/move-auditor](https://github.com/pantheraudits/move-auditor/) | Move smart-contract auditor |
| [sanbir/move-auditor-skills](https://github.com/sanbir/move-auditor-skills) | Audit skills for Move contracts |

### ZK / Circom

| Tool | What it does |
|------|--------------|
| [zksecurity/zk-skills](https://github.com/zksecurity/zk-skills) | Soundness, completeness and constraint review of Circom circuits |

### NEAR

| Tool | What it does |
|------|--------------|
| [SlotZeroSecurity/slotzero-yoctoarmor](https://github.com/SlotZeroSecurity/slotzero-yoctoarmor) | Multi-agent security audit framework for NEAR smart contracts |

### Cairo / Starknet

| Tool | What it does |
|------|--------------|
| [itsolaph/cairo-pocsmith](https://github.com/itsolaph/cairo-pocsmith) | Cairo audit skill that proves findings with snforge exploit tests |
| [keep-starknet-strange/starknet-skills](https://github.com/keep-starknet-strange/starknet-skills/tree/main/cairo-auditor) | cairo-auditor: Cairo/Starknet security review skill |

### Multi-Language

<details>
<summary><b>32 tools</b> — click to expand</summary>

| Tool | What it does |
|------|--------------|
| [0xiehnnkta/nemesis-auditor](https://github.com/0xiehnnkta/nemesis-auditor) | Adversarial security-audit agent skill |
| [0xRayaa/scoping-bee](https://github.com/0xRayaa/scoping-bee) | AI pre-audit scoping assistant |
| [33Audits/cca-audit-agent](https://github.com/33Audits/cca-audit-agent) | Uniswap CCA audit agent |
| [adshao/flounder](https://github.com/adshao/flounder) | Security automation for target prep, audit, exploit construction, and execution proof |
| [aeonfun/aeon](https://github.com/aeonfun/aeon) | Agent framework with sc-audit (invariant-first Solidity audits, fuzz proofs) and vuln-scanner |
| [akinsanmi60/iranti](https://github.com/akinsanmi60/iranti) | Bug hunting with 142 real incidents and exploit-tested findings |
| [bountyoperator/bounty-operator](https://github.com/bountyoperator/bounty-operator) | Pre-submission review skills and MCP server for bounty reports |
| [BradMoonUESTC/finite-monkey-engine](https://github.com/BradMoonUESTC/finite-monkey-engine) | AI engine for smart-contract audits |
| [digger-determsec/digger](https://github.com/digger-determsec/digger) | Evidence-gated multi-language smart-contract analyzer |
| [forefy/.context](https://github.com/forefy/.context) | Security audit skills bundle |
| [Gabson0x/bountyforge](https://github.com/Gabson0x/bountyforge) | Parallel bug-bounty agents for EVM, Move, Solana, TRON |
| [gdroz3r/drozer-lite](https://github.com/gdroz3r/drozer-lite) | Smart-contract vulnerability scanner |
| [hackenproof-public/skills](https://github.com/hackenproof-public/skills) | Bug-bounty triage skills |
| [han-sec/trident-fuzz-skill](https://github.com/han-sec/trident-fuzz-skill) | Fuzzing skill (Trident) |
| [heavyw8t/The-Judge](https://github.com/heavyw8t/The-Judge/tree/710e06a0cee1f43fc551952acce59e3c90fa2141/skill/judge) | Judges and scores audit findings |
| [itsdarktoday/auditcode](https://github.com/itsdarktoday/auditcode) | Autonomous multi-agent audit harness with static tools and Foundry PoCs |
| [J4X-Security/K.I.T](https://github.com/J4X-Security/K.I.T) | Reports already-known findings |
| [JoranHonig/grimoire](https://github.com/JoranHonig/grimoire) | Co-auditor skill that pairs with you |
| [KhomDev/realism-gate](https://github.com/KhomDev/realism-gate) | Checks exploit PoC tests and report claims before submission |
| [konstantinvelev/AI](https://github.com/konstantinvelev/AI) | Collection of Claude Code security skills |
| [Kritt-ai/open-kritt](https://github.com/Kritt-ai/open-kritt) | Orchestrates AI agents to find real vulnerabilities in code |
| [marchev/claudit](https://github.com/marchev/claudit) | Security findings reporting skill |
| [Monethic/monethic-maia](https://github.com/Monethic/monethic-maia) | Maia AI auditor |
| [OpenZeppelin/openzeppelin-skills](https://github.com/OpenZeppelin/openzeppelin-skills) | Secure development skills from OpenZeppelin |
| [PlamenTSV/plamen](https://github.com/PlamenTSV/plamen) | Autonomous web3 audit agent |
| [RASHMOR1/dlt-auditor](https://github.com/RASHMOR1/dlt-auditor) | Audit skill for DLT systems |
| [scabench-org/hound](https://github.com/scabench-org/hound) | Language-agnostic AI auditor |
| [shuvonsec/claude-bug-bounty](https://github.com/shuvonsec/claude-bug-bounty) | AI-assisted bug-bounty hunting |
| [slvDev/weasel](https://github.com/slvDev/weasel) | Solidity static analyzer you can talk to |
| [trailofbits/skills](https://github.com/trailofbits/skills) | Security dev & testing skills from Trail of Bits |
| [v1ktorrr0x/triage-report](https://github.com/v1ktorrr0x/triage-report) | Checks bug-bounty reports for evidence gaps before you submit |
| [ZealynxSecurity/krait](https://github.com/ZealynxSecurity/krait) | AI-first smart-contract auditor |

</details>

---

## Paid & Closed Source

### Solidity / EVM

| Tool | What it does |
|------|--------------|
| [AuditBase](https://www.auditbase.com/) | Smart-contract scanner |
| [Firepan](https://firepan.com/) | Security orchestration platform |
| [Octane](https://www.octane.security/) | AI security engineer for Solidity/EVM |
| [One Dollar Audit](https://www.onedollaraudit.com/) | AI Solidity audit report for a flat $1 |
| [QuillShield](https://shield.quillaudits.com/) | AI Solidity auditor with PoCs and pull request checks |
| [SafeToCall](https://safetocall.xyz/) | Pre-transaction token and contract risk checks for AI agents |
| [Solarizer](https://solarizer.io/) | AI security engine |
| [SolidityScan](https://solidityscan.com/) | Smart-contract scanning tool |
| [Veritas Protocol](https://www.veritasprotocol.com/) | AI security protocol |
| [Zellic V12](https://v12.zellic.io/) | Autonomous EVM auditor |

### Rust / Solana

| Tool | What it does |
|------|--------------|
| [HackHack](https://hackhack.ai/) | Autonomous Solana security reviews with runnable proof-of-concept exploits |
| [TNT House Risk-Data API](https://www.tnt-audit.com/risk-api) | Solana token risk scoring & on-chain insider-cluster detection API for AI trading agents |

### Multi-Language

<details>
<summary><b>27 tools</b> — click to expand</summary>

| Tool | What it does |
|------|--------------|
| [Almanax](https://www.almanax.ai/) | AI security engineer |
| [Almondo](https://almondo-labs.ai/) | AI smart-contract audits for EVM, Solana, Move, Stellar and Cosmos |
| [AuditHub](https://audithub.dev/) | Automated security scanner |
| [Auron](https://www.auron.xyz/) | Autonomous AI security researcher |
| [Bunzz](https://www.bunzz.dev/audit) | AI smart-contract audits |
| [Cantina Apex](https://cantina.xyz/solutions/code-analyzer/enterprise) | Enterprise AI code analyzer |
| [Cecuro](https://cecuro.ai/) | AI smart-contract auditing platform |
| [CertiK AI Auditor](https://aiauditor.certik.com/) | AI auditor for Solidity, Move and Solana Rust |
| [ChainGPT Auditor](https://www.chaingpt.org/smart-contract-auditor) | AI smart-contract auditor |
| [Critikalai](https://www.critikalai.com/) | AI security analysis |
| [GregoAI](https://grego.ai/) | AI security platform |
| [Guardix](https://guardix.io/) | AI-powered audits |
| [Hackerbane Aegis](https://hackerbane.com/aegis) | AI audit engine with Lean 4 formal verification |
| [Hakira](https://www.hakira.io/) | AI security platform |
| [Kritt.ai](https://kritt.ai/#about) | AI security built for blockchains |
| [Nethermind AuditAgent](https://auditagent.nethermind.io/) | AI audit agent from Nethermind |
| [Olympix](https://olympix.security/) | Pre-deployment security tooling |
| [Redvolt.ai](https://redvolt.ai/web3-auditor) | AI security auditor |
| [Savant Chat](https://savant.chat/) | Chat-based AI security audits |
| [Sherlock Audit Engine](https://sherlock.xyz/solutions/audit-engine) | Coordinated security review across LLMs, AI auditors and human researchers |
| [SherlockAI](https://sherlock.xyz/solutions/ai) | Security analysis agent |
| [Testmachine](https://testmachine.ai/) | AI security testing |
| [Wake Arena](https://wake-arena-stage.web.app/) | Vulnerability scanner |
| [webrainsec](https://webrainsec.io/) | AI-augmented contract security |
| [Winfunc](https://winfunc.com/) | Autonomous AI-native security audits |
| [Zerodrift](https://zerodrift.xyz/) | Autonomous security tool |
| [zkao](https://zkao.io/) | AI crypto audits |

</details>
