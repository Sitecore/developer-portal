---
title: 'Sitecore Experience Platform 10.5 Update-1'
---

First Update to Sitecore Experience Platform 10.5, containing important updates to 3rd party dependencies, and a roll-up of functional and security vulnerability fixes. \
See [all available versions here](/downloads/Sitecore_Experience_Platform).

## Downloads for Azure App Service deployments

| Resource                                                                                                                                                                                                                         | Description                                                                                                                                                                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Packages for XM Single]()         | Packages for the Sitecore XM Single (XM0) instance topology.                                                                                                                   |
| [Packages for XM Scaled]()         | Packages for each role of the Sitecore XM Scaled (XM1) topology.                                                                                                               |
| [Packages for XP Single]()         | Packages for the Sitecore XP Single (XP0) instance topology.                                                                                                                   |
| [Packages for XP Scaled]()         | Packages for each role of the Sitecore XP Scaled (XP1) topology.                                                                                                               |
| [Sitecore Azure Toolkit Resources]() | SXP release-specific resources for use with the Sitecore Azure Toolkit. The Sitecore Azure Toolkit is [here](/downloads/Sitecore_Azure_Toolkit/3x/Sitecore_Azure_Toolkit_300). |

## Downloads for On Premises deployments

| Resource                                                                                                                                                                                                                                                             | Description                                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Packages for XM Scaled]()                                                  | Packages for each role of the Sitecore XM Scaled (XM1) topology.                                                                                             |
| [Packages for XP Single]()                                                  | Packages for the Sitecore XP Single (XP0) instance topology.                                                                                                 |
| [Packages for XP Scaled]()                                                  | Packages for each role of the Sitecore XP Scaled (XP1) topology.                                                                                             |
| [Installation Assistant for XM Scaled]() | Sitecore Install Assistant tool and resources for installing a Sitecore XM Scaled (XM1) topology.                                                            |
| [Installation Assistant for XP Single]() | Sitecore Install Assistant tool and resources for installing a Sitecore XP Single (XP0) topology.                                                            |
| [Sitecore Installation Framework](/downloads/Sitecore_Installation_Framework/2x/Sitecore_Installation_Framework_241)                                                                                                                                                 | Tooling for configuring and deploying Sitecore topologies to local or remote servers or virtual machines.                                                    |
| [SIF Configuration Guide](https://doc.sitecore.com/xp/en/developers/105/guides/sitecore-installation-framework-241-configuration-guide/introduction.html)                                        | Guide describing how to use the Sitecore Installation Framework (SIF), Microsoft PowerShell module to deploy and configure a Sitecore topology.              |
| [Installation Guide for XM Scaled Topology](https://doc.sitecore.com/xp/en/developers/105/guides/installation-guide-for-the-xm-scaled-topology/choosing-a-topology.html)                                           | Guide describing how to install the Sitecore XM Scaled (XM1) topology to run the Content Management (CM), Content Delivery (CD),and Sitecore Identity roles. |
| [Installation Guide for XP Scaled Topology](https://doc.sitecore.com/xp/en/developers/105/guides/installation-guide-for-the-xp-scaled-topology/choosing-a-topology.html)                                           | Guide describing how to install the Sitecore XP Scaled (XP1) topology.                                                                                       |
| [Quick Install Guide for XP Developer Workstation](https://doc.sitecore.com/xp/en/developers/105/guides/quick-installation-guide-for-a-developer-workstation/choosing-a-topology.html)                             | Guide describing how to install the Sitecore XP Single (XP0) topology on a workstation for development and testing purposes.                                 |
| [Sitecore UpdateApp Tool](/downloads/Sitecore_UpdateApp_Tool/1x/Sitecore_UpdateApp_Tool_141)                                                                                                                                                                         | Tool for updating SXP Core, Master, and Web databases.                                                                                                       |
| [Configuration files for upgrade](<https://scdp.blob.core.windows.net/downloads/Sitecore%20Experience%20Platform/105/Sitecore_Experience_Platform_105/Sitecore%2010.5.0%20rev.%20014188%20(upgrade%20files).zip>)                                              | Package containing configuration files and database scripts for upgrading.                                                                                   |
| [Upgrade Installation Guide](https://doc.sitecore.com/xp/en/developers/105/guides/upgrade-guide-for-sitecore-experience-platform-1050/introduction.html)                                        | Guide describing how to upgrade Sitecore XP from previous releases.                                                                                          |

## Downloads for Sitecore Container deployments

| Resource | Description |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Container Deployment Package (NGINX)](https://github.com/Sitecore/container-deployment/releases/tag/sxp%2F10.5.0.014188.2900) | **Deprecated.** This package uses the Ingress NGINX Controller, which has been retired and is no longer maintained. For supported Kubernetes deployments, use the Container Deployment Package with Traefik instead. |
| [Container Deployment Package (Traefik)](https://github.com/Sitecore/container-deployment/releases/tag/sxp-traefik%2F10.5.0.014188.3067) | Link to the Sitecore Container Deployment Package with Traefik support on GitHub, containing Docker Compose and Kubernetes specification files for deploying Sitecore in development and production container environments. |
| [Image and Tags List](https://github.com/Sitecore/docker-images/tree/master/tags) | Link to the official tags list (.md and .json format) of all published Sitecore images available on the Sitecore Container Registry (SCR). |
| [Developer Workstation Deployment with Docker Guide](https://doc.sitecore.com/xp/en/developers/105/guides/developer-workstation-deployment-with-docker/introduction-to-docker-compose.html) | Guide describing how to use Sitecore Containers with Docker Compose to deploy a developer workstation. |
| [Production Environment Deployment with Kubernetes Guide](https://doc.sitecore.com/xp/en/developers/105/guides/production-environment-deployment-with-kubernetes/introduction-to-azure-kubernetes-service.html) | Guide describing how to use Sitecore Containers with Kubernetes to deploy to the Azure Kubernetes Service. |
| [Upgrade Container Deployment Guide](https://doc.sitecore.com/xp/en/developers/105/guides/sitecore-xp-105-upgrade-container-deployment-guide/introduction.html) | Guide describing how to use the Sitecore Container Deployment Package to upgrade the SQL Server databases of an existing Sitecore XP 10.0.X installation to 10.4.x. |

## Modules

| Resource                                                                                                                                 | Description                                                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Sitecore Identity Server](/downloads/Sitecore_Identity/9x/Sitecore_Identity_Server_9007)                                                | Single sign-on mechanism for SXP deployments, used with Sitecore's membership storage or can be extended for use with an external identity provider. |
| [Sitecore Experience Accelerator](/downloads/Sitecore_Experience_Accelerator)                   | Tools to accelerate the production of SXP websites enabled by reuse of templates, layouts, and renderings.                                           |

### Modules Compatibility Notice

Following Sitecore modules are currently undergoing compatibility verification for Sitecore Experience Platform 10.5. Support for these modules will be introduced in upcoming module releases. Please refer to the compatibility matrix for the latest module support status and upgrade guidance.

| Resource                                                                                                                                 | Description                                                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Scripts for Sitecore Security database](/downloads/Scripts_for_Sitecore_Security_database) | Set of scripts for moving Sitecore's Security membership objects from the Core database to its own security database.                                |
| [Sitecore Codeless Schema Extensions](/downloads/Sitecore_Codeless_Schema_Extensions)                                              | Code and segmentation rules enabling business users to extend the xConnect schema without requiring code development.                                |
| [Azure Blob Storage](/downloads/Sitecore_Azure_Blob_Storage)                                          | Azure Blob Storage package for XM Developer, XM Scaled, XP Developer, XP Scaled configurations.                                                      |
| [Sitecore Publishing Service Module](/downloads/Sitecore_Publishing_Service_Module)          | Integrates the optional Sitecore Publishing Service with SXP, which focuses on high performance publishing in large-scale deployments.               |
| [Sitecore Headless Rendering](/downloads/Sitecore_Headless_Rendering)                               | Headless services bundle including the server-side APIs, Edge Connector, and front-end SDKs for JavaScript (JSS) and ASP.NET rendering.              |
| [Sitecore Connect for Content Hub](/downloads/Sitecore_Connect_for_Content_Hub)                                                               | Connector for synchronizing data between SXP and Content Hub.                      |

## Release information

| Resource | Description |
| ---------- | ------------- |
| [Release notes](/downloads/Sitecore_Experience_Platform/105_Update1/Sitecore_Experience_Platform_105/Release_Notes) | List of improvements and resolved issues implemented in the release. |
| [Breaking changes](/downloads/Sitecore_Experience_Platform/105/Sitecore_Experience_Platform_105/Breaking_Changes) | List of breaking changes introduced in the release. |
| [Known issues](https://support.sitecore.com/kb?id=kb_search&kb_knowledge_base=3492d025db70dc109e54320a6896199f&spa=1&language=en&u_affected_software=sitecore_experience_platform) | Link to known issue articles on the Sitecore Knowledge Base. |
| [Developer Documentation](https://doc.sitecore.com/xp/en/developers) | Link to Sitecore developer documentation. |
| [Assembly list](https://scdp.blob.core.windows.net/downloads/Sitecore%20Experience%20Platform/105/Sitecore_Experience_Platform_105/Sitecore.Platform.Assemblies%2010.5.0%20rev.%20014188.zip) | Complete list of assemblies shipped with the release. |

## Client translations

| Resource                                                                                                                                                                                                                                                        | Description                                                                                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Danish (da-DK)](<https://scdp.blob.core.windows.net/downloads/Sitecore%20Experience%20Platform/105/Sitecore_Experience_Platform_105/Sitecore%2010.5.0%20rev.%20014188%20(da-DK).zip>)                                                                    | Danish language client translation file. See [instructions](/downloads/Sitecore_Experience_Platform/Client_Translations_Manual) on how to import a new language into the Sitecore installation.   |
| [German (de-DE)](<https://scdp.blob.core.windows.net/downloads/Sitecore%20Experience%20Platform/105/Sitecore_Experience_Platform_105/Sitecore%2010.5.0%20rev.%20014188%20(de-DE).zip>)                                                                    | German language client translation file. See [instructions](/downloads/Sitecore_Experience_Platform/Client_Translations_Manual) on how to import a new language into the Sitecore installation.   |
| [Japanese (ja-JP)](<https://scdp.blob.core.windows.net/downloads/Sitecore%20Experience%20Platform/105/Sitecore_Experience_Platform_105/Sitecore%2010.5.0%20rev.%20014188%20(ja-JP).zip>)                                                                  | Japanese language client translation file. See [instructions](/downloads/Sitecore_Experience_Platform/Client_Translations_Manual) on how to import a new language into the Sitecore installation. |
| [Chinese (zh-CN)](<https://scdp.blob.core.windows.net/downloads/Sitecore%20Experience%20Platform/105/Sitecore_Experience_Platform_105/Sitecore%2010.5.0%20rev.%20014188%20(zh-CN).zip>)                                                                   | Chinese language client translation file. See [instructions](/downloads/Sitecore_Experience_Platform/Client_Translations_Manual) on how to import a new language into the Sitecore installation.  |
| [Chinese GeoIP Localization Pack](https://scdp.blob.core.windows.net/downloads/Sitecore%20Experience%20Platform/90/Sitecore%20Experience%20Platform%2090%20Initial%20Release/Secure/GeoIp%20Location%20China%20Localization%20Pack%201.0.0%20rev.%20180226.zip) | The pack provides enhanced region detection for China. The pack should be installed as a regular Sitecore module.                                                                                 |

## Usage policies

| Resource                                                                                                                                   | Description                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| [Sitecore Device Detection Services usage policy](/downloads/Sitecore_Experience_Platform/Sitecore_Device_Detection_Services_Usage_Policy) | This policy is applicable if you are using Sitecore Device Detection Service. |
| [Sitecore IP Geolocation usage policy](/downloads/Sitecore_Experience_Platform/Sitecore_IP_Geolocation_Usage_Policy)                       | This policy is applicable if you are using Sitecore IP Geolocations Service.  |

  <Alert variant='warning' mb={4}>
    <AlertIcon />
    Sitecore may collect information such as product version, number of site visits, generic hardware and software information, and recovery actions. This information will be used to help optimize your experience. All data will be processed in accordance with Sitecore’s privacy policy [here](https://www.sitecore.com/trust/privacy-policy). Should you have any queries or wish to discuss this, [please refer to our FAQ](https://kb.sitecore.net/articles/424335), or contact your Sitecore Account Manager.
  </Alert>
