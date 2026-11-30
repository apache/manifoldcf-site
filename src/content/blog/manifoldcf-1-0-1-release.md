---
title: "Apache ManifoldCF 1.0.1 Released: Point Bugfix & Stability Release"
description: "Apache ManifoldCF 1.0.1 delivers 1 improvement, 2 bug fixes, including Rework the how-to-build-and-deploy documentation page to be clearer and also cover the combined war; Alfresco maven build is broken."
pubDate: 2012-10-18T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Bugfix"]
summary: "Apache ManifoldCF 1.0.1 delivers 1 improvement, 2 bug fixes, including Rework the how-to-build-and-deploy documentation page to be clearer and also cover the combined war; Alfresco maven build is broken."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 1.0.1**. This release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `1.0.1` |
| **Release Date** | October 18, 2012 |
| **Tracked Changes** | 3 items in `CHANGES.txt` (0 features, 1 improvements, 2 fixes) |
| **Contributors** | Piergiorgio Lucidi, Martin Gielow, Karl Wright |

## Improvements & Upgrades

- [CONNECTORS-546](https://issues.apache.org/jira/browse/CONNECTORS-546) — Rework the how-to-build-and-deploy documentation page to be clearer and also cover the combined war. *(Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-555](https://issues.apache.org/jira/browse/CONNECTORS-555) — Alfresco maven build is broken *(Piergiorgio Lucidi)*
- [CONNECTORS-551](https://issues.apache.org/jira/browse/CONNECTORS-551) — Resetting agents process causes job's seed documents to be flipped into the PURGATORY state, which in turn may cause the documents to be deleted and the job to be shut down if the seed documents are the only documents. *(Martin Gielow, Karl Wright)*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
