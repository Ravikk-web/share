# 🚀 ARO Cluster Upgrade Automation (One-Touch Engine)

<div align="center">

[![Ansible 2.7.17](https://img.shields.io/badge/Ansible-2.7.17%20(Test)-blue.svg?logo=ansible)](https://docs.ansible.com/ansible/2.7/)
[![Ansible 2.14.18](https://img.shields.io/badge/Ansible-2.14.18%20(Prod)-red.svg?logo=ansible)](https://docs.ansible.com/ansible/2.14/)
[![OpenShift](https://img.shields.io/badge/OpenShift-4.x-EE0000.svg?logo=redhatopenshift)](https://docs.openshift.com/)
[![Azure ARO](https://img.shields.io/badge/Azure-ARO%20Cluster-0078D4.svg?logo=microsoftazure)](https://azure.microsoft.com/services/openshift/)
[![Design](https://img.shields.io/badge/Design-100%25%20Deterministic%20(No%20AI)-success.svg)](#-key-invariants)
[![Resilience](https://img.shields.io/badge/Auto--Remediation-8%20Blockers%20Handled-blueviolet.svg)](#-one-touch-auto-remediation-engine)
[![Platform](https://img.shields.io/badge/Platform-RHEL%208%20Jump%20Host-darkred.svg?logo=redhat)](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux)

<p>A <strong>production-grade, rule-based, one-touch Ansible automation suite</strong> for performing multi-version Y-stream (minor) upgrades on <strong>Azure Red Hat OpenShift (ARO)</strong> clusters as ordered sequential version hops, followed by <strong>automated OLM operator compatibility scanning, upgrades, and validation</strong> — with <strong>zero AI in the execution path</strong>.</p>

[Quick Start](#-quick-start--cli-operations-guide) • [Architecture](#-architecture--process-flow) • [Auto-Remediation](#-one-touch-auto-remediation-engine) • [Validation Gates](#-validation-gate-matrix) • [Configuration](#-declarative-configuration-playbooksvars) • [Documentation](Documentation.md)

</div>

---

## 📌 Project Status: Rebuild Phase 0 (Clean Specs Established)

> [!NOTE]
> The automation architecture and specifications have been overhauled to support **one-touch execution**. The v1 prototype (Units 01–21) validated all underlying mechanics and cataloged 14 critical lessons learned. The project is currently staged for a clean rebuild using 18 consolidated, authoritative feature specs.

| Milestone | Status | Deliverables |
|---|---|---|
| **Architecture & Standards** | ✅ **COMPLETE** | Seven-process surface (`00`–`06`), 24 roles, auto-remediation standards, Jinja2/shell anti-pattern catalog |
| **Context Specifications** | ✅ **COMPLETE** | All 6 context files rewritten: `code-standards`, `architecture`, `project-overview`, `ui-context`, `ai-workflow-rules`, `progress-tracker` |
| **Feature Specifications** | ✅ **COMPLETE** | 18 consolidated feature specs (`01`–`14`, `08a`, and cross-cutting `15`–`17`) in `context/feature-spec/` |
| **Rebuild Execution** | ⏳ **NEXT UP** | Rebuilding Unit 01 (Project Scaffold & Variable Inputs) through Unit 14 (Master Wiring) |
| **Live v1 Enhancement — Force Drain Trigger** | ✅ **COMPLETE** | Added `force_drain_stalled_node` (`false` default), `node_drain_stall_minutes` (`30`), and `force_drain_timeout_minutes` (`10`) in `playbooks/vars/upgrade.yml` + `roles/monitor` for stuck `SchedulingDisabled` + `Ready=True` nodes |

---

## 📖 Overview

Upgrading Azure Red Hat OpenShift (ARO) clusters across minor versions (e.g., `4.18.09 → 4.19.15 → 4.20.08`) requires strict operational discipline: minor versions cannot be skipped, control plane components and MachineConfigPools must settle between hops, and pre-flight capacity checks are critical to prevent cluster-wide outages.

Traditional automation fails when encountering known blockers (such as the mandatory cgroup v1→v2 migration in OpenShift 4.19+, pending administrator acknowledgements, or paused MachineConfigPools), requiring engineers to abort and manually intervene.

This automation suite provides a **true one-touch operational engine**:
1. **Pre-flight Environment Validation**: Validates `oc`, `jq`, `ansible`, `bash`, and all 6 vars files before execution.
2. **Interactive CLI Navigation**: Box-drawn cluster, upgrade path, and run mode menus with visual journey diagrams.
3. **Automated Blocker Remediation**: Safely auto-patches cgroup v2, applies dynamic admin-acks, and unpauses MCPs during prevalidation.
4. **Resilient Minor-Version Hops**: Validates update edges live, applies dynamic channel switches, and triggers native `oc adm upgrade`.
5. **Live Monitoring & Settle-Gates**: 2-minute polling loops with 20-minute HTML progress emails, 90-minute timeout protection, and opt-in forceful `oc adm drain` if a node stalls in draining for 30 minutes (`force_drain_stalled_node`).
6. **Postvalidation & Baseline Diff**: 10-check verification with structural diffing against Phase 01 JSON snapshots.
7. **Phase 06 Operator Upgrades**: OLM compatibility scanning, sequential InstallPlan approval, and CSV rollout validation.
8. **Comprehensive Audit Delivery**: 4 attached reports delivered via direct SMTP, plus dual `.txt` and `.csv` run logs.

---

## 🏗️ Architecture & Process Flow

The system is driven by exactly **seven main process files** (`00_Run.sh` + `01` to `06` playbooks) backed by 24 single-concern roles:

```mermaid
graph TD
    CLI["00_Run.sh<br/>(Pre-flight, Menus, Risk Assessment, Run Lock)"] --> Master["main.yml<br/>(Master Orchestrator)"]
    
    subgraph Phase01 ["Phase 01: Policy & Snapshot"]
        Master --> P1["01_Policy_Check.yaml<br/>• Single oc login session<br/>• Capture Baseline JSON Snapshot<br/>• Validate Upgrade Path Edges"]
    end

    subgraph Phase02 ["Phase 02: 14-Check Prevalidation & Auto-Remediation"]
        P1 --> P2["02_Pre_upgrade_check.yaml<br/>• 14-Check Health Contract (8 HARD / 6 WARN)<br/>• Auto-Remediation Engine (roles/remediate)<br/>• Generate Prevalidation HTML Report"]
    end

    subgraph Phase0304 ["Phases 03 & 04: Per-Hop Upgrade & Live Monitoring Loop"]
        P2 --> P3["03_Initiate_upgrade.yaml<br/>(tasks/hop.yml loop)"]
        P3 --> P3_Trigger["Upgrade Hop Trigger<br/>• Dynamic Channel & Admin-Acks<br/>• oc adm upgrade --to=&lt;ver&gt;"]
        P3_Trigger --> P4["04_Live_monitoring_upgrade.yaml<br/>• 2-Min Polling Loop<br/>• 20-Min HTML Heartbeat Email<br/>• 90-Min Timeout Stall Guard"]
        P4 --> Settle{"Settle-Gate:<br/>CV @ Target &<br/>MCP Updated?"}
        Settle -- "Pass / More Hops" --> P3
    end

    subgraph Phase05 ["Phase 05: Post-Upgrade Verification"]
        Settle -- "Pass / All Hops Complete" --> P5["05_post_Upgrade_Checks.yaml<br/>• 10-Check Verification Suite<br/>• Baseline Snapshot JSON Diff<br/>• Generate Postvalidation HTML Report<br/>• Preserves Session for Phase 06"]
    end

    subgraph Phase06 ["Phase 06: Operator Upgrade & Workflow Closeout"]
        P5 --> P6["06_Operator_Upgrade.yaml<br/>• OLM Compatibility Scan (operator_compat)<br/>• Sequential InstallPlan Approval (operator_upgrade)<br/>• Health Verification & Report (operator_validate)<br/>• Upgrade-Complete Email (4 Attachments)<br/>• Terminal Session Logout"]
    end

    P6 --> Summary["Post-Run Summary<br/>• 00_Run.sh terminal output<br/>• PID Lock File Cleanup<br/>• Deterministic Exit Code"]

    classDef phase fill:#0d1117,stroke:#30363d,stroke-width:2px,color:#c9d1d9;
    classDef gate fill:#161b22,stroke:#f85149,stroke-width:2px,color:#ff7b72;
    class P1,P2,P3,P4,P5,P6 phase;
    class Settle gate;
```

### 📋 The Seven Core Process Files

| File | Phase / Role | Responsibility | Chain Mechanism |
|---|---|---|---|
| `00_Run.sh` | Entrypoint | Pre-flight validation, cluster/path menus, run lock, confirmation, post-run summary | Bash + `scripts/cli_helpers.sh` |
| `main.yml` | Master Orchestrator | Chains phases 01 → 06; handles dry-run intercept and `skip_to_phase` routing | Hybrid (`import_playbook` + loop play) |
| `01_Policy_Check.yaml` | Phase 01 | Authenticates session, captures Phase 01 baseline snapshot, verifies edge eligibility | `import_playbook` |
| `02_Pre_upgrade_check.yaml` | Phase 02 | 14-check prevalidation suite, auto-remediation pass (`remediate`), HTML report | `import_playbook` |
| `03_Initiate_upgrade.yaml` | Phase 03 | Iterates sequentially over `upgrade_path` via `tasks/hop.yml` | `include_tasks` + `loop:` |
| `04_Live_monitoring_upgrade.yaml` | Phase 04 | Bounded polling loop (2 min), 20-min heartbeat emails, 90-min timeout guard, settle gate | `include_tasks` (per hop) |
| `05_post_Upgrade_Checks.yaml` | Phase 05 | 10-check postvalidation suite, baseline diff against snapshot; preserves session | `import_playbook` |
| `06_Operator_Upgrade.yaml` | Phase 06 | Operator compatibility scan, InstallPlan approval, CSV settle, completion email, terminal logout | `import_playbook` |

---

## ⚙️ One-Touch Auto-Remediation Engine

The `remediate` role centralizes rule-based recovery for 8 known upgrade blockers:

| # | Blocker | Handling Tier | Default | Automated Action |
|---|---|---|---|---|
| 1 | **CGroup v1 → v2 Migration** | Tier 1: Auto-Fix | **ON** | If target >= 4.19 and cluster uses v1, patches `nodes.config/cluster` to `spec.cgroupMode: "v2"`. |
| 2 | **Dynamic Admin Acknowledgements** | Tier 1: Auto-Fix | **ON** | Dynamically extracts required acknowledgement keys from `ClusterVersion` conditions and patches `openshift-config/admin-acks`. |
| 3 | **Paused MachineConfigPools** | Tier 1: Auto-Fix | **ON** | Automatically unpauses pools specified in `mcp_auto_unpause_list` (`worker`, `master`). |
| 4 | **Transient `oc` Command Failures** | Tier 1: Auto-Retry | **ON** | All `oc` queries use `retries: 3 / delay: 10 / until: rc == 0` to withstand API blips. |
| 5 | **Degraded ClusterOperators** | Tier 2: Guided | OFF | Optionally restarts degraded operator pods and waits 3 minutes before re-evaluating. |
| 6 | **Stalled Node MCP Progress** | Tier 2: Guided | OFF | Triggers MCD force re-apply (`touch /run/machine-config-daemon-force`) on stuck nodes. |
| 7 | **Operator Rollout Stalls** | Tier 2: Guided | **ON (1 retry)** | Deletes failed CSV pod once to let OLM subscription reconciliation re-attempt deployment. |
| 8 | **Gateway API CRD Conflicts** | Tier 3: Hard-Stop | N/A | Manual evaluation required; halts immediately with diagnostic guidance. |

---

## 🔍 Validation Gate Matrix

### Phase 02: Pre-Upgrade Validation (14 Checks)

| # | Check Name | Gate Type | Rule / Verification Rationale |
|---|---|---|---|
| `01` | **ClusterOperators Health** | **HARD** | Asserts all operators report `Available=True` and `Degraded=False`. |
| `02` | **Node Health & Readiness** | **HARD** | Asserts all nodes are `Ready=True`; no Memory/Disk/PID pressures. |
| `03` | **MachineConfigPool Health** | **HARD** | Asserts pools are `Updated=True`, `Degraded=False`, and `paused=false` *(Auto-Fixable)*. |
| `04` | **API Server Context** | **HARD** | Asserts active server URL matches `desired_cluster_api_regex`. |
| `05` | **API Server Readiness** | **HARD** | Confirms `/readyz` endpoint returns `ok`. |
| `06` | **etcd Member Health** | **HARD** | Asserts all etcd members healthy and raft leader established. |
| `07` | **Admin Acknowledgements** | **HARD** | Checks for pending `AdminAckRequired` blocking upgrade *(Auto-Fixable)*. |
| `08` | **Node Capacity Headroom** | **HARD** | CPU & Memory requests must be < `max_cpu_percent` (90%). |
| `09` | **Pending Node CSRs** | **WARN** | Scans for unapproved Certificate Signing Requests. |
| `10` | **PersistentVolume Health** | **WARN** | All PVs must be in `Bound` or `Available` phase. |
| `11` | **PersistentVolumeClaim Health** | **WARN** | All PVCs must be in `Bound` phase. |
| `12` | **Pod Disruption Budget Risk** | **WARN** | Audits 0-disruption PDBs that could block worker node drains. |
| `13` | **Critical Namespace Pods** | **WARN** | Scans `openshift-*` for non-Running or CrashLooping pods. |
| `14` | **CGroup Mode Compatibility** | **HARD** | Asserts `cgroupMode == "v2"` for upgrades targeting `>= 4.19` *(Auto-Fixable)*. |

### Phase 05: Post-Upgrade Verification (10 Checks)

| # | Check Name | Gate Type | Rule / Verification Rationale |
|---|---|---|---|
| `01` | **Final Target Version** | **HARD** | Asserts `clusterversion` matches final target and `Progressing=False`. |
| `02` | **ClusterOperators Health** | **HARD** | Asserts all operators are `Available=True` and `Progressing=False`. |
| `03` | **MachineConfigPool Health** | **HARD** | Asserts all pools report `Updated=True` and `Degraded=False`. |
| `04` | **Node Health & Kubelet Version** | **HARD** | Asserts all nodes are `Ready` and kubelet versions match target minor version. |
| `05` | **Node Pressures** | **HARD** | Zero `DiskPressure`, `MemoryPressure`, or `PIDPressure`. |
| `06` | **etcd Member Health** | **HARD** | Asserts etcd member quorum healthy and control plane normal. |
| `07` | **PersistentVolume Status** | **WARN** | Confirms volumes remain in `Bound` / `Available` state. |
| `08` | **Core Namespace Pods** | **WARN** | Control plane and ingress pods running without crash loops. |
| `09` | **Firing Critical Alerts** | **WARN** | Queries Prometheus alerts API; reports active critical alerts. |
| `10` | **Baseline Diff Audit** | **WARN** | Diffs live state against Phase 01 snapshot (nodes, operators, routes). |

---

## 🚀 Quick Start & CLI Operations Guide

Navigate to the `playbooks/` directory on your jump host:

```bash
cd playbooks/
```

### Common Execution Modes

```bash
# 1. Interactive Execution (menus for cluster, upgrade path, and mode)
./00_Run.sh

# 2. Non-Interactive Run with Configured Defaults
./00_Run.sh --no-menu --yes

# 3. Dry-Run Validation Mode (executes Phase 01 & 02 with auto-remediation, no upgrade)
./00_Run.sh --dry-run --yes

# 4. CLI Overrides for Specific Cluster and Version Path
./00_Run.sh --cluster aro-prod-01 --path "4.15.35,4.16.18" --yes

# 5. Targeted Re-Run (e.g. re-running operator upgrade only)
./00_Run.sh --cluster aro-prod-01 --skip-to-phase 06 --yes
```

### CLI Flag Reference

| Flag | Description |
|---|---|
| `--cluster <name>` | Target cluster name (sourced from `vars/secrets.yml`). |
| `--path <v1,v2>` | Comma-separated list of target version hops (bypasses menu). |
| `--dry-run` | Runs Phases 01 & 02 only; safely logs out without triggering upgrades. |
| `--yes`, `-y` | Skips interactive confirmation prompts. |
| `--no-menu` | Uses configured default path from `vars/upgrade.yml`, skipping menus. |
| `--skip-to-phase <NN>` | Jumps directly to a specific phase (`01` through `06`). |
| `--resume` | Detects last completed hop from logs and resumes from failure point. |
| `--verbose`, `-v` | Passes verbosity flags through to `ansible-playbook`. |
| `--quiet` | Minimizes terminal output, displaying phase progress only. |
| `--help`, `-h` | Displays usage instructions and exit code reference. |

---

## 🔒 Key Invariants

1. **Deterministic Execution (Zero AI)**: Every decision, gate evaluation, and auto-fix is a hardcoded rule (`when:`/`fail:`/`oc patch`). No probabilistic models or agentic branches exist in the execution path.
2. **Single Authenticated Session**: Authenticates once at Phase 01; session preserved through Phase 05 into Phase 06; clean terminal logout upon workflow completion.
3. **Guaranteed Teardown on Failure**: Every phase is wrapped in `block/rescue/always`. On any failure, the `always:` block guarantees `logout` and token revocation.
4. **Single Persistence Contract**: The Phase 01 baseline JSON snapshot is the **only** persisted cluster state artifact. All other state is queried live via `oc`.
5. **Sequential Minor Hops**: Multi-version jumps execute one minor version at a time (`4.18 → 4.19 → 4.20`), verifying live update edges before each trigger.
6. **Zero Credentials on Disk**: Secrets exist strictly as variable references in memory and are protected with `no_log: true`.
7. **Concurrency Safety**: PID-based lock file (`/tmp/aro-upgrade-<cluster>.lock`) blocks concurrent executions against the same cluster.
8. **Dual Runtime Compatibility**: Executes unchanged on Ansible 2.7.17 and 2.14.18.

---

## 📚 Technical Documentation

For complete architectural specifications, internal role catalogs, Jinja2 design tokens, troubleshooting runbooks, and cumulative changelogs, refer to:

👉 **[Complete Technical Documentation (Documentation.md)](Documentation.md)**
