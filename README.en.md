# Zerg AI Bot, earlier version (Sc2monsterbotNewupgread)

[한국어](README.md) | **English**

A January 2026 snapshot of an AI bot that plays the Zerg race by itself in the game **StarCraft II**.

> **No longer developed.** The current bot is in [Swarm-control-in-sc2bot](https://github.com/sun475300-sudo/Swarm-control-in-sc2bot). Go there if you want to run it.

## What is this?

In StarCraft II you gather resources, build structures and units, and fight an opponent. This bot is a program that does all of that instead of a person.

![How the bot works](docs/images/how-it-works-en.svg)

The project started as a way to study how to move many units at once, with the aim of applying it to groups of drones.

## Main features

These are present in the code. How well each one performs in real matches has not been checked again.

| Feature | File |
|---|---|
| Overall control | `wicked_zerg_bot_pro.py` |
| Workers and resources | `economy_manager.py` |
| Units and buildings | `production_manager.py`, `unit_factory.py`, `tech_advancer.py` |
| Combat and fine control | `combat_manager.py`, `combat_tactics.py`, `micro_controller.py` |
| Scouting and enemy information | `scouting_system.py`, `intel_manager.py` |
| Queens | `queen_manager.py` |
| Neural network for reinforcement learning | `zerg_net.py` |
| Experiment in fixing errors with AI | `self_healing_orchestrator.py` |

## Built with

Python, burnysc2 (StarCraft II bot library), PyTorch, Vertex AI (Gemini)

## Getting started

This repository **does not run as it is.** These problems were confirmed:

- `run.py` and `zerg_net.py` are saved in an old Korean text encoding (CP949) that Python 3 cannot read.
- Some files that the code calls are missing, such as `bot_api_connector` and `self_evolution`.

To run a bot, use [Swarm-control-in-sc2bot](https://github.com/sun475300-sudo/Swarm-control-in-sc2bot). This repository is only for reading the old code.

## What is in each folder?

```text
Sc2monsterbotNewupgread/
├── *.py                  bot code (see the table above)
├── run.py                start file for AI Arena matches
├── main_integrated.py    start file for training
├── train.bat             training script for Windows
├── requirements.txt      libraries it needs
└── docs/                 guides and reports from that time (mostly in Korean)
```

The documents in `docs/` are kept as they were written in January 2026, and some mention files that no longer exist. The old README is at [docs/README_2026-01.md](docs/README_2026-01.md).

## License

[To be written] This repository has no license file.
