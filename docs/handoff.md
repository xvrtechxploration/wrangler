# Wrangler — Network Automation Project (Chat Handoff)

## Context

I am a network engineer building a personal development environment called **Cowboy Dev Range**.
Projects live under:

```
~/dev/cowboy
```

Each project follows a structured template designed for learning, documentation, and portfolio building.

Example project structure:

```
project/
├── src/
├── scripts/
├── docs/
├── demo/
│   └── screenshots/
├── README.md
├── roadmap.md
├── architecture.md
├── Makefile
└── .meta
```

Each project is launched using a CLI tool called **bootstrap**, which opens a development workspace.

---

# Wrangler

Wrangler is the **network automation project**.

Goal:

Build a CLI tool for interacting with network devices in a structured way.

This project will focus on:

• Python
• API interaction
• SSH automation
• YAML configuration
• Network device inventory

---

# Project Concept

Wrangler will act as a small **network automation framework**.

Example commands:

```
wrangler inventory
wrangler run show-version
wrangler run show-ip-int
wrangler config deploy
```

Inventory will be defined in YAML.

Example:

```
devices:
  spine01:
    host: 10.0.0.11
    role: spine
    device_type: nxos

  leaf01:
    host: 10.0.0.21
    role: leaf
    device_type: nxos
```

---

# Learning Goals

This project is intended to teach:

• Python CLI design
• YAML configuration parsing
• SSH automation with libraries like Netmiko or Paramiko
• structured network device data models
• command execution across multiple devices
• logging and error handling

---

# Phase Plan

Phase 1
Basic CLI

```
wrangler inventory
wrangler run <command>
```

Phase 2
Device abstraction layer

```
device.connect()
device.run()
```

Phase 3
Parallel execution

Run commands across multiple devices.

Phase 4
Configuration automation

Push config templates.

---

# Environment

Laptop OS:

CachyOS (Arch-based Linux)

Editor:

Neovim

Dev workspace launcher:

Hyprland workspace layout script

---

# What I want help with

1. Designing a clean Python CLI structure
2. Building the device abstraction layer
3. YAML inventory parsing
4. Running commands across devices
5. Structuring this as a portfolio-quality project

---

# First Task

Help design the initial Wrangler project layout and the first working CLI command.

Goal:

```
wrangler inventory
```

should read the YAML inventory and print structured device information.

---
