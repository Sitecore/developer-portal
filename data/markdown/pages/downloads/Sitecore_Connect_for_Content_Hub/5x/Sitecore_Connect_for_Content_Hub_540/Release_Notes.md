---
title: 'Release Notes'
description: ''
---
Publication history:<br/>
**2026-12-16:** Released Sitecore Connect for Content Hub 5.4.0.

Return to the [Sitecore Connect for Content Hub 5.4](/downloads/Sitecore_Connect_for_Content_Hub/5x/Sitecore_Connect_for_Content_Hub_540) release page.

## New features/improvements
| Description | Ref. |
| --- | --- | 
| ​​Added support for Sitecore XP. 10.5. |
| (CMP) Parallel Relation Fetching for CMP Import Pipeline. <br/> `CMP.MaxParallelEntityFetches` (default: `10`) limits concurrent Content Hub fetches for related and hierarchy entities. | PDXP-25421 |
| (CMP) Rate Limit Protection & Client Resilience Layer. <br/> `CMP.RateLimit.MaxRequestsPerSecond` (default: `15`) limits outbound Content Hub request traffic; `0` disables throttling. <br/> `CMP.RateLimit.MaxRetries` (default: `7`) sets the maximum retries after the initial request for configured HTTP status codes; `0` disables retries. <br/> `CMP.RateLimit.RetryHttpStatusCodes` (default: `408,429,502,503`) configures which HTTP status codes trigger retries. <br/> `CMP.RateLimit.BaseDelayMs` (default: `1000`) sets the initial exponential backoff delay in milliseconds. <br/> `CMP.RateLimit.MaxDelayMs` (default: `120000`) caps the backoff delay in milliseconds. <br/> `CMP.RateLimit.MaxRetryAfterSeconds` (default: `120`) limits the Retry-After value honored for HTTP 429 responses; larger values are not retried. <br/> `CMP.RateLimit.JitterPercent` (default: `25`) sets the percentage of jitter applied to backoff delays. | PDXP-25422 |
| (CMP) Parallel Entity Processing with Ordering & Deduplication. <br/> `CMP.MaxConcurrentCalls` (default: `0`) configures Service Bus message concurrency; `0` derives from configured entity mappings, while `1` enables sequential processing. For CM environments with race conditions or a large number of entity mappings, set `CMP.MaxConcurrentCalls` to `1` to reduce the risk of long message-lock periods and Azure Service Bus timeouts. <br/> `CMP.DeduplicationEntityTimestampCacheSeconds` (default: `300`) sets the deduplication timestamp cache lifetime in seconds. <br/> `CMP.DeduplicationCacheMaxSize` (default: `2MB`) sets the maximum size of the deduplication cache. <br/> `CMP.SemaphoreAcquisitionWarningThresholdMs` (default: `30000`) sets when a warning is logged for a long entity-type semaphore wait, in milliseconds. | PDXP-25423 |

## Breaking Change
| Description | Ref. |
| --- | --- | 

## Resolved issues
| Description | Ref. |
| --- | --- | 
| (CMP & DAM) Upgrading Sitecore Connect for Content Hub to target .NET4.8.1. | PDXP-32270 |
| (CMP & DAM) Updated Dependency package reference to latest release versions across multiple projects. | PDXP-32540 |
| (CMP & DAM) Updated Newtonsoft.Json to v13.0.4. | PDXP-32540 |
| (CMP & DAM) Updated Microsoft.Extensions.DenpendencyInjection packages to v10.0.1. | PDXP-32540 |
| (CMP & DAM) Added configuration property to enable Visual Studio 2019 support in build scripts. | PDXP-32540 |
| (CMP) Updated Azure.Messaging.ServiceBus to v7.20.1. | PDXP-32540 |
| (CMP) Updated Azure.Core package references to v1.50.0. | PDXP-32540 |
| (CMP & DAM) Updated binding redirects and code base version for multiple assemblies to support newer package versions. | PDXP-32540 |
| (CMP) Updated binding redirects and assembly version for multiple dependencies to support newer package versions. | PDXP-32540 |
| (CMP) Added Microsoft.Extensions.Caching.Abstractions and Microsoft.Extensions.Caching.Memory package references to v10.0.1. | PDXP-32540 |
| (CMP & DAM) Update Stylelabs.M.Sdk.WebClient to v4.2.76. | PDXP-35037 |
| (CMP & DAM) Update Stylelabs.M.Sdk to v4.2.48. | PDXP-35037 |
| (CMP & DAM) Update Tavis.UriTemplates to v2.0.0. | PDXP-35037 |
| (CMP & DAM) Aligned semantic versioning and upgrade simple version file to v5.4. | PDXP-26547 |
| (DAM) Insert from Sitecore DAM dialog missing UI Reskin styling. | PDXP-28047 |
| (DAM) ResolveMultisiteTokens to better handle separator + reserved word in a Site name. | CFW-9538 |
| (DAM) Added Null Check to Query Parameter. | CFW-9556, CFW-9557 |
| (DAM) Added SXA Query Support to DAM files and links. | CFW-9564 |
| (DAM) Added additional Validation logic to AltField Validator. | CFW-9600 |
