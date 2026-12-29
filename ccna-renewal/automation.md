# Firewall policy and Cisco workflows

## From legacy rules to a reviewable change

**Notebook.** Cisco Security Cloud Control, firewall migration, Secure Device Connector, AgenticOps and custom MCP servers came up together. The useful idea was to catch policy problems before an incident instead of reviewing every rule manually.

**Can I build my own MCP server?** A useful first version could expose one read-only tool that compares two synthetic policy exports. A REST API may offer many operations; the tool only needs a small, explicit subset.

| Example rule | What I would flag |
| --- | --- |
| 10: permit the lab subnet to the DNS server on UDP 53 | Is TCP covered by a separate rule? |
| 20: same match and action as rule 10 | Possible duplicate. Compare logging, scope and counters. |
| 30: deny one host in that subnet the same UDP access | On a first-match firewall, rule 10 may prevent this exception from firing. |

A duplicate, a shadowed rule and an unused rule are different findings. I would check ordering, intended exceptions and the observation window before recommending any removal.

## Where does a workflow end and an agent begin?

**Notebook.** Cisco Workflows, Catalyst Center, Meraki, reusable community workflows, third-party integrations and configuration analysis. The goal is to reduce repetitive work across systems.

**Proposed workflow:** load a saved policy → validate required fields → compare rules → produce a review report. Use deterministic checks for known conditions. Use an assistant to explain ambiguous intent, not to silently edit policy. Test with a known duplicate and a near-match using a different transport.

**Career question:** If AI can compare rules, what does a network engineer contribute? In this example, someone still needs to decide whether TCP is required, identify the business exception, test the traffic path and own the rollback.
