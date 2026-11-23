# Multi-Processor Scaling & Equal-CPU Controls on IBM Heron

*Portfolio Hub: [Prometheus Quantum Overview](https://github.com/PrometheusDynamicsCanada/prometheus-quantum-overview) · [Detailed Technical Report](DETAILED_TECHNICAL_REPORT.md) · [Public Disclosure](PUBLIC_DISCLOSURE.md)*

**Prometheus maintained its fidelity advantage across sibling 156-qubit IBM processors, 8Q-to-101Q mirror scaling, and unseen circuits where Qiskit SABRE received 453 randomized trials of equal CPU time.**

## At a Glance

- **Multi-processor repeatability (`4Q-17Q`, `432` circuits):** **`+5.42%` mean Squared Hellinger Fidelity** over SABRE on matched chips, rising to **`+6.67%`** with pre-execution processor dispatch.
- **Equal classical CPU control (`453`-trial SABRE):** On unseen workloads, Prometheus still beat `453`-seed SABRE by **`+3.65%` mean (`+14.84%` median)** (`+18.59%` vs. default 1-seed SABRE).
- **`8Q-101Q` Clifford mirror scaling (`279` circuits):** **`+10.15%` mean polarization** across all widths and **`+41.53%` at `101` qubits** (`0.5379` vs. `0.3801`; diagnostic routing test, kept separate from application circuits).
- **Hardware scope:** `17` sequential IBM Heron jobs, `1,023` circuits, `1,047,552` shots, and `326.0 s` verified charge time on `ibm_marrakesh`, `ibm_fez`, and `ibm_kingston`.

![Cross-Date Repeatability and Processor Dispatch on Application Workloads](assets/fig1_pillar1_repeat_and_dispatch.png)
*Cross-window repeatability and pre-execution processor dispatch across 432 application circuits on three 156Q IBM Heron chips.*

---

## Executive Summary (`17` Jobs, `1,023` Circuits, `1,047,552` Shots Across `ibm_marrakesh`, `ibm_fez`, `ibm_kingston`)

*Hardware IDs:* `dbittfohoj4c73b6u790` .. `dbivh4hffo6c73b8j7tg` ([`ALL_1023_CIRCUITS_RESULTS.csv`](data/ALL_1023_CIRCUITS_RESULTS.csv)).

| Pillar & Scope (`Jobs / Circs`) | Primary Metric | SABRE O3 `*(mean)*` | TKET `*(mean)*` | Prometheus `*(mean)*` | `2Q` Gates (`S / T / P`) `(↓)` | Depth (`S / T / P`) `(↓)` | Mean Delta vs. Best Base |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Pillar 1A: 3-QPU Repeat (`6 / 432`)** | $F_H$ `(↑)` (`F_B`) | `0.6121` (`0.7590`) | `0.5259` (`0.6752`) | **`0.6453` (`0.7838`)** | `122.8` / `169.5` / **`108.0`** | `221.2` / `285.9` / **`189.8`** | **`+5.42%` $F_H$ (`-8.11%` TVD)** |
| **Pillar 1B: QPU Dispatch (`6 / 432`)** | $F_H$ `(↑)` (`F_B`) | `0.6418` (Best QPU) | `0.5839` (Best QPU) | **`0.6846` (`0.8145`)** | `122.8` / `169.5` / **`105.4`** | `221.2` / `285.9` / **`189.3`** | **`+6.67%` $F_H$ (`-11.05%` TVD)** |
| **Pillar 2: `8Q-101Q` Mirrors (`3 / 279`)** | Polarization `(↑)` | `0.5284` (`0.764` acc) | `0.3108` (`0.655` acc) | **`0.5820` (`0.791` acc)** | `725.1` / `1492.9` / **`682.1`** | `283.7` / `505.6` / **`245.1`** | **`+10.15%` Pol (`+41.5%` at 101Q)** |
| **Pillar 3: `QAOA` Stage 3 (`3 / 216`)** | Top-Decile $P_{0.9}$ `(↑)` | `0.0407` (`0.639` r) | `0.0414` (`0.631` r) | **`0.0477` (`0.644` r)** | `151.6` / `192.4` / **`143.2`** | `319.9` / `396.6` / **`315.5`** | **`+15.23%` $P(C \ge C_{0.9})$** |
| **Pillar 4: Equal-CPU (`5 / 96`)** | $F_H$ `(↑)` (`453`-seed S) | `0.2849` (`0.235` med) | `0.2763` (`0.217` med) | **`0.2953` (`0.270` med)** | **`119.3`** / `126.0` / `124.4` | **`230.4`** / `258.1` / `234.2` | **`+3.65%` mean / `+14.84%` med** |

*Metric Key:* $F_H = F_B^2$ is Squared Hellinger Fidelity; $F_B = \sqrt{F_H}$ is Classical Bhattacharyya Overlap (Studio `"State Fidelity"`).

- **Offline raw-measurement archive verifier (`1,023` circuits, `0` credentials):** `python scripts/verify_campaign.py`
- **Start a supported pilot:** [william@prometheusdynamics.ca](mailto:william@prometheusdynamics.ca) | [prometheusdynamics.ca](https://prometheusdynamics.ca)

---

## Complete 17-Job Hardware Ledger & Pre-Execution SHA-256 Commitments

<details>
<summary><strong>Expand Complete 17-Job Runtime Ledger (326.0 s Verified Charge Time) & Commitment Hashes - Click to expand</strong></summary>

- **Pre-execution SHA-256 commitments:** Pillar 1 `f3135c8524a6bb210e589a56495f50ef6878ee9214957e5082e1df1118ff726a` · Pillar 2 `6da6fbb1504ec30b1482fb110bd111ee01279ef3be2959edbc2a9881a157d84e` · Pillar 3 `92e56d749e1b90cf76a6ff699ee9f814ce74c903628cf54ab00838f9f8e88001` · Pillar 4 `d633286bdb7e5cb9436675a620911b208f7df23cc49e27e74645ff2eb63c8b78`.
- **Medians (`Pillar 1A` / `1B` / `2` / `3`):** Pillar 1A $F_H$ `0.7233` Prom vs. `0.6837` S / `0.6213` T (`TVD` `0.4081` vs. `0.4442` / `0.5305`); Pillar 1B $F_H$ `0.7806` vs. `0.7601` / `0.6602` (`TVD` `0.3676`); Pillar 2 bit accuracy `0.8037` vs. `0.7806` / `0.6666` (`Surv` `0.1660` vs. `0.1455` / `0.0607`); Pillar 3 ratio `0.6302` vs. `0.6228` / `0.6226`; Pillar 4 default 1-seed SABRE $F_H = 0.2490$ (`134.6` `2Q` gates; Prom `+18.59%` $F_H$, `210.0` median depth).

| Job # | Batch Label | Backend | IBM Job ID | Circuits | Shots | Charge `s` | Exec `s` |
| :---: | :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| 1-2 | `Pillar1_SlotA_Block1..2` | `ibm_marrakesh` | `dbittfohoj4c73b6u790`, `dbiu8iohoj4c73b6ulc0` | `144` | `147,456` | `46.0 s` | `40.43 s` |
| 3-4 | `Pillar1_SlotB_Block1..2` | `ibm_fez` | `dbiu8rlep8hs73aoj580`, `dbiu9i6ne4hc73bfapd0` | `144` | `147,456` | `44.0 s` | `39.14 s` |
| 5-6 | `Pillar1_SlotC_Block1..2` | `ibm_kingston` | `dbiu9slep8hs73aoj6sg`, `dbiua4ohoj4c73b6unm0` | `144` | `147,456` | `44.0 s` | `39.62 s` |
| 7-9 | `Pillar2_Mirror93` | `marrakesh`, `fez`, `kingston` | `dbiv5hhkdqps738vgd70`, `dbiv5vpffo6c73b8igig`, `dbiv6bhffo6c73b8ih70` | `279` | `285,696` | `85.0 s` | `78.41 s` |
| 10-12 | `Pillar3_QAOA72` | `marrakesh`, `fez`, `kingston` | `dbivd3gnceqs73aitni0`, `dbivdc56p51s73cjoi2g`, `dbivdkgnceqs73aiton0` | `216` | `221,184` | `67.0 s` | `60.54 s` |
| 13-17 | `Pillar4_EqualBudget` | `ibm_marrakesh` | `dbivgepkdqps738vh4g0` .. `dbivh4hffo6c73b8j7tg` | `96` | `98,304` | `40.0 s` | `27.08 s` |
| **Total** | **All 17 Jobs** | **3 IBM Heron QPUs** | **17 Verified Job IDs** | **`1,023`** | **`1,047,552`** | **`326.0 s`** | **`285.22 s`** |

</details>
