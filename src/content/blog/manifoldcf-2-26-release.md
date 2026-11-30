---
title: "Apache ManifoldCF 2.26 Released: Dedicated CSV Connector, Web Redirection Controls, and Core Updates"
description: "Apache ManifoldCF 2.26 introduces a dedicated CSV-only Repository Connector (replacing the deprecated CSV mode in the JDBC connector) along with enhanced Web Connector redirection controls that let administrators..."
pubDate: 2023-11-01T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors", "Web Crawler"]
summary: "Apache ManifoldCF 2.26 introduces a dedicated CSV-only Repository Connector (replacing the deprecated CSV mode in the JDBC connector) along with enhanced Web Connector redirection controls that let administrators force inclusion of redirected hosts while preserving strict seed-host filtering."
featured: false
---
## Release Overview

Apache ManifoldCF 2.26 introduces a dedicated **CSV-only Repository Connector** (replacing the deprecated CSV mode in the JDBC connector) along with enhanced Web Connector redirection controls that let administrators force inclusion of redirected hosts while preserving strict seed-host filtering.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.26` |
| **Release Date** | November 01, 2023 |
| **Tracked Changes** | 2 items in `CHANGES.txt` (2 features, 0 improvements, 0 fixes) |
| **Contributors** | Guylaine Bassett |

## New Features & Connectors

- [PR #152](https://github.com/apache/manifoldcf/pull/152) — Add new CSV-only connector. This is in addition to existing CSV support in the JDBC connector, which is now deprecated. *(Guylaine Bassett)*
- [PR #149](https://github.com/apache/manifoldcf/pull/149) — Add Webconnector feature: The "Force the inclusion of redirection” options allows you to include hosts redirected from original seeds. You might want to use this option if the site you are crawling is subject to redirections. Note that it is not required if the previous option is not checked. Here are the possible behaviors

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
