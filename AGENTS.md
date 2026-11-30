# Agent Guide

This repository contains my personal Neovim configuration.

## Guidelines

- Never upgrade Neovim itself, plugins, or tools unless explicitly requested by the user
- For plugin or tools upgrades, observe a one-week cooldown from the target release or commit date;
  no automatic check enforces this constraint, this is our responsability

## Automatically generated files

The following files are generated automatically and thus must not be updated directly:

- `./lazy-lock.json`: updated by the plugin manager, Lazy.nvim.
