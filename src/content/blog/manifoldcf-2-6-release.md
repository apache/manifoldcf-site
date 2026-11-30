---
title: "Apache ManifoldCF 2.6 Released: Update the Compatibility Matrix"
description: "Apache ManifoldCF 2.6 delivers 3 improvements, 12 bug fixes, including Update the Compatibility Matrix; Fix MySQL and Sybase handling in the JDBC connector and authority connector."
pubDate: 2016-12-30T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors"]
summary: "Apache ManifoldCF 2.6 delivers 3 improvements, 12 bug fixes, including Update the Compatibility Matrix; Fix MySQL and Sybase handling in the JDBC connector and authority connector."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.6**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.6` |
| **Release Date** | December 30, 2016 |
| **Tracked Changes** | 15 items in `CHANGES.txt` (0 features, 3 improvements, 12 fixes) |
| **Contributors** | Furkan KAMACI, Cathal Mcguinness, Karl Wright, Markus Schuch, Piergiorgio Lucidi, Julien Massiera, Odilo Oehmichen, Rüdiger Kurz (+6 more) |

## Improvements & Upgrades

- [CONNECTORS-1336](https://issues.apache.org/jira/browse/CONNECTORS-1336) — Update the Compatibility Matrix *(Piergiorgio Lucidi)*
- [CONNECTORS-1338](https://issues.apache.org/jira/browse/CONNECTORS-1338) — Upgrade to SolrJ 6.3.0. *(Shinichiro Abe)*
- [CONNECTORS-1337](https://issues.apache.org/jira/browse/CONNECTORS-1337) — Update POI jars to make them consistent with Tika 1.13. *(Olivier Tavard)*

## Notable Bug Fixes

- [CONNECTORS-1360](https://issues.apache.org/jira/browse/CONNECTORS-1360) — Fix MySQL and Sybase handling in the JDBC connector and authority connector. *(Furkan KAMACI)*
- [CONNECTORS-1362](https://issues.apache.org/jira/browse/CONNECTORS-1362) — Don't output the stage_id field for jobs in the API. It's not accepted for readback. *(Cathal Mcguinness, Karl Wright)*
- [CONNECTORS-1361](https://issues.apache.org/jira/browse/CONNECTORS-1361) — The max_interval job field was missing from the API. *(Cathal Mcguinness, Karl Wright)*
- [CONNECTORS-1357](https://issues.apache.org/jira/browse/CONNECTORS-1357) — Delete button doesn't work on listnotifications *(Markus Schuch)*
- [CONNECTORS-1355](https://issues.apache.org/jira/browse/CONNECTORS-1355) — Missing code for API deletion of mapping and transformation connections. *(Julien Massiera, Karl Wright)*
- [CONNECTORS-1344](https://issues.apache.org/jira/browse/CONNECTORS-1344) — Adds Slack Notification Connector *(Odilo Oehmichen, Markus Schuch, Rüdiger Kurz)*
- [CONNECTORS-1349](https://issues.apache.org/jira/browse/CONNECTORS-1349) — Fix the modified_date and original_size Solr attributes. *(Cihad Guzel)*
- [CONNECTORS-1343](https://issues.apache.org/jira/browse/CONNECTORS-1343) — Allow maximum year in report UI to be set based on current year. *(Markus Schuch)*
- [CONNECTORS-1342](https://issues.apache.org/jira/browse/CONNECTORS-1342) — Bad UI logic for "path" field in livelink connector. *(Lena Gurevich, Karl Wright)*
- [CONNECTORS-1341](https://issues.apache.org/jira/browse/CONNECTORS-1341) — Bad logic in jira connector disables document indexing. *(Chalitha Perera)*
- [CONNECTORS-1325](https://issues.apache.org/jira/browse/CONNECTORS-1325) — Another example of bad XML from Microsoft has been found and worked around. *(Konstantin Avdeev, Karl Wright)*
- [CONNECTORS-1340](https://issues.apache.org/jira/browse/CONNECTORS-1340) — Revise connection strings for sybase and for Oracle. It's not clear why these were working before, given the change. *(Julien Massiera)*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
