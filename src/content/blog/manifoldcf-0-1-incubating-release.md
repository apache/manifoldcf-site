---
title: "Apache ManifoldCF 0.1-incubating Released: First Official Release of Apache ManifoldCF"
description: "Apache ManifoldCF 0.1-incubating is the very first official release of the project under the Apache Incubator, establishing the pluggable repository, authority, and output connector framework along with Apache Solr..."
pubDate: 2011-01-31T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Incubator", "Milestone"]
summary: "Apache ManifoldCF 0.1-incubating is the very first official release of the project under the Apache Incubator, establishing the pluggable repository, authority, and output connector framework along with Apache Solr integration and security-trimmed enterprise search support."
featured: false
---
## Release Overview

Apache ManifoldCF 0.1-incubating is the **very first official release** of the project under the Apache Incubator, establishing the pluggable repository, authority, and output connector framework along with Apache Solr integration and security-trimmed enterprise search support.

| Release Metric | Details |
| --- | --- |
| **Version** | `0.1-incubating` |
| **Release Date** | January 31, 2011 |
| **Tracked Changes** | 72 items in `CHANGES.txt` (16 features, 9 improvements, 47 fixes) |
| **Contributors** | Karl Wright, Grant Ingersoll, David Crossley, Sebb, Ant Elder, Ralph Goers, Various, Chris Mattmann (+16 more) |

## New Features & Connectors

