<pre align="center">
█   █  ███  ████  ████   ███  █   █ ████   ███  ████  ████
██ ██ █   █ █   █ █   █ █   █ ██  █ █   █ █   █     █ █   █
█ █ █ █████ █   █ ████  █████ █ █ █ █   █ █████  ███  █   █
█   █ █   █ █   █ █     █   █ █  ██ █   █ █   █     █ █   █
█   █ █   █ ████  █     █   █ █   █ ████  █   █ ████  ████

        SYSTEMS ONLINE // HUMAN AT THE CONTROLS
</pre>

<h1 align="center">Leo Lara</h1>

<p align="center">
  <strong>Founder · Systems Architect · U.S. Marine Corps Veteran · Cybersecurity Student</strong>
  <br />
  <sub>I turn scattered tools into owned, observable systems that do real work.</sub>
</p>

<p align="center">
  <a href="https://madpanda3d.com">
    <img alt="Founder of MADPANDA3D" src="https://img.shields.io/badge/FOUNDER-MADPANDA3D-E11D48?style=for-the-badge&labelColor=0B1120" />
  </a>
  <img alt="U.S. Marine Corps Veteran" src="https://img.shields.io/badge/VETERAN-U.S._MARINE_CORPS-C6A15B?style=for-the-badge&labelColor=0B1120" />
  <img alt="Cybersecurity Student" src="https://img.shields.io/badge/STUDY-CYBERSECURITY-22D3EE?style=for-the-badge&labelColor=0B1120" />
</p>

---

```console
leo@madpanda3d:~$ mission
Build the system I could not find.

leo@madpanda3d:~$ operating_model
AI expands execution bandwidth.
Judgment, ownership, and verification stay human.

leo@madpanda3d:~$ status
Founder mode: active.
Systems: online.
Work: compounding.
```

## `whoami`

I did not arrive at software through a straight line.

I spent four years as an **Aircraft Rescue Firefighter in the U.S. Marine Corps**, then moved into telecom emergency-response and break/fix work supporting T-Mobile. That path eventually led to nearly two years in an AWS engineering role.

Every chapter taught me the same lesson:

> A system is only impressive if it keeps working when conditions stop being ideal.

In early 2024, a 3D printer turned a long-running idea into **MADPANDA3D**. What began with 3D design and early commissions expanded into web development, Linux, cybersecurity, network defense, automation, private-cloud infrastructure, and agentic systems.

Today I run MADPANDA3D as a veteran-owned technology agency and operate as a solo systems architect with an AI agent stack around me. I do not use AI to avoid thinking. I use it to increase execution bandwidth across research, design, engineering, QA, deployment, documentation, and operations—while keeping a human accountable at every important boundary.

I am also enrolled in **National University’s Cybersecurity program**. The deeper I go into security, infrastructure, business, and the human side of systems, the more convinced I become that the real work is integration: connecting the parts, making state visible, and leaving behind something another person can actually operate.

## `system_architecture`

MADPANDA3D is not a collection of disconnected experiments. The long-term mission is one owned operating stack.

```mermaid
flowchart TB
    L["LEO / operator"] --> M["MADPANDA3D / one operating stack"]

    M --> P["Products + marketplaces"]
    M --> A["Agentic systems + MCP"]
    M --> I["Private cloud + observability"]
    M --> B["CRM + automation + client delivery"]

    P --> K["Filesystem-first knowledge + memory"]
    A --> K
    I --> K
    B --> K

    classDef core fill:#0B1120,stroke:#E11D48,color:#FFFFFF,stroke-width:2px;
    classDef lane fill:#111827,stroke:#22D3EE,color:#FFFFFF;
    classDef knowledge fill:#111827,stroke:#F59E0B,color:#FFFFFF;

    class L,M core;
    class P,A,I,B lane;
    class K knowledge;
```

## `active_systems`

Some of my most ambitious work is private by design. These descriptions show the problems I am solving without exposing the infrastructure behind them.

| System | Current mission | State |
|---|---|---:|
| **J.A.R.V.I.S. + KYBER** | A local-first agent stack combining voice, orchestration, memory, tools, and operator-visible sessions with a Linux-native desktop workbench. | `ACTIVE / PRIVATE` |
| **Charter** | A captain-first South Florida marketplace bringing discovery, verified onboarding, bookings, payments, QR tickets, and secure transfers into one marine platform. | `LAUNCH-STAGE` |
| **Home Lab + SOC/NOC** | A self-hosted command and observability plane with live telemetry, incident workflows, audit trails, approval gates, and provider-readiness views. | `OPERATIONAL` |
| **MAD MCP Portal** | An authenticated connector control plane that lets agents discover and route governed tools, services, skills, playbooks, and support workflows. | `DEPLOYED` |
| **MADPANDA Knowledge OS** | A filesystem-first system that turns business, academic, technical, and AI-conversation evidence into durable notes, source maps, journals, and scoped retrieval. | `OPERATIONAL` |

