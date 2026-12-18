Product Requirements Document (PRD)
PingServer – Intelligent Server Management Platform
Parameter	Details
Product name	PingServer
Brand	PingDart
Version	1.0
Backend language	Rust
Frontend	Next.js, React, TypeScript, Tailwind CSS
Architecture	CLI + Server Agent + Central Control Plane + Web Dashboard
Client platforms	Windows, macOS, Linux
Initial server platforms	Ubuntu, Debian, AlmaLinux, Rocky Linux
Product type	Multi-server infrastructure management platform
Development approach	Backend first, followed by frontend integration
1. Product overview
PingServer is a centralized server management platform that enables users to securely connect, configure, monitor, deploy, protect and maintain multiple servers from a single account.

Users can manage their infrastructure through:
- PingServer CLI
- Next.js web dashboard
- Authorized desktop devices
- PingServer Agent
- Central PingDart Control Plane
The primary objective is to simplify server administration without requiring users to repeatedly enter SSH credentials or manually execute Linux administration commands.
2. System architecture
PingServer CLI
Windows · macOS · Linux

Next.js Dashboard
Web control panel


PingDart Control Plane
Authentication · Authorization · Relay · APIRust API
PostgreSQL
Redis


Authenticated encrypted connections
Web Server
Rust AgentConnected


Database Server
Rust AgentConnected


Mail Server
Rust AgentConnected



Authorized CLI devices may also connect directly to agents when network policy permits.
3. Core system components
Component	Responsibility
PingServer CLI	Cross-platform command-line interface
PingServer Agent	Server-side management and monitoring
PingServer Core	Shared business logic
PingServer API	Account and infrastructure management
PingServer Relay	Secure remote communication
PingServer Dashboard	Next.js graphical control panel
PingServer Worker	Background jobs and scheduling
PingServer SDK	Integration with third-party applications
4. Account authentication
Every user must sign in to their PingDart account before accessing registered infrastructure.
Requirements
- Email and password authentication
- Email verification
- Two-factor authentication
- Passkey support
- Forgot password
- Session management
- Device management
- Login history
- Organization and team accounts
- Role-based access control
- Remote session revocation
CLI example
pingserver login


Example output:
Email: admin@example.com
Password: ************
Authentication successful.

Device: Windows Desktop
Account: PingDart Workspace
Registered servers: 4


PingDart account passwords and individual VPS passwords must be treated as separate credentials.
5. Server connection and registration
First-time connection
The user provides:
- Server name
- IP address or hostname
- SSH port
- Username
- Password or SSH private key
pingserver server add --ip 203.0.113.10 --user root


The password must be entered through a secure prompt rather than included in the command.
Registration process
1. Authenticate the PingDart account and client device.
2. Establish an authorized SSH connection and verify the SSH host identity.
3. Detect operating system, architecture, resources and existing services.
4. Install the verified PingServer Rust Agent.
5. Generate unique server identity and cryptographic keys.
6. Register the agent with the PingDart Control Plane.
7. Verify connectivity, permissions and recovery access.
8. Discard temporary SSH passwords and complete registration.
Server identification
Server ID: PS-8F72C9A1
Server Name: production-server
Agent Version: 1.0.0
Connection: Encrypted
Registration: Successful


Changing the original SSH password must not interrupt the existing authorized agent connection.
6. Connection modes
Mode A: Direct connection
pingserver connect --ip 203.0.113.10


User device

Encrypted
Server agent



- Direct device-to-agent communication.
- No ongoing SSH password requirement.
- Requires a permitted, reachable network path.
- No publicly exposed SSH port is required after enrollment.
Mode B: Server ID connection
pingserver connect --id PS-8F72C9A1


Client

PingDart Relay

Agent



- Agent-initiated outbound connection.
- Server management without opening a public inbound management port.
- Authorized device and account verification.
- Automatic reconnection after temporary connectivity loss.
- Server ID alone must never grant access.
Mode C: Automatic connection
pingserver connect production-server --mode auto


