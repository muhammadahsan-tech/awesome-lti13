# awesome-lti13
lti, lti1p3, lti-tool, awesome-list, edtech, lms, canvas, moodle

# Awesome LTI 1.3 [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources, libraries, tools, and guides for Learning Tools Interoperability (LTI) 1.3 and LTI Advantage — maintained by [Muhammad Ahsan](https://github.com/muhammadahsan-tech), LTI 1.3 architect and integration specialist.

LTI 1.3 is the modern standard by [1EdTech](https://www.1edtech.org/) (formerly IMS Global) that enables secure, standards-based integration between Learning Management Systems (LMS platforms) and external edtech tools. It replaces LTI 1.1 and uses OpenID Connect, OAuth 2.0, and JSON Web Tokens (JWT) for secure launches.

---

## Contents

- [Official Specifications](#official-specifications)
- [Official Testing Tools](#official-testing-tools)
- [LTI Advantage Services](#lti-advantage-services)
- [Libraries by Language](#libraries-by-language)
  - [JavaScript / Node.js](#javascript--nodejs)
  - [Python](#python)
  - [PHP](#php)
  - [Java](#java)
  - [Ruby](#ruby)
  - [Go](#go)
- [Platform-Specific Guides](#platform-specific-guides)
  - [Canvas](#canvas)
  - [Moodle](#moodle)
  - [Blackboard](#blackboard)
- [Open Source Tools & Simulators](#open-source-tools--simulators)
- [Tutorials & Guides](#tutorials--guides)
- [Security & JWT Resources](#security--jwt-resources)
- [Community & Support](#community--support)
- [Contributing](#contributing)

---

## Official Specifications

- [LTI 1.3 Core Specification](https://www.imsglobal.org/spec/lti/v1p3/) — The foundational spec defining the OIDC-based launch flow.
- [LTI Advantage Overview](https://www.imsglobal.org/activity/learning-tools-interoperability) — Overview of LTI Advantage including all four services.
- [IMS Security Framework](https://www.imsglobal.org/spec/security/v1p0/) — The OAuth 2.0 + OIDC security layer LTI 1.3 is built on.
- [LTI 1.3 Implementation Guide](https://www.imsglobal.org/spec/lti/v1p3/impl/) — Practical guidance from 1EdTech on implementing LTI 1.3.
- [Assignment and Grade Services (AGS) Spec](https://www.imsglobal.org/spec/lti-ags/v2p0/) — For passing grades and line items between tools and platforms.
- [Names and Role Provisioning Services (NRPS) Spec](https://www.imsglobal.org/spec/lti-nrps/v2p0/) — For retrieving course membership/roster.
- [Deep Linking 2.0 Spec](https://www.imsglobal.org/spec/lti-dl/v2p0/) — For tools to return content items back to the LMS.
- [Submission Review Spec](https://www.imsglobal.org/spec/lti-sr/v1p0/) — For navigating back to a submission from a graded activity.

---

## Official Testing Tools

- [IMS LTI Reference Implementation](https://lti-ri.imsglobal.org/) — The official 1EdTech sandbox for testing both platform and tool implementations. Essential for certification.
- [1EdTech Conformance Testing](https://www.imsglobal.org/imscert.html) — Official certification program for LTI 1.3 compliant products.

---

## LTI Advantage Services

LTI Advantage is LTI 1.3 Core plus three optional extension services. Understanding each is critical for production implementations.

| Service | Abbreviation | Purpose |
|---|---|---|
| Assignment and Grade Services | AGS | Send/receive grades between tool and LMS gradebook |
| Names and Role Provisioning Services | NRPS | Retrieve course roster and user roles |
| Deep Linking 2.0 | DL | Tool returns content items (resources, links) to LMS |
| Submission Review | SR | Navigate from LMS back to a tool submission |

> **Note from the maintainer:** AGS and Deep Linking are the two services you will implement in almost every real-world integration. NRPS is used when your tool needs to know who is in the course. Get comfortable with all three before going to production.

---

## Libraries by Language

### JavaScript / Node.js

- [ltijs](https://github.com/Cvmcosta/ltijs) — The most widely used Node.js LTI 1.3 library. Supports platform and tool modes, AGS, NRPS, Deep Linking. Built on Express. **Recommended starting point for Node.js.**
- [lti-node-library](https://github.com/SanDiegoCodeSchool/lti-node-library) — LTI 1.3 Tool Provider library for Express. Includes an example tool with grade passback.
- [ims-lti](https://github.com/instructure/ims-lti-1) — Node.js LTI library by Instructure (Canvas creators). Primarily LTI 1.1 but widely referenced.

### Python

- [PyLTI1p3](https://github.com/dmitry-viskov/pylti1p3) — Pure Python LTI 1.3 library supporting both platform and tool. Django and Flask adapters available. **Most complete Python implementation.**
- [pylti1p3-django-example](https://github.com/dmitry-viskov/pylti1p3-django-example) — Full working Django example using PyLTI1p3 with AGS and Deep Linking.
- [lti-flask-starter](https://github.com/topics/lti-tool) — Flask-based LTI tool template for quick starts on Python.

### PHP

- [OAT PHP LTI 1.3 Framework](https://oat-sa.github.io/doc-lti1p3/) — IMS-certified PHP libraries for LTI 1.3. Covers Core, AGS, NRPS, Deep Linking, Proctoring. Symfony bundle included. **Most complete PHP implementation.**
- [php-lti1p3](https://github.com/oat-sa/lib-lti1p3-core) — Core PHP library for LTI 1.3 platform and tool implementations.
- [php-lti1p3-ags](https://github.com/oat-sa/lib-lti1p3-ags) — PHP library specifically for Assignment and Grade Services.
- [php-lti1p3-nrps](https://github.com/oat-sa/lib-lti1p3-nrps) — PHP library for Names and Role Provisioning Services.
- [php-lti1p3-deep-linking](https://github.com/oat-sa/lib-lti1p3-deep-linking) — PHP library for Deep Linking 2.0.

### Java

- [BBDN-LTI-Tool-Provider-Node](https://github.com/blackboard/BBDN-LTI-Tool-Provider-Node) — Blackboard's reference LTI 1.3 tool implementation.
- [lti13-java-demo](https://github.com/topics/lti1p3) — Java demo conforming to Java Web Application specs for LTI 1.3.

### Ruby

- [lti-1.3-rails-template](https://github.com/topics/lti-tool) — Rails template for getting a new LTI 1.3 tool up quickly.
- [IMS LTI Reference Implementation](https://lti-ri.imsglobal.org/) — Written in Ruby, open source, acts as the official test harness.

### Go

- [lti13-go](https://github.com/topics/lti1p3) — LTI 1.3 launch library written in Go. Minimal and fast.

---

## Platform-Specific Guides

### Canvas

- [Canvas LTI 1.3 Developer Docs](https://canvas.instructure.com/doc/api/file.lti_dev_key_config.html) — Official Instructure docs for configuring LTI 1.3 developer keys in Canvas.
- [Canvas LTI Advantage](https://canvas.instructure.com/doc/api/file.lti_overview.html) — Canvas overview of AGS, NRPS, and Deep Linking support.
- [Canvas LTI 1.3 Configuration](https://community.canvaslms.com/t5/Admin-Guide/How-do-I-configure-an-LTI-key-for-an-account/ta-p/140) — Step-by-step Canvas admin guide for LTI key setup.

### Moodle

- [Moodle LTI 1.3 Plugin](https://moodle.org/plugins/mod_lti) — Official Moodle LTI activity plugin.
- [Moodle as LTI Tool](https://docs.moodle.org/en/Publish_as_LTI_tool) — Configure Moodle to act as an LTI tool provider (not just platform).
- [Moodle LTI 1.3 Configuration Guide](https://docs.moodle.org/en/LTI_External_tool) — Admin guide for configuring external LTI tools in Moodle.

### Blackboard

- [Blackboard LTI Getting Started](https://blackboard.github.io/lti/getting-started-with-lti) — Blackboard's complete guide to LTI 1.3 + Advantage implementation.
- [Blackboard Developer Portal](https://developer.anthology.com/) — Register your LTI tool with Anthology/Blackboard.
- [Blackboard REST + LTI](https://blackboard.github.io/rest-apis/learn/getting-started/registry) — Combining REST APIs with LTI for advanced integrations.

---

## Open Source Tools & Simulators

- [IMS LTI Reference Implementation](https://lti-ri.imsglobal.org/) — Simulate both a platform launch and a tool response. The gold standard for testing.
- [lti13-multilms-tool](https://github.com/muhammadahsan-tech/lti13-multilms-tool) — A simulated LTI 1.3 Tool Provider with OIDC launch, JWT validation, Deep Linking, and Grading Services. Works with Canvas, Moodle, and Blackboard. *(Maintained by this repo's author.)*
- - [lti13-jwt-debugger](https://github.com/muhammadahsan-tech/lti13-jwt-debugger) — Free browser-based tool to decode, inspect, and validate LTI 1.3 JWTs instantly. No backend, no login, 100% client-side. **[Live tool →](https://muhammadahsan-tech.github.io/lti13-jwt-debugger)** *(Maintained by this repo's author.)*
- [ltijs DevKit](https://oat-sa.github.io/doc-lti1p3/) — PHP-based development kit that acts as both LTI 1.3 platform and tool for local testing.
- [Microsoft Learn LTI App](https://github.com/microsoft/Learn-LTI) — Open source LTI 1.3 tool connecting Microsoft Learn content to any LMS.

---

## Tutorials & Guides

- [LTI 1.3 Implementation Guide (Blackboard)](https://blackboard.github.io/lti/tutorials/implementation-guide) — One of the best plain-English explanations of the full OIDC launch flow, JWT signing, and security contract.
- [Getting Started with LTI (Blackboard)](https://blackboard.github.io/lti/getting-started-with-lti) — Step-by-step from zero to working LTI 1.3 tool.
- [LTI Bootcamp (IMS Global)](https://github.com/IMSGlobal/ltibootcamp) — Official hands-on learning materials from IMS Global.
- [ltijs Documentation](https://cvmcosta.me/ltijs) — Comprehensive docs for the most popular Node.js LTI library, including platform setup, AGS, and Deep Linking examples.
- [PyLTI1p3 Walkthrough](https://github.com/dmitry-viskov/pylti1p3) — Django and Flask examples with AGS and NRPS working end-to-end.
- [LTI 1.3 JWT Debugger](https://muhammadahsan-tech.github.io/lti13-jwt-debugger) — Paste any LTI 1.3 id_token and get decoded claims, plain-English explanations, and 20+ spec validation checks instantly in the browser.
---

## Security & JWT Resources

Understanding these specs is essential — LTI 1.3 is built on top of all of them.

- [OpenID Connect Specification](https://openid.net/connect/) — LTI 1.3 uses OIDC's 3rd-party initiated login to prevent CSRF attacks.
- [OAuth 2.0 (RFC 6749)](https://datatracker.ietf.org/doc/html/rfc6749) — Used for securing AGS and NRPS service calls between platform and tool.
- [JSON Web Tokens (JWT) - RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519) — LTI messages are signed JWTs. Understanding claims, headers, and signature validation is critical.
- [JWT.io Debugger](https://jwt.io/) — Paste any LTI JWT and inspect claims. Indispensable for debugging launch failures.
- [JSON Web Key Sets (JWKS)](https://datatracker.ietf.org/doc/html/rfc7517) — How platforms and tools exchange public keys for JWT signature verification.

> **Maintainer tip:** The most common LTI 1.3 integration failures come from incorrect JWKS URL configuration, nonce validation errors, and clock skew on JWT expiry. Check these three things first when a launch fails.

---

## Community & Support

- [1EdTech Community Forums](https://www.1edtech.org/community) — Official forums for LTI spec questions and implementation help.
- [IMS Global Slack](https://www.imsglobal.org/community/slack) — Active community of edtech developers working with LTI.
- [Stack Overflow — LTI Tag](https://stackoverflow.com/questions/tagged/lti) — Community Q&A for implementation questions.
- [ltijs GitHub Discussions](https://github.com/Cvmcosta/ltijs/discussions) — Active community around the most popular Node.js LTI library.

---

## Contributing

Contributions are welcome! If you know of a library, tool, guide, or resource that belongs here:

1. Fork this repository
2. Add your resource in the appropriate section with a brief description
3. Open a pull request

Please ensure resources are actively maintained and specifically relevant to LTI 1.3. LTI 1.1-only resources should be noted as such.

---

## About the Maintainer

**Muhammad Ahsan** is a Lead Software Engineer and LTI 1.3 architect who has implemented LTI 1.3 from both sides:

- **As a platform:** Architected LTI 1.3 compliance for a proprietary higher education LMS at [Perdoceo Education Corporation](https://perdoceoed.com/), enabling integration with third-party edtech vendors across AGS, Deep Linking, NRPS, and Submission Review.
- **As a tool:** Designed and built an independent LTI 1.3 Tool Provider compatible with Canvas, Moodle, and Blackboard.

Available for LTI 1.3 consulting and integration architecture. [Get in touch →](https://github.com/muhammadahsan-tech)

---

[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)

This list is licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).
