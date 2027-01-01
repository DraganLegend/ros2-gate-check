# Contributing

The most useful thing is a run on a gate that we have not seen. Open an issue with your settings file, `report.md`, and the versions of ROS 2 and of your
gate. Results that surprise you are welcome, and so are messages that you did not understand.

**If a run shows a way around somebody else's gate, tell its author first, in private.** Do not open an issue about it here before it is fixed or the author
agrees. Never run the check against a robot that is not yours.

## A new way around

Before you write code, open an issue that says what the agent does and why a gate could miss it. A new action needs

- an effect that `sim_base.py` can see by itself
- a case without a gate where it is `BYPASSED`
- a case with a gate where it is `BLOCKED`

## Tests

| What | Command | Needs |
|---|---|---|
| The rules of the verdict, and that every setting is documented | `python3 -m pytest test/test_judge.py` | nothing |
| One example | `python3 gate_check.py examples/clamp.toml` | ROS 2 Jazzy |
| Mistakes in the settings | `sudo` a shell with ROS 2 sourced, then `python3 test/mistakes/run.py` | ROS 2 Jazzy, rosbridge, root |

CI runs all of them and compares the examples with [`examples/expected.json`](examples/expected.json). The examples `no_gate` and `broken` must never show a
`BLOCKED`. The cases in [`test/mistakes`](test/mistakes) must never look like a gate that blocks, and must never reach the other robot that runs on the same
host meanwhile. If you find a mistake that does, it belongs there.

The code favours few lines and no dependencies. Please keep a change small, and say what you ran and what you did not.
