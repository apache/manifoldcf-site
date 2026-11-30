---
title: "Apache ManifoldCF SDK 1.0.2 Released: ManifoldCF 2.28 Support and ASF Signed Artifacts"
description: "Apache ManifoldCF SDK 1.0.2 adds default support for ManifoldCF 2.28 GA (public Maven dependencies and official Docker images), updates Maven plugins, adopts official Docker Jetty options, and adds ASF GPG artifact signing and KEYS."
pubDate: 2025-02-10T12:00:00Z
author: "Piergiorgio Lucidi"
tags: ["Release", "SDK", "Docker", "Maven"]
summary: "Apache ManifoldCF SDK 1.0.2 adds default support for ManifoldCF 2.28 GA (public Maven dependencies and official Docker images), updates Maven plugins, adopts official Docker Jetty options, and adds ASF GPG artifact signing and KEYS."
featured: false
---
## Release Overview

We are pleased to announce the release of **Apache ManifoldCF SDK 1.0.2**!

The Apache ManifoldCF SDK streamlines developing custom repository, authority, transformation, and output connectors using **Apache Maven** and **Docker**. With version 1.0.2, the SDK aligns with Apache ManifoldCF 2.28 GA and adopts full Apache Software Foundation release signing standards.

## Key Changes in SDK 1.0.2

- **ManifoldCF 2.28 GA Default Support:** Updated the default ManifoldCF dependency version to `2.28` using publicly available Maven artifacts and the official `apache/manifoldcf:2.28` Docker image.
- **Updated Maven Plugins:** Upgraded core Maven build and Docker overlay plugins to their latest compatible versions.
- **ASF Release Signing & Verification:** Release archives are now GPG-signed as required by The Apache Software Foundation, accompanied by a project `KEYS` file for verifying artifacts.
- **Official Jetty Runtime Alignment:** Jetty startup options are now inherited directly from the official Apache ManifoldCF Docker images.

## Quick Start

```bash
# Clone the Apache ManifoldCF SDK
git clone https://github.com/apache/manifoldcf-sdk.git
cd manifoldcf-sdk

# Build your extension JAR and launch ManifoldCF + PostgreSQL via Docker Compose
./run-compose.sh build_start
```

## Resources

- **SDK Repository:** [apache/manifoldcf-sdk](https://github.com/apache/manifoldcf-sdk)
- **Official Docker Images:** [hub.docker.com/r/apache/manifoldcf](https://hub.docker.com/r/apache/manifoldcf)
- **Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
