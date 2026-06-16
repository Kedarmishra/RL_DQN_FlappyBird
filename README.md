# Flappy Bird DQN

A Deep Q-Network (DQN) agent that learns to play Flappy Bird using Reinforcement Learning and PyTorch.

## Features

* Deep Q-Learning (DQN)
* Experience Replay
* Target Network
* Epsilon-Greedy Exploration
* Model Saving and Loading


## Train the Agent

```bash
python agent.py flappybirdv0 --train
```

## Test the Agent

```bash
python agent.py flappybirdv0
```

## Project Files


agent.py               # Training and testing logic
dqn.py                 # Neural network model
experience_replay.py   # Replay memory
parameters.yaml        # Hyperparameters
runs/                  # Saved models and logs



## Technologies Used

* Python
* PyTorch
* Gymnasium
* Flappy Bird Gymnasium
