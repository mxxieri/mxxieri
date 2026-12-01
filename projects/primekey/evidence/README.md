# Evidencia y alcance / Evidence and scope

[PrimeKey](../README.md) · [Historia ES](../es/mas-alla-de-una-contrasena.md) · [Story EN](../en/beyond-a-password.md) · [Arquitectura / Architecture](../architecture.md)

**Corte documental / Documentary cutoff:** registros históricos del 28 nov 2026, revisados el 1 dic 2026 / historical records from 28 Nov 2026, reviewed on 1 Dec 2026.

**ES.** Esta página distingue código inspeccionado, resultados consignados en documentación y un extracto de salida original. No constituye una nueva ejecución ni un inventario del dispositivo conectado hoy. Los registros privados de procedencia se conservan fuera del repositorio público.

**EN.** This page distinguishes inspected source, results recorded in documentation, and a selected original-output excerpt. It is not a new execution or inventory of a currently connected device. Private provenance records remain outside the public repository.

## E01 — Identidad UART / UART identity

**ES.** El documento histórico de validación informa una clave pública P-256 válida, firma verificada, rechazo de un reto modificado y autenticación tras reinicio EN/RTS. En esa etapa el dispositivo respondía al protocolo de identidad, no a GetInfo CTAP. Es un resultado **documentado del hardware de identidad anterior**, no del registro WebAuthn con el firmware CTAP posterior.

**EN.** Historical validation records a valid P-256 public key, a verified signature, rejection of an altered challenge, and authentication after an EN/RTS restart. At that stage the device answered the identity protocol, not CTAP GetInfo. This is a **documented result for earlier identity hardware**, not WebAuthn registration with the later CTAP firmware.

## E02 — Núcleo y simulación / Core and simulation

**ES.** La validación registra 30 pruebas aprobadas en una etapa inicial, 16 del núcleo con sanitizadores y 41 al ampliar el conjunto con el puente. La lectura estática encuentra actualmente 8 pruebas de identidad, 16 de CTAP, 6 del cliente y 11 del puente: **41 métodos de prueba**. Contar métodos no vuelve a validar sus resultados. Las 16 pruebas de sanitizadores son un subconjunto, no una cifra adicional.

**EN.** Validation records 30 passing tests at an earlier stage, 16 core tests under sanitizers, and 41 after expanding the suite with the bridge. Static inspection currently finds 8 identity, 16 CTAP, 6 client, and 11 bridge tests: **41 test methods**. Counting methods does not revalidate outcomes. The 16 sanitizer tests are a subset, not an additional total.

**ES.** Los casos del núcleo incluyen registro/autenticación con Fido2Server, firmas y retos alterados, separación por sitio, claves independientes, exclusión, almacenamiento lleno/corrupto, reinicio, contador y CBOR malformado. El backend Linux utiliza OpenSSL/archivo y presencia simulada. Esas comprobaciones no verifican el GPIO real, la entropía física, cortes eléctricos en NVS ni una ceremonia en navegador.

**EN.** Core cases include Fido2Server registration/authentication, altered signatures and challenges, site separation, independent keys, exclusion, full/corrupt storage, restart, counters, and malformed CBOR. The Linux backend uses OpenSSL/files and simulated presence. These checks do not validate real GPIO, physical entropy, NVS power loss, or a browser ceremony.

## E03 — Compilación y carga / Build and upload

**ES.** La etapa inicial documenta compilación con Arduino ESP32 3.3.12: 332508 bytes de programa y 25156 de variables globales. No se midió allí el heap en ejecución. Después, el log ROM conserva esta salida original seleccionada:

**EN.** Initial documentation records a build with Arduino ESP32 3.3.12: 332508 program bytes and 25156 bytes of global variables. Runtime heap was not measured there. A later ROM-loader log preserves this selected original output:

```text
Wrote 332656 bytes at 0x00010000 in 33.3 seconds (80.0 kbit/s).
Verifying written data...
Hash of data verified.
```

[Extracto de texto / Text excerpt](flash-verification.txt)

**ES.** Las tres líneas se copiaron literalmente del registro existente; se excluyeron puerto, dirección de hardware y resto de la sesión. Los tamaños 332508 y 332656 pertenecen a hitos distintos: no se afirma identidad entre sus binarios. El hash verificado acredita la escritura indicada, no una certificación ni un login. La documentación de la etapa posterior indica que solo se escribió la aplicación y se conservó NVS.

