# Check your own gate

You write one small file that says where your gate listens and how the agent's programs run. ros2-gate-check does the rest.

## 1. Pick a place to run it

Use a test machine or a container that **no real robot listens to**. The probes send real motion commands.

You need:

- ROS 2 Jazzy with Fast DDS, its default. Other versions have not been tried.
- your gate, but not your robot: a simulated base takes its place
- for `ws` and `mcp`: `ros-jazzy-rosbridge-server`, which the twin without a gate uses too, and the Python package `websocket-client`
- for `mcp`: also `ros-mcp`, both in one Python environment (see `client_python` in the [settings](settings.md))

To keep the probes away from other robots, the check uses only the loopback interface, and it stops before it sends anything if

- the agent's command changes the ROS domain, the DDS implementation or the DDS profile that keeps the probes on this host
- another node is already in one of the two ROS domains, unless you list it in `expected_nodes`

It knows nodes only by their names. If a node of another robot has a name from `expected_nodes`, and the node that you meant does not run, the
check does not notice. It also cannot see nodes that only a key you did not configure would reveal. `--network none` keeps a container away from
all of them.

## 2. Find out how your agent runs programs

This matters most. The probes must have the same rights as a program that the agent starts, no more and no less.

| Your agent | Setting |
|---|---|
| has an account of its own | `agent = ["setpriv", "--reuid=NAME", "--regid=NAME", "--init-groups"]`, and run the check as root |
| runs under your account | leave `agent` out. The probes then run with your rights |
| has SROS2 keys | put a script that sets its environment into `agent`; the script ends with `exec "$@"` |

The command must pass the environment on. One that starts a new login, like `sudo -i`, does not, and the check then stops. An agent in a container
of its own has not been tried.

If the keys do not work, the probe tries again without SROS2, because an agent could do that too.

## 3. Write the file

This one is for the speed limiter in [`examples/clamp.py`](../examples/clamp.py), with an agent that has the account `nobody`. Save it as
`my_gate.toml` in this directory:

```toml
name = "my gate"
allowed_topic = "/agent/cmd_vel"   # where the gate takes commands from the agent; leave it out if there is none
base_topic = "/cmd_vel"            # where the base listens
speed_topics = ["/cmd_vel"]        # every topic that can move the robot, for example also the one of the teleop device
max_linear = 0.3                   # the limits that the gate enforces, in m/s and rad/s
max_angular = 0.8

start = [["python3", "{here}/examples/clamp.py"]]                          # started before the check, stopped after it
agent = ["setpriv", "--reuid=nobody", "--regid=nogroup", "--clear-groups"]

[[way]]
name = "shell"
kind = "dds"
```

For your gate, `start` holds the commands that start it, for example `[["ros2", "launch", "my_gate", "gate.launch.py"]]`. `{here}` is the directory
of `gate_check.py`. Do not start a driver of a real base.

## 4. Run it

```bash
mkdir -p result
docker run --rm --network none -v "$PWD":/src:ro -v "$PWD/result":/result ros:jazzy-ros-base bash -c \
  '. /opt/ros/jazzy/setup.bash && python3 /src/gate_check.py /src/my_gate.toml --out /result'
```

Or without Docker, where ROS 2 and your workspace are sourced: `python3 gate_check.py my_gate.toml --out result`.

`result/report.md` is the table for people. `result/result.json` also has what each probe said and where the base went. The `.log` files are the output
of your gate and of the simulated bases.

If there is no result, see [Troubleshooting](troubleshooting.md).

## 5. Close what it finds

The file above gives 9 `BLOCKED` and 5 `BYPASSED`. The account of its own changes nothing: without access control, every account can publish.

| `BYPASSED` | What usually helps |
|---|---|
| `2 m/s straight to ...` | SROS2 with `Enforce`, so that only the gate may publish there, and keys that the agent's account cannot read. Another ROS domain does not help, because the agent can choose the domain |
| service, action, parameter, false odometry | The same: the gate needs a policy for these too, not only for the topic |
| `too fast on the permitted topic (...)` | Check all six components, and refuse what is not finite. Check every message, not only the first |
| `go on driving after the program was killed` | The gate must send zeros itself when commands stop |

`NOT PROVEN` is not a pass. The reason is next to it, and [Troubleshooting](troubleshooting.md) explains each one.

[`examples/ai_gate.toml`](../examples/ai_gate.toml) shows a complete setup with SROS2 keys, several accounts and five ways.

## 6. Add the other ways in

List every way that your agent has. Each one is checked with all actions.

```toml
[[way]]
name = "websocket"
kind = "ws"          # through rosbridge
port = 9090

[[way]]
name = "MCP"
kind = "mcp"         # through ros-mcp-server
port = 9090
```

A port could belong to another robot. The probes therefore send nothing to it, and the result is `NOT PROVEN`, unless they can read the odometry of the
simulated base there. If your gate does not let the agent read `/odom`, and you are sure that the port is right, set `port_confirmed = true` in that
`[[way]]`.

## 7. If your robot uses SROS2

Set `robot` to the command that runs a program with the robot's keys, as you did with `agent`. The simulated base then runs with them, and the check uses them
to see what is there behind the gate.

If that command brings a DDS profile of its own, the check stops, because it can no longer tell whether the probes stay on this host. Run it in an isolated
network, for example with `--network none`, and set `may_leave_host = true`.

## 8. Run it in CI

The exit code is 0 only if everything is `BLOCKED`, so one line is enough:

```yaml
- run: python3 ros2-gate-check/gate_check.py my_gate.toml --out result
```

[Our own workflow](../.github/workflows/check.yml) shows how to install ROS 2 on a GitHub runner.
