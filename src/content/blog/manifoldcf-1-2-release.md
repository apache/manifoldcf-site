---
title: "Apache ManifoldCF 1.2 Released: Add Dropbox connector end-user documentation"
description: "Apache ManifoldCF 1.2 delivers 20 new features, 8 improvements, 30 bug fixes, including Add Dropbox connector end-user documentation; Add missing noteModification() method calls, so that jobqueue is reanalyzed more..."
pubDate: 2013-05-11T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors", "Security"]
summary: "Apache ManifoldCF 1.2 delivers 20 new features, 8 improvements, 30 bug fixes, including Add Dropbox connector end-user documentation; Add missing noteModification() method calls, so that jobqueue is reanalyzed more frequently."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 1.2**. This release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `1.2` |
| **Release Date** | May 11, 2013 |
| **Tracked Changes** | 58 items in `CHANGES.txt` (20 features, 8 improvements, 30 fixes) |
| **Contributors** | Oleg Kalnichevski, Erlend GarÃ¥sen, Karl Wright, Andrew Janowczyk, Christian Ziech, Maciej LiÂ¿ewski, konrad, Simon Willnauer (+6 more) |

## New Features & Connectors

- [CONNECTORS-683](https://issues.apache.org/jira/browse/CONNECTORS-683) — Add Dropbox connector end-user documentation. *(Andrew Janowczyk)*
- [CONNECTORS-678](https://issues.apache.org/jira/browse/CONNECTORS-678) — Add missing noteModification() method calls, so that jobqueue is reanalyzed more frequently. *(Karl Wright)*
- [CONNECTORS-681](https://issues.apache.org/jira/browse/CONNECTORS-681) — ElasticSearch and OpenSearchServer connectors both misused the File object passed to them in checkFileIndexable() in order to see if the extension was a supported one. Instead they should have been checking the URL. Added that code as well as changed the JCIFS connector to check indexability using the URL means. *(konrad, Karl Wright)*
- [CONNECTORS-679](https://issues.apache.org/jira/browse/CONNECTORS-679) — Web connector hangs during throttling. Reason appears to be that it is possible to interrupt the beginRead() method after it goes into "obtain estimate" mode. Added code to make it clean up in that case. Also applied to RSS connector. *(Erlend GarÃ¥sen, Karl Wright)*
- [CONNECTORS-642](https://issues.apache.org/jira/browse/CONNECTORS-642) — Add Elastic Search plugin. *(Simon Willnauer, Piergiorgio Lucidi, Karl Wright)*
- [CONNECTORS-644](https://issues.apache.org/jira/browse/CONNECTORS-644) — Add support for Livelink SSL connections via LAPI. *(David Morana, Karl Wright)*
- [CONNECTORS-663](https://issues.apache.org/jira/browse/CONNECTORS-663) — Add support for minimal crawling. *(Maciej LiÂ¿ewski, Karl Wright)*
- [CONNECTORS-657](https://issues.apache.org/jira/browse/CONNECTORS-657) — Add a standard way of handling created and modified dates throughout ManifoldCF, so that these can be dealt with consistently in an output connector. *(Maciej LiÂ¿ewski, Karl Wright)*
- [CONNECTORS-656](https://issues.apache.org/jira/browse/CONNECTORS-656) — Add mimetype and/or filename support to CMIS connector *(Piergiorgio Lucidi)*
- [CONNECTORS-655](https://issues.apache.org/jira/browse/CONNECTORS-655) — Add mimetype and/or filename support to Alfresco connector *(Piergiorgio Lucidi)*
- [CONNECTORS-658](https://issues.apache.org/jira/browse/CONNECTORS-658) — Add common metadata support (mimetype etc) to Livelink connector. *(David Morana, Karl Wright)*
- [CONNECTORS-652](https://issues.apache.org/jira/browse/CONNECTORS-652) — Add documentation for new script client and API features. *(Karl Wright)*
- [CONNECTORS-651](https://issues.apache.org/jira/browse/CONNECTORS-651) — Add query argument support to script client. *(Karl Wright)*
- [CONNECTORS-63](https://issues.apache.org/jira/browse/CONNECTORS-63) — Add API support for history and queue reports. *(Karl Wright)*
- [CONNECTORS-647](https://issues.apache.org/jira/browse/CONNECTORS-647) — Add the resource.name hint to the Solr output connector. *(Maciej LiÂ¿ewski, Karl Wright)*
- *...and 5 additional feature additions in `CHANGES.txt`.*

## Improvements & Upgrades

- [CONNECTORS-599](https://issues.apache.org/jira/browse/CONNECTORS-599) — Upgrade to a new version of Derby which doesn't stall. *(Karl Wright)*
- [CONNECTORS-671](https://issues.apache.org/jira/browse/CONNECTORS-671) — Trim end-user documentation images. *(Karl Wright)*
- [CONNECTORS-673](https://issues.apache.org/jira/browse/CONNECTORS-673) — Update end-user documentation for the Active Directory authority. *(Karl Wright)*
- [CONNECTORS-672](https://issues.apache.org/jira/browse/CONNECTORS-672) — Update end-user documentation to include Forced Metadata tab. *(Karl Wright)*
- [CONNECTORS-670](https://issues.apache.org/jira/browse/CONNECTORS-670) — Update end-user documentation for RSS connector. *(Karl Wright)*
- [CONNECTORS-668](https://issues.apache.org/jira/browse/CONNECTORS-668) — Update end-user documentation for LiveLink connector and authority. *(Karl Wright)*
- [CONNECTORS-665](https://issues.apache.org/jira/browse/CONNECTORS-665) — Update Solr connector type end-user documentation. *(Karl Wright)*
- [CONNECTORS-631](https://issues.apache.org/jira/browse/CONNECTORS-631) — Support Znode path by Solr Output Connection. *(Minoru Osuka)*

## Notable Bug Fixes

- [CONNECTORS-682](https://issues.apache.org/jira/browse/CONNECTORS-682) — Fix expect-continue issues with Solr when there is a Solr delay of more than 3 seconds. *(Oleg Kalnichevski, Erlend GarÃ¥sen, Karl Wright)*
- [CONNECTORS-586](https://issues.apache.org/jira/browse/CONNECTORS-586) — Fix native2ascii incompatibility with Java 7. *(Christian Ziech, Karl Wright)*
- [CONNECTORS-685](https://issues.apache.org/jira/browse/CONNECTORS-685) — Handle the case when connector model is ADD_CHANGE_DELETE and you change configuration data. *(Maciej LiÂ¿ewski, Karl Wright)*
- [CONNECTORS-676](https://issues.apache.org/jira/browse/CONNECTORS-676) — Include DropBox connector. *(Andrew Janowczyk, Karl Wright)*
- [CONNECTORS-677](https://issues.apache.org/jira/browse/CONNECTORS-677) — Close body streams where required. *(Karl Wright)*
- [CONNECTORS-675](https://issues.apache.org/jira/browse/CONNECTORS-675) — Fix for json UTF-8 encoding, elastic search connector. *(Karl Wright)*
- [CONNECTORS-649](https://issues.apache.org/jira/browse/CONNECTORS-649) — Adopt httpclient 4.2.4. *(Karl Wright)*
- [CONNECTORS-669](https://issues.apache.org/jira/browse/CONNECTORS-669) — UI did not allow empty connection name to be changed, for either authority or repository connections. *(Karl Wright)*
- [CONNECTORS-667](https://issues.apache.org/jira/browse/CONNECTORS-667) — Fix livelink authority caching to work properly with new SSL connection support. *(David Morana, Karl Wright)*
- [CONNECTORS-666](https://issues.apache.org/jira/browse/CONNECTORS-666) — Ant build broken *(Piergiorgio Lucidi)*
- [CONNECTORS-662](https://issues.apache.org/jira/browse/CONNECTORS-662) — RSS connector now supports ISO8601 dates. *(David Morana, Karl Wright)*
- [CONNECTORS-661](https://issues.apache.org/jira/browse/CONNECTORS-661) — Turn on expect-continue for solr output. Otherwise basic auth won't work. *(Erlend GarÃ¥sen, Karl Wright)*
- [CONNECTORS-660](https://issues.apache.org/jira/browse/CONNECTORS-660) — CMIS connector created date and modified date support *(Piergiorgio Lucidi)*
- [CONNECTORS-659](https://issues.apache.org/jira/browse/CONNECTORS-659) — Alfresco connector created date and modified date support *(Piergiorgio Lucidi)*
- [CONNECTORS-654](https://issues.apache.org/jira/browse/CONNECTORS-654) — Move extension to mimetype mapping to a central location. *(Mark Lugert, Karl Wright)*
- *...and 15 additional bug fixes in `CHANGES.txt`.*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
