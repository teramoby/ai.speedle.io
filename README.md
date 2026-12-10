# Speedle for AI

Standalone public exploration website: https://ai.speedle.io

The site has two parts. **Use AI to manage access** covers the open-source
Speedle policy modeler skill, the Speedle MCP launch preview and an AI-based
risk-detection approach being built; risk detection is not presented as a
shipped feature and never grants access that policy denies. **Control what AI can access** shows policy patterns across
the AI lifecycle: model training, deployment, operations and inference,
agents, MCP tool calls and agent-to-agent calls. These are solution
patterns on the Speedle policy engine, not shipped platform integrations.
The home page gives one sentence and one representative rule per area. The full
SPDL examples, the longer explanations and the target AI risk-detection flow are
on `/patterns/` in English and `/zh/patterns/` in Chinese, linked from the home
page. Every SPDL example on the patterns pages is parsed and evaluated with the
Speedle file store (`eval.NewFromFile`) before it is published; keep each SPDL
block byte-identical to what was tested. The Chinese patterns page retains the
same seven SPDL blocks, including their English comments. The zero standing
privileges sample runs from `samples/zsp/` and the delegated agent sample from
`samples/delegation/`; neither is part of the sitemap.

The policy modeler is an open-source Agent Skill for any agent that supports
the Agent Skills format. It lives in `skills/speedle-policy-modeler/` and turns a
handbook or regulation into SPDL, a design document and executable test cases.
`examples/en/` and `examples/zh/` record two synthetic runs, each validated with
`spctl check` and 37 authorization cases against a local PMS and ADS.

