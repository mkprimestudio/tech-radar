# Tech Radar

A daily log of tech news and tools worth knowing about, kept by [Mohamed Kamal](https://github.com/mkprimestudio).

Three to five entries a day, newest first: a release, a platform change that breaks things, or a tool worth a look. Each entry links to the original source and was checked there before it went in. No copied text, no numbers I did not read on the source, no sponsor links.

The one exception is the small "From the maintainer" note at the bottom.

---

## 2026-12-14

- **[Microsoft Freehand](https://github.com/microsoft/FreeHand)** — Microsoft's open-source agent harness, built on the claim that preset workflows help weaker models and hold back frontier ones. It ships one `bash` tool, a prompt of about 200 words, and lets the model manage its own context. It is alpha and has no sandbox, so commands run with your permissions and nothing asks first; the README says to use a container or VM for code you do not trust. MIT licensed.

- **[Context Mode](https://github.com/mksglu/context-mode)** — A local plugin for coding agents that keeps tool output out of the context window: output goes to a sandbox and is searched with SQLite FTS5 instead of sitting in the conversation. It covers Claude Code, Codex, Gemini CLI, Copilot CLI and several other agents, and the author says it collects no telemetry. Worth knowing before you install: the licence is Elastic 2.0, which is source-available, not OSI open source.

- **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** — A coding-agent skill that audits a repository in phases with sub-agents that try to reproduce findings in a sandbox, then re-checks each change in CI against that baseline. The README is unusually honest about limits: a medium repository takes about 1 to 2.5 hours and 17 to 51 dollars at medium effort, findings are leads from reading the code rather than proof, and two runs find different defects. MIT licensed.

- **[Android 18 Beta 1](https://developer.android.com/about/versions/18/behavior-changes-18)** — One change that will bite apps opening web content: if you target Android 18 (`targetSdkVersion 38`), WebView now blocks `content://` URIs by default, because `getAllowContentAccess()` flips from true to false. Loading a content URI, or embedding one in HTML, fails with `ERR_ACCESS_DENIED` until the app calls `setAllowContentAccess(true)` itself. The same target level is also set to turn down the legacy Camera1 API.

---

## From the maintainer

I build [Piclabs](https://piclabs.app), a set of browser tools that run on your device instead of a server. No relation to the entries above.

## License

MIT. See [LICENSE](LICENSE).
