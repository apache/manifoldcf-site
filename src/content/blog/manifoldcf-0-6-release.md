---
title: "Apache ManifoldCF 0.6 Released: Add NTLM proxy support for Web Connector"
description: "Apache ManifoldCF 0.6 delivers 2 new features, 10 improvements, 26 bug fixes, including Add NTLM proxy support for Web Connector; Add multi-domain-controller support to the Active Directory authority."
pubDate: 2012-07-13T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors"]
summary: "Apache ManifoldCF 0.6 delivers 2 new features, 10 improvements, 26 bug fixes, including Add NTLM proxy support for Web Connector; Add multi-domain-controller support to the Active Directory authority."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 0.6**. This release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `0.6` |
| **Release Date** | July 13, 2012 |
| **Tracked Changes** | 38 items in `CHANGES.txt` (2 features, 10 improvements, 26 fixes) |
| **Contributors** | Jan van Haarst, Karl Wright, Joe Becknell, Sam Ruby, Erlend GarÃ¥sen, Adrian Conlon, Marcin Goss, Shigeki Kobayashi (+2 more) |

## New Features & Connectors

- [CONNECTORS-483](https://issues.apache.org/jira/browse/CONNECTORS-483) — Add NTLM proxy support for Web Connector. *(Karl Wright)*
- [CONNECTORS-460](https://issues.apache.org/jira/browse/CONNECTORS-460) — Add multi-domain-controller support to the Active Directory authority. *(Colin Anderson, Karl Wright)*

## Improvements & Upgrades

- [CONNECTORS-487](https://issues.apache.org/jira/browse/CONNECTORS-487) — Upgrade to HSQLDB 2.2.9. *(Karl Wright)*
- [CONNECTORS-485](https://issues.apache.org/jira/browse/CONNECTORS-485) — Upgrade to manifoldcf solr plugin versions 0.2. *(Karl Wright)*
- [CONNECTORS-99](https://issues.apache.org/jira/browse/CONNECTORS-99) — Improve documentation for JSON in REST services so that syntactic simplifications made by ManifoldCF are spelled out. *(Karl Wright)*
- [CONNECTORS-474](https://issues.apache.org/jira/browse/CONNECTORS-474) — Make it possible to build a complete release candidate and site javadoc without requiring any proprietary libraries or interface code installed. This is accomplished by: (a) including stub non-proprietary classes that can be compiled against, and (b) including WSDLs and XSDs generated from proprietary .NET libraries, but which are not proprietary themselves (according to LEGAL-137). *(Joe Becknell, Sam Ruby, Karl Wright)*
- [CONNECTORS-461](https://issues.apache.org/jira/browse/CONNECTORS-461) — Mime types and document length restrictions and commit option for Solr output connector need documentation *(Erlend GarÃ¥sen)*
- [CONNECTORS-481](https://issues.apache.org/jira/browse/CONNECTORS-481) — Documentation of API is wrong in a few spots. *(Adrian Conlon, Karl Wright)*
- [CONNECTORS-473](https://issues.apache.org/jira/browse/CONNECTORS-473) — Split the ManifoldCF site into two distinct pieces. One is housed under "site/trunk" and contains the project site. The other is housed under "trunk/site" and generates the release documentation. *(Karl Wright)*
- [CONNECTORS-464](https://issues.apache.org/jira/browse/CONNECTORS-464) — Improve document deletion cleanup logic for hopcounts, so that no references to deleted documents remain. *(Karl Wright)*
- [CONNECTORS-436](https://issues.apache.org/jira/browse/CONNECTORS-436) — Upgrade the README.txt file to accurately describe how to work with the binary distribution. *(Karl Wright)*
- [CONNECTORS-431](https://issues.apache.org/jira/browse/CONNECTORS-431) — Update pom.xml versions. *(Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-489](https://issues.apache.org/jira/browse/CONNECTORS-489) — Fix user-agent string in web and rss connectors so that ISA proxies don't refuse to proxy the requests. *(Jan van Haarst)*
- [CONNECTORS-484](https://issues.apache.org/jira/browse/CONNECTORS-484) — The FileNet connector UI has been broken since the i18n work was done on it. *(Joe Becknell, Karl Wright)*
- [CONNECTORS-482](https://issues.apache.org/jira/browse/CONNECTORS-482) — Need to include at least a portion of the HTTP body in history message whenever a non-200 HTTP code comes back. *(Karl Wright)*
- [CONNECTORS-480](https://issues.apache.org/jira/browse/CONNECTORS-480) — Documentum and FileNet connector run.sh scripts broken. *(Joe Becknell, Karl Wright)*
- [CONNECTORS-479](https://issues.apache.org/jira/browse/CONNECTORS-479) — Alfresco end-to-end tests were broken due to missing jetty jar. *(Karl Wright)*
- [CONNECTORS-478](https://issues.apache.org/jira/browse/CONNECTORS-478) — Catch event constraint-violation exception in Derby. This was not being interpreted as a retry situation because it is no longer inside a transaction. *(Marcin Goss, Karl Wright)*
- [CONNECTORS-476](https://issues.apache.org/jira/browse/CONNECTORS-476) — Allow for remote MySQL connections. *(Shigeki Kobayashi, Karl Wright)*
- [CONNECTORS-472](https://issues.apache.org/jira/browse/CONNECTORS-472) — Make changes related to graduation. *(Karl Wright)*
- [CONNECTORS-471](https://issues.apache.org/jira/browse/CONNECTORS-471) — Replace broken HSQLDB 2.2.8 with a trunk build. *(Karl Wright)*
- [CONNECTORS-96](https://issues.apache.org/jira/browse/CONNECTORS-96) — Remove jdbcpool driver, and replace with a simple set of pooling classes. This gives us better control and makes failures on long crawls less likely. *(Karl Wright)*
- [CONNECTORS-469](https://issues.apache.org/jira/browse/CONNECTORS-469) — Hook up context listener to catch web application shutdown more efficiently. *(Karl Wright)*
- [CONNECTORS-453](https://issues.apache.org/jira/browse/CONNECTORS-453) — Getting deadlock problems and other issues with Derby 10.8.1.1. *(Karl Wright)*
- [CONNECTORS-467](https://issues.apache.org/jira/browse/CONNECTORS-467) — Remove outdated taglib directives in web.xml *(Erlend GarÃ¥sen)*
- [CONNECTORS-468](https://issues.apache.org/jira/browse/CONNECTORS-468) — Wrap ResourceBundle class so that missing keys in a resource bundle are dealt with in a friendlier way. *(Karl Wright)*
- [CONNECTORS-466](https://issues.apache.org/jira/browse/CONNECTORS-466) — Fix expression error in CMIS connector javascript. *(Karl Wright)*
- *...and 11 additional bug fixes in `CHANGES.txt`.*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
