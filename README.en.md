# skill-strategy-gate

Result-type BUILD that runs a 3-state release gate (pass / reject / insufficient) on a trading strategy, detecting 6 defect types and writing a production parquet + HTML dashboard.

```powershell
cd 开发产物
python scripts/test.py
python scripts/build.py
python scripts/validate_build.py
```

```python
from scripts.gate import gate
verdict, findings = gate({...strategy metrics dict...})
print(verdict)  # pass / reject / insufficient
```

Frozen-baseline results: recall 10/10 (100%, incl. 4 edge defects), miss 0/4 (0%), false-positive 0/4 (0%), repair-recheck closed loop 6/6. Threshold sensitivity: see `开发产物/references/thresholds.md`; EVO platform run record: `python scripts/run_record.py`.

See `开发产物/references/quality_evidence.md` for per-defect evidence and the repair-recheck loop.

## License and maintenance

This distribution is licensed under [GPL-3.0-only](LICENSE). See [NOTICE.md](NOTICE.md) for the original MIT terms and attribution. Third-party data remains subject to its source terms. [abgyjaguo](https://github.com/abgyjaguo) maintains the QuantSkills release.

Cursor, Claude Code, Codex, Hermes and OpenClaw share the root [SKILL.md](SKILL.md). Keep the package intact and follow the [loader instructions](agents/portable-loader.md) from the repository root.
