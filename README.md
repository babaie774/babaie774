## Hi, I'm Alireza

I'm a full-stack developer with 8+ years of experience. I work as the CTO at Talazo, a B2B marketplace for the gold and jewelry trade in Iran.

I built Talazo with a multi-agent setup ([read the case study](TALAZO.md)). Now I can take a project from zero to launch with AI agents, without a human team.

### How I work with agents

1. I write the spec and the architecture myself.
2. I split the work into small tasks for agents: code, tests, review and docs.
3. I review every change before it ships.

### Code samples

These repos show how I work. They aren't finished products.

- **[nestjs-agent-skills](https://github.com/babaie774/nestjs-agent-skills):** 13 skills that help coding agents write safer NestJS code. They cover migrations, auth, queues, caching, tests and MCP servers. The repo has an example shop API with 43 tests, and a benchmark that runs the same tasks with and without the skills.
- **[commerce-mcp](https://github.com/babaie774/commerce-mcp):** an MCP server that lets an AI agent search a store, fill a cart and ask to check out. A person approves the exact total before any stock moves. It has 173 tests. It's a demo, so don't run it in production.
- **[Iran-geography-data](https://github.com/babaie774/Iran-geography-data):** 31 provinces, 385 cities and 1,084 neighborhoods of Iran as JSON, each with a center point.

### What I've learned so far

- **Skills didn't make the agent more correct.** In my first 10-task benchmark, it passed every hidden test with and without them. With the skills, unsafe migration warnings went from 3 to 0 and I got 19% more unit tests, but each task took about twice as long.
- **Safety belongs on the server, not in the prompt.** In commerce-mcp the agent has no approve tool, so it can't approve its own order.
- **Agents retry, so writes need a key.** In my test, 20 parallel retries with the same key add the item to the cart once.

### Open source

- [nestjs/mcp](https://github.com/nestjs/mcp): server instructions that can change per server instance ([#69](https://github.com/nestjs/mcp/pull/69)) and an extensions option ([#76](https://github.com/nestjs/mcp/pull/76)), both merged.
- [tensorpass/aiconnect](https://github.com/tensorpass/aiconnect): a fix for a French safety filter that blocked a normal shop question ([#258](https://github.com/tensorpass/aiconnect/pull/258)), merged.

### Tools I use most

TypeScript, Node.js, NestJS, React, Next.js, PostgreSQL, Redis, BullMQ, WebSockets, Docker, MCP

### Working together

I'm open to remote work worldwide. If you think we'd be a good fit, send me a message with what you're building and your stack.

### Say hello

I live in Tehran (UTC+3:30). If you're working on something similar, I'd like to hear how you do it: [LinkedIn](https://www.linkedin.com/in/ali-reza-babaei) · [Telegram](https://t.me/ali_reza_babaei) · [Email](mailto:babaie774@gmail.com)
