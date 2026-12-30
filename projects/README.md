# Project backlog | From study notes to working systems

**29 December 2026 · Eight proposals · No completed builds claimed**

The first question I want to answer is simple: **Can I show why a DNS lookup failed, then build a tool that catches the same mistake before the next change?** That gives me three projects from one lab, with evidence I can reuse.

## What fits alongside other work?

| ID | Project | Difficulty | When it fits | Current state |
| --- | --- | --- | --- | --- |
| P01 | [DNS troubleshooting lab](#p01) | Beginner | Next CML practice session | Test plan written |
| P02 | [Specification-driven CML network](#p02) | Intermediate | Design alongside P01, test on the same topology | Proposed |
| P03 | [Network configuration validator](#p03) | Intermediate | Offline, using the P02 requirements | Proposed |
| P04 | [AI application latency analyzer](#p04) | Intermediate | Alongside the next local model benchmark | Proposed |
| P05 | [AWS and Splunk investigation](#p05) | Intermediate | During cloud or SOC study; start with sample logs | Proposed |
| P06 | [Read-only MCP server](#p06) | Advanced | After P03 produces reliable reports | Proposed |
| P07 | [Agent observability](#p07) | Advanced | Design traces alongside P04; replay P06 calls later | Proposed |
| P08 | [Custom agent harness](#p08) | Advanced | After P06 and P07 can verify a run | Proposed |

**Alongside Omnitrix:** reuse methods, not private data. A network lab can contribute a test format. A local benchmark can contribute a timing format. An agent experiment can contribute a way to check claims. None of these proposals changes a live system or requires access to one.

## Networking and automation

### P01

**DNS troubleshooting lab — Why do only some queries fail?**

- **First build:** Run the [Cisco CML experiment](../Cisco-CML/README.md) with a small answer and a large one. Change only TCP 53 access, then restore it.
- **Proof:** Compare the three runs. Show the truncated UDP response, the attempted TCP retry and what changed after restoration. If no retry occurs, report that instead of claiming the firewall caused the failure.
- **Potential:** A help-desk troubleshooting guide that distinguishes a timeout from a valid negative DNS response. Reuse the sanitized observations as test cases for P03 and P07.

### P02

**Specification-driven CML network — Can another person reproduce the lab?**

- **First build:** Before configuring P01, write the intended traffic flows, addressing, allowed services and expected failures. Give each requirement a test ID.
- **Proof:** Rebuild from the written design and record pass or fail against each ID. Document one mismatch and how the specification or configuration changed.
- **Potential:** A repeatable change-review process. Later, extend the [design](../ccna-renewal/design.md) to a redundant pair and compare planned failover with peer-link loss.

### P03

**Network configuration validator — Can I catch the missing rule before deployment?**

- **First build:** Compare a simplified, fictional policy table with P02's required flows. Start with three inputs: both DNS transports allowed, UDP only, and a repeated rule.
- **Proof:** Save expected and actual findings for each input. A TCP rule must not be labeled a duplicate of a UDP rule. Report unsupported syntax as unknown, not compliant.
- **Potential:** A read-only [policy review](../ccna-renewal/automation.md) check for future lab changes. A table check cannot prove live reachability; use P01 for that.

## Performance and incident investigation

### P04

**AI application latency analyzer — Is the delay in the network or the application?**

- **First build:** Extend the [local model comparison](../labs/local-models.md) with a fixed prompt and model. Separate cold and warm runs. Record time to first token, total time, output length and failures.
- **Proof:** Compare the same endpoint directly and through a lab proxy. Publish the timings and identify what cannot be explained without server logs.
- **Potential:** A performance baseline for future Omnitrix changes. Combine [latency measurements](../ccna-renewal/latency.md) with correctness checks so a faster wrong answer never wins.

### P05

**AWS and Splunk investigation — Did a configuration change cause an outage?**

- **First build:** Create fictional CloudTrail events, VPC Flow Logs and application errors for one time window. Include an unrelated change. Start with a local timeline; use Splunk when a lab instance is available.
- **Proof:** Match resource IDs and timestamps, explain why the unrelated change is unlikely to matter, and identify the evidence still needed to establish cause.
- **Potential:** A cloud incident runbook and a reusable dashboard. Later, compare [cloud telemetry](../ccna-renewal/telemetry.md) with process-level evidence in an isolated Linux lab. No paid cloud account is needed for the first exercise.

## AI tooling and verification

### P06

**Read-only MCP server — Can an assistant retrieve a finding without device access?**

- **First build:** Expose one operation that returns a saved P03 report by an allowed case ID. Use synthetic reports only; no direct device connection or configuration changes.
- **Proof:** Demonstrate a valid lookup, an unknown ID and an unavailable report. Confirm the source files remain unchanged and the assistant does not invent missing results.
- **Potential:** A narrow [MCP interface](../ccna-renewal/agents.md) for future lab assistants, with the same report usable by a person or a tool.

### P07

**Agent observability — Can I trace a diagnosis back to evidence?**

- **First build:** Use P04's timing fields and add a run ID, tool name, status and evidence reference. Replay a successful DNS lookup, a timeout and a missing report.
- **Proof:** Trace each conclusion to a specific observation. Flag a deliberately incorrect summary that treats a timeout as NXDOMAIN. Show only synthetic, redacted traces.
- **Potential:** An Omnitrix debugging view that separates tool errors, slow responses and unsupported conclusions without storing private conversations.

### P08

**Custom agent harness — Can a task resume safely after interruption?**

- **First build:** Give a local test agent one job: read a P06 report, summarize it and check the summary against P07 evidence. Save the last verified step and set a retry limit.
- **Proof:** Interrupt a run, resume it and compare with an uninterrupted run. Show that missing evidence stops the conclusion and repeated failures stop the loop.
- **Potential:** A reusable pattern for future multi-step projects. Compare it with a simple script first. If the script is equally reliable and easier to maintain, keep the script.

## Keeping this list useful

When starting a build, change its row to **In progress** and link the working folder. Mark it **Verified** only when the write-up includes the actual result, a repeatable check and limitations. An unexpected result is worth publishing if the evidence explains it.

For the next idea, record: **source note → question → smallest test → evidence → real-world use → what it depends on**. Keep private logs, credentials, licensed images and real infrastructure details out of the public write-up.

[Engineering notebook](../ccna-renewal/README.md) · [Back to the journal](../README.md)
