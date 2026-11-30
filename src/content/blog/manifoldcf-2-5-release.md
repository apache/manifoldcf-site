---
title: "Apache ManifoldCF 2.5 Released: Add check for forbidden api's to ant build"
description: "Apache ManifoldCF 2.5 delivers 3 new features, 5 improvements, 17 bug fixes, including Add check for forbidden api's to ant build; Add logging to LDAP connector."
pubDate: 2016-08-18T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors", "Security"]
summary: "Apache ManifoldCF 2.5 delivers 3 new features, 5 improvements, 17 bug fixes, including Add check for forbidden api's to ant build; Add logging to LDAP connector."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.5**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.5` |
| **Release Date** | August 18, 2016 |
| **Tracked Changes** | 25 items in `CHANGES.txt` (3 features, 5 improvements, 17 fixes) |
| **Contributors** | Furkan KAMACI, Karl Wright, Chalitha Perera, Konstantin Avdeev, Olivier Tavard, KOIZUMI Satoru, Phil Reithmuller, Silvio Meier (+5 more) |

## New Features & Connectors

- [CONNECTORS-1332](https://issues.apache.org/jira/browse/CONNECTORS-1332) — Add check for forbidden api's to ant build. *(Furkan KAMACI)*
- [CONNECTORS-1329](https://issues.apache.org/jira/browse/CONNECTORS-1329) — Add logging to LDAP connector. *(Furkan KAMACI)*
- [CONNECTORS-1313](https://issues.apache.org/jira/browse/CONNECTORS-1313) — Add multivalued data support to JDBC connector. *(Luca Alciata, Karl Wright)*

## Improvements & Upgrades

- [CONNECTORS-1316](https://issues.apache.org/jira/browse/CONNECTORS-1316) — Upgrade to Tika 1.13. *(Furkan KAMACI)*
- [CONNECTORS-1238](https://issues.apache.org/jira/browse/CONNECTORS-1238) — Update to use SolrJ 5.5.2, ZooKeeper 3.4.8. *(Karl Wright)*
- [CONNECTORS-1330](https://issues.apache.org/jira/browse/CONNECTORS-1330) — Minor refactoring of LDAP connector. *(Furkan KAMACI)*
- [CONNECTORS-1318](https://issues.apache.org/jira/browse/CONNECTORS-1318) — Documentation errors. *(KOIZUMI Satoru)*
- [CONNECTORS-1308](https://issues.apache.org/jira/browse/CONNECTORS-1308) — Update to Tika 1.12, and all associated downstream dependencies. *(Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-1335](https://issues.apache.org/jira/browse/CONNECTORS-1335) — Log message cleanup. *(Furkan KAMACI)*
- [CONNECTORS-1334](https://issues.apache.org/jira/browse/CONNECTORS-1334) — Break out forbidden api check into separate precommit target. *(Furkan KAMACI)*
- [CONNECTORS-1331](https://issues.apache.org/jira/browse/CONNECTORS-1331) — Do not set SSL socket factory unless SSL. *(Furkan KAMACI)*
- [CONNECTORS-1326](https://issues.apache.org/jira/browse/CONNECTORS-1326) — Fix URL for Confluence documents. *(Chalitha Perera)*
- [CONNECTORS-1325](https://issues.apache.org/jira/browse/CONNECTORS-1325) — Deal with SharePoint bad XML when document has optional plane utf-16 characters. Documents with these are skipped since Java can't represent them either. *(Karl Wright)*
- [CONNECTORS-1324](https://issues.apache.org/jira/browse/CONNECTORS-1324) — Fix (again) the SharePoint connector's "use all metadata" option. *(Konstantin Avdeev)*
- [CONNECTORS-1323](https://issues.apache.org/jira/browse/CONNECTORS-1323) — When there were multiple outputs, the second, third, etc outputs would not have their activities properly logged. *(Karl Wright)*
- [CONNECTORS-1322](https://issues.apache.org/jira/browse/CONNECTORS-1322) — Fix email connector "from" field. *(Olivier Tavard)*
- [CONNECTORS-1317](https://issues.apache.org/jira/browse/CONNECTORS-1317) — Missing JDOM2 dependency for Tika. *(Karl Wright)*
- [CONNECTORS-1309](https://issues.apache.org/jira/browse/CONNECTORS-1309) — SharePoint connector would blow up looking for lists when SharePoint returned non-list entities. *(Phil Reithmuller, Karl Wright)*
- [CONNECTORS-1315](https://issues.apache.org/jira/browse/CONNECTORS-1315) — Handle control characters in ES connector. *(Silvio Meier, Karl Wright)*
- [CONNECTORS-1312](https://issues.apache.org/jira/browse/CONNECTORS-1312) — Treat "connection reset by peer" same way as "busy" in JCIFS connector. *(Konstantin Avdeev, Karl Wright)*
- [CONNECTORS-1305](https://issues.apache.org/jira/browse/CONNECTORS-1305) — Skip documents that get server-side resource problems in JCIFS connector. *(Konstantin Avdeev, Karl Wright)*
- [CONNECTORS-1189](https://issues.apache.org/jira/browse/CONNECTORS-1189) — Fix SearchBlox's test cases so that they don't depend on JDK hash order. *(Naveen.A.N, Ahmet Arslan)*
- [CONNECTORS-1302](https://issues.apache.org/jira/browse/CONNECTORS-1302) — Catch newer version of 'in-use' SmbException in JCIFS connector. *(Vince McNamara, Karl Wright)*
- *...and 2 additional bug fixes in `CHANGES.txt`.*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
