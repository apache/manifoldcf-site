---
title: "Apache ManifoldCF 2.12 Released: Add SSL and basic auth support to ElasticSearch connector"
description: "Apache ManifoldCF 2.12 delivers 2 new features, 3 improvements, 8 bug fixes, including Add SSL and basic auth support to ElasticSearch connector; Add switch to let user select the Version Policy to be applied to..."
pubDate: 2018-12-20T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors", "Security"]
summary: "Apache ManifoldCF 2.12 delivers 2 new features, 3 improvements, 8 bug fixes, including Add SSL and basic auth support to ElasticSearch connector; Add switch to let user select the Version Policy to be applied to ingested documents."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.12**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.12` |
| **Release Date** | December 20, 2018 |
| **Tracked Changes** | 13 items in `CHANGES.txt` (2 features, 3 improvements, 8 fixes) |
| **Contributors** | Karl Wright, Tim Steenbeke, Steph van Schwalkwyk, Piergiorgio Lucidi, Shirai Takashi, Julien Massiera, Kishore Kumar, Douglas C. R. Paes (+1 more) |

## New Features & Connectors

- [CONNECTORS-1522](https://issues.apache.org/jira/browse/CONNECTORS-1522) — Add SSL and basic auth support to ElasticSearch connector. *(Karl Wright, Steph van Schwalkwyk)*
- [CONNECTORS-1542](https://issues.apache.org/jira/browse/CONNECTORS-1542) — Add switch to let user select the Version Policy to be applied to ingested documents *(Piergiorgio Lucidi)*

## Improvements & Upgrades

- [CONNECTORS-1551](https://issues.apache.org/jira/browse/CONNECTORS-1551) — Various changes and improvements for the Confluence connector. *(Shirai Takashi)*
- [CONNECTORS-1537](https://issues.apache.org/jira/browse/CONNECTORS-1537) — Numerous changes to GoogleDrive connector to support paths etc. *(Douglas C. R. Paes)*
- [CONNECTORS-1536](https://issues.apache.org/jira/browse/CONNECTORS-1536) — Update GoogleDrive connector to support Teams. *(Douglas C. R. Paes, Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-1562](https://issues.apache.org/jira/browse/CONNECTORS-1562) — HopDeleteDeps table was using NULL values instead of empty strings, but nothing else knew about this and therefore all queries involving invalidation that used empty strings would not work as expected. This was a long-standing problem, in effect since at least 2012. *(Karl Wright, Tim Steenbeke)*
- [CONNECTORS-1556](https://issues.apache.org/jira/browse/CONNECTORS-1556) — Modify retry strategy for Tika Service connector. *(Karl Wright)*
- [CONNECTORS-1548](https://issues.apache.org/jira/browse/CONNECTORS-1548) — CMIS output connector test fails with versioning state error *(Piergiorgio Lucidi)*
- [CONNECTORS-1549](https://issues.apache.org/jira/browse/CONNECTORS-1549) — Problem with API output JSON: losing order in child records. *(Julien Massiera, Karl Wright)*
- [CONNECTORS-1545](https://issues.apache.org/jira/browse/CONNECTORS-1545) — Fix UI - tab names are unescaped in javascript:SelectTab method *(Julien Massiera, Kishore Kumar)*
- [CONNECTORS-1541](https://issues.apache.org/jira/browse/CONNECTORS-1541) — Fix occasional zero-length CMIS output file. *(Douglas C. R. Paes)*
- [CONNECTORS-1543](https://issues.apache.org/jira/browse/CONNECTORS-1543) — Map illegal file name characters to '_'. *(Douglas C. R. Paes)*
- [CONNECTORS-1532](https://issues.apache.org/jira/browse/CONNECTORS-1532) — Documentum connector would not remove docs that were no longer eligible because of path changes or mime type changes. *(James Thomas, Karl Wright)*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
