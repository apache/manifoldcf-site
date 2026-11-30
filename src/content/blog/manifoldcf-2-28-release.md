---
title: "Apache ManifoldCF 2.28 Released: Solr 9 Ingester, Generic JSON Authority, Active Directory Groups, and Maven Central Publishing"
description: "Apache ManifoldCF 2.28 introduces major connector and ecosystem enhancements, including a Solr 9 Ingester connector, a new Generic Authority Connector for JSON, Active Directory group management, mobile User-Agent..."
pubDate: 2025-01-15T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors", "Security", "Maven"]
summary: "Apache ManifoldCF 2.28 introduces major connector and ecosystem enhancements, including a Solr 9 Ingester connector, a new Generic Authority Connector for JSON, Active Directory group management, mobile User-Agent crawling options in the Web connector, Google Drive API upgrades, security vulnerability fixes, and full Maven artifact delivery support."
featured: false
---
## Release Overview

Apache ManifoldCF 2.28 introduces major connector and ecosystem enhancements, including a **Solr 9 Ingester connector**, a new **Generic Authority Connector for JSON**, Active Directory group management, mobile User-Agent crawling options in the Web connector, Google Drive API upgrades, security vulnerability fixes, and full Maven artifact delivery support.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.28` |
| **Release Date** | January 15, 2025 |
| **Tracked Changes** | 12 items in `CHANGES.txt` (2 features, 4 improvements, 6 fixes) |
| **Contributors** | Guylaine Bassett, Piergiorgio Lucidi, Soggard, Mingchun Zhao, Douglas C. R. Paes, Karl Wright, Markus Schuch, Maurizio Pillitu |

## Official Release Notes

### Highlights

- [CONNECTORS-1766] - Fix JDBC authority edition error on "Database type" tab
- [CONNECTORS-1768] - Wrong branch version tag generated in GitHub Workflow
- [CONNECTORS-1748] - Add "User-Agent platform" option for crawling mobile websites
- [CONNECTORS-1105] - Add maven delivery targets to poms
- [CONNECTORS-1752] - Solr 9 Ingester connector
- [CONNECTORS-1758] - Google drive api upgrade
- [CONNECTORS-1759] - A new generic authority connector for JSON data exchange format
- [CONNECTORS-1761] - Add Groups management for Active Directory Connector
- [CONNECTORS-1762] - Web Connector: Fix SSL issues in redirections
- [CONNECTORS-1763] - Update the default PostgreSQL JDBC Driver
- [CONNECTORS-1764] - Error publishing Maven artifacts due to the Maven Source Plugin change
- [CONNECTORS-1765] - Fixing vulnerabilities in MCF
- [CONNECTORS-1767] - Update the documentation adding the New Generic Authority Connector

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
