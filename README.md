# Between the Lines

You can start building a project in Codex and pick up where you left off in Claude. But how much of what you originally asked for survives that transition?

You can ask the agent to write a Markdown file summarizing its work, but that summary is itself an interpretation of your requirements. It can give more weight to the agent’s implementation decisions than to your original intent. With every subsequent handoff, these discrepancies can compound.

Between the Lines is a Codex plugin that captures developer intent from prompts through turn-based hooks and preserves it in code comments and a repository-wide intent map. An MCP server allows future agents to retrieve the intent behind individual functions or find functions by describing their behavior.

## Install the Codex plugin

Open a Git checkout and run these commands. The plugin requires Python 3.10 or later on your path. We tested the install on Windows with Codex CLI 0.172.0.

```sh
codex plugin marketplace add rohanmenon1/between-the-lines@marketplace
codex plugin add between-the-lines@between-the-lines
```

Review the plugin’s hooks in Codex, then give it a Python task as you normally would. If your CLI supports only `codex plugin marketplace`, install **between-the-lines** from the Codex plugin directory after adding the marketplace. The [0.4.1 release](https://github.com/rohanmenon1/between-the-lines/releases/tag/codex-v0.4.1) also includes a ZIP and checksum.

## What happens during an edit?

At the end of a supported edit, Codex can propose one comment for a function it changed. The preview shows the source diff, the part of your request that supports the comment, and the record it plans to write to `intent.json`. If the explanation is accurate, reply with the `Apply` command shown in the preview. The plugin checks that the source still matches what you reviewed, then writes the comment and the record. You can commit both with the code.

Search runs locally over approved explanations and returns a source location for each match.

Each record also includes a fingerprint of the function’s abstract syntax tree (AST). If the function changes, the plugin withholds the old explanation until someone reviews it again. A matching fingerprint tells you the function’s definition still matches the reviewed version. A change in a dependency can still affect its behavior. See the [plugin documentation](https://github.com/rohanmenon1/between-the-lines/tree/marketplace) for supported calls and file layouts.

## Use the VS Code extension

The **VS Code extension** in this branch supports Python and Java on Windows x64. It has its own version and settings. The Codex plugin uses the active Codex model to write comments. The extension lets you choose a local model or a compatible API.

1. Install the 0.4.2 Windows VSIX through **Extensions: Install from VSIX**. Open a trusted project and select **between-the-lines** in the sidebar.
2. Choose **Download local model** or **Use another model**. The default local model is Qwen3.5 2B Q4_K_M, a separate 1.28 GB download. The VSIX includes the Python runtime and parsers.
3. Once the model is ready, select **Connect Codex** and review the commands in Codex’s `/hooks` screen. To review a file manually, choose **Analyze current file** instead.

The extension can insert comments automatically after a connected turn. Use **Automatically comment on connected-agent edits** to pause that behavior. To see where an explanation came from, open the file and choose **Review recorded context**. You can inspect the original prompt alongside the generated wording and undo an inserted batch in the editor.

With local inference, the extension keeps captured prompts, code, and annotation history on your computer. If you select a custom endpoint, it receives the prompt and changed code. VS Code stores the API key in its secret storage. Your coding agent uses its own provider settings.

The extension checks Python ASTs and Java syntax before inserting comments. A comment can pass those checks and still give the wrong reason for an edit. The [verification notes](https://github.com/rohanmenon1/between-the-lines/blob/codex-v0.4.1/docs/verification.md) describe the tests and observed failures. The [0.4.2 release notes](https://github.com/rohanmenon1/between-the-lines/blob/codex-v0.4.1/docs/release-0.4.2.md) cover upgrades and the limits of that beta.

## Work on the project

The [Codex plugin source](codex/) includes the hooks, intent search, and installation tests. Plugin releases use tags such as `codex-v0.4.1`. CI installs and tests the package on Windows before publishing the ZIP and updating the public marketplace.

The separate `codex-plugin/` directory contains templates for the Windows runtime bundle.

For the VS Code extension, start with [the architecture](https://github.com/rohanmenon1/between-the-lines/blob/codex-v0.4.1/docs/architecture.md). The extension lives in `src/`, the Python worker in `worker/`, and the build and test scripts in `scripts/`. The [Windows build instructions](https://github.com/rohanmenon1/between-the-lines/blob/46382806f78e0af61a3ebce8a6199c41a4d63c8f/README.md#develop-on-windows) list the pinned dependencies and packaging commands.

The project began as a Gradio app for the Build Small hackathon. You can still [try that demo on Hugging Face](https://huggingface.co/spaces/coolbeanz79/between-the-lines) or [read the original submission](https://github.com/rohanmenon1/between-the-lines/tree/build-small).

Code is distributed under the [MIT license](LICENSE). Bundled dependencies and model weights have their own [license notices](THIRD_PARTY_NOTICES.txt).
