# Awesome Solana Security

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Check links](https://github.com/accretion-xyz/awesome-solana-security/actions/workflows/links.yml/badge.svg)](https://github.com/accretion-xyz/awesome-solana-security/actions/workflows/links.yml)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

An opinionated, community-maintained map of the best resources for building, reviewing, breaking, and defending Solana systems.

The list favors primary sources, reproducible research, public reports, and tools that are useful in real review work. Inclusion is not an endorsement. Commercial products are identified where that context matters.

> **Responsible use:** Test only programs and infrastructure you own or have explicit permission to assess. Follow each bounty, competition, or CTF's scope and disclosure rules.

## Contents

- [Start here](#start-here)
- [Secure program development](#secure-program-development)
- [Security tools](#security-tools)
  - [AI-assisted review](#ai-assisted-review)
  - [Static analysis and formal verification](#static-analysis-and-formal-verification)
  - [Testing, fuzzing, and simulation](#testing-fuzzing-and-simulation)
  - [Reverse engineering](#reverse-engineering)
  - [Rust and dependency hygiene](#rust-and-dependency-hygiene)
- [CTFs, workshops, and vulnerable programs](#ctfs-workshops-and-vulnerable-programs)
- [Research papers and ecosystem studies](#research-papers-and-ecosystem-studies)
- [Security blogs and research teams](#security-blogs-and-research-teams)
- [Hacks, postmortems, and disclosures](#hacks-postmortems-and-disclosures)
- [Public audit reports](#public-audit-reports)
- [Operational security and incident response](#operational-security-and-incident-response)
- [Bug bounties and audit competitions](#bug-bounties-and-audit-competitions)
- [Related and historical lists](#related-and-historical-lists)
- [Contributing](#contributing)

## Start here

If you are new to Solana program security, a practical route through this repository is:

1. [Solana Program Security Course](https://solana.com/developers/courses/program-security) — A structured introduction to common vulnerabilities. The course is archived, so learn the concepts but verify code and APIs against current documentation.
2. [A Hitchhiker's Guide to Solana Program Security](https://www.helius.dev/blog/a-hitchhikers-guide-to-solana-program-security) — A broad, approachable review of the Solana threat model.
3. [100 Solana Tips](https://accretion.xyz/blog/100-solana-tips) — Accretion's field notes on design, implementation, testing, deployment, and operations.
4. [Sealevel Attacks](https://github.com/coral-xyz/sealevel-attacks) — Vulnerable native programs paired with secure Anchor implementations.
5. [Solana Common Attack Vectors](https://github.com/Ackee-Blockchain/solana-common-attack-vectors) — An example-driven catalogue maintained by Ackee.
6. [Verified Builds](https://solana.com/docs/programs/verified-builds) — Learn how users can compare deployed bytecode with published source.
7. [Solana Security.txt](https://github.com/neodyme-labs/solana-security-txt) — Publish a security contact inside your program so researchers can reach you privately.

## Secure program development

### Accounts, ownership, and data validation

- [Account Constraints](https://www.anchor-lang.com/docs/references/account-constraints) — Anchor's declarative checks for signers, owners, seeds, addresses, relationships, and custom invariants.
- [Account Types](https://www.anchor-lang.com/docs/references/account-types) — What Anchor's `Account`, `Signer`, `Program`, `UncheckedAccount`, and related wrappers do and do not validate.
- [Common Pitfalls in Solana Program Security](https://neodyme.io/en/blog/solana_common_pitfalls/) — Neodyme on missing signer and ownership checks, integer issues, duplicate mutable accounts, and instruction-sysvar misuse.
- [Solana Security: A Sealevel Attacker's Introduction](https://osec.io/blog/2022-03-14-solana-security-intro/) — OtterSec's auditor-oriented model of accounts, instructions, CPIs, PDAs, and common bugs.
- [Program Examples](https://github.com/solana-developers/program-examples) — Maintained native Rust, Anchor, Pinocchio, and client examples; useful for comparing framework behavior.
- [Solana Smart Contract Security Best Practices](https://github.com/slowmist/solana-smart-contract-security-best-practices) — SlowMist's checklist of Solana-specific attack classes and mitigations.

### Signers, authorities, PDAs, and CPIs

- [Authority Structures in Solana](https://accretion.xyz/blog/authority-structures) — Accretion on modeling authority, multisig, timelocks, upgrade control, and emergency powers.
- [Invocation Security: Navigating Vulnerabilities in Solana CPIs](https://blog.asymmetric.re/invocation-security-navigating-vulnerabilities-in-solana-cpis/) — Asymmetric Research on arbitrary CPI targets, confused-deputy behavior, and privilege propagation.
- [Understanding Program Derived Addresses](https://www.anchor-lang.com/docs/basics/pda) — Anchor's guide to seed derivation, canonical bumps, and account constraints.
- [Why You Should Always Use Canonical Bump Seeds](https://sec3.dev/blog/pda-bump-seeds) — Sec3's explanation of non-canonical PDA bugs and their remediation.
- [Multisig Security: The Need for Domain Separation](https://osec.io/blog/2025-02-22-multisig-security/) — OtterSec on replay resistance and safely binding approvals to their intended domain.
- [Solana Vulnerabilities That Aren't: Unpacking Common Misreports](https://blog.asymmetric.re/solana-vulnerabilities-that-arent-unpacking-common-misreports/) — Useful nuance on signer privilege, writable accounts, CPI behavior, and false positives.

### Tokens, extensions, and asset semantics

- [Token Extensions](https://solana.com/docs/tokens/extensions) — Official reference for Token-2022 extensions and their composability implications.
- [Token-2022 Token Extensions](https://neodyme.io/en/blog/token-2022) — Neodyme's security-oriented walkthrough of extension behavior integrators need to handle.
- [Compressed NFTs on Solana](https://accretion.xyz/blog/compressed-nfts-solana) — Accretion on concurrent Merkle trees, proofs, canopy depth, and integration hazards.
- [King of the SOL](https://osec.io/blog/2025-05-14-king-of-the-sol/) — OtterSec on direct lamport transfers, ownership semantics, and accounting assumptions.

### Arithmetic, economics, and oracles

- [SPL Token Swap Rounding](https://osec.io/blog/2022-04-26-spl-swap-rounding/) — OtterSec's analysis of rounding direction and value leakage in constant-product arithmetic.
- [Rounding Bugs](https://osec.io/blog/2024-01-18-rounding-bugs/) — Practical guidance for reviewing precision loss and attacker-amplified rounding.
- [LP Token Oracle Manipulation](https://osec.io/blog/2022-02-16-lp-token-oracle-manipulation/) — How apparently reasonable LP-token pricing can be manipulated.
- [Lending Protocol Disclosure](https://neodyme.io/en/blog/lending_disclosure) — Neodyme's responsible disclosure of a price-manipulation issue and the reasoning used to find it.
- [The Cost of Security](https://accretion.xyz/blog/cost-of-security) — Accretion's data-backed look at audit effort, codebase size, and review economics.

### Runtime, builds, deployment, and upgrades

- [Programs](https://solana.com/docs/core/programs) and [Program Execution](https://solana.com/docs/core/programs/program-execution) — Official foundations for loaders, accounts, sBPF execution, and CPI.
- [Deploying Programs](https://solana.com/docs/programs/deploying) — Official deployment, upgrade-authority, buffer, and close-account operations.
- [Verified Builds](https://solana.com/docs/programs/verified-builds) — Official reproducible-build and on-chain verification workflow.
- [How We Hacked Solana Verified Builds](https://accretion.xyz/blog/verified-builds) — Accretion's disclosure of verification-pipeline weaknesses and the broader lessons for build provenance.
- [The Solana eBPF Virtual Machine](https://www.anza.xyz/blog/the-solana-ebpf-virtual-machine) — Anza's tour of bytecode verification, memory regions, execution, and the runtime boundary.
- [Hidden IDL Instructions](https://accretion.xyz/blog/hidden-idl-instructions) — Accretion on overlooked instructions, incomplete interface review, and why deployed behavior must be the source of truth.
- [How Much Does a Solana Audit Cost?](https://accretion.xyz/blog/solana-audit-cost) — Scoping variables and practical preparation guidance for teams planning a review.

## Security tools

Tools accelerate a review; they do not establish that a program is safe. Pin versions, read the limitations, and validate every result manually.

### AI-assisted review

#### Services

- **[HackHack.ai](https://www.hackhack.ai/)** — Solana-specific AI auditor for Anchor, native Rust, and Pinocchio programs. It emphasizes findings paired with synthesized proof-of-concept tests. Hosted and commercial.
- [Trident Arena](https://tridentarena.xyz/) — Ackee's AI-assisted security review service for Solana programs, designed to complement manual audit work. Hosted and commercial.
- [AnchorScan](https://anchorscan.ca/) — AI-assisted Anchor analysis available through a hosted interface and local CLI.

#### Agent skills

- [Solana Auditor Skills](https://github.com/sanbir/solana-auditor-skills) — Open-source skill that orchestrates eight specialized review agents over Solana/Rust programs, with an optional deeper protocol-analysis pass.
- [auditor-skill](https://github.com/solanabr/auditor-skill) — Open-source agent skill covering Solana programs, full-stack and operational surfaces, with scoped checklists, PoC and fix-patch workflows, and optional local analysis tools.
- [Solana Audit Skill](https://github.com/Berektassuly/solana-audit-skill) — Evidence-oriented skill built around public-report taxonomy, release gates, transaction safety, Token-2022 policy, remediation verification, and structured reporting.

Review terms and data-handling policies before uploading private code. Before installing an agent skill, inspect its instructions and scripts, pin a reviewed commit, and understand the filesystem, shell, network, and sub-agent access it requests. Treat generated findings and proofs as untrusted input, and never substitute AI output for threat modeling, manual review, or independent testing.

### Static analysis and formal verification

- [Radar](https://github.com/Auditware/radar) — Open-source rule templates for scanning Rust and Anchor code for security patterns.
- [Sec3 X-Ray](https://sec3.dev/blog/xray) — Static analyzer for Solana programs; see the [Sec3 documentation](https://doc.sec3.dev/) for rule and workflow details.
- [Certora Solana Prover](https://docs.certora.com/en/latest/docs/solana/index.html) — Formal verification for Rust-based Solana programs using CVLR specifications.
- [Formal Verification for Solana Programs](https://osec.io/blog/2023-01-26-formally-verifying-solana-programs/) — OtterSec's case study on specifying and proving program properties.
- [FuzzDelSol](https://arxiv.org/abs/2309.03006) — Research prototype for transaction-level fuzzing and vulnerability detection against Solana programs.

### Testing, fuzzing, and simulation

- [Crucible](https://github.com/asymmetric-research/crucible) — Coverage-guided invariant fuzzing for Solana programs, built on LibAFL and LiteSVM; start with [Asymmetric's introduction](https://blog.asymmetric.re/introducing-crucible-an-invariant-fuzzing-framework-for-solana/).
- [Trident](https://github.com/Ackee-Blockchain/trident) — Stateful, manually guided fuzzing framework for Solana and Anchor programs.
- [Riverguard](https://riverguard.neodyme.io/) — Neodyme's service for mutating real transactions to find post-deployment validation bugs; see the [introduction](https://neodyme.io/en/blog/riverguard_1_intro/), [onboarding guide](https://neodyme.io/en/blog/riverguard-onboarding/), and [mutation rules](https://neodyme.io/blog/riverguard_3_fuzzcases/).
- [LiteSVM](https://github.com/LiteSVM/litesvm) — Fast, lightweight Solana VM for program tests and fuzzing harnesses.
- [Mollusk](https://github.com/anza-xyz/mollusk) — Anza's lightweight program-test harness for directly processing instructions and checking effects.
- [solana-bankrun](https://github.com/kevinheavey/solana-bankrun) — Fast TypeScript test environment built around `solana-program-test`.
- [Surfpool](https://github.com/txtx/surfpool) — Local Solana development network with mainnet state-loading and debugging workflows.
- [solana-program-test](https://docs.rs/solana-program-test/) — The canonical in-process Rust test framework for programs and cross-program interactions.

- [Preparing a Solana AMM for an Audit and a Jupiter Review](https://www.zealynx.io/research/smart-contracts/solana-amm-audit-integration-prep) — Zealynx's free guide to Jupiter quote-parity testing, rounding edge cases, fixture/build consistency, and audit-scope evidence, with a copyable integration sheet.

### Reverse engineering

- [Solana Data Reverser](https://sdr.accretion.xyz/) — Accretion's browser-based decoder for unknown Solana account data; the [source is public](https://github.com/accretion-xyz/solana-data-reverser).
- [Reverse Engineering Solana Programs](https://osec.io/blog/2022-08-27-reverse-engineering-solana/) — OtterSec's methodology for inspecting sBPF binaries with Binary Ninja.
- [Binary Ninja eBPF/Solana Plugin](https://github.com/otter-sec/bn-ebpf-solana) — Architecture and helper plugin used in OtterSec's reversing workflow.
- [IDLGuesser](https://github.com/sec3-service/IDLGuesser) — Recovers candidate Anchor IDLs from deployed binaries.
- [Jumping Around in the VM](https://osec.io/blog/2023-12-11-jumping-around-in-the-vm/) — OtterSec on Solana VM control flow and low-level execution details.
- [Rust, Realloc, and References](https://osec.io/blog/2022-12-09-rust-realloc-and-references/) — A useful low-level case study in compiler assumptions and memory behavior.

### Rust and dependency hygiene

- [cargo-audit](https://github.com/rustsec/rustsec/tree/main/cargo-audit) — Checks `Cargo.lock` against the RustSec advisory database.
- [cargo-deny](https://github.com/EmbarkStudios/cargo-deny) — Enforces advisory, license, source, and dependency policies.
- [cargo-geiger](https://github.com/geiger-rs/cargo-geiger) — Surfaces `unsafe` usage in a crate and its dependency graph.
- [cargo-fuzz](https://github.com/rust-fuzz/cargo-fuzz) — libFuzzer integration for Rust targets, parsers, and pure business logic.
- [proptest](https://github.com/proptest-rs/proptest) — Property-based testing with shrinking.
- [Kani](https://github.com/model-checking/kani) — Bounded model checking for Rust components and invariants.
- [Miri](https://github.com/rust-lang/miri) — Detects classes of undefined behavior in Rust code that can run under the interpreter.

## CTFs, workshops, and vulnerable programs

- [Neodyme Solana CTF Archive](https://github.com/neodyme-labs/solana-ctf) — The best single index of public Solana challenges, including Neodyme Workshop levels, Secret Store, Legit Bank, Bugchain, Solfire, Darksols, Halborn CTF, Moar Horse, Cashio, Solhana, Pool, and League of Lamports.
- [Neodyme Breakpoint Workshop](https://workshop.neodyme.io/) — Browser-based vulnerable-program workshop with a [public challenge repository](https://github.com/neodyme-labs/neodyme-breakpoint-workshop).
- [Solana Auditors Bootcamp](https://github.com/Ackee-Blockchain/Solana-Auditors-Bootcamp) — Ackee's lesson-based security course with code, tests, exercises, and a final CTF.
- [sol-ctf-framework](https://github.com/otter-sec/sol-ctf-framework) — OtterSec's framework for authoring and running Solana CTF challenges.
- [Cashio Exploit Workshop](https://github.com/PwnedNoMore/cashio-exploit-workshop) — A hands-on reconstruction of the Cashio exploit.
- [Halborn Rust/Solana CTF](https://github.com/HalbornSecurity/CTFs/tree/master/HalbornCTF_Rust_Solana) — Solana-focused challenges covering implementation and protocol mistakes.

CTFs are safe environments for exploit development. Do not replay their techniques against live targets without explicit authorization.

## Research papers and ecosystem studies

- [Fuzz on the Beach: Fuzzing Solana Smart Contracts](https://arxiv.org/abs/2309.03006) — Introduces FuzzDelSol and evaluates transaction generation and security-oracle design.
- [Defying the Odds: Solana's Unexpected Resilience in Spite of Security Challenges](https://arxiv.org/abs/2406.13599) — Empirical analysis of incidents, decentralization, and network resilience.
- [Exploring Vulnerabilities and Concerns in Solana Smart Contracts](https://arxiv.org/abs/2504.07419) — Taxonomy and analysis of contract-level weakness patterns.
- [SseRex: Static Detection of Solana Smart Contract Security Bugs](https://arxiv.org/abs/2603.16349) — Research on recovering higher-level semantics from Rust/Solana binaries for vulnerability detection.
- [Solana Security Ecosystem Review 2025](https://sec3.dev/report) — Sec3's ecosystem-scale review of vulnerabilities, audits, tooling, and trends.
- [STRIDE: State of Solana Program Security](https://stride.asymmetric.re/first-findings) — Asymmetric Research's findings from ecosystem-wide proactive review.

For papers, distinguish an evaluated prototype from a maintained production tool. Check the dataset, artifact availability, false-positive rate, and supported compiler/runtime versions before relying on results.

## Security blogs and research teams

### Accretion

- [Accretion Research](https://accretion.xyz/blog) — All articles and technical disclosures.
- [100 Solana Tips](https://accretion.xyz/blog/100-solana-tips) — Dense, practical advice across the full program lifecycle.
- [How We Hacked Solana Verified Builds](https://accretion.xyz/blog/verified-builds) — Build verification and supply-chain disclosure.
- [Authority Structures in Solana](https://accretion.xyz/blog/authority-structures) — Designing and reviewing privileged control.
- [Hidden IDL Instructions](https://accretion.xyz/blog/hidden-idl-instructions) — Why interface metadata can hide reachable behavior.
- [Compressed NFTs on Solana](https://accretion.xyz/blog/compressed-nfts-solana) — Security-relevant mechanics of state compression.
- [The Cost of Security](https://accretion.xyz/blog/cost-of-security) — Audit effort and security-economics research.
- [How Much Does a Solana Audit Cost?](https://accretion.xyz/blog/solana-audit-cost) — Scoping and readiness guidance.
- [Public Audit Reports](https://github.com/accretion-xyz/audit-reports) — Accretion's published assessments.

### OtterSec

- [OtterSec Blog](https://osec.io/blog) — Solana research, incident analysis, reverse engineering, cryptography, and formal methods.
- [Solend Rent Thief](https://osec.io/blog/2022-08-19-solend-rent-thief/) — Account closure, rent, and protocol accounting.
- [Reverse Engineering Solana Programs](https://osec.io/blog/2022-08-27-reverse-engineering-solana/) — Binary analysis methodology.
- [Rust, Realloc, and References](https://osec.io/blog/2022-12-09-rust-realloc-and-references/) — Compiler and memory-safety edge cases.
- [Formally Verifying Solana Programs](https://osec.io/blog/2023-01-26-formally-verifying-solana-programs/) — Applied formal methods.
- [Rounding Bugs](https://osec.io/blog/2024-01-18-rounding-bugs/) — Precision and economic invariants.
- [Multisig Security](https://osec.io/blog/2025-02-22-multisig-security/) — Domain separation and replay resistance.
- [King of the SOL](https://osec.io/blog/2025-05-14-king-of-the-sol/) — Lamport transfer semantics.

### Neodyme

- [Neodyme Blog](https://neodyme.io/en/blog) — Solana application, runtime, consensus, and infrastructure security.
- [Common Pitfalls in Solana Program Security](https://neodyme.io/en/blog/solana_common_pitfalls/) — Foundational vulnerability catalogue.
- [The Solana Core, Part 1](https://neodyme.io/en/blog/solana_core_1/) and [Part 2](https://neodyme.io/en/blog/solana_core_2) — Runtime and validator internals.
- [Token-2022 Token Extensions](https://neodyme.io/en/blog/token-2022) — Extension-aware integration review.
- [Solana Consensus](https://neodyme.io/en/blog/solana_consensus/) — A security practitioner's view of consensus mechanics.
- [Riverguard](https://neodyme.io/en/blog/riverguard_1_intro/) — Post-deployment transaction mutation.
- [Public Reports](https://neodyme.io/en/reports/) — Published client and protocol assessments.

### Asymmetric Research

- [Asymmetric Research Blog](https://blog.asymmetric.re/) — Protocol, runtime, cryptography, fuzzing, and proactive ecosystem research.
- [Invocation Security](https://blog.asymmetric.re/invocation-security-navigating-vulnerabilities-in-solana-cpis/) — CPI threat modeling and validation.
- [Solana p-token: Catching a Bug Before Mainnet](https://blog.asymmetric.re/solana-p-token-catching-a-bug-before-mainnet/) — Pre-deployment protocol review.
- [Across Solana Event Spoofing](https://blog.asymmetric.re/across-solana-event-spoofing/) — Cross-chain event authenticity and averted loss.
- [Threat Contained: marginfi Flash Loan Vulnerability](https://blog.asymmetric.re/threat-contained-marginfi-flash-loan-vulnerability/) — Responsible disclosure of a high-impact logic issue.
- [Introducing Crucible](https://blog.asymmetric.re/introducing-crucible-an-invariant-fuzzing-framework-for-solana/) — Invariant fuzzing design and examples.
- [Introducing STRIDE](https://blog.asymmetric.re/introducing-stride-a-security-program-for-the-solana-ecosystem/) — Proactive ecosystem defense.

### Anza

- [Anza Blog](https://www.anza.xyz/blog) — Agave, runtime, validator, and protocol engineering.
- [Agave Network Patch Root Cause Analysis](https://www.anza.xyz/blog/agave-network-patch-root-cause-analysis) — Validator vulnerability analysis and remediation.
- [web3.js Exploit Root Cause Analysis](https://www.anza.xyz/blog/web3-js-exploit-root-cause-analysis) — JavaScript package supply-chain compromise analysis.
- [Precompile Alignment Bug Root Cause Analysis](https://www.anza.xyz/blog/precompile-alignment-bug-root-cause-analysis) — Consensus-sensitive parsing and alignment.
- [January 2026 Gossip and Vote Processing Security Patch Summary](https://www.anza.xyz/blog/january-2026-gossip-and-vote-processing-security-patch-summary) — Coordinated validator hardening.
- [Strengthening Solana: The InvalidaTor Team](https://www.anza.xyz/blog/strengthening-solana-the-invalidator-team) — Anza's offensive-security and fuzzing work.
- [Public Security Audits](https://github.com/anza-xyz/security-audits) — Audits of Solana/Agave components and related software.

### Helius

- [Helius Blog](https://www.helius.dev/blog/) — Developer and infrastructure research.
- [A Hitchhiker's Guide to Solana Program Security](https://www.helius.dev/blog/a-hitchhikers-guide-to-solana-program-security) — Program-security overview.
- [A Complete History of Solana Hacks](https://www.helius.dev/blog/solana-hacks) — Chronological incident reference with technical summaries.
- [How to Build a Secure AI Agent on Solana](https://www.helius.dev/blog/how-to-build-a-secure-ai-agent-on-solana) — Key management, permissions, simulation, and agent-specific threat modeling.
- [Bringing Slashing to Solana](https://www.helius.dev/blog/bringing-slashing-to-solana) — Consensus incentives and validator accountability.

### Sec3

- [Sec3 Blog](https://sec3.dev/blog) — Audit methodology, vulnerability patterns, tooling, and ecosystem data.
- [How to Audit Solana Smart Contracts](https://sec3.dev/blog/how-to-audit-solana-smart-contracts-part-1-a-systematic-approach) — Four-part series: systematic review, [automated scanning](https://sec3.dev/blog/how-to-audit-solana-smart-contracts-part-2-automated-scanning), [penetration testing](https://sec3.dev/blog/how-to-audit-solana-smart-contracts-part-3-penetration-testing), and [Anchor](https://sec3.dev/blog/how-to-audit-solana-smart-contracts-part-4-the-anchor-framework).
- [PDA Bump Seeds](https://sec3.dev/blog/pda-bump-seeds) — Canonical derivation and exploitability.
- [X-Ray](https://sec3.dev/blog/xray) — Static analysis for Solana programs.
- [Solana Security Ecosystem Review](https://sec3.dev/report) — Annual ecosystem research.
- [Public Audit Reports](https://github.com/sec3-service/reports) — Sec3's published reports.

### More teams worth following

- [Ackee Blockchain](https://ackee.xyz/blog/) — Trident, program-security education, and Solana research.
- [Zellic](https://www.zellic.io/blog) — Protocol-security research and incident analysis.
- [Trail of Bits](https://blog.trailofbits.com/) — Broader systems, cryptography, compiler, and smart-contract security research.
- [Halborn](https://www.halborn.com/blog) — Incident explainers and protocol-security articles.

## Hacks, postmortems, and disclosures

### Incident indexes

- [A Complete History of Solana Hacks](https://www.helius.dev/blog/solana-hacks) — Solana-focused chronology and technical summaries.
- [DeFiLlama Hacks](https://defillama.com/hacks) — Filterable loss database; select Solana to narrow results.
- [Rekt Leaderboard](https://rekt.news/leaderboard/) — Narrative incident coverage and loss rankings.
- [Solodit](https://solodit.cyfrin.io/) — Searchable vulnerability and audit-finding database; filter for Solana.

Loss totals and root-cause labels differ between trackers. Prefer the affected project's postmortem or the responsible disclosure when one exists.

### Technical postmortems and disclosures

- [Slope Wallet Incident](https://solana.com/news/8-2-2022-application-wallet-incident) — Solana ecosystem investigation into the August 2022 key-compromise incident.
- [Raydium Detailed Postmortem](https://raydium.medium.com/detailed-post-mortem-and-next-steps-d6d6dd461c3e) — Compromised admin authority, exploit path, and remediation.
- [Cashio Hack Explained](https://www.halborn.com/blog/post/explained-the-cashio-hack-march-2022) and [Cashio Exploit Workshop](https://github.com/PwnedNoMore/cashio-exploit-workshop) — Root cause plus a hands-on reconstruction.
- [Agave Network Patch Root Cause Analysis](https://www.anza.xyz/blog/agave-network-patch-root-cause-analysis) — Coordinated disclosure of a validator vulnerability.
- [web3.js Exploit Root Cause Analysis](https://www.anza.xyz/blog/web3-js-exploit-root-cause-analysis) — Supply-chain compromise affecting published JavaScript packages.
- [Precompile Alignment Bug Root Cause Analysis](https://www.anza.xyz/blog/precompile-alignment-bug-root-cause-analysis) — Consensus-sensitive precompile parsing.
- [January 2026 Security Patch Summary](https://www.anza.xyz/blog/january-2026-gossip-and-vote-processing-security-patch-summary) — Gossip and vote-processing issues fixed through coordinated release.
- [How We Hacked Solana Verified Builds](https://accretion.xyz/blog/verified-builds) — Accretion's verification-infrastructure disclosure.
- [Across Solana Event Spoofing](https://blog.asymmetric.re/across-solana-event-spoofing/) — A cross-chain spoofing issue remediated before loss.
- [marginfi Flash Loan Vulnerability](https://blog.asymmetric.re/threat-contained-marginfi-flash-loan-vulnerability/) — High-impact program logic flaw caught through proactive review.
- [Solend Rent Thief](https://osec.io/blog/2022-08-19-solend-rent-thief/) — OtterSec's account-lifecycle disclosure.
- [Lending Protocol Disclosure](https://neodyme.io/en/blog/lending_disclosure) — Neodyme's oracle-manipulation disclosure.
- [Loopscale Hack Explained](https://www.halborn.com/blog/post/explained-the-loopscale-hack-april-2025) — Analysis of the April 2025 lending-market incident.

## Public audit reports

Read the exact scope, commit hash, assumptions, severity model, date, and remediation status. A report is evidence of a particular review—not a permanent security guarantee.

### Solana-focused report libraries

- [Accretion](https://github.com/accretion-xyz/audit-reports)
- [OtterSec](https://osec.io/audits)
- [Neodyme](https://neodyme.io/en/reports/)
- [Sec3](https://github.com/sec3-service/reports)
- [Anza](https://github.com/anza-xyz/security-audits)

### Broader report libraries with Solana work

- [Zellic](https://github.com/Zellic/publications)
- [Trail of Bits](https://github.com/trailofbits/publications/tree/master/reviews)
- [Certora](https://www.certora.com/reports)
- [Halborn](https://www.halborn.com/audits)
- [Solodit](https://solodit.cyfrin.io/) — Aggregates findings from public reports and competitions.
- [Cantina Portfolio](https://cantina.xyz/portfolio) — Filter for Solana engagements.
- [Sherlock Contests](https://audits.sherlock.xyz/contests) — Public competition results and reports.
- [Code4rena Reports](https://code4rena.com/reports) — Public contest reports; search for Solana codebases.

## Operational security and incident response

- [SOS Standard — Solana Organization Security](https://publish.obsidian.md/sos/standard/README) — Accretion's open, work-in-progress framework for Solana protocol teams, with four maturity levels, Solana-specific operational controls, implementation guides, auditor checklists, and document templates.
- [Solana Security Initiatives](https://solana.com/news/solana-ecosystem-security) — Ecosystem programs for prevention, detection, and response.
- [STRIDE](https://blog.asymmetric.re/introducing-stride-a-security-program-for-the-solana-ecosystem/) — Proactive ecosystem-wide review by Asymmetric Research.
- [SEAL 911](https://securityalliance.org/seal-911) — Emergency channel connecting projects with vetted incident responders.
- [Solana Security.txt](https://github.com/neodyme-labs/solana-security-txt) — Put a private disclosure contact in deployed program metadata.
- [Verified Builds](https://solana.com/docs/programs/verified-builds) — Give users and monitors a way to compare source with deployed bytecode.
- [Sec3 Nonce and Multisig Monitoring](https://sec3.dev/free-tools/nonce-multisig-monitoring) — Monitoring for durable-nonce and Squads multisig activity.
- [Squads Documentation](https://docs.squads.so/) — Operational reference for Solana multisig custody and policy design.
- [Agave Security Policy](https://github.com/anza-xyz/agave/security) — Reporting path and disclosure expectations for validator/runtime vulnerabilities.

Before launch, define owners for upgrade authority, treasury, oracle response, RPC/infrastructure, communications, and legal coordination. Rehearse pausing or containment, preserve logs, and keep responder contact paths outside the system that may be compromised.

## Bug bounties and audit competitions

- [Immunefi Bug Bounties](https://immunefi.com/bug-bounty/) — Search for Solana projects and read each program's scope and proof-of-concept rules.
- [HackenProof Programs](https://hackenproof.com/programs) — Web3 bug bounty and vulnerability-coordination platform with Solana-tagged programs and managed triage.
- [Cantina Competitions](https://cantina.xyz/competitions) — Time-boxed reviews and invite-only security work.
- [Sherlock](https://audits.sherlock.xyz/contests) — Audit contests with public results.
- [Agave Security Policy](https://github.com/anza-xyz/agave/security) — Official reporting guidance for the Solana validator client.

Never assume a deployed program is in scope. Confirm the exact program ID, cluster, asset, severity criteria, testing restrictions, safe-harbor terms, and disclosure process before testing.

## Related and historical lists

- [Solsec](https://github.com/sannykim/solsec) — Influential early collection of Solana auditing resources, exploits, public reports, and CTFs. Treat it as a historical snapshot and expect some stale links.
- [0xMacro's Awesome Solana Security](https://github.com/0xMacro/awesome-solana-security) — Broad companion list spanning learning material, vulnerable programs, codebases, audit reports, tools, and security research.

## Contributing

New resources, corrections, and removals are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. A good entry is:

- directly relevant to Solana security;
- technically substantive and accessible without registration where possible;
- linked to the primary source;
- described neutrally in one sentence; and
- placed in the most specific section without unnecessary duplication.

Use the [resource request form](https://github.com/accretion-xyz/awesome-solana-security/issues/new?template=add-resource.yml) if you do not want to open a pull request.

This list is maintained by [Accretion](https://accretion.xyz/) and the Solana security community.
