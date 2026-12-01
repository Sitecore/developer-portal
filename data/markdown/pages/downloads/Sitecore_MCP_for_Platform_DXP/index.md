---
title: 'Sitecore MCP for Platform DXP'
description: 'Model Context Protocol server for Sitecore XM and XP content management.'
---

The Sitecore MCP for Platform DXP adds a Model Context Protocol (MCP) server to your Sitecore XM or XP Content Management (CM) instance. MCP-compatible AI chat clients connect to the server and work with Sitecore content using plain-language requests: find and review items and fields, create and update items, manage versions, generate links, and translate content.

The server runs inside the CM instance, so no separate server is required.

## Download

[Sitecore_AI_XmModuleAndMcp.v1.0.85.zip](https://scdp.blob.core.windows.net/downloads/Sitecore_MCP_for_Platform_DXP/Sitecore_AI_XmModuleAndMcp.v1.0.85.zip)

## Quick Start

1. Download and extract the ZIP, then install `SitecorePackage.zip` on the CM instance using the Sitecore Installation Wizard.
2. Add the `sitecore.aiclient.stream` connection string using your Sitecore Stream Premium client credentials.
3. Create an API key under `/sitecore/system/Settings/Services/API Keys`. Assign a dedicated **Impersonation User** with only the permissions it needs, and set **Allowed Controllers** to `Sitecore.AI.Middleware.Mcp.Controllers.McpController`.
4. Verify the installation at `https://your.cms.com/sitecore/api/ai/mcp/xm`, then configure your AI client to use that endpoint and send the API key in the `sc_apikey` header.

Use HTTPS, treat the API key as a secret, and test on a non-production instance first. For full instructions, see the `docs` folder in the ZIP. Each request runs with the API key's Impersonation User permissions.

## Capabilities

- **Items:** Get, search, create, update, and delete items. Get templates and insert options.
- **Versions:** List and delete item versions.
- **Sites:** List site names, get site details, structure, and insert options.
- **Links:** Generate Page Preview, Media, and Content Editor links.
- **Translation:** Plan, retrieve sources for, commit, and verify translations at item, page, or tree scope.

The tool does not publish content. Changes are visible on the website after the items are published in Sitecore.

## Security and Permissions

- Every request runs as the Impersonation User of the API key the AI client sends in the `sc_apikey` header.
- Deleted items and versions move to the Recycle Bin.
- Write operations respect Sitecore protection and locks held by other users.
- The MCP server does not store prompts, AI responses, or conversation history.

## Requirements

| Requirement | Details |
| --- | --- |
| Sitecore XM or XP | 10.2 to 10.5 CM instance. XP-specific tools are not available in this release. |
| Hosting | On-Prem (IIS) or Azure PaaS (App Service) CM instance |
| Subscription | Sitecore Stream Premium Edition |
| AI client | Any MCP client that supports Streamable HTTP and custom request headers |
| AI model | Recommended minimum: Claude Haiku 5.5 or GPT-6 Luna |
| Network | CM instance: outbound HTTPS to `https://auth.sitecorecloud.io`. AI client: HTTPS access to the CM instance. |

## Supporting Information

| Resource | Description |
| --- | --- |
| [Release Notes](/downloads/Sitecore_MCP_for_Platform_DXP/Release_Notes) | Release date, compatibility, and features in version 1.0.85. |
| Install | Step-by-step installation on On-Prem and Azure PaaS; included in the bundle's `docs` folder. |
| Configuration | Connection string, Stream client credentials, and settings reference; included in the bundle's `docs` folder. |
| Tools Reference | Tools by area, with translation workflow details; included in the bundle's `docs` folder. |
| Known Issues | Reinstall file locks, connection string limitations, and lock/protection scope; included in the bundle's `docs` folder. |
| FAQ | Common questions on permissions, locks, search, and troubleshooting; included in the bundle's `docs` folder. |
| Uninstall | Removal steps for On-Prem and Azure PaaS; included in the bundle's `docs` folder. |

Use is subject to the Sitecore License Agreement included in the package.