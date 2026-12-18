# PingServer

PingServer is an intelligent, multi-server infrastructure management platform from **PingDart**. It brings server operations, monitoring, security, application hosting, databases, backups, deployments, and disaster recovery into one secure control plane.

## Overview

Manage Linux servers from a cross-platform CLI or a Next.js web dashboard without repeatedly entering SSH passwords or running infrastructure commands manually.

PingServer uses a Rust-based architecture with:

- PingServer CLI for Windows, macOS, and Linux
- A Rust server agent for Linux hosts
- A central PingDart control plane
- A secure relay for servers behind restricted networks
- A Next.js dashboard for infrastructure operations

## Platform support

### Client platforms

- Windows
- macOS
- Linux

### Initial server platforms

- Ubuntu
- Debian
- AlmaLinux
- Rocky Linux

The agent targets Linux on x86-64 and ARM64 architectures.

## Key capabilities

- Account, organization, role, and device management
- Secure server enrollment and agent installation
- Direct and relay-based encrypted connections
- CPU, memory, disk, network, process, service, and uptime monitoring
- Firewall planning, application, verification, and rollback
- Nginx, Apache, Caddy, Docker, databases, runtimes, and security utilities
- Static, Node.js, PHP, Python, Rust, Go, Java, .NET, and Docker applications
- Database creation, migration, access control, backup, and restoration
- File management and secure server-to-server transfer
- Full-server, website, database, and configuration backups
- Load balancing, DNS, SSL, and mail infrastructure adapters
- GitHub and GitLab deployment pipelines
- Webhooks, health checks, deployment history, and rollback
- Audit logs and notifications

## Architecture

```text
CLI / Dashboard / Authorized devices
                  |
        PingDart Control Plane
       Authentication | API | Relay
                  |
           Encrypted connection
                  |
            PingServer Agent
                  |
      Linux server resources and services
```

The control plane is designed around PostgreSQL, Redis, secure WebSocket connections, structured background jobs, and signed agent updates.

## Project layout

```text
pingserver/
|-- crates/
|   |-- pingserver-core/
|   |-- pingserver-cli/
|   |-- pingserver-agent/
|   |-- pingserver-api/
|   |-- pingserver-relay/
|   |-- pingserver-worker/
|   `-- ...
|-- adapters/
|   |-- operating-systems/
|   |-- firewalls/
|   |-- runtimes/
|   |-- databases/
|   |-- webservers/
|   `-- cloud-providers/
|-- apps/
|   `-- dashboard/
|-- migrations/
|-- scripts/
|-- tests/
|-- docs/
`-- .github/workflows/
```

## Technology

| Area | Technology |
|---|---|
| Backend | Rust, Axum, Tokio |
| CLI | Rust, Clap |
| Agent | Rust, Sysinfo, systemd |
| API | OpenAPI REST and WebSocket |
| Database | PostgreSQL, SQLx |
| Cache and jobs | Redis |
| Frontend | Next.js App Router, React, TypeScript |
| UI | Tailwind CSS, TanStack, Recharts, xterm.js |
| Transport | Rustls, encrypted relay connections |

## CLI examples

```bash
pingserver login
pingserver server add --ip 203.0.113.10 --user root
pingserver connect --id PS-8F72C9A1
pingserver server health
pingserver firewall plan
pingserver install nginx
pingserver website create example.com --type nextjs
pingserver database migrate \
  --source PS-SERVER-01 \
  --target PS-SERVER-02 \
  --database production_db
pingserver backup create --type website
pingserver deploy create \
  --repo https://github.com/example/my-app \
  --branch main \
  --domain example.com \
  --type nextjs
```

Command names and options are part of the product design and may evolve during implementation.

## Development roadmap

1. Core Rust workspace, CLI, authentication, device registration, enrollment, and agent installation
2. Direct and relay connections, multi-server and multi-device support, monitoring, and jobs
3. Firewall adapters, security checks, utilities, and safe rollback
4. Hosting, runtimes, SSL, database management, and migrations
5. Backups, deployments, load balancing, DNS, and mail adapters
6. Next.js dashboard, terminal, real-time monitoring, and access management
7. Security audits, integration tests, performance tests, recovery testing, documentation, and signed installers

## Security principles

- PingDart account passwords and server credentials are separate
- SSH passwords are not retained after successful enrollment
- Each device has a cryptographic identity that can be revoked
- Server-changing operations use authorization, approval, audit, and rollback workflows
- Firewall changes must validate network paths and preserve recovery access
- Sensitive data is encrypted and secrets are stored separately
- Tenant and resource permissions must be enforced at every API boundary

## Documentation

The complete product requirements and planned system scope are available in [doc/prd.md](doc/prd.md).

## Repository

- Repository: <https://github.com/pingdart/PingServer.git>
- Organization: <https://github.com/pingdart>