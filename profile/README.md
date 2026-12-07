<!-- markdownlint-disable commands-show-output first-line-h1 no-emphasis-as-heading no-inline-html -->

<div align="center">
  <a href="https://browserless.io" align="center">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/browserless/browserless/refs/heads/main/assets/logo-white.svg" width="600">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/browserless/browserless/refs/heads/main/assets/logo.svg" width="600">
      <img src="https://raw.githubusercontent.com/browserless/browserless/refs/heads/main/assets/logo.svg" alt="Browserless logo" width="600">
    </picture>
  </a>
  <br>
  <h3 align="center">Headless browsers for Puppeteer, Playwright and AI agents</h3>
  <p align="center">
    Open-source and self-hostable with Docker, or run on our cloud with stealth, CAPTCHA solving and proxies built in.
  </p>
  <p align="center">
    <a href="https://www.browserless.io/"><img src="https://img.shields.io/badge/Get_a_free_API_key-4A90E2?style=for-the-badge" alt="Get a free API key" /></a>
    &nbsp;
    <a href="https://docs.browserless.io/"><img src="https://img.shields.io/badge/Read_the_docs-5C6AC4?style=for-the-badge" alt="Read the docs" /></a>
    &nbsp;
    <a href="https://github.com/browserless/browserless"><img src="https://img.shields.io/badge/Self--host_with_Docker-2496ED?style=for-the-badge" alt="Self-host with Docker" /></a>
  </p>
  <p align="center">
    <a href="https://trendshift.io/repositories/4378" target="_blank"><img src="https://trendshift.io/api/badge/repositories/4378" alt="browserless%2Fbrowserless | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>
  </p>
  <p align="center">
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
    <a href="https://github.com/orgs/browserless/packages"><img src="https://img.shields.io/endpoint?url=https://browserless-docker-pulls.netlify.app/pulls&style=flat-square" alt="Docker pulls" /></a>
    <a href="https://github.com/browserless/browserless/tags"><img src="https://img.shields.io/github/package-json/v/browserless/browserless?style=flat-square" alt="Version" /></a>
    <a href="https://github.com/browserless/browserless"><img src="https://img.shields.io/github/stars/browserless/browserless?style=flat-square" alt="GitHub stars" /></a>
  </p>
  <p align="center">
    <img src="https://github.com/browserless/browserless/actions/workflows/docker-chromium.yml/badge.svg" alt="Chromium build" />
    <img src="https://github.com/browserless/browserless/actions/workflows/docker-firefox.yml/badge.svg" alt="Firefox build" />
    <img src="https://github.com/browserless/browserless/actions/workflows/docker-webkit.yml/badge.svg" alt="Webkit build" />
    <img src="https://github.com/browserless/browserless/actions/workflows/docker-edge.yml/badge.svg" alt="Edge build" />
    <img src="https://github.com/browserless/browserless/actions/workflows/docker-multi.yml/badge.svg" alt="Multibrowser build" />
  </p>
</div>

---

Browserless runs headless Chrome, Firefox and WebKit for you. Connect with unforked Puppeteer or Playwright over WebSocket, call REST endpoints for screenshots, PDFs and scraping, or give an AI agent a browser over MCP. It handles fonts, crashes, session queueing and scaling, and the cloud adds bot-detection handling on top. More than 2,000 teams use it.

