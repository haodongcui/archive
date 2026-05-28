# Learning Project Archive

This repository is a low-maintenance archive of small learning projects and experiments.

The projects are kept as normal subdirectories. Their original `.git` directories are not included; this repository is the only Git repository for the archive.

## Layout

```text
projects/
  Archive-LLMs/
    BPE-Tokenizer/
    GPT2-waylandzhang/
    Transformer/
  messy-proj/
    DDQN-Super-Mario/
    DQN-CartPole/
    DnCNN/
    FFDNet/
    Meta-Learning/
```

## Index

| Path | Notes |
| --- | --- |
| `projects/Archive-LLMs/BPE-Tokenizer` | BPE tokenizer implementation from scratch. |
| `projects/Archive-LLMs/GPT2-waylandzhang` | GPT-2 learning notes and code following Wayland Zhang's materials. |
| `projects/Archive-LLMs/Transformer` | Transformer implementation from scratch. |
| `projects/messy-proj/DDQN-Super-Mario` | DDQN Super Mario experiment. |
| `projects/messy-proj/DQN-CartPole` | CartPole Q-learning and DQN experiments. |
| `projects/messy-proj/DnCNN` | DnCNN denoising experiment. |
| `projects/messy-proj/FFDNet` | FFDNet denoising experiment. |
| `projects/messy-proj/Meta-Learning` | Meta-learning and MAML sinusoid experiments. |

## Archive Rule

When adding a new project, copy it into `projects/` without its `.git` directory:

```bash
rsync -a --exclude .git --exclude .idea --exclude __pycache__ /path/to/project/ projects/project-name/
```

