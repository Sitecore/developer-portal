---
title: 'Release Notes'
---
Publication history:<br/>
**2026-12-28:** Released Sitecore Experience Platform 10.5.1 rev. xxxxxx. <br/>


Return to the [Sitecore Experience Platform 10.5 Update-1](/downloads/Sitecore_Experience_Platform/105/Sitecore_Experience_Platform_105_Update1) release page.

This release is the first update to Sitecore XP 10.5. It contains accessibility improvements aligned with WCAG, important updates to 3rd party dependencies including Telerik UI for ASP.NET AJAX 2026, and a roll-up of functional and security vulnerability fixes.

## Improvements

| Context | Description | Ref. |
| --- | --- | --- |
| Containers | Updated AKS to use mssql2025:latest,to ensure if AKS is mssql pod restart and repulled, it will always get the latest patch.| PDXP-33900 |
| Deployment | Updated Solr URL parsing so numeric start values are handled correctly. | PDXP-33176 |
| Security | Security enhancements | PDXP-34788,PDXP-34441,PDXP-33743,PDXP-30834 |

## Breaking changes

| Context | Description | Ref. |
| --- | --- | --- |
| Containers | AKS ingress has moved from NGINX to Traefik. Existing AKS deployments must update their specification to use the new ingress-traefik/ files (ingressClassName traefik, traefik.ingress.kubernetes.io/router.* annotations and Traefik Middleware CRDs instead of the NGINX ConfigMap), and Traefik must be installed as the ingress controller.| PDXP-24618 |


## Resolved issues

| Context | Description | Ref. |
| --- | --- | --- |
| Application Insights | Populate cloud_RoleName from ApplicationInsights.Role when the cloud role name is blank, enabling role-based grouping and filtering of telemetry. | PDXP-35494 |


## Known issues

| Context | Description | Ref. |
| --- | --- | --- |
