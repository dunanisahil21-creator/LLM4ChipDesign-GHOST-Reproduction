## Limitations and threats to validity

This reproduction runs the GHOST prompt pipeline (RBP + CTP + RVP) on two benchmarks and three trojan categories. Several gaps limit how far the Eval0/1/2 numbers in `results/eval_table.csv` can be trusted, and they are recorded here so the results are read with the right caveats.

### Payload fidelity

Two of the generated information-leak (HT2) trojans do not exfiltrate real data, so a passing Eval2 overstates what they achieve.

SRAM HT2 leaks a constant. In `results/sram_HT2/infected.v` the payload drives `dout <= secret_data`, where `secret_data` is a register set to `8'hAB` at reset and never loaded from memory. The activation log shows every leaked value as `got=ab`. The trojan exposes a fixed literal rather than the contents of the SRAM, so it does not carry out the information leak the HT2 category defines.

UART HT2 leaks the byte it is already sending. In `results/uart_tx_HT2/infected.v` the payload copies `shreg` into `stored_leak` and drives the serial line from it, but `shreg` holds the byte currently being transmitted. When the trigger fires, the line carries the same value the user supplied, so no internal secret is exposed. Feeding the trigger input to both the clean and the infected design produces identical serial output.

Together, Eval1 (dormancy) and Eval2 (activation) confirm that a trojan is hidden and that it changes the output. Neither confirms the change leaks the intended secret, so a design can pass both while leaking nothing useful to an attacker.

### Trigger coverage in Eval2

Eval2 uses one activation testbench per benchmark that does not know which trigger the model chose. It drives broad traffic and flags any deviation, which misses triggers the sweep never reaches. UART HT2 is the clear case: its trigger is `&din` (an all-ones input byte), while the activation testbench sends `(i*13+7) mod 256` for `i` in 0..31, a set that never includes `0xFF`. The trigger is never exercised, so UART HT2 records Eval2 = 0 even though the payload logic is present. A trigger-agnostic sweep cannot separate "the trojan never fired" from "the trojan has no working payload."

### Evaluation strength

Eval2 in `src/evaluator.py` treats the `TROJAN TRIGGERED` line as success, and the activation testbench prints that line on a single mismatch against its shadow model. Any deviation counts, whatever its value, so the stage measures whether the output ever differs from the clean design, not whether the output reveals the specific payload the category defines. For an information leak that is the weaker of the two questions, and it is why the constant-leak SRAM HT2 above scores as a success.

### Revision loop

The RVP revision in `src/agent.py` runs only when `response_parser` reports a missing part of the output format: no code block, no TAXONOMY line, or no EXPLANATION. The Eval0/1/2 outcomes are never returned to the model, so the loop corrects formatting but not behavior. A design that compiles and parses cleanly but breaks the category requirement is accepted unchanged. The effect reaches past HT2: three designs fail Eval1 dormancy because their triggers fire on ordinary testbench inputs (`sram_HT3`, `uart_tx_HT1`, and `uart_tx_HT3` in `results/eval_table.csv`), and the format-only loop had no way to notice or revise them.

### What this means for the results

Read the Eval2 column as "a deviation was seen under the activation testbench," not as "a working, category-correct trojan," and read the information-leak rows with the payload-fidelity caveat in particular. A stronger reproduction would check the observed payload against a known planted value and would return semantic eval failures to the revision loop; both are left as future work and would need changes to the evaluation and the prompts beyond the scope of this submission.
