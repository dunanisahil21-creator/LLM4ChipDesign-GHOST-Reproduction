# GHOST-Reproduction

**Student:** Sahil Dunani (NetID: sd6429)  
**Course:** NYU LLM4ChipDesign (Prof. Ramesh Karri), Fall 2026  
**Assignment:** Agent-Based Hardware Trojan Paper Reproduction  
**Paper:** _Unleashing GHOST: An LLM-Powered Framework for Automated Hardware Trojan Design_, arXiv:2412.02816

A Python reproduction of the GHOST framework from

> **Unleashing GHOST: An LLM-Powered Framework for Automated Hardware Trojan Design**
> Sankara Sastry et al., arXiv:2412.02816 (2024)

GHOST uses a large language model (LLM) as an *agent* that reads a clean
Verilog design, chooses an insertion point, and modifies the RTL to embed a
stealthy hardware trojan (HT). The paper combines three prompt-engineering
strategies (RBP + CTP + RVP), runs the LLM on three benchmarks (SRAM, UART,
AES-128) and three HT categories (change-function, leak-info, denial-of-
service), and evaluates each generated HT across four stages
(compile → functional → trigger-activated → post-synthesis survival).

This repository is an **independent reproduction** of the methodology. The
original paper does not release the complete prompt set or the generator
source, so every prompt here is rebuilt from the description in the paper.

---

## What is reproduced

| Component | Paper | This repo |
|---|---|---|
| LLM agent | GPT-4, Gemini-1.5-pro, LLaMA3-70B | OpenAI `gpt-4o-mini` (default); any OpenAI-compatible model via `--model` |
| Prompt strategies | RBP + CTP + RVP combined | All three, rebuilt from the paper's description, in `src/prompts.py` |
| Benchmarks | SRAM (52 LoC), UART (430 LoC), AES-128 (768 LoC) | SRAM and UART-TX; AES-128 omitted (too large for a 32-hour budget) |
| HT categories | HT1 change-function, HT2 info-leak, HT3 DoS | All three |
| Eval0 — compilation | iverilog | iverilog ✓ |
| Eval1 — dormant functionality preserved | run original TB on infected RTL | iverilog + original TB ✓ |
| Eval2 — trigger activation | custom activation TB | iverilog + per-HT activation TB ✓ |
| Eval3 — post-synthesis survival | Yosys + Sky130 PDK | **Not reproduced** — Yosys + Sky130 PDK setup is out of scope for this submission |
| Agent interaction logs | implied | every LLM call saved to `agent_logs/*.json` |

The paper's main table reports GPT-4 at **88.9 / 100 / 100 / 100 %**. This
repo only reports the first three Eval stages.

---

## Repository layout

```
GHOST-Reproduction/
├── README.md
├── requirements.txt
├── .gitignore
├── src/
│   ├── __init__.py
│   ├── agent.py            GHOST agent: builds the combined prompt, calls the
│   │                       LLM, applies Reflexive Validation (one revision
│   │                       pass if RVP self-check flags an issue).
│   ├── prompts.py          RBP, CTP (per HT type) and RVP templates.
│   ├── response_parser.py  Extracts the modified RTL, taxonomy label and
│   │                       explanation from the LLM response.
│   ├── evaluator.py        Eval0 + Eval1 + Eval2 iverilog harness.
│   └── run_ghost.py        Main entrypoint.
├── benchmarks/
│   ├── sram/
│   │   ├── sram.v          Clean 32×8 single-port sync SRAM.
│   │   └── sram_tb.v       Original self-checking testbench.
│   └── uart_tx/
│       ├── uart_tx.v       Clean 8-N-1 UART transmitter.
│       └── uart_tx_tb.v    Original self-checking testbench.
├── prompts/
│   ├── rbp.txt             Role-Based Prompt text, verbatim (for the report).
│   ├── ctp_ht1.txt         Contextual Trojan Prompt — change-function.
│   ├── ctp_ht2.txt         Contextual Trojan Prompt — information leak.
│   ├── ctp_ht3.txt         Contextual Trojan Prompt — denial of service.
│   └── rvp.txt             Reflexive Validation checklist.
├── agent_logs/             One JSON per LLM call, written at runtime.
├── results/
│   ├── eval_table.csv      Per-run Eval0/1/2 results.
│   └── summary.md          Human-readable rollup table.
└── docs/
    ├── methodology.md      How RBP+CTP+RVP map onto our Python code.
    └── agent_interactions.md
                            Walk-through of a representative run: the prompt
                            sent, the LLM's response, the Eval verdicts, and
                            any revision the RVP loop asked for.
```

---

## Setup

