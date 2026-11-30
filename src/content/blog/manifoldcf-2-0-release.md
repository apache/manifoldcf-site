---
title: "Apache ManifoldCF 2.0 Released: The Second-Generation Apache ManifoldCF Architecture"
description: "Apache ManifoldCF 2.0 inaugurates the second-generation architecture of the framework. Building on four years of production feedback across the 1.x series, ManifoldCF 2.0 streamlines database schemas, improves..."
pubDate: 2014-12-26T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Architecture", "Milestone"]
summary: "Apache ManifoldCF 2.0 inaugurates the second-generation architecture of the framework. Building on four years of production feedback across the 1.x series, ManifoldCF 2.0 streamlines database schemas, improves ZooKeeper-based distributed coordination, refines the transformation pipeline model, and removes deprecated 1.x APIs to establish a cleaner foundation for the next decade of enterprise content integration."
featured: false
---
## Release Overview

Apache ManifoldCF 2.0 inaugurates the **second-generation architecture** of the framework. Building on four years of production feedback across the 1.x series, ManifoldCF 2.0 streamlines database schemas, improves ZooKeeper-based distributed coordination, refines the transformation pipeline model, and removes deprecated 1.x APIs to establish a cleaner foundation for the next decade of enterprise content integration.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.0` |
| **Release Date** | December 26, 2014 |
| **Tracked Changes** | 102 items in `CHANGES.txt` (13 features, 16 improvements, 73 fixes) |
| **Contributors** | Karl Wright, Kamil Żyta, Shinichiro Abe, Aeham Abushwashi, Graeme Seaton, Adrian Conlon, Markus Schuch, Maurizio Pillitu (+17 more) |

## New Features & Connectors

- [CONNECTORS-1115](https://issues.apache.org/jira/browse/CONNECTORS-1115) — Add ability to retain all components of a document, so that individual ones do not need to be specified. *(Markus Schuch, Karl Wright)*
- [CONNECTORS-1063](https://issues.apache.org/jira/browse/CONNECTORS-1063) — Add section to how-to-build-and-deploy on the Alfresco Webscript connector. *(Karl Wright, Maurizio Pillitu)*
- [CONNECTORS-1104](https://issues.apache.org/jira/browse/CONNECTORS-1104) — Add proxy support to SharePoint connector. *(Karl Wright)*
- [CONNECTORS-1089](https://issues.apache.org/jira/browse/CONNECTORS-1089) — Add JDBC connector access token capability. *(Alejandro Calbazana, Karl Wright)*
- [CONNECTORS-1088](https://issues.apache.org/jira/browse/CONNECTORS-1088) — Add boilerplate extraction to Tika extractor. *(Arcadius Ahouansou, Karl Wright)*
- [CONNECTORS-1083](https://issues.apache.org/jira/browse/CONNECTORS-1083) — Add support for MariaDB. *(Markus Schuch)*
- [CONNECTORS-1060](https://issues.apache.org/jira/browse/CONNECTORS-1060) — Implement Alfresco webscript connector integration test. *(Maurizio Pillitu)*
- [CONNECTORS-1061](https://issues.apache.org/jira/browse/CONNECTORS-1061) — More fixes for the Alfresco webscript connector UI, and create a UI test. *(Karl Wright)*
- [CONNECTORS-1057](https://issues.apache.org/jira/browse/CONNECTORS-1057) — Implement full internationalization for alfresco-webscript connector. *(Karl Wright)*
- [CONNECTORS-1037](https://issues.apache.org/jira/browse/CONNECTORS-1037) — Add Alfresco webscript connector and authority. *(Maurizio Pillitu, Rafa Haro, Karl Wright)*
- [CONNECTORS-1021](https://issues.apache.org/jira/browse/CONNECTORS-1021) — Add more metadata for Jira connector. *(Daniel Aschaeur)*
- [CONNECTORS-1022](https://issues.apache.org/jira/browse/CONNECTORS-1022) — Add URL mapping tab to web connector. *(Luca Basso, Karl Wright)*
- [CONNECTORS-1015](https://issues.apache.org/jira/browse/CONNECTORS-1015) — Add minimum file size to Allowed Documents transformation filter. *(David Morana, Karl Wright)*

## Improvements & Upgrades

- [CONNECTORS-1100](https://issues.apache.org/jira/browse/CONNECTORS-1100) — Change how reprioritization is done to improve overall usability at large scale. *(Aeham Abushwashi, Karl Wright)*
- [CONNECTORS-1099](https://issues.apache.org/jira/browse/CONNECTORS-1099) — Update Metadata Adjuster documentation. *(Karl Wright)*
- [CONNECTORS-1098](https://issues.apache.org/jira/browse/CONNECTORS-1098) — Update how-to-build-and-deploy. *(Karl Wright)*
- [CONNECTORS-1097](https://issues.apache.org/jira/browse/CONNECTORS-1097) — Update JDBC connector documentation. *(Karl Wright)*
- [CONNECTORS-1094](https://issues.apache.org/jira/browse/CONNECTORS-1094) — Performance improvements for document reprioritization. *(Aeham Abushwashi, Karl Wright)*
- [CONNECTORS-1093](https://issues.apache.org/jira/browse/CONNECTORS-1093) — Need to preload document priorities for reset of all priorities, for performance. *(Karl Wright)*
- [CONNECTORS-1090](https://issues.apache.org/jira/browse/CONNECTORS-1090) — More PostgreSQL performance improvements. *(Karl Wright)*
- [CONNECTORS-1081](https://issues.apache.org/jira/browse/CONNECTORS-1081) — ElasticSearch documentation update. *(Jens Jahnke)*
- [CONNECTORS-1078](https://issues.apache.org/jira/browse/CONNECTORS-1078) — Improve end-user documentation for the JDBC connection type. *(Jens Jahnke, Karl Wright)*
- [CONNECTORS-1073](https://issues.apache.org/jira/browse/CONNECTORS-1073) — Remove 1.x-related upgrade code, since schema for 2.0 is not backwards compatible with 1.x anyhow. *(Karl Wright)*
- [CONNECTORS-1050](https://issues.apache.org/jira/browse/CONNECTORS-1050) — Upgrade to Jetty 9. *(Shinichiro Abe)*
- [CONNECTORS-1047](https://issues.apache.org/jira/browse/CONNECTORS-1047) — Upgrade to Tika 1.6. *(Shinichiro Abe)*
- [CONNECTORS-1046](https://issues.apache.org/jira/browse/CONNECTORS-1046) — Remove user mapping support except for official regexp mapper. *(Karl Wright)*
- [CONNECTORS-1044](https://issues.apache.org/jira/browse/CONNECTORS-1044) — Remove all support for Derby as an internally used database. *(Karl Wright)*
- [CONNECTORS-1027](https://issues.apache.org/jira/browse/CONNECTORS-1027) — Improve some general and PostgreSQL queries for large crawling sets. *(Paul Boichat, Karl Wright)*
- *...and 1 additional improvement in `CHANGES.txt`.*

## Notable Bug Fixes

- [CONNECTORS-1128](https://issues.apache.org/jira/browse/CONNECTORS-1128) — Job shows no activity when restarting after abort. *(Karl Wright)*
- [CONNECTORS-1127](https://issues.apache.org/jira/browse/CONNECTORS-1127) — Fix boilerplate extraction to be compatible with current version of boilerplate. *(Kamil Żyta, Karl Wright)*
- [CONNECTORS-1126](https://issues.apache.org/jira/browse/CONNECTORS-1126) — Fix LockGate release logic to not flush LockGate objects so aggressively.
- [CONNECTORS-1124](https://issues.apache.org/jira/browse/CONNECTORS-1124) — start.jar in example-proprietary not working. *(Shinichiro Abe, Karl Wright)*
- [CONNECTORS-1125](https://issues.apache.org/jira/browse/CONNECTORS-1125) — Make sure xz jar is delivered to where Tika needs it. *(Kamil Żyta, Karl Wright)*
- [CONNECTORS-1123](https://issues.apache.org/jira/browse/CONNECTORS-1123) — Reduce the maximum number of zookeeper lock nodes, by hashing the lock names that correspond to documents. *(Aeham Abushwashi, Karl Wright)*
- [CONNECTORS-1121](https://issues.apache.org/jira/browse/CONNECTORS-1121) — Plugins have moved in the dist repository, so point at them properly. *(Kamil Żyta, Karl Wright)*
- [CONNECTORS-1120](https://issues.apache.org/jira/browse/CONNECTORS-1120) — ElasticSearch: Handle case of deleting already deleted document. *(Kamil Żyta, Karl Wright)*
- [CONNECTORS-1118](https://issues.apache.org/jira/browse/CONNECTORS-1118) — Change IIncrementalIngester interface to allow for cached connection instances. *(Aeham Abushwashi, Karl Wright)*
- [CONNECTORS-921](https://issues.apache.org/jira/browse/CONNECTORS-921) — Change Zookeeper paths so all ManifoldCF nodes are under one root. *(Graeme Seaton, Karl Wright)*
- [CONNECTORS-969](https://issues.apache.org/jira/browse/CONNECTORS-969) — Don't use JSON as an output specification format. *(Karl Wright)*
- [CONNECTORS-974](https://issues.apache.org/jira/browse/CONNECTORS-974) — Make SharePoint 2010 be the default selection. *(Karl Wright)*
- [CONNECTORS-1116](https://issues.apache.org/jira/browse/CONNECTORS-1116) — Prevent requirement of unlimited handles for cached loads by limiting number of cached loads to 200 at a time. *(Adrian Conlon, Karl Wright)*
- [CONNECTORS-1114](https://issues.apache.org/jira/browse/CONNECTORS-1114) — SQL exception calling removeDocument(). *(Markus Schuch, Karl Wright)*
- [CONNECTORS-1112](https://issues.apache.org/jira/browse/CONNECTORS-1112) — Reduce contention for zookeeper resources by caching local configuration data, and by reorganizing stuffer thread. *(Aeham Abushwashi, Karl Wright)*
- *...and 58 additional bug fixes in `CHANGES.txt`.*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
