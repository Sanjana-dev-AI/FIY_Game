# Flappy Bird DQN

A Deep Q-Network (DQN) agent that plays Flappy Bird with the `FlappyBird-v0`
Gymnasium environment. The included checkpoint can be run immediately, or you
can train a new policy with the settings in `parameters.yaml`.

## Setup

Use Python 3. Install the required packages:

```powershell
python -m pip install flappy-bird-gymnasium gymnasium pyyaml torch
```

For GPU-accelerated PyTorch, install the build that matches your CUDA setup
using the [official PyTorch installation selector](https://pytorch.org/get-started/locally/).
The agent automatically selects CUDA, Apple MPS, or CPU when available.

## Play With The Included Model

From the project directory, run:

```powershell
python agent.py flappybirdv0
```

This loads `runs/flappybirdv0.pt` and opens a game window. Evaluation continues
through successive episodes; press `Ctrl+C` in the terminal to stop it.

## Train

```powershell
python agent.py flappybirdv0 --train
```

Training runs without a game window. The agent prints each episode's reward,
decays exploration over time, and saves the best policy to
`runs/flappybirdv0.pt`. Best-reward updates are appended to
`runs/flappybirdv0.log`.

## Configuration

The `flappybirdv0` section in `parameters.yaml` controls the learning rate,
discount factor, exploration schedule, replay memory, batch size, target
network synchronization, and episode reward threshold. The command-line name
must match a section in that file.

## Project Files

- `agent.py`: training and evaluation loop, command-line entry point
- `dqn.py`: Q-network definition
- `experience_replay.py`: replay buffer used during training
- `parameters.yaml`: hyperparameter sets
- `runs/flappybirdv0.pt`: saved policy checkpoint
- `runs/flappybirdv0.log`: best training rewards