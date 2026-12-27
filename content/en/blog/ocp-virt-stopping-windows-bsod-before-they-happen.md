# Stopping Windows Blue Screens Before They Happen on OpenShift Virtualization

*A practitioner’s guide to `ocp-virt-bsod-detection`: catching driver mismatches, migration traps, CPU incompatibilities, and storage stalls before your Windows VMs hit a Blue Screen of Death.*

---

If you run infrastructure on **Red Hat OpenShift Virtualization** (powered by KubeVirt and KVM), migrating and operating Linux virtual machines usually feels right at home. Windows workloads, however, play by a very different set of rules.

A Windows VM that ran happily for five years on VMware vSphere can migrate over to OpenShift Virtualization, power on, and immediately halt with `INACCESSIBLE_BOOT_DEVICE (0x7B)`. Another Windows Server might boot fine on Tuesday, live-migrate across worker nodes during a routine OpenShift upgrade on Thursday, and suddenly crash with `CLOCK_WATCHDOG_TIMEOUT (0x101)` or `PFN_LIST_CORRUPT (0x4E)`.

The frustrating part? **Almost none of these crashes are random.** They are caused by well-understood interactions between Windows kernel internals, VirtIO drivers, KVM/Hyper-V enlightenments, host CPU microcode, and storage latency—documented across dozens of Red Hat Knowledgebase (KCS) articles. The real challenge is that spotting those conditions manually across dozens or hundreds of VMs, templates, migration plans, and storage classes is nearly impossible until a screen turns blue.

