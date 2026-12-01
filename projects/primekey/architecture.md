# Arquitectura / Architecture

[PrimeKey](README.md) · [Historia ES](es/mas-alla-de-una-contrasena.md) · [Story EN](en/beyond-a-password.md) · [Evidencia / Evidence](evidence/README.md)

## Un recorrido con fronteras / A path with boundaries

[![Diagrama conceptual de PrimeKey / PrimeKey conceptual diagram](assets/architecture.svg)](assets/architecture.svg)

**ES.** El dibujo describe responsabilidades observadas en el código. Las flechas indican canales de comunicación previstos, no una traza de una autenticación exitosa. Se omiten detalles de implementación privados y el cableado físico.

**EN.** The drawing describes responsibilities observed in source. Arrows represent intended communication paths, not a successful-authentication trace. Private implementation details and physical wiring are omitted.

| Componente / Component | Responsabilidad / Responsibility | Frontera / Boundary |
|---|---|---|
| Aplicación / Application | Iniciar una operación / Initiate an operation | Detectar la llave no completa el registro ni el login / Discovering a key does not complete registration or login |
| Linux UHID | Presentar un HID virtual al kernel / Present a virtual HID to the kernel | El HID lo crea el host; la placa conserva su enlace serie / HID is created by the host; the board retains its serial link |
| Puente del host / Host bridge | Canales, fragmentación, CBOR, espera y cancelación / Channels, framing, CBOR, keepalive, and cancellation | No sustituye al ESP32 para firmar / Does not replace the ESP32 for signing |
| CP2102 | Conectar USB del host con UART / Connect host USB with UART | No se convierte en un controlador USB FIDO nativo / Does not become a native USB FIDO controller |
| ESP32 CTAP | GetInfo, creación de credenciales y aserciones ES256 / GetInfo, credential creation, and ES256 assertions | Subconjunto experimental, no conformidad completa / Experimental subset, not full conformance |
| NVS | Ocho credenciales no descubribles y contadores / Eight non-discoverable credentials and counters | Flash/NVS sin cifrado documentado; sin protección física acreditada / Documented unencrypted flash/NVS; no established physical protection |
| BOOT | Solicitar una pulsación nueva / Request a fresh button gesture | Presencia física no equivale a verificar la identidad del usuario / Physical presence is not user verification |

**ES.** La ruta normal de firma conserva las claves privadas en el dispositivo según el código revisado. Esa propiedad del protocolo no las convierte en físicamente inextraíbles: el almacenamiento del prototipo no tiene la protección acreditada de una llave comercial endurecida. El host sigue mediando el origen y los datos de cliente en el transporte de laboratorio.

**EN.** The reviewed normal signing path keeps private keys on the device. That protocol property does not make them physically non-extractable: prototype storage lacks the established protection of a hardened commercial key. The host still mediates origin and client data in the laboratory transport.

## Un núcleo, dos entornos / One core, two environments

**ES.** El núcleo C++ CTAP es compartido. En el ESP32 usa mbedTLS, NVS y GPIO; el simulador Linux utiliza OpenSSL, almacenamiento en archivo y presencia concedida automáticamente. Compartir el núcleo permite contrastar la lógica, pero no traslada al hardware los resultados de GPIO, persistencia frente a cortes o resistencia física que no se probaron allí.

**EN.** The C++ CTAP core is shared. ESP32 uses mbedTLS, NVS, and GPIO; the Linux simulator uses OpenSSL, file storage, and automatically granted presence. Sharing the core supports testing its logic, but does not transfer unperformed GPIO, power-loss persistence, or physical-security tests onto hardware.

## Capacidades del subconjunto / Subset capabilities

**ES.** El código implementa claves P-256 distintas por credencial, vinculación al sitio mediante el identificador del relying party, atestación packed propia y contador persistido antes de entregar una firma. El parser limita el tamaño y la estructura de los mensajes. El botón requiere una secuencia nueva de soltar, pulsar y soltar; también hay timeout y cancelación. Son propiedades de la implementación; sus niveles de validación están separados en la [matriz de evidencia](evidence/README.md).

**EN.** Source implements a separate P-256 key per credential, relying-party binding, packed self-attestation, and a counter persisted before releasing a signature. The parser bounds message size and structure. Presence requires a fresh release, press, and release gesture; timeout and cancellation are also handled. These are implementation properties; their validation levels are separated in the [evidence matrix](evidence/README.md).

PIN, verificación de usuario, credenciales descubribles, gestión/borrado y autenticación con múltiples resultados no están implementados. / PIN, user verification, discoverable credentials, credential management/deletion, and multiple-assertion retrieval are not implemented.

## Referencias del modelo / Model references

El contexto de [UHID en Linux](https://docs.kernel.org/hid/uhid.html) explica cómo un proceso presenta un dispositivo HID al kernel. [CTAP](https://fidoalliance.org/specs/fido-v2.1-ps-20210615/fido-client-to-authenticator-protocol-v2.1-ps-20210615.html) define la comunicación cliente–autenticador; [WebAuthn](https://www.w3.org/TR/webauthn-2/) define la API de credenciales para aplicaciones web. Estas referencias explican las capas, no certifican esta implementación.

The [Linux UHID documentation](https://docs.kernel.org/hid/uhid.html) describes presenting a HID device from user space. [CTAP](https://fidoalliance.org/specs/fido-v2.1-ps-20210615/fido-client-to-authenticator-protocol-v2.1-ps-20210615.html) describes client–authenticator communication; [WebAuthn](https://www.w3.org/TR/webauthn-2/) defines the web application credential API. These references explain the layers, not certify this implementation.
