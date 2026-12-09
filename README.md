# Hi, I'm Cat 🐱  
Technical Lead / Software Developer focused on backend systems, full-stack development, and software architecture.

I specialize in designing and building reliable, maintainable software systems across backend services, cloud platforms, data tooling, agentic AI, and game development.

---

## Technologies

| Skills | Applied Work |
|--------|-------------|
| ⚙️ .NET / ASP.NET Core | Full-stack web applications (MatchConnect, auth systems), MigrationOps |
| ☁️ Azure Cloud Services | Event-driven architecture exploration (in progress) |
| 🔐 Authentication / OAuth2 / JWT | OpenIddict.AuthorizationServer |
| 🗄️ SQL Server / Data Design | MigrationOps, SqlServer.EngineeringToolkit |
| 🤖 Agentic AI / MCP | SqlServer.Mcp, SqlServer.OpsAgent (Claude Agent SDK) |
| 🌐 SPA Development (TypeScript) | Angular-based client architecture |
| 🎮 Game Development (MonoGame) | MonoGameFramework.Net8 |
| 🧱 System Design | MigrationOps, SqlServer agent stack, Auth Server |
| 🔄 Data Pipelines | Transaction analysis + logging concepts (planned) |

---

## ⭐ Highlighted Projects

### [MigrationOps](https://github.com/CatFortman/MigrationOps)  
![.NET](https://img.shields.io/badge/.NET-8.0-blue) ![GitHub stars](https://img.shields.io/github/stars/CatFortman/MigrationOps?style=flat)

Database schema versioning and source control for SQL Server. Inspired by SQL source control and Entity Framework migrations.

**Features**: Ordered, folder-per-database migrations • Checksum drift detection • Validate and rolled-back dry-run as CI gates • Web dashboard

---

### [SqlServer agent stack](https://github.com/CatFortman/SqlServer.OpsAgent)  
![.NET](https://img.shields.io/badge/.NET-8.0-blue) ![Python](https://img.shields.io/badge/Python-3.13-blue) ![Claude Agent SDK](https://img.shields.io/badge/Claude_Agent_SDK-orange)

AI-assisted SQL Server incident triage, built in three parts:
[SqlServer.Mcp](https://github.com/CatFortman/SqlServer.Mcp), a read-only MCP server exposing DMV diagnostics as tools;
[SqlServer.OpsAgent](https://github.com/CatFortman/SqlServer.OpsAgent), a coordinator that delegates to scoped analyst subagents for an evidence-backed diagnosis (pre-alpha);
and [SqlServer.ScriptClassifier](https://github.com/CatFortman/SqlServer.ScriptClassifier), structured LLM extraction to decide which Toolkit scripts are safe to automate (planned).

**Features**: Read-only by design • Structured error contract • Policy enforced in code with hooks, not prompts

---

### [MonoGameFramework.Net8](https://github.com/CatFortman/MonoGameFramework.Net8)  
![.NET](https://img.shields.io/badge/.NET-8.0-blue) ![GitHub stars](https://img.shields.io/github/stars/CatFortman/MonoGameFramework.Net8?style=flat)

Modular MonoGame 3.8 framework for .NET 8, with ECS and OOP templates over a shared engine library for 2D game development.

**Features**: ECS and scene-based OOP templates • Input, sprite, animation and tilemap systems • Content pipeline setup

---

### [SqlServer.EngineeringToolkit](https://github.com/CatFortman/SqlServer.EngineeringToolkit)  
![SQL Server](https://img.shields.io/badge/SQL_Server-2019-CC2927?style=flat&logo=microsoft-sql-server&logoColor=white) ![GitHub stars](https://img.shields.io/github/stars/CatFortman/SqlServer.EngineeringToolkit?style=flat)

Collection of SQL Server scripts covering database operations, debugging, schema analysis, and maintenance patterns.

**Features**: Performance debugging • Schema analysis • Maintenance utilities

---

### [OpenIddict.AuthorizationServer](https://github.com/CatFortman/OpenIddict.AuthorizationServer)  
![.NET](https://img.shields.io/badge/.NET-9.0-blue) ![GitHub stars](https://img.shields.io/github/stars/CatFortman/OpenIddict.AuthorizationServer?style=flat)

OAuth2 / OpenID Connect authorization server implementing authentication flows using OpenIddict.

**Features**: OAuth2 flows • OpenID Connect • Token management

---
## 🗺️ Domain Map

```mermaid
graph TB

subgraph A[Applications]
MC[MatchConnect]
MG[MonoGameFramework]
end

subgraph B[Platform & Security]
AUTH[Auth Server - OpenIddict]
MIG[MigrationOps]
end

subgraph C[Data & Tooling]
SQL[SqlServer Toolkit]
end

subgraph D[Agentic AI]
MCP[SqlServer.Mcp]
OPS[SqlServer.OpsAgent]
CLS[SqlServer.ScriptClassifier]
end

subgraph E[Future Architecture Work]
AZ[Event-Driven Pipeline]
end

SQL --> MCP
SQL --> CLS
MCP --> OPS
CLS --> OPS
MIG --> MCP
```

## 💯 GitHub Stats

[![GitHub stats](https://github-readme-stats.vercel.app/api?username=CatFortman&show_icons=true&theme=gruvbox)](https://github.com/CatFortman)

[![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=CatFortman&layout=compact&langs_count=6&theme=gruvbox)](https://github.com/CatFortman)

---

![](https://komarev.com/ghpvc/?username=CatFortman&color=orange)
