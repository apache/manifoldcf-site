---
title: "Apache ManifoldCF 0.4-incubating Released: Add infrastructure that permits the database class to initialize a..."
description: "Apache ManifoldCF 0.4-incubating delivers 18 new features, 5 improvements, 40 bug fixes, including Add infrastructure that permits the database class to initialize a connection every time it is pulled from the pool...."
pubDate: 2012-02-02T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Incubator", "Connectors", "Security"]
summary: "Apache ManifoldCF 0.4-incubating delivers 18 new features, 5 improvements, 40 bug fixes, including Add infrastructure that permits the database class to initialize a connection every time it is pulled from the pool. This is necessary to support HSQLDB, because a number of HSQLDB's states are actually maintained in the JDBC driver and thus cannot be managed well in a pooled connection paradigm; Added a shutdown hook to the AgentRun command, so that if you ^C out of it you can rerun."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 0.4-incubating** (Apache Incubator). This release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `0.4-incubating` |
| **Release Date** | February 02, 2012 |
| **Tracked Changes** | 63 items in `CHANGES.txt` (18 features, 5 improvements, 40 fixes) |
| **Contributors** | Piergiorgio Lucidi, Karl Wright, Fred Toussi, Shinichiro Abe, Erlend GarÃ¥sen, Michael Kelleher, Luca Stancapiano, Tobias Wunderlich (+1 more) |

## New Features & Connectors

