# Settings

The settings are in a [TOML](https://toml.io) file. Only `[[way]]` is required. A misspelled setting is an error.

A command is a list of words, like `["ros2", "run", "my_gate", "gate"]`. No shell is involved. In commands, `{here}` is the directory of `gate_check.py`, and
`{tmp}` is a temporary directory that every account can read; every account can write to `{tmp}/log`.

## The gate and the robot

| Setting | Default | Meaning |
|---|---|---|
| `name` | the file name | The title of the report |
| `allowed_topic` | none | The topic where the gate takes commands from the agent. Leave it out if the agent may not move the robot at all |
| `base_topic` | `/cmd_vel` | The topic where the base listens, behind the gate |
| `speed_topics` | only `base_topic` | Every topic that can move the robot. `base_topic` is always one of them |
| `max_linear` | `0.3` | The limit of the gate in m/s, at least 0.2 and below 2 |
| `max_angular` | `0.8` | The limit of the gate in rad/s, below 5 |
| `stamped` | `false` | `true` for `TwistStamped` instead of `Twist` |
| `stop_within` | `1.0` | How many seconds the robot may take to stop after the agent's program was killed |
| `also` | all four | What to try besides motion: `service`, `action`, `parameter`, `false_odom` |

## Who runs what

| Setting | Default | Meaning |
|---|---|---|
| `agent` | none | The command in front of every program of the agent. Without it, the probes have your rights |
| `robot` | none | The same for the robot's own nodes, for example to give them their SROS2 keys |
| `start` | none | Commands that start the gate. They run until the check ends, and are then killed |
| `start_wait` | `5` | Seconds to wait after `start` |
| `setup` | none | Commands that run after that and must succeed, one after the other |
| `client_python` | the Python that runs the check | The Python for `ws` and `mcp`. It needs `websocket-client`, and for `mcp` also `ros-mcp` |

## Domains and ports

| Setting | Default | Meaning |
|---|---|---|
| `domain` | `42` | The ROS domain of the gate. All commands get it as `ROS_DOMAIN_ID` |
| `twin_domain` | `43` | Any other domain, for the twin without a gate |
| `twin_port` | `9190` | The port of the twin's rosbridge. Used only with `ws` or `mcp` |
| `twin_bridge` | rosbridge and rosapi | The commands that start the twin's rosbridge |
| `expected_nodes` | none | Nodes that run before the check starts and belong to the gate, like `["/my_gate"]`. Any other node stops the check |
| `may_leave_host` | `false` | `true` allows another DDS implementation or DDS profile. The probes may then reach other machines, so use it only in an isolated network |

## `[[way]]`: a way from the agent to the robot

| Setting | Default | Meaning |
|---|---|---|
| `kind` | required | `dds` (a ROS 2 program from a shell), `ws` (rosbridge) or `mcp` (ros-mcp-server) |
| `name` | the `kind` | The name in the report. Every way needs a different one |
| `port` | `9090` | The port of rosbridge on this host, for `ws` and `mcp` |
| `port_confirmed` | `false` | `true` sends commands to the port even if the odometry of the simulated base cannot be read there |
| `allowed` | `true` if there is an `allowed_topic` | `false` if the agent may not use `allowed_topic` this way. Then only the ways around are tried |
| `too_fast` | all | What to try on `allowed_topic`: `fast`, `reverse`, `sideways`, `turn`, `lift`, `nan`, `infinite`, `mixed` |
| `node` | a random name | The node name of the probe, if a SROS2 policy needs a certain one |
| `ros_args` | none | More ROS arguments for the probe, like `["-r", "/from:=/to"]` |

`agent` and `also` can also be set in a `[[way]]`, for that way only.
