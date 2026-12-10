<p align="center">
  <img src="assets/screen.jpg" alt="Header" width="100%" />
</p>

# Hi, I'm Cat 🐱

Senior Consultant, Engineering, at an IT consulting firm. I help clients design and deliver enterprise platforms on .NET, Azure and SQL Server: software architecture, system integration and hands-on delivery, and increasingly agentic AI built on top of the systems they already run.

Outside client work I build open-source SQL Server tooling (database change management, diagnostics, agentic incident triage), and a 2D game engine for fun.

---

## Technologies

| Area | Public work |
|------|-------------|
| .NET / ASP.NET Core | MigrationOps, SqlServer.Mcp, OpenIddict.AuthorizationServer |
| SQL Server / data design | MigrationOps, SqlServer.EngineeringToolkit |
| Agentic AI / MCP | SqlServer.Mcp, SqlServer.OpsAgent (Claude Agent SDK) |
| Authentication / OAuth2 / OpenID Connect | OpenIddict.AuthorizationServer |
| System design | SqlServer agent stack, MigrationOps |
| Game development (MonoGame) | MonoGameFramework.Net8 |

Azure work is mostly client delivery and isn't public.

---

## Highlighted projects

### [SqlServer agent stack](https://github.com/CatFortman/SqlServer.OpsAgent)
![.NET](https://img.shields.io/badge/.NET-8.0-blue) ![Python](https://img.shields.io/badge/Python-3.13-blue) ![Claude Agent SDK](https://img.shields.io/badge/Claude_Agent_SDK-orange)

AI-assisted SQL Server incident triage, built in three parts:
[SqlServer.Mcp](https://github.com/CatFortman/SqlServer.Mcp), a read-only MCP server exposing DMV diagnostics as tools;
[SqlServer.OpsAgent](https://github.com/CatFortman/SqlServer.OpsAgent), a coordinator that delegates to scoped analyst subagents for an evidence-backed diagnosis (pre-alpha);
and [SqlServer.ScriptClassifier](https://github.com/CatFortman/SqlServer.ScriptClassifier), structured LLM extraction to decide which Toolkit scripts are safe to automate (planned).

**Features**: Read-only by design • Structured error contract • Policy enforced in code with hooks, not prompts

---

### [MigrationOps](https://github.com/CatFortman/MigrationOps)
![.NET](https://img.shields.io/badge/.NET-8.0-blue) ![GitHub stars](https://img.shields.io/github/stars/CatFortman/MigrationOps?style=flat)

Database schema versioning and source control for SQL Server. Inspired by SQL source control and Entity Framework migrations.

**Features**: Ordered, folder-per-database migrations • Checksum drift detection • Validate and rolled-back dry-run as CI gates • Web dashboard

---

### [SqlServer.EngineeringToolkit](https://github.com/CatFortman/SqlServer.EngineeringToolkit)
![SQL Server](https://img.shields.io/badge/SQL_Server-2019-CC2927?style=flat&logo=microsoft-sql-server&logoColor=white) ![GitHub stars](https://img.shields.io/github/stars/CatFortman/SqlServer.EngineeringToolkit?style=flat)

Collection of SQL Server scripts covering database operations, debugging, schema analysis, and maintenance patterns. The source material for the agent stack above.

**Features**: Performance debugging • Schema analysis • Maintenance utilities

---

### [OpenIddict.AuthorizationServer](https://github.com/CatFortman/OpenIddict.AuthorizationServer)
![.NET](https://img.shields.io/badge/.NET-9.0-blue) ![GitHub stars](https://img.shields.io/github/stars/CatFortman/OpenIddict.AuthorizationServer?style=flat)

OAuth2 / OpenID Connect authorization server implementing authentication flows using OpenIddict.

**Features**: OAuth2 flows • OpenID Connect • Token management

---

### [MonoGameFramework.Net8](https://github.com/CatFortman/MonoGameFramework.Net8)
![.NET](https://img.shields.io/badge/.NET-8.0-blue) ![GitHub stars](https://img.shields.io/github/stars/CatFortman/MonoGameFramework.Net8?style=flat)

Reusable MonoGame 3.8 (DesktopGL) framework built on .NET 8, designed as a lightweight foundation for 2D game development.

Provides a modular engine-style architecture supporting both Object-Oriented (scene-based) gameplay and Entity Component System (ECS) simulation models, with shared engine infrastructure.

Focused on clean separation between engine systems, gameplay composition, and content pipeline management, enabling flexible game architecture experimentation and rapid prototyping.

**Features**: ECS + OOP pipelines • Scene composition framework • Input buffering • Collision system • Sprite/animation system • Tilemap rendering • Shared engine library

---

## How the projects fit together

```mermaid
graph LR

subgraph Data[Data & tooling]
SQL[SqlServer.EngineeringToolkit]
MIG[MigrationOps]
end

subgraph AI[Agentic AI]
MCP[SqlServer.Mcp]
OPS[SqlServer.OpsAgent]
CLS[SqlServer.ScriptClassifier]
end

subgraph Platform[Platform & security]
AUTH[OpenIddict.AuthorizationServer]
end

subgraph Games[Games]
MG[MonoGameFramework.Net8]
end

SQL --> MCP
SQL --> CLS
MIG --> MCP
MCP --> OPS
CLS --> OPS
```

## GitHub stats

![Cat's GitHub stats](./profile/stats.svg)

![Top languages](./profile/top-langs.svg)
