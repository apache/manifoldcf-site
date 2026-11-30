---
title: "Apache ManifoldCF 2.4 Released: Help ES deal with dates properly. Also added support for built-in..."
description: "Apache ManifoldCF 2.4 delivers 3 new features, 1 improvement, 10 bug fixes, including Help ES deal with dates properly. Also added support for built-in Repository Document attributes; Add missing mime types to..."
pubDate: 2016-04-23T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors"]
summary: "Apache ManifoldCF 2.4 delivers 3 new features, 1 improvement, 10 bug fixes, including Help ES deal with dates properly. Also added support for built-in Repository Document attributes; Add missing mime types to FileNet connector."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.4**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.4` |
| **Release Date** | April 23, 2016 |
| **Tracked Changes** | 14 items in `CHANGES.txt` (3 features, 1 improvements, 10 fixes) |
| **Contributors** | Markus Schuch, Karl Wright, Konstantin Avdeev, Radek Sklenicka, Olivier Tavard, Andrey Leybovich, Juan Pablo Diaz-Vaz, Chalitha Perera (+3 more) |

## New Features & Connectors

- [CONNECTORS-1275](https://issues.apache.org/jira/browse/CONNECTORS-1275) — Help ES deal with dates properly. Also added support for built-in Repository Document attributes. *(Andrey Leybovich, Karl Wright)*
- [CONNECTORS-1268](https://issues.apache.org/jira/browse/CONNECTORS-1268) — Add missing mime types to FileNet connector. *(Damien Picard)*
- [CONNECTORS-1267](https://issues.apache.org/jira/browse/CONNECTORS-1267) — Added enter key pressed event to the login page *(Muhammed Olgun)*

## Improvements & Upgrades

- [CONNECTORS-1272](https://issues.apache.org/jira/browse/CONNECTORS-1272) — Update _status command for Elastic Search to _stats. *(Andrey Leybovich, Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-1296](https://issues.apache.org/jira/browse/CONNECTORS-1296) — Revamp email notification connector to do SMTP and be more configurable. *(Markus Schuch, Karl Wright)*
- [CONNECTORS-1295](https://issues.apache.org/jira/browse/CONNECTORS-1295) — JCIFS connector ignoring max file length value sometimes. *(Konstantin Avdeev, Karl Wright)*
- [CONNECTORS-1293](https://issues.apache.org/jira/browse/CONNECTORS-1293) — Duplication of attribute names in the UI when multiple languages are installed in Documentum. *(Radek Sklenicka, Karl Wright)*
- [CONNECTORS-1288](https://issues.apache.org/jira/browse/CONNECTORS-1288) — SharePoint connector proxy password obfuscation was breaking this feature. *(Markus Schuch, Karl Wright)*
- [CONNECTORS-1284](https://issues.apache.org/jira/browse/CONNECTORS-1284) — SharePoint fields that do not have a different display name from their field name (or which are defined in some way as yet not well understood) were being overlooked in SharePoint crawling. *(Markus Schuch, Karl Wright)*
- [CONNECTORS-1283](https://issues.apache.org/jira/browse/CONNECTORS-1283) — "Document has no version" signal was not working. This problem has been around since MCF 1.8/2.0. The fix is simple but may change the functioning of some custom repository connectors. This fix also restores broken functionality in the MCF JDBC connector, when no document version query is provided. *(Markus Schuch, Karl Wright)*
- [CONNECTORS-1282](https://issues.apache.org/jira/browse/CONNECTORS-1282) — Missing translation for Metadata Adjuster. *(Markus Schuch, Karl Wright)*
- [CONNECTORS-1281](https://issues.apache.org/jira/browse/CONNECTORS-1281) — SQLServer under JTDS throws AbstractMethodException. *(Olivier Tavard, Karl Wright)*
- [CONNECTORS-1271](https://issues.apache.org/jira/browse/CONNECTORS-1271) — Broken AmazonCloudSearch connector. *(Juan Pablo Diaz-Vaz, Karl Wright)*
- [CONNECTORS-1270](https://issues.apache.org/jira/browse/CONNECTORS-1270) — Contribute OpenNLP transformation connector. *(Chalitha Perera, Rafa Haro, Karl Wright)*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