Ask your agent to install the skill from its [GitHub directory](https://github.com/teramoby/ai.speedle.io/tree/main/skills/speedle-policy-modeler).
The [skill README](skills/speedle-policy-modeler/README.md) documents direct
installation, prerequisites and usage for Claude Code and Codex.
For a generic install, copy the skill folder into the agent's skills directory.
The home page provides Claude Code and Codex install/use examples. OpenAI's
official [Build skills documentation](https://learn.chatgpt.com/docs/build-skills)
documents Codex's `$HOME/.agents/skills` directory and `$` skill invocation.

## Install in Claude Code

Claude Code and Node.js 22 or later are required. Add this repository as a
marketplace, then install the `speedle` plugin:

```sh
claude plugin marketplace add teramoby/ai.speedle.io
claude plugin install speedle@speedle
```

In Claude Code, configure the plugin:

```text
/plugin configure speedle@speedle
```

Set the ADS endpoint (default `http://127.0.0.1:6734`) and service name. Set a
bearer token only when the ADS requires one; the token is sensitive
configuration and is stored in secure storage. The plugin provides the
`/speedle:speedle-policy-modeler` skill and the `plugin:speedle:check` MCP
server. The check server runs `npx -y @speedle/mcp@0.2.1 check` and exposes
only `is_allowed` by default.

Policy management is a separate opt-in plugin:

```sh
claude plugin install speedle-manage@speedle
```

Configure it with `/plugin configure speedle-manage@speedle`. It provides only
the `plugin:speedle-manage:manage` MCP server and runs
`npx -y @speedle/mcp@0.2.1 manage`. Its PMS endpoint defaults to
`http://127.0.0.1:6733`; select the `speedle-cloud` backend explicitly when
using Speedle Cloud. Its token is also sensitive configuration. **Never grant
`manage` mode to an agent that is itself governed by the policies in that
Speedle service.** Use this plugin only for human-supervised policy authoring.

Third-party marketplaces do not auto-update by default. Refresh the marketplace
and update the installed plugin:

```sh
claude plugin marketplace update speedle
claude plugin update speedle@speedle
```

Use `claude plugin update speedle-manage@speedle` to update the management
plugin after refreshing the marketplace.

The interactive example uses simplified
browser-local policy rules and does not simulate AI risk detection. It is
not a Speedle engine, MCP integration, RAG adapter, or production service.
The Speedle MCP section is a launch preview. `@speedle/mcp` is published on
npm. The install and client configuration snippets match the speedle-mcp
README: `npm install @speedle/mcp`, `npx @speedle/mcp check` and
`npx @speedle/mcp manage`. `@speedle/sdk` is published on npm:
`npm install @speedle/sdk`.
Speedle AI uses white backgrounds with light-purple accents; the header,
Products navigation, sphere favicons and footer follow the shared three-site
format of speedle.io.

## SEO and GEO

`sitemap.xml`, `robots.txt`, `llms.txt` and `llms-full.txt` at the root are
hand-maintained; there is no generator. The sitemap and both home pages declare
`hreflang` alternates for `en`, `zh-CN` and `x-default`. The complete Chinese
site is at `/zh/` and `/zh/patterns/`. Every factual claim in these files must
already be true on the page: `@speedle/mcp` and `@speedle/sdk` are published
on npm, Speedle Cloud is in public beta, and AI risk detection is not shipped.

`node scripts/check-seo.mjs` verifies that the sitemap and `llms` link targets
resolve to files and anchors in this repository, that each sitemap entry's
`hreflang` entries match its page, that every page's JSON-LD blocks parse and
cover Organization, WebSite and SoftwareApplication, and that no page has a
visible FAQ section or FAQPage data. It also checks the language-switch links,
Chinese metadata and diagram labels, Cloudflare Web Analytics on every page, the
shared header and footer, and byte-identical SPDL blocks on the patterns pages,
including comments. For `llms.txt` and `llms-full.txt` it checks every external
link for a direct 200 without a redirect, and keeps the canonical Speedle
definition and the status claims (SDK version, npm, risk detection, example
results) in sync with the page copy. No dependencies; the link check needs
network access.

Every public page loads the cookieless Cloudflare Web Analytics beacon before
`</body>`; the site has no signed-in pages or API responses.

## Preview

Run `python3 -m http.server 8765 --bind 127.0.0.1` in this directory.
Open http://127.0.0.1:8765. There are no dependencies or build steps.

## Publish

GitHub Pages publishes the root of main. Commit and push static files to update.
CNAME binds ai.speedle.io; .nojekyll disables Jekyll.

DNS: DNS-only CNAME ai → teramoby.github.io.
GitHub Pages handles the custom-domain certificate and HTTPS enforcement.
Engine site: https://engine.speedle.io (speedle.io redirects there), managed in
teramoby/speedle-plus.

## Brand provenance

Original bird artwork, without raster modification, from teramoby/speedle-plus:

- docs/images/Speedle+ Horizontal-01.png → assets/speedle-plus.png
- docs/img/speedle/Speedle_logo_home_bold.svg → assets/speedle-logo-header.svg
- docs/img/speedle/Speedle_logo_about.svg → assets/speedle-mark.svg
- docs/img/speedle/Speedle_logo_w.svg → assets/speedle-logo-footer.svg
- docs/img/speedle/Speedle_logo_home_bold.svg → assets/speedle-mark-ai.svg,
  colours changed only (wordmark #fff → #182034, sphere #ff9a45 → #8b5cf6)

favicon.svg uses the sphere paths from assets/speedle-mark-ai.svg without path
edits, coloured #8b5cf6 on a transparent background, with the shared v13
favicon treatment: no dark outline, and the sphere's own strokes scaled up
(outer polygon ×2.0, inner lines ×2.2) so the mark stays legible at 16 px. The
viewBox is the shared 115-unit sphere box used by the Engine and Cloud
favicons. favicon.ico contains PNG renders of that SVG at 16, 32 and 48 px;
apple-touch-icon.png is 180×180 with the sphere on white and 20 px visible
padding. The Products menu uses the same sphere paths in Engine orange
(#ff9a45), Cloud blue (#4da3ff) and AI purple (#8b5cf6).

assets/og-image.png is the 1200×630 share image: the Speedle | AI lock-up and
page headline on the site's white and light-purple background. Its text repeats
page copy; it adds no claims.

The email, Google Groups, GitHub and Discord SVGs are the speedle.io footer icons recoloured
from white to AI ink (#182034), without path edits. The Google Groups icon is
from Google Material Icons; its notice and Apache 2.0 license are included in
assets/Google-Groups-NOTICE.txt and assets/Material-Icons-LICENSE.txt.
The X logo comes from the [X Brand Toolkit](https://about.x.com/en/who-we-are/brand-toolkit)
and uses the black variant for the light footer.

Speedle continues Oracle Speedle and is maintained by the original developers.
Speedle is licensed under UPL 1.0. Contact: contact@speedle.io.

To report a security issue, see [SECURITY.md](SECURITY.md).

## Pull request review

ReviewBot reviews pull requests in this repository. It reads the diff and does
not run site code. A collaborator with write access can request a review by
commenting on the pull request:

```text
@reviewbot review
@reviewbot recheck
@reviewbot explain why does this hreflang alternate point at the English URL?
```

A bare `@reviewbot` mention means `review`. `check` means `recheck`. See
[.github/REVIEWBOT.md](.github/REVIEWBOT.md) for the commands.

## Contributing

Contributions are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).

## Shared language preference

An explicit language selection uses a session-only `speedle_locale` cookie to
synchronize Engine, AI and Cloud on the production `speedle.io` hosts. The
language menu's unchecked-by-default remember option stores the locale and
`speedle_locale_remember=1` for up to one year only after an explicit opt-in.
Opt-out returns the current language to session-only storage. “Clear saved
language” deletes both family cookies and this origin's old language storage
without changing the page currently displayed. A stale tab reads the current
consent marker before saving another selection, so it cannot silently restore
long-term storage after withdrawal.

The neutral homepage follows this choice; explicit localized URLs remain
stable. Invalid values and blocked storage leave language links usable. Preview
and staging hosts do not read or write production preferences; their remember
checkbox is disabled. The controls are translated on all five language menus,
including the patterns and 404 pages.