- [CONNECTORS-330](https://issues.apache.org/jira/browse/CONNECTORS-330) — Add infrastructure that permits the database class to initialize a connection every time it is pulled from the pool. This is necessary to support HSQLDB, because a number of HSQLDB's states are actually maintained in the JDBC driver and thus cannot be managed well in a pooled connection paradigm. *(Fred Toussi, Karl Wright)*
- [CONNECTORS-319](https://issues.apache.org/jira/browse/CONNECTORS-319) — Added a shutdown hook to the AgentRun command, so that if you ^C out of it you can rerun. *(Karl Wright)*
- [CONNECTORS-311](https://issues.apache.org/jira/browse/CONNECTORS-311) — added missing licenses *(Piergiorgio Lucidi)*
- [CONNECTORS-301](https://issues.apache.org/jira/browse/CONNECTORS-301) — added the detailed JavaDoc for the CMIS connector and integration tests *(Piergiorgio Lucidi)*
- [CONNECTORS-300](https://issues.apache.org/jira/browse/CONNECTORS-300) — added the defaul values for the CMIS connector configuration *(Piergiorgio Lucidi)*
- [CONNECTORS-302](https://issues.apache.org/jira/browse/CONNECTORS-302) — Add a specific Server tab for CMIS-related configuration information *(Piergiorgio Lucidi)*
- [CONNECTORS-297](https://issues.apache.org/jira/browse/CONNECTORS-297) — Add a description of ant download-dependencies for Building the SharePoint connector to how-to-build-and-deploy.html. *(Shinichiro Abe)*
- [CONNECTORS-295](https://issues.apache.org/jira/browse/CONNECTORS-295) — Add the support for multivalue properties *(Piergiorgio Lucidi)*
- [CONNECTORS-209](https://issues.apache.org/jira/browse/CONNECTORS-209) — Add support for remote HSQLDB instances. There are now configuration parameters for specifying protocol, server, and instance name, which if specified cause the HSQLDB driver to communicate to the specified remote instance. *(Karl Wright)*
- [CONNECTORS-277](https://issues.apache.org/jira/browse/CONNECTORS-277) — Add the ability to select namespaces and title prefixes to the Wiki connector. *(Tobias Wunderlich, Karl Wright)*
- [CONNECTORS-276](https://issues.apache.org/jira/browse/CONNECTORS-276) — Pull down jtds and mysql drivers from maven repository in the ant build (download-dependencies target), and add these dependencies in appropriate places in the maven build as well. *(Karl Wright)*
- [CONNECTORS-273](https://issues.apache.org/jira/browse/CONNECTORS-273) — Add last-modified metadata to indexing for the Wiki connector. *(Tobias Wunderlich, Karl Wright)*
- [CONNECTORS-256](https://issues.apache.org/jira/browse/CONNECTORS-256) — Add a Wiki connector, including basic sanity tests and build logic. *(Karl Wright, Tobias Wunderlich)*
- [CONNECTORS-257](https://issues.apache.org/jira/browse/CONNECTORS-257) — Add cache control fields to make Active Directory authority configuration more flexible with regards to cache. *(Karl Wright, Shinichiro Abe)*
- [CONNECTORS-87](https://issues.apache.org/jira/browse/CONNECTORS-87) — Add a framework load test. *(Karl Wright)*
- *...and 3 additional feature additions in `CHANGES.txt`.*

## Improvements & Upgrades

- [CONNECTORS-298](https://issues.apache.org/jira/browse/CONNECTORS-298) — Improve the SSL error message when no trusted certs are found. *(Michael Kelleher, Karl Wright)*
- [CONNECTORS-283](https://issues.apache.org/jira/browse/CONNECTORS-283) — Upgrade to jcifs.jar 1.3.17 in the ant build (download-dependencies target). *(Shinichiro Abe)*
- [CONNECTORS-266](https://issues.apache.org/jira/browse/CONNECTORS-266) — Upgraded the CMIS Connector libraries to OpenCMIS 0.5.0 *(Piergiorgio Lucidi)*
- [CONNECTORS-259](https://issues.apache.org/jira/browse/CONNECTORS-259) — Enable support for MySQL in JDBC connector. *(Karl Wright)*
- [CONNECTORS-271](https://issues.apache.org/jira/browse/CONNECTORS-271) — Wiki connector now has end-user documentation. *(Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-349](https://issues.apache.org/jira/browse/CONNECTORS-349) — Content binary is not correctly read *(Piergiorgio Lucidi)*
- [CONNECTORS-343](https://issues.apache.org/jira/browse/CONNECTORS-343) — Fix lack of proper escaping for values in the Alfresco, CMIS, and OpenSearchServer connectors. Fix broken tabs in the Alfresco and CMIS connectors. *(Karl Wright)*
- [CONNECTORS-342](https://issues.apache.org/jira/browse/CONNECTORS-342) — Fix bad HTML in the File System connector. *(Karl Wright)*
- [CONNECTORS-321](https://issues.apache.org/jira/browse/CONNECTORS-321) — Correct a problem with external HSQLDB databases where the schema wasn't being reliably set for the session. *(Fred Toussi, Karl Wright)*
- [CONNECTORS-325](https://issues.apache.org/jira/browse/CONNECTORS-325) — Adeguate the content identifier with the Alfresco node reference *(Piergiorgio Lucidi)*
- [CONNECTORS-326](https://issues.apache.org/jira/browse/CONNECTORS-326) — Fix the ant image build target to not use build-dev. *(Karl Wright)*
- [CONNECTORS-315](https://issues.apache.org/jira/browse/CONNECTORS-315) — Include the latest distributed versions of the plugin jars. *(Karl Wright)*
- [CONNECTORS-323](https://issues.apache.org/jira/browse/CONNECTORS-323) — Fix *.sh files in multiprocess-example. *(Shinichiro Abe)*
- [CONNECTORS-313](https://issues.apache.org/jira/browse/CONNECTORS-313) — Reorganize the dist directory to include a multiprocess example as well as a single process example. *(Shinichiro Abe, Karl Wright)*
- [CONNECTORS-320](https://issues.apache.org/jira/browse/CONNECTORS-320) — Fix issues with remote HSQLDB driver having to do with schema discovery. *(Karl Wright)*
- [CONNECTORS-308](https://issues.apache.org/jira/browse/CONNECTORS-308) — Get the alfresco connector integration tests to run under ant. *(Piergiorgio Lucidi, Karl Wright)*
- [CONNECTORS-310](https://issues.apache.org/jira/browse/CONNECTORS-310) — Get the alfresco connector to build with Maven on a clean system. This involves pushing some of the dependencies that are not available via the current maven repository into the local repository. I wound up just changing the bouncycastle dep to 140 instead of 137, but did not change the others because I wasn't sure of the potential effects. *(Piergiorgio Lucidi, Karl Wright)*
- [CONNECTORS-312](https://issues.apache.org/jira/browse/CONNECTORS-312) — Move the Meridio web service into a separate package, like we did for the SharePoint 3.0 plugin. *(Karl Wright)*
- [CONNECTORS-304](https://issues.apache.org/jira/browse/CONNECTORS-304) — extended the endpoint parameter of the CMIS Connector with protocol, server, port and path *(Piergiorgio Lucidi)*
- [CONNECTORS-307](https://issues.apache.org/jira/browse/CONNECTORS-307) — CMIS and Alfresco connector configuration UI loses configuration when you switch tabs *(Piergiorgio Lucidi)*
- *...and 25 additional bug fixes in `CHANGES.txt`.*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