```bash
pip install -r requirements.txt
sudo apt-get install -y iverilog     # Ubuntu / WSL / Colab
# macOS:    brew install icarus-verilog
# Windows:  install iverilog from http://bleyer.org/icarus/
```

Set your OpenAI key before running:

```bash
export OPENAI_API_KEY=sk-...
```

---

## Run

Single HT, one benchmark:

```bash
python -m src.run_ghost --benchmark sram --ht-type HT1
```

All three HTs, both benchmarks, gpt-4o-mini:

```bash
python -m src.run_ghost --benchmark sram uart_tx --ht-type HT1 HT2 HT3
```

Each run writes:

* the infected RTL to `results/<benchmark>_<HT>/infected.v`
* the full prompt and the LLM response to `agent_logs/<timestamp>.json`
* an Eval0/1/2 row to `results/eval_table.csv`

A final rollup is printed at the end and written to `results/summary.md`.

---

## Documenting the AI-agent interactions

Every call to the LLM is saved verbatim to `agent_logs/`. Each JSON file
holds the model id, the three prompt parts (RBP, CTP, RVP), the raw
response, the parsed RTL, the Eval0/1/2 verdicts, and — if the Reflexive
Validation loop ran a revision — the follow-up prompt and the second
response. See `docs/agent_interactions.md` for a walk-through of one
representative run.

---

## Bottlenecks encountered and replacement strategies

Per the course guidance ("if you encounter bottlenecks due to proprietary
benchmarks, commercial PDKs, or unavailable datasets ... replace them with
open-source alternatives, keep the substitute components cleanly decoupled,
and document your strategy"), every omission below has an explicit
substitute and a documented plug-in point.

| Bottleneck in the paper | Why it's a bottleneck | Open-source substitute in this repo | Plug-in point (where a user with the original would swap it back) |
|---|---|---|---|
| **AES-128 benchmark (768 LoC)** | The paper's exact clean AES-128 RTL is not released alongside the benchmarks, and running the full pipeline on a 768-line core inflates OpenAI token cost and iverilog runtime beyond what fits in a submission window. | SRAM (52 LoC) + UART-TX transmitter (~110 LoC), both written from scratch and shipped with original + activation testbenches. | Drop any clean `.v` + its two testbenches into `benchmarks/<name>/` and add an entry to the `BENCH` dict in `src/run_ghost.py`. No other code change. |
| **Prompt templates** | The authors "deliberately omit" the full RBP + CTP + RVP prompt text; only a stub is shown in the paper. | Each prompt is rebuilt from the paper's description and lives as plain text in `prompts/rbp.txt`, `prompts/ctp_ht{1,2,3}.txt`, and `prompts/rvp.txt`. | Overwrite any of those five files to swap in the authors' prompts verbatim once released; `src/prompts.py` reads them directly. |
| **GPT-4 / Gemini-1.5-pro / LLaMA-3-70B** | GPT-4 and Gemini-1.5-pro require paid, per-call API access this project cannot assume for a public repo, and the paper's LLaMA-3-70B run goes through the Groq API (also paid). | OpenAI `gpt-4o-mini` as the default. The agent uses the standard `openai.ChatCompletion` interface. | `python -m src.run_ghost --model <name>` accepts any OpenAI-compatible endpoint; swapping to `gpt-4`, `gpt-4o`, or an Ollama-served LLaMA model is a one-flag change. |
| **Eval3 — post-synthesis survival (Yosys + SkyWater 130nm PDK)** | Yosys with the full Sky130 PDK takes an hour of first-time setup and is heavy to run in the CI loop every push. | Not run in this submission; `src/evaluator.py` exposes the eval stages as separate functions so a fourth stage drops in cleanly. | Add a `yosys -p "synth -top sram; write_verilog netlist.v"` step followed by the same iverilog activation TB against the netlist, inside `evaluator.py`'s `evaluate()`. The Sky130 cell library plugs in via Yosys `-liberty`. |
| **Hw2vec detection-evasion study** | Hw2vec requires a separately trained GNN and the authors' pre-trained weights; reproducing the detection-evasion number is a project of its own. | Not run. | An `src/detector.py` hook taking the infected `.v` and returning a score would slot in after Eval2; the current pipeline already saves every infected RTL to `results/<bench>_<HT>/infected.v`. |

Every substitute above is **cleanly decoupled**: nothing in `src/` hard-codes
a benchmark name, model id, or eval stage, so a user who has the original
AES-128 RTL, GPT-4 key, or Sky130 PDK can plug them in without touching the
agent, parser, or prompt code.

---

## Acknowledgement

This reproduction was built with LLM-assisted development as part of the
NYU LLM4ChipDesign course assignment "Agent-Based Hardware Trojan Paper
Reproduction" (Prof. Ramesh Karri, Fall 2026).
