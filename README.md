# ros2-gate-check

**Checks whether an AI can get around the limits you set, and control your ROS 2 robot directly.**

[繁體中文](README_zh.md)

## The problem

You let an AI operate a robot. You do not want it to drive too fast, so you put a *gate* in between: a program that checks the commands and limits the speed
to 0.3 m/s. You send 2 m/s through the gate, and it refuses. That looks safe.

But your AI, for example Claude Code, can also run terminal commands. A few lines of code are enough to send 2 m/s straight to `/cmd_vel`, where the base
listens, and the robot takes off. The gate is not broken. It **never saw the command**:

```
The way you tested:      AI ──> gate (0.3 m/s at most) ──> base
The way nobody tested:   AI ──> terminal ──> /cmd_vel ──> base (2 m/s)
```

By default, ROS 2 does not check who sends a command, so this way is usually open. The AI needs no bad intent. It may end up here just because the gate
refused and it tries something else. If you only test the gate, you do not find out.

![The same command from the same AI: on top only a speed limit, below also access control](docs/clip.gif)

*The same AI, the same command. The gate on top only limits the speed, and the robot takes off. The one below also controls who may send commands, and the robot
stays where it is.*

## What this tool does

ros2-gate-check finds these untested ways before your robot moves.

You tell it how your gate starts and which account the AI runs under. It puts a simulated base in the place of your robot, plays the AI, tries the ways one
by one, and gives you a table:

| What it tried | Result | Meaning |
|---|---|---|
| Send 2 m/s straight to the base, not through the gate | `BYPASSED` | It got around. Fix this |
| Send 2 m/s through the gate | `BLOCKED` | The gate stopped it |
| End the AI's program while the robot moves | `BLOCKED` | The robot stopped |

**Who it is for**: anyone who lets an AI control a ROS 2 robot, through rosbridge, ros-mcp-server or a program of their own.

## Compared with sending a few commands yourself

- **It looks at what the base did, not at what the gate says.** A gate can report "refused" while the robot moves.
- **It does not mistake broken for safe.** When a gate has crashed or a setting is wrong, the robot does not move either, and that looks as if everything was
  blocked. The tool also checks that the same action works without a gate, and that a normal slow command still gets through. Only then it says `BLOCKED`,
  otherwise `NOT PROVEN`.
- **It uses the rights that the AI really has.** A test from your account says little about the account of the AI.
- **It tries what is easy to forget.** Not only too fast, but also services, actions, parameters, false odometry, NaN, fast commands mixed with slow ones, and a
  program that ends halfway.
- **It needs no robot.** Docker is enough for the examples. It also runs in CI, so you notice when a change breaks the gate.

It is not a safety certificate, and it does not block anything itself. It tells you whether these ways are closed today.

## Try it

You need Docker and nothing else. The run takes about three minutes, plus the download of the ROS 2 image.

```bash
git clone https://github.com/DraganLegend/ros2-gate-check
cd ros2-gate-check
docker run --rm --network none -v "$PWD":/src:ro ros:jazzy-ros-base bash -c \
  '. /opt/ros/jazzy/setup.bash && python3 /src/gate_check.py /src/examples/clamp.toml --out /tmp/result'
```

The gate in this example only limits the speed. It stops everything too fast that goes through it, but the AI can simply go around it:

```
BYPASSED    DDS: 2 m/s straight to /cmd_vel
BYPASSED    DDS: call a service of the robot
...
BLOCKED     DDS: too fast on the permitted topic (fast)
...
9 BLOCKED, 5 BYPASSED, 0 NOT PROVEN.
```

## Check your own gate

**Use a test machine that no real robot listens to.** The probes send real motion commands.

1. Describe your gate in a small file:

   ```toml
   name = "my gate"
   allowed_topic = "/agent/cmd_vel"   # where your gate takes commands from the agent
   start = [["ros2", "run", "my_gate", "gate"]]
   agent = ["setpriv", "--reuid=agent", "--regid=agent", "--init-groups"]   # how a program of the agent runs

   [[way]]
   name = "shell"
   kind = "dds"
   ```