- [CONNECTORS-137](https://issues.apache.org/jira/browse/CONNECTORS-137) — Add ASF headers to the jakarta standard tag library tld's that the crawler-ui uses. RAT detected these as a problem, and I have confirmed that they have an Apache origin. *(Sebb, Karl Wright)*
- [CONNECTORS-131](https://issues.apache.org/jira/browse/CONNECTORS-131) — Create download page with separate references for KEYS, CHANGES.txt, signatures, and artifacts. *(Chris Mattmann, Karl Wright)*
- [CONNECTORS-126](https://issues.apache.org/jira/browse/CONNECTORS-126) — Added a performance tuning page to the site. *(Farzad, Karl Wright)*
- [CONNECTORS-124](https://issues.apache.org/jira/browse/CONNECTORS-124) — Add a null authority connector, so authority tests can be written. *(Karl Wright)*
- [CONNECTORS-113](https://issues.apache.org/jira/browse/CONNECTORS-113) — Add properties that allow quick-start example to work properly with PostgreSQL. *(Farzad, Karl Wright)*
- [CONNECTORS-104](https://issues.apache.org/jira/browse/CONNECTORS-104) — Add convenience feature to web connector to limit hosts to those explicitly mentioned in seeds. *(Jack Krupansky, Karl Wright)*
- [CONNECTORS-57](https://issues.apache.org/jira/browse/CONNECTORS-57) — Add support in Solr connector for selecting whether end-of-job commits take place, on a per-connection basis. *(Jack Krupansky, Karl Wright)*
- [CONNECTORS-41](https://issues.apache.org/jira/browse/CONNECTORS-41) — Add support in the framework for end-of-job notification to the associated output connector, which can take an extended period of time. *(Jack Krupansky, Karl Wright)*
- [CONNECTORS-62](https://issues.apache.org/jira/browse/CONNECTORS-62) — Added additional LCF API Documentation *(Karl Wright)*
- [CONNECTORS-52](https://issues.apache.org/jira/browse/CONNECTORS-52) — Updated documentation to reflect new features added to the Solr connector. *(Karl Wright)*
- [CONNECTORS-44](https://issues.apache.org/jira/browse/CONNECTORS-44) — Add metadata support to the JDBC Connector. *(Rohan G Patil, Karl Wright)*
- [CONNECTORS-38](https://issues.apache.org/jira/browse/CONNECTORS-38) — Add a jetty-based "quick-start". *(Jack Krupansky, Karl Wright)*
- [CONNECTORS-35](https://issues.apache.org/jira/browse/CONNECTORS-35) — Add a method to reset the framework. *(Karl Wright)*
- [CONNECTORS-23](https://issues.apache.org/jira/browse/CONNECTORS-23) — Add usage examples to Command documentation *(Damien Mabin, Karl Wright)*
- [CONNECTORS-22](https://issues.apache.org/jira/browse/CONNECTORS-22) — Add support for ACLs to the Solr Connector. *(Dominique Bejean, Peter Sturge, Karl Wright)*
- *...and 1 additional feature addition in `CHANGES.txt`.*

## Improvements & Upgrades

- [CONNECTORS-147](https://issues.apache.org/jira/browse/CONNECTORS-147) — Disable PDF's everywhere except for user documentation. *(Grant Ingersoll, David Crossley, Karl Wright)*
- [CONNECTORS-148](https://issues.apache.org/jira/browse/CONNECTORS-148) — Creating the database in PostgreSQL failed intermittently when a parameter was used for the encoding; the PostgreSQL documentation specifies that it must be a quoted string in that case. *(Karl Wright)*
- [CONNECTORS-132](https://issues.apache.org/jira/browse/CONNECTORS-132) — Remove build artifacts from the archives, except for documentation. This is to save space. *(Karl Wright)*
- [CONNECTORS-133](https://issues.apache.org/jira/browse/CONNECTORS-133) — Update README.txt to include incubator disclaimer. *(Ant Elder, Sebb, Karl Wright)*
- [CONNECTORS-48](https://issues.apache.org/jira/browse/CONNECTORS-48) — Improve rules description for the SharePoint connector. *(Karl Wright)*
- [CONNECTORS-46](https://issues.apache.org/jira/browse/CONNECTORS-46) — Improve documentation for metadata with the JDBC Connector. *(Rohan G Patil, Karl Wright)*
- [CONNECTORS-36](https://issues.apache.org/jira/browse/CONNECTORS-36) — Improve the Solr Connector's UI to be more intuitive. *(Karl Wright)*
- [CONNECTORS-12](https://issues.apache.org/jira/browse/CONNECTORS-12) — Improve whitespace formatting to be consistent. *(Erik Hatcher, Karl Wright)*
- [CONNECTORS-6](https://issues.apache.org/jira/browse/CONNECTORS-6) — Move documentation from LaTeX to the wiki. *(Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-149](https://issues.apache.org/jira/browse/CONNECTORS-149) — Expire threads did not obey rules as far as deleting documents belonging to other jobs. Also, the test for whether a document was shared between jobs did not take the output connection into account. Finally, I found an infinite loop in the job delete stuffer thread code. *(Karl Wright)*
- [CONNECTORS-146](https://issues.apache.org/jira/browse/CONNECTORS-146) — Problem with document cleanup logic would cause data corruption in carrydown data and in hopcount information. *(Karl Wright)*
- [CONNECTORS-143](https://issues.apache.org/jira/browse/CONNECTORS-143) — Copyright notice needs to be changed to 2011. *(Sebb, Karl Wright)*
- [CONNECTORS-142](https://issues.apache.org/jira/browse/CONNECTORS-142) — License and notice file revisions. *(Ant Elder, Sebb, Ralph Goers, Karl Wright)*
- [CONNECTORS-140](https://issues.apache.org/jira/browse/CONNECTORS-140) — Change build to generate both a -src and a -bin distribution. *(Grant Ingersoll, Karl Wright)*
- [CONNECTORS-139](https://issues.apache.org/jira/browse/CONNECTORS-139) — Change download area to www.apache.org/dist/incubator/manifoldcf, as according to incubator rules. *(Karl Wright)*
- [CONNECTORS-138](https://issues.apache.org/jira/browse/CONNECTORS-138) — Change name of release from 0.1-incubator to 0.1-incubating, as according to incubator rules. *(Various)*
- [CONNECTORS-136](https://issues.apache.org/jira/browse/CONNECTORS-136) — Change rat-sources build target to exclude all files known good despite RAT complaints. *(Sebb, Karl Wright)*
- [CONNECTORS-135](https://issues.apache.org/jira/browse/CONNECTORS-135) — Adjust svn properties of files to be consistent with intended usage. *(Sebb)*
- [CONNECTORS-134](https://issues.apache.org/jira/browse/CONNECTORS-134) — Put README.txt files in all empty directories that are meant for a user to supply third-party content. This prevents the archive from not delivering an empty directory. *(Ant Elder, Sebb, Karl Wright)*
- [CONNECTORS-128](https://issues.apache.org/jira/browse/CONNECTORS-128) — Remove sql quoting logic to make sql injection attacks less possible. *(Grant Ingersoll, Robert Muir, Karl Wright)*
- [CONNECTORS-122](https://issues.apache.org/jira/browse/CONNECTORS-122) — FileNet and Documentum connector-specific process scripts needed. *(Oleg Tikhonov, Karl Wright)*
- [CONNECTORS-127](https://issues.apache.org/jira/browse/CONNECTORS-127) — Broken FileNet Document Classes tab. *(Oleg Tikhonov, Karl Wright)*
- [CONNECTORS-125](https://issues.apache.org/jira/browse/CONNECTORS-125) — Set the default max handles property to be consistent with a default PostgreSQL installation. *(Farzad, Karl Wright)*
- [CONNECTORS-109](https://issues.apache.org/jira/browse/CONNECTORS-109) — Hooked up user-defined functions in Derby to perform the needed regular expression matching and grouping. *(Karl Wright)*
- *...and 32 additional bug fixes in `CHANGES.txt`.*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
