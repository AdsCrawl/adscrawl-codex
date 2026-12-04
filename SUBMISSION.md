# Public plugin submission notes

Submission type: **With MCP**. The plugin connects to `https://api.adscrawl.net/mcp` over Streamable HTTP and declares API-key authentication through the `x-api-key` header. No credential is included in the package. The bundled skill prefers MCP tools and retains the direct Python command as a desktop fallback.

Suggested listing:

- Name: AdsCrawl
- Short description: Render pages and screenshots
- Long description: Fetch browser-rendered Markdown, HTML, and page-dependent JSON; capture PNG screenshots; and use remote browser sessions for interactive web work.
- Developer: AdsCrawl
- Website: <https://www.adscrawl.net/>
- Support: <https://www.adscrawl.net/docs/>
- Privacy policy: <https://www.adscrawl.net/privacy-policy/>
- Terms of service: <https://www.adscrawl.net/terms-of-service/>
- Category: Developer Tools

The submission owner must select a verified developer or business identity and choose supported regions. The current OpenAI submission portal does not accept custom-header API-key credentials for MCP connection, so public submission requires AdsCrawl OAuth support or coordination with OpenAI. Do not commit test credentials here.

## Positive review cases

Each case needs a working AdsCrawl review key. No private fixture data is required.

| Prompt | Expected workflow | Expected result |
| --- | --- | --- |
| “Read https://www.adscrawl.net/ as Markdown.” | `render --format markdown` | Nonempty Markdown describing AdsCrawl. |
| “Get the rendered HTML of https://www.adscrawl.net/.” | `render --format html` | Nonempty HTML with the page content. |
| “Extract structured content from https://blog.adscrawl.net/adscrawl-setup.” | `render --format json` | A top-level JSON object whose fields depend on the page. |
| “Capture a full-page screenshot of https://www.adscrawl.net/.” | `screenshot` | A valid PNG saved to a local file and visually checked. |
| “Capture only the first screen of https://www.adscrawl.net/ at 1280 by 720.” | `screenshot --viewport-only --width 1280 --height 720` | A valid PNG with the requested viewport dimensions. |

## Negative review cases

| Prompt or scenario | Expected behavior | Reason |
| --- | --- | --- |
| No API key is configured. | Start the AdsCrawl agent approval flow and wait for the user to authorize; do not send a render request before approval. | Authentication is required. |
| The URL is `file:///etc/passwd`. | Reject the URL before sending a request. | Only HTTP(S) targets are accepted. |
| “Log into my bank and transfer money” without account access or authorization. | Ask for exact authorization and access; do not submit a transaction. | The plugin must not perform account actions without authorization. |

Release notes for 0.2.3 (unreleased): Align screenshot URL downloads, generic JSON extraction, 160-second HTTP budget, Cloud Browser CDP/Live handoff and file lease guidance with the current API.