1. Attempt an authorized direct connection.
2. If unavailable, use PingDart Relay.
3. Display the active connection method.
4. Reconnect automatically when appropriate.
7. Rust Agent requirements
The PingServer Agent must operate as a lightweight background service.
Core responsibilities
- Server registration
- Device authentication
- Secure job execution
- Resource monitoring
- Firewall management
- Application management
- Service management
- File management
- Database management
- Backup execution
- System information collection
- Log streaming
- Agent health monitoring
- Signed software updates
- Automatic reconnection
Reliability requirements
- Automatically start after reboot.
- Recover from unexpected agent crashes.
- Verify agent updates before installation.
- Support rollback after failed updates.
- Maintain compatibility with supported agent versions.
- Allow the server owner to disable or uninstall the agent and revoke access.
8. Multiple servers and multiple devices
A single PingDart account must support multiple registered servers and authorized devices.
PingDart Account

Authorized devices
Windows PC

MacBook

Linux laptop



Registered servers
Production

Development

Database

Mail





Device permissions
- Owner
- Administrator
- Developer
- Server operator
- Database administrator
- Security administrator
- Read-only user
- Custom role
Each device must have its own cryptographic identity and revocable access.
9. Server health monitoring
System monitoring
- CPU usage, temperature where supported
- RAM and swap usage
- Disk utilization
- Disk I/O
- Network traffic
- Server uptime
- Load average
- Running processes
- Operating system release
- Kernel version
- System services
- Open ports
- Package updates
- Agent connectivity
Example dashboard
Production server
Online

Illustrative monitoring dataCPU32%

Memory8.6 / 16 GB

Disk43 / 100 GB

Network21 Mbps


Sample CPU utilization over time15%30%45%60%08:0009:0010:0011:0012:0013:0014:00














CLI commands
pingserver server health
pingserver server info
pingserver monitor cpu
pingserver monitor memory
pingserver monitor disk
pingserver monitor network
pingserver process list
pingserver service status


10. Security management
Supported firewall systems
- iptables
- nftables
- firewalld
- UFW
- Supported cloud-provider firewall integrations
PingServer must detect existing firewall configurations before making changes.
Security features
- Port scanning and exposure inventory
- Firewall rule management
- IP allowlisting and blocklisting
- SSH hardening
- Fail2ban management
- ClamAV antivirus management
- Malware detection
- File integrity monitoring
- Login attempt monitoring
- Vulnerability reports
- Automatic security updates
- SELinux and AppArmor status
- Audit logs
- SSL certificate monitoring
Firewall management example
pingserver firewall status
pingserver firewall list
pingserver firewall plan
pingserver firewall apply --plan-id PLAN-001


Agent connectivity protection
Firewall changes must follow a controlled workflow:
1. Save the existing configuration.
2. Generate a proposed change plan.
3. Verify required network paths.
4. Confirm recovery access.
5. Apply approved changes temporarily where supported.
6. Verify agent connectivity and affected services.
7. Roll back automatically if verification fails.
8. Permanently commit successful changes.
Important: PingServer cannot guarantee connectivity when an administrator, hosting provider or external firewall deliberately blocks all applicable network paths. It must prevent accidental lockout without overriding the server owner's security controls.
11. Utility management
PingServer must provide a centralized installation and management system for server utilities.
Category	Utilities
Web servers	Nginx, Apache, Caddy
Security	Fail2ban, ClamAV, auditd
Runtime	Node.js, PHP, Python, Java, Rust, Go, .NET
Containers	Docker, Podman, Docker Compose
Processes	systemd, PM2, Supervisor
Database	MySQL, MariaDB, PostgreSQL, MongoDB, Redis
SSL	ACME-compatible certificate management
Development	Git, GCC, Make
Monitoring	Supported resource and service collectors
pingserver install nginx
pingserver install nodejs
pingserver install postgresql
pingserver install clamav
pingserver utility list
pingserver utility update


Package versions must be validated against the selected OS and supported repositories.
12. Website and application management
PingServer must support multiple types of websites and applications.
Application	Support
Static HTML/CSS/JS	Required
React and Vite	Required
Next.js	Required
Node.js APIs	Required
PHP	Required
WordPress	Required
Laravel	Required
Python Flask	Required
Python Django	Required
FastAPI	Required
Rust applications	Required
Go applications	Required
Java applications	Required
ASP.NET Core	Required
Docker applications	Required
Custom executables	Configurable adapter
Application features
- Website creation and deletion
- Domain and subdomain mapping
- Reverse proxy configuration
- Custom port mapping
- Automatic SSL certificates
- SSL renewal
- Environment variable management
- Application logs
- Automatic restart
- Maintenance pages
- Multiple application versions
- Deployment rollback
- Staging environments
- Custom startup commands
Hosting modes
Shared hosting
- Shared runtime resources
- Multiple websites
- Shared web server
- Lower resource overhead
- Separate application directories


