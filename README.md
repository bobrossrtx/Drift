# drift

Track and compare your local development environment state. Snapshot configs, dependencies, and runtime versions to debug "works on my machine" bugs and audit changes over time.

---

## Table of Contents
- [Overview](#overview)
- [Why drift?](#why-drift)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

`drift` is a minimal, fast CLI tool that tracks and compares your development environment state. It empowers developers to snapshot, diff, and audit project setups—solving configuration drift, dependency issues, and mysterious environment bugs.

---

## Why drift?
- "Works on my machine" is real: invisible changes cause hours of debugging.
- Most state tracking is manual, ad-hoc, or incomplete.
- Not just local: can track states across CI, remote servers, and containers.
- Security & compliance: Know exactly what changed, when, and why.

---

## Features
- **Snapshot**: Capture versions, dependencies, configs, env vars, services.
- **Compare & Diff**: See what's changed between any two snapshots.
- **Audit & History**: Timeline of environment changes.
- **Watch & Alert**: Optionally monitor for drift in real-time.
- **Report & Export**: Generate clear reports in markdown or JSON.

---

## Installation

**(Coming soon: Installation instructions for Cargo, Go modules, or Homebrew)**

---

## Usage

```bash
# Snapshot current environment state
$ drift snapshot dev-2024-11-14

# Compare two snapshots
$ drift compare dev-2024-11-14 prod-2024-11-15

# View history of environment states
$ drift history

# Watch for drift changes in background
$ drift watch

# Generate a report
$ drift report --format markdown
```

---

## Roadmap
- [x] MVP: CLI, snapshot, compare, audit log
- [ ] Configurable snapshot sources
- [ ] Extensible plugins (language, file selectors)
- [ ] Team snapshot sync
- [ ] Cloud backup for compliance
- [ ] IDE and CI integrations
- [ ] Security scanning support

---

## Contributing

Pull requests, ideas, and feedback are warmly welcome! Open an issue or PR to share your thoughts, feature requests, or bugs.

---

## License

MIT (see LICENSE)
