---
title: "Apache ManifoldCF 2.11 Released: Support Solrj 7.4.0"
description: "Apache ManifoldCF 2.11 delivers 1 improvement, 12 bug fixes, including Support Solrj 7.4.0; Fix problems with Solrj 7.4.0 integration."
pubDate: 2018-09-28T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors"]
summary: "Apache ManifoldCF 2.11 delivers 1 improvement, 12 bug fixes, including Support Solrj 7.4.0; Fix problems with Solrj 7.4.0 integration."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.11**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.11` |
| **Release Date** | September 28, 2018 |
| **Tracked Changes** | 13 items in `CHANGES.txt` (0 features, 1 improvements, 12 fixes) |
| **Contributors** | Julien Massiera, Karl Wright, Kishore Kumar, Irindu Nugawela, Piergiorgio Lucidi, James Thomas, Mike Hugo, Steph van Schwalk |

## Improvements & Upgrades

- [CONNECTORS-1531](https://issues.apache.org/jira/browse/CONNECTORS-1531) — Support Solrj 7.4.0. *(Julien Massiera, Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-1533](https://issues.apache.org/jira/browse/CONNECTORS-1533) — Fix problems with Solrj 7.4.0 integration. *(Julien Massiera, Karl Wright)*
- [CONNECTORS-1528](https://issues.apache.org/jira/browse/CONNECTORS-1528) — Fix Canonicalization tab in Web Connector, and add IIS support (map to lowercase and collapse multiple slashes to one). *(Kishore Kumar, Karl Wright)*
- [CONNECTORS-1490](https://issues.apache.org/jira/browse/CONNECTORS-1490) — GSOC MongoDB Output Connector *(Irindu Nugawela, Piergiorgio Lucidi)*
- [CONNECTORS-1517](https://issues.apache.org/jira/browse/CONNECTORS-1517) — Documentum mimetypes form didn't allow for no restrictions *(James Thomas, Karl Wright)*
- [CONNECTORS-1520](https://issues.apache.org/jira/browse/CONNECTORS-1520) — Transformation connector registration and de-registration was broken due to early cut/paste error. *(Mike Hugo)*
- [CONNECTORS-1518](https://issues.apache.org/jira/browse/CONNECTORS-1518) — Elastic search without mapper attachment did not stream document. *(Steph van Schwalk)*
- [CONNECTORS-1514](https://issues.apache.org/jira/browse/CONNECTORS-1514) — Fix MCF Combined Service UI *(Kishore Kumar)*
- [CONNECTORS-1513](https://issues.apache.org/jira/browse/CONNECTORS-1513) — Fix SeleniumTester clickTab method *(Karl Wright, Kishore Kumar)*
- [CONNECTORS-1512](https://issues.apache.org/jira/browse/CONNECTORS-1512) — Fix NPE in documentum connector when a document is removed from the Documentum repository (not deleted, completely removed).
- [CONNECTORS-1510](https://issues.apache.org/jira/browse/CONNECTORS-1510) — Fix NPE in solr connector with null mime type.
- [CONNECTORS-1507](https://issues.apache.org/jira/browse/CONNECTORS-1507) — Restarting the cluster could leave documents that were formerly active in PENDING or PENDINGPURGATORY without document priorities.
- [CONNECTORS-1503](https://issues.apache.org/jira/browse/CONNECTORS-1503) — Fix for Solr standard update handler parameter transmission to Solr.

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
