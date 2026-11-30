---
title: "Apache ManifoldCF 2.21 Released: Add support for BASE HREF in web connector"
description: "Apache ManifoldCF 2.21 delivers 1 new feature, 2 improvements, 4 bug fixes, including Add support for BASE HREF in web connector; Update to use JavaMail 1.6.2 to support TLS 1.2 in email repository and notification..."
pubDate: 2022-01-03T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors"]
summary: "Apache ManifoldCF 2.21 delivers 1 new feature, 2 improvements, 4 bug fixes, including Add support for BASE HREF in web connector; Update to use JavaMail 1.6.2 to support TLS 1.2 in email repository and notification connector."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.21**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.21` |
| **Release Date** | January 03, 2022 |
| **Tracked Changes** | 7 items in `CHANGES.txt` (1 features, 2 improvements, 4 fixes) |
| **Contributors** | Piergiorgio Lucidi, Markus Schuch, Karl Wright, Julien Massiera |

## New Features & Connectors

- [CONNECTORS-1680](https://issues.apache.org/jira/browse/CONNECTORS-1680) — Add support for BASE HREF in web connector. *(Karl Wright, Markus Schuch)*

## Improvements & Upgrades

- [CONNECTORS-1682](https://issues.apache.org/jira/browse/CONNECTORS-1682) — Update to use JavaMail 1.6.2 to support TLS 1.2 in email repository and notification connector. *(Markus Schuch)*
- [CONNECTORS-1683](https://issues.apache.org/jira/browse/CONNECTORS-1683) — Update to use Log4j 2.17.0. *(Markus Schuch)*

## Notable Bug Fixes

- [CONNECTORS-1685](https://issues.apache.org/jira/browse/CONNECTORS-1685) — Fix to update the Icu4j dependencies in the Alfresco WARs *(Piergiorgio Lucidi)*
- [CONNECTORS-1684](https://issues.apache.org/jira/browse/CONNECTORS-1684) — Fix javadoc syntax and javadoc build in travis ci. *(Markus Schuch)*
- [CONNECTORS-1626](https://issues.apache.org/jira/browse/CONNECTORS-1626) — Make the CSWS authority connector respect transitive group and project memberships. *(Markus Schuch)*
- [CONNECTORS-1675](https://issues.apache.org/jira/browse/CONNECTORS-1675) — Cut-and-paste error corrected so that mapping connection deletion via API now works. *(Julien Massiera)*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
