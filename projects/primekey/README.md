# PrimeKey — Experimental Hardware Authenticator

**Más allá de una contraseña / Beyond a Password**

[Portafolio / Portfolio](../../README.md#primekey--experimental-hardware-authenticator) · **[Leer la historia](es/mas-alla-de-una-contrasena.md)** · **[Read the story](en/beyond-a-password.md)**

**ES.** ¿Qué significa que una máquina reconozca una llave? Este proyecto empezó explorando una firma criptográfica y fue encontrando preguntas más exigentes: conservar una identidad, separar credenciales por sitio, pedir presencia física y hablar el lenguaje que esperan las aplicaciones. PrimeKey es el nombre documental provisional del proyecto ESP32 de Mxxieri; no implica un cambio de firmware ni del nombre anunciado por el dispositivo.

**EN.** What does it mean for a machine to recognize a key? This project began by exploring a cryptographic signature and uncovered harder questions: retaining an identity, separating credentials by site, requesting physical presence, and speaking the language applications expect. PrimeKey is the provisional documentary name for Mxxieri’s ESP32 project; it does not rename its firmware or device advertisement.

> **Estado documentado / Documented status — revisión / review: 1 Dec 2026.** Prototipo experimental, sin certificación FIDO2. Detección HID virtual y GetInfo sobre el ESP32 documentados; registro y autenticación validados en simulación. El ciclo completo desde un navegador con el hardware sigue sin evidencia suficiente en los registros revisados. / Experimental prototype without FIDO2 certification. Virtual HID detection and GetInfo against the ESP32 are documented; registration and authentication were validated in simulation. The reviewed records do not yet establish a complete browser-to-hardware ceremony.

<p>
  <a href="architecture.md"><img src="assets/architecture.svg" width="480" alt="Conceptual PrimeKey architecture: Linux application, UHID and host bridge, CP2102 UART, ESP32 CTAP, NVS storage, and BOOT presence. Not a hardware photograph or execution trace." /></a>
</p>

*ES · Diagrama conceptual elaborado a partir del código, no una fotografía ni una demostración.*  
*EN · Conceptual diagram derived from source review, not a photograph or demonstration.*

## Recorrido / Explore

| Lectura / Reading | Contenido / Contents |
|---|---|
| [Más allá de una contraseña — ES](es/mas-alla-de-una-contrasena.md) | Historia, problemas, decisiones y evolución / History, problems, decisions, and evolution |
| [Beyond a Password — EN](en/beyond-a-password.md) | La misma historia en inglés / The same story in English |
| [Arquitectura / Architecture](architecture.md) | Componentes, fronteras y capacidades / Components, boundaries, and capabilities |
| [Evidencia y alcance / Evidence and scope](evidence/README.md) | Qué está documentado, qué se simuló y qué falta / What is documented, simulated, and unresolved |

## Material conservado / Preserved material

**ES.** Esta entrega se basa en documentación, código y registros históricos existentes. No se ejecutaron nuevas pruebas, compilaciones, operaciones serie ni cambios del dispositivo. No se encontraron fotografías técnicas publicables en el material revisado; la correspondencia privada queda fuera. Los únicos recursos visuales nuevos son conceptuales. [Integridad de los recursos documentales](SHA256SUMS).

**EN.** This delivery uses existing documentation, source, and historical records. No new tests, builds, serial operations, or device changes were performed. No publishable technical photographs were found in the reviewed material; private correspondence is excluded. New visuals are conceptual only. [Documentary resource integrity](SHA256SUMS).

El firmware, el código privado, los respaldos y cualquier material criptográfico o de NVS permanecen fuera del repositorio público. / Firmware, private source, backups, and cryptographic or NVS material remain outside this public repository.
