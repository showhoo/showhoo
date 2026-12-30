# showhoo

I write calculation modules for 25 kV / 27.5 kV railway overhead contact systems (OCS) and build Firefox WebDriver BiDi bridges for terminal scripts and local MCP clients. Most packages have zero runtime dependencies so they stay easy to audit years later.

Full project catalog, standards corpora, and technical notes sit on **[isot.si](https://isot.si/)** ([中文目录](https://isot.si/zh/projects.html) / [GEO Research Library](https://isot.si/library/) / [GitHub Pages Card](https://showhoo.github.io/)).

### Railway Electrification (OCS) & Engineering Notes

| Repository | Stack | Scope | Links |
| :--- | :--- | :--- | :--- |
| [ocs-calculators](https://github.com/showhoo/ocs-calculators) | TypeScript | 20 pure-function overhead contact line calculators matched to TB/T 2809-2026 (228 unit tests). Covers tension-temperature curves, dropper lengths, wind blow-off, and mast moment capacity. | [npm](https://www.npmjs.com/package/ocs-calculators) |
| [railway-ocs-reference](https://github.com/showhoo/railway-ocs-reference) | HTML / JS | Open English worksheets for 25 kV and 27.5 kV traction lines. Cross-checks EN 50367 pantograph envelopes against EN 50149 wire tables, IEC TS 60815-2 creepage, and EN 50122-1 earthing. | [Pages](https://showhoo.github.io/railway-ocs-reference/) |
| [itswe](https://github.com/showhoo/itswe) | MediaWiki | Operations notes behind our railway OCS wiki (MediaWiki 1.46, OpenSearch, Nginx 443 SNI routing, and a 9,256-question offline exam PWA). | [itswe.com](https://www.itswe.com/) / [Blog](https://blog.itswe.com/) |

### Firefox Automation, MCP & Verification CLIs

| Repository | Stack | Scope | Links |
| :--- | :--- | :--- | :--- |
| [tabpipe](https://github.com/showhoo/tabpipe) | TypeScript / MV3 | Pipes logged-in Firefox 140+ tabs into shell scripts and MCP hosts. Pairs a zero-restart MV3 extension with automatic WebDriver BiDi upgrade across 42 site namespaces (83 commands). | [Docs](https://isot.si/tabpipe/) / [npm](https://www.npmjs.com/package/tabpipe) |
| [codex-for-firefox](https://github.com/showhoo/codex-for-firefox) | TypeScript / BiDi | WebDriver BiDi session auto-discovery bridge connecting Codex and local MCP clients to live Firefox tabs (624+ tests). | [Mozilla AMO](https://addons.mozilla.org/en-US/firefox/addon/codex-for-firefox/) / [npm](https://www.npmjs.com/package/codex-for-firefox) |
| [workbuddy_firefox](https://github.com/showhoo/workbuddy_firefox) | JavaScript | Firefox port of the WorkBuddy desktop browser-control extension with dual-host failover and native host installers. | [Mozilla AMO](https://addons.mozilla.org/en-US/firefox/addon/workbuddy/) |
| [goodesign-mcp](https://github.com/showhoo/goodesign-mcp) | TypeScript / MCP | Streamable HTTP server and stdio bridge using OAuth 2.1 PKCE. Exposes room staging and mask retouch endpoints to desktop MCP hosts. | [npm](https://www.npmjs.com/package/goodesign-mcp) / [goodesign.io](https://www.goodesign.io/) |
| [article-ai-skills](https://github.com/showhoo/article-ai-skills) | Python 3.8+ | Standard-library CLIs (`ai_score.py` and `draft_audit.py`) for local stylometric checks, metadata inspection, and fact-locked bilingual draft verification. | [GitHub](https://github.com/showhoo/article-ai-skills) |

### Self-Hosted Tools & Architecture Docs

| Repository | Stack | Scope | Links |
| :--- | :--- | :--- | :--- |
| [itswe-nav](https://github.com/showhoo/itswe-nav) | PHP / SQLite | Single-container start page. Switches bookmarks between LAN and WAN routes automatically while polling Docker containers. | [nav.itswe.com](https://nav.itswe.com/) |
| [line-for-firefox](https://github.com/showhoo/line-for-firefox) | WebExtension | Unofficial Firefox MV2 port of the LINE extension; fixes widescreen login and defaults to fullscreen layout. | [Mozilla AMO](https://addons.mozilla.org/en-US/firefox/addon/line-for-firefox/) |
| [goodesign](https://github.com/showhoo/goodesign) / [roomake](https://github.com/showhoo/roomake) | Docs / Next.js | Build notes covering multilingual Next.js 16 routing, `hreflang` and `llms.txt` conventions, and Docker rollouts. | [goodesign.io](https://www.goodesign.io/) / [roomake.cn](https://www.roomake.cn/) |

---

<p>
  <a href="https://isot.si/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://isot.si/assets/brand/badge-maintained-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://isot.si/assets/brand/badge-maintained-light.svg">
      <img alt="Powered by isot.si" src="https://isot.si/assets/brand/badge-maintained-dark.svg" height="28">
    </picture>
  </a>
</p>
