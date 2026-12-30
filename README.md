<p align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/header-phone.webp">
    <img src="assets/header.webp" width="100%" alt="Jesse Morgan. I run teams of AI coding agents and build the gates that prove their work is correct. Former Marine SIGINT team chief and Arabic instructor. Shown: Harakat, StickyFold, Mutawazin, OpenTraveler and RigRun.">
  </picture>
</p>

<p align="center">
  <b>Try it live:</b>
  <a href="https://jeranaias.github.io/harakat/">Harakat</a> ·
  <a href="https://jeranaias.github.io/mutawazin/">Mutawazin</a> ·
  <a href="https://thornveil-ai.github.io/datum/">Datum</a> ·
  <a href="https://thornveil-ai.github.io/opentraveler/">OpenTraveler</a> ·
  <a href="https://thornveil-ai.github.io/rigrun/">RigRun</a><br>
  <b>Find me:</b>
  <a href="https://www.linkedin.com/in/jessemorgan-ai">LinkedIn</a> ·
  <a href="https://x.com/jeranaias">X</a> ·
  <a href="https://www.instagram.com/jeranaias/">Instagram</a><br>
  <sub>M.S. in Computer Science in progress, Georgia Tech</sub>
</p>

## Featured open source

Every number here was measured, and its link shows how.

| Project | What it does, and what was measured |
| :--- | :--- |
| [**Harakat**](https://github.com/jeranaias/harakat) | Writes the vowel marks into Arabic text, in your browser. [Try it](https://jeranaias.github.io/harakat/).<br>**2.52 MB, 3.8%** of words wrong on new 2026 text: [the fewest of 26 systems](https://github.com/jeranaias/harakat/blob/main/SCOREBOARD.md), which go up to 1.6 GB. Harakat mini, **1.15 MB**, gets 4.1% and is the smallest of them all. |
| [**Mutawazin**](https://github.com/jeranaias/mutawazin) | Teaches you to touch-type Arabic, with every vowel mark. [Try it](https://jeranaias.github.io/mutawazin/).<br>The layout, by [@orchard0](https://github.com/orchard0), gives each hand [half the work](https://github.com/jeranaias/mutawazin#the-layout). The standard one splits it 40 to 60. |
| [**attnroute**](https://github.com/jeranaias/attnroute) | Gives AI coding agents the right context, caps oversized output and carries decisions across compactions.<br>**28 ms** median per hook and 118 ms at p95, over [144,802 live calls](https://github.com/jeranaias/attnroute/blob/master/docs/PRODUCTION_TELEMETRY.md). |
| [**RigRun**](https://github.com/thornveil-ai/rigrun) | A desktop AI assistant that runs on your own hardware, with no account. [Site](https://thornveil-ai.github.io/rigrun/).<br>Its server is one file of [**26 MiB**](https://github.com/thornveil-ai/rigrun/releases/latest), and its audit log shows tampering. Public beta. |
| [**OpenTraveler**](https://github.com/thornveil-ai/opentraveler) | Turns CAD files into routings, ballooned drawings and inspection sheets for the shop floor. [Demo](https://thornveil-ai.github.io/opentraveler/).<br>An engineer signs each release over the SHA-256 hash of its content. |
| [**Datum**](https://github.com/thornveil-ai/datum) | Tracks where every number of a hardware design comes from, and flags what went stale.<br>The [demo](https://thornveil-ai.github.io/datum/demo/) runs entirely in your browser. |
| [**Signet**](https://github.com/thornveil-ai/signet) | A fail-closed gate for what AI agents may do, with signed receipts. [PyPI](https://pypi.org/project/signet-sign/).<br>**3.2 ms** [median overhead](https://github.com/thornveil-ai/signet#readme), and [**1,783** tests](https://github.com/thornveil-ai/signet/actions/workflows/ci.yml) on every push. |
| [**Alchemist**](https://github.com/thornveil-ai/alchemist) | Translates C into safe Rust with a local model, and refuses what it cannot prove identical.<br>[zlib](https://github.com/thornveil-ai/alchemist/blob/main/docs/zlib_case_study.md), compressor and decompressor: **byte-identical** to the C original, with no `unsafe`. |

## Also shipping

- [**Nahawi**](https://github.com/jeranaias/nahawi): Arabic grammar correction. v1 is a research prototype; v2, meant to run in the browser beside Harakat, is in progress.
- [**Verano**](https://github.com/thornveil-ai/verano): C code ported to Rust, each port with a receipt that it behaves byte for byte like the original.
- [**Tessera**](https://github.com/jeranaias/tessera): a conformance gate that checks a system design against a rule pack and signs the result.
- [**Mycelium**](https://github.com/thornveil-ai/mycelium): AI inference across a mesh of different machines, which goes on when one of them fails.
- [**SPIRE**](https://github.com/jeranaias/spire): logistics software designed for the Marine Corps, which keeps working without a network.
- [**SchoolCircle**](https://github.com/groundworklms/SchoolCircleLMS): an offline learning platform where every answer cites the manual or refuses.
- [**Naval Letter Generator**](https://github.com/jeranaias/navalletterformat): SECNAV M-5216.5 letters in the browser. It lives on in [DonDocs](https://github.com/marinecoders/dondocs).

## In the workshop

Previews are on [Instagram](https://www.instagram.com/jeranaias/).

- **StickyFold**: a helper made of folded paper who lives on your Windows desktop. Say it or type it, and he moves windows, finds files, reads things out and passes messages to your coding chats. A prototype for now; free when he's ready.
- **Ordo Subterra**: a colony of black garden ants on a real-time clock, for the phone.
- **Hearer**: a wave field drawn by a shader, frame by frame, and scored with CC0 chamber instruments.
- **Local model swarms**: self-hosted models that read whole codebases, and a second round of them that tries to refute every finding.

<p align="center">
  <sub><code>Rust</code> · <code>Go</code> · <code>Python</code> · <code>TypeScript</code> · <code>WebGL / GLSL</code> · <code>Tauri</code> · <code>vLLM</code> · <code>Docker</code></sub>
</p>

<p align="center">
  <sub><b>Seeing a PR from me?</b> I pair static analysis with several models and reproducible tests. If a guard is redundant, just close it. Security issues go through private advisories.<br>
  <b>Contact:</b> <a href="https://www.linkedin.com/in/jessemorgan-ai">LinkedIn</a> · <a href="mailto:jeranaias@gmail.com">jeranaias@gmail.com</a></sub>
</p>
