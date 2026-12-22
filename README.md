# Instrument Digital Twin

An agent skill for building and checking 3D models of instruments and automated workstations. Give your agent a STEP assembly, a mesh, a dimensioned drawing, or a public model number. It can check mounting dimensions, assemble parts, and package a **GLB model and an interactive HTML viewer** that opens offline.

For example, you can check a bracket's hole spacing before adding it to a workstation. If you also have operation videos or logs, the agent can map observed motion to joints and replay it. The verification notes distinguish measured dimensions, estimates, and unverified behavior.

## Install

You need Git and a skills-compatible agent. These commands use Bash or Zsh on macOS or Linux. Clone once, then link the checkout to the agents you use. If you already have a checkout, set `S` to its absolute path and skip the clone.

```bash
S="$HOME/Agent/project/instrument-digital-twin-skill"
mkdir -p "$(dirname "$S")"
git clone https://github.com/nlz25/instrument-digital-twin-skill.git "$S"
```

**Codex and Antigravity CLI (`agy`)** share a user-level skill directory. Run this block once for either or both.

```bash
mkdir -p "$HOME/.agents/skills"
ln -sn "${S:?Set S to the checkout path first}" "$HOME/.agents/skills/instrument-digital-twin"
```

**Claude Code** uses its own directory. Run this in the same shell.

```bash
mkdir -p "$HOME/.claude/skills"
ln -sn "${S:?Set S to the checkout path first}" "$HOME/.claude/skills/instrument-digital-twin"
```

For another agent that supports [Agent Skills](https://agentskills.io/), link the entire checkout as `instrument-digital-twin` in its skill directory. Keep `SKILL.md`, `scripts/`, `assets/`, and `references/` together.

## Start a session

Open a terminal in the directory containing your instrument files. Run the launch command, then enter the prompt **inside the agent**. Replace `stage.step` with your file.

| Agent | Run in the terminal | Enter in the chat |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `codex` | `$instrument-digital-twin Inspect stage.step and report the mounting hole spacing in mm.` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `claude` | `/instrument-digital-twin Inspect stage.step and report the mounting hole spacing in mm.` |
| [Antigravity CLI](https://antigravity.google/docs/skills/) | `agy` | `/instrument-digital-twin Inspect stage.step and report the mounting hole spacing in mm.` |

**Try it without your own CAD files.** Use the invocation above with this request in an empty working directory.

> Build the example support assembly from references/assembly.md in a new output folder. Check the three solids, the 100 × 60 × 23 mm envelope, and the 80 mm hole spacing. Export the GLB and an offline HTML viewer.

Open `index.html` in a WebGL 2 browser to rotate the assembly and isolate a part. Use `model.glb` in a 3D application. Keep `report.json` and `rig.json` with your private working files for verification and later edits.

## Update

All linked agents use the same checkout. Run this once, adjusting the path if you installed elsewhere.

```bash
git -C "$HOME/Agent/project/instrument-digital-twin-skill" pull --ff-only
```

Start a new agent session to pick up changes. In an open `agy` session, you can also run `/skills reload`. If the skill is missing, check that the link in your agent's skill directory resolves to a folder containing `SKILL.md`.

## Tools by task

| Task | Local requirements | Guide |
| --- | --- | --- |
| Inventory files and identify duplicates | Python 3.9+ | [Build and export](references/build.md) |
| Find manufacturer CAD or drawings | Web access and a public model identifier | [Source verification](references/sourcing.md) |
| Inspect STEP/IGES, convert meshes, or build the example | [uv](https://docs.astral.sh/uv/) with Python 3.12 | [Assembly recipe](references/assembly.md) |
| Validate a GLB or package the offline viewer | Node.js 22 and npm | [Viewer dependencies and commands](references/build.md#offline-html-viewer) |
| Sample a local operation video | Python 3 and FFmpeg 5.1+ | [Video review](references/video.md) |
| Configure materials, joints, and timed events | A generated rig and the build tools | [Motion and replay](references/motion.md) |
| Export OpenUSD | uv with Python 3.11 | [OpenUSD export](references/build.md#openusd-export) |

The Python build scripts declare their dependencies inline. The first build needs access to package sources unless the required packages are cached. The [build guide](references/build.md) includes direct shell commands for each stage.

The bundled tools produce geometry and kinematic replay. Physics validation and live synchronization require separate testing in the target environment. Review the [verification checklist](references/verification.md) before sharing a model or an HTML file containing it.
