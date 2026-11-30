---
title: "Apache ManifoldCF 2.1 Released: Add session-based security for API"
description: "Apache ManifoldCF 2.1 delivers 4 new features, 9 improvements, 25 bug fixes, including Add session-based security for API; Add support for interruptible throttlers."
pubDate: 2015-05-04T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors", "Security"]
summary: "Apache ManifoldCF 2.1 delivers 4 new features, 9 improvements, 25 bug fixes, including Add session-based security for API; Add support for interruptible throttlers."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.1**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.1` |
| **Release Date** | May 04, 2015 |
| **Tracked Changes** | 38 items in `CHANGES.txt` (4 features, 9 improvements, 25 fixes) |
| **Contributors** | Arcadius Ahouansou, Karl Wright, Piergiorgio Lucidi, Kishore Kumar, Kamil Żyta, Jan van Haarst, Dmitry Bardin, Frank Brendel (+10 more) |

## New Features & Connectors

- [CONNECTORS-1177](https://issues.apache.org/jira/browse/CONNECTORS-1177) — Add session-based security for API. *(Jan van Haarst, Karl Wright)*
- [CONNECTORS-1139](https://issues.apache.org/jira/browse/CONNECTORS-1139) — Add support for interruptible throttlers. *(Karl Wright)*
- [CONNECTORS-1130](https://issues.apache.org/jira/browse/CONNECTORS-1130) — Add support for name/value document filtering in Documentum connector. *(Hemant Jain, Karl Wright)*
- [CONNECTORS-1119](https://issues.apache.org/jira/browse/CONNECTORS-1119) — Add support for notification connectors, and an email notification connector. *(Karl Wright)*

## Improvements & Upgrades

- [CONNECTORS-1176](https://issues.apache.org/jira/browse/CONNECTORS-1176) — Update SolrJ version. *(Karl Wright)*
- [CONNECTORS-1160](https://issues.apache.org/jira/browse/CONNECTORS-1160) — Update Livelink Connector HTML String to Velocity Template *(Kishore Kumar)*
- [CONNECTORS-1149](https://issues.apache.org/jira/browse/CONNECTORS-1149) — Minor typos in English documentation. *(KOIZUMI Satoru)*
- [CONNECTORS-1148](https://issues.apache.org/jira/browse/CONNECTORS-1148) — Update Japanese included-connectors document. *(KOIZUMI Satoru)*
- [CONNECTORS-1146](https://issues.apache.org/jira/browse/CONNECTORS-1146) — Improve Japanese concepts document. *(KOIZUMI Satoru)*
- [CONNECTORS-1140](https://issues.apache.org/jira/browse/CONNECTORS-1140) — Improve Japanese documentation. *(KOIZUMI Satoru)*
- [CONNECTORS-1136](https://issues.apache.org/jira/browse/CONNECTORS-1136) — Update the user documentation to account for changes in the metadata adjuster transformer. *(Karl Wright)*
- [CONNECTORS-1135](https://issues.apache.org/jira/browse/CONNECTORS-1135) — Update Japanese translations for JCIFS connector. *(KOIZUMI Satoru)*
- [CONNECTORS-1132](https://issues.apache.org/jira/browse/CONNECTORS-1132) — Update documentation for notification connections. *(Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-1191](https://issues.apache.org/jira/browse/CONNECTORS-1191) — Unexpected job status 34, due to a race condition. Jobs shutting down and being aborted at the same time could wind up in a state where repeated exceptions would be thrown. *(Arcadius Ahouansou, Karl Wright)*
- [CONNECTORS-1190](https://issues.apache.org/jira/browse/CONNECTORS-1190) — Broken dependencies in solr connector maven build caused tests to fail under maven. *(Piergiorgio Lucidi, Karl Wright)*
- [CONNECTORS-1187](https://issues.apache.org/jira/browse/CONNECTORS-1187) — Handle "File in Use" error properly in JCIFS connector. *(Karl Wright)*
- [CONNECTORS-1186](https://issues.apache.org/jira/browse/CONNECTORS-1186) — HttpClient 4.4 requires that you set the SSL socket factory at the connection manager level. *(Karl Wright)*
- [CONNECTORS-1185](https://issues.apache.org/jira/browse/CONNECTORS-1185) — Fix HttpClient deprecation warnings, and make sure socket timeouts are actually honored in http connections. *(Karl Wright)*
- [CONNECTORS-1183](https://issues.apache.org/jira/browse/CONNECTORS-1183) — Fix for GridFS connector broken UI server tab. *(Kishore Kumar)*
- [CONNECTORS-1173](https://issues.apache.org/jira/browse/CONNECTORS-1173) — Option to change View URL for Livelink Connector *(Kishore Kumar)*
- [CONNECTORS-1179](https://issues.apache.org/jira/browse/CONNECTORS-1179) — Include the collection name as part of the Solr version string. *(Kamil Żyta, Karl Wright)*
- [CONNECTORS-1178](https://issues.apache.org/jira/browse/CONNECTORS-1178) — Script example broken. *(Karl Wright)*
- [CONNECTORS-1175](https://issues.apache.org/jira/browse/CONNECTORS-1175) — Documentum connector needs to set file name. *(Dmitry Bardin, Karl Wright)*
- [CONNECTORS-1172](https://issues.apache.org/jira/browse/CONNECTORS-1172) — Fix metadata adjuster 'keep all metadata' switch UI. *(Frank Brendel, Karl Wright)*
- [CONNECTORS-1171](https://issues.apache.org/jira/browse/CONNECTORS-1171) — Fix SharePoint connector path mapping UI. *(Frank Brendel, Karl Wright)*
- [CONNECTORS-1166](https://issues.apache.org/jira/browse/CONNECTORS-1166) — Delete link doesn't work on listtransformations UI page. *(Shinichiro Abe, Karl Wright)*
- [CONNECTORS-1159](https://issues.apache.org/jira/browse/CONNECTORS-1159) — UI broken in LiveLink connector. *(Kishore Kumar)*
- [CONNECTORS-1156](https://issues.apache.org/jira/browse/CONNECTORS-1156) — Difficulty shutting down agents process after a while executing. *(Adrian Conlon, Karl Wright)*
- *...and 10 additional bug fixes in `CHANGES.txt`.*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
