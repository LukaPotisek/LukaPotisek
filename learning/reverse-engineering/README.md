# AI-assisted reverse engineering — learning hub

A curated collection of public resources and a practical roadmap for understanding software and independently implementing useful features.

## Start here

- [Reverse Engineer Anything — REA](https://github.com/morluto/rea) — MCP server and CLI for coding agents.
- [Official installation guide](https://rea.tools/get-started/)
- [First investigation](https://rea.tools/first-investigation/)
- [REA guides](https://rea.tools/guides/)
- [REA case studies](https://rea.tools/showcase/)
- [REA agent skill](https://skills.sh/morluto/rea/reverse-engineer-anything)
- [Awesome REA](https://github.com/AIshihzong/awesome-reverse-engineer-anything) — community examples and evidence checks.
- [Awesome reverse engineering](https://github.com/morluto/awesome-reverse-engineering)
- [GitHub reverse-engineer-anything topic](https://github.com/topics/reverse-engineer-anything)

## Tools

| Tool | Purpose |
| --- | --- |
| [Chrome DevTools](https://developer.chrome.com/docs/devtools/) | Web UI, JavaScript and authorized network inspection |
| [Playwright](https://playwright.dev/) | Browser automation and functional tests |
| [ILSpy](https://github.com/icsharpcode/ILSpy) | .NET analysis |
| [JADX](https://github.com/skylot/jadx) | Android application analysis |
| [Ghidra](https://github.com/NationalSecurityAgency/ghidra) | Native binary analysis |
| [Wireshark](https://www.wireshark.org/) | Authorized network traffic analysis |
| [x64dbg](https://github.com/x64dbg/x64dbg) | Windows debugging |
| [Frida](https://frida.re/) | Dynamic analysis in authorized environments |
| [FFmpeg](https://ffmpeg.org/) | Independent multimedia implementations |

## Windows setup

Start on a personal development machine in a separate workspace. Review official documentation, package provenance, permissions and setup changes before running any installer. With Node.js installed, check:

```powershell
node -v
npm -v
```

The documented REA setup command is:

```powershell
npx rea-agents setup
```

Select the coding agent, review the plan, approve only intended changes and restart the agent. Verify the integration using the official first investigation. Do not install untrusted skills or execute unknown samples on the main machine.

## Learning roadmap

### Week 1 — Web fundamentals
- [ ] HTML, CSS, JavaScript and DOM
- [ ] HTTP, JSON, REST, frontend versus backend
- [ ] DevTools on a self-owned local demo
- [ ] Rebuild one UI interaction with original code

### Week 2 — AI-assisted analysis
- [ ] Install and verify REA in a sandbox
- [ ] Complete the official first investigation
- [ ] Separate observed evidence from assumptions
- [ ] Reimplement a small feature and test input/output parity

### Weeks 3–4 — Desktop and Android
- [ ] Learn Electron, .NET and APK structures
- [ ] Analyze self-built or explicitly authorized samples
- [ ] Learn static versus dynamic analysis
- [ ] Document a file format or simple algorithm and implement an independent reader

### Month 2 onward — Native analysis
- [ ] Learn basic C, assembly, processes and memory
- [ ] Practice Ghidra on a small self-compiled program
- [ ] Compare decompiler output against the original source
- [ ] Use tests to validate independent implementations

These time ranges are suggestions, not mastery guarantees.

## Suggested Codex / Claude Code prompt

```text
Set up an isolated AI-assisted reverse engineering learning workspace on Windows.
Use the official REA repository and documentation.
Inspect existing Node.js, npm and MCP configuration; present changes for approval.
Preserve existing projects and configuration. Verify REA on a self-built demo.
Teach me to understand architecture, UI behavior, algorithms, and file formats.
Separate observations, assumptions and unknowns. Independently implement one
feature using original code or compatible open-source components, then test it.
Use authorized targets only. Do not bypass authentication, subscriptions, DRM,
license enforcement or other access controls. Do not access private server code,
credentials or other people's data.
```

## Repeatable development workflow

1. Choose one useful feature.
2. Check permission and license scope.
3. Observe behavior using authorized inputs and outputs.
4. Identify public documentation and compatible open-source components.
5. Write an evidence-based feature specification.
6. Implement independently with a coding agent.
7. Test edge cases and compare observed behavior.
8. Record sources, licenses, limitations and remaining unknowns.

Examples: local video editing effects, audio analysis, production dashboards, game mechanics and web UI interactions.

## Important limits

Reverse engineering does not automatically recover original source code, private backend logic, proprietary cloud models or datasets. An independent alternative may still require computing resources, hosting, public API fees or original training data. Respect software licenses, intellectual property, privacy and authorization. Learn with your own applications, open-source software, or explicitly authorized practice targets.

Last curated: 2026-12-16. External links and setup instructions may change.
