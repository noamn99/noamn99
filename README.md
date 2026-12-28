## Hi, I'm Noam

I build [Agent Reliability Lab](https://github.com/noamn99/agent-reliability-lab) to check what MCP clients send to tools.

I sent `"007"` to a tool that accepts strings and integers. The FastMCP TypeScript CLI reported success
in both releases. The tool received [`7` in 1.20.0](https://noamn99.github.io/agent-reliability-lab/#r-fastmcp-ts-1_20_0-json-string-unions-integer-text-first) and [`"007"` in 1.21.0](https://noamn99.github.io/agent-reliability-lab/#r-fastmcp-ts-1_21_0-json-string-unions-integer-text-first).
[My fix](https://github.com/PrefectHQ/fastmcp/pull/7422) preserves the caller’s JSON value when the schema already accepts it.

[Try the example](https://noamn99.github.io/agent-reliability-lab/check.html#example=codes&client=fastmcp-ts%401.20.0) · [Check your own tool](https://noamn99.github.io/agent-reliability-lab/check.html#own=1&client=fastmcp-ts%401.20.0) · [See the release comparison](https://github.com/noamn99/agent-reliability-lab#matrix-results)

FastMCP, Psycopg, Microsoft TypeChat, Docker Model Runner and llmman have merged **[12 of my pull requests](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Anoamn99+-user%3Anoamn99&type=pullrequests)**.

### Open source highlights

- **FastMCP** · I co-authored changes that [preserve resource path parameters](https://github.com/PrefectHQ/fastmcp/commit/e9e0261cbbbb5bea1829c8851a88f559847f51b9) and [name the field that failed validation](https://github.com/PrefectHQ/fastmcp/commit/d37548b7f673f564aaa6387ddb7b22bf25891004). The team [credited me as an independent reporter](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-4wv4-fj64-gpmg) for a security issue fixed in 4.2.9.
- **Pydantic AI** · I [reported and reproduced](https://github.com/pydantic/pydantic-ai/issues/18209) a string-length error in `TestModel` and [showed why truncation could break uniqueness](https://github.com/pydantic/pydantic-ai/issues/18209#issuecomment-8126490245). [The team merged a fix](https://github.com/pydantic/pydantic-ai/pull/20476).
- **Psycopg** · I [fixed the Python text loader](https://github.com/psycopg/psycopg/pull/1569) so infinite PostgreSQL intervals raise `DataError` instead of silently turning into zero. I also added regression tests for individual values and arrays.
- **OpenClaw’s MCPorter** · I [co-authored a fix](https://github.com/openclaw/mcporter/commit/49754e733aa34a0cbbf09e8dd3eb3c1df1662b3f) so tools receive the latest value when a user overrides a command-line argument. [Changelog](https://github.com/openclaw/mcporter/blob/49754e733aa34a0cbbf09e8dd3eb3c1df1662b3f/CHANGELOG.md#L9)
- **Microsoft TypeChat** · I [reported](https://github.com/microsoft/TypeChat/issues/563) and [fixed](https://github.com/microsoft/TypeChat/pull/564) a bug that could cause the Python translator to fail before its first model call. The [follow-up by @robgruen](https://github.com/microsoft/TypeChat/pull/567) builds on my fix for computed dataclass fields.
- **Docker Model Runner** · My fixes preserve partial output when a model [hits its token limit](https://github.com/docker/model-runner/pull/1134) or a [stream ends unexpectedly](https://github.com/docker/model-runner/pull/1135).
- **llmman** · My fix [keeps completed tool calls intact](https://github.com/llmmanorg/llmman/pull/1010) when another call in the same response gets cut short.

### Same command, different JSON

I passed `count=5` to a tool whose schema defines an integer via `$ref`. Both versions reported success.

| FastMCP Python | What the tool received |
| --- | --- |
| 4.2.9 | `{"count":"5"}` · string |
| 4.2.10 | `{"count":5}` · integer |

**[Try the comparison](https://noamn99.github.io/agent-reliability-lab/check.html#example=count&client=fastmcp%404.2.9)** · [Explore 1,872 recorded results across 16 client versions](https://github.com/noamn99/agent-reliability-lab/blob/main/results/history/2026-12-27T172912Z.json)
