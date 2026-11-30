---
title: "Apache ManifoldCF 2.24 Released: Add connection-specific timeouts to ES connector"
description: "Apache ManifoldCF 2.24 delivers 2 new features, 5 bug fixes, including Add connection-specific timeouts to ES connector; Add support for proxies in Confluence V6 connector."
pubDate: 2022-12-03T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors"]
summary: "Apache ManifoldCF 2.24 delivers 2 new features, 5 bug fixes, including Add connection-specific timeouts to ES connector; Add support for proxies in Confluence V6 connector."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 2.24**. This second-generation release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `2.24` |
| **Release Date** | December 03, 2022 |
| **Tracked Changes** | 7 items in `CHANGES.txt` (2 features, 0 improvements, 5 fixes) |
| **Contributors** | Markus Schuch, Nguyen Huu |

## New Features & Connectors

- [CONNECTORS-1738](https://issues.apache.org/jira/browse/CONNECTORS-1738) — Add connection-specific timeouts to ES connector. *(Nguyen Huu)*
- [CONNECTORS-1737](https://issues.apache.org/jira/browse/CONNECTORS-1737) — Add support for proxies in Confluence V6 connector. *(Nguyen Huu)*

## Notable Bug Fixes

- [CONNECTORS-1739](https://issues.apache.org/jira/browse/CONNECTORS-1739) — Reuse escaping facilities. *(Markus Schuch)*
- [CONNECTORS-1731](https://issues.apache.org/jira/browse/CONNECTORS-1731) — Better handling for ServiceInterruption exceptions. *(Nguyen Huu)*
- [CONNECTORS-1726](https://issues.apache.org/jira/browse/CONNECTORS-1726) — Mismatch between form parameters in generic connector. *(Nguyen Huu)*
- [CONNECTORS-1725](https://issues.apache.org/jira/browse/CONNECTORS-1725) — Fix reference to translation string, generic connector. *(Nguyen Huu)*
- [CONNECTORS-1724](https://issues.apache.org/jira/browse/CONNECTORS-1724) — Free up crossthread buffer when error returned in GenericConnector. *(Nguyen Huu)*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
