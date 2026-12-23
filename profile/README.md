<img alt="KDPA LLC. Open-source tools for developers who work with AI agents." src="assets/kdpa-banner.jpg" width="100%">

<p>
<a href="https://github.com/kdpa-llc/local-skills-mcp"><img alt="Local Skills MCP" src="assets/local-skills-mcp.jpg" width="49%"></a>
<a href="https://github.com/kdpa-llc/mcp-compression-proxy"><img alt="MCP Compression Proxy" src="assets/mcp-compression-proxy.jpg" width="49%"></a>
<a href="https://github.com/kdpa-llc/agent-box"><img alt="Agent Box" src="assets/agent-box.jpg" width="49%"></a>
<a href="https://github.com/kdpa-llc/peers"><img alt="Peers" src="assets/peers.jpg" width="49%"></a>
<a href="https://github.com/kdpa-llc/t3-micro2"><img alt="T3 Micro Bridge" src="assets/t3-micro2.jpg" width="49%"></a>
</p>

## Projects

- **[Local Skills MCP](https://github.com/kdpa-llc/local-skills-mcp):** portable local skills for MCP-compatible agents and clients, with on-demand loading, validation, hot reload, multi-source discovery and trigger evaluation.
- **[MCP Compression Proxy](https://github.com/kdpa-llc/mcp-compression-proxy):** a local MCP gateway with progressive tool discovery, context-efficient schema access through its CLI or lazy-exposure mode, shaped results, large-output controls, and aggregation of local and remote MCP servers.
- **[Agent Box](https://github.com/kdpa-llc/agent-box):** a Linux desktop with a real Chromium, saved logins and a password vault for Claude Code, Codex and other coding agents. Agents drive the browser with Playwright. You watch in any browser and take over from your phone.
- **[Peers](https://github.com/kdpa-llc/peers), early:** a notes vault where any folder can have its own AI agent. The agent keeps the Markdown or Org pages current and asks when it needs a decision. It runs in one container on your computer and works from your phone.
- **[T3 Micro Bridge](https://github.com/kdpa-llc/t3-micro2), early:** a Work Louder Creator Micro 2 keypad for T3 Code on macOS. Six keys show the state of your threads and open them. The other keys, the knob and the joystick run T3 Code actions.

## Get started

Every project is on npm. Install the one you need:

```sh
npm install -g local-skills-mcp
npm install -g mcp-compression-proxy
npm install -g kdpa-agent-box      # then: agent-box setup
npm install -g peers-vault         # then: peers up ~/"Peers Vault" --demo
npm install -g t3-micro2           # then: t3-micro2 setup
```

Each project's README covers the rest of the setup.

## How the projects are built

The projects are built through specification and AI agent orchestration. A maintainer sets the problem, design, constraints and acceptance bar. AI agents implement and test in scoped steps, and a maintainer reviews and accepts the result.

- Problems, constraints, contracts, tradeoffs and limits are written down.
- Deterministic checks are combined with adversarial or model-based evaluation where it fits.
- Each project documents its security and execution limits. Early projects are labeled early, not presented as production-ready.

Every project uses the MIT License. Read its README and security notes before you use it with systems or data you care about.

## Contact

[Rafael Konrath Damaceno](https://github.com/moscaverd) is one of the founders of KDPA LLC and one of the active contributors to its repositories.

For questions about a project, open an issue in its repository.
