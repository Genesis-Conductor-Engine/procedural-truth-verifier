# Procedural Truth Verifier

Double loopback procedural truth verification for Genesis Conductor Engine.

## Protocol

Eight-step pipeline: plan → dispatch → execute → eigen → rule30_vdf → thermo → automaton → truth.

- **Loopback probes**: q-mem (`:8082`) and Ollama (`:11434`)
- **Eigen projection**: graph Laplacian on k-graph plan topology
- **Rule 30 VDF**: trace-seeded cellular automaton seal
- **Crystal score**: composite ≥ 0.85 to pass

## Docs

Live site: https://mighty-petal-sbv5.here.now/

## Usage

```bash
python3 procedural_truth_verifier.py --source cli --json
```

## Integration

- Rψ pipeline: `rpsi_procedural_truth` task in `execute_rpsi_pipeline.py`
- Tunnel-Through workflow: `phase8_procedural_truth` in `tunnel-through-workflow`

## License

MIT — Genesis Conductor Engine