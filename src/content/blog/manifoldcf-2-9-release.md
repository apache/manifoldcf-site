---
title: "Apache ManifoldCF 2.9 Released: Update to use SolrJ 7.0.0. This required some revision to the connector,..."
description: "Apache ManifoldCF 2.9 delivers 1 improvement, 13 bug fixes, including Update to use SolrJ 7.0.0. This required some revision to the connector, and also to make zookeeper.jar available to all connectors as a root..."
pubDate: 2017-12-22T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Security"]
summary: "Apache ManifoldCF 2.9 delivers 1 improvement, 13 bug fixes, including Update to use SolrJ 7.0.0. This required some revision to the connector, and also to make zookeeper.jar available to all connectors as a root dependency; Correct classpath for running alfresco-webscript tests."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.9**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.9` |
| **Release Date** | December 22, 2017 |
| **Tracked Changes** | 14 items in `CHANGES.txt` (0 features, 1 improvements, 13 fixes) |
| **Contributors** | Shinichiro Abe, Karl Wright, Markus Schuch, Phillip Rhodes, David Hotchkiss, Julien Massiera, Adrian Conlon |

## Improvements & Upgrades

- [CONNECTORS-1458](https://issues.apache.org/jira/browse/CONNECTORS-1458) — Update to use SolrJ 7.0.0. This required some revision to the connector, and also to make zookeeper.jar available to all connectors as a root dependency. *(Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-1479](https://issues.apache.org/jira/browse/CONNECTORS-1479) — Correct classpath for running alfresco-webscript tests. *(Shinichiro Abe, Karl Wright)*
- [CONNECTORS-1478](https://issues.apache.org/jira/browse/CONNECTORS-1478) — Proprietary example missing CSS style files. *(Markus Schuch, Karl Wright)*
- [CONNECTORS-1473](https://issues.apache.org/jira/browse/CONNECTORS-1473) — Alfresco authority did not return user token, just groups. *(Phillip Rhodes, Karl Wright)*
- [CONNECTORS-1471](https://issues.apache.org/jira/browse/CONNECTORS-1471) — File system output connector's delete method was completely broken. *(David Hotchkiss)*
- [CONNECTORS-1469](https://issues.apache.org/jira/browse/CONNECTORS-1469) — The slack notification connector is now properly integrated into the maven build. *(Markus Schuch)*
- [CONNECTORS-1468](https://issues.apache.org/jira/browse/CONNECTORS-1468) — Adds Rocket.Chat Notification Connector *(Markus Schuch)*
- [CONNECTORS-1459](https://issues.apache.org/jira/browse/CONNECTORS-1459) — Allow the Tika service to override the mime type in the metadata. *(Julien Massiera)*
- [CONNECTORS-1453](https://issues.apache.org/jira/browse/CONNECTORS-1453) — Integrate poi 3.17, which seems to fix the classloader issue in 3.15. Reverted the reassignment of poi and dependencies to root-level classpath accordingly. *(Karl Wright)*
- [CONNECTORS-1456](https://issues.apache.org/jira/browse/CONNECTORS-1456) — Tentative fix for API issue exporting jobs in JSON format. Basically, simple valued array elements did not work. *(Adrian Conlon, Karl Wright)*
- [CONNECTORS-1455](https://issues.apache.org/jira/browse/CONNECTORS-1455) — Eventually skip a locked shared drive file, rather than aborting the job. *(Julien Massiera, Karl Wright)*
- [CONNECTORS-1452](https://issues.apache.org/jira/browse/CONNECTORS-1452) — The runzookeeper.bat/runzookeeper.sh scripts were not properly starting zookeeper, because the zookeeper "main process" uses log4j 1.2.x methods not compatible with the log4j-1.2-api shim. We have to include a 1.2.x jar and use that when starting the zookeeper process. *(Karl Wright)*
- [CONNECTORS-1451](https://issues.apache.org/jira/browse/CONNECTORS-1451) — Tika extractor was causing some out-of-memory events to occur for simple crawls, so I increased the default memory allocated in the examples to 512M. *(Karl Wright)*
- [CONNECTORS-1450](https://issues.apache.org/jira/browse/CONNECTORS-1450) — Tika extractor cannot process MS Office files due to a dependency problem. The dependency issue is that poi-ooxml-schemas is apparently accessed via reflection, and the class lookup does not apparently use the current classloader, but rather some other classloader. This requires the entire poi* set of jars, and all dependencies, to be included in ManifoldCF's core jar list. *(Karl Wright)*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
