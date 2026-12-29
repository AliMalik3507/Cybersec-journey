# AWS, Splunk and eBPF: what happened where?

## Monitoring AWS with Splunk

**Notebook.** Centralize telemetry, compare inventory with source and destination addresses, review IAM role discovery and track daily versus month-to-date cost. Tools to revisit: Splunk Add-on for AWS, CloudWatch, CloudTrail and OpenTelemetry.

**Example investigation:** A service stops answering shortly after a change. Which record would I ask for?

| Question | Evidence | Limit |
| --- | --- | --- |
| Who changed the configuration? | CloudTrail event, identity and time | An API event alone does not prove impact. |
| When did errors rise? | CloudWatch metrics and application logs | Aggregation can hide short spikes. |
| Was traffic accepted at the interface? | VPC Flow Logs and inventory at that time | ACCEPT does not prove application success. |
| Which dependency was slow? | OpenTelemetry spans correlated by trace ID | Missing instrumentation leaves gaps. |

**Proposed exercise:** Use synthetic records with a shared time window. Match the interface to the resource before attributing an IP. Compare the timeline in Splunk with the raw events. Count missing events and review collection privileges and ingestion cost. Avoid assuming that all SNMP deployments have identical security properties.

## What eBPF adds

**Notebook.** The eBPF session used Tetragon, process trees, file access and runtime policy to discuss reducing exposure while a patch is pending.

**Expansion.** eBPF stands for extended Berkeley Packet Filter. On Linux, programs attached to selected hooks can observe events. Tetragon can use policies to select events and, where supported, enforce actions. A process tree connects a file access to the program and parent that initiated it.

**Proposed exercise:** In an isolated lab, read a harmless test file and compare the observed process, parent and path with the expected values. Start with observation. Missing telemetry is not proof that the read never happened. Runtime controls do not replace patching.

[AWS CloudTrail guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) · [Tetragon overview](https://tetragon.io/docs/overview/)
