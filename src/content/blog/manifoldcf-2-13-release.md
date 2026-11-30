---
title: "Apache ManifoldCF 2.13 Released: Add fixes for CSS preservation when opening in new tab in UI"
description: "Apache ManifoldCF 2.13 delivers 1 new feature, 1 improvement, 4 bug fixes, including Add fixes for CSS preservation when opening in new tab in UI; Upgrades commons-collections to 3.2.2. Please consider instructions..."
pubDate: 2019-05-01T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors", "Security"]
summary: "Apache ManifoldCF 2.13 delivers 1 new feature, 1 improvement, 4 bug fixes, including Add fixes for CSS preservation when opening in new tab in UI; Upgrades commons-collections to 3.2.2. Please consider instructions in https://commons.apache.org/proper/commons-collections/security-reports.html if your custom connector makes use of the org.apache.commons.collections.functors package."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.13**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.13` |
| **Release Date** | May 01, 2019 |
| **Tracked Changes** | 6 items in `CHANGES.txt` (1 features, 1 improvements, 4 fixes) |
| **Contributors** | Karl Wright, Cihad Guzel, Donald Van den Driessche, James Thomas, Markus Schuch, Kishore Kumar |

## New Features & Connectors

- [CONNECTORS-1506](https://issues.apache.org/jira/browse/CONNECTORS-1506) — Add fixes for CSS preservation when opening in new tab in UI. *(Kishore Kumar)*

## Improvements & Upgrades

- [CONNECTORS-1565](https://issues.apache.org/jira/browse/CONNECTORS-1565) — Upgrades commons-collections to 3.2.2. Please consider instructions in https://commons.apache.org/proper/commons-collections/security-reports.html if your custom connector makes use of the org.apache.commons.collections.functors package. *(Markus Schuch)*

## Notable Bug Fixes

- [CONNECTORS-1498](https://issues.apache.org/jira/browse/CONNECTORS-1498) — Redevelop the jcifs connector to use the newer jcifs-ng.jar. *(Karl Wright)*
- [CONNECTORS-1588](https://issues.apache.org/jira/browse/CONNECTORS-1588) — Apply override of jcifs properties only if they are not already specified. *(Cihad Guzel)*
- [CONNECTORS-1579](https://issues.apache.org/jira/browse/CONNECTORS-1579) — Fix for JDBC connector's incorrect tracking of rejected documents. *(Donald Van den Driessche, Karl Wright)*
- [CONNECTORS-1535](https://issues.apache.org/jira/browse/CONNECTORS-1535) — Modify documentum server script on Linux because otherwise dfc.properties can't be found. *(James Thomas)*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