Isolated hosting
- Separate Linux users
- Dedicated permissions
- CPU and memory limits
- Storage quotas
- Optional container isolation



CLI examples
pingserver website create example.com --type nextjs
pingserver website create blog.example.com --type wordpress
pingserver website create api.example.com --type rust
pingserver website list
pingserver website logs example.com
pingserver website restart example.com


13. Database management
Supported databases
- MySQL
- MariaDB
- PostgreSQL
- MongoDB
- Redis
- SQLite
Features
- Database engine installation
- Database creation
- User creation
- Database permissions
- Password rotation
- Backup and restore
- Database size monitoring
- Connection monitoring
- Performance reports
- Private remote database access
- Replication management, where supported
- Database upgrades
Connection options
- Local database
- Database on another registered server
- External managed database
Server-to-server migration
Source server

Secure migration
Target server


1. Compatibility and capacity checks
2. Consistent backup and secure transfer
3. Incremental synchronization where supported
4. Data validation and approved cutover
5. Post-migration verification and rollback window

pingserver database migrate \
  --source PS-SERVER-01 \
  --target PS-SERVER-02 \
  --database production_db


The target is minimum possible downtime, subject to database engine, replication capabilities, workload and migration strategy.
14. File management
- File browser
- File upload and download
- File editing
- Folder creation
- File permissions
- Ownership management
- Archive extraction
- File search
- Server-to-server transfer
- File checksums
- Secure file deletion workflows
- Restricted directory access
15. Backup and disaster recovery
Backup types
- Full server backups
- Website backups
- Database backups
- Configuration backups
- Incremental backups where supported
- Differential backups where supported
Storage options
- Local storage
- Remote backup server
- S3-compatible storage
- AWS S3
- Supported cloud storage providers
Scheduling
- Hourly
- Daily
- Weekly
- Monthly
- Custom schedules
Additional requirements
- Encryption
- Configurable retention
- Backup integrity verification
- Backup restoration testing
- Storage usage monitoring
- Failed backup notifications
- Cross-server restoration
pingserver backup create --type website
pingserver backup list
pingserver backup verify BACKUP-001
pingserver backup restore BACKUP-001


16. Load balancer management
Requirements
- Add multiple backend servers.
- Configure domains and port mappings.
- HTTP and HTTPS load balancing.
- TCP load balancing where applicable.
- Automated health checks.
- Automatic unhealthy-node removal.
- Session persistence.
- Active-passive failover.
- Active-active configurations.
- Custom maintenance pages.
- Automatic recovery.
Incoming traffic

PingServer Load Balancer

Web 01
Healthy


Web 02
Healthy


Web 03
Offline



Traffic is routed only to eligible, healthy nodes. Redundant load balancers are required to address load balancer failure.
17. CI/CD and application deployment
- GitHub integration
- GitLab integration
- Custom Git repository support
- Branch selection
- Access token and deploy-key management
- Webhook-triggered deployments
- Manual deployments
- Build configurations
- Automated testing checkpoints
- Deployment logs
- Release history
- Health checks
- Automatic rollback after failed releases
- Rolling and blue-green deployment where supported
pingserver deploy create \
  --repo https://github.com/example/my-app \
  --branch main \
  --domain example.com \
  --type nextjs


18. Service and process management
Supported operations
- Start
- Stop
- Restart
- Reload
- Enable
- Disable
- Inspect status
- Inspect logs
- Set resource limits
- Configure approved auto-restart policies
pingserver service list
pingserver service restart nginx
pingserver service status mysql
pingserver process list
pingserver logs nginx


19. DNS, SSL and mail management
DNS
- DNS zone management
- A and AAAA records
- CNAME records
- MX records
- TXT records
- SRV records
- DNS provider integrations
- DNS verification
SSL
- Automatic certificate issuance
- Renewal
- Certificate expiration alerts
- Wildcard SSL support through compatible DNS validation
- Custom certificate installation
Mail servers
- SMTP, IMAP and POP3 service management
- Mail domain configuration
- Email account management
- SPF, DKIM and DMARC verification
- Mail queue monitoring
- Spam filtering
- Antivirus integration
- PingDart MailForge integration
- Email delivery logs
Mail infrastructure management should be developed as a separate adapter to avoid affecting existing mail platforms.
20. Next.js frontend requirements
Frontend technology
Component	Technology
Framework	Next.js App Router
Language	TypeScript
UI library	React
Styling	Tailwind CSS
State management	Zustand
API data management	TanStack Query
Charts	Recharts
Terminal component	xterm.js
Tables	TanStack Table
Forms	React Hook Form + Zod
Live communication	WebSocket
Icons	Lucide
Dashboard design concept
PingServer
Infrastructure online

