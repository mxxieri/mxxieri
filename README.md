<p align="center">
  <img src="assets/identity/mxxieri-anatomy-of-uncertainty.webp" width="100%" alt="MXXIERI — Independent Security Researcher &amp; Tool Developer. A researcher with curly hair connects observations, evidence and unanswered questions across Burp Suite, PrimeHook and HuntAnxiety." />
</p>

# Mxxieri

**Independent Offensive Security Researcher & Self-taught, AI-assisted Developer**  
Ecuador · Independent research · Self-taught development

 > **More questions than certainties.**

## Anatomy of Uncertainty

**¿Alguna vez te has puesto a pensar si lo que una persona te dice es realmente cierto?**

Especialmente cuando antes ocurrieron distintos acontecimientos que te llevaron a construir tus propias respuestas, relacionar detalles e imaginar escenarios. A veces solo esperas una respuesta que confirme o contradiga tus conclusiones. Pero, cuando se trata de personas, conocer completamente la verdad no siempre es posible.

Hay que convivir con esa incertidumbre. A mí siempre me ha resultado algo caótica.

En las aplicaciones y el software ocurre algo parecido. Con una diferencia: esta vez no quería quedarme con la duda.

PrimeHook y HuntAnxiety nacieron de ese deseo de encontrar respuestas: comprender si lo que un componente afirma coincide con lo que hace, quiénes participan en sus decisiones y qué sucede cuando el origen de un comportamiento está en otro lugar, fuera de nuestra vista.

<details>
<summary>Read this introduction in English</summary>

**Have you ever wondered whether what someone tells you is really true?**

Especially when earlier events have led you to construct your own answers, connect details, and imagine different scenarios. Sometimes all you want is an answer that confirms or contradicts your conclusions. But when people are involved, knowing the whole truth is not always possible.

You have to live with that uncertainty. I have always found it somewhat chaotic.

Something similar happens in applications and software. With one difference: this time, I did not want to be left wondering.

PrimeHook and HuntAnxiety grew out of that desire to find answers: to understand whether what a component claims matches what it does, who participates in its decisions, and what happens when the origin of a behavior lies somewhere else, outside our view.

</details>

*A bilingual documentary series about learning to see inside software, questioning conclusions, learning through mistakes, and building with limited resources.*

**[Leer el capítulo 01 · Español](anatomy-of-uncertainty/es/01-anatomia-de-la-incertidumbre.md)** · **[Read chapter 01 · English](anatomy-of-uncertainty/en/01-anatomy-of-uncertainty.md)**

[Índice · Contents](anatomy-of-uncertainty/README.md) · [Observaciones · Observations](anatomy-of-uncertainty/observations/OBS-01.md) · [Diagrama · Diagram](anatomy-of-uncertainty/diagrams/perspectivas.md) · [Galería · Gallery](anatomy-of-uncertainty/media/README.md)

---

## About me

I did not take a conventional path into cybersecurity. I started by trying to solve everyday problems with the resources I had available. When existing tools did not meet my needs, I began building my own.

I learn by doing: observing, experimenting, making mistakes, and questioning my own conclusions. I am interested not only in how a system works, but also in what happens beyond what is immediately visible.

This space documents my journey, my projects, and what I still have to learn. I want to share not only what worked, but also the mistakes, constraints, and decisions that shaped my work, so that others with limited computing resources can find a starting point of their own.

