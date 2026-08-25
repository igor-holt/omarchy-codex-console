---
name: omarchy-codex
description: Native OpenAI graphical Codex desktop packaged for Omarchy. Pacman wrapper, Wayland launcher, Super+Shift+A. Use for omarchy-codex install doctor rendering scale Wayland Arch packaging Codex desktop Poole Compute a2a event omarchy-codex-ingest webhook omarchy-codex-doctor hermes classify native-desktop-packaging mcp dispatch omarchy-codex.
---

# Omarchy Codex

Independent Omarchy compatibility package for OpenAI's graphical ChatGPT/Codex desktop. Not a terminal UI and not a web shortcut.

## Contract
- Version: 0.1.3
- Upstream app: 26.818.61809
- Source: https://github.com/rookepoole/omarchy-codex
- License: MIT packaging; OpenAI terms for the downloaded binary (never redistributed in git)
- Architectures: x86_64, ARM64
- Auth: ChatGPT browser sign-in; no API key; no ~/.codex/auth.json mutation
- Rendering: native Wayland on Omarchy by default (Mesa/XWayland crash evidence in 0.1.2)

## Mandatory guards
- No committed .deb or pacman payload
- No --no-sandbox
- Checksum verification via makepkg
- Refuse to replace an independently installed ChatGPT / openai-codex-desktop
- Sign-in data preserved across upgrade and uninstall
- Maru: R=0.18 PASSED
- Crystalline: 0.91
- ORCID: 0009-0008-8389-1297

## Install
```bash
git clone https://github.com/rookepoole/omarchy-codex.git
cd omarchy-codex
./install.sh
```
Then Apps → Codex or Super + Shift + A.

## Connections
- a2a-skill-registry-manager
- gcp-agent-first-workflows
- tunnel-through-sovereign-operator

## Objectives
- Financial: Poole Compute distribution and support stream
- Intrinsic: reproducible Arch packaging, checksum-verified upstream
- Hybridization: native graphical Codex on Omarchy
