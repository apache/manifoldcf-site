---
title: "Apache ManifoldCF 1.3 Released: Add mapper plugin functionality, and regular expression mapper. WARNING:..."
description: "Apache ManifoldCF 1.3 delivers 11 new features, 7 improvements, 41 bug fixes, including Add mapper plugin functionality, and regular expression mapper. WARNING: This change represents a schema change!!; Add..."
pubDate: 2013-07-29T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors", "Security"]
summary: "Apache ManifoldCF 1.3 delivers 11 new features, 7 improvements, 41 bug fixes, including Add mapper plugin functionality, and regular expression mapper. WARNING: This change represents a schema change!!; Add documentation for filesystem connector changes and for filesystem output connector. Also refactor filesystem connector for better UI."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 1.3**. This release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `1.3` |
| **Release Date** | July 29, 2013 |
| **Tracked Changes** | 59 items in `CHANGES.txt` (11 features, 7 improvements, 41 fixes) |
| **Contributors** | Shinichiro Abe, Karl Wright, Minoru Osuka, Piergiorgio Lucidi, Karl, Wright, Maciej Lizewski, Stephane Gamard (+6 more) |

## New Features & Connectors

- [CONNECTORS-703](https://issues.apache.org/jira/browse/CONNECTORS-703) — Add mapper plugin functionality, and regular expression mapper. WARNING: This change represents a schema change!! *(Maciej Lizewski, Karl Wright)*
- [CONNECTORS-740](https://issues.apache.org/jira/browse/CONNECTORS-740) — Add documentation for filesystem connector changes and for filesystem output connector. Also refactor filesystem connector for better UI. *(Karl Wright)*
- [CONNECTORS-738](https://issues.apache.org/jira/browse/CONNECTORS-738) — Update how-to-build-and-deploy to reflect new connectors. *(Karl Wright)*
- [CONNECTORS-728](https://issues.apache.org/jira/browse/CONNECTORS-728) — Add HDFS connector *(Minoru Osuka, Karl Wright)*
- [CONNECTORS-723](https://issues.apache.org/jira/browse/CONNECTORS-723) — Add a Jira connector. This connector does not yet handle security or comments, but may be extended in the future to do so. *(Andrew Janowczyk, Karl Wright)*
- [CONNECTORS-715](https://issues.apache.org/jira/browse/CONNECTORS-715) — Add sufficient logging to the Web Connector so that people can diagnose their own "why didn't it index" questions. *(TC Tobin-Campbell, Karl Wright)*
- [CONNECTORS-684](https://issues.apache.org/jira/browse/CONNECTORS-684) — Add Dropbox connector end-user documentation for Japanese. *(Shinichiro Abe)*
- [CONNECTORS-698](https://issues.apache.org/jira/browse/CONNECTORS-698) — Add various required metadata values to the GoogleDrive connector. *(Karl Wright)*
- [CONNECTORS-694](https://issues.apache.org/jira/browse/CONNECTORS-694) — Add Google Drive connector. *(Andrew Janowczyk, Karl Wright)*
- [CONNECTORS-692](https://issues.apache.org/jira/browse/CONNECTORS-692) — Add support for basic auth in wiki connector. *(TC Tobin-Campbell, Karl Wright)*
- [CONNECTORS-689](https://issues.apache.org/jira/browse/CONNECTORS-689) — Add ability to crawl user workspaces in LiveLink connector. *(David Morana, Karl Wright)*

## Improvements & Upgrades

- [CONNECTORS-745](https://issues.apache.org/jira/browse/CONNECTORS-745) — Translate FileSystem and HDFS output connector's end-user documentation. *(Minoru Osuka)*
- [CONNECTORS-739](https://issues.apache.org/jira/browse/CONNECTORS-739) — Update included-connectors on site. *(Karl Wright)*
- [CONNECTORS-725](https://issues.apache.org/jira/browse/CONNECTORS-725) — Update to SolrJ 4.3.1. *(Karl Wright)*
- [CONNECTORS-705](https://issues.apache.org/jira/browse/CONNECTORS-705) — Upgrade the CMIS Connector to OpenCMIS 0.9.0 *(Piergiorgio Lucidi)*
- [CONNECTORS-706](https://issues.apache.org/jira/browse/CONNECTORS-706) — Update documentation to require JDK 1.7. *(Karl Wright)*
- [CONNECTORS-635](https://issues.apache.org/jira/browse/CONNECTORS-635) — Alfresco test sometimes fails; upgrade to Alfresco 4.0 recommended *(Piergiorgio Lucidi)*
- [CONNECTORS-693](https://issues.apache.org/jira/browse/CONNECTORS-693) — Support for gzip and deflate encoding for web connector. *(Maciej LiÂ¿ewski, Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-761](https://issues.apache.org/jira/browse/CONNECTORS-761) — Fix broken tab in Jira authority connector, and don't use startsWith in javascript since IE doesn't recognize it. *(Shinichiro Abe, Karl Wright)*
- [CONNECTORS-760](https://issues.apache.org/jira/browse/CONNECTORS-760) — HDFSRepositoryConnector's version string is always start with '-'. *(Minoru Osuka)*
- [CONNECTORS-759](https://issues.apache.org/jira/browse/CONNECTORS-759) — Fix broken content type for login page. *(Shinichiro Abe, Karl Wright)*
- [CONNECTORS-757](https://issues.apache.org/jira/browse/CONNECTORS-757) — NPE's from GoogleDrive connector when crawling documents that don't have a file length. *(Piergiorgio Lucidi, Karl Wright)*
- [CONNECTORS-756](https://issues.apache.org/jira/browse/CONNECTORS-756) — Fix broken JDBC authority UI. *(Karl Wright)*
- [CONNECTORS-755](https://issues.apache.org/jira/browse/CONNECTORS-755) — ant rat-sources finds unlicensed files in alfresco connector *(Karl, Wright, Piergiorgio Lucidi)*
- [CONNECTORS-753](https://issues.apache.org/jira/browse/CONNECTORS-753) — Japanese translations needed for ManifoldCF crawler UI login page and logout link *(Minoru Osuka, Karl Wright)*
- [CONNECTORS-737](https://issues.apache.org/jira/browse/CONNECTORS-737) — Make crawler-UI more secure. This ticket requires that all users log in to the MCF UI, and also prevents passwords from appearing in HTML pages. *(Maciej Lizewski, Karl Wright)*
- [CONNECTORS-751](https://issues.apache.org/jira/browse/CONNECTORS-751) — RequestMinimum field not handled properly in API. *(Maciej Lizewski, Karl Wright)*
- [CONNECTORS-749](https://issues.apache.org/jira/browse/CONNECTORS-749) — HDFSRepositoryConnector can not fetch files. *(Minoru Osuka)*
- [CONNECTORS-748](https://issues.apache.org/jira/browse/CONNECTORS-748) — Fix broken regular expressions in file connector, and modify file output connector to deal with colons in the file name in an acceptable way (so can be used on WIndows too). *(Minoru Osuka, Karl Wright)*
- [CONNECTORS-729](https://issues.apache.org/jira/browse/CONNECTORS-729) — Break up Jira URL into components, with proper javascript checking. *(Karl Wright)*
- [CONNECTORS-744](https://issues.apache.org/jira/browse/CONNECTORS-744) — Use background threads in HDFS output connector. *(Karl Wright)*
- [CONNECTORS-742](https://issues.apache.org/jira/browse/CONNECTORS-742) — Document HDFS connector. *(Karl Wright)*
- [CONNECTORS-741](https://issues.apache.org/jira/browse/CONNECTORS-741) — Document HDFS output connector. *(Karl Wright)*
- *...and 26 additional bug fixes in `CHANGES.txt`.*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
