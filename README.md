# SuperRUA

SuperRUA explores discrete tool selection and continuous action parameters for robot manipulation.

This initial release provides an installable Python package and experiment configurations. Training, data collection and simulation integration are planned.

## Local setup

From the repository root, create a development environment and check the installation.

```bash
conda create -n superrua python=3.11 pip -y
conda activate superrua
python -m pip install -e ".[dev]"
python -m pip check
python -c "import superrua; print(superrua.__version__)"
python -c "import yaml, pathlib; print(yaml.safe_load(pathlib.Path('configs/base.yaml').read_text(encoding='utf-8'))['action'])"
```

The version check should print `0.1.0`. These checks run on CPU. The optional `training` dependencies are intended for a separate GPU setup.

## Configuration

[base.yaml](configs/base.yaml) defines the backbone, action space, environment and paths relative to the repository root. The intended configuration convention is to merge one stage file into the base recursively, replacing lists and scalar values.

| Stage | Configuration | Purpose |
| --- | --- | --- |
| Behavior cloning | [bc.yaml](configs/bc.yaml) | Learn tool choices and active arguments from demonstrations |
| World modeling | [world_model.yaml](configs/world_model.yaml) | Predict the outcome and duration of a tool call |
| Policy optimization | [hybrid_rl.yaml](configs/hybrid_rl.yaml) | Evaluate policy updates from simulation feedback |

## Package layout

| Directory under `src/superrua/` | Planned responsibility |
| --- | --- |
| `actions/` | Tool schemas, parsing and execution |
| `adapters/` | Fast-RUA and LIBERO interfaces |
| `data/` | Trajectories, datasets and cached features |
| `models/` | Backbone, policy, world model and critic |
| `algorithms/` | Training objectives and gradient estimation |
| `evaluation/` | Metrics and benchmark protocols |

Use `scripts/` for entry points, `tests/` for checks and `docs/` for documentation. Local datasets, model weights and run outputs belong in `data/`, `checkpoints/` and `outputs/`.

## Upstream projects

The default workspace places [Fast-RUA](https://github.com/roboterax/Fast-RUA/tree/51f1db0f397e14f58b8ea71bb647a7cfe8ed28bd) at `../Fast-RUA` for the robot interface and [SuperMimic](https://github.com/HybridRobotics/supermimic/tree/278681ec185fe031a30c63b17cd6ca0eb9102f1b) at `../SuperMimic/upstream` as a reference for differentiable dynamics. [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO) is the initial benchmark.
