# The Foundation

**Omnitrix · Design notebook · 29 December 2026**  
[Project backlog](../projects/README.md) · [Study notes](../ccna-renewal/README.md) · [Journal](../README.md)

I’m building Omnitrix to answer a question: **Can AI help me become a better engineer without doing the thinking for me?**

I want to turn what I learn in networking, cloud and security into small experiments I can explain, repeat and improve. If I come back to a project a month later, I want to know what I predicted, what actually happened and which question to tackle next.

Today I can save an editable task summary and use it to pick up work with another assistant. I still choose when to switch and what to share. The diagrams below describe the design I’m working toward, not a deployed system or a network map.

## 1 · How I want the pieces to fit

I use Ben 10 names to remember responsibilities. A role describes a job, not a separate AI model or permission to access anything.

```mermaid
flowchart TD
    A["I set the goal"] --> X["Alien X: coordinate the work"]
    X --> G["Grey Matter: teach and test understanding"]
    X --> B["Brainstorm: compare strategies"]
    X --> R["XLR8: prepare applications"]
    X --> F["Forearms: plan fitness and recovery"]
    X --> C["Clockwork: reflect on routines"]
    G & B & R & F & C --> H["I select what belongs in the handoff"]
    H --> T["Task record: evidence and next step"]
    H --> N["Nexus: dashboard and calendar"]
```

Specialist notes stay separate. A handoff should be useful without exposing the original conversation. Nexus alone owns calendar changes. A recommendation to schedule something is not a calendar change.

## 2 · Whose work I’m learning from

These are design influences, not a list of installed software or collaborators.

| Source | Idea I’m borrowing | How I’ll apply it |
| --- | --- | --- |
| [Matt Pocock · Skills](https://github.com/mattpocock/skills) | Challenge the requirements before building. | Grey Matter asks me to predict a result and name a test that could prove me wrong. |
| [Lauren Tan (poteto) · pstack](https://github.com/cursor/plugins/tree/main/pstack) | Choose a method before choosing a model. | Separate “how does this work?” from “why was it designed this way?” Trace the first in code and look for recorded decisions for the second. |
| [Addy Osmani · Agent Skills](https://github.com/addyosmani/agent-skills) | Build in small steps and verify each one. | Compare expected and observed behaviour, then separately review whether the solution is unnecessarily complex. |
| [ChiefGyk3D · SAFO](https://github.com/ChiefGyk3D/scrum-around-and-find-out) and [Strategic Herding of IT Tasks](https://github.com/ChiefGyk3D/Strategic-Herding-of-IT-Tasks) | Make ownership, available capacity and evidence visible. | Keep one owner per task, recommend a suitable tool and save enough verified progress to resume after a switch. |

## 3 · How a task should move

A harness is the part that keeps track of the work around an AI assistant. The first decision is whether I need an assistant at all.

```mermaid
flowchart TD
    Q["Question from a lesson or project"] --> P["Predict the result and define a check"]
    P --> D{"Can a simple script do it?"}
    D -->|Yes| S["Run the repeatable check"]
    D -->|No| A["Recommend a tool by task fit and known capacity"]
    A --> U["I choose the tool and scope"]
    U --> W["Complete one small step"]
    S --> V{"Does the evidence support the result?"}
    W --> V
    V -->|No| I["Record the gap and stop or revise the test"]
    V -->|Yes| K["Save a checkpoint"]
    K --> R["Review quality and explain the result"]
    R --> E{"Can I defend the conclusion?"}
    E -->|Yes| F["Publish a sanitized finding"]
    E -->|No| I
```

If usage is unknown, say so. Save progress after verified steps rather than relying on a last-minute warning. A checkpoint records what passed and where to resume; it does not back up the source code.

## 4 · An example: can AI explain a failed DNS lookup?

Imagine a practice log shows a request that timed out. An assistant writes, “The domain does not exist.” That sounds plausible, but a timeout tells me I didn’t receive an answer in time. It doesn’t tell me what the answer would have been.

Here’s how I’d turn that distinction into a small Splunk-style investigation using fictional events:

| Test input | What a good summary should say |
| --- | --- |
| A reply explicitly reports NXDOMAIN | The queried name was reported as nonexistent. |
| The request times out | No timely answer. The cause is still unknown. |
| The log omits the outcome | Insufficient evidence to classify the lookup. |

I’d classify the examples myself, compare a simple rule with the AI summary, then ask which event supports each claim. If the rule is just as reliable and easier to maintain, I’ll keep the rule. **This is a proposed exercise, not a reported result.**

## 5 · Where I’m headed

1. **Learn to investigate.** Start with the [DNS experiment](../Cisco-CML/README.md) and write down a prediction before looking at results.
2. **Make the checks reusable.** Turn lab requirements into a validator and practice explaining sample security events. See [P03](../projects/README.md#p03) and [P05](../projects/README.md#p05).
3. **Make the assistant accountable.** Let it read a limited report, trace claims to evidence and test recovery after an interruption. See [P06](../projects/README.md#p06), [P07](../projects/README.md#p07) and [P08](../projects/README.md#p08).

My first milestone for the harness: interrupt a run, resume from the last verified step and compare it with a clean run. Both should reach the same supported conclusion. If I remove the evidence, both should stop short of a verdict.

This journal is for questions, methods, synthetic examples and lessons learned. Real logs, private notes, infrastructure layouts and access details stay out.
