## Hi, I'm Noam

I study management and economics and build tools to test how AI agents interact with software. I also work on web accessibility and electronic invoicing.

### [Agent Reliability Lab](https://github.com/noamn99/agent-reliability-lab)

When you type `[1]`, does the tool receive an array or a string?

I built a local recorder to capture the JSON that FastMCP, mcporter and MCP Inspector send to tools. You can compare versions, inspect individual calls and check your own tool schemas offline.

[Explore 710 results across 10 client versions](https://noamn99.github.io/agent-reliability-lab/) · [Check a tool schema](https://github.com/noamn99/agent-reliability-lab#try-it-offline)

### Open source

- [FastMCP #7378](https://github.com/PrefectHQ/fastmcp/issues/7378) — I reported how two equivalent schemas made FastMCP 4.2.9 send the same input as [a string](https://noamn99.github.io/agent-reliability-lab/#r-fastmcp-4_2_9-unions-and-nullables-type-array-array-object-array) or [an array](https://noamn99.github.io/agent-reliability-lab/#r-fastmcp-4_2_9-unions-and-nullables-anyof-array-object-array).
- [FastMCP security advisory](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-4wv4-fj64-gpmg) — FastMCP credited me as one of the independent reporters of an identity isolation issue fixed in 4.2.9.