[Documentary](anatomy-of-uncertainty/README.md) · [Research](#research-and-responsible-disclosure) · [Projects](#projects) · [Methodology](#the-delator-theory) · [Technologies](#technologies-and-experimentation) · [Education](#education) · [AI-assisted development](#ai-assisted-development) · [Contact](#lets-connect)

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

<p>
  <a href="anatomy-of-uncertainty/media/README.md#05-canales-de-captura--capture-channels"><img src="anatomy-of-uncertainty/media/images/05-capture-channels.png" width="640" alt="PrimeHook capture-channel controls on 29 November 2026; Linux stopped and J7 disconnected." /></a>
</p>

*ES · Panel de captura, 29 nov 2026: canales detenidos o desconectados en esta toma histórica.*  
*EN · Capture panel, 29 Nov 2026: channels are stopped or disconnected in this historical view.*

#### Anatomía interactiva de una investigación · Interactive Anatomy of an Investigation

Explore the experimental scenario, identities, observation instruments, correlation, HuntAnxiety and evidence in a single expandable map.

[Mapa interactivo · Interactive map](https://mxxieri.github.io/mxxieri/) — Interactive GitHub Pages explorer. [HTML source](docs/index.html).

*Private source code. Project undergoing consolidation.*

### HuntAnxiety

**Experimental research engine integrated into PrimeHook.**

It studies relationships between components, identities, events, decisions, and states. It combines perception, correlation, experience, and experimental validation to formulate and test hypotheses.

<p>
  <a href="anatomy-of-uncertainty/media/README.md#03-matrices-y-correlación--matrices-and-correlation"><img src="anatomy-of-uncertainty/media/images/03-experimental-map.png" width="640" alt="Historical HuntAnxiety exploration map, 20 November 2026; private experiment labels covered by black bars." /></a>
</p>

*ES · Mapa experimental, 20 nov 2026. Etiquetas privadas ocultas; estados y recuentos originales.*  
*EN · Experimental map, 20 Nov 2026. Private labels redacted; original states and counts retained.*

[Galería documental · Documentary gallery](anatomy-of-uncertainty/media/README.md) — evolución, conversación y límites de estas imágenes / evolution, conversation, and the limits of these images.

*Its internal mechanisms remain private.*

### PrimeHook OS

**Experimental operating environment for a specialized local AI agent.**

I am developing a Debian-based environment that brings PrimeHook, its existing instruments, and its documented knowledge together with a local language model. Rather than asking the model to reproduce the work of existing components, I am exploring how it can interpret information, communicate, and coordinate within a human-directed workflow.

Initial offline experiments on an Intel Core i3-2100 (2011), with 12 GB of RAM, a mechanical hard drive, and no dedicated GPU, have demonstrated conversation through the experimental PrimeHook panel using Gemma 4 E4B. Further work focuses on inference efficiency, context management, memory retrieval, and the quality of interpretation. Full operational capability and dedicated-hardware stability remain under evaluation.

[Antecedentes visuales y desarrollo de PrimeHook OS · Visual background and PrimeHook OS development](anatomy-of-uncertainty/media/README.md#07-del-panel-conversacional-a-primehook-os--from-conversation-to-primehook-os).

*Experimental prototype. Not a production-ready distribution.*

### Maxieri Rifas v3

**A full-stack application born out of a real need.**

I developed this system for a small personal venture and to address a trust problem in traditional raffles: how can someone verify that their participation has actually been registered?

Built with PHP, MySQL, and JavaScript, it incorporates authentication, administration, transactional management, concurrency controls, digital tickets with QR codes, public verification, operation history, CSV export, and raffle management.

It was deployed to production and used commercially on a small scale. Its guiding principle is **verifiable transparency**. I now preserve its historical version and have restored its functionality in a local environment.

<p>
  <a href="projects/maxieri-rifas-v3/README.md"><img src="projects/maxieri-rifas-v3/images/01-purpose.png" width="480" align="top" alt="Maxieri Rifas home page: verifiable transparency, shown in the local restoration." /></a>
  <a href="projects/maxieri-rifas-v3/README.md"><img src="projects/maxieri-rifas-v3/images/06-public-history.png" width="240" align="top" alt="Public participation lookup and history in the local restoration; buyer and QR redacted." /></a>
</p>

*ES · Portada y consulta pública de la restauración local, nov 2026. Datos personales y QR ocultos; estas tomas no documentan las ventas comerciales históricas.*  
*EN · Home page and public lookup from the local restoration, Nov 2026. Personal details and QR redacted; these views do not document historical commercial sales.*

**[Recorrer la galería de Maxieri Rifas v3 · Explore the Maxieri Rifas v3 gallery](projects/maxieri-rifas-v3/README.md)**

### RouterLaB

**Changing the Point of Observation · Cambiar el punto de observación**

Experimental network observability infrastructure built to study Android communications in my own laboratory without requiring root on the phone.

The initial controlled experiment observed HTTP and HTTPS with Android's global proxy disabled. A later stage introduced a configurable hybrid architecture with explicit proxy and transparent fallback, independent of the USB cable during capture. Linux administrative privileges and application TLS trust policies remain relevant.

**[Historia, arquitectura y evolución · Story, architecture and evolution](projects/routerlab/README.md)**

<a id="esp32-fido2"></a>

### PrimeKey — Experimental Hardware Authenticator

Experimental hardware-based authentication and cryptography project. In development; not a certified device.

**Más allá de una contraseña / Beyond a Password.** From an ESP32 signing experiment to persistent identity, an experimental CTAP subset, and a Linux UHID bridge. Hardware discovery is documented; complete registration and authentication are validated in simulation. A full browser-to-hardware ceremony remains unverified in the reviewed records.

**[Leer la historia · Español](projects/primekey/es/mas-alla-de-una-contrasena.md)** · **[Read the story · English](projects/primekey/en/beyond-a-password.md)**  
[Arquitectura y evidencia · Architecture and evidence](projects/primekey/README.md)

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

## AI-assisted development

My learning and development process is openly AI-assisted. ChatGPT has been my principal learning mentor: it helped me understand unfamiliar concepts, formulate questions, structure ideas, and develop habits of documentation, backup, and verification. Codex and Claude have contributed to software implementation, integration, technical analysis, and validation.

I direct the projects, define their objectives and constraints, and take responsibility for decisions and conclusions. I do not claim to have written every line of code independently. AI-generated results are subject to review and verification, and uncertainty is recorded rather than concealed.

## Education

**Technical qualification — Computer Applications (Técnico de Servicios — Aplicaciones Informáticas)**  
Unidad Educativa San Camilo · Ecuador · 2020

I continue to teach myself by building projects, reading documentation, and putting what I learn to the test.

## Let's connect

I am looking for my first professional opportunity in technology and cybersecurity. I am also open to research collaborations, mentorship, and programs that support independent developers and researchers. I want to share experiences, learn from different ways of working, and continue developing my projects responsibly.

You can find me on GitHub as **[mxxieri](https://github.com/mxxieri)**.

---

**This is only the beginning.**