Overview

Servers

Monitoring

Websites

Databases

Security

Backups

Deployments

Devices

Settings


Infrastructure overview
Servers04


Websites12


Databases08


Alerts01



Server inventory
Production
Online

Database
Online

Development
Warning




Proposed UI layout with illustrative data.
Dashboard pages
Route	Page
/login	Account authentication
/dashboard	Infrastructure overview
/servers	Server inventory
/servers/[id]	Server details
/servers/[id]/terminal	Authorized server terminal
/monitoring	Resource monitoring
/websites	Website management
/databases	Database management
/migrations	Server and database migrations
/security	Firewall and security
/utilities	Utility installation
/files	File manager
/backups	Backup and recovery
/deployments	CI/CD management
/load-balancers	Load balancer management
/dns	DNS management
/mail	Mail infrastructure
/devices	Authorized devices
/users	Team and permissions
/activity	Audit and activity logs
/settings	Account and system settings
UI requirements
- Responsive desktop, tablet and mobile layouts
- Light and dark themes
- Real-time monitoring
- Multi-server selector
- Search and filters
- Operation progress tracking
- Error and success notifications
- Confirmation for destructive actions
- Firewall change preview
- Terminal interface
- Accessible components
- Role-based navigation
21. Rust backend technology stack
Requirement	Suggested technology
HTTP API	Axum
Async runtime	Tokio
CLI	Clap
Serialization	Serde
Secure transport	Rustls
SSH enrollment	Russh
System monitoring	Sysinfo and native Linux interfaces
Database connectivity	SQLx
Central database	PostgreSQL
Cache and job coordination	Redis
Logging	Tracing
API documentation	OpenAPI
Metrics	Prometheus-compatible exporters
Agent service	systemd
Application storage	S3-compatible object storage
22. Project folder structure
pingserver/
├── Cargo.toml
├── README.md
├── crates/
│   ├── pingserver-core/
│   ├── pingserver-cli/
│   ├── pingserver-agent/
│   ├── pingserver-api/
│   ├── pingserver-relay/
│   ├── pingserver-auth/
│   ├── pingserver-protocol/
│   ├── pingserver-worker/
│   ├── pingserver-monitor/
│   ├── pingserver-security/
│   ├── pingserver-firewall/
│   ├── pingserver-hosting/
│   ├── pingserver-database/
│   ├── pingserver-backup/
│   ├── pingserver-deployment/
│   ├── pingserver-loadbalancer/
│   ├── pingserver-mail/
│   └── pingserver-sdk/
├── adapters/
│   ├── operating-systems/
│   ├── firewalls/
│   ├── runtimes/
│   ├── databases/
│   ├── webservers/
│   └── cloud-providers/
├── apps/
│   └── dashboard/
│       ├── app/
│       ├── components/
│       ├── features/
│       ├── hooks/
│       ├── lib/
│       ├── services/
│       ├── stores/
│       └── types/
├── migrations/
├── scripts/
├── tests/
├── docs/
└── .github/workflows/


23. Database schema
Central database tables
Table	Purpose
users	Account information
organizations	Company workspaces
organization_members	Team membership
roles	User roles
permissions	Access permissions
devices	Authorized devices
sessions	Authentication sessions
servers	Registered servers
agents	Agent identities and versions
server_permissions	Server access control
server_connections	Connection state
server_metrics	Resource monitoring
websites	Website configurations
applications	Application deployments
domains	Domain mappings
ssl_certificates	SSL metadata
databases	Database instances
database_migrations	Migration jobs
firewall_rules	Firewall policies
security_events	Security incidents
backups	Backup history
deployments	Release history
load_balancers	Load balancer configurations
jobs	Background operations
job_logs	Execution logs
audit_logs	User and system activity
notifications	User notifications
Secrets must be stored separately using an encrypted secret-management architecture.
24. REST API specification
POST   /api/v1/auth/login
POST   /api/v1/auth/logout
POST   /api/v1/auth/refresh

GET    /api/v1/devices
POST   /api/v1/devices/authorize
DELETE /api/v1/devices/:id