## `selected_public_work`

| Project | What it demonstrates |
|---|---|
| **[QDRANT-MCP](https://github.com/MADPANDA3D/QDRANT-MCP)** | A managed vector-memory layer for agents with dry-run mutation previews, bulk maintenance, validation, quality controls, and authenticated hosted access. |
| **[GHL-MCP](https://github.com/MADPANDA3D/GHL-MCP)** | 269+ documented tools across 19+ categories, with multi-tenant CRM routing, safe-mode writes, health checks, and self-tests. |
| **[DISCORD-MCP](https://github.com/MADPANDA3D/DISCORD-MCP)** | A Java/Python automation service for moderated Discord operations, async jobs, scheduled audits, and confirm-gated actions. |
| **[FFMPEG-MCP](https://github.com/MADPANDA3D/FFMPEG-MCP)** | Preset-only asynchronous media processing with validation, queues, signed downloads, templates, brand kits, and social exports. |
| **[MAD Card Exchange](https://github.com/MADPANDA3D/MAD-CARD-EXCHANGE-PUBLIC)** | A proprietary, visual-first collecting platform whose public showcase includes demos, screenshots, and [101 public releases](https://github.com/MADPANDA3D/MAD-CARD-EXCHANGE-PUBLIC/releases). |

The public lab also includes **[HOSTINGER-MCP](https://github.com/MADPANDA3D/HOSTINGER-MCP)**, **[CF-MCP](https://github.com/MADPANDA3D/CF-MCP)**, **[GOOGLE-MCP](https://github.com/MADPANDA3D/GOOGLE-MCP)**, **[ARCH-KITTY-CONFIG](https://github.com/MADPANDA3D/ARCH-KITTY-CONFIG)**, and **[HYPRLAND-THEMES](https://github.com/MADPANDA3D/HYPRLAND-THEMES)**.

## `engineering_doctrine`

- **Own the stack.** Critical workflows should be understandable, observable, replaceable, and under operator control.
- **AI needs boundaries.** Specialized agents get scoped tools, explicit routes, and human approval at high-risk edges.
- **Reliability beats theater.** Dry runs, tests, health checks, logs, readback, rollback paths, and honest failure states are product features.
- **Build from the root cause.** One fix at the shared boundary is better than patches scattered across every caller.
- **Knowledge should compound.** Decisions and evidence belong in durable systems—not trapped inside one chat, dashboard, or person’s memory.
- **Ship the smallest complete unit.** Working, verified, and maintainable beats impressive-looking complexity.

<details>
<summary><strong>Toolbox // expand</strong></summary>

<br />

<p>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="Rust" src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" />
  <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img alt="Bash" src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" />
</p>

<p>
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img alt="Tauri" src="https://img.shields.io/badge/Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=white" />
  <img alt="Three.js" src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white" />
</p>

<p>
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=111827" />
  <img alt="Proxmox" src="https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white" />
  <img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" />
  <img alt="Grafana" src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" />
</p>

<p>
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
  <img alt="Qdrant" src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white" />
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=111827" />
  <img alt="Obsidian" src="https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white" />
</p>

</details>

## `open_channel`

I work best on problems that cross boundaries:

- product + automation
- AI agents + governed tools
- software + infrastructure
- CRM + web + operations
- private cloud + observability
- scattered knowledge + one source of truth

I especially care about helping small businesses and veteran entrepreneurs gain ownership of their technology instead of inheriting another pile of subscriptions.

If your current stack is **five tools, three spreadsheets, two automations, and no trusted source of truth**, that is exactly my kind of problem.

<p align="center">
  <a href="mailto:LeoLara@madpanda3d.com">
    <img alt="Start a conversation" src="https://img.shields.io/badge/START_A_CONVERSATION-EMAIL-E11D48?style=for-the-badge&labelColor=0B1120&logo=gmail&logoColor=white" />
  </a>
  <a href="https://madpanda3d.com">
    <img alt="Explore MADPANDA3D" src="https://img.shields.io/badge/EXPLORE-MADPANDA3D-22D3EE?style=for-the-badge&labelColor=0B1120&logo=googlechrome&logoColor=white" />
  </a>
  <a href="https://www.linkedin.com/in/leonardo-lara-14444ab5">
    <img alt="Connect on LinkedIn" src="https://img.shields.io/badge/CONNECT-LINKEDIN-0A66C2?style=for-the-badge&labelColor=0B1120&logo=linkedin&logoColor=white" />
  </a>
</p>

<p align="center">
  <code>BUILD THE SYSTEM // OBSERVE THE SYSTEM // OWN THE SYSTEM</code>
  <br />
  <sub>MADNESS, DISCIPLINE & PANDA POWER.</sub>
</p>
