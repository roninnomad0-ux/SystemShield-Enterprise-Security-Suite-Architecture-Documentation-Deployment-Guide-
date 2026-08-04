# SystemShield-Enterprise-Security-Suite-Architecture-Documentation-Deployment-Guide-

OverviewSystemShield Enterprise is a multi-tier commercial security suite designed for continuous endpoint telemetry, file integrity monitoring (FIM), registry persistence auditing, network socket tracking, and automated AI-driven incident triage via Monday AI.



# ============================================================================
# SystemShield Enterprise Security Suite
# Architecture Documentation & Deployment Guide
# ============================================================================

## Overview
SystemShield Enterprise is a multi-tier commercial security suite designed for continuous endpoint telemetry, file integrity monitoring (FIM), registry persistence auditing, network socket tracking, and automated AI-driven incident triage via Monday AI.

# ============================================================================
# SystemShield Enterprise Security Suite
# Architecture Documentation & Deployment Guide
# ============================================================================


---

## Project Structure & Architecture

```text
SystemShield/
│
├── SystemShield.Core/               # Enterprise security core library
│   ├── DatabaseManager.cs           # SQLite database layer (Snowflake schema)
│   ├── EngineOrchestrator.cs        # Pipeline coordinator
│   ├── FileIntegrityEngine.cs       # FIM & cryptographic hashing
│   ├── RegistryMonitorEngine.cs     # Persistence key auditing
│   ├── NetworkMonitorEngine.cs      # Active socket telemetry
│   ├── MondayAIEngine.cs            # Monday AI incident triage client
│   └── Program.cs                   # CLI integration test harness
│
├── SystemShield.Daemon/             # Background Windows Service daemon
│   ├── Worker.cs                    # 15-minute scheduled audit loop
│   └── Program.cs                   # Service registration entry point
│
├── SystemShield.GUI/                # WPF Operator Dashboard
│   ├── MainWindow.xaml              # UI layout & styling
│   └── MainWindow.xaml.cs           # Telemetry data binding & actions
│
├── SystemShield.Installer/          # WiX Toolset MSI packaging
│   └── Build-SystemShield-MSI.ps1   # Automated MSI compiler
│
└── Build-All.ps1                    # Master PowerShell 7 build script

```
## Database Architecture (Snowflake Schema)
The telemetry layer utilizes a normalized Snowflake schema in SQLite (systemshield.db):
* **DimHosts**: Stores registered endpoint hostnames and domain metadata.
* **DimModules**: Categorizes security subsystems (FIM, Registry, Network, Orchestrator).
* **DimSeverities**: Standardized severity levels (1: Resolved, 2: Error, 3: Alert).
* **DimEventTypes**: Classified security event tags.
* **FactAuditLogs**: Centralized fact table maintaining high-performance foreign key relationships and timestamp indexing for rapid querying.
## Build and Deployment
### Prerequisites
* **PowerShell 7+**
* **.NET 8.0 SDK** (with Windows targeting packs)
* **WiX Toolset v3.11** (required for MSI installer generation)
### Execution
Run the master PowerShell 7 build script from the root directory with administrator privileges:
```powershell
pwsh -File .\Build-All.ps1

```
This script will:
1. Clean previous release artifacts.
2. Publish all solution projects (SystemShield.Core, SystemShield.Daemon, SystemShield.GUI) for win-x64.
3. Generate the default enterprise license key configuration (Configs\license.key).
4. Invoke the WiX Toolset compiler to produce a standalone enterprise installer (Dist\SystemShield-Enterprise-1.0.0.msi).
