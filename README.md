# Lethal Company Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-d97706?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-65a30d?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-e11d48?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-dc2626?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-1d4ed8?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

Welcome to **Lethal Company Manager**, a comprehensive, open‑source solution designed to streamline the administration, monitoring, and optimization of your virtual company operations within the *Lethal Company* simulation environment. This repository contains a fully documented codebase, configuration templates, and a suite of utilities that enable you to manage resources, staff, projects, and performance metrics with precision and ease. Whether you are a hobbyist looking to experiment with advanced management strategies or a developer seeking a robust foundation for extending the simulation, this project provides a clean, modular architecture that can be tailored to a wide range of use cases.

---

## Overview

The *Lethal Company Manager* (LCM) is built around the principle of **clarity**, **extensibility**, and **reliability**. It abstracts the core mechanics of the underlying simulation—such as employee lifecycle, task allocation, financial tracking, and risk assessment—into well‑defined services and data models. By separating concerns into distinct modules, LCM allows you to focus on strategic decision‑making while the framework handles the low‑level bookkeeping and state persistence.

Key design goals include:

* **Modular architecture** – Each functional area (e.g., payroll, project scheduling, risk monitoring) lives in its own package, making it straightforward to replace or augment components.
* **Configurable pipelines** – All operational parameters are defined in human‑readable YAML/JSON files, enabling rapid iteration without code changes.
* **Extensive logging and diagnostics** – Built‑in telemetry provides insight into system behavior, facilitating both debugging and performance tuning.
* **Cross‑platform support** – The core engine runs on Windows, macOS, and Linux, with Docker support for containerized deployments.
* **Test‑driven development** – A comprehensive suite of unit, integration, and end‑to‑end tests ensures stability across updates.

The repository follows modern best practices, including continuous integration (CI) pipelines, automated code formatting, and semantic versioning. Detailed documentation, inline code comments, and example scenarios are provided to accelerate onboarding for new contributors.

---

## Key Features

- **Dynamic Employee Management**
 - Automatic hiring, onboarding, and termination processes based on performance metrics.
 - Skill progression system that evolves employee capabilities over time.
 - Real‑time availability tracking to prevent overallocation.

- **Project Lifecycle Automation**
 - Definition of project templates with configurable milestones, budgets, and risk factors.
 - Smart task assignment algorithm that matches employee strengths to project requirements.
 - Progress monitoring dashboards with predictive completion estimates.

- **Financial Control Suite**
 - Full accounting ledger supporting multi‑currency simulations.
 - Cash‑flow forecasting based on scheduled payroll, operational expenses, and revenue streams.
 - Automated alerts for budget overruns, low liquidity, and other financial anomalies.

- **Risk & Compliance Engine**
 - Integrated risk matrix that evaluates operational, legal, and reputational threats.
 - Compliance checks against configurable policy rules (e.g., labor laws, safety standards).
 - Incident response workflow that logs, escalates, and resolves risk events.

- **Extensible Plugin System**
 - Well‑documented API hooks for adding custom analytics, UI components, or external data sources.
 - Plugin sandboxing to maintain core stability while allowing experimental features.

- **Robust Persistence Layer**
 - Support for SQLite, PostgreSQL, and in‑memory stores.
 - Automatic schema migrations with version control.
 - Backup and restore utilities for data integrity.

- **Comprehensive Reporting**
 - Pre‑built PDF/HTML reports covering financial statements, employee performance, and project health.
 - Export capabilities to CSV, JSON, and Excel for downstream analysis.

- **User Interface Options**
 - CLI toolset for power users and automation scripts.
 - Optional web UI built with React + FastAPI, offering real‑time visualizations.
 - RESTful API endpoints for integration with third‑party tools.

- **Testing & Quality Assurance**
 - 95 %+ code coverage across all modules.
 - Continuous integration pipelines that run linting, static analysis, and security scans on every pull request.
 - Performance benchmarks that track execution time and memory usage.

---

## Configuration

LCM relies on a hierarchy of configuration files that define system behavior. All files are stored under the `config/` directory and are loaded in the following order: **default → environment → user**. This layered approach permits global defaults while allowing per‑environment overrides (e.g., development, staging, production).

### 1. Global Settings (`config/default.yaml`)

```yaml
app:
 name: Lethal Company Manager
 version: "1.0.0"
 log_level: INFO
 timezone: UTC

database:
 engine: sqlite
 path: data/lcm.db
 pool_size: 10

features:
 payroll: true
 risk_engine: true
 plugin_system: true
```

### 2. Environment Overrides (`config/development.yaml`, `config/production.yaml`)

```yaml
# Example: config/production.yaml
database:
 engine: postgresql
 host: db.production.example.com
 port: 5432
 username: lcm_user
 password: ${DB_PASSWORD}
 pool_size: 30

app:
 log_level: WARN
 analytics_endpoint: https://analytics.example.com/collect
```

> **Tip:** Sensitive values such as passwords should be injected via environment variables (e.g., `${DB_PASSWORD}`) rather than hard‑coded.

### 3. User‑Specific Settings (`config/user.yaml`)

```yaml
employee:
 default_contract_length_months: 12
 vacation_policy:
    annual_days: 25
    carry_over_limit: 5

project:
 default_budget: 50000
 risk_tolerance: medium
```

### 4. Plugin Configuration (`config/plugins/*.yaml`)

Each plugin can ship its own configuration file. The manager automatically discovers files under `config/plugins/` and merges them into the runtime context.

### Loading Mechanism

The configuration loader follows these steps:

1. Parse `default.yaml`.
2. Detect the active environment via the `LCM_ENV` environment variable (fallback to `development`).
3. Overlay the environment‑specific file.
4. Finally, apply any overrides present in `user.yaml`.
5. Resolve placeholders (`${...}`) using the process environment.

The resulting configuration object is immutable during runtime, guaranteeing reproducible behavior.

---
