---
title: "Apache ManifoldCF 2.10 Released: HTML Extractor transformation connector contribution"
description: "Apache ManifoldCF 2.10 delivers 4 new features, 3 improvements, 4 bug fixes, including HTML Extractor transformation connector contribution; Add dynamic snippet for the next Apache event."
pubDate: 2018-04-19T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors", "Security"]
summary: "Apache ManifoldCF 2.10 delivers 4 new features, 3 improvements, 4 bug fixes, including HTML Extractor transformation connector contribution; Add dynamic snippet for the next Apache event."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.10**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.10` |
| **Release Date** | April 19, 2018 |
| **Tracked Changes** | 11 items in `CHANGES.txt` (4 features, 3 improvements, 4 fixes) |
| **Contributors** | Olivier Tavard, Piergiorgio Lucidi, Luis Cabaceira, Karl Wright, Damien Collis, Richard Wardrobe, Maxence SAUNIER, Kishore Kumar (+1 more) |

## New Features & Connectors

- [CONNECTORS-1500](https://issues.apache.org/jira/browse/CONNECTORS-1500) — HTML Extractor transformation connector contribution *(Olivier Tavard)*
- [CONNECTORS-1501](https://issues.apache.org/jira/browse/CONNECTORS-1501) — Add dynamic snippet for the next Apache event *(Piergiorgio Lucidi)*
- [CONNECTORS-1356](https://issues.apache.org/jira/browse/CONNECTORS-1356) — Initial implementation of the CMIS Output Connector *(Piergiorgio Lucidi)*
- [CONNECTORS-1462](https://issues.apache.org/jira/browse/CONNECTORS-1462) — Add support for rootPath attribute in File System Connector repository *(Luis Cabaceira)*

## Improvements & Upgrades

- [CONNECTORS-1437](https://issues.apache.org/jira/browse/CONNECTORS-1437) — Documentation for the CMIS Output Connector *(Piergiorgio Lucidi)*
- [CONNECTORS-1482](https://issues.apache.org/jira/browse/CONNECTORS-1482) — Improve solr connector handling of include/exclude for mime types to be case insenstive and to actually reject documents if upstream connector ignores or doesn't call checkMimeTypeIndexable().
- [CONNECTORS-1476](https://issues.apache.org/jira/browse/CONNECTORS-1476) — TLS/SSL support for MySQL/MariaDB database connections *(Markus Schuch)*

## Notable Bug Fixes

- [CONNECTORS-1499](https://issues.apache.org/jira/browse/CONNECTORS-1499) — Reading in JSON in exported format did not preserve the order because the new JSON parser does things in hash order for keys in objects. The fix is to use the more verbose alternate form if there's any possibility of order dependency being needed. *(Karl Wright)*
- [CONNECTORS-1493](https://issues.apache.org/jira/browse/CONNECTORS-1493) — Jira connector could not fetch acls. *(Damien Collis, Karl Wright)*
- [CONNECTORS-1488](https://issues.apache.org/jira/browse/CONNECTORS-1488) — Use a mime type that ElasticSearch 6.x allows. *(Richard Wardrobe)*
- [CONNECTORS-1485](https://issues.apache.org/jira/browse/CONNECTORS-1485) — Prevent Form submit on Enter key press *(Maxence SAUNIER, Kishore Kumar)*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
