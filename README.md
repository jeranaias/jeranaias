### Jesse Morgan

AI engineer. I build software by running teams of AI coding agents — and most of my effort goes into the part that makes that trustworthy: gates, tests, and proofs that what the agents built is actually correct.

Former Marine Corps signals-intelligence team chief and Arabic instructor. M.S. Computer Science in progress at Georgia Tech.

**Verified output, not vibes**

| Project | What it is | Proof point |
| --- | --- | --- |
| [datum](https://github.com/jeranaias/datum) | Hardware design provenance: tracks inputs, staleness, verification evidence, and human-gated releases | Apache-2.0 · [Live demo](https://jeranaias.github.io/datum/demo/) · CI + measured status |
| [opentraveler](https://github.com/jeranaias/opentraveler) | STEP-to-ERP manufacturing routing, ballooned 2D drawings, and inspection release gates | Apache-2.0 · [Live demo](https://jeranaias.github.io/opentraveler/demo/) · SHA-256 sign-off |
| [tessera](https://github.com/jeranaias/tessera) | Domain-agnostic conformance gate (OPA/Rego + SysMLv2/XMI) emitting Ed25519-signed, hash-chained receipts | Apache-2.0 · Go + Python adapters |
| [attnroute](https://github.com/jeranaias/attnroute) | Context routing for Claude Code — the right files in the prompt, per turn | MIT · 29 stars · PEP 562 profiled |
| [signet](https://github.com/thornveil-ai/signet) | Policy gate that checks every action an LLM agent proposes before it runs | Apache-2.0 · on [PyPI](https://pypi.org/project/signet-sign/) |
| [auspex](https://github.com/jeranaias/auspex) | Signet-gated, scope-as-code AI red team platform in Go (13 checks, 22 bounded wrappers, RFC 3161 audit) | AGPL-3.0 / Commercial · 17 Go packages |
| [SPIRE](https://github.com/jeranaias/spire) | Contested-logistics operating system for the USMC. Offline, role-shaped views. | [Live demo](https://spire-mdm.fly.dev) · 517 commits |
| [SchoolCircle](https://github.com/groundworklms/SchoolCircleLMS) | Grounded, offline LMS: every answer cites the manual or refuses | [Live app](https://schoolcircle.tannerwhite.net) · 249 of 349 commits |
| [harakat](https://github.com/jeranaias/harakat) | Arabic diacritization | 2.29% DER in 6.7 MB · 62x smaller than SOTA |
| [nahawi](https://github.com/jeranaias/nahawi) | Arabic grammatical error correction | 78.84% F0.5 on QALB-2014 · 124M params |
| [defense-trackers](https://defense-trackers.github.io) | Open defense-innovation datasets, hash-chained and reproducible | Live site |
| [Naval Letter Generator](https://github.com/jeranaias/navalletterformat) | SECNAV M-5216.5 correspondence, offline on NMCI | The original behind [DonDocs](https://github.com/marinecoders/dondocs), now used across Marine Corps commands |

**Private, available to discuss:** **alchemist** (C-to-Rust translation on a local LLM where every function is verified against the compiled C original — disagree on one byte and it doesn't ship; zlib round-trips byte-exact, 667 commits), an autonomy stack for uncrewed surface vessels built by seven coordinated Claude Code agent teams (1,300+ merged pull requests), and a governed red-team agent.

**Seeing a PR from me?** I use local static analysis and multi-model triage to surface candidate bugs, reproduce with a test where feasible, and welcome maintainer feedback or quick closes if a guard is redundant. Security-sensitive issues are routed to private advisories rather than public PRs.

`Python` · `Go` · `Rust` · `TypeScript` · `Docker` · `PyTorch` · `Local vLLM` · `Claude Code`

**Reach me:** [LinkedIn](https://www.linkedin.com/in/jessemorgan-ai) · [jeranaias@gmail.com](mailto:jeranaias@gmail.com)
