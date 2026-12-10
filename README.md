# Selected UC Berkeley Projects

Six course projects spanning software engineering, computer security, artificial intelligence, and optimization.

## Encrypted File Storage and Sharing

**CS 161 · Go · Spring 2023**

Co-developed a multi-user file-sharing client with encrypt-then-MAC storage using AES-CTR and HMAC-SHA-512. Used Argon2 for password-based key derivation, RSA-OAEP and RSA signatures for sharing invitations, and file-key rotation for access revocation. Linked encrypted chunks supported appends without rewriting the existing file contents.

## Pacman AI Agents

**CS 188 · Python, pycosat · Spring 2022**

Built agents that progressed from A* navigation and adversarial game-tree search to SAT-based planning and probabilistic ghost tracking. Implemented value iteration, epsilon-greedy tabular Q-learning, and feature-based approximate Q-learning to develop and test policies in simulated environments.

## Provable Robustness for Neural Classifiers

**EECS 127 · Python, PyTorch · Fall 2022**

Evaluated a ReLU-based MNIST classifier with adversarial examples generated using a Fast Gradient Sign Method variant. Prototyped a verifier using linear relaxations and Lagrangian dual bounds, then compared standard cross-entropy training with a dual-bound robustness objective.

## Build Your Own World

**CS 61B · Java, StdDraw · Spring 2021**

Co-developed a 2D dungeon game whose seed determines a repeatable layout of rooms and corridors. Implemented move undo and animated replay from recorded inputs so players could revisit a saved session step by step.

## Gitlet

**CS 61B · Java · Spring 2021**

Built a Git-style command-line version control system with staging, commits, branch checkout, and file restoration. Used SHA-1 content-addressed storage to share unchanged file data across snapshots and a three-way merge to mark conflicting edits.

## Radio Tower Placement Optimizer

**CS 170 · Python · Spring 2022**

Co-developed a geometric set-cover solver for radio tower placement. A two-stage greedy heuristic prioritized sites by marginal coverage gain, then penalized overlap with selected towers when ranking the remaining candidates.

## Source repositories

- [Encrypted File Storage and Sharing](https://github.com/chronos-yao/cs161-encrypted-file-storage)
- [Provable Robustness for Neural Classifiers](https://github.com/chronos-yao/eecs127-neural-classifier-robustness) — original notebook snapshot
- [Build Your Own World](https://github.com/chronos-yao/cs61b-build-your-own-world)
- [Gitlet](https://github.com/chronos-yao/cs61b-gitlet)
- [Radio Tower Placement Optimizer](https://github.com/chronos-yao/cs170-radio-tower-placement)

Pacman AI Agents is listed above as a project summary. Its source files are unavailable in the archived submissions.
