---
title: "Apache ManifoldCF 1.0 Released: First Major Production Release as an Apache Top-Level Project"
description: "Apache ManifoldCF 1.0 marks the project's first major 1.0 production release following its graduation to an Apache Top-Level Project, stabilizing the core crawling engine, REST API, authority service, and connector SDK."
pubDate: 2012-10-03T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Milestone", "Architecture"]
summary: "Apache ManifoldCF 1.0 marks the project's first major 1.0 production release following its graduation to an Apache Top-Level Project, stabilizing the core crawling engine, REST API, authority service, and connector SDK."
featured: false
---
## Release Overview

Apache ManifoldCF 1.0 marks the project's first major `1.0` production release following its graduation to an Apache Top-Level Project, stabilizing the core crawling engine, REST API, authority service, and connector SDK.

| Release Metric | Details |
| --- | --- |
| **Version** | `1.0` |
| **Release Date** | October 03, 2012 |
| **Tracked Changes** | 48 items in `CHANGES.txt` (11 features, 8 improvements, 29 fixes) |
| **Contributors** | Piergiorgio Lucidi, Erlend GarÃ¥sen, Karl Wright, Shinichiro Abe, Ahmet Arslan, Maciej Lizewsky, Shigeki Kobayashi, Maciej Lizewski (+4 more) |

## New Features & Connectors

