# Executive

Executive is a cross-platform (Windows & Debian Linux) C++23-based runtime for developing real-time simulators.

While using it, simulation logic is written against a small set of API library. All of an application's modules are compiled into a single shared library (`.so`/`.dll`) so they don't drift out of sync with each other. Thereon, **Executive** runtime loads and runs those modules at a configured real-time frequency, and a separate GUI attaches to the running Executive instance to allow monitoring, editing, and controlling the simulation.

## Components

| Component | What it is |
|---|---|
| **Executive Library** | Headers + compiled library for module developers. It provides: `Module` base-class, `Executive` access, `Log`, `Config`, `CommInterface`, and `Time` synchronization. |
| **Executive Runtime** | The execution environment. Loads simulation modules, runs each at its configured frequency and states, manages comm interfaces, and provides an on-demand execution of test-scripts. |
| **GUI** | Management and monitoring environment. Launches and attaches to Executive instance, provides log output, allows exposed-variable monitoring and editing, and other management, monitoring and control features. |

Simulation modules are loaded **in-process** inside *executive runtime*. Hence, *module*-to-*module* and *module*-to-*executive* calls are in-process direct calls. The GUI, however, runs in a separate process, and talks to the Executive over local IPC — shared memory, and a control channel.

&nbsp;

## License

Executive is licensed under the [Executive License](LICENSE) — Copyright (c) 2026 CronBlocks.
