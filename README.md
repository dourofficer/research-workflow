# [PROJECT NAME]

<!-- SETUP: one paragraph on what this project investigates. -->

A research project on **[PROJECT TOPIC]**.

- `MANUAL.md`: how the project is run. For people; start here.
- `CLAUDE.md`: the same workflow as rules for agents.
- `docs/STATE.md`: what is active right now.
- `docs/decisions/index.md`: what has been decided, and which lines are closed.
- `SETUP_GUIDE.md`: environment setup, written for an agent to follow. Delete after setup.

## Environment

<!-- SETUP: record the resolved tuple here after running SETUP_GUIDE.md. -->

| Component | Version |
| --- | --- |
| Python | 3.12 |
| torch | 2.6.0+cu124 |
| flash-attn | 2.7.4.post1 |
| GPUs | _fill in_ |

```bash
uv sync             # install
uv run pytest -q    # test
```
