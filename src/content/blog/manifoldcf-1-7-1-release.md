---
title: "Apache ManifoldCF 1.7.1 Released: Point Bugfix & Stability Release"
description: "Apache ManifoldCF 1.7.1 delivers 1 new feature, 2 improvements, 14 bug fixes, including Add minimum file size to Allowed Documents transformation filter; Improve some general and PostgreSQL queries for large crawling..."
pubDate: 2014-09-22T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Bugfix", "Connectors"]
summary: "Apache ManifoldCF 1.7.1 delivers 1 new feature, 2 improvements, 14 bug fixes, including Add minimum file size to Allowed Documents transformation filter; Improve some general and PostgreSQL queries for large crawling sets."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 1.7.1**. This release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `1.7.1` |
| **Release Date** | September 22, 2014 |
| **Tracked Changes** | 17 items in `CHANGES.txt` (1 features, 2 improvements, 14 fixes) |
| **Contributors** | Karl Wright, David Morana, Piergiorgio Lucidi, Shinichiro Abe, Edgardo Ambrosi, Paul Boichat, Radek Sklenicka, Kamil Zyta (+2 more) |

## New Features & Connectors

- [CONNECTORS-1015](https://issues.apache.org/jira/browse/CONNECTORS-1015) — Add minimum file size to Allowed Documents transformation filter. *(David Morana, Karl Wright)*

## Improvements & Upgrades

- [CONNECTORS-1027](https://issues.apache.org/jira/browse/CONNECTORS-1027) — Improve some general and PostgreSQL queries for large crawling sets. *(Paul Boichat, Karl Wright)*
- [CONNECTORS-949](https://issues.apache.org/jira/browse/CONNECTORS-949) — Upgrade OpenCMIS to latest version to see if it fixes join queries. *(Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-1041](https://issues.apache.org/jira/browse/CONNECTORS-1041) — Livelink connector should force HTTPS off when HTTP is selected. *(Karl Wright)*
- [CONNECTORS-1039](https://issues.apache.org/jira/browse/CONNECTORS-1039) — Use a URL-centric way of getting the extension for document filtering. *(David Morana, Karl Wright)*
- [CONNECTORS-1038](https://issues.apache.org/jira/browse/CONNECTORS-1038) — Handle multiple pool closes properly. *(Karl Wright)*
- [CONNECTORS-956](https://issues.apache.org/jira/browse/CONNECTORS-956) — Change how Solr field name escaping is done. *(Piergiorgio Lucidi, Shinichiro Abe, Edgardo Ambrosi, Karl Wright)*
- [CONNECTORS-1036](https://issues.apache.org/jira/browse/CONNECTORS-1036) — Zookeeper service handling also has ephemeral nodes which need to be tied to sessions. *(Karl Wright)*
- [CONNECTORS-1031](https://issues.apache.org/jira/browse/CONNECTORS-1031) — Fix Zookeeper synchronization to be resilient against short tick time settings. *(Karl Wright)*
- [CONNECTORS-1025](https://issues.apache.org/jira/browse/CONNECTORS-1025) — SharePoint connector should skip blocked files. *(Radek Sklenicka, Karl Wright)*
- [CONNECTORS-1024](https://issues.apache.org/jira/browse/CONNECTORS-1024) — Non-null components always failed due to a null pointer exception. *(Karl Wright)*
- [CONNECTORS-1023](https://issues.apache.org/jira/browse/CONNECTORS-1023) — Fix Alfresco tests. They don't yet succeed, but at least they run, and the connector can communicate with Alfresco. *(Karl Wright)*
- [CONNECTORS-1020](https://issues.apache.org/jira/browse/CONNECTORS-1020) — Email connector misuse of variable names. *(Karl Wright, Paul Boichat)*
- [CONNECTORS-1014](https://issues.apache.org/jira/browse/CONNECTORS-1014) — Fix the fact that Solr Cloud no longer sets a content type in its responses. *(Kamil Zyta, Karl Wright)*
- [CONNECTORS-1006](https://issues.apache.org/jira/browse/CONNECTORS-1006) — Extend GoogleDrive connector to capture Google native spreadsheets. *(Shigeki Kabayashi)*
- [CONNECTORS-1016](https://issues.apache.org/jira/browse/CONNECTORS-1016) — Recognize non-existent user. *(David Morana, Karl Wright)*
- [CONNECTORS-1013](https://issues.apache.org/jira/browse/CONNECTORS-1013) — Handle new kind of XML we see coming back from SharePoint on getLists metadata field list requests. *(Lalit Jangra, Karl Wright)*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
