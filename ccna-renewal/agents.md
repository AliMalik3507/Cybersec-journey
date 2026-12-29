# AI skills, MCP and agent traces

## Teaching a workflow

**Notebook.** The Splunk engineering session connected agent skills with Splunk, Cisco Meraki and ThousandEyes. Keep each skill focused on one workflow, load details only when needed, and improve it against real examples.

A skill describes **how to work**. A tool performs a specific operation. A skill might teach an assistant to compare two DNS results without giving it access to any resolver. A SKILL.md file combines YAML metadata and Markdown instructions; scripts and references can be separate. A good first skill would accept two saved dig outputs and explain differences without changing anything.

**Question to revisit:** Which administrator role did the Splunk demo compare with a Splunk administrator? Confirm the product and role name before comparing permissions.

## Who is the MCP client?

**Notebook.** The Cloud Control session separated reasoning from tool discovery, execution and response handling. The “USB-C” analogy helps explain a common interface, but it does not explain permissions.

```text
User → Host application → MCP client ⇄ MCP server → approved data source
             ↕
       Model / agent loop
```

- The **host** is the application coordinating the interaction. It can create a client for each server.
- The **client** maintains the protocol connection. It is not the person typing a prompt.
- The **server** can expose tools, resources and prompts. A local connection can use standard input and output (stdio).
- The **model** can suggest a next step. The **agent loop** decides how to continue under the host's controls. A suggested action is not authorization.

## How would I know the agent did the right thing?

**Notebook.** Prompt engineering changes the request. Context engineering changes what the model sees. Harness engineering changes the surrounding loop: tools, checks, saved progress and stop conditions. Splunk Agent Observability and AWS Bedrock came up here.

**Proposed mini-project:** Compare a summary against a synthetic DNS trace. Record the task ID, permitted tool, elapsed time, status and evidence reference. Keep progress outside the model so a fresh session can resume. Do not log raw secrets or private prompts. Check whether the summary distinguishes “no answer” from “name does not exist.” Reject an unsupported diagnosis even if the format is perfect.

**Cursor or VS Code?** Compare both on the same saved task: what context is included, what requires approval, and can I inspect the resulting diff? The editor name alone does not answer those questions.

[Agent Skills specification](https://agentskills.io/specification) · [MCP architecture](https://modelcontextprotocol.io/docs/learn/architecture)
