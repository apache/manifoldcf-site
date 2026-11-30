---
title: "Apache ManifoldCF 2.2 Released: Add infrastructure for controlling individual user access to parts of the..."
description: "Apache ManifoldCF 2.2 delivers 7 new features, 2 improvements, 15 bug fixes, including Add infrastructure for controlling individual user access to parts of the UI and API, also allow this to be configured via LDAP;..."
pubDate: 2015-08-31T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors"]
summary: "Apache ManifoldCF 2.2 delivers 7 new features, 2 improvements, 15 bug fixes, including Add infrastructure for controlling individual user access to parts of the UI and API, also allow this to be configured via LDAP; Add lowerNames option on Tika extractor."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.2**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.2` |
| **Release Date** | August 31, 2015 |
| **Tracked Changes** | 24 items in `CHANGES.txt` (7 features, 2 improvements, 15 fixes) |
| **Contributors** | Mike Caceres, Karl Wright, Shinichiro Abe, Thomas Daniel, Colin Joyce, Brad Dennis, Cathal McGuinness, Dale Dreiske (+6 more) |

## New Features & Connectors

- [CONNECTORS-1131](https://issues.apache.org/jira/browse/CONNECTORS-1131) — Add infrastructure for controlling individual user access to parts of the UI and API, also allow this to be configured via LDAP. *(Colin Joyce, Karl Wright)*
- [CONNECTORS-1218](https://issues.apache.org/jira/browse/CONNECTORS-1218) — Add lowerNames option on Tika extractor. *(Shinichiro Abe)*
- [CONNECTORS-1216](https://issues.apache.org/jira/browse/CONNECTORS-1216) — Set default core/collection name and add required check on Solr connector. *(Shinichiro Abe)*
- [CONNECTORS-1209](https://issues.apache.org/jira/browse/CONNECTORS-1209) — Add regular expression extraction to Metadata Adjuster. *(Karl Wright)*
- [CONNECTORS-1204](https://issues.apache.org/jira/browse/CONNECTORS-1204) — Add ability to post original binary length of document to Solr from JCIFS connector. Also improve efficiency of JCIFS connector. *(Karl Wright)*
- [CONNECTORS-1193](https://issues.apache.org/jira/browse/CONNECTORS-1193) — Add ability to discard web content based on a set of regular expressions. *(Arcadius Ahouansou)*
- [CONNECTORS-1197](https://issues.apache.org/jira/browse/CONNECTORS-1197) — Add "windows" file mode to file system output connector. *(Karl Wright)*

## Improvements & Upgrades

- [CONNECTORS-1224](https://issues.apache.org/jira/browse/CONNECTORS-1224) — Upgrade to Hadoop 2.6.0. *(Shinichiro Abe)*
- [CONNECTORS-1221](https://issues.apache.org/jira/browse/CONNECTORS-1221) — Update documentation for properties.xml to include new ldap authentication properties. *(Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-1229](https://issues.apache.org/jira/browse/CONNECTORS-1229) — Fix NPE in metadata adjuster. *(Mike Caceres, Karl Wright)*
- [CONNECTORS-1226](https://issues.apache.org/jira/browse/CONNECTORS-1226) — PostgreSQL does not implement the isValid() JDBC method in the driver we include, so make sure when we call it we don't fail if we get an exception. Related to CONNECTORS-1202. *(Karl Wright)*
- [CONNECTORS-1222](https://issues.apache.org/jira/browse/CONNECTORS-1222) — Handle unregistered connector class in getActivitiesList(). *(Thomas Daniel, Karl Wright)*
- [CONNECTORS-1220](https://issues.apache.org/jira/browse/CONNECTORS-1220) — User mapping prerequisite choices were broken, caused a hang when there were more than one. *(Karl Wright)*
- [CONNECTORS-1217](https://issues.apache.org/jira/browse/CONNECTORS-1217) — Fix documentation for api login parameters. *(Karl Wright)*
- [CONNECTORS-1215](https://issues.apache.org/jira/browse/CONNECTORS-1215) — Fuzzyml parser needs to ignore "<" followed by whitespace, since those are technically not valid tags and some sites care. *(Brad Dennis, Karl Wright)*
- [CONNECTORS-1213](https://issues.apache.org/jira/browse/CONNECTORS-1213) — Job notification information did not export/import correctly. *(Cathal McGuinness, Karl Wright)*
- [CONNECTORS-1203](https://issues.apache.org/jira/browse/CONNECTORS-1203) — SharePoint connector did not consistently use internal metadata names throughout. *(Dale Dreiske, Karl Wright)*
- [CONNECTORS-1212](https://issues.apache.org/jira/browse/CONNECTORS-1212) — Fix export/import of jobs to handle max intervals. *(Kevin J. Walsh, Karl Wright)*
- [CONNECTORS-1210](https://issues.apache.org/jira/browse/CONNECTORS-1210) — List notifications page links broken. *(KOIZUMI Satoru, Karl Wright)*
- [CONNECTORS-1208](https://issues.apache.org/jira/browse/CONNECTORS-1208) — Provide more full-featured notification ability. *(Karl Wright)*
- [CONNECTORS-1199](https://issues.apache.org/jira/browse/CONNECTORS-1199) — SearchBlox connector formatting non-standard. *(Karl Wright)*
- [CONNECTORS-1198](https://issues.apache.org/jira/browse/CONNECTORS-1198) — SearchBlox connector session management not working properly. *(Timo Selvaraj, Rafa Haro, Karl Wright)*
- [CONNECTORS-1195](https://issues.apache.org/jira/browse/CONNECTORS-1195) — Fix for NumberFormatException exception thrown in Maximum Bandwidth Report *(Kishore Kumar)*
- [CONNECTORS-1192](https://issues.apache.org/jira/browse/CONNECTORS-1192) — Fix a problem with login-page detection based on content. Last line was getting skipped, and infinite amounts of content could be buffered in memory. Adopted a compromise that scans an overlapping window of minimum size 16K. *(Karl Wright)*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
