---
title: "Apache ManifoldCF 0.2-incubating Released: Add support to the Derby driver for periodic analysis and reindexing,..."
description: "Apache ManifoldCF 0.2-incubating delivers 9 new features, 5 improvements, 8 bug fixes, including Add support to the Derby driver for periodic analysis and reindexing, since after 10.7.1.1 it seems this is now..."
pubDate: 2011-05-17T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Incubator", "Connectors", "Security"]
summary: "Apache ManifoldCF 0.2-incubating delivers 9 new features, 5 improvements, 8 bug fixes, including Add support to the Derby driver for periodic analysis and reindexing, since after 10.7.1.1 it seems this is now supported; Add a method to the database abstraction to return the maximum number of OR clauses in a query. This is to make Derby efficient, since it can't seem to use indexes in this situation."
featured: false
---
## Release Overview

The Apache ManifoldCF community is pleased to announce the release of **Apache ManifoldCF 0.2-incubating** (Apache Incubator). This release brings together community-contributed connector enhancements, platform improvements, and bug fixes.

| Release Metric | Details |
| --- | --- |
| **Version** | `0.2-incubating` |
| **Release Date** | May 17, 2011 |
| **Tracked Changes** | 22 items in `CHANGES.txt` (9 features, 5 improvements, 8 fixes) |
| **Contributors** | Erlend GarÃ¥sen, Karl Wright, Koji Sekiguchi, Oleg Tikhonov, Fuad Efendi, Robert Muir, Carina Lannig, Nicolas Max |

## New Features & Connectors

- [CONNECTORS-170](https://issues.apache.org/jira/browse/CONNECTORS-170) — Add support to the Derby driver for periodic analysis and reindexing, since after 10.7.1.1 it seems this is now supported. *(Karl Wright)*
- [CONNECTORS-169](https://issues.apache.org/jira/browse/CONNECTORS-169) — Add a method to the database abstraction to return the maximum number of OR clauses in a query. This is to make Derby efficient, since it can't seem to use indexes in this situation *(Karl Wright)*
- [CONNECTORS-159](https://issues.apache.org/jira/browse/CONNECTORS-159) — Add support for external PostgreSQL server *(Erlend GarÃ¥sen, Karl Wright)*
- [CONNECTORS-162](https://issues.apache.org/jira/browse/CONNECTORS-162) — Add infrastructure support for derived resource loading, so that individual connectors can use this model to prevent jar conflicts. *(Karl Wright)*
- [CONNECTORS-160](https://issues.apache.org/jira/browse/CONNECTORS-160) — Add local trust store and working https support for Solr connector. *(Carina Lannig, Karl Wright)*
- [CONNECTORS-151](https://issues.apache.org/jira/browse/CONNECTORS-151) — Add folder support to FileNet connector. *(Oleg Tikhonov, Karl Wright)*
- [CONNECTORS-154](https://issues.apache.org/jira/browse/CONNECTORS-154) — Add an ant target, and tests, that work against the postgresql database. *(Karl Wright)*
- [CONNECTORS-153](https://issues.apache.org/jira/browse/CONNECTORS-153) — Add support for robots meta tag to web connector. *(Erlend GarÃ¥sen, Karl Wright)*
- [CONNECTORS-129](https://issues.apache.org/jira/browse/CONNECTORS-129) — Add an API reset/outputconnections/xxx command, to forget the index state for an output connection. *(Karl Wright)*

## Improvements & Upgrades

- [CONNECTORS-165](https://issues.apache.org/jira/browse/CONNECTORS-165) — Upgrade to jetty 6.1.26, plus patches, which is what Solr is using. *(Robert Muir, Karl Wright)*
- [CONNECTORS-156](https://issues.apache.org/jira/browse/CONNECTORS-156) — Update site to describe work-around instructions. *(Karl Wright)*
- [CONNECTORS-152](https://issues.apache.org/jira/browse/CONNECTORS-152) — Refactor notification thread and states to make the framework more resilient. *(Karl Wright)*
- [CONNECTORS-145](https://issues.apache.org/jira/browse/CONNECTORS-145) — Refactor cleanup worker threads, expire threads, and document delete threads to handle failure of the output connection gracefully. *(Karl Wright)*
- [CONNECTORS-130](https://issues.apache.org/jira/browse/CONNECTORS-130) — Block the Solr output connector from accepting documents that have folder-level security. *(Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-188](https://issues.apache.org/jira/browse/CONNECTORS-188) — Change the eol-style attribute to LF for all the .sh files. *(Erlend GarÃ¥sen, Karl Wright)*
- [CONNECTORS-172](https://issues.apache.org/jira/browse/CONNECTORS-172) — At the advice of the Derby team, build Derby in "insane" mode to allow it to recover from internal errors. *(Koji Sekiguchi, Karl Wright)*
- [CONNECTORS-166](https://issues.apache.org/jira/browse/CONNECTORS-166) — Pull a Derby fix down from trunk into Derby 10.7.1.1, to fix deadlock problems *(Oleg Tikhonov, Karl Wright)*
- [CONNECTORS-168](https://issues.apache.org/jira/browse/CONNECTORS-168) — Change error reporting logic in Solr connector to handle non-XML responses *(Fuad Efendi, Karl Wright)*
- [CONNECTORS-163](https://issues.apache.org/jira/browse/CONNECTORS-163) — Use Derby 10.7.1.1. *(Oleg Tikhonov, Karl Wright)*
- [CONNECTORS-157](https://issues.apache.org/jira/browse/CONNECTORS-157) — Web crawler url resolution was broken for relative paths, because the way java.net.URI resolved them changed. *(Karl Wright)*
- [CONNECTORS-155](https://issues.apache.org/jira/browse/CONNECTORS-155) — Fix a query bug with fetching the job status of a single, specified job. *(Karl Wright)*
- [CONNECTORS-148](https://issues.apache.org/jira/browse/CONNECTORS-148) — Intermittent failures creating the PostgreSQL database still occurring; traced the problem this time to PostgreSQL not accepting a parameter for the password when creating a user. *(Nicolas Max, Karl Wright)*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
