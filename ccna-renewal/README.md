# CCNA renewal | Engineering notebook

**29 December 2026 · Study notes and proposed experiments**

A DNS lookup times out. An AI assistant calls it a network issue. What evidence would convince me? That question connects my study of networking, cloud monitoring and automation.

| Start here | Question I want to answer |
| --- | --- |
| [DNS troubleshooting](dns.md) | Why can one lookup work while another times out? |
| [Application and network latency](latency.md) | Is the model slow, or is the delay somewhere else? |
| [AI skills, MCP and agent traces](agents.md) | Which component called a tool, and how can I verify the result? |
| [Firewall policy and Cisco workflows](automation.md) | Which decisions can I automate safely? |
| [AWS, Splunk and eBPF](telemetry.md) | What evidence connects a cloud change to a running process? |
| [Quantum-safe networking](vpn.md) | Which part of a VPN does each algorithm protect? |
| [Network design and CML setup](design.md) | How do I turn a requirement into a repeatable test? |

## Day zero: my change checklist

1. Explain what the command will do before running it.
2. Check the target and baseline before testing.
3. Use the least privilege the task needs.
4. Back up anything a significant change could disrupt. Know how to restore it.
5. Record what changed, why, and how I checked the result.

My framework for working with AI: ask a better question, weigh the engineering trade-offs, demand evidence, and hand off only the context needed for the next task.

## From notes to lab results

[Explore the project backlog](../projects/README.md) to see which ideas can share a lab, what to test first and what evidence to collect.

The **Notebook** sections summarize my handwritten pages. The explanations and proposed tests expand on them. A plan is not a result. My first [Cisco CML test plan](../Cisco-CML/README.md) turns the DNS question into an experiment.

For each new entry: **What did I learn? · What is still unclear? · How could I test it? · What did I observe?** Link the write-up when there is evidence. Keep raw notes, private configurations and credentials out of the journal.
