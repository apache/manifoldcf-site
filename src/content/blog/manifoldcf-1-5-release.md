---
title: "Apache ManifoldCF 1.5 Released: Federated Authorities, ZooKeeper Coordination, Claims Auth, and Email Connector"
description: "Apache ManifoldCF 1.5 is a landmark feature release introducing federated authority support, multiple authorization domains, Apache ZooKeeper process coordination, multiple concurrent agents processes, SharePoint..."
pubDate: 2014-02-07T12:00:00Z
author: "Apache ManifoldCF Project Team"
tags: ["Release", "Architecture", "Security", "Connectors"]
summary: "Apache ManifoldCF 1.5 is a landmark feature release introducing federated authority support, multiple authorization domains, Apache ZooKeeper process coordination, multiple concurrent agents processes, SharePoint Claims-based authorization, a new Email repository connector, and a revamped administrative UI."
featured: false
---
## Release Overview

Apache ManifoldCF 1.5 is a landmark feature release introducing **federated authority support**, **multiple authorization domains**, **Apache ZooKeeper process coordination**, **multiple concurrent agents processes**, **SharePoint Claims-based authorization**, a new **Email repository connector**, and a revamped administrative UI.

| Release Metric | Details |
| --- | --- |
| **Version** | `1.5` |
| **Release Date** | February 07, 2014 |
| **Tracked Changes** | 60 items in `CHANGES.txt` (13 features, 9 improvements, 38 fixes) |
| **Contributors** | Karl Wright, Erlend GarÃ¥sen, Alessandro Benedetti, David Morana, Piergiorgio Lucidi, Minoru Osuka, Fran Alvarez, Will Parkinson (+16 more) |

## New Features & Connectors

