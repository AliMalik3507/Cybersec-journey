# Testing three local models with Ollama

## Can I trust a correctly formatted answer?

One model copied all 15 handoffs correctly but missed every decision task in the same run. That difference changed how I use AI for Linux practice.

### What this lab covers

**Learning Objectives**
- Compare local models on identical synthetic tasks
- Check the values inside a structured response
- Decide which checks should stay in code

### How I tested

I used Ollama on Windows with a 12 GB RTX 3080 Ti. Each model ran three shuffled rounds of 12 prompts in each mode. Five prompts tested copying selected fields and five tested decisions. The other two were writing exercises reviewed separately.

I compared plain output with schema-constrained JSON. Each run used a 4,096-token context window and a 192-token output limit. I scored exact matches on the 30 structured responses per mode.

| Model | Plain /30 | Schema /30 | Handoffs with schema /15 | Decisions with schema /15 |
|---|---:|---:|---:|---:|
| Qwen3 4B | 0 | 6 | 0 | 6 |
| Qwen3.5 4B | 15 | 15 | 15 | 0 |
| Qwen3.5 9B | 17 | 17 | 15 | 2 |

### Key takeaways

- **Format and accuracy:** A schema can constrain the keys and types while leaving the model free to put the wrong number or decision in a field.
- **Output limits:** All plain Qwen3 4B responses hit the token cap. A different limit could change the result.
- **Scope:** I repeated the same small prompt set. These scores describe this workload and configuration.

### Why it matters

I chose Qwen3.5 4B for optional practice questions and kept answer checking in code. For example, the model can ask me what `750` means. The expected permissions for owner, group and others can be calculated directly.