**[Start free](https://www.browserless.io/)** with 1,000 units a month. No card required.

## 💡 Why Browserless?

**Running Chrome in the cloud or CI sucks.**

Missing fonts. Random crashes. Dependency hell. Lambda limits. You know the drill.

**Browserless solves this** by handling browsers as a managed service — locally or in our cloud — so you can focus on automation, not infrastructure. We've taken care of the hard parts: system packages, font libraries, security patches, scaling strategies, and CVEs.

You still own your script. You still control your code. We just make sure the Browser runs smoothly, every time.

## Choose how you connect

| You want to… | Use | Start here |
| --- | --- | --- |
| Give Claude, Cursor or any MCP client a browser | **MCP server** | [`browserless-mcp`](https://github.com/browserless/browserless-mcp) · [Setup](https://docs.browserless.io/mcp/browserless-mcp-server/setup) |
| Hand off a task in plain language and get JSON back | **Browser agent** | [Agent docs](https://docs.browserless.io/mcp/browser-agent) · [Agent API](https://docs.browserless.io/rest-apis/agent-run) |
| Write new automation in TypeScript or Python | **BAP SDK** (recommended) | [BAP quickstart](https://docs.browserless.io/bap/getting-started) · [`bap-py`](https://github.com/browserless/bap-py) |
| Keep your Puppeteer or Playwright code and change one line | **Browsers as a Service** | [BaaS quickstart](https://docs.browserless.io/baas/quick-start) |
| Build and test queries in a browser IDE | **BrowserQL** | [BrowserQL quickstart](https://docs.browserless.io/browserql/getting-started) |
| Screenshot, PDF, scrape, crawl, search or unblock with one HTTP call | **REST APIs** | [REST quickstart](https://docs.browserless.io/rest-apis/quick-start) |
| Run everything on your own servers | **Self-hosted** | [`browserless`](https://github.com/browserless/browserless) · [`helm-charts`](https://github.com/browserless/helm-charts) |
| Manage profiles, sessions and the agent from a terminal | **CLI** | [`browserless-cli`](https://github.com/browserless/browserless-cli) |

Not sure which fits? See [Choosing an API](https://docs.browserless.io/overview/comparison).

## Quick start

**Point an MCP client at the hosted server**

```json
{
  "mcpServers": {
    "browserless": {
      "url": "https://mcp.browserless.io/mcp?token=YOUR_API_TOKEN"
    }
  }
}
```

**Connect an existing Puppeteer script**

```js
import puppeteer from 'puppeteer-core';

const browser = await puppeteer.connect({
  browserWSEndpoint: 'wss://production-sfo.browserless.io?token=YOUR_API_TOKEN',
});
```

**Run it yourself with Docker**

```sh
docker run -p 3000:3000 ghcr.io/browserless/chromium
```

Then open `http://localhost:3000/docs`. Images are also available for Firefox, WebKit, Edge, and all browsers at once (`ghcr.io/browserless/multi`).

## 🚢 Customisable Deployment Options

Select the deployment model that best fits your needs:

<table>
<tr>
<td width="50%" valign="top">

### 🔓 Open Source (Self-Hosted)

Free, self-hosted solution with core browser automation capabilities.

**Best for:** Testing, development, and small projects

[↓ Quickstart above](#quick-start)

</td>
<td width="50%" valign="top">

### 🏢 Enterprise Docker (Self-Hosted)

Full Enterprise features in a self-hosted container.

**Best for:** Production workloads requiring data sovereignty

[→ Learn More](https://www.browserless.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=enterprise-docker)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ☁️ Cloud (Self-Serve)

Fully managed, pay-as-you-go service with automatic scaling.

**Best for:** Quick starts and rapid prototyping

[→ Start Free](https://browserless.io/?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=cloud-self-serve)

</td>
<td width="50%" valign="top">

### 🔒 Private Deployment

Custom Enterprise infrastructure across major cloud providers.

**Best for:** Large-scale enterprise deployments

[→ Contact Sales](https://www.browserless.io/contact?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=private-deployment)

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

## What the cloud adds

Every [cloud plan](https://www.browserless.io/pricing), including the free one, runs on top of the open-source core and adds:

- **Stealth and CAPTCHA solving** for Cloudflare, reCAPTCHA, hCaptcha, Turnstile and other challenges
- **Residential and datacenter proxies** with country targeting
- **Authenticated profiles**: sign in once and reuse the session across every run, with no credentials in your code
- **Hosted browser agent** that runs multi-step tasks to completion
- **Persistent sessions, reconnects and session replay**
- **Hybrid automation**: stream a live session so a person can step in, for example to log in
- **Chrome extensions**, plus Chrome, Firefox and WebKit
- **Endpoints in San Francisco, London and Amsterdam**, scaling to thousands of concurrent browsers
- **[Skill catalog](https://www.browserless.io/skills)** of site-specific automation skills for agents

## Repositories

**Core**

- [`browserless`](https://github.com/browserless/browserless): the open-source headless browser server. Docker images for Chromium, Firefox, WebKit and Edge.
- [`helm-charts`](https://github.com/browserless/helm-charts): deploy Browserless on Kubernetes.
- [`browserless-cli`](https://github.com/browserless/browserless-cli): sign in, capture browser profiles, run the agent and set up coding agents from your terminal.
- [`bap-py`](https://github.com/browserless/bap-py): Python client for the Browser Automation Protocol (BAP).

**AI agents and integrations**

- [`browserless-mcp`](https://github.com/browserless/browserless-mcp): official MCP server, hosted at `mcp.browserless.io` or run locally.
- [`claude-plugin`](https://github.com/browserless/claude-plugin): Browserless plugin for Claude Code.
- [`cursor-mcp-plugin`](https://github.com/browserless/cursor-mcp-plugin): Browserless for Cursor agents.
- [`gemini-extension`](https://github.com/browserless/gemini-extension): Gemini CLI extension for the REST APIs.
- [`n8n-nodes-browserless-api`](https://github.com/browserless/n8n-nodes-browserless-api): n8n community node.
- [`dify-plugin`](https://github.com/browserless/dify-plugin): Dify plugin.
- [`openshell`](https://github.com/browserless/openshell): provider profiles for NVIDIA OpenShell and NemoClaw.

**Examples and starters**

- [`examples`](https://github.com/browserless/examples): runnable code for common use cases.
- [`video-examples`](https://github.com/browserless/video-examples): code from our [YouTube videos](https://www.youtube.com/@browserless).
- Framework examples for the MCP server: [`browserless-langchain`](https://github.com/browserless/browserless-langchain), [`browserless-llamaindex`](https://github.com/browserless/browserless-llamaindex), [`browserless-agno`](https://github.com/browserless/browserless-agno), [`mastra-cookbook`](https://github.com/browserless/mastra-cookbook), [`bolt-diy-browserless-mcp-starter`](https://github.com/browserless/bolt-diy-browserless-mcp-starter).

**Benchmarks**

- [`browser-benchmark`](https://github.com/browserless/browser-benchmark): open, reproducible benchmark of cloud browser and browser-agent providers.
- [`benchmarks`](https://github.com/browserless/benchmarks): benchmarks against other providers.
- [`stealth-bench-v2`](https://github.com/browserless/stealth-bench-v2) and [`stealth-browser-fingerprint-benchmark`](https://github.com/browserless/stealth-browser-fingerprint-benchmark): public stealth benchmarks rerun against Browserless.

## Licensing

SPDX-License-Identifier: SSPL-1.0 OR Browserless Commercial License.

If you want to use Browserless to build commercial sites, applications, or in a continuous-integration system that's closed-source then you'll need to purchase a commercial license. This allows you to keep your software proprietary whilst still using browserless. [You can purchase a commercial license here](https://www.browserless.io/contact). A commercial license grants you:

- Priority support on issues and features.
- On-premise running as well as running on public cloud providers for commercial/CI purposes for proprietary systems.
- Ability to modify the source (forking) for your own purposes.
- A new admin user-interface.

Not only does it grant you a license to run such a critical piece of infrastructure, but you are also supporting further innovation in this space and our ability to contribute to it.

If you are creating an open source application under a license compatible with the Server Side License 1.0, you may use Browserless under those terms.

## Links

[Website](https://www.browserless.io/) · [Docs](https://docs.browserless.io/) · [Pricing](https://www.browserless.io/pricing) · [Blog](https://www.browserless.io/blog) · [YouTube](https://www.youtube.com/@browserless) · [Status](https://status.browserless.io/) · [Trust Center](https://www.browserless.io/trust) · [Contact](https://www.browserless.io/contact)