That is the exact gap **[`ocp-virt-bsod-detection`](https://github.com/JaredBurck/ocp-virt-bsod-detection)** was built to close.

> [!NOTE]
> `ocp-virt-bsod-detection` is open-source diagnostic tooling (Apache 2.0) created by engineers in Red Hat’s SBR-Virt (Virtualization Support) organization. While it is provided *as-is* and is not an official Red Hat-supported product, its checks directly codify over 30 real-world Red Hat Knowledgebase solutions.

---

## What Is `ocp-virt-bsod-detection`? (Overview)

At its core, `ocp-virt-bsod-detection` is a **preventive diagnostic, migration-gating, and continuous observability toolkit** for Windows VMs on OpenShift Virtualization (tested across OCP 4.18 through 5.0, with compatibility hooks back to 4.12).

Rather than forcing you to deploy a heavy operator just to get started, the repository is structured as a **progressive toolkit** where every component shares the same rule thresholds and risk-scoring model (`shared/`):

1. **Read-Only CLI Audit & Pre-Migration Gates (`scripts/`):** A Bash + `jq` audit engine (`cnv-win-bsod-audit.sh`) that runs **26 targeted checks ("gates")** against your cluster and Windows VMs without changing a single byte on your cluster. Companion scripts evaluate entire **Migration Toolkit for Virtualization (MTV / Forklift)** plans (`cnv-mtv-plan-gate.sh`)—even *before* the source VMs leave VMware.
2. **Zero-Touch Guest Evidence Collection (`scripts/`):** Using the QEMU Guest Agent (QGA)—no RDP, WinRM, or SSH required—`cnv-qga-fleet-collect.sh` securely runs a PowerShell collector (`collect-windows-guest-info.ps1`) inside Windows to inspect installed `virtio-win` driver versions, lingering VMware drivers, registry `IoTimeoutValue` settings, and crash-dump configurations. It can even generate `.reg` files or **Ansible playbooks** to remediate guest misconfigurations safely.
3. **CI/CD & MTV Migration Hooks (`tekton/`):** Ready-to-build container images (`Dockerfile.gate`) and manifests to run the BSOD audit automatically as a **Tekton Pipeline Task** or directly inside MTV as a **`PreHook` / `PostHook`** that halts risky VMs before cutover.
4. **Continuous Prometheus Alerting & Exporters (`alerts/`, `windows-exporter/`, `exporter/`):**
   - **35 Prometheus rules** (14 hypervisor alerts, 10 in-guest alerts, and 11 recording rules) mapped directly to Windows BSOD stop codes.
   - An automated **`windows_exporter` + custom BSOD textfile collector** installer for deep in-guest telemetry.
   - A lightweight, read-only **`bsod-fleet-exporter` Deployment** that continuously loops the 26-gate audit in-cluster and exposes per-VM risk tiers and *monitoring blind spots* ("evidence completeness") as Prometheus metrics.
5. **Single- & Multi-Cluster Dashboards & Governance (`dashboards/`, `coo/`, `acm/`):** Out-of-the-box dashboards for **Grafana**, the native **OpenShift Web Console**, and **Perses / Cluster Observability Operator (COO)** (complete with Korrel8r signal-correlation graphs), plus a **Red Hat Advanced Cluster Management (RHACM)** policy to roll out BSOD alerting across an entire fleet of OpenShift clusters.

```mermaid
flowchart LR
    A["1. Pre-Migration (MTV Plan Gate & Hooks)"] --> B["2. On-Demand Audit (26 Cluster + Guest Gates)"]
    B --> C["3. Live Observability (Prometheus + Exporters)"]
    C --> D["4. Fleet Governance (Grafana / Perses / RHACM)"]
```

---

## Why Would You Use It? (The Problem Statement)

If you already have standard Kubernetes monitoring (`kube-state-metrics`, node-exporter, and default KubeVirt alerts), you might wonder: *Why do I need dedicated BSOD detection tooling?*

Standard Kubernetes monitoring tells you whether a `virt-launcher` pod is running or using CPU. It does **not** know how Windows reacts to virtual hardware underneath it. Consider six classic failure modes this repository catches automatically:

### 1. The Boot-Disk & Machine-Type Catch-22 (`0x7B INACCESSIBLE_BOOT_DEVICE`)
Windows only loads boot-start storage drivers for controller hardware it has *already seen* prior to shutdown. If someone flips a VM's boot disk bus from SATA/SCSI to `virtio`—or switches legacy `i440fx` hardware to `q35`—without properly staging the `viostor`/`vioscsi` driver first, Windows immediately blue-screens at boot (**Gates 1, 2, 21, 23**). Even subtler: starting in OCP 4.20, CPU hotplug is enabled by default and reserves **4× your configured sockets**. A 64-vCPU Windows VMware VM imported onto OpenShift suddenly reserves 256 potential vCPUs—crossing the 255-vCPU boundary where Windows Server fails to enumerate its boot disk (**Gate 14**).

### 2. Ghosts of VMware Past (`0x20001 HYPERVISOR_ERROR` & `0xD1`)
When VMs migrate from vSphere, leftover active drivers like VMware's `VMMemCtl` balloon driver—especially when combined with WSL2, Hyper-V, or Windows Virtualization-Based Security (VBS)—trigger immediate hypervisor faults on KVM (**Gates 7, 16**). And because the Kubernetes API cannot see inside the Windows registry, cluster-only checks are completely blind to this without guest collection.

### 3. The 60-Second Storage Cliff (`0x1A`, `0x7A`, `0xEF`)
By default, Windows gives a storage driver `60 seconds` (`IoTimeoutValue`) to complete an I/O request before declaring the boot/pagefile volume dead and crashing with `MEMORY_MANAGEMENT` or `CRITICAL_PROCESS_DIED`. Meanwhile, older `virtio-win` drivers (prior to `1.9.53`) suffer from a multiqueue bug on *fast* storage with multi-vCPU VMs (**Gate 10**), while emulated SATA data disks or stalled storage fabrics push latency toward that 60-second cliff (**Gates 11, 25, 26**).

### 4. AMD EPYC & Heterogeneous CPU Surprises (`0x4E`, `0x5D`, `0x101`)
Live-migrating a running Windows VM between nodes with mismatched Time Stamp Counter (TSC) frequencies or differing CPU feature sets can freeze the Windows kernel clock (**Gates 4, 12**). On AMD EPYC nodes specifically, three distinct issues can crash Windows: outdated Family 1Ah (Turin/9005) BIOS microcode (`0x4E`, **Gate 8**), older host Linux kernels interacting with Hyper-V `tlbflush` (**Gate 24**), and June 2025 Windows 11 / Server 2025 patches tripping over `arch-capabilities` (`0x5D`, **Gate 9**).

### 5. Losing the Crash Dump When You Need It Most
Adding a `pvpanic` device sounds great for crash alerting—except on KubeVirt versions prior to `1.9.1` (OCP Virt `< 5.0.2`), triggering that panic device terminates the QEMU process within one second, **destroying the VM before Windows can finish writing `MEMORY.DMP` to disk** (**Gate 27**).

### 6. Distinguishing "Safe" from "We Can't See Inside"
Most diagnostic tools conflate *"no problems found"* with *"we didn't have permission or guest access to check."* `ocp-virt-bsod-detection` separates **Risk Tier** (`PASS`, `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`) from **Evidence Completeness (%)**, so you always know both how risky a VM looks *and* how much of the picture is still hidden.

---

## How to Use What’s in This Repository

You can adopt the framework in four practical stages—stopping at whatever level matches your operational needs.

### Prerequisites
To run the CLI audits from your workstation, all you need is:
- `oc` (authenticated to your OpenShift cluster)
- `jq`
- `python3` (only needed if you run pre-migration MTV source checks or storage latency calibration)

Clone the repository and step into it:

```bash
git clone https://github.com/JaredBurck/ocp-virt-bsod-detection.git
cd ocp-virt-bsod-detection
```

---

### Stage 1: Run a Zero-Install Audit on Existing VMs (5 Minutes)

Start by auditing all Windows VMs in a namespace (or across `-A` / `--all-namespaces`). **This is 100% read-only and mutates nothing on your VMs.**

```bash
# Audit all Windows VMs in a namespace
./scripts/cnv-win-bsod-audit.sh my-windows-vms

# Audit a single VM with detailed explanations and copy-pasteable fix commands
./scripts/cnv-win-bsod-audit.sh --verbose my-windows-vms win-sql-prod-01
```

Notice some `[UNKN]` results for Gate 15 (Driver version) or Gate 16 (VMware leftovers)? That’s expected on a cluster-only pass because the Kubernetes API cannot read inside Windows. If your VMs have the **QEMU Guest Agent** running, collect in-guest evidence without opening a single RDP session, then re-run the audit:

```bash
# Securely collect driver, registry, and crash-dump metadata via QEMU Guest Agent
./scripts/cnv-qga-fleet-collect.sh --namespace my-windows-vms --all-windows

# Re-run the audit — it automatically picks up ./bsod-qga-collect
./scripts/cnv-win-bsod-audit.sh my-windows-vms
```

> [!TIP]
> **Need to fix guest settings through Change Control?** Instead of modifying VMs directly with `--remediate --confirm-remediate`, pass `--remediate --export both` to `cnv-qga-fleet-collect.sh`. It changes nothing inside Windows and outputs ready-to-review `.reg` files and **Ansible playbooks** (`remediation-playbook.yml`) for raising `IoTimeoutValue` to 300s, enabling automatic crash dumps, and configuring the QGA service.

**Understanding Audit Output & Exit Codes:**
- `[FAIL]`: Confirmed crash risk or migration blocker (sets exit code `1`).
- `[WARN]`: Risk that requires review (exits `0` by default; use `--strict` to promote critical migration warnings like Gate 6, 7, 9, 10, and 14 to `[FAIL]`).
- `[UNKN]`: Check could not be evaluated (e.g., missing RBAC or missing guest files; enforce with `--fail-on-unknown` or `--require-guest-evidence`).

> [!WARNING]
> **Exit code `0` does not automatically mean a migration is safe.** It only means no check returned `[FAIL]`. Always inspect `[WARN]` and `[UNKN]` lines (or pass `--strict --fail-on-unknown` in unattended scripts).

---

### Stage 2: Gate Your VMware / MTV Migrations Before Cutover

If you are migrating Windows fleets using the **Migration Toolkit for Virtualization (MTV)**, you don't have to wait until VMs land on OpenShift to check them:

```bash
# Check every VM in an MTV Plan (evaluates unmigrated VMs directly from MTV's provider inventory!)
./scripts/cnv-mtv-plan-gate.sh wave-1-plan openshift-mtv --strict

# Or generate a CSV readiness scorecard across ALL migration plans
./scripts/cnv-mtv-fleet-readiness.sh openshift-mtv --csv wave-readiness.csv
```

Want to automate the gate so risky VMs stop automatically before migration starts?
1. Build and push the lightweight gate image to your registry:
   ```bash
   podman build -t registry.example.com/ops/tekton-bsod-gate:v0.37.0 -f Dockerfile.gate .
   ```
2. Apply the read-only RBAC (`oc apply -f tekton/rbac.yaml`), update the image reference in `tekton/`, and attach either:
   - **MTV PreHooks/PostHooks (`tekton/bsod-mtv-hook.yaml`)** directly onto VMs in your MTV `Plan` YAML, or
   - **Tekton Tasks (`tekton/bsod-gate-task.yaml`)** in your GitOps migration pipeline, gating downstream tasks on `$(tasks.bsod-gate.results.verdict)`.

---

### Stage 3: Turn On Continuous Prometheus Alerts & Dashboards

Point-in-time audits catch configuration mistakes; **Prometheus rules catch runtime degradation** like storage latency spikes, host CPU contention, unexpected guest reboots, and driver drift.

#### 1. Deploy Recording Rules & Hypervisor Alerts
Apply the recording rules *first* (the storage latency alerts depend on them):

```bash
oc apply -f alerts/bsod-risk-recording-rules.yaml
oc apply -f alerts/bsod-risk-prometheusrules.yaml
```

Before relying on the default storage latency thresholds (`0.5s` warning / `1.0s` critical over 1 hour), calibrate them against 7 days of your own cluster's real I/O history:

```bash
./scripts/cnv-storage-latency-calibrate.sh --window 7d --json calibration.json
```

#### 2. (Optional) Add In-Guest Metrics & Continuous Audit Exporting
- **Inside Windows (`windows-exporter/`):** Roll out `windows_exporter` + the BSOD scheduled textfile collector across running Windows VMs via QGA using `scripts/cnv-windows-exporter-fleet-install.sh`, create per-VM `Service`s + `servicemonitor-windows-vms.yaml` + `networkpolicy-windows-exporter.yaml`, and enable the 10 guest alerts:
  ```bash
  oc apply -f alerts/bsod-risk-guest-alerts.yaml
  ```
- **Cluster-wide Audit Metrics (`exporter/`):** Deploy the read-only `bsod-fleet-exporter` so Prometheus continuously tracks per-VM gate risk tiers and alerts you (`BSODRisk_FleetEvidenceIncomplete`) if monitoring coverage drops below 80%:
  ```bash
  oc apply -f tekton/rbac.yaml \
           -f exporter/service-account.yaml \
           -f exporter/deployment.yaml \
           -f exporter/service.yaml \
           -f exporter/servicemonitor.yaml \
           -f exporter/networkpolicy.yaml
  ```
  *(Never skip `exporter/networkpolicy.yaml`—it restricts the unauthenticated `/metrics` inventory endpoint strictly to Prometheus.)*

#### 3. Pick Your Dashboard UI
You don't have to install Grafana if you don't want to. The repository supports three single-cluster options generated from the same canonical dashboard definition:
- **Zero-Operator OpenShift Console Dashboard:**
  ```bash
  oc apply -f dashboards/bsod-risk-dashboard-configmap.yaml
  ```
  Open **Observe → Dashboards** in the OpenShift Web Console.
- **Grafana Operator v5:** Follow `dashboards/README.md` using `dashboards/grafana-5.24.0.yaml` and `bsod-risk-grafanadashboard-cr.yaml` for full color-mapped remediation tables with OpenShift OAuth login.
- **Cluster Observability Operator (COO 1.5+ / Perses):** Apply `coo/uiplugin-monitoring-perses-only.yaml`, `coo/perses-thanos-global-datasource.yaml`, and `coo/perses-bsod-risk-overview.yaml`—and on OCP 4.19+, add `coo/uiplugin-troubleshooting-panel.yaml` to get interactive **Korrel8r** topology graphs linking firing `BSODRisk_*` alerts directly to pods, VMIs, nodes, and logs.

---

### Stage 4: Multi-Cluster Fleet Governance (RHACM)

Managing ten or fifty OpenShift Virtualization clusters? Apply the governance policy on your **Red Hat Advanced Cluster Management (RHACM)** hub:

```bash
oc create namespace open-cluster-management-policies 2>/dev/null || true
oc apply -f acm/placement-rule.yaml
oc label managedcluster <your-cnv-cluster> cnv=true
oc apply -f acm/bsod-risk-policy.yaml
```

By design, `bsod-risk-policy.yaml` ships with `remediationAction: inform` so you can inspect compliance blast radius first, soak `enforce` on a single canary cluster, and then enforce consistent BSOD alerting and console dashboards across every CNV cluster—while aggregating fleet-wide risk scores onto the hub's Thanos/Grafana or COO Incident Detection view (`acm/observability-metrics-custom-allowlist.yaml` + `dashboards/bsod-risk-fleet-dashboard-configmap.yaml`).

---

### Bonus: Triage Mode When a Crash Already Happened

If you are reading this because a Windows VM *just* blue-screened and you have the Windows stop code on screen (or in `GuestPanicked` events), use `--stop-code` to run only the gates capable of causing that exact crash—and save `virt-launcher` logs immediately before restarting the pod:

```bash
# Example: Triage a PFN_LIST_CORRUPT (0x4E) or INACCESSIBLE_BOOT_DEVICE (0x7B) crash
./scripts/cnv-win-bsod-audit.sh --stop-code 0x4E --verbose -A
./scripts/cnv-win-bsod-audit.sh --stop-code 0x7B --verbose my-windows-vms win-app-02
```

Check [`docs/after-a-crash.md`](file:///Users/jared/Downloads/Git/Hub-jaredburck/ocp-virt-bsod-detection/docs/after-a-crash.md) for the complete forensic checklist—including how to preserve ephemeral `virt-launcher` QEMU logs, safely retrieve memory dumps, and know whether to route your initial support ticket to Red Hat or Microsoft first.

---

## Wrapping Up

Running Windows VMs reliably on Kubernetes doesn't require guesswork—it requires translating hard-earned hypervisor, driver, CPU, and storage knowledge into automated guardrails. Whether you run `./scripts/cnv-win-bsod-audit.sh` once from your laptop before a weekend VMware migration wave, or wire the entire Prometheus, Perses, MTV hook, and RHACM stack into production, `ocp-virt-bsod-detection` turns mysterious Windows blue screens into clear, fixable engineering checklist items.
