## Hi, I'm Noam

I build [Agent Reliability Lab](https://github.com/noamn99/agent-reliability-lab) to test what MCP clients actually send to tools. Docker Model Runner and llmman have merged **7 of my pull requests**.

### Open source highlights

- **Docker Model Runner** · My fixes preserve partial output when a model [hits its token limit](https://github.com/docker/model-runner/pull/1134) or a [stream ends unexpectedly](https://github.com/docker/model-runner/pull/1135).
- **llmman** · My fix [keeps completed tool calls intact](https://github.com/llmmanorg/llmman/pull/1010) when another call in the same response gets cut short.
- **FastMCP** · The team [credited me as an independent reporter](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-4wv4-fj64-gpmg) for a security issue fixed in 4.2.9.

### Same command, different JSON

I passed `count=5` to a tool whose schema defines an integer via `$ref`. Both versions reported success.

| FastMCP Python | What the tool received |
| --- | --- |
| 4.2.9 | `{"count":"5"}` · string |
| 4.2.10 | `{"count":5}` · integer |

**[Try the comparison](https://noamn99.github.io/agent-reliability-lab/check.html#example=count&client=fastmcp%404.2.9)** · [Explore 1,521 results across 13 client versions](https://github.com/noamn99/agent-reliability-lab/blob/bc92aa6f864f124f1a5eabdf7490d279ab357a17/README.md#matrix-results)
