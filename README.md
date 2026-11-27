<div align="center">

# MUNO

### Custom Blender-Based Desktop Application with AI-Assisted 3D Workflows

![Blender](https://img.shields.io/badge/Blender-F5792A?style=flat-square&logo=blender&logoColor=white)
![AI Workflows](https://img.shields.io/badge/AI--Assisted_3D-6366F1?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)

</div>

**MUNO** is a custom Blender-based desktop application integrating **AI-assisted 3D creation workflows** on top of a clean, maintainable upstream overlay architecture.

Rather than maintaining a messy hard fork, MUNO isolates custom changes in src/ and applies them cleanly onto the pinned Blender upstream/ submodule during source generation and build.

---

## Repository Architecture

| Directory / File | Purpose |
| :--- | :--- |
| upstream/ | Pinned Blender source tree managed as a Git submodule |
| src/ | MUNO overlay changes applied on top of upstream Blender |
| cmake/ | Custom CMake build overrides (muno_overrides.cmake) |
| scripts/ | Cross-platform source generation, conflict checks, and build automation (unix/, windows/, generate_config.py) |
| docs/ | Architecture notes, build flow, milestones, and engineering decisions |
| source/ *(generated)* | Local working tree assembled from upstream/ + src/ (git-ignored) |
| uild/ *(generated)* | Local compiled build output (git-ignored) |

---

## Development Workflow

1. **Initialize submodules & prerequisites** — See [docs/BUILD_PREREQUISITES.md](docs/BUILD_PREREQUISITES.md).
2. **Generate the merged source tree** — Combines upstream/ with src/ and checks for overlay conflicts (see [docs/SOURCE_WORKFLOW.md](docs/SOURCE_WORKFLOW.md)).
3. **Build & run** — Use Makefile or the platform scripts under scripts/unix/ and scripts/windows/.

---

## Documentation

- **[Project Plan](docs/MUNO_PLAN.md)** — Overall vision and system architecture
- **[Project Status](docs/PROJECT_STATUS.md)** — Current working and in-progress components
- **[Milestones](docs/MILESTONES.md)** — Implementation roadmap
- **[Engineering Decisions](docs/ENGINEERING_DECISIONS.md)** — Durable architectural choices
- **[Source Workflow](docs/SOURCE_WORKFLOW.md)** — Generating source/ from upstream/ + src/
- **[Build Flow](docs/MUNO_BUILD_FLOW.md)** & **[Build Prerequisites](docs/BUILD_PREREQUISITES.md)** — Dependencies and compilation steps
- **[Project Log](docs/PROJECT_LOG.md)** — Chronological engineering log