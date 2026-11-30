---
title: "Apache ManifoldCF 1.6 Released: Revised Build System, HttpClient Upgrades, and Core Fixes"
description: "Apache ManifoldCF 1.6 delivers a revised build system, upgrades to newer versions of Apache HttpClient and core third-party libraries, and a wide range of connector and framework bug fixes."
pubDate: 2014-04-30T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Build", "Connectors"]
summary: "Apache ManifoldCF 1.6 delivers a revised build system, upgrades to newer versions of Apache HttpClient and core third-party libraries, and a wide range of connector and framework bug fixes."
featured: false
---
## Release Overview

Apache ManifoldCF 1.6 delivers a revised build system, upgrades to newer versions of Apache HttpClient and core third-party libraries, and a wide range of connector and framework bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `1.6` |
| **Release Date** | April 30, 2014 |
| **Tracked Changes** | 39 items in `CHANGES.txt` (4 features, 6 improvements, 29 fixes) |
| **Contributors** | Ahmet Arslan, Karl Wright, Hitoshi Tatsumi, Graeme Seaton, Shinichiro Abe, Florian Schmedding, Will Parkinson, Erlend GarÃ¥sen (+3 more) |

## New Features & Connectors

- [CONNECTORS-905](https://issues.apache.org/jira/browse/CONNECTORS-905) — Add property which disables history recording. *(Graeme Seaton)*
- [CONNECTORS-886](https://issues.apache.org/jira/browse/CONNECTORS-886) — Add support for Parent folder security in SharedDriveConnector. *(Shinichiro Abe)*
- [CONNECTORS-895](https://issues.apache.org/jira/browse/CONNECTORS-895) — Add missing REST API methods for connection and job control, and revamp API for operations that are specific to only one kind of connection. *(Karl Wright)*
- [CONNECTORS-892](https://issues.apache.org/jira/browse/CONNECTORS-892) — Add ability in UI reset incremental job seeding state. *(Karl Wright)*

## Improvements & Upgrades

- [CONNECTORS-909](https://issues.apache.org/jira/browse/CONNECTORS-909) — Upgrade to Elasticsearch 1.0.1. *(Shinichiro Abe)*
- [CONNECTORS-908](https://issues.apache.org/jira/browse/CONNECTORS-908) — Update Solr 3.x, Solr 4.x, and ElasticSearch plugin versions bundled with ManifoldCF. *(Karl Wright)*
- [CONNECTORS-906](https://issues.apache.org/jira/browse/CONNECTORS-906) — Include documentation section on advanced properties.xml settings. *(Graeme Seaton)*
- [CONNECTORS-890](https://issues.apache.org/jira/browse/CONNECTORS-890) — Upgrade to Solr 4.7.0, and Httpclient 4.3.2. *(Karl Wright)*
- [CONNECTORS-893](https://issues.apache.org/jira/browse/CONNECTORS-893) — Update end-user documentation to describe view pages and the buttons that are found on them. *(Karl Wright)*
- [CONNECTORS-887](https://issues.apache.org/jira/browse/CONNECTORS-887) — Upgrade issues with MySQL. *(Florian Schmedding, Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-928](https://issues.apache.org/jira/browse/CONNECTORS-928) — Remove unused directory. *(Ahmet Arslan, Karl Wright)*
- [CONNECTORS-925](https://issues.apache.org/jira/browse/CONNECTORS-925) — Fix ant exclusions for zip/tar distributions on Linux variants. *(Ahmet Arslan)*
- [CONNECTORS-923](https://issues.apache.org/jira/browse/CONNECTORS-923) — Fix bandwidth throttling. *(Karl Wright)*
- [CONNECTORS-920](https://issues.apache.org/jira/browse/CONNECTORS-920) — Be more explicit in Solr connector about handling SocketTimeoutException. *(Hitoshi Tatsumi, Karl Wright)*
- [CONNECTORS-919](https://issues.apache.org/jira/browse/CONNECTORS-919) — Fix example-proprietary. *(Karl Wright)*
- [CONNECTORS-913](https://issues.apache.org/jira/browse/CONNECTORS-913) — Only remove connector registration when connectors are being delivered. *(Karl Wright)*
- [CONNECTORS-912](https://issues.apache.org/jira/browse/CONNECTORS-912) — Revamp build system, so that individual connectors can build directly against a distribution. This makes it much easier for developers to do their own connectors using our infrastructure, and contribute complete working connectors with tests as well. *(Graeme Seaton, Karl Wright)*
- [CONNECTORS-900](https://issues.apache.org/jira/browse/CONNECTORS-900) — Clean up Hadoop deprecation warnings. *(Karl Wright)*
- [CONNECTORS-910](https://issues.apache.org/jira/browse/CONNECTORS-910) — SharePoint connector does not fetch metadata values for sub-site document libraries. *(Ahmet Arslan, Karl Wright)*
- [CONNECTORS-904](https://issues.apache.org/jira/browse/CONNECTORS-904) — JDBC Connector with MySQL should convert from binary columns to strings. *(Karl Wright)*
- [CONNECTORS-903](https://issues.apache.org/jira/browse/CONNECTORS-903) — Remove deprecation warnings from framework. *(Karl Wright)*
- [CONNECTORS-901](https://issues.apache.org/jira/browse/CONNECTORS-901) — Clean up httpclient-related deprecation warnings. *(Karl Wright)*
- [CONNECTORS-899](https://issues.apache.org/jira/browse/CONNECTORS-899) — Allow some headers to be included/excluded from metadata for web connector. *(Florian Schmedding, Karl Wright)*
- [CONNECTORS-898](https://issues.apache.org/jira/browse/CONNECTORS-898) — Handle zookeeper connection loss and session expiration conditions. *(Graeme Seaton, Karl Wright)*
- [CONNECTORS-894](https://issues.apache.org/jira/browse/CONNECTORS-894) — Cosmetic display problem with SharePoint specification view. *(Ahmet Arslan, Karl Wright)*
- *...and 14 additional bug fixes in `CHANGES.txt`.*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
