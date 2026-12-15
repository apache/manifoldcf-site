---
title: "Apache ManifoldCF 2.32 Released: Spring Boot 4.2, REST API v2, and the Modern Admin Console"
description: "Official release announcement for Apache ManifoldCF 2.32 featuring Spring Boot 4.2 executable WAR, REST API v2 with OpenAPI 3.x and GitOps, the Modern Admin Console UI, security hardening, and dual Docker images."
pubDate: 2026-12-15T12:00:00Z
author: "Piergiorgio Lucidi"
tags: ["Release", "Spring Boot", "REST API", "Security"]
summary: "Official release of Apache ManifoldCF 2.32 under CONNECTORS-1785 and CONNECTORS-1793: Spring Boot 4.2 executable WAR, REST API v2 with OpenAPI 3.x and configuration-as-code, the Modern Admin Console UI, removal of Apache Axis 1.4 after archiving the SharePoint SOAP connector, Apache Tika 4.2.0, and dual Docker image variants."
featured: true
---

## 1. Key Highlights at a Glance

We are proud to announce the official release of **Apache ManifoldCF 2.32**!

Release 2.32 delivers the largest set of user-facing changes since the Java 25 modernization in 2.31. It adds a Spring Boot 4.2 runtime, a complete REST API v2 with OpenAPI 3.x and configuration-as-code (GitOps), a new Modern Admin Console UI, and important security hardening.

| Feature / Area | Upgrade / Change | Key Benefit |
| --- | --- | --- |
| **Spring Boot Runtime** | Spring Boot 4.2 executable WAR (`mcf-spring-boot-app.war`) on Java 25 | Modern deployment option with virtual threads enabled by default |
| **REST API v2** | `/api/v2/*`, OpenAPI 3.x, Swagger UI, RFC 9457 errors | Standard API contract, interactive docs, and automation-ready error responses |
| **Configuration-as-Code** | Export, dry-run diff, and apply endpoints (`/api/v2/config/*`) | GitOps workflows for managing ManifoldCF configuration |
| **Modern Admin Console** | Single-page UI at `/ui/` with full Legacy Crawler-UI parity | Cleaner interface, reports with charts and CSV/JSON export, light/dark mode, 4 locales |
| **Security Hardening** | SharePoint SOAP connector archived, Apache Axis 1.4 removed | Resolves 5 Dependabot CVEs; `trunk` reaches 0 open Dependabot alerts |
| **Dependency Upgrades** | Apache Tika 4.2.0, MongoDB Java Sync Driver 5.x | Current upstream libraries and connector fixes |
| **Docker Images** | Classic Jetty (`2.32`) and Spring Boot (`2.32-spring-boot`) variants | Pick the runtime that fits your deployment |

## 2. Spring Boot 4.2 Executable WAR

Apache ManifoldCF 2.32 ships a new Spring Boot 4.2 executable WAR under **CONNECTORS-1785**. It runs on Java 25 with virtual threads enabled and offers a smaller footprint than the classic image.

The Spring Boot variant includes:

- **REST API v2** at `/api/v2/*` with HTTP Basic authentication.
- **RFC 9457 Problem Details** error responses.
- **Actuator health and metrics** at `/actuator/health` and `/api/v2/health`.
- **OpenAPI 3.x** specification at `/api/v2/openapi`.
- **Interactive Swagger UI** at `/mcf-api-service/swagger-ui`.
- **Configuration-as-Code (GitOps)** with declarative export, dry-run diff, and apply endpoints at `/api/v2/config/*`.

The classic Jetty distribution remains available. Legacy endpoints keep backwards compatibility in both variants: the Legacy Crawler-UI (`/login.jsp`), REST API v1 (`/mcf-api-service/json/*`), and Authority Service (`/mcf-authority-service/UserACLs`).

## 3. Modern Admin Console UI

Under **CONNECTORS-1793**, version 2.32 introduces a modern single-page Admin Console at `/ui/`.

The new console provides:

- Full parity with the Legacy Crawler-UI and a dynamic bridge for connector configuration forms.
- All 6 status and history reports with interactive SVG charts and CSV/JSON export.
- A live activity tail drawer for monitoring running jobs.
- Visual dry-run diff cards for GitOps configuration changes.
- Light and dark mode.
- Four UI locales: English, Spanish, Japanese, and Chinese.
- A headless-Chrome Selenium end-to-end test suite (`ModernAdminUiBrowserEndToEndTest`).

## 4. Security Hardening & Dependency Upgrades

Security was a major focus of this release.

