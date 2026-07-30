# Incident Response Playbook — Annex 3a: Live Triage & Network Analysis Toolkit

> Supports Section 3.2.1 (Order of volatility, step 1) and 3.2.2 (Windows
> endpoint imaging). These tools observe a system **while it's still
> running**, before memory/disk imaging and well before any
> disconnect/power-off — they capture volatile state that a forensic disk
> image alone cannot reconstruct after the fact.

---

## 1. Evidentiary caveat — read this before using any of the below

Running triage tools *from the affected system's own installed copies*
means trusting binaries on a system you don't yet trust. A sufficiently
capable attacker can hook or replace common Windows utilities (including
`netstat`, and in principle Sysinternals tools if they've been tampered
with post-compromise) to hide their own activity from exactly the tools
being used to look for it.

**Where feasible, run this toolkit from a trusted, write-protected
external source** — a USB drive with known-good, hash-verified copies of
the Sysinternals suite and Wireshark/tcpdump, not tools already installed
on the endpoint. This is standard forensic practice and also matters for
defensibility later: "we ran our own trusted binary and observed X" holds
up better than "we ran whatever was already on the compromised machine."

For the fully-remote-workforce reality of this environment, this means
the remote acquisition process (Section 3.2.2) should include shipping or
pre-deploying a known-good triage toolkit alongside — or as part of — the
remote forensic agent, rather than relying on tools already resident on
the employee's laptop. Flag this as a Preparation-phase (Section 1)
dependency if the current jump kit doesn't already account for it.

Note also: even trusted-media tools running on a live system have some
footprint (minor disk/registry/memory activity from simply running).
This is normal and expected — document that the toolkit was run, when,
and from where, as part of the case file, so it's distinguishable from
attacker activity during later analysis.

---

## 2. Windows Live Triage Toolkit (Sysinternals suite)

Recommended order of use — each tool narrows and deepens what the
previous one found:

### Step 1 — TCPView
**Purpose:** real-time view of active TCP/UDP connections and listening
ports, mapped to the owning process (name + PID).

**What to look for:** connections to IPs/ports matching the IOCs already
identified from network traffic or Splunk detections (Section 2 /
Annex 2a) — particularly connections to unfamiliar external IPs on
non-standard ports, or a process you don't recognize holding an open
connection.

**Output to capture:** screenshot or exported list of all active
connections at time of triage, with PID mapped to process name — this
feeds directly into Step 2.

### Step 2 — Process Explorer
**Purpose:** deeper process inspection than Task Manager — full process
tree (parent/child relationships), loaded DLLs, open handles, and
digital signature verification for each running binary.

**What to look for:** the process identified in Step 1, examined for:
- Missing or invalid digital signature (legitimate Windows/vendor binaries are signed; unsigned or oddly-signed processes are a red flag)
- Unexpected parent process (e.g. a process spawned by `winword.exe` or a browser that has no legitimate reason to spawn it)
- Suspicious loaded DLLs or an unusually long/obfuscated command line

**Output to capture:** process tree screenshot, command line, hash of the binary if extractable, signature status.

### Step 3 — Autoruns
**Purpose:** enumerate every persistence mechanism on the system — Run/RunOnce registry keys, scheduled tasks, services, WMI event subscriptions, browser extensions, startup folder items, and more.

**What to look for:** entries correlating to the process identified in Steps 1–2, or any entry matching persistence-style IOCs from Section 2.3 (unfamiliar service, scheduled task with an odd trigger, WMI subscription that doesn't map to known software).

**Output to capture:** export the full Autoruns listing (not just suspicious entries) — a clean baseline comparison later can be as valuable as what looked suspicious in the moment.

### Step 4 — Process Monitor (Procmon)
**Purpose:** real-time, filterable logging of file system, registry, process, and network activity — the deepest-resolution tool in this set.

**What to look for:** once a specific suspicious process is identified via Steps 1–3, filter Procmon to that process (by PID or name) and capture what it's actively doing — files written/read, registry keys touched, child processes spawned.

**Note:** Procmon generates a large volume of data fast — filter to the specific process/PID of interest rather than capturing system-wide, unless a short unfiltered capture is specifically needed to catch something Steps 1–3 didn't point to yet.

**Output to capture:** the Procmon Backing File (`.PML`), which preserves the full captured event log for later review — export a filtered CSV of the relevant events as a quick-reference alongside it.

---

## 3. Network Traffic Capture

### Wireshark (Windows / macOS endpoints — GUI capture and analysis)

**Use for:** live capture on an endpoint, or analysis of a `.pcap`
already captured elsewhere (e.g. from a cloud NSG flow log export or a
tcpdump capture from a Linux/Azure VM).

**Useful filters for this scenario:**
```
ip.addr == <suspect IP>              # traffic to/from a specific IOC IP
tcp.port == <suspect port>           # traffic on a specific port
http.request or tls.handshake.type==1  # isolate web/TLS session starts, useful for spotting C2 beaconing patterns
dns                                    # DNS queries — check for suspicious/newly-registered-looking domains
```

**What to look for:** beaconing patterns (regular-interval connections to
the same external host), unexpected protocols on standard ports (e.g.
non-HTTP traffic on port 443), DNS queries to domains matching or
resembling known IOCs.

**Output to capture:** save the `.pcap`/`.pcapng` file itself as evidence
(not just a summary) — hash it immediately per the chain-of-custody
discipline in Section 3.2.3.

### tcpdump (Linux / Azure VMs — command-line capture)

**Use for:** headless capture on Linux systems or Azure VMs without a GUI
— the practical choice for cloud-hosted Linux resources in this
environment.

**Example capture command:**
```bash
tcpdump -i eth0 host <suspect_ip> -w /evidence/capture_$(date +%Y%m%d_%H%M%S).pcap
```
*(Adjust interface name per the actual VM's NIC; write output to a
location that isn't the system's normal working disk if evidence
integrity is a concern.)*

**Example — capture everything, filter later (when the IOC isn't known yet):**
```bash
tcpdump -i eth0 -w /evidence/full_capture_$(date +%Y%m%d_%H%M%S).pcap
```
*(Broader capture, larger file — use when triaging without a specific IOC yet, then filter/analyze in Wireshark afterward.)*

**Output to capture:** the `.pcap` file, hashed and logged the same way as any other evidence artifact.

### Timing note (ties to Section 3.2.1 — order of volatility)

Network connections are **volatile** — they disappear the moment a
system is isolated, disconnected, or powered off. Capture (TCPView
snapshot, Wireshark/tcpdump session) happens *during* live triage, before
any containment action in Section 3.3–3.4 is executed on that same
system. If containment (e.g. token revocation) happens on the identity
layer while endpoint capture is still in progress, that's fine — the two
layers can proceed in parallel, per the note in Section 3.3's
introduction. What shouldn't happen is isolating the *endpoint itself*
before its network capture is complete.

---

## 4. Chain of custody for this annex's outputs

Every artifact produced by this toolkit — TCPView export, Process
Explorer screenshot, Autoruns export, Procmon `.PML`, `.pcap` file — gets
logged in the Evidence & Chain of Custody section of the investigation
worksheet, same as disk/memory images: what was captured, tool + version
used, who captured it, and timestamp. **Assign each a case-scoped
Evidence ID (`EVD-###`, per Section 3.2.3's convention) at the time of
logging** — this is what lets the finalized timeline and post-incident
report reference the exact same artifact without re-describing it. Hash
the `.pcap` and `.PML` files specifically, since those are the artifacts
most likely to be scrutinized later if timeline reconstruction is
disputed.
