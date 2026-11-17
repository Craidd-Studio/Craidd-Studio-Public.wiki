# Welcome to Craidd Studio

**Craidd Studio** is an open-source, Linux-first polyglot IDE built around a solution-first development philosophy.

Bring multiple projects and languages together in one solution, while giving each running application its own IDE window, configuration and debugging session.

Craidd Studio is currently in **early alpha**, with active development towards its first public alpha release.

## What Makes Craidd Studio Different?

### Solution-First Development

Organise Rust, C#, C++ and other supported projects within a shared `.cln` solution.

Each project maintains its own build, run and debugging configurations, allowing different languages and applications to work together.

### Linked Windows

Open multiple IDE windows connected to the same solution.

Each window can maintain its own project, debugger and execution context, while coordinated Gold controls help manage workflows spanning multiple applications.

### Debugging & Live Driver Injection (LDI)

Explore native and managed debugging using external debugger adapters.

Live Driver Injection provides an experimental approach to examining managed-to-native calls through linked debugging sessions, without replacing the original application's result.

### Profiling & Performance Analysis

Inspect process performance through CPU and memory monitoring, Gold profiling ranges, recording scopes, snapshots and supported Linux performance analysis tools.

### Language Intelligence

Rust IntelliSense is integrated through `rust-analyzer`, providing diagnostics, completion, navigation, hover information and symbol support.

Additional language integrations remain under development.

### Unity Development

Explore Unity Editor and Player workflows, including native target discovery, profiling and experimental managed C# debugging.

Some Unity capabilities remain experimental and subject to documented limitations.

---

## Documentation

This Wiki will gradually provide guides for:

- **Getting Started** — Installation, prerequisites and first launch.
- **Solutions & Projects** — Creating and managing projects.
- **Linked Windows** — Coordinating multi-project development.
- **Debugging & LDI** — Debugger workflows and cross-language inspection.
- **Profiling** — Performance monitoring and analysis.
- **Language Intelligence** — Configuring language servers.
- **Unity Development** — Unity debugging and profiling workflows.
- **Troubleshooting** — Common problems and known limitations.

Until these guides are available, refer to the repository's existing documentation.

[[View Technical Documentation](https://github.com/Craidd-Studio/Craidd-Studio-Public/tree/main/docs)](https://github.com/Craidd-Studio/Craidd-Studio-Public/tree/main/docs)

## Current Development Status

Craidd Studio is in early alpha development.

The source tree includes functional and experimental features, but not all workflows have completed public-release acceptance.

**Platform focus:** Linux

**Reported testing:** Arch Linux (GNOME/Wayland) and ChromeOS.

Windows support and additional Linux distribution testing are future development targets.

[[View Current Release Status](https://github.com/Craidd-Studio/Craidd-Studio-Public/blob/main/docs/releases/README.md)](https://github.com/Craidd-Studio/Craidd-Studio-Public/blob/main/docs/releases/README.md)

## Contributing to Craidd Studio

Craidd Studio welcomes developers, testers, designers and technical writers.

Contributions may include code, documentation, bug reports, testing evidence and design proposals.

Well-documented contributions help maintain the project's architecture and code quality.

[[Visit the GitHub Repository](https://github.com/Craidd-Studio/Craidd-Studio-Public)](https://github.com/Craidd-Studio/Craidd-Studio-Public)

---

**Craidd Studio — Bringing development together.**