- **SharePoint SOAP connector archived (CONNECTORS-1798):** The legacy SOAP-based SharePoint connector moved to `legacy-connectors/sharepoint/`. End-of-life `org.apache.axis:axis:1.4` was removed from both the Maven and Ant builds. This resolves five Dependabot CVEs: `CVE-2023-40743`, `CVE-2019-0227`, `CVE-2018-8032`, `CVE-2014-3596`, and `CVE-2012-5784`. The `trunk` branch now has **0 open Dependabot alerts**.
- **Apache Tika 4.2.0 (CONNECTORS-1788):** The Tika transformation connector and core dependencies were upgraded to Apache Tika 4.2.0.
- **MongoDB Java Sync Driver 5.x (CONNECTORS-1791):** The MongoDB output connector was upgraded to the 5.x driver, and the GridFS connector was cleaned up.
- **Additional hardening (CONNECTORS-1789, CONNECTORS-1792):** Strict sort column validation and canonical mapping were added for repository connection queue and history reports. The unused `TrustingSSLSocketFactoryProducer` class was removed. Maven and Ant dependencies were updated against Dependabot and Trivy findings, and `SECURITY.md` was published.

> **Breaking change:** If your `connectors.xml` references `SharePointRepository`, `SharePointAuthority`, or `SharePointADAuthority`, remove those entries when you upgrade to 2.32. The legacy SOAP SharePoint connectors are no longer part of the active build.

## 5. Docker Images, CI/CD & End-to-End Testing

Release 2.32 publishes two official Docker image variants on [Docker Hub (`apache/manifoldcf`)](https://hub.docker.com/r/apache/manifoldcf/tags):

- **Classic Jetty (`Dockerfile`):** `apache/manifoldcf:2.32` (also tagged `latest`).
- **Spring Boot (`Dockerfile.spring-boot`):** `apache/manifoldcf:2.32-spring-boot` (also tagged `spring-boot`), with a built-in `/actuator/health` `HEALTHCHECK` and a smaller footprint.

```bash
# Run the Spring Boot 4.2 + Modern Admin Console image
docker run -d --name manifoldcf-sb -p 8345:8345 apache/manifoldcf:2.32-spring-boot

# Run the Classic Jetty image
docker run -d --name manifoldcf -p 8345:8345 apache/manifoldcf:2.32
```

The release also includes:

- **CI/CD modernization (CONNECTORS-1790):** A new Ant CI workflow and updated GitHub Actions workflows using the latest ASF-approved patterns.
- **Distribution and Docker E2E suite (PR #198):** A zero-dependency Python 3 black-box test runner (`src/test/e2e/e2e_test.py`) that validates both the `legacy` and `spring-boot` local examples and Docker images. It covers a full FileSystem to NullOutput crawl, UI login, the Authority Service, REST v1/v2, OpenAPI/Swagger, and GitOps export.

## 6. Website, Technical Wiki & SDK

- **Brand new website (CONNECTORS-1495):** The Apache ManifoldCF project website was modernized.
- **Official GitHub Technical Wiki (CONNECTORS-1796):** The [Apache ManifoldCF GitHub Wiki](https://github.com/apache/manifoldcf/wiki) was enabled and populated with guides for Spring Boot, the Modern Admin Console, REST API v2 and GitOps, Docker images, the SDK, and all connectors.
- **SDK modernization (CONNECTORS-1797):** The Apache ManifoldCF SDK was updated for Java 25 and ManifoldCF 2.31/2.32 Spring Boot support, with bug fixes and developer experience improvements.

## 7. How to Upgrade to Apache ManifoldCF 2.32

**Prerequisites:** OpenJDK 25 or higher.

**Docker Quickstart:**

```bash
docker pull apache/manifoldcf:2.32
docker run -d -p 8345:8345 --name manifoldcf apache/manifoldcf:2.32
```

**Spring Boot Quickstart:**

```bash
docker pull apache/manifoldcf:2.32-spring-boot
docker run -d -p 8345:8345 --name manifoldcf-sb apache/manifoldcf:2.32-spring-boot
# Modern Admin Console -> http://localhost:8345/ui/
# OpenAPI / Swagger UI -> http://localhost:8345/mcf-api-service/swagger-ui
```

Before upgrading, remove any `SharePointRepository`, `SharePointAuthority`, or `SharePointADAuthority` entries from `connectors.xml` if you used the legacy SOAP-based SharePoint connectors.

For migration guides and deployment details, see the [Technical Wiki](https://github.com/apache/manifoldcf/wiki), the [full release notes](https://github.com/apache/manifoldcf/releases/tag/release-2.32), and the attached `apache-manifoldcf-2.32.CHANGES.txt`.

## 8. Acknowledgments & Community

This release was made possible by the dedicated work of the Apache ManifoldCF PMC and community contributors. Thank you to all developers, testers, and users who provided feedback during the 2.32 development cycle.

- **GitHub Repository:** [apache/manifoldcf](https://github.com/apache/manifoldcf)
- **Release Notes:** [Release 2.32](https://github.com/apache/manifoldcf/releases/tag/release-2.32)
- **Technical Wiki:** [github.com/apache/manifoldcf/wiki](https://github.com/apache/manifoldcf/wiki)
- **Issue Tracker:** [Apache Jira (CONNECTORS)](https://issues.apache.org/jira/projects/CONNECTORS)
- **Mailing Lists:** `dev@manifoldcf.apache.org` / `user@manifoldcf.apache.org`
