<p align="center">
  <img src="assets/identity/contemplative-skeleton-transparent.png" width="220" alt="A contemplative skeleton holding a red heart, with a transparent background." />
</p>

# Mxxieri

**Independent Offensive Security Researcher & Self-taught Developer**  
Ecuador · Independent research · Self-taught development

> **More curiosity than resources.**  
> **More questions than certainties.**

I did not take a conventional path into cybersecurity. I started by trying to solve everyday problems with the resources I had available. When existing tools did not meet my needs, I began building my own.

I learn by doing: observing, experimenting, making mistakes, and questioning my own conclusions. I am interested not only in how a system works, but also in what happens beyond what is immediately visible.

This space documents my journey, my projects, and what I still have to learn.

[Research](#research-and-responsible-disclosure) · [Projects](#projects) · [Methodology](#the-delator-theory) · [Technologies](#technologies-and-experimentation) · [Education](#education)

## Research and responsible disclosure

I research vulnerabilities and application security in authorized environments. My focus is on documenting reproducible behavior and communicating findings through responsible disclosure.

The following publications publicly credit **mxxieri**:

- **[CVE-2026-127215 — Kanbanz](https://www.vulncheck.com/advisories/kanbanz-wordpress-plugin-broken-access-control-via-admin-ajax-handlers).** Access control vulnerability. Published by VulnCheck on November 13, 2026. [Official record](https://www.cve.org/CVERecord?id=CVE-2026-127215).
- **[CVE-2026-135031 — Booking and Rental Manager](https://patchstack.com/database/wordpress/plugin/booking-and-rental-manager-for-woocommerce/vulnerability/wordpress-booking-and-rental-manager-plugin-2-8-5-broken-access-control-vulnerability-2).** Missing authorization. Published by Patchstack on November 25, 2026. [Official record](https://www.cve.org/CVERecord?id=CVE-2026-135031).

<!-- Add further recognitions only when public attribution is supported by evidence. Do not list pending, duplicate, or rejected reports as officially credited achievements. -->

## Projects

### PrimeHook

**Application instrumentation, observability, and security research.**

PrimeHook began as an attempt to solve a personal technical problem and evolved into a modular research framework. It integrates Android instrumentation, internal and external observability, Burp Suite, and mitmproxy.

It combines event correlation, native-layer observation, experimental matrices, and differential analysis. It also includes evidence preservation, a reporting lab, and audiovisual replay of research sessions.

My current priority is not to expand its feature set, but to improve the stability, accuracy, and performance of its existing capabilities.

*Private source code. Project undergoing consolidation.*

### HuntAnxiety

**Experimental research engine integrated into PrimeHook.**

It studies relationships between components, identities, events, decisions, and states. It combines perception, correlation, experience, and experimental validation to formulate and test hypotheses.

*Its internal mechanisms remain private.*

### Maxieri Rifas v3

**A full-stack application born out of a real need.**

I developed this system for a small personal venture and to address a trust problem in traditional raffles: how can someone verify that their participation has actually been registered?

Built with PHP, MySQL, and JavaScript, it incorporates authentication, administration, transactional management, concurrency controls, digital tickets with QR codes, public verification, operation history, CSV export, and raffle management.

It was deployed to production and used commercially on a small scale. Its guiding principle is **verifiable transparency**. I now preserve its historical version and have restored its functionality in a local environment.

### RouterLaB

Experimental infrastructure for networking, routing, traffic interception, and communications observability in environments I own or am authorized to test.

### ESP32 FIDO2

Experimental hardware-based authentication and cryptography project. In development; not a certified device.

### Mientras el mundo dormía (While the World Slept)

An interactive web experience that represents my creative side and an earlier stage of my journey as a developer.

## The Delator Theory

I am as interested in the process that leads to a discovery as I am in the discovery itself.

A software component can reveal information about other components through its decisions, states, inconsistencies, and observable effects. I call this personal approach to guiding my investigations **The Delator Theory (La teoría del delator)**.

**Observe → Question → Correlate → Experiment → Verify.**

An anomaly is not a conclusion. Correlating observations helps formulate hypotheses; experiments, negative controls, and alternative explanations help test them. I also preserve results that contradict my expectations.

This is an evolving methodology, not a guarantee of discovering previously unknown vulnerabilities.

## Technologies and experimentation

Technologies I have worked with or experimented with through my projects and laboratories:

- **Development:** Python, PHP, Java, JavaScript, and C/C++.
- **Systems:** Linux, Android, PrimeOS, and Docker.
- **Databases:** MySQL and MariaDB.
- **Instrumentation:** Burp Suite, mitmproxy, Frida, and ADB.
- **Protocols and formats:** HTTP, HTTPS, WebSocket, Protobuf, and TLS.
- **Hardware:** Arduino, ESP32, and nRF24L01.
- **Other areas of exploration:** electronics, robotics, mechatronics, wireless communications, and reverse engineering.
- **Version control and collaboration:** Git and GitHub.

## Education

**Technical qualification — Computer Applications (Técnico de Servicios — Aplicaciones Informáticas)**  
Unidad Educativa San Camilo · Ecuador · 2020

I continue to teach myself by building projects, reading documentation, and putting what I learn to the test.

## Let's connect

I am looking for my first professional opportunity in technology and cybersecurity. I want to meet other researchers and developers, share experiences, collaborate, and learn from different ways of working.

You can find me on GitHub as **[mxxieri](https://github.com/mxxieri)**.

---

**This is only the beginning.**
