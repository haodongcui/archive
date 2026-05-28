# Learning Project Archive

This repository is a low-maintenance archive of small learning projects and experiments.

Each project is kept as a normal top-level directory. The original `.git` directories are not included; this repository is the only Git repository for the archive.

## Layout

```text
BPE-Tokenizer/
DDQN-Super-Mario/
DQN-CartPole/
DnCNN/
FFDNet/
GPT2-waylandzhang/
Meta-Learning/
Transformer/
```

## Index

| Project | Area | Notes |
| --- | --- | --- |
| `BPE-Tokenizer` | LLM | BPE tokenizer implementation from scratch. |
| `GPT2-waylandzhang` | LLM | GPT-2 learning notes and code following Wayland Zhang's materials. |
| `Transformer` | LLM | Transformer implementation from scratch. |
| `DDQN-Super-Mario` | RL | DDQN Super Mario experiment. |
| `DQN-CartPole` | RL | CartPole Q-learning and DQN experiments. |
| `DnCNN` | CV | DnCNN denoising experiment. |
| `FFDNet` | CV | FFDNet denoising experiment. |
| `Meta-Learning` | Meta-learning | Meta-learning and MAML sinusoid experiments. |

## Archive Rule

When adding a new project, copy it into the repository root without its `.git` directory:

```bash
rsync -a --exclude .git --exclude .idea --exclude __pycache__ /path/to/project/ project-name/
```
