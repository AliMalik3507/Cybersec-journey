# Is the model slow, or is it the network?

**Notebook.** An AI application may call a retrieval service, a model and several tools. Each dependency can introduce delay. Topics to revisit: ThousandEyes, Wireshark, Ollama, Amazon Bedrock, hybrid deployments and GPU hosting.

## Why compare Ollama with Bedrock?

A local model and a managed endpoint exercise different paths. Comparing them helps locate delays in a user experience. It does **not** isolate network cost: model, hardware, queueing and streaming may all differ. In my [local model lab](../labs/local-models.md), I checked answer correctness. Here I would measure time separately.

| Observation | Next check |
| --- | --- |
| Name lookup is slow | Compare cold and cached DNS answers from the same client. |
| Connection setup is slow | Separate TCP connection time from TLS negotiation; compare new and reused connections. |
| First token is late | Correlate request IDs with proxy, retrieval, queue and model timings. |
| First token is quick but completion is slow | Compare output length, streaming gaps and tokens per second. |
| Tunnel is up but calls fail | Check the application path through the tunnel and the underlying path independently. |

**Proposed test.** Keep the model, prompt and output limit fixed. Compare a direct lab endpoint with the same endpoint behind a proxy. Separate cold starts from warm runs. Record successes, timeouts, median time to first token and total time. Compare proxy and upstream logs before assigning blame. A proxy error alone cannot tell me which dependency failed.

**Recall:** If a request takes eight seconds and DNS takes ten milliseconds, where would I measure next? Look for the largest unaccounted interval rather than guessing from the total.
