---
title: "Apache ManifoldCF 1.4 Released: Add support for limiting the amount of counting needed for the job status page"
description: "Apache ManifoldCF 1.4 delivers 7 new features, 15 bug fixes, including Add support for limiting the amount of counting needed for the job status page; Add unique-ID metadata in SharePoint connector."
pubDate: 2013-10-28T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors"]
summary: "Apache ManifoldCF 1.4 delivers 7 new features, 15 bug fixes, including Add support for limiting the amount of counting needed for the job status page; Add unique-ID metadata in SharePoint connector."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 1.4**. This release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `1.4` |
| **Release Date** | October 28, 2013 |
| **Tracked Changes** | 22 items in `CHANGES.txt` (7 features, 0 improvements, 15 fixes) |
| **Contributors** | Karl Wright, Erlend GarÃ¥sen, Mark Libucha, Adrian Conlon, Hiroshi Tatsumi, Dmitry Goldenberg, Yann Barraud, Shinichiro Abe (+1 more) |

## New Features & Connectors

- [CONNECTORS-783](https://issues.apache.org/jira/browse/CONNECTORS-783) — Add support for limiting the amount of counting needed for the job status page. *(Hiroshi Tatsumi, Karl Wright)*
- [CONNECTORS-782](https://issues.apache.org/jira/browse/CONNECTORS-782) — Add unique-ID metadata in SharePoint connector. *(Dmitry Goldenberg, Karl Wright)*
- [CONNECTORS-778](https://issues.apache.org/jira/browse/CONNECTORS-778) — Add support for attachments in SharePoint connector. *(Dmitry Goldenberg, Karl Wright)*
- [CONNECTORS-774](https://issues.apache.org/jira/browse/CONNECTORS-774) — Add support for proxies to Wiki connector. *(Karl Wright)*
- [CONNECTORS-773](https://issues.apache.org/jira/browse/CONNECTORS-773) — Add support for proxies to Jira connectors. *(Karl Wright)*
- [CONNECTORS-767](https://issues.apache.org/jira/browse/CONNECTORS-767) — Add filename support to Web connector. *(Shinichiro Abe)*
- [CONNECTORS-768](https://issues.apache.org/jira/browse/CONNECTORS-768) — Add more extensions to ExtensionMimeMap. *(Shinichiro Abe)*

## Notable Bug Fixes

- [CONNECTORS-791](https://issues.apache.org/jira/browse/CONNECTORS-791) — Broken WHERE clause in job status query. *(Karl Wright)*
- [CONNECTORS-790](https://issues.apache.org/jira/browse/CONNECTORS-790) — Fix NPE when reading job status via API. *(Erlend GarÃ¥sen, Karl Wright)*
- [CONNECTORS-789](https://issues.apache.org/jira/browse/CONNECTORS-789) — Fix broken metadata field display in SharePoint connector UI. *(Mark Libucha, Karl Wright)*
- [CONNECTORS-786](https://issues.apache.org/jira/browse/CONNECTORS-786) — Fix broken Discussion Groups in SharePoint. *(Mark Libucha, Karl Wright)*
- [CONNECTORS-785](https://issues.apache.org/jira/browse/CONNECTORS-785) — Turn of debug logging for Axis configuration exception, to remove spurious log noise. *(Karl Wright)*
- [CONNECTORS-771](https://issues.apache.org/jira/browse/CONNECTORS-771) — Include new versions of SharePoint plugins in distribution. *(Karl Wright)*
- [CONNECTORS-784](https://issues.apache.org/jira/browse/CONNECTORS-784) — Fix incorrect no-day-of-month-selected message when viewing a schedule record. *(Adrian Conlon, Karl Wright)*
- [CONNECTORS-772](https://issues.apache.org/jira/browse/CONNECTORS-772) — SharePoint connector wasn't working against certain SharePoint instances. The reason was that some paths were relative and some absolute. Fixed ALL path management to have stronger check logic so bad paths are detected, warned, and skipped. *(Dmitry Goldenberg, Karl Wright)*
- [CONNECTORS-775](https://issues.apache.org/jira/browse/CONNECTORS-775) — Use httpclient 4.2.6. *(Karl Wright)*
- [CONNECTORS-770](https://issues.apache.org/jira/browse/CONNECTORS-770) — Java7 no longer allows an interface to be interchangeable with a class. Modified FileNet stub accordingly. *(Yann Barraud, Karl Wright)*
- [CONNECTORS-769](https://issues.apache.org/jira/browse/CONNECTORS-769) — Include general_parentid in Livelink metadata. *(David Morana, Karl Wright)*
- [CONNECTORS-766](https://issues.apache.org/jira/browse/CONNECTORS-766) — When using mcf-api-service, multiply query parameters are not parsed correctly. *(Shinichiro Abe)*
- [CONNECTORS-765](https://issues.apache.org/jira/browse/CONNECTORS-765) — Increase crawler-ui session timeout to 30 minutes. *(Erlend GarÃ¥sen, Karl Wright)*
- [CONNECTORS-764](https://issues.apache.org/jira/browse/CONNECTORS-764) — HOPCOUNTREMOVED records need to be reset when a job's hopcount limits change. It also makes sense to reset them when the set of documents is changed. *(Karl Wright)*
- [CONNECTORS-750](https://issues.apache.org/jira/browse/CONNECTORS-750) — Skip files when catching FileNotFoundException, e.g. access/permission denied files in FileConnector. *(Shinichiro Abe)*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
