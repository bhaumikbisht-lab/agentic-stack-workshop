# Agentic Stack Workshop — Learning Log 🐉

My hands-on learning log from the **Agentic Stack workshop** at IIT Bombay x AWS — "Once Upon Agentic AI: A Developer's Epic Journey", where I built a fantasy **Game Master** agent system chapter by chapter with the **Strands Agents SDK** on **Amazon Bedrock**.

Guided live by **Jatin Mehrotra sir** (Developer Advocate @ AWS). 🙏

## The journey — all 8 chapters completed ✅

| Chapter | What I built | Result |
|---|---|---|
| 0 — Setup | Python + uv workshop environment | Strands import verified |
| 1 — First agent | Game Master agent with system prompt + debug logging | Welcomed the adventurer to the Wandering Crow Inn |
| 2 — Vended tools | `http_request` spell lookup + bonus quest with `shell`/`file_editor` and HumanInTheLoop approval | Fireball: 8d6 fire damage, looked up live; Fibonacci scroll created with my approval |
| 3 — Custom tools | My own `@tool` dice roller | 16 rolls, 4d6-drop-lowest ability scores |
| 4 — MCP integration | Dice tool served over a Model Context Protocol server | 16 dice rolls over MCP, server logs confirmed |
| 5 — Agent-to-Agent (A2A) | Rules Agent (knowledge base of 979 passages) + Character Agent + Game Master orchestrator | Created "Aria the Bold", checked initiative rules, rolled initiative, story began |
| 6 — Web interface | Played with the Game Master in the browser | Character sheet + opening story loaded, actions answered |
| 7 — Strands harness | Same system rebuilt with `create_harness()` | Remembered Aria across prompts, rolled perception checks |
| 8 — Production on AgentCore | Dice MCP server, Character Agent, Rules Agent and Game Master deployed on Amazon Bedrock AgentCore with memory + a Bedrock knowledge base | Created "Thorin" in cloud memory, rules answers cited page 72, initiative rolled end to end, cloud web UI played — then cleaned up all resources |

## Screenshots

**The cloud Game Master web UI — Thorin's character sheet (Chapter 8)**

![Game Master web UI](game-ui.png)

**The workshop Code Editor — chapter folders and deployed AgentCore resources (before cleanup)**

![Code Editor](editor.png)

## Biggest lesson

An agent is just a **model + a prompt + tools**. The real skill is connecting them — tools, MCP, agent-to-agent communication, memory, and production deployment. This workshop connected every piece, hands-on.

## Credits

- Guided live by **Jatin Mehrotra sir**, Developer Advocate @ AWS
- Workshop: IIT Bombay x AWS Agentic Workshop — "Once Upon Agentic AI"
- Original workshop material: [aws-samples/sample-once-upon-agentic-ai](https://github.com/aws-samples/sample-once-upon-agentic-ai)

#awsiitbombay