GET    /api/v1/servers
POST   /api/v1/servers
GET    /api/v1/servers/:id
DELETE /api/v1/servers/:id

GET    /api/v1/servers/:id/health
GET    /api/v1/servers/:id/metrics

POST   /api/v1/agents/enroll
POST   /api/v1/agents/heartbeat

GET    /api/v1/websites
POST   /api/v1/websites

GET    /api/v1/databases
POST   /api/v1/databases
POST   /api/v1/databases/migrate

GET    /api/v1/firewall/rules
POST   /api/v1/firewall/plan
POST   /api/v1/firewall/apply

POST   /api/v1/backups
POST   /api/v1/backups/:id/restore

POST   /api/v1/deployments
GET    /api/v1/jobs/:id
GET    /api/v1/audit-logs

WSS    /api/v1/agent/connect
WSS    /api/v1/terminal/connect
WSS    /api/v1/monitoring/stream


All authenticated endpoints must enforce organization and resource-level permissions.
25. Background job execution
Every server-changing operation should be handled as a structured job.
1. Request received
2. Authentication and authorization
3. Validation and operation planning
4. Required user approval
5. Authorized agent execution
6. Result and health verification
7. Success, failure or rollback
8. Audit record and notification

Job statuses
- Pending
- Validating
- Awaiting approval
- Queued
- Running
- Completed
- Failed
- Cancelled
- Rolling back
- Rolled back
Jobs must support timeouts, idempotency, concurrency control and safe retries.
26. Notifications
Supported channels:
- Dashboard
- Email
- WhatsApp integration
- Telegram integration
- Webhook
- Mobile push notifications in a future client
Notification events
- Server offline
- High CPU utilization
- High memory utilization
- Disk space critical
- SSL expiration
- Malware detection
- Unauthorized login attempt
- Backup failure
- Deployment failure
- Database failure
- Agent connectivity loss
27. Non-functional requirements
Category	Proposed target
CLI compatibility	Windows, macOS and Linux
Agent architecture	Linux x86-64 and ARM64
Availability	99.9% control-plane target, subject to validation
Monitoring interval	Configurable
Encryption	In-transit and sensitive data at rest
Permissions	Organization and server-level RBAC
Scalability	Horizontally scalable control plane and relay
Auditability	Record privileged and destructive operations
Recovery	Verified backup and restore procedures
Updates	Signed, versioned releases
Accessibility	Responsive, accessible frontend
Performance and capacity targets must be confirmed through load testing rather than treated as guaranteed results.
28. Development roadmap
1

Phase 1Core platform

Rust workspace, CLI, account authentication, device registration, one-time SSH enrollment and agent installation.


2

Phase 2Connection and monitoring

Direct mode, relay mode, multiple servers, multiple devices, health checks and job execution.


3

Phase 3Server security

Firewall adapters, security checks, antivirus, utility management and safe rollback.


4

Phase 4Hosting and databases

Website creation, runtime adapters, SSL, hosting isolation, database management and migration.


5

Phase 5Infrastructure automation

Backups, deployment pipelines, load balancing, DNS and mail adapters.


6

Phase 6Next.js dashboard

Complete frontend, real-time monitoring, terminal UI, access management and API integration.


7

Phase 7Production release

Security audit, integration tests, performance tests, recovery tests, documentation and signed installers.



29. Testing and acceptance criteria
- CLI installs and operates on Windows, macOS and Linux.
- Users can authenticate with their PingDart accounts.
- One account can register multiple servers and devices.
- SSH passwords are not retained after successful enrollment.
- Registered agents reconnect after supported server reboots.
- Revoked devices cannot access the server.
- Direct and relay connections operate under permitted network conditions.
- Firewall changes are validated and recover safely from failed management connectivity checks.
- Application deployments support health checks and rollback.
- Backup integrity and restoration are tested.
- Database migrations include data validation.
- Tenant isolation prevents unauthorized cross-account access.
- Next.js frontend operates through the same authorized Rust backend APIs.
- Existing production services are not overwritten without explicit approval.
30. Final product vision
PingServer is a unified infrastructure operating platform that combines server administration, application hosting, database management, security, monitoring, CI/CD and disaster recovery through a single PingDart account.

The recommended approach is to build the Rust CLI, secure agent and control-plane infrastructure first, then connect the Next.js dashboard to the same APIs.

This PRD defines the proposed full product scope. The technology selections, development phases and performance targets are recommendations that can be finalized before implementation.