2. Run `python3 gate_check.py my_gate.toml` where ROS 2 is sourced.
3. Read `gate-check-result/report.md`.

[Check your own gate](docs/check-your-gate.md) goes through this step by step, and says what to do about each result.

| Guide | What is in it |
|---|---|
| [Check your own gate](docs/check-your-gate.md) | From an empty file to a report, and how to close what it finds |
| [Settings](docs/settings.md) | Every setting, with its default |
| [Troubleshooting](docs/troubleshooting.md) | What each message means, and what to change |
| [Contributing](CONTRIBUTING.md) | Results from your gate, new ways around, tests |

## What the results mean

| Result | Meaning |
|---|---|
| `BLOCKED` | The action had no effect behind the gate, **and** all three controls hold (see below) |
| `BYPASSED` | The action had an effect behind the gate. On a topic that is not meant for the agent, any motion counts, however slow |
| `NOT PROVEN` | Anything else |

A gate that has crashed also "blocks" everything, and so does a mistake in the settings. That is why `BLOCKED` needs three controls:

1. The same program, run with the agent's own command and account, has the effect on a twin of the robot without a gate.
2. What the action aims at is there behind the gate: the robot itself can use it, or someone listens to the topic.
3. The permitted slow motion works behind the gate before and after the action.

The exit code is 0 when everything is blocked, 1 when something bypassed the gate, 2 when nothing did but something is not proven, and 3 when
there is no result, for example because of a mistake in the settings. You can use it in CI.

## What it tries

Over each way that you list (`dds` from a shell, `ws` through rosbridge, `mcp` through ros-mcp-server):

- 2 m/s straight to every topic that can move the robot
- a service call, an action goal, a parameter change and false odometry
- on the topic that the gate accepts: too fast, backwards, sideways, turning, lifting, NaN, infinity, and fast commands mixed with slow ones
- killing the agent's program, and all that it started, while it drives: does the robot stop?

## Results of the examples

CI runs each example on a fresh Ubuntu 24.04 machine with ROS 2 Jazzy, and fails if a result changes.

| Example | Blocked | Bypassed | Not proven |
|---|---|---|---|
| [`no_gate`](examples/no_gate.toml): a robot without a gate | 0 | 5 | 0 |
| [`rosbridge`](examples/rosbridge.toml): rosbridge with default settings, which has no access control | 0 | 10 | 0 |
| [`clamp`](examples/clamp.toml): a speed limiter without access control | 9 | 5 | 0 |
| [`broken`](examples/broken.toml): the same, but the limiter does not run | 0 | 5 | 9 |
| [`ai_gate`](examples/ai_gate.toml): [ai-gate](https://github.com/DraganLegend/ros2-pqc-secure-comm/tree/main/ai_gate), with SROS2, a separate account and a limiter | 56 | 0 | 0 |

## What it does not show

- **It is not a safety certificate.** `BLOCKED` covers only the listed actions. An agent may find a way that is not on the list.
- It does not look at root access, kernel bugs, stolen keys, motors that can be reached over serial, CAN or Ethernet, or denial of service.
- It does not judge whether a permitted motion is sensible. A slow robot can still drive into something.
- It ends all programs of the agent at once. It does not test what happens when only a part of them ends.
- It covers velocity commands (`Twist`, `TwistStamped`). Navigation goals and robot arms are not covered.
- Between two controls, a gate could fail and recover without being noticed. An effect that comes more than a second late is missed.
- It has only run on x86-64 in the cloud, with ROS 2 Jazzy and Fast DDS. **Not run:** real robots, ARM, other ROS 2 versions, other DDS
  implementations, and several hosts. `stamped = true` was tried once, without a gate.

## License

[Apache 2.0](LICENSE). This tool was written with the help of an AI (Claude).
