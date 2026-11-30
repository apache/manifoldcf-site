---
title: "Apache ManifoldCF 2.29 Released: Amazon S3 Fixes, Windows Repository Reliability, and Build Alignment"
description: "Apache ManifoldCF 2.29 delivers targeted connector and build improvements, fixing Amazon S3 bucket exclusion filtering, Windows repository handling, ASF release KEYS compliance, and aligning dependency versions..."
pubDate: 2025-09-12T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors", "Build"]
summary: "Apache ManifoldCF 2.29 delivers targeted connector and build improvements, fixing Amazon S3 bucket exclusion filtering, Windows repository handling, ASF release KEYS compliance, and aligning dependency versions between Maven pom.xml and Apache Ant build.xml."
featured: false
---
## Release Overview

Apache ManifoldCF 2.29 delivers targeted connector and build improvements, fixing Amazon S3 bucket exclusion filtering, Windows repository handling, ASF release `KEYS` compliance, and aligning dependency versions between Maven `pom.xml` and Apache Ant `build.xml`.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.29` |
| **Release Date** | September 12, 2025 |
| **Tracked Changes** | 6 items in `CHANGES.txt` (0 features, 1 improvements, 5 fixes) |
| **Contributors** | Piergiorgio Lucidi, Mingchun Zhao, Mario Bisonti, Sebb, PJ Fanning |

## Official Release Notes

### Bug

- [CONNECTORS-1674](https://issues.apache.org/jira/browse/CONNECTORS-1674) — KEYS file must be called KEYS
- [CONNECTORS-1772](https://issues.apache.org/jira/browse/CONNECTORS-1772) — Error with Windows repository
- [CONNECTORS-1775](https://issues.apache.org/jira/browse/CONNECTORS-1775) — The 'exclude buckets' option in the Amazon S3 repository connector does not work
- [CONNECTORS-1776](https://issues.apache.org/jira/browse/CONNECTORS-1776) — Update Copyright footer to 2025

### Improvement

- [CONNECTORS-1663](https://issues.apache.org/jira/browse/CONNECTORS-1663) — Use shared KEYS file
- [CONNECTORS-1718](https://issues.apache.org/jira/browse/CONNECTORS-1718) — match up dependency versions in pom.xml with build.xml

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
