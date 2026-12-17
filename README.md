## Hi, I'm Noam

I build [Agent Reliability Lab](https://github.com/noamn99/agent-reliability-lab) to check what AI tools actually receive. I study management and economics and also work on web accessibility and electronic invoicing.

### Open source contributions

Seven of my pull requests have been merged across two projects.

- **Docker Model Runner** · Two merged changes preserve partial output when a [token limit is reached](https://github.com/docker/model-runner/pull/1134) or [a stream ends unexpectedly](https://github.com/docker/model-runner/pull/1135).
- **llmman** · Four changes [flag incomplete tool calls](https://github.com/llmmanorg/llmman/pull/1005), [preserve completed calls in the same response](https://github.com/llmmanorg/llmman/pull/1010), [identify which freeform call was cut short](https://github.com/llmmanorg/llmman/pull/1012) and [track each fragment once](https://github.com/llmmanorg/llmman/pull/1016). A fifth [gives slow backends more time to report model metadata](https://github.com/llmmanorg/llmman/pull/1017).
- **[FastMCP](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-4wv4-fj64-gpmg)** · The project credited me as an independent reporter of an identity isolation issue fixed in 4.2.9.

### Would you upgrade your MCP client?

I ran the same command with `count=5` on two FastMCP Python releases. Both commands succeeded. The schema specified an integer through a local `$ref`.

| Client | What the recording server received |
| --- | --- |
| [FastMCP 4.2.9](https://noamn99.github.io/agent-reliability-lab/#r-fastmcp-4_2_9-schema-refs-ref-integer) | `{"count":"5"}` · string |
| [FastMCP 4.2.10](https://noamn99.github.io/agent-reliability-lab/#r-fastmcp-4_2_10-schema-refs-ref-integer) | `{"count":5}` · integer |

**[Compare the two releases in your browser](https://noamn99.github.io/agent-reliability-lab/check.html#example=count&client=fastmcp%404.2.9)**

For a search across two areas, both versions sent the list as a single string with `key=value`. [Compare the two input styles](https://noamn99.github.io/agent-reliability-lab/check.html#example=areas&client=fastmcp%404.2.10) to see how `--input-json` preserves the list.

**[Check your own tool before upgrading FastMCP](https://noamn99.github.io/agent-reliability-lab/check.html#own=1&client=fastmcp%404.2.9)**

Open a saved JSON file or paste a tool schema to compare FastMCP 4.2.9 with the latest measured release. The checker uses recorded examples, keeps the input in your browser and never calls your tool.

I'm looking for three FastMCP CLI users to try this on a tool they maintain. [Share whether it changed what you'd test](https://github.com/noamn99/agent-reliability-lab/issues/new?template=upgrade-check.yml). The three answers are public. Please leave out tool names, schemas and logs. An unchanged plan helps too.

[1,521 results across 13 client versions](https://github.com/noamn99/agent-reliability-lab/blob/bc92aa6f864f124f1a5eabdf7490d279ab357a17/README.md#matrix-results) · [Explore the report](https://noamn99.github.io/agent-reliability-lab/) · [Run locally](https://github.com/noamn99/agent-reliability-lab#try-it-offline)

### Reports and code reviews

- **FastMCP Python** · I [reported a mismatch between equivalent schemas](https://github.com/PrefectHQ/fastmcp/issues/7378) and [caught a regression](https://github.com/PrefectHQ/fastmcp/pull/7387#issuecomment-7716198853). The author [added tests](https://github.com/PrefectHQ/fastmcp/pull/7387#issuecomment-7722422911) before the fix was merged.
- **Pydantic Settings** · The author of a CLI fix [credited my review](https://github.com/pydantic/pydantic-settings/commit/ba29271f52afbd4c4d6bec40495a682325c7c601) for preserving numeric values in untyped lists.
- **Hugging Face Datasets** · I [reported a pandas round-trip issue](https://github.com/huggingface/datasets/issues/9356) and [caught double encoding](https://github.com/huggingface/datasets/pull/9357#discussion_r4926896738). The author [added a regression test](https://github.com/huggingface/datasets/pull/9357#discussion_r4933466966).
- **OpenAI Python SDK** · I [reported a stalled batch upload](https://github.com/openai/openai-python/issues/4415). Another contributor [reproduced it on asyncio and Trio](https://github.com/openai/openai-python/issues/4415#issuecomment-7725517585).

<details>
<summary>More experiments and proposed fixes</summary>

**What happens to `"007"` on the way to an MCP tool?**

I sent `{"v":"007"}` through four command-line clients. The tool accepts strings and integers, so losing the leading zeros still passes validation.

| Client | What the server received |
| --- | --- |
| [FastMCP TypeScript 1.19.0](https://noamn99.github.io/agent-reliability-lab/#r-fastmcp-ts-1_19_0-json-string-unions-integer-text-first) | `{"v":7}` |
| [FastMCP Python 4.2.9](https://noamn99.github.io/agent-reliability-lab/#r-fastmcp-4_2_9-json-string-unions-integer-text-first) | `{"v":"007"}` |
| [mcporter 0.18.0](https://noamn99.github.io/agent-reliability-lab/#r-mcporter-0_18_0-json-string-unions-integer-text-first) | `{"v":"007"}` |
| [MCP Inspector 2.19.0](https://noamn99.github.io/agent-reliability-lab/#r-inspector-2_19_0-json-string-unions-integer-text-first) | `{"v":"007"}` |

I [reported the conversion](https://github.com/PrefectHQ/fastmcp/issues/7386) and [proposed a fix](https://github.com/PrefectHQ/fastmcp/pull/7422). In a [local comparison of two source builds](https://github.com/noamn99/agent-reliability-lab/blob/main/validation/fastmcp-ts-7422.md), the patch improved the result from **79 to 93 matches in 99 cases**. All 79 previous matches held.

[See the agent-browser example](https://noamn99.github.io/agent-reliability-lab/agent-browser-headers.html) · [Pablo-aps tested the workaround in Chrome](https://github.com/vercel-labs/agent-browser/discussions/2990#discussioncomment-20426809)

Other proposed fixes cover [enum round trips in Pydantic Settings](https://github.com/pydantic/pydantic-settings/pull/1231), [Python dataclass schemas in Microsoft TypeChat](https://github.com/microsoft/TypeChat/pull/564) and [repeated arguments in mcporter](https://github.com/openclaw/mcporter/pull/554).

</details>
