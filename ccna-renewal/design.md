# Spec-driven network design and Cisco Modeling Labs

**Notebook.** Write down what the network must do and why before choosing the implementation. Keep the specification in version control rather than relying on chat history. The session mentioned GitHub Spec Kit, Markdown, CML, test runners and TRex traffic generation.

## What belongs in a specification?

| Part | Example for a redundant firewall pair |
| --- | --- |
| Intent | Keep DNS available during a planned failover. |
| Requirement | Only one member should be active in this active/standby design. |
| Design | Draw both data paths and the peer health link. Label addressing and roles. |
| Test | Record a baseline, trigger a planned role change, then check DNS and both roles. |
| Evidence | Save timestamps, role transitions, query results and recovery time. |

**What is split-brain?** Both members believe they should be active. Loss of peer communication can look like peer failure even when both devices are alive. This differs from a planned failover, where responsibility transfers deliberately. A successful ping alone cannot prove that only one member is active.

**Follow-up scenarios:** Compare planned failover, loss of the peer link and loss of an upstream path in an isolated simulation. Define the expected role and acceptable interruption before each run. Restore the baseline between scenarios.

## Administering Cisco Modeling Labs (CMLADM)

**Notebook.** Setup starts with a choice between a virtual machine and bare metal. Obtain installation media through Cisco Software Download.

**Evidence to collect next:** deployment type and version, resource allocation, available node types, and proof that two lab nodes can communicate. Keep license details, software images and management addresses out of the write-up. Installation and failover results are not recorded here.

[First CML test plan: DNS transport](../Cisco-CML/README.md)
