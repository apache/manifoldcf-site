---
title: "Apache ManifoldCF 2.14 Released: Add ability to extract links from application/xml documents"
description: "Apache ManifoldCF 2.14 delivers 1 new feature, 2 improvements, 11 bug fixes, including Add ability to extract links from application/xml documents; Update MySQL driver version."
pubDate: 2019-10-03T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors"]
summary: "Apache ManifoldCF 2.14 delivers 1 new feature, 2 improvements, 11 bug fixes, including Add ability to extract links from application/xml documents; Update MySQL driver version."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.14**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.14` |
| **Release Date** | October 03, 2019 |
| **Tracked Changes** | 14 items in `CHANGES.txt` (1 features, 2 improvements, 11 fixes) |
| **Contributors** | Julien Massiera, Karl Wright, Markus Schuch, Michael Cizmar, Furkan Kamaci, Olivier Tavard, Glenn Laenen |

## New Features & Connectors

- [CONNECTORS-1620](https://issues.apache.org/jira/browse/CONNECTORS-1620) — Add ability to extract links from application/xml documents. *(Markus Schuch)*

## Improvements & Upgrades

- [CONNECTORS-1611](https://issues.apache.org/jira/browse/CONNECTORS-1611) — Update MySQL driver version. *(Furkan Kamaci)*
- [CONNECTORS-1616](https://issues.apache.org/jira/browse/CONNECTORS-1616) — Improve error reporting for confluence authority. *(Karl Wright, Julien Massiera)*

## Notable Bug Fixes

- [CONNECTORS-1623](https://issues.apache.org/jira/browse/CONNECTORS-1623) — Harden HTML parser against stuff in SCRIPT tags that looks like tags. *(Julien Massiera, Karl Wright)*
- [CONNECTORS-1566](https://issues.apache.org/jira/browse/CONNECTORS-1566) — Develop csws connector to replace deprecated LiveLink connector. *(Markus Schuch, Karl Wright)*
- [CONNECTORS-1621](https://issues.apache.org/jira/browse/CONNECTORS-1621) — Fix broken ability to index Tika-extracted documents in Solr. *(Markus Schuch, Karl Wright)*
- [CONNECTORS-1619](https://issues.apache.org/jira/browse/CONNECTORS-1619) — Fixes the elasticsearch output connector not to invalidate the password when saving the configuration. *(Michael Cizmar, Markus Schuch)*
- [CONNECTORS-1618](https://issues.apache.org/jira/browse/CONNECTORS-1618) — Fix all malformed javadoc comments that broke the maven javadoc build. *(Markus Schuch)*
- [CONNECTORS-1614](https://issues.apache.org/jira/browse/CONNECTORS-1614) — Delete parameter for Generic Connector was broken. *(Olivier Tavard)*
- [CONNECTORS-1613](https://issues.apache.org/jira/browse/CONNECTORS-1613) — Fix metadata AIOOBE exception in JDBC connector. *(Karl Wright)*
- [CONNECTORS-1519](https://issues.apache.org/jira/browse/CONNECTORS-1519) — Fix ElasticSearch connector HTTP PUT operations to work in an authorization environment without getting errors. *(Glenn Laenen)*
- [CONNECTORS-1612](https://issues.apache.org/jira/browse/CONNECTORS-1612) — JCIFS connector: adopt a single retry with a three-hour wait for unknown SMB errors. *(Karl Wright)*
- [CONNECTORS-1609](https://issues.apache.org/jira/browse/CONNECTORS-1609) — SharePoint: Treat document fetch 403 and 503 errors as meaning insufficient permissions, and skip the document. *(Karl Wright)*
- [CONNECTORS-1605](https://issues.apache.org/jira/browse/CONNECTORS-1605) — HTML-extractor: Use body tag if specified tag is not available. *(Olivier Tavard)*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
