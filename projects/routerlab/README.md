# RouterLaB

**Cambiar el punto de observación / Changing the Point of Observation**

[Volver al portafolio / Back to the portfolio](../../README.md#routerlab) · [Español](#español) · [English](#english)

## Español

### Una limitación, otra perspectiva

¿Y si para observar un dispositivo no fuera necesario modificar su interior?

Durante mis experimentos con Android, me encontré con las limitaciones de depender de determinados privilegios y configuraciones dentro del teléfono. En lugar de insistir en modificar el dispositivo, decidí explorar una alternativa: trabajar sobre la infraestructura de red que lo rodeaba.

Así nació **RouterLaB**, un laboratorio experimental de comunicaciones que reúne un router, una máquina Linux, un Samsung Galaxy J7 Neo y herramientas de observación como Burp Suite.

Mi objetivo era trasladar el punto de observación hacia la red, sin depender de root en Android.

### 31 de octubre de 2026 — La primera ventana

La primera etapa fue una prueba transparente limitada a un destino de laboratorio controlado. El teléfono conservaba su gateway original y tenía desactivado el proxy global de Android. La documentación histórica registra comunicaciones HTTP y HTTPS mediante Wi-Fi, con respuestas observadas en Burp y servicios de origen locales.

ADB servía para operar el teléfono, no para transportar las comunicaciones observadas.

Lo interesante de este resultado no fue simplemente obtener una respuesta HTTP. Fue comprobar que podía cambiar el lugar desde el que observaba las comunicaciones, sin necesitar privilegios root en el teléfono.

La confianza TLS seguía siendo una cuestión independiente: Samsung Internet aceptó el certificado del laboratorio, mientras que Firefox rechazó el emisor. La transparencia de la red no elimina las políticas de confianza de las aplicaciones.

### 20 de noviembre de 2026 — Una infraestructura más adaptable

El proyecto evolucionó hacia una configuración centralizada, con detección automática de la interfaz y parámetros de red de Linux, servicios persistentes y controles sobre el recorrido de las comunicaciones.

Esta segunda etapa utiliza un enfoque híbrido: proxy explícito en Android y cobertura transparente de respaldo para determinados clientes. Una vez preparado el teléfono, el cable USB deja de ser necesario durante la captura. La documentación describe una política de cierre seguro (fail-closed) para evitar que el tráfico del dispositivo de laboratorio salga sin la inspección prevista cuando los servicios requeridos no están disponibles.

No son dos nombres para la misma configuración. Son dos etapas que muestran cómo fui adaptando la infraestructura a distintas necesidades.

### Una arquitectura, distintas responsabilidades

```mermaid
flowchart LR
    A["Android sin root"] --- B["Infraestructura de red propia"]
    B --- C["Linux · capa de observación"]
    C --- D["Burp Suite"]
    D --- E["PrimeHook · entorno de investigación"]
```

*Representación conceptual de responsabilidades, no topología operativa ni traza de una ejecución. La documentación de integración con PrimeHook describe el contexto del proyecto, no una nueva validación de toda la cadena.*

| Aspecto | Primera etapa | Segunda etapa |
|---|---|---|
| Alcance | Destino local controlado | Infraestructura de laboratorio más general |
| Proxy Android | Desactivado | Explícito con respaldo transparente |
| Root en Android | No requerido | No requerido |
| ADB | Operación del teléfono | Preparación inicial |
| Control de red | Redirección limitada | Configuración centralizada y cierre seguro previsto |

### Lo que aprendí

RouterLaB me enseñó que resolver una limitación no siempre significa modificar aquello que intento observar. A veces significa cambiar el lugar desde el cual lo observo.

Esta idea también conecta con PrimeHook: observar desde otra perspectiva puede ofrecer información distinta, pero ninguna perspectiva garantiza por sí sola una explicación completa.

### Alcance y límites

El trabajo se realiza en infraestructura propia y entornos autorizados. No requerir root en Android no significa prescindir de privilegios administrativos en Linux. La prueba inicial no demuestra cobertura de toda la navegación, IPv6, QUIC ni aplicaciones con restricciones de confianza TLS o certificate pinning. La persistencia de aquella etapa estaba configurada, pero no se había comprobado mediante un reinicio.

Esta historia se basa en el README operativo histórico, fechado el 20 de noviembre de 2026, que conserva también la prueba del 31 de octubre. No se han realizado nuevas pruebas para esta publicación. Los registros originales, las configuraciones operativas, las direcciones de red y los identificadores de dispositivos permanecen privados. No se incluyen fotografías cuya procedencia no se haya comprobado.

---

## English

### A limitation, another perspective

What if observing a device did not require modifying its internals?

While experimenting with Android, I encountered limitations associated with relying on particular privileges and settings inside the phone. Rather than continuing to modify the device, I decided to explore another approach: working with the network infrastructure around it.

That is how **RouterLaB** began: an experimental communications laboratory combining a router, a Linux machine, a Samsung Galaxy J7 Neo, and observation tools such as Burp Suite.

My aim was to move the point of observation into the network without depending on root access on Android.

### October 31, 2026 — The first window

The first stage was a limited transparent experiment against a controlled laboratory destination. The phone retained its original gateway, with Android's global proxy disabled. Historical documentation records HTTP and HTTPS communications over Wi-Fi, responses observed in Burp, and local origin services.

ADB was used to operate the phone, not to carry the observed network communications.

The interesting result was not simply obtaining an HTTP response. It was establishing that I could change where communications were observed without requiring root privileges on the phone.

TLS trust remained a separate question: Samsung Internet accepted the laboratory certificate, whereas Firefox rejected its issuer. Network transparency does not eliminate application trust policies.

### November 20, 2026 — A more adaptable infrastructure

The project evolved toward centralized configuration, automatic detection of Linux network parameters, persistent services, and controls over communication paths.

This second stage uses a hybrid approach: an explicit Android proxy combined with transparent fallback coverage for certain clients. Once the phone is prepared, the USB cable is no longer needed during capture. Documentation describes a fail-closed policy intended to prevent the laboratory device's traffic from leaving without the planned inspection when required services are unavailable.

These are two distinct stages, not two names for the same configuration. They show how I adapted the infrastructure to different needs.

### Different responsibilities

The conceptual diagram above describes the roles of Android, the network, Linux, Burp Suite, and the PrimeHook research environment. It is not an operational topology or execution trace.

| Aspect | First stage | Second stage |
|---|---|---|
| Scope | Controlled local destination | More general laboratory infrastructure |
| Android proxy | Disabled | Explicit with transparent fallback |
| Android root | Not required | Not required |
| ADB | Phone operation | Initial preparation |
| Network control | Limited redirection | Centralized configuration and intended fail-closed policy |

### What I learned

RouterLaB taught me that solving a limitation does not always require changing what I want to observe. Sometimes it means changing the place from which I observe it.

This connects with PrimeHook: another perspective may reveal different information, but no single perspective guarantees a complete explanation.

### Scope and limitations

This work concerns owned infrastructure and authorized environments. Not requiring Android root does not remove the need for administrative privileges on Linux. The initial experiment does not establish coverage of all browsing, IPv6, QUIC, or applications with restrictive TLS trust policies or certificate pinning. Persistence in that stage was configured but had not been verified by a reboot.

This account is based on historical operational documentation dated November 20, 2026, including the October 31 experiment. No new tests were performed for this publication. Original records, operational configurations, network addresses, and device identifiers remain private. No photographs of unverified provenance are included.

---

[Anatomía de la incertidumbre / Anatomy of Uncertainty](../../anatomy-of-uncertainty/README.md) · [Galería de PrimeHook / PrimeHook gallery](../../anatomy-of-uncertainty/media/README.md)

**More curiosity than resources. More questions than certainties.**
