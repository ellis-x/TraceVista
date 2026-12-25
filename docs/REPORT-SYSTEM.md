# TraceVista system details for the technical report

The six examples in Table 1 are [complete viewer exports](https://github.com/Superone77/TraceVista-examples/tree/a64edca48b7735ddf4535d279a687bae58a51eed/examples). The [example lock](../examples.lock.json) identifies the files by revision and SHA-256. Opening an export, navigating the graph, and inspecting evidence require no model calls.

## What the viewer reads

Each `.agent-state.json` contains one `coding-agent-state-trajectory` object (version 1). The [authoring guide](../skills/tracevista-skill/references/state-graph.md) describes the fields, the [compiler](../skills/tracevista-skill/scripts/build_state_graph.py) checks the submitted analysis, and the [viewer](../viewer/src/trajectory/model.ts) parses the export.

| Field | Role |
|---|---|
| `timeline.timeline`, `timeline.sources` | Ordered source events, IDs, actors, text, and any embedded source files. |
| `actions`, `branches`, `states` | Actions cite event IDs. Each action names a work phase (`branch`) and a state. States carry snapshots and optional measurements. |
| `transitions`, `states[].lineage`, `links` | Execution changes, version ancestry, and relationships between actions. The comparison state for a measurement can differ from a version's parent. |
| `journey`, `ladder` on individual nodes | Run overview and progressively more detailed descriptions. |
| `coverage`, `excluded` | Accounting for classified and excluded records. |

In the PostTrainBench example, S10 restores S5 and compares its verification run with S9. E830 records **5/30** for checkpoint 840. E852 records **7/30** for the restored average after the switch at E839. The relative improvement of 40% amounts to two more correct answers on the same 30 problems in separate passes. The agent only saw the second result after it had switched models.

## Which models were used?

Table 1 names the agents that performed the original tasks. A separate agent running the skill prepared the annotations. The table below lists the models used for those preparation steps. Readers can choose a different model for chat.

| Example | Recorded model ID | Work covered by the record |
|---|---|---|
| PostTrainBench | `gpt-6-astra` | Main conversion session, including annotation and assembly |
| InferenceBench | `gpt-6-astra` | Dedicated example preparation task |
| SWE-rebench | `gpt-6-astra` | Dedicated example preparation task |
| LiteResearcher | `gpt-6.1-sol` | Source adaptation and annotation |
| Pi Agent | `gpt-6-astra` | Reading-layer refresh of an existing export |
| Garden animation | `gpt-6-astra` | Preparation of the published excerpt |

The PostTrainBench dialogue screenshot shows `gpt-6.1-sol` with Smart Context. Its question was “Why was checkpoint 840 replaced by soup_last3?” The screenshot does not establish the model used in the separate conventional chat comparison.

## Usage and cost

These are cumulative token counters from two dedicated preparation sessions using Codex with `gpt-6-astra`. Each includes selecting the example, inspecting records, preparing annotations and validating the export. Repeated context is counted at each request. The cached column is a subset of input. The counts exclude the original agent run, the coordinating session and subsequent viewer questions.

| Preparation task | Input | Of which cached | Uncached input | Output |
|---|---:|---:|---:|---:|
| InferenceBench | 6,898,757 | 6,630,144 | 268,613 | 25,095 |
| SWE-rebench | 6,132,402 | 5,935,616 | 196,786 | 23,075 |

No separate invoice for these conversions was recorded. For rates per million tokens, multiply each of uncached input, cached input and output by its applicable rate, sum, and divide by one million. The counts describe the original preparation workflow. A conversion of an already selected trace can have a different cost.

For a separate Pi trajectory question (“Why did the agent return to V2?”), a single direct-context Claude Code request using `claude-sonnet-5` reported USD 0.827682. It recorded 136,936 cache-write tokens, 2 other input tokens, and 404 output tokens. This is the client's reported cost for one question. It does not price the two-call PostTrainBench example or the original optimization run.

## Data sent to providers

- **Conversion.** Local extraction and compilation run without a model API. When the authoring agent uses a remote model, its provider can receive the records, file contents and tool outputs the agent reads. Review the input before conversion.
- **Viewing.** The standalone browser viewer reads imports locally. Exports can contain source text and attachments. Inspect the complete JSON before sharing it.
- **Dialogue.** The browser sends the question and selected context to the configured endpoint. Smart Context sends summaries and an event directory first, then the requested records after checking identifiers and the input budget. Direct modes can send substantially more text, including a full trajectory. See [context modes](VIEWER.md#smart-context) and [storage and provider behavior](../SECURITY.md). Original text can contain sensitive data.

## Scope of the examples

All six demonstrations follow a single task agent. Evaluator or system records do not constitute a second collaborating agent. The [multi-agent input guide](../skills/tracevista-skill/references/multi-agent.md) explains how to preserve distinct actors, sessions, and review links. Table 1 does not demonstrate collaborative multi-agent analysis.
