---
title: "Apache ManifoldCF 2.19 Released: Connector Enhancements, Dependency Updates, and Bug Fixes"
description: "Apache ManifoldCF 2.19 delivers 4 bug fixes, including Elastic Search connector now limits size of URI according to ES rules. Standard MCF hashing is done to insure this, but only if the documentURI is large enough..."
pubDate: 2021-05-10T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors"]
summary: "Apache ManifoldCF 2.19 delivers 4 bug fixes, including Elastic Search connector now limits size of URI according to ES rules. Standard MCF hashing is done to insure this, but only if the documentURI is large enough to warrant it."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.19**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.19` |
| **Release Date** | May 10, 2021 |
| **Tracked Changes** | 4 items in `CHANGES.txt` (0 features, 0 improvements, 4 fixes) |
| **Contributors** | Shirai Takashi, Karl Wright, Julien Massiera |

## Notable Bug Fixes

- [CONNECTORS-1666](https://issues.apache.org/jira/browse/CONNECTORS-1666) — Elastic Search connector now limits size of URI according to ES rules. Standard MCF hashing is done to insure this, but only if the documentURI is large enough to warrant it. *(Shirai Takashi, Karl Wright)*
- [CONNECTORS-1656](https://issues.apache.org/jira/browse/CONNECTORS-1656) — Ensure legit XML is produced for Tika by the html extractor. *(Julien Massiera)*
- [CONNECTORS-1661](https://issues.apache.org/jira/browse/CONNECTORS-1661) — Encoding for multipart requests is sometimes not set by the new UI, so assume UTF-8 if that happens. *(Julien Massiera)*
- [CONNECTORS-1662](https://issues.apache.org/jira/browse/CONNECTORS-1662) — Apparently sometimes JIRA doesn't form the encoding properly. *(Julien Massiera)*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
