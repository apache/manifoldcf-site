---
title: "Apache ManifoldCF 2.8 Released: Add support for created date in File System connector"
description: "Apache ManifoldCF 2.8 delivers 6 new features, 2 improvements, 21 bug fixes, including Add support for created date in File System connector; Add pipeline specification to ES connector."
pubDate: 2017-08-18T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors"]
summary: "Apache ManifoldCF 2.8 delivers 6 new features, 2 improvements, 21 bug fixes, including Add support for created date in File System connector; Add pipeline specification to ES connector."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.8**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.8` |
| **Release Date** | August 18, 2017 |
| **Tracked Changes** | 29 items in `CHANGES.txt` (6 features, 2 improvements, 21 fixes) |
| **Contributors** | Kishore Kumar, Karl Wright, Ty Taylor, Tamizh Kumaran Thamizharasan, Steph van Schalkwyk, Kenta Kasahara, Piergiorgio Lucidi, Marisol Redondo (+9 more) |

## New Features & Connectors

- [CONNECTORS-1440](https://issues.apache.org/jira/browse/CONNECTORS-1440) — Add support for created date in File System connector. *(Steph van Schalkwyk, Karl Wright)*
- [CONNECTORS-1433](https://issues.apache.org/jira/browse/CONNECTORS-1433) — Add pipeline specification to ES connector. *(Steph van Schalkwyk, Karl Wright)*
- [CONNECTORS-1428](https://issues.apache.org/jira/browse/CONNECTORS-1428) — Add support for configuring Tika extractor. *(Julien Massiera, Karl Wright)*
- [CONNECTORS-1425](https://issues.apache.org/jira/browse/CONNECTORS-1425) — Add tikaservice transformation connector. *(Julien Massiera, Karl Wright)*
- [CONNECTORS-1424](https://issues.apache.org/jira/browse/CONNECTORS-1424) — Add contentlimiter transformation connector. *(Julien Massiera)*
- [CONNECTORS-1403](https://issues.apache.org/jira/browse/CONNECTORS-1403) — Implement improved UI for web connector. *(Kishore Kumar)*

## Improvements & Upgrades

- [CONNECTORS-1447](https://issues.apache.org/jira/browse/CONNECTORS-1447) — Update postgresql driver to the most current version. This should allow error free operation with Postgresql versions back to version 8. *(Karl Wright)*
- [CONNECTORS-1431](https://issues.apache.org/jira/browse/CONNECTORS-1431) — Support different versions of ES (including 5.x and up). *(Karl Wright, Hans Van Goethem)*

## Notable Bug Fixes

- [CONNECTORS-1445](https://issues.apache.org/jira/browse/CONNECTORS-1445) — Fix timezone handling in reports to use browser timezone and add a timezone field for the editjob schedule page as well. *(Kishore Kumar, Karl Wright)*
- [CONNECTORS-1446](https://issues.apache.org/jira/browse/CONNECTORS-1446) — Confluence connector's UI was broken; protocol selection was not working. *(Ty Taylor, Karl Wright)*
- [CONNECTORS-1444](https://issues.apache.org/jira/browse/CONNECTORS-1444) — Documentum connector needs the ability to skip corrupted files. *(Tamizh Kumaran Thamizharasan, Karl Wright)*
- [CONNECTORS-1438](https://issues.apache.org/jira/browse/CONNECTORS-1438) — Wrong content-type parse in Solr connector caused failure when content type contained a charset. *(Kenta Kasahara, Karl Wright)*
- [CONNECTORS-1436](https://issues.apache.org/jira/browse/CONNECTORS-1436) — Porting of CMIS Output Connector from 2.6 to 2.8 *(Piergiorgio Lucidi)*
- [CONNECTORS-1434](https://issues.apache.org/jira/browse/CONNECTORS-1434) — Escape filenames in Solr Http headers to match spec. This is a workaround for a fix that really should be in HttpClient. *(Karl Wright, Tamizh Kumaran Thamizharasan)*
- [CONNECTORS-1432](https://issues.apache.org/jira/browse/CONNECTORS-1432) — Fix deleting stale check methods from window object *(Steph van Schalkwyk, Karl Wright, Kishore Kumar)*
- [CONNECTORS-1251](https://issues.apache.org/jira/browse/CONNECTORS-1251) — Fix encoding issues with confluence connector. *(Marisol Redondo, Karl Wright)*
- [CONNECTORS-1426](https://issues.apache.org/jira/browse/CONNECTORS-1426) — Fix New UI to prevent Bootstrap tab click event. *(Karl Wright, Kishore Kumar)*
- [CONNECTORS-1423](https://issues.apache.org/jira/browse/CONNECTORS-1423) — Fix the new UI to add certificates to connections with certificate stores. *(Karl Wright, Kishore Kumar)*
- [CONNECTORS-1422](https://issues.apache.org/jira/browse/CONNECTORS-1422) — Fix an HTML problem in SharePoint metadata UI. *(David Hotchkiss)*
- [CONNECTORS-1421](https://issues.apache.org/jira/browse/CONNECTORS-1421) — Have email connector retry when the connection is not established properly. *(Cihad Guzel, Karl Wright)*
- [CONNECTORS-1418](https://issues.apache.org/jira/browse/CONNECTORS-1418) — Build .less files into style.css as part of the build. *(Kishore Kumar, Karl Wright)*
- [CONNECTORS-1420](https://issues.apache.org/jira/browse/CONNECTORS-1420) — Fix the email connector's date range code. *(Cihad Guzel)*
- [CONNECTORS-1419](https://issues.apache.org/jira/browse/CONNECTORS-1419) — Handle the JDBC no-version-query case so that deletes work. *(Julien Massiera, Karl Wright)*
- *...and 6 additional bug fixes in `CHANGES.txt`.*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
