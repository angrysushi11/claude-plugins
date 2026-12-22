# Will This Ever Work plugins for Claude

Five Claude plugins by Dasha Antonova (DoubleDash). Each folder under `plugins/` is a separate plugin with its own README, license and manifest at `.claude-plugin/plugin.json`.

| Plugin | Name | Version | What it does |
| --- | --- | --- | --- |
| [ASO Keyword Sorter](plugins/aso-keyword-intent) | `aso-keyword-intent` | 0.1.4 | Sort keyword lists into App Store candidates, content topics and keywords to drop. |
| [Job Interview Story Coach](plugins/interview-story-coach) | `interview-story-coach` | 0.1.2 | Build truthful interview stories from a job description and practise role-specific interviews. |
| [Make My Product Clear](plugins/make-my-product-clear) | `make-my-product-clear` | 0.1.4 | Rewrite existing product pages, app listings, and product descriptions so customers see why the product matters and what to do next. |
| [App Growth Calculator](plugins/app-growth-calculator) | `app-growth-calculator` | 0.1.4 | Test whether a subscription app's paid growth pays back, what input must improve, and whether cash can cover the wait; retrieve scoped Meta acquisition references. |
| [App Review Intel](plugins/review-intelligence) | `review-intelligence` | 0.4.0 | Analyze supplied review text, trace findings to review IDs and decide what to improve or test. |

These are repository versions. The Claude Directory may serve earlier releases while it reviews updates. App Growth Calculator includes a remote MCP connector. The other four marketplace packages contain instructions only. App Review Intel 0.4.0 removes live retrieval. Paste review text or selected rows from an export to start.

## Install in Claude Code

```
claude plugin marketplace add angrysushi11/claude-plugins
claude plugin install review-intelligence@doubledash
```

Support: support@willthiseverwork.com

## ASO Keyword Sorter source and CSV checks

These optional utilities are for maintainers and local use. The published plugin uses the [Markdown rubric](plugins/aso-keyword-intent/skills/aso-keyword-intent/references/prompt-v4.md) and checks its own table.

### Rubric provenance

The [locked v4 rubric](https://github.com/angrysushi11/claude-plugins/blob/6c549cc44745b8e91004a30d1eba5fc44c95ce75/plugins/aso-keyword-intent/skills/aso-keyword-intent/references/prompt-v4.rtf) has SHA-256 `9665daac77ed767134e67aa74384a481ed13642383fbb34b7877f045108bffb7`. The [archived copy](tools/aso-keyword-intent/prompt-v4.rtf) adds one trailing newline. Before updating the package, run `shasum -a 256 prompt-v4.rtf` from `tools/aso-keyword-intent/` and verify the archived copy against `3833b8de60812f4c961dde89cf1c56fe3e64d5c00eefcc969413ad58cc71f9f0`.

### CSV checks

Run these checks from `tools/aso-keyword-intent/` with Python 3. The input must have a `Keyword` or `keyword` header. The first command prints only the keyword column. The second checks the output header and field counts.

```sh
python3 prepare_input.py < input.csv
python3 validate_output.py output.csv
```