- [CONNECTORS-544](https://issues.apache.org/jira/browse/CONNECTORS-544) — Add missing materials to combined service war. Also include a way of easily invoking it from the single-process example directory. *(Karl Wright)*
- [CONNECTORS-531](https://issues.apache.org/jira/browse/CONNECTORS-531) — Add Japanese translation for LDAP connector documentation. *(Shinichiro Abe)*
- [CONNECTORS-530](https://issues.apache.org/jira/browse/CONNECTORS-530) — Add documentation for the Use SIDs checkbox in the JCIFS connector Server tab. *(Karl Wright)*
- [CONNECTORS-528](https://issues.apache.org/jira/browse/CONNECTORS-528) — Add documentation for LDAP authority. *(Karl Wright)*
- [CONNECTORS-529](https://issues.apache.org/jira/browse/CONNECTORS-529) — Add Japanese translations for LDAP authority. *(Shinichiro Abe)*
- [CONNECTORS-515](https://issues.apache.org/jira/browse/CONNECTORS-515) — Add LDAP connector, and modify JCIFS connector to allow account names to be used instead of SIDs. *(Maciej Lizewsky, Karl Wright)*
- [CONNECTORS-518](https://issues.apache.org/jira/browse/CONNECTORS-518) — Add Wiki protected content access support to the Wiki Connector. Thanks to Maciej Lizewski for this contribution. *(Maciej Lizewski, Karl Wright)*
- [CONNECTORS-520](https://issues.apache.org/jira/browse/CONNECTORS-520) — Add pom.xml to SharePoint connector module *(Ahmet Arslan, Karl Wright)*
- [CONNECTORS-503](https://issues.apache.org/jira/browse/CONNECTORS-503) — Add support in status reports for hopcount exceeded status. *(Karl Wright)*
- [CONNECTORS-497](https://issues.apache.org/jira/browse/CONNECTORS-497) — Add Lists support to the SharePoint connector. *(Ahmet Arslan, Karl Wright)*
- [CONNECTORS-488](https://issues.apache.org/jira/browse/CONNECTORS-488) — Add Cache tab for all authority connectors that support caching, so that the cache parameters can be varied. *(Karl Wright)*

## Improvements & Upgrades

- [CONNECTORS-548](https://issues.apache.org/jira/browse/CONNECTORS-548) — Update maven build documentation to reflect limitations in how maven builds can be done. *(Erlend GarÃ¥sen, Piergiorgio Lucidi, Karl Wright)*
- [CONNECTORS-532](https://issues.apache.org/jira/browse/CONNECTORS-532) — Update 'incubator' and redirected URLs in various places. *(Ahmet Arslan)*
- [CONNECTORS-526](https://issues.apache.org/jira/browse/CONNECTORS-526) — Clarify JCIFS connector documentation. *(Shigeki Kobayashi, Karl Wright)*
- [CONNECTORS-525](https://issues.apache.org/jira/browse/CONNECTORS-525) — Upgrade to OpenCMIS 0.7.0 *(Piergiorgio Lucidi)*
- [CONNECTORS-512](https://issues.apache.org/jira/browse/CONNECTORS-512) — Revise documentation to include new access- method pulldown and corresponding screen shot. *(Karl Wright)*
- [CONNECTORS-507](https://issues.apache.org/jira/browse/CONNECTORS-507) — Improve JCIFs Connector documentation. *(Swapna Vuppala)*
- [CONNECTORS-508](https://issues.apache.org/jira/browse/CONNECTORS-508) — Improve SharePoint connector documentation. *(Ahmet Arslan)*
- [CONNECTORS-493](https://issues.apache.org/jira/browse/CONNECTORS-493) — Improve JDBC connector documentation as it pertains to metadata handling. *(Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-549](https://issues.apache.org/jira/browse/CONNECTORS-549) — Wrong credentials not correctly managed by CMIS Connector *(Piergiorgio Lucidi)*
- [CONNECTORS-547](https://issues.apache.org/jira/browse/CONNECTORS-547) — Web crawler, on encountering fatal error with no contents, would throw a StringIndexOutOfRange exception. *(Erlend GarÃ¥sen, Karl Wright)*
- [CONNECTORS-545](https://issues.apache.org/jira/browse/CONNECTORS-545) — web-proprietary wars need to be used by single- process proprietary example. *(Shinichiro Abe, Karl Wright)*
- [CONNECTORS-540](https://issues.apache.org/jira/browse/CONNECTORS-540) — Multi-process proprietary webapps run not properly running the start-webapps.sh. *(Shinichiro Abe)*
- [CONNECTORS-539](https://issues.apache.org/jira/browse/CONNECTORS-539) — Multi-process agent run not properly initializing crawler/authority environment. *(Karl Wright)*
- [CONNECTORS-538](https://issues.apache.org/jira/browse/CONNECTORS-538) — Maven build broken on SharePoint Connector *(Piergiorgio Lucidi)*
- [CONNECTORS-537](https://issues.apache.org/jira/browse/CONNECTORS-537) — NPE when trying to display a history report when the corresponding connector is unregistered. *(Erlend GarÃ¥sen, Karl Wright)*
- [CONNECTORS-533](https://issues.apache.org/jira/browse/CONNECTORS-533) — Do not forgo xxx-README files in connector-lib-proprietary. *(Karl Wright)*
- [CONNECTORS-527](https://issues.apache.org/jira/browse/CONNECTORS-527) — Error during CMIS ingestion of nodes without binary content *(Piergiorgio Lucidi)*
- [CONNECTORS-486](https://issues.apache.org/jira/browse/CONNECTORS-486) — Optionally encrypt the file which the crawler configuration is exported to. *(Erlend GarÃ¥sen)*
- [CONNECTORS-523](https://issues.apache.org/jira/browse/CONNECTORS-523) — Build a combined war that can be deployed alone on Tomcat and bring all of ManifoldCF's functionality with it. *(Maciej Lizewski, Karl Wright)*
- [CONNECTORS-524](https://issues.apache.org/jira/browse/CONNECTORS-524) — Do not deregister connectors in single-process code unless they are being removed or changed. *(Karl Wright)*
- [CONNECTORS-519](https://issues.apache.org/jira/browse/CONNECTORS-519) — maven build of mcf-test-materials/mcf-alfresco-war-test fails *(Ahmet Arslan, Piergiorgio Lucidi)*
- [CONNECTORS-521](https://issues.apache.org/jira/browse/CONNECTORS-521) — Fix project site's broken search *(Ahmet Arslan)*
- [CONNECTORS-492](https://issues.apache.org/jira/browse/CONNECTORS-492) — Replace Lists.GetListItems call with a custom call, in SharePoint connector, to dodge limits on size of response. *(Ahmet Arslan, Piergiorgio Lucidi, Joe Becknell, Karl Wright)*
- *...and 14 additional bug fixes in `CHANGES.txt`.*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
