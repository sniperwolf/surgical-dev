<p align="center">
  <img src="assets/logo.png" width="337" alt="surgical-dev logo"/>
</p>

<h1 align="center">surgical-dev</h1>

<p align="center">
  <strong>Keep code changes focused and ask for evidence that they work.</strong>
</p>

<p align="center">
  <a href="https://github.com/sniperwolf/surgical-dev/stargazers"><img src="https://img.shields.io/github/stars/sniperwolf/surgical-dev?style=flat&color=yellow" alt="Stars"></a>
  <a href="https://github.com/sniperwolf/surgical-dev/commits/main"><img src="https://img.shields.io/github/last-commit/sniperwolf/surgical-dev?style=flat" alt="Last Commit"></a>
  <a href="https://github.com/sniperwolf/surgical-dev/issues"><img src="https://img.shields.io/github/issues/sniperwolf/surgical-dev?style=flat&color=brightgreen" alt="Issues"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/sniperwolf/surgical-dev?style=flat&color=blue" alt="License"></a>
  <a href="https://geminicli.com"><img src="https://img.shields.io/badge/Gemini%20CLI-Extension-orange?style=flat" alt="Gemini CLI"></a>
</p>

<p align="center">
  <a href="#installation">Install</a> •
  <a href="#try-a-review">Try a review</a> •
  <a href="#audit-a-plan">Audit a plan</a> •
  <a href="#local-development">Local development</a>
</p>

---

**surgical-dev** gives Gemini CLI a set of coding guidelines, a plan audit command and a reviewer. Use it to catch unrelated edits and missing regression tests before you merge a change. The prompts guide the model. You still decide which changes to accept and run the tests.

> **Compatibility**
>
> Google is [replacing Gemini CLI with Antigravity](https://geminicli.com/). This extension targets existing Gemini CLI installations. For a move to Antigravity, see [Google's migration guide](https://antigravity.google/docs/cli/gcli-migration/). Compatibility with Antigravity has not been tested.

## Installation

With Git and Gemini CLI available, run these commands in your terminal. Review the installation prompt before accepting.

```bash
gemini extensions install https://github.com/sniperwolf/surgical-dev
gemini extensions list
```

Look for `surgical-dev` and its version in the list. Start a new Gemini CLI session in your project and use `/extensions list` to check that the extension is enabled.

### Updating an existing installation

Run `gemini extensions update surgical-dev` in your terminal. The v1.0.2 release still displayed `1.0.0` in its manifest. Starting with v1.0.3, the displayed version matches the release number.

If the list shows the old name `surgical-dev-extension` from v1.0.0 or v1.0.1, uninstall that copy with `gemini extensions uninstall surgical-dev-extension` before installing `surgical-dev`.

## Try a review

In an interactive Gemini CLI session, use `/agents` to check that `surgical-reviewer` is available. Start your prompt with the [subagent's name](https://geminicli.com/docs/core/subagents/). This example works without a checkout of the sample code.

```text
@surgical-reviewer Review only the example below. Do not edit files or run commands.
The task was to accept free orders. No tests were run.

-const valid = total > 0;
-const currency = 'EUR';
+const valid = total >= 0;
+const currency = "EUR";
```

A useful review should keep the change to `>=`, flag the unrelated quote change and ask for tests that accept zero and reject negative totals. For a real review, include the requested behavior, the diff and the tests you ran.

## Audit a plan

Ask Gemini to propose a fix before editing any files. Once the plan appears, run the following command in the same session.

```text
/surgical:audit
```

The [command](commands/surgical/audit.toml) asks Gemini to check the plan for assumptions, extra work and missing verification. Look for `STOP`, `WARN` or `PASS` in the response.

The extension also loads [GEMINI.md](GEMINI.md) as context. For more detailed guidance, check `/skills list` and ask Gemini to use the [surgical-standards](skills/surgical-standards/SKILL.md) skill.

## Local development

From a local checkout, validate the extension and link it to Gemini CLI. Use a single installation of `surgical-dev` at a time.

```bash
gemini extensions validate .
gemini extensions link .
gemini extensions list
```

Start a fresh session to try your changes. Remove the link with `gemini extensions uninstall surgical-dev`.

For releases, set `version` in [gemini-extension.json](gemini-extension.json) to `X.Y.Z` and tag the same commit as `vX.Y.Z`. CI checks the version on pull requests and pushes to `main`, and compares each pushed tag with the manifest.

---

Inspired by [Andrej Karpathy's observations on coding assistants](https://x.com/karpathy/status/2015883857489522876).

**License**

MIT © 2026 Fabrizio Fallico ([me@fabriziofallico.com](mailto:me@fabriziofallico.com))
