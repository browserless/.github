<!-- markdownlint-disable commands-show-output first-line-h1 no-emphasis-as-heading no-inline-html -->

<div align="center">
  <a href="https://browserless.io?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=top-banner" align="center">
    <center align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/browserless/browserless/refs/heads/main/assets/logo-white.svg" width="600">
        <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/browserless/browserless/refs/heads/main/assets/logo.svg" width="600">
        <img src="https://raw.githubusercontent.com/browserless/browserless/refs/heads/main/assets/logo.svg" alt="Browserless logo" width="600">
      </picture>
    </center>
  </a>
  <br>
  <h3 align="center"><center>You bring the agent or the script. We run the browsers.</center></h3>
  <p align="center">Real browsers for AI agents and automation, in our cloud or yours.</p>
  <br>
  <center>
    <p align="center">
      <a href="https://trendshift.io/repositories/4378" target="_blank"><img src="https://trendshift.io/api/badge/repositories/4378" alt="browserless%2Fbrowserless | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>
    </p>
    <!--
      Docker pulls badge.
      `browserless-docker-pulls.netlify.app/pulls` is browserless's own in-house
      aggregator (see commit "Add a new in-house docker pull aggregator"),
      maintained by the browserless team and hosted on Netlify. It sums the pull
      counts of the browserless Docker Hub repositories and returns them as a
      shields.io endpoint payload. If the endpoint is unavailable the badge simply
      renders shields.io's default error state; to drop the dependency entirely,
      swap this for shields.io's native `https://img.shields.io/docker/pulls/browserless/chrome`
      badge (single repo) instead.
    -->
    <a href="https://github.com/orgs/browserless/packages">
      <img src="https://img.shields.io/endpoint?url=https://browserless-docker-pulls.netlify.app/pulls&style=flat-square" alt="Docker pulls" />
    </a>
    <a href="https://github.com/browserless/browserless/tags">
      <img src="https://img.shields.io/github/package-json/v/browserless/browserless" alt="Version" />
    </a>
  </center>
  <br>
  <hr>
  <br>
</div>

