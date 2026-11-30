---
title: "Apache ManifoldCF 2.30 Released: OpenJDK 21 Upgrade, Nuxeo Client 3.2, and Leaner Docker Images"
description: "Apache ManifoldCF 2.30 represents a major stepping-stone release in the platform's modernization journey, upgrading the runtime baseline to OpenJDK 21, slimming down the official Docker images, upgrading the Nuxeo..."
pubDate: 2026-04-11T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Java 21", "Docker", "Connectors"]
summary: "Apache ManifoldCF 2.30 represents a major stepping-stone release in the platform's modernization journey, upgrading the runtime baseline to OpenJDK 21, slimming down the official Docker images, upgrading the Nuxeo Java Client to 3.2.0, and resolving critical stability bugs in pipeline UI handling, MySQL/MariaDB transaction rollbacks, and the reprioritization tracker."
featured: false
---
## Release Overview

Apache ManifoldCF 2.30 represents a major stepping-stone release in the platform's modernization journey, upgrading the runtime baseline to **OpenJDK 21**, slimming down the official Docker images, upgrading the Nuxeo Java Client to 3.2.0, and resolving critical stability bugs in pipeline UI handling, MySQL/MariaDB transaction rollbacks, and the reprioritization tracker.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.30` |
| **Release Date** | April 11, 2026 |
| **Tracked Changes** | 7 items in `CHANGES.txt` (0 features, 4 improvements, 3 fixes) |
| **Contributors** | Piergiorgio Lucidi, Markus Schuch |

## Official Release Notes

### Bug

- [CONNECTORS-1720](https://issues.apache.org/jira/browse/CONNECTORS-1720) — Fatal Error due to NPE in RepriorizationTracker
- [CONNECTORS-1773](https://issues.apache.org/jira/browse/CONNECTORS-1773) — Bug in Manifoldcf UI when 2 same connectors are in the pipeline
- [CONNECTORS-1780](https://issues.apache.org/jira/browse/CONNECTORS-1780) — JNA version diverges between maven POM and ant distribution
- [CONNECTORS-1781](https://issues.apache.org/jira/browse/CONNECTORS-1781) — Possible NullPointerException on rollbackCurrentTransaction for MySQL/MariaDB

### Task

- [CONNECTORS-1779](https://issues.apache.org/jira/browse/CONNECTORS-1779) — Upgrade to OpenJDK 21
- [CONNECTORS-1782](https://issues.apache.org/jira/browse/CONNECTORS-1782) — Upgrade Nuxeo Java Client to version 3.2.0
- [CONNECTORS-1783](https://issues.apache.org/jira/browse/CONNECTORS-1783) — Lighten the Docker image by removing unnecessary files

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
