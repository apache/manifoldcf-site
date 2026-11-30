---
title: "Apache ManifoldCF 1.7 Released: Add support for auth to open search server connector"
description: "Apache ManifoldCF 1.7 delivers 11 new features, 6 improvements, 38 bug fixes, including Add support for auth to open search server connector; Add connector and plugin support for SharePoint 2013."
pubDate: 2014-08-24T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Connectors", "Security"]
summary: "Apache ManifoldCF 1.7 delivers 11 new features, 6 improvements, 38 bug fixes, including Add support for auth to open search server connector; Add connector and plugin support for SharePoint 2013."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 1.7**. This release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `1.7` |
| **Release Date** | August 24, 2014 |
| **Tracked Changes** | 55 items in `CHANGES.txt` (11 features, 6 improvements, 38 fixes) |
| **Contributors** | Karl Wright, Erlend GarÃ¥sen, Shigeki Kobayashi, Emmanuel Keller, Prasad Perera, Will Parkinson, Shinichiro Abe, Matteo Grolla (+10 more) |

## New Features & Connectors

- [CONNECTORS-1000](https://issues.apache.org/jira/browse/CONNECTORS-1000) — Add support for auth to open search server connector. *(Emmanuel Keller)*
- [CONNECTORS-565](https://issues.apache.org/jira/browse/CONNECTORS-565) — Add connector and plugin support for SharePoint 2013. *(Will Parkinson, Karl Wright)*
- [CONNECTORS-984](https://issues.apache.org/jira/browse/CONNECTORS-984) — Add Tika extraction metadata, and also add ability to ignore tika exceptions. *(Shinichiro Abe, Karl Wright)*
- [CONNECTORS-989](https://issues.apache.org/jira/browse/CONNECTORS-989) — Introduce document sub-components, which is a way of having multiple indexed documents corresponding to a single repository document. *(Matteo Grolla, Karl Wright)*
- [CONNECTORS-992](https://issues.apache.org/jira/browse/CONNECTORS-992) — Add a test to exercise ServiceInterruption within a connector. *(Karl Wright)*
- [CONNECTORS-990](https://issues.apache.org/jira/browse/CONNECTORS-990) — Revamp IRepositoryConnector API to no longer separate getDocumentVersions() and processDocuments(). This modification basically pushes responsibility to determine changes to the repository connector. Backwards compatibility is maintained via code in BaseRepositoryConnector, and new methods have been added to IProcessActivity. WorkerThread has been largely rewritten as a result. *(Karl Wright)*
- [CONNECTORS-981](https://issues.apache.org/jira/browse/CONNECTORS-981) — Add support for SolrInputDocument indexing in Solr connector. *(Alessandro Benedetti, Karl Wright)*
- [CONNECTORS-967](https://issues.apache.org/jira/browse/CONNECTORS-967) — Add links to Java 1.7 and ManifoldCF framework Javadoc for ManifoldCF Javadocs. *(Shinichiro Abe)*
- [CONNECTORS-962](https://issues.apache.org/jira/browse/CONNECTORS-962) — Add support for multiple outputs for a given job. WARNING: Schema change! REST API change! Upgrade from 1.6.x has been added but not yet tested. *(Karl Wright)*
- [CONNECTORS-946](https://issues.apache.org/jira/browse/CONNECTORS-946) — Add pipeline support. This is a major change that adds a new class of connector, UI changes, and includes structural as well as schema changes. WARNING: Schema change!! *(Karl Wright)*
- [CONNECTORS-942](https://issues.apache.org/jira/browse/CONNECTORS-942) — Add output connector method to handle notification of removal of all connection-related records. *(Karl Wright)*

## Improvements & Upgrades

- [CONNECTORS-1011](https://issues.apache.org/jira/browse/CONNECTORS-1011) — Upgrade to httpclient 4.3.5. *(Karl Wright)*
- [CONNECTORS-1006](https://issues.apache.org/jira/browse/CONNECTORS-1006) — Update googledrive API to latest released version. *(Karl Wright)*
- [CONNECTORS-958](https://issues.apache.org/jira/browse/CONNECTORS-958) — Update OpenSearchServer connector to handle metadata, and deal with more current versions of OpenSearchServer. *(Emmanuel Keller)*
- [CONNECTORS-988](https://issues.apache.org/jira/browse/CONNECTORS-988) — Performance improvements for split pipeline crawls. *(Karl Wright)*
- [CONNECTORS-965](https://issues.apache.org/jira/browse/CONNECTORS-965) — Update end-user documentation to reflect multiple outputs per job. *(Karl Wright)*
- [CONNECTORS-940](https://issues.apache.org/jira/browse/CONNECTORS-940) — Upgrade slf4j and commons-logging to latest versions. *(Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-1012](https://issues.apache.org/jira/browse/CONNECTORS-1012) — Upgrade xmlbeans and POI to fix various CVE's. *(Karl Wright)*
- [CONNECTORS-1009](https://issues.apache.org/jira/browse/CONNECTORS-1009) — Fix CMIS connector again, to handle typical case where a new version is a new node. *(Karl Wright)*
- [CONNECTORS-1010](https://issues.apache.org/jira/browse/CONNECTORS-1010) — Use uri hash instead of full URI as lock key to prevent "file name too long" errors on windows. *(Erlend GarÃ¥sen, Shigeki Kobayashi, Karl Wright)*
- [CONNECTORS-1007](https://issues.apache.org/jira/browse/CONNECTORS-1007) — Fix CMIS connector so that tests pass. *(Karl Wright)*
- [CONNECTORS-1004](https://issues.apache.org/jira/browse/CONNECTORS-1004) — CMIS connector was not using latest version of document, which matters for repositories like Alfresco. *(Prasad Perera, Karl Wright)*
- [CONNECTORS-1003](https://issues.apache.org/jira/browse/CONNECTORS-1003) — CMIS connector handling of query string was incorrect. *(Karl Wright)*
- [CONNECTORS-994](https://issues.apache.org/jira/browse/CONNECTORS-994) — Make Alfresco connector pay attention to the scanOnly flag. *(Prasad Perera, Karl Wright)*
- [CONNECTORS-997](https://issues.apache.org/jira/browse/CONNECTORS-997) — Get CMIS connector working again. *(Karl Wright)*
- [CONNECTORS-996](https://issues.apache.org/jira/browse/CONNECTORS-996) — Catch CMIS object not found exception, and also enable CMIS derby IT test. *(Prasad Perera, Karl Wright)*
- [CONNECTORS-995](https://issues.apache.org/jira/browse/CONNECTORS-995) — Connectors dealing with non-indexable documents such as directories should call noDocument() on those documents if they want incremental behavior. *(Karl Wright)*
- [CONNECTORS-993](https://issues.apache.org/jira/browse/CONNECTORS-993) — Pipeline code not handling "no document" case properly. This problem was an oversight of the new pipeline code. Essentially, transformation connectors could choose not to send a document onward to the next stage. If this happened, then the document version information for the corresponding output connection would never get written, and no incremental-ness would be possible. I fixed this by introducing a "noDocument()" IOutputAddActivity method, which transformation connectors should call when they reject a document. *(Karl Wright)*
- [CONNECTORS-991](https://issues.apache.org/jira/browse/CONNECTORS-991) — Make Jira connector perform pre-emptive basic auth since Jira supports guest users. *(Daniel Aschauer, Karl Wright)*
- [CONNECTORS-985](https://issues.apache.org/jira/browse/CONNECTORS-985) — Get UI tests working again. *(Karl Wright)*
- [CONNECTORS-979](https://issues.apache.org/jira/browse/CONNECTORS-979) — Fix ant build so that documentum and filenet show up. *(Karl Wright)*
- [CONNECTORS-980](https://issues.apache.org/jira/browse/CONNECTORS-980) — Output connector gets notified now when job is deleted. *(Karl Wright)*
- *...and 23 additional bug fixes in `CHANGES.txt`.*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
