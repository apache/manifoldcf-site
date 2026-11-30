---
title: "Apache ManifoldCF 2.22 Released: Add options to filter out metadata based on size in the Tika service connector"
description: "Apache ManifoldCF 2.22 delivers 2 new features, 1 improvement, 5 bug fixes, including Add options to filter out metadata based on size in the Tika service connector; Add activity records for URLs excluded by the web..."
pubDate: 2022-05-03T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors"]
summary: "Apache ManifoldCF 2.22 delivers 2 new features, 1 improvement, 5 bug fixes, including Add options to filter out metadata based on size in the Tika service connector; Add activity records for URLs excluded by the web connector."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.22**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.22` |
| **Release Date** | May 03, 2022 |
| **Tracked Changes** | 8 items in `CHANGES.txt` (2 features, 1 improvements, 5 fixes) |
| **Contributors** | Piergiorgio Lucidi, Julien Massiera, Markus Günther, Markus Schuch, Karl Wright |

## New Features & Connectors

- [CONNECTORS-1700](https://issues.apache.org/jira/browse/CONNECTORS-1700) — Add options to filter out metadata based on size in the Tika service connector. *(Julien Massiera)*
- [CONNECTORS-1665](https://issues.apache.org/jira/browse/CONNECTORS-1665) — Add activity records for URLs excluded by the web connector. *(Julien Massiera)*

## Improvements & Upgrades

- [CONNECTORS-1622](https://issues.apache.org/jira/browse/CONNECTORS-1622) — Upgrade to Tika 1.28.1. *(Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-1705](https://issues.apache.org/jira/browse/CONNECTORS-1705) — CMIS Integration Test suite is broken. *(Piergiorgio Lucidi)*
- [CONNECTORS-1703](https://issues.apache.org/jira/browse/CONNECTORS-1703) — The Tika metadata service is now able to report X-TIKA:WARN:truncated_metadata warnings in the history. *(Julien Massiera)*
- [CONNECTORS-1701](https://issues.apache.org/jira/browse/CONNECTORS-1701) — Add date info on OOM Error in WorkerThread. *(Julien Massiera)*
- [CONNECTORS-1694](https://issues.apache.org/jira/browse/CONNECTORS-1694) — Enforce preemptive basic auth for Solr output connector. *(Markus Günther, Markus Schuch)*
- [CONNECTORS-1693](https://issues.apache.org/jira/browse/CONNECTORS-1693) — Fix for the solr output connector to support basic authentication without realm scope. *(Markus Günther, Markus Schuch)*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
