---
title: "Apache ManifoldCF 2.27 Released: Official Docker Support, ManifoldCF SDK Launch, and GitHub Actions CI/CD"
description: "Apache ManifoldCF 2.27 marks a major modernization of the project's developer and deployment ecosystem: introducing official Docker image support (apache/manifoldcf), launching the Apache ManifoldCF SDK for building..."
pubDate: 2024-09-26T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Docker", "SDK", "CI/CD"]
summary: "Apache ManifoldCF 2.27 marks a major modernization of the project's developer and deployment ecosystem: introducing official Docker image support (apache/manifoldcf), launching the Apache ManifoldCF SDK for building custom connectors with Maven and Docker, migrating CI/CD from Travis-CI to GitHub Actions, and initiating the website migration to GitHub."
featured: false
---
## Release Overview

Apache ManifoldCF 2.27 marks a major modernization of the project's developer and deployment ecosystem: introducing official **Docker image support** (`apache/manifoldcf`), launching the **Apache ManifoldCF SDK** for building custom connectors with Maven and Docker, migrating CI/CD from Travis-CI to **GitHub Actions**, and initiating the website migration to GitHub.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.27` |
| **Release Date** | September 26, 2024 |
| **Tracked Changes** | 9 items in `CHANGES.txt` (2 features, 1 improvements, 6 fixes) |
| **Contributors** | Piergiorgio Lucidi, YYTVicky, Guylaine Bassett, Markus Schuch |

## Official Release Notes

### Highlights

- [CONNECTORS-1750] - Build broken due to the Nuxeo Maven repo not available
- [CONNECTORS-1751] - HDFS Connector - Maven build issue
- [CONNECTORS-1753] - ant make-core-deps fails
- [CONNECTORS-1755] - Copyright footer must be updated
- [CONNECTORS-1492] - Add support for Docker
- [CONNECTORS-1706] - ManifoldCF SDK
- [CONNECTORS-1757] - GTS Connector - Add comment to warn it is not secure
- [CONNECTORS-1744] - Migrate away from Travis-CI
- [CONNECTORS-1754] - Converting release scripts to GitHub workflows
- [CONNECTORS-1756] - Migrating the website on GitHub

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