> [!NOTE]
> Looking to bypass bot detectors and solve captchas? [Use the stealth route with CAPTCHA solving and residential proxies](https://docs.browserless.io/bap/bot-detection/stealth?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=intro).

Connect with Puppeteer, Playwright, REST or MCP, with stealth, CAPTCHA solving and proxies built in. Browserless supports the standard, unforked Puppeteer and Playwright libraries, as well as REST-based APIs for common actions like data collection, PDF generation and more.

We take care of common issues such as missing system-fonts, missing external libraries, and performance improvements, along with edge-cases like downloading files and managing sessions. For details, check out the documentation site built into the project which includes Open API docs.

If you've been struggling to deploy headless browsers without running into issues or bloated resource requirements, then Browserless was built for you. Run the browsers in [our cloud](https://browserless.io/?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=intro) or your own.

## 💡 Why Browserless?

**Running Chrome in the cloud or CI sucks.**

Missing fonts. Random crashes. Dependency hell. Lambda limits. You know the drill.

**Browserless solves this** by handling browsers as a managed service — locally or in our cloud — so you can focus on automation, not infrastructure. We've taken care of the hard parts: system packages, font libraries, security patches, scaling strategies, and CVEs.

You still own your script. You still control your code. We just make sure the Browser runs smoothly, every time.

## Table of Contents

- [Why Browserless?](#-why-browserless)
- [External links](#external-links)
- [Features](#features)
- [Customisable Deployment Options](#-customisable-deployment-options)
- [How it works](#how-it-works)
  - [Docker](#docker)
  - [Puppeteer](#puppeteer)
  - [Playwright](#playwright)
  - [AI agents (MCP)](#ai-agents-mcp)
  - [BAP SDK (TypeScript and Python)](#bap-sdk-typescript-and-python)
  - [CLI](#cli)
- [Usage with other libraries](#usage-with-other-libraries)
- [More from Browserless](#more-from-browserless)
- [Community and updates](#community-and-updates)
- [Licensing](#licensing)

## External links

1. [Full documentation site](https://docs.browserless.io/?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=external-links)
2. Playgrounds (using browserless.io): the [Live Debugger](https://www.browserless.io/feature/live-debugger?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=external-links) for Puppeteer and Playwright, the [BrowserQL IDE](https://www.browserless.io/feature/browserql-browser-automation-tool?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=external-links) ([docs](https://docs.browserless.io/browserql/using-the-ide/ide-features?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=external-links)), and the [REST API Playground](https://docs.browserless.io/rest-apis/api-playground?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=external-links)
3. [Docker](https://github.com/browserless/browserless/pkgs/container/chromium)

<table>
<tr>
<td width="33%" valign="top" align="center">
  <a href="https://github.com/browserless/.github/blob/main/profile/assets/live-debugger-light.png">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/browserless/.github/main/profile/assets/live-debugger-dark.png">
      <img src="https://raw.githubusercontent.com/browserless/.github/main/profile/assets/live-debugger-light.png" alt="Live Debugger running a Puppeteer scrape script, with the live browser view and the JSON result" width="260">
    </picture>
  </a>
  <br><b><a href="https://www.browserless.io/feature/live-debugger?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=external-links">Live Debugger</a></b>
  <br>Write and run Puppeteer or Playwright scripts while you watch the browser and inspect it with DevTools.
</td>
<td width="33%" valign="top" align="center">
  <a href="https://github.com/browserless/.github/blob/main/profile/assets/browserql-ide-light.png">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/browserless/.github/main/profile/assets/browserql-ide-dark.png">
      <img src="https://raw.githubusercontent.com/browserless/.github/main/profile/assets/browserql-ide-light.png" alt="BrowserQL IDE showing a query, the session viewer and the JSON results" width="260">
    </picture>
  </a>
  <br><b><a href="https://www.browserless.io/feature/browserql-browser-automation-tool?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=external-links">BrowserQL IDE</a></b>
  <br>Write BrowserQL queries, run them, and watch the session alongside the results.
</td>
<td width="33%" valign="top" align="center">
  <a href="https://github.com/browserless/.github/blob/main/profile/assets/rest-api-playground-light.png">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/browserless/.github/main/profile/assets/rest-api-playground-dark.png">
      <img src="https://raw.githubusercontent.com/browserless/.github/main/profile/assets/rest-api-playground-light.png" alt="REST API Playground showing a smart-scrape request, its cURL command and the HTML response" width="260">
    </picture>
  </a>
  <br><b><a href="https://docs.browserless.io/rest-apis/api-playground?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=external-links">REST API Playground</a></b>
  <br>Build a REST API request, run it, and copy it as a cURL command.
</td>
</tr>
</table>

## Features

### General

- Parallelism and request-queueing are built-in + configurable.
- Fonts and emojis working out-of-the-box.
- Debug Viewer for actively viewing/debugging running sessions.
- Works with unforked Puppeteer and Playwright.
- Supports Chromium, Chrome, Firefox, WebKit and Edge.
- Built-in REST APIs: `/content`, `/pdf`, `/screenshot`, `/scrape`, `/function`, `/download` and `/performance`.
- ARM64 support, including Apple Silicon (Edge is amd64 only).
- Configurable session timers and health-checks to keep things running smoothly.
- Error tolerant: if Chrome dies it won't.

### Cloud and Enterprise

Our [cloud and Enterprise plans](https://www.browserless.io/pricing/?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features) include all the general features plus extras, such as:

- [BrowserQL](https://www.browserless.io/feature/browserql-browser-automation-tool?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features) — stealth scraping & captcha solving ([docs](https://docs.browserless.io/browserql/getting-started?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features))
- [Browser agent](https://www.browserless.io/feature/browser-agent?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features) — hand off a task in plain language and get structured results back ([docs](https://docs.browserless.io/mcp/browser-agent?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features))
- [Authenticated profiles](https://www.browserless.io/feature/browser-authentication?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features) — sign in once and reuse the session across runs ([docs](https://docs.browserless.io/baas/features/authenticated-profiles?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features))
- [Hybrid automations](https://www.browserless.io/feature/hybrid-automations?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features) — interactive login streaming ([docs](https://docs.browserless.io/baas/monitor-sessions/hybrid-automation?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features))
- [Persistent Sessions](https://www.browserless.io/feature/persisting-sessions?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features) ([docs](https://docs.browserless.io/baas/session-management/persisting-state?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features)) & [Session Replay](https://www.browserless.io/feature/session-replay?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features) ([docs](https://docs.browserless.io/baas/monitor-sessions/session-replay?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features))
- [Chrome Extensions](https://www.browserless.io/feature/browser-extensions?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features) ([docs](https://docs.browserless.io/baas/features/browser-extensions?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features)) & [Advanced Stealth Routes](https://www.browserless.io/feature/bypass-bot-detection?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features) ([docs](https://docs.browserless.io/baas/bot-detection/stealth?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features))
- [REST APIs](https://www.browserless.io/feature/rest-apis?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features) — [`/smart-scrape`](https://docs.browserless.io/rest-apis/smart-scrape?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features), [`/unblock`](https://docs.browserless.io/rest-apis/unblock?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features), [`/batch-scrape`](https://docs.browserless.io/rest-apis/batch-scrape?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features), [`/crawl`](https://docs.browserless.io/rest-apis/crawl?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features), [`/map`](https://docs.browserless.io/rest-apis/map?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features) and [`/search`](https://docs.browserless.io/rest-apis/search?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features) ([docs](https://docs.browserless.io/rest-apis/intro?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features))
- Inbuilt residential proxy ([docs](https://docs.browserless.io/baas/bot-detection/proxies?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features))
- [MCP Server](https://www.browserless.io/feature/mcp-browser-automation?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features) ([docs](https://docs.browserless.io/mcp/browserless-mcp-server/setup?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features)) & Webhook Integrations ([docs](https://docs.browserless.io/enterprise/docker/webhooks?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=features))

## 🚢 Customisable Deployment Options

Select the deployment model that best fits your needs:

<table>
<tr>
<td width="50%" valign="top">

### 🔓 Open Source (Self-Hosted)

Free, self-hosted solution with core browser automation capabilities.

**Best for:** Testing, development, and small projects

[↓ Docker quickstart below](#docker) · [Docs](https://docs.browserless.io/enterprise/open-source?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=open-source)

</td>
<td width="50%" valign="top">

### 🏢 Enterprise Docker (Self-Hosted)

Full Enterprise features in a self-hosted container.

**Best for:** Production workloads requiring data sovereignty

[→ Learn More](https://www.browserless.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=enterprise-docker) · [Docs](https://docs.browserless.io/enterprise/docker/overview?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=enterprise-docker)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ☁️ Cloud (Self-Serve)

Fully managed, pay-as-you-go service with automatic scaling.

**Best for:** Quick starts and rapid prototyping

[→ Start Free](https://browserless.io/?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=cloud-self-serve) · [Docs](https://docs.browserless.io/baas/quick-start?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=cloud-self-serve)

</td>
<td width="50%" valign="top">

### 🔒 Private Deployment

Custom Enterprise infrastructure across major cloud providers.

**Best for:** Large-scale enterprise deployments

[→ Contact Sales](https://www.browserless.io/contact?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=private-deployment) · [Docs](https://docs.browserless.io/enterprise/private-deployment/overview?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=private-deployment)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🚀 One-Click Deploy

Deploy the open source image to your own server with a hosting provider template.

[![Deploy on Hostinger](https://assets.hostinger.com/vps/deploy.svg)](https://www.hostg.xyz/aff_c?offer_id=815&aff_id=249489&url_id=7167)
[![Deploy on Dokploy](https://raw.githubusercontent.com/browserless/browserless/main/assets/deploy-dokploy.svg)](https://dokploy.com/templates/browserless)

</td>
</tr>
</table>

> **Want to dive deeper?** Check out this [detailed guide](https://github.com/browserless/browserless/blob/main/LEARN_MORE.md) for advanced stuff including Docker configuration, hosting providers, SDK extensions, and more.
>
> Moving from our cloud to self-hosting? See [cloud to self-hosted](https://docs.browserless.io/enterprise/docker/cloud-to-self-hosted?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=deploy-options). Still running `browserless/chrome` (v1)? See the [v1 migration guide](https://docs.browserless.io/enterprise/migrate-from-v1?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=deploy-options).

## How it works

Browserless listens for both incoming websocket requests, generally issued by most libraries, as well as pre-build REST APIs to do common functions (PDF generation, images and so on). When a websocket connects to Browserless it starts Chrome and proxies your request into it. Once the session is done then it closes and awaits for more connections. Some libraries use Chrome's HTTP endpoints, like `/json` to inspect debug-able targets, which Browserless also supports.

You still execute the script itself which gives you total control over what library you want to choose and when to do upgrades. This also comes with the benefit of keep your code proprietary and able to run on numerous platforms. We simply take care of all the browser-aspects and offer a management layer on top of the browser.

### Docker

> [!TIP]
> See more options on our [full documentation site](https://docs.browserless.io/enterprise/docker/config?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=quickstart).

1. `docker run -p 3000:3000 ghcr.io/browserless/chromium`
2. Visit `http://localhost:3000/docs` to see the documentation site.
3. See more at our [docker package](https://github.com/browserless/browserless/pkgs/container/base).

### Puppeteer

Puppeteer allows you to specify a remote location for chrome via the `browserWSEndpoint` option. Setting this for Browserless is a single line of code change.

**Before**

```js
const browser = await puppeteer.launch();
```

**After**

```js
const browser = await puppeteer.connect({
  browserWSEndpoint: 'ws://localhost:3000',
});
```

### Playwright

We support running with playwright via their browser's remote connection protocols interface out of the box. Just make sure that your Docker image, playwright browser type _and_ endpoint match:

**Before**

```js
import pw from 'playwright';
const browser = await pw.firefox.launch();
```

**After**

```sh
docker run -p 3000:3000 ghcr.io/browserless/firefox
# or ghcr.io/browserless/multi for all the browsers
```

```js
import pw from 'playwright-core';

const browser = await pw.firefox.connect(
  'ws://localhost:3000/firefox/playwright',
);
```

After that, the rest of your code remains the same with no other changes required.

### AI agents (MCP)

Give Claude, Cursor, VS Code or any other MCP client a browser by pointing it at our hosted [MCP server](https://github.com/browserless/browserless-mcp). It can search, scrape, crawl and drive pages, with stealth and CAPTCHA solving handled for it:

```json
{
  "mcpServers": {
    "browserless": {
      "url": "https://mcp.browserless.io/mcp?token=YOUR_API_TOKEN"
    }
  }
}
```

See the [MCP setup guide](https://docs.browserless.io/mcp/browserless-mcp-server/setup?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=quickstart) for per-client instructions.

Building your own agent? There are [integration guides](https://docs.browserless.io/ai-integrations/start?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=quickstart) for LangChain, LangGraph, LlamaIndex, Mastra, the Vercel AI SDK, Google ADK, the Claude Agent SDK, Browser Use, Stagehand, computer use (Anthropic, OpenAI and Gemini), Zapier and Make.

### BAP SDK (TypeScript and Python)

BAP (Browser Automation Protocol) is our MIT-licensed SDK and the recommended way to write new automation. It gives you typed APIs with stealth routes, residential proxies and CAPTCHA solving built in:

```sh
npm install @browserless.io/bap-ts   # TypeScript
pip install browserless-bap          # Python
```

The Python client is open source at [`bap-py`](https://github.com/browserless/bap-py). See the [BAP quickstart](https://docs.browserless.io/bap/getting-started?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=quickstart) to run your first session.

### CLI

The open-source [Browserless CLI](https://github.com/browserless/browserless-cli) (MIT) lets you sign in, capture and manage browser profiles, run the hosted agent and set up coding agents from your terminal:

```sh
npm install -g @browserless.io/cli
```

## Usage with other libraries

Most libraries can connect to a remote browser. Browserless speaks the Chrome DevTools Protocol (CDP), so Puppeteer, `playwright.connectOverCDP()` and other CDP libraries use the CDP path, while Playwright's native `connect()` uses the `/playwright` path. See [Connection URL Patterns](https://docs.browserless.io/baas/connection-url-patterns?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=other-libraries) for the right URL for each.

Guides for other languages and libraries:

- **Python:** [Playwright](https://docs.browserless.io/baas/libraries/playwright-python?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=other-libraries), [Scrapy](https://docs.browserless.io/baas/libraries/scrapy?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=other-libraries), [Beautiful Soup](https://docs.browserless.io/baas/libraries/beautifulsoup?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=other-libraries)
- **Go:** [chromedp](https://docs.browserless.io/baas/libraries/chromedp?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=other-libraries), [playwright-go](https://docs.browserless.io/baas/libraries/playwright-go?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=other-libraries)
- **Node.js:** [Crawlee](https://docs.browserless.io/baas/libraries/crawlee?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=other-libraries)
- **PHP:** [PHP](https://docs.browserless.io/baas/libraries/php?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=other-libraries)

Selenium and WebDriver aren't supported in V2, because they use the WebDriver protocol rather than CDP. If you're moving off Selenium, see [migrating Selenium to Playwright](https://www.browserless.io/blog/migrating-selenium-to-playwright?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=other-libraries).

Having trouble with a library? [Open an issue](https://github.com/browserless/browserless/issues) and we'll work with the library authors to get it working with Browserless.

## More from Browserless

- [`browserless-mcp`](https://github.com/browserless/browserless-mcp): official MCP server for Claude, Cursor, VS Code and other MCP clients.
- [`browserless-cli`](https://github.com/browserless/browserless-cli) (open source, MIT): manage profiles, sessions and the browser agent from your terminal.
- [Server SDK](https://github.com/browserless/browserless/blob/main/bin/scaffold/README.md): extend Browserless with your own routes and build custom Docker images (`npx @browserless.io/browserless create`).
- [`helm-charts`](https://github.com/browserless/helm-charts): deploy Browserless on Kubernetes.
- [`bap-py`](https://github.com/browserless/bap-py) (open source, MIT): Python client for the Browser Automation Protocol (BAP).
- Plugins and integrations: [Claude Code](https://github.com/browserless/claude-plugin), [Cursor](https://github.com/browserless/cursor-mcp-plugin), [Gemini CLI](https://github.com/browserless/gemini-extension), [n8n](https://github.com/browserless/n8n-nodes-browserless-api), [Dify](https://github.com/browserless/dify-plugin).
- [`examples`](https://github.com/browserless/examples): runnable code for common use cases.
- [`video-examples`](https://github.com/browserless/video-examples): the code from our [YouTube videos](https://www.youtube.com/@browserless).
- Agent framework examples: [LangChain](https://github.com/browserless/browserless-langchain), [LlamaIndex](https://github.com/browserless/browserless-llamaindex), [Agno](https://github.com/browserless/browserless-agno), [Mastra](https://github.com/browserless/mastra-cookbook) and a [bolt.diy starter](https://github.com/browserless/bolt-diy-browserless-mcp-starter).
- [`openshell`](https://github.com/browserless/openshell): provider profiles that give agents in NVIDIA OpenShell and NemoClaw sandboxes a browser.
- [`browser-benchmark`](https://github.com/browserless/browser-benchmark): open, reproducible benchmark of cloud browser providers.

## Community and updates

- [YouTube](https://www.youtube.com/@browserless): tutorials and walkthroughs.
- [Blog](https://www.browserless.io/blog?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=footer) and [changelog](https://www.browserless.io/changelog?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=footer).
- [Status page](https://status.browserless.io/) for the cloud service.
- [X (@browserless)](https://x.com/browserless) and [LinkedIn](https://www.linkedin.com/company/browserless).

## Licensing

SPDX-License-Identifier: SSPL-1.0 OR Browserless Commercial License.

If you want to use Browserless to build commercial sites, applications, or in a continuous-integration system that's closed-source then you'll need to purchase a commercial license. This allows you to keep your software proprietary whilst still using browserless. [You can purchase a commercial license here](https://www.browserless.io/contact?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=footer). A commercial license grants you:

- Priority support on issues and features.
- On-premise running as well as running on public cloud providers for commercial/CI purposes for proprietary systems.
- Ability to modify the source (forking) for your own purposes.
- A new admin user-interface.

Not only does it grant you a license to run such a critical piece of infrastructure, but you are also supporting further innovation in this space and our ability to contribute to it.

If you are creating an open source application under a license compatible with the Server Side License 1.0, you may use Browserless under those terms.
