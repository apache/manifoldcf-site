---
title: "Apache ManifoldCF 2.3 Released: Add support for LDAPS and TLS to LDAP authority connector"
description: "Apache ManifoldCF 2.3 delivers 4 new features, 5 improvements, 21 bug fixes, including Add support for LDAPS and TLS to LDAP authority connector; Add use-mapper-attachments option to Elasticsearch connector."
pubDate: 2015-12-17T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors"]
summary: "Apache ManifoldCF 2.3 delivers 4 new features, 5 improvements, 21 bug fixes, including Add support for LDAPS and TLS to LDAP authority connector; Add use-mapper-attachments option to Elasticsearch connector."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.3**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.3` |
| **Release Date** | December 17, 2015 |
| **Tracked Changes** | 30 items in `CHANGES.txt` (4 features, 5 improvements, 21 fixes) |
| **Contributors** | Markus Schuch, Shinichiro Abe, Karl Wright, Maurizio Pillitu, Chalitha Perera, Issei Nishigata, Adrian Conlon, Jens Grassel (+12 more) |

## New Features & Connectors

- [CONNECTORS-1244](https://issues.apache.org/jira/browse/CONNECTORS-1244) — Add support for LDAPS and TLS to LDAP authority connector. *(Karl Wright)*
- [CONNECTORS-1234](https://issues.apache.org/jira/browse/CONNECTORS-1234) — Add use-mapper-attachments option to Elasticsearch connector. *(Shinichiro Abe)*
- [CONNECTORS-1233](https://issues.apache.org/jira/browse/CONNECTORS-1233) — Add Amazon S3 connector. *(Gunaratnam Kuhajeyan, Karl Wright)*
- [CONNECTORS-1230](https://issues.apache.org/jira/browse/CONNECTORS-1230) — Add writeLimit option on Tika extractor. *(Shinichiro Abe)*

## Improvements & Upgrades

- [CONNECTORS-1261](https://issues.apache.org/jira/browse/CONNECTORS-1261) — Supply commit-within argument for /update handler in Solr connector. *(Karl Wright, Shinichiro Abe, Adrian Conlon)*
- [CONNECTORS-1258](https://issues.apache.org/jira/browse/CONNECTORS-1258) — Update Japanese translations. *(KOIZUMI Satoru)*
- [CONNECTORS-1237](https://issues.apache.org/jira/browse/CONNECTORS-1237) — Upgrade the CMIS Connector to OpenCMIS 0.13.0 *(Piergiorgio Lucidi)*
- [CONNECTORS-1231](https://issues.apache.org/jira/browse/CONNECTORS-1231) — Upgrade to JUnit 4.12. *(Shinichiro Abe)*
- [CONNECTORS-1236](https://issues.apache.org/jira/browse/CONNECTORS-1236) — Upgrade to Tika 1.10. *(Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-1266](https://issues.apache.org/jira/browse/CONNECTORS-1266) — Fix an infinite loop in email notification connector. *(Markus Schuch)*
- [CONNECTORS-1265](https://issues.apache.org/jira/browse/CONNECTORS-1265) — Adjust interval for checking validity of http connection. *(Shinichiro Abe, Karl Wright)*
- [CONNECTORS-1263](https://issues.apache.org/jira/browse/CONNECTORS-1263) — New version of Alfresco-indexer package. *(Maurizio Pillitu)*
- [CONNECTORS-1262](https://issues.apache.org/jira/browse/CONNECTORS-1262) — Fix Alfresco-webscript connector's version string, so changes to ACLs will be detected as document changes. *(Chalitha Perera)*
- [CONNECTORS-1264](https://issues.apache.org/jira/browse/CONNECTORS-1264) — Fix handling of slashes in unquoted attribute values in html parsing. *(Issei Nishigata, Karl Wright)*
- [CONNECTORS-1249](https://issues.apache.org/jira/browse/CONNECTORS-1249) — Independent priority setting for different connectors, and bring individual connectors up to speed with proper document bin names. *(Karl Wright)*
- [CONNECTORS-1251](https://issues.apache.org/jira/browse/CONNECTORS-1251) — Confluence connector encoding issue. *(Karl Wright, Jens Grassel)*
- [CONNECTORS-1260](https://issues.apache.org/jira/browse/CONNECTORS-1260) — Fix completely broken email connector. *(Karl Wright, Julien Massiera)*
- [CONNECTORS-1259](https://issues.apache.org/jira/browse/CONNECTORS-1259) — Use Travis CI. *(Shinichiro Abe)*
- [CONNECTORS-1256](https://issues.apache.org/jira/browse/CONNECTORS-1256) — Spanish translations. *(Gladys Carrizales)*
- [CONNECTORS-1254](https://issues.apache.org/jira/browse/CONNECTORS-1254) — Some Jetty dependencies are missing in jetty-runner. *(Shinichiro Abe)*
- [CONNECTORS-1255](https://issues.apache.org/jira/browse/CONNECTORS-1255) — Ignore CheckObjectIDTest. *(Shinichiro Abe)*
- [CONNECTORS-1252](https://issues.apache.org/jira/browse/CONNECTORS-1252) — jetty.xml is missing in jetty-runner QuickStart. *(Shinichiro Abe)*
- [CONNECTORS-1250](https://issues.apache.org/jira/browse/CONNECTORS-1250) — Fix Confluence specification UI. *(Jens Grassel, Karl Wright)*
- [CONNECTORS-1246](https://issues.apache.org/jira/browse/CONNECTORS-1246) — Get Kafka integration test running. *(Karl Wright)*
- *...and 6 additional bug fixes in `CHANGES.txt`.*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
