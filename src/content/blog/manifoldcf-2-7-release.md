---
title: "Apache ManifoldCF 2.7 Released: Add file name of attachment metadata information for email"
description: "Apache ManifoldCF 2.7 delivers 6 new features, 29 bug fixes, including Add file name of attachment metadata information for email; Add metadata information for email attachments."
pubDate: 2017-04-20T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors", "Security"]
summary: "Apache ManifoldCF 2.7 delivers 6 new features, 29 bug fixes, including Add file name of attachment metadata information for email; Add metadata information for email attachments."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.7**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.7` |
| **Release Date** | April 20, 2017 |
| **Tracked Changes** | 35 items in `CHANGES.txt` (6 features, 0 improvements, 29 fixes) |
| **Contributors** | Furkan KAMACI, Cihad Guzel, Karl Wright, Sharnel Merdeck Pereira, Joachim Butz, Kishore Kumar, Markus Schuch, Andrew Shumway (+1 more) |

## New Features & Connectors

- [CONNECTORS-1405](https://issues.apache.org/jira/browse/CONNECTORS-1405) — Add file name of attachment metadata information for email. *(Furkan KAMACI)*
- [CONNECTORS-1402](https://issues.apache.org/jira/browse/CONNECTORS-1402) — Add metadata information for email attachments. *(Furkan KAMACI)*
- [CONNECTORS-1390](https://issues.apache.org/jira/browse/CONNECTORS-1390) — Add user-settable connect timeout field for Active Directory authority. *(Cihad Guzel, Karl Wright)*
- [CONNECTORS-1375](https://issues.apache.org/jira/browse/CONNECTORS-1375) — Add email attachment support, done as separate documents. *(Cihad Guzel, Karl Wright)*
- [CONNECTORS-1368](https://issues.apache.org/jira/browse/CONNECTORS-1368) — Add date range support to email connector. *(Cihad Guzel)*
- [CONNECTORS-1364](https://issues.apache.org/jira/browse/CONNECTORS-1364) — Add support in the JCIFS connector for allowing user- settable bin names. This allows for better resource balancing since it is not possible to discover the correct resource balancing empirically. *(Aeham Abushwashi, Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-1412](https://issues.apache.org/jira/browse/CONNECTORS-1412) — Fix null "to" recipient bug at email connector. *(Furkan KAMACI)*
- [CONNECTORS-1411](https://issues.apache.org/jira/browse/CONNECTORS-1411) — Fix attachment URL template reset bug. *(Furkan KAMACI)*
- [CONNECTORS-1410](https://issues.apache.org/jira/browse/CONNECTORS-1410) — Body is used as content at emails. *(Furkan KAMACI)*
- [CONNECTORS-1408](https://issues.apache.org/jira/browse/CONNECTORS-1408) — Insure that there's a non-null document name in the Solr connector, otherwise there will be no multipart post. *(Cihad Guzel, Karl Wright)*
- [CONNECTORS-1409](https://issues.apache.org/jira/browse/CONNECTORS-1409) — Fix re-processing email bug. *(Furkan KAMACI)*
- [CONNECTORS-1407](https://issues.apache.org/jira/browse/CONNECTORS-1407) — Extract email addresses from email metadata fields. *(Furkan KAMACI)*
- [CONNECTORS-1406](https://issues.apache.org/jira/browse/CONNECTORS-1406) — Fix multiple To and From field bug at email. *(Furkan KAMACI)*
- [CONNECTORS-1401](https://issues.apache.org/jira/browse/CONNECTORS-1401) — Fix Documentum Authority query to exclude access tokens that have matching negative groups or users. *(Sharnel Merdeck Pereira, Karl Wright)*
- [CONNECTORS-1398](https://issues.apache.org/jira/browse/CONNECTORS-1398) — Accept RDF feeds that use lowercase "rdf", even though that's not legal by the spec. *(Joachim Butz, Karl Wright)*
- [CONNECTORS-1196](https://issues.apache.org/jira/browse/CONNECTORS-1196) — New AJAX-based crawler-UI. *(Kishore Kumar, Karl Wright)*
- [CONNECTORS-1395](https://issues.apache.org/jira/browse/CONNECTORS-1395) — Increase zookeeper session timeout to 300000, because we were having sessions expire. *(Karl Wright)*
- [CONNECTORS-1396](https://issues.apache.org/jira/browse/CONNECTORS-1396) — Fix email connector class cast exception. *(Cihad Guzel, Karl Wright)*
- [CONNECTORS-1394](https://issues.apache.org/jira/browse/CONNECTORS-1394) — Fix email connector ArrayIndexOutOfBounds exception. *(Cihad Guzel, Karl Wright)*
- [CONNECTORS-1392](https://issues.apache.org/jira/browse/CONNECTORS-1392) — The Webcrawler connector now has an option to ignore meta robots tags in HTML pages *(Markus Schuch)*
- [CONNECTORS-1389](https://issues.apache.org/jira/browse/CONNECTORS-1389) — The email notification connector now supports multiple comma separated recipients *(Markus Schuch)*
- *...and 14 additional bug fixes in `CHANGES.txt`.*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