- [CONNECTORS-840](https://issues.apache.org/jira/browse/CONNECTORS-840) — Add ability to suppress all non-specified metadata fields in Solr connector. *(Alessandro Benedetti, Karl Wright)*
- [CONNECTORS-754](https://issues.apache.org/jira/browse/CONNECTORS-754) — Add claim space selection for SharePoint native authority, so that it works with Claim Space servers. *(Will Parkinson, Karl Wright)*
- [CONNECTORS-851](https://issues.apache.org/jira/browse/CONNECTORS-851) — Add mail.jar to connector wsdl builder to turn off warnings. Also provide ability to extend build with optional include. *(B. Scott Michel, Karl Wright)*
- [CONNECTORS-850](https://issues.apache.org/jira/browse/CONNECTORS-850) — Add maximum recrawl interval parameter for all jobs. NOTE: Schema change!! *(Florian Schmedding, Karl Wright)*
- [CONNECTORS-553](https://issues.apache.org/jira/browse/CONNECTORS-553) — Add email connector. *(Tishan DahanaYakage, Piergiorgio Lucidi, Karl Wright)*
- [CONNECTORS-827](https://issues.apache.org/jira/browse/CONNECTORS-827) — Add a feature which removes all ingeststatus records for an output connection, in case that the target index is gone forever and is inaccessible. *(Swami Rajamohan, Karl Wright)*
- [CONNECTORS-832](https://issues.apache.org/jira/browse/CONNECTORS-832) — Add example second agents process to all multiprocess examples. *(Karl Wright)*
- [CONNECTORS-819](https://issues.apache.org/jira/browse/CONNECTORS-819) — Add missing metadata to JCIFS connector. *(Graeme Seaton)*
- [CONNECTORS-810](https://issues.apache.org/jira/browse/CONNECTORS-810) — Update JDBC connector documentation, and add documentation for the JDBC authority connector. *(Karl Wright)*
- [CONNECTORS-805](https://issues.apache.org/jira/browse/CONNECTORS-805) — Add author name/email support to RSS connector. *(Benjamin Brandmeier, Karl Wright)*
- [CONNECTORS-808](https://issues.apache.org/jira/browse/CONNECTORS-808) — Add raw jdbc string so smart users can override the default behavior and supply gobbledegook Oracle connect strings. *(Marcello Lorenzi, Karl Wright)*
- [CONNECTORS-803](https://issues.apache.org/jira/browse/CONNECTORS-803) — Add automatic and manual ability to clean out repohistory rows. *(Marcello Lorenzi, Karl Wright)*
- [CONNECTORS-792](https://issues.apache.org/jira/browse/CONNECTORS-792) — Introduce concepts of authorization domain and authority group, and appropriate UI, API, etc. changes. This is to support federated authorization models such as what SharePoint Claim Space fundamentally does, where there are multiple authorities per repository. WARNING: Schema change! *(Karl Wright)*

## Improvements & Upgrades

- [CONNECTORS-849](https://issues.apache.org/jira/browse/CONNECTORS-849) — Upgrade to Hadoop 2.2.0. *(Karl Wright)*
- [CONNECTORS-847](https://issues.apache.org/jira/browse/CONNECTORS-847) — Upgrade to SolrJ 4.6.0. *(Karl Wright)*
- [CONNECTORS-842](https://issues.apache.org/jira/browse/CONNECTORS-842) — Update documentation to describe the functioning of the org.apache.manifoldcf.mysql.client property. *(Chris Griffin, Karl Wright)*
- [CONNECTORS-831](https://issues.apache.org/jira/browse/CONNECTORS-831) — Refactor ReprioritizationTracker so that it uses the interface/factory paradigm. *(Karl Wright)*
- [CONNECTORS-781](https://issues.apache.org/jira/browse/CONNECTORS-781) — Add support for multiple agents processes. This ticket involved changing much of the underlying infrastructure for the framework, including adding lock manager features, revamping the agents framework, building tests, and adding schema features that allow for an agents process failure. All in all, a very significant change, which could well have introduced various instabilities. Please don't hesitate to note any issues. *(Graeme Seaton, Karl Wright)*
- [CONNECTORS-817](https://issues.apache.org/jira/browse/CONNECTORS-817) — Improve SharePoint logging. *(Mark Libucha, Karl Wright)*
- [CONNECTORS-804](https://issues.apache.org/jira/browse/CONNECTORS-804) — Web connector documentation is out of date. *(Shigeki Kobayashi, Karl Wright)*
- [CONNECTORS-801](https://issues.apache.org/jira/browse/CONNECTORS-801) — Refactor JDBC authority to bring it into compliance with current conventions in JDBC connector. Warning: this change is not backwards compatible! JDBC authority queries now require explicit return column names for the user id and token queries! *(Karl Wright)*
- [CONNECTORS-798](https://issues.apache.org/jira/browse/CONNECTORS-798) — Bring JDBC connector support for CLOBs into the modern era. This also required extension of the CharacterInputFile paradigm slightly - a new method to find the utf8 byte length was needed. *(Karl Wright)*

## Notable Bug Fixes

- [CONNECTORS-874](https://issues.apache.org/jira/browse/CONNECTORS-874) — Uncaught runtime exception when SolrJ can't talk to zookeeper. *(Karl Wright)*
- [CONNECTORS-872](https://issues.apache.org/jira/browse/CONNECTORS-872) — Throttling hang for web connector, as well as web connector not obeying rate throttling. *(Erlend GarÃ¥sen, Karl Wright)*
- [CONNECTORS-873](https://issues.apache.org/jira/browse/CONNECTORS-873) — SolrCloud now depends on noggit; include this in the build and dependencies. *(Alessandro Benedetti, Karl Wright)*
- [CONNECTORS-871](https://issues.apache.org/jira/browse/CONNECTORS-871) — Fix versions caused by the commit for CONNECTORS-833. *(David Morana, Karl Wright)*
- [CONNECTORS-866](https://issues.apache.org/jira/browse/CONNECTORS-866) — Fix lock-clean scripts. *(Karl Wright)*
- [CONNECTORS-864](https://issues.apache.org/jira/browse/CONNECTORS-864) — Alfresco only provides 100 search results using CMIS connector with Apache ManifoldCF *(Piergiorgio Lucidi)*
- [CONNECTORS-865](https://issues.apache.org/jira/browse/CONNECTORS-865) — Wrong version of the parent pom in the alfresco-4-war *(Piergiorgio Lucidi)*
- [CONNECTORS-863](https://issues.apache.org/jira/browse/CONNECTORS-863) — Increase the number of zookeeper connections allowed; this permits agents processes to start on linux. *(Karl Wright)*
- [CONNECTORS-862](https://issues.apache.org/jira/browse/CONNECTORS-862) — Reduce the binary image footprint by consolidating the various lib directories and just changing classpaths. *(Karl Wright)*
- [CONNECTORS-861](https://issues.apache.org/jira/browse/CONNECTORS-861) — Reduce the example worker thread count so that we don't run out of zookeeper resources on Windows. *(Karl Wright)*
- [CONNECTORS-860](https://issues.apache.org/jira/browse/CONNECTORS-860) — Remove zookeeper.jar from a number of contexts where it should not be. This will reduce the binary footprint by some amount and also prevent more than one zookeeper.jar from being in the classpath at a time. *(Karl Wright)*
- [CONNECTORS-858](https://issues.apache.org/jira/browse/CONNECTORS-858) — HDFS repository and output connectors need to be fully compatible with multiple Hadoop 2.2.0 file system protocols. *(Minoru Osuka, Karl Wright)*
- [CONNECTORS-859](https://issues.apache.org/jira/browse/CONNECTORS-859) — Authority tokens should be prefixed with the group name, not the connection name. *(Fran Alvarez, Karl Wright)*
- [CONNECTORS-854](https://issues.apache.org/jira/browse/CONNECTORS-854) — Enable stale connection checks on all http fetches. Not sure why it was disabled long ago, but it causes problems when connections are pooled for longer than the server wants the connection to survive. *(Shinichiro Abe, Karl Wright)*
- [CONNECTORS-855](https://issues.apache.org/jira/browse/CONNECTORS-855) — Use -D switch in start-webapps scripts to point to the right properties.xml file. Otherwise who knows where the properties may come from. *(David Morana, Karl Wright)*
- *...and 23 additional bug fixes in `CHANGES.txt`.*

## Downloads & Release Resources

- **Full Changelog:** [CHANGES.txt on GitHub](https://github.com/apache/manifoldcf/blob/trunk/CHANGES.txt)
- **Release Archives:** [Apache ManifoldCF Archive](https://archive.apache.org/dist/manifoldcf/)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Community Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
