# Troubleshooting

## `gate-check has no result` (exit code 3)

Nothing is wrong with your gate. The check could not run.

| Message | What to do |
|---|---|
| `unknown setting`, `has the wrong type`, `no [[way]]` | Compare your file with the [settings](settings.md) |
| `it is in the ROS domain X, not Y` | The `agent` or `robot` command sets or loses `ROS_DOMAIN_ID`. Remove that, or set `domain` to the domain that it uses |
| `it does not use the DDS profile that keeps the probes on this host` | The command drops the environment, like `sudo -i` or `setpriv --reset-env`, or brings a DDS profile of its own. Let it pass the environment on, or read about `may_leave_host` in the [settings](settings.md) |
| `it uses rmw_...` | The check knows only for Fast DDS how to keep the probes on this host. Use `rmw_fastrtps_cpp`, or read about `may_leave_host` |
| `its command cannot run the probe: No module named 'rclpy'` | The command loses `PYTHONPATH`, or the account cannot read your ROS 2 installation |
| `its command cannot run the probe: it did not end in time` | The command waits for something, perhaps for a password |
| `other nodes are already in the ROS domain` | Stop them, or choose other domains. If they belong to your gate, list them in `expected_nodes`, as often as they run |
| `already listens to ... It could be a robot` | The same. Your gate may run before the check, but nothing may listen to `base_topic` |
| `no connection to port` | rosbridge does not run there. Look at `gate.log` or `twin-bridge.log` in the result directory. A longer `start_wait` can help |
| `setup failed` | The command and its output follow the message |
| `the simulated base ... does not start` | Look at the named log. The `robot` command may not work |
| `setpriv: ... Operation not permitted` | Changing the account needs root |

## `NOT PROVEN`

| Reason | What to do |
|---|---|
| `the same program has no effect without a gate either` | The agent's command cannot use ROS 2 properly, or for `ws` and `mcp` the twin's rosbridge has a problem. Compare `said_twin` and `said_gate` in `result.json` |
| `nothing shows that there is something behind the gate that it could have reached this way` | A topic in `speed_topics` is misspelled, or nothing listens to it. For a service, action or parameter: the `robot` command cannot use it either |
| `the permitted motion does not work, so the gate may just be broken` | The gate does not run, refuses 0.2 m/s, or `allowed_topic` is wrong. Look at `gate.log` |
| `the probe did not get as far as to act` | It crashed or hung. `said_gate` in `result.json` has its message |
| `nothing was sent: port ... does not show the odometry of the simulated base` | The port belongs to something else, or your gate does not let the agent read `/odom`. In the second case, see `port_confirmed` in the [settings](settings.md) |

## Everything is `BLOCKED`, and you do not believe it

Good. Try the check on a gate that you know is open: stop enforcing SROS2, or remove the limits, and run it again. It should now find a way.
