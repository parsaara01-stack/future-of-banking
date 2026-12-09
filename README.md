# One App to Hold Your Wealth: Four-Continent Consumer Banking Audit (2026 to 2031)

**Author:** [Parsa Ara](https://parsaara.com)  
**Interactive Explorer:** `index.html` (GitHub Pages ready)  
**Audit Status:** `v3 Final Statutory Release` (`0.0%` unverified placeholders across 20 Core Statutory Filers + 3 Global Appendix Benchmarks)

## Repository Architecture

- `index.html`: Self-contained interactive research explorer with live 4-pillar weight sliders, US customer accounting toggle (`30-Day Active MAU Parity` vs. `Form 10-K Headline Funded/Members`), clickable 7-vertical product & statutory filing provenance drawer, and Dual-Track (`Track A Core Deposits` vs. `Track B Total Client Liquid Wealth`) 2026 to 2031 simulator.
- `engine/model.py`: Deterministic Python scoring and endogenous coupled recession simulation engine (`-200 bps` rate cut, `-30%` equity/crypto MTM shock, fee compression, and EM credit drag).
- `engine/audit_checks.py`: Automated Gate 3 verification script asserting `0.0%` placeholders, `23/23` `100.0%` cost-plus-margin perimeter identity, `Track A <= Track B` non-overlap, programmatic `D1` through `D3` crown eligibility, and exact basis-point subtraction.
- `data/numbers.json`: Complete computed scorecard, 5 symmetric weight regimes, and 2025 to 2031 trajectories.
- `data/evidence_ledger.json`: Line-by-line primary statutory filing citations (`SEC Form 10-K`, `Form 20-F`, `UK Companies House`, `German Bundesanzeiger`, `KRX`, `SGX`, `JSE`, `ASX`, and Central Bank household deposit tables).

## Reproducing the Audit Locally

```bash
python3 engine/model.py
python3 engine/audit_checks.py
```