**EN.** These three lines were copied literally from the existing log; the port, hardware address, and remaining session are excluded. Sizes 332508 and 332656 belong to different milestones: binary identity is not asserted. Hash verification establishes the indicated write, not certification or login. Later-stage documentation says only the application was written and NVS was preserved.

## E04 — Transporte y placa CTAP / Transport and CTAP hardware

**ES.** La actualización histórica de validación informa que Linux/python-fido2 detectó un HID virtual y que funcionaron INIT, PING fragmentado y GetInfo. Según el código, INIT y PING se atienden en el puente; GetInfo se reenvía al ESP32. También se documentan espera de presencia y cancelación con estado 0x2d sin crear credenciales. No se conserva en esta entrega una traza completa de registro/login CTAP físico.

**EN.** The historical validation update records Linux/python-fido2 discovery of a virtual HID and working INIT, fragmented PING, and GetInfo. Source shows INIT and PING handled by the bridge, while GetInfo is forwarded to the ESP32. Presence waiting and cancellation with status 0x2d without creating credentials are also documented. This delivery contains no complete physical CTAP registration/login trace.

## E05 — Qué se puede afirmar / Claim boundaries

| Capacidad / Capability | Respaldo / Support | Alcance / Scope |
|---|---|---|
| Firma P-256 e identidad tras reinicio / P-256 signing and identity after restart | Validación histórica de placa, E01 / Historical board validation, E01 | Firmware UART anterior; no prueba el posterior CTAP / Earlier UART firmware; does not validate later CTAP |
| Registro y autenticación CTAP / CTAP registration and authentication | Código y resultados documentados del simulador, E02 / Source and documented simulator results, E02 | No es una ceremonia de navegador con la placa / Not a browser ceremony with the board |
| Firmware compilado y cargado / Firmware built and uploaded | Documentación y log seleccionado, E03 / Documentation and selected log, E03 | No se publica el firmware / Firmware is not published |
| Detección de llave y GetInfo / Key discovery and GetInfo | Validación histórica Linux/python-fido2, E04 / Historical Linux/python-fido2 validation, E04 | Mxxieri también informa detección en aplicaciones; no se infiere qué aplicaciones completaron registro / Mxxieri also reports application detection; completed registration in particular applications is not inferred |
| Pulsación aceptada por la placa CTAP / Accepted CTAP hardware button gesture | Implementación y pruebas simuladas / Implementation and simulated tests | La evidencia física conservada cubre espera/cancelación / Preserved hardware evidence covers waiting/cancellation |
| Persistencia de credenciales CTAP físicas / Physical CTAP credential persistence | NVS implementada y persistencia simulada / Implemented NVS and simulated persistence | No se extrapola la prueba de identidad anterior / Earlier identity persistence is not extrapolated |
| Registro y login completos en navegador / Complete browser registration and login | Sin registro suficiente en el material revisado / Insufficient reviewed record | Pendiente de evidencia / Evidence pending |
| Certificación FIDO2 / FIDO2 certification | No acreditada / Not established | Prototipo experimental / Experimental prototype |

## E06 — Privacidad y edición / Privacy and editing

**ES.** El material revisado no aportó fotos técnicas publicables; las dos imágenes encontradas en el árbol del proyecto son correspondencia privada y se excluyen. El diagrama es conceptual y nuevo, elaborado con responsabilidades del código; no simula una captura. Ningún fragmento público contiene claves, firmas de usuario, identificadores de credencial, dirección de hardware, NVS, respaldos o firmware.

**EN.** Reviewed material provided no publishable technical photos; the two images found in the project tree are private correspondence and are excluded. The new diagram is conceptual, based on source responsibilities, and does not simulate a screenshot. Public excerpts contain no keys, user signatures, credential identifiers, hardware addresses, NVS, backups, or firmware.

Los [hashes públicos](../SHA256SUMS) permiten comprobar estos recursos documentales; no certifican la autenticidad del hardware ni los resultados completos de un experimento. / [Public hashes](../SHA256SUMS) check these documentary resources; they do not certify hardware authenticity or complete experimental outcomes.
