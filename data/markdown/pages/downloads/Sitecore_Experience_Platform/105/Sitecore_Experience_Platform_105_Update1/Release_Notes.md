---
title: 'Release Notes'
---
Publication history:<br/>
**2026-12-23:** Released Sitecore Experience Platform 10.5.1 rev. 014917. <br/>


Return to the [Sitecore Experience Platform 10.5 Update-1](/downloads/Sitecore_Experience_Platform/105/Sitecore_Experience_Platform_105_Update1) release page.

This release is the first update to Sitecore XP 10.5. It contains accessibility improvements aligned with WCAG, important updates to 3rd party dependencies and a roll-up of functional and security vulnerability fixes.

- [Highlights](#highlights)
- [Improvements](#improvements)
- [Breaking changes](#breaking-changes)
- [Resolved issues](#resolved-issues)

## Highlights

- The authoring experiences in Sitecore XP 10.5.1 have been improved to align with WCAG 2.1 Level AA.
- This release improves reliability for rendering caches under load, package installation, the Recycle Bin and GraphQL queries.
- Security hardening has been applied, including stricter access control for administration tools and updated third-party libraries.
- AKS ingress has moved from NGINX to Traefik.

## Improvements

| Context | Description | Ref. |
| --- | --- | --- |
| Containers | Updated AKS to use mssql2025:latest,to ensure if AKS is mssql pod restart and repulled, it will always get the latest patch.| PDXP-33900 |
| Deployment | Updated Solr URL parsing so numeric start values are handled correctly. | PDXP-33176 |
| Security | Security enhancements | PDXP-34788,PDXP-34441,PDXP-33743,PDXP-30834, PDXP-33722, PDXP-32542, PDXP-33744, PDXP-33087, PDXP-31416, PDXP-29787, PDXP-29786, PDXP-33294, PDXP-33827, PDXP-31439, PDXP-31946, PDXP-31634, PDXP-31120, PDXP-671 |
| Accessibility  | Content authoring, page design, publishing, user management, forms and marketing applications are easier to use with a keyboard, a screen reader or low vision. Users can skip repeated navigation, work from the keyboard, see clearer focus outlines, hear meaningful names for controls, and read text with stronger contrast. These authoring experiences have been improved to align with WCAG 2.1 Level AA. | PDXP-33402, PDXP-33403, PDXP-33404, PDXP-33405, PDXP-34190, PDXP-34515, PDXP-36004, PDXP-33415                                                                       |
| Sitecore Forms | The Sitecore Forms builder now uses Bootstrap 5 instead of the outdated Bootstrap 3 library. A compatibility layer keeps the builder working as before, and a configuration setting can switch the builder back to the previous version if needed. Forms rendered on websites are not affected.                                                                                                                   | PDXP-32002, PDXP-33776, PDXP-33368                                                                                                                                   |

## Breaking changes

| Context | Description | Ref. |
| --- | --- | --- |
| Containers | AKS ingress has moved from NGINX to Traefik. Existing AKS deployments must update their specification to use the new ingress-traefik/ files (ingressClassName traefik, traefik.ingress.kubernetes.io/router.* annotations and Traefik Middleware CRDs instead of the NGINX ConfigMap), and Traefik must be installed as the ingress controller.| PDXP-24618 |
| Security                 | Managing role members, creating or deleting roles, and setting passwords now require rights over the affected users, roles or domain, and account managers can no longer manage administrator accounts. Customers whose non-administrators or custom tools manage users, roles or passwords must confirm that those users are in the account manager role and have rights over the domains and roles they manage.                           | PDXP-32542             |
| Platform                 | The Sitecore Debugger page has been disabled, and Debugger APIs are now marked obsolete. Developers who use the Debugger must use other logging or profiling tools. Custom code that calls the Debugger now receives compiler warnings, which fail builds that treat warnings as errors. See update installation guide.                                                                                                                                 | PDXP-31120             |


## Resolved issues

| Context | Description | Ref. |
| --- | --- | --- |
| Application Insights | Populate cloud_RoleName from ApplicationInsights.Role when the cloud role name is blank, enabling role-based grouping and filtering of telemetry. | PDXP-35494 |
| Content Editor | Removing a rendering from the Standard Values of a template no longer changes the order of the remaining renderings on items based on that template. Layout Details now detects renderings affected by this kind of change and shows a dialog.                         | PDXP-11503   |
| Content Editor | Collapsing sections in the Reset Fields dialog no longer causes an error when the "Prefetch collapsed sections" option is disabled.                                                                                                                                    | PDXP-674     |
| Content Editor | The Insert Sitecore Link dialog now displays the content tree on the Internal Link tab when linking an image for non-administrator users.                                                                                                                              | PDXP-875     |
| Content Editor | A predefined rule that refers to itself now shows a validation error instead of causing the application to crash.                                                                                                                                                      | PDXP-876     |
| Content Editor | XHTML validation for Rich Text fields now accepts valid WAI-ARIA attributes without reporting validation errors.                                                                                                                                                       | PDXP-30095   |
| Content Editor | Multilist with Search fields now return results in the language being edited and no longer show unrelated items when content exists in several languages.                                                                                                              | PDXP-31039   |
| Content Editor | The "Strip Span Elements" option in the Rich Text Editor Format Stripper now removes `<span>` elements immediately after pasting content from Microsoft Word using "Paste from Word".                                                                                  | PDXP-27275   |
| Logging        | Log entries such as "Cache created" now include the name of the class that wrote them, which makes logs easier to filter.                                                                                                                                              | PDXP-23465   |
| Path Analyzer  | Inserting a Site Map Group in Path Analyzer no longer fails with an error.                                                                                                                                                                                             | PDXP-33237   |
| Platform       | Pages with cached renderings no longer fail with an "Index was outside the bounds of the array" error when many requests arrive at the same time.                                                                                                                      | PDXP-32972   |
| Platform       | GraphQL queries that request fields with numbered names, such as "Image 2" or "CTA 3", now complete normally and no longer cause the site to stop responding.                                                                                                          | PDXP-30443   |
| Platform       | Package Designer no longer times out when adding large item trees as a static package source.                                                                                                                                                                          | PDXP-29785   |
| Platform       | Packages that contain media items now install correctly without Base-64 format errors when using Azure Blob Storage.                                                                                                                                                   | PDXP-768     |
| Platform       | Installing Sitecore item packages on Azure App Service no longer logs a misleading virtual drive error.                                                                                                                                                                | PDXP-10715   |
| Platform       | Permanently deleting an individual item from a large Recycle Bin no longer times out.                                                                                                                                                                                  | PDXP-31614   |
| Platform       | Restoring an item from the Recycle Bin no longer creates a duplicate item name when duplicate names on the same level are not allowed; if a sibling with the same name exists, the restore stops and explains why.                                                     | PDXP-15166   |
| Platform       | When the delayed event queue (`EventQueue.DelayedEventQueue.Enabled`) is enabled, indexing and all other event readers now wait for the configured delay, so events are no longer processed before replicated databases receive the published data.                    | PDXP-25700   |
| Platform       | When `Languages.AlwaysStripLanguage` is enabled, URLs with a malformed language prefix, such as `/en.something/page`, now return page not found instead of resolving to a page.                                                                                        | PDXP-26669   |
| Platform       | The new `ItemResolving.TrimPathParts` setting controls whether URL paths with leading spaces, such as "/ page", resolve to items. The setting is enabled by default, which keeps the existing behavior. To return page not found for these paths, disable the setting. | PDXP-764     |
| Platform       | Moving or serializing an item no longer creates versions in fallback languages when `ItemSerialization.AllowFallbackLanguageVersion` is set to false. The default value keeps the existing behavior.                                                                   | PDXP-26424   |
| Publishing     | Items copied while a publish is running are no longer published in their original approved state. A copy now enters the draft state of its workflow as part of the copy operation.                                                                                     | PDXP-21787   |
| Sitecore Forms | On multi-page forms, a Previous button with a navigation condition now returns to the previous page without validating the current page, so required fields no longer prevent visitors from going back.                                                                | PDXP-27912   |