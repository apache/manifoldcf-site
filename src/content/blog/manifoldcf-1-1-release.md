---
title: "Apache ManifoldCF 1.1 Released: Add a way of getting a document's mime type to Solr, since Tika needs mime..."
description: "Apache ManifoldCF 1.1 delivers 13 new features, 5 improvements, 41 bug fixes, including Add a way of getting a document's mime type to Solr, since Tika needs mime type in order to extract content since Solr 4.0.0;..."
pubDate: 2013-02-03T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors"]
summary: "Apache ManifoldCF 1.1 delivers 13 new features, 5 improvements, 41 bug fixes, including Add a way of getting a document's mime type to Solr, since Tika needs mime type in order to extract content since Solr 4.0.0; Add a field to the RSS connector that contains document origination date in ISO 8601 format."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 1.1**. This release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `1.1` |
| **Release Date** | February 03, 2013 |
| **Tracked Changes** | 59 items in `CHANGES.txt` (13 features, 5 improvements, 41 fixes) |
| **Contributors** | David Morana, Karl Wright, Minoru Osuka, Shinichiro Abe, Piergiorgio Lucidi, Anthony Leonard, Erlend GarÃ¥sen, Shigeki Kobayashi (+5 more) |

## New Features & Connectors

- [CONNECTORS-613](https://issues.apache.org/jira/browse/CONNECTORS-613) — Add a way of getting a document's mime type to Solr, since Tika needs mime type in order to extract content since Solr 4.0.0. *(Shinichiro Abe, Karl Wright)*
- [CONNECTORS-600](https://issues.apache.org/jira/browse/CONNECTORS-600) — Add a field to the RSS connector that contains document origination date in ISO 8601 format. *(David Morana, Karl Wright)*
- [CONNECTORS-598](https://issues.apache.org/jira/browse/CONNECTORS-598) — Add an RSS connector mode that allows just metadata to be consumed, in conjunction with content from description or content fields. *(David Morana, Karl Wright)*
- [CONNECTORS-594](https://issues.apache.org/jira/browse/CONNECTORS-594) — Port Solr connector to use SolrJ, and add capability to work with SolrCloud installations. *(Minoru Osuka, Ryan McKinley, Karl Wright)*
- [CONNECTORS-592](https://issues.apache.org/jira/browse/CONNECTORS-592) — Add "last modified" metadata to JCIFs connector. *(Shigeki Kobayashi, Karl Wright)*
- [CONNECTORS-543](https://issues.apache.org/jira/browse/CONNECTORS-543) — Add testing infrastructure for combined war. *(Karl Wright)*
- [CONNECTORS-578](https://issues.apache.org/jira/browse/CONNECTORS-578) — Refactor Livelink connector, and add support for general metadata. *(David Morana, Karl Wright)*
- [CONNECTORS-563](https://issues.apache.org/jira/browse/CONNECTORS-563) — Augment LDAP authority to include new features. *(Maciej LiÂ¿ewski)*
- [CONNECTORS-579](https://issues.apache.org/jira/browse/CONNECTORS-579) — Add untrusted, unverified https support to the RSS connector. *(David Morana, Karl Wright)*
- [CONNECTORS-574](https://issues.apache.org/jira/browse/CONNECTORS-574) — Add more Web connector session login stages, and a session login test. *(Karl Wright)*
- [CONNECTORS-573](https://issues.apache.org/jira/browse/CONNECTORS-573) — Add the ability to specify path separator characters in the LiveLink connector. *(David Morana, Karl Wright)*
- [CONNECTORS-569](https://issues.apache.org/jira/browse/CONNECTORS-569) — Add User-Agent header for Wiki connector. Newer versions of Wiki need this. *(Karl Wright)*
- [CONNECTORS-542](https://issues.apache.org/jira/browse/CONNECTORS-542) — Add pom.xml for LDAP authority. *(Karl Wright)*

## Improvements & Upgrades

- [CONNECTORS-627](https://issues.apache.org/jira/browse/CONNECTORS-627) — Upgrade SolrJ to 4.1.0 from 4.0.0 *(Minoru Osuka)*
- [CONNECTORS-621](https://issues.apache.org/jira/browse/CONNECTORS-621) — Solr connector commit logic needs to use specified update path. *(Karl Wright)*
- [CONNECTORS-582](https://issues.apache.org/jira/browse/CONNECTORS-582) — Upgrade to official httpcomponents 4.2.3 release. *(Karl Wright)*
- [CONNECTORS-603](https://issues.apache.org/jira/browse/CONNECTORS-603) — Upgrade the CMIS Connector to OpenCMIS 0.8.0 *(Piergiorgio Lucidi)*
- [CONNECTORS-575](https://issues.apache.org/jira/browse/CONNECTORS-575) — Modify Livelink connector build to use stub only when there is no lapi.jar available. This is to support the fact that lapi jars are not compatible from release to release, class-wise, so clients will need to build this connector against the jar that they have, instead of the jar that we have. *(David Morana, Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-630](https://issues.apache.org/jira/browse/CONNECTORS-630) — Work around SolrJ paramname encoding bug. *(David Morana, Karl Wright)*
- [CONNECTORS-623](https://issues.apache.org/jira/browse/CONNECTORS-623) — The stream_size and stream_name can be sent to Solr now. *(Shinichiro Abe)*
- [CONNECTORS-622](https://issues.apache.org/jira/browse/CONNECTORS-622) — CMIS Connector returns NPE trying to get an empty boolean or date value *(Piergiorgio Lucidi)*
- [CONNECTORS-617](https://issues.apache.org/jira/browse/CONNECTORS-617) — Simple report NPE under Derby. *(Karl Wright)*
- [CONNECTORS-620](https://issues.apache.org/jira/browse/CONNECTORS-620) — It was possible for the JDBC Connector to leak JDBC connections under some error conditions. *(Anthony Leonard, Karl Wright)*
- [CONNECTORS-619](https://issues.apache.org/jira/browse/CONNECTORS-619) — Include slf4j jars in multiprocess agents classpath. This was causing Solrj to not work on multiprocess deployments. *(Erlend GarÃ¥sen, Karl Wright)*
- [CONNECTORS-618](https://issues.apache.org/jira/browse/CONNECTORS-618) — MySQL orders indexes so that NULL values are first. This is a problem for the stuffer query, which then must go through millions of rows before it finds the one it is looking for. *(Shigeki Kobayashi, Karl Wright)*
- [CONNECTORS-616](https://issues.apache.org/jira/browse/CONNECTORS-616) — Work around Solr 4.0 or Jetty bug where connections are dropped randomly under multithreaded load. Broken pipe exceptions are now retried after a minute, for up to three times, before the Solr connector concludes that the document cannot be indexed and skips it. *(Shinichiro Abe, Karl Wright)*
- [CONNECTORS-614](https://issues.apache.org/jira/browse/CONNECTORS-614) — Solr connection release not working right. *(Karl Wright)*
- [CONNECTORS-612](https://issues.apache.org/jira/browse/CONNECTORS-612) — Disable HttpClient retries everywhere. *(Karl Wright)*
- [CONNECTORS-611](https://issues.apache.org/jira/browse/CONNECTORS-611) — Handle inability to get permissions for funky docs by skipping those docs, rather than throwing an NPE. *(Ahmet Arslan, Karl Wright)*
- [CONNECTORS-610](https://issues.apache.org/jira/browse/CONNECTORS-610) — Can't use retries with httpclient instance used with solrj, so disable retries explicitly. *(Ahmet Arslan, Karl Wright)*
- [CONNECTORS-609](https://issues.apache.org/jira/browse/CONNECTORS-609) — Solrj doesn't always set the code property of its http exceptions right, so we need to parse it out ourselves. *(Ahmet Arslan, Karl Wright)*
- [CONNECTORS-608](https://issues.apache.org/jira/browse/CONNECTORS-608) — Solr connector times out chronically on some documents. *(David Morana, Karl Wright)*
- [CONNECTORS-607](https://issues.apache.org/jira/browse/CONNECTORS-607) — Handle multi-valued parameters properly in the Solr connector. *(Minoru Osuka, Shinichiro Abe, Karl Wright)*
- *...and 26 additional bug fixes in `CHANGES.txt`.*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
