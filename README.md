# AdsCrawl for Codex

AdsCrawl adds browser-rendered page reading, screenshots, and remote browser sessions to Codex. The plugin connects to the hosted AdsCrawl MCP server and also bundles a Python 3.9+ fallback command. It never bundles credentials.

## Features

- Render a URL as Markdown, HTML, or extracted JSON.
- Capture a full-page or viewport PNG via the screenshot JSON response and a credential-free image GET.
- Select a managed country route and navigation wait strategy.
- Use temporary CDP sessions or persistent Cloud Browser CDP + Live handoff through your project’s browser automation library.

## Requirements

Create an [AdsCrawl account](https://app.adscrawl.net/register/) and connect the MCP server when Codex prompts during plugin setup. Enter the API key only in the host's secure connection prompt; the plugin declares the required `x-api-key` header without storing a credential in its files. Requests can consume AdsCrawl credits. Python 3.9+ is required only for the fallback command.

Current Codex desktop builds that use the compatibility manifest read the key from the `ADSCRAWL_API_KEY` environment variable. Set it before starting Codex, then start a new task after installing or upgrading the plugin. Newer hosts use the portable MCP authentication declaration in `mcp.json` and can collect the key through their connection UI.

## Install from the repository marketplace

The working tree prepares **0.2.3**. It is not a published marketplace release yet. To test this revision, add this local checkout as the marketplace using the local command below. Remote installation receives the version currently committed upstream.

Install the plugin from this public GitHub repository:

```bash
codex plugin marketplace add AdsCrawl/adscrawl-codex
codex plugin add adscrawl@adscrawl
```

Start a new Codex task after installation so the bundled skill is loaded. You can also add the local checkout as a marketplace while developing:

```bash
codex plugin marketplace add /path/to/adscrawl-codex
codex plugin add adscrawl@adscrawl
```

After updating an existing installation, run:

```bash
codex plugin marketplace upgrade adscrawl
codex plugin add adscrawl@adscrawl
```

The hosted MCP server is the primary integration. If MCP is unavailable and you are working from a repository checkout, connect the fallback command separately:

```bash
python3 plugins/adscrawl/scripts/adscrawl.py auth
```

The fallback command asks for your account email and a project name, then prints a link for you to approve. It never asks for your password or prints the resulting API key.

## Direct command

The skill invokes `plugins/adscrawl/scripts/adscrawl.py`. You can run it directly:

```bash
python3 plugins/adscrawl/scripts/adscrawl.py render \
  --url 'https://www.adscrawl.net/' --format markdown --output page.md

python3 plugins/adscrawl/scripts/adscrawl.py screenshot \
  --url 'https://www.adscrawl.net/' --output page.png
```

Run `python3 plugins/adscrawl/scripts/adscrawl.py <command> --help` for the available options. API failures are not retried automatically.

## Development

```bash
python3 -m unittest discover -s tests -v
```

The tests use an in-process fake response and do not call AdsCrawl or consume credits. `plugins/adscrawl/` is the portable Agent Plugins package used for ZIP submission. `plugins/adscrawl-codex/` is the current Codex Git Marketplace compatibility package; it omits the portable root manifest so Codex loads its custom-header MCP configuration. The marketplace catalog is at `.agents/plugins/marketplace.json`.

### API contract update in 0.2.3

Screenshot requests parse the JSON URL response and download PNG without forwarding the API key. JSON extraction accepts any top-level object; `article` is a deprecated alias and does not promise fixed article fields. The default HTTP budget is 160 seconds. Persistent browser guidance uses Create → Start, nullable CDP links, owner-authenticated Live handoff, connection-bound file leases, and Stop followed by confirmation of `stopped`.

Keep both plugin packages identical for shared scripts and skills. After publishing, upgrade the marketplace and reinstall using the commands above, then start a new task and check that the loaded skill path contains `0.2.3`. Do not edit installed cache files to simulate an upgrade.

## Public directory status

The Git marketplace makes the plugin installable from this repository. A listing in the universal ChatGPT/Codex Plugins Directory requires a separate [OpenAI submission and review](https://developers.openai.com/plugins/deploy/submission).

## License

MIT. See [LICENSE](./LICENSE).
