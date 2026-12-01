# Más allá de una contraseña

**PrimeKey — Experimental Hardware Authenticator · Mxxieri**

[PrimeKey](../README.md) · [Read in English](../en/beyond-a-password.md) · [Arquitectura](../architecture.md) · [Evidencia](../evidence/README.md)

## Una llave antes de ser una llave

Necesitaba una llave de autenticación. Con los componentes que tenía a mi alcance decidí explorar una alternativa propia. Antes de que una aplicación pudiera reconocer el dispositivo, había otra pregunta: ¿podía una placa demostrar que conservaba una identidad sin entregar el secreto que la sostenía?

Llamo PrimeKey a ese recorrido. Empecé desarrollando un laboratorio de identidad y autenticación sobre ESP32. La reconstrucción conserva sus etapas: una firma válida no equivale todavía a una identidad duradera, y una llave detectada no equivale todavía a una cuenta protegida con ella.

Mi interés no termina en reemplazar una contraseña. Quiero comprender qué afirma cada componente y qué hace falta observar para creerle. El código, los intentos fallidos y las comprobaciones históricas forman parte de la misma historia.

## 1. Conseguir una firma no era suficiente

El primer sketch conservado genera una clave ECDSA P-256 al arrancar. Publica su parte pública, recibe un reto hexadecimal de 32 bytes y devuelve una firma. La clave privada se genera de nuevo en cada inicio: permite estudiar una sesión criptográfica, pero no conservar por sí sola una identidad entre reinicios.

También hubo un problema de lenguaje. Un cliente que enviaba HELLO no estaba hablando el protocolo del sketch que esperaba un reto hexadecimal sin prefijo. Una respuesta inesperada en esa combinación no demostraba que la curva o la firma estuvieran mal. La solución fue distinguir el cliente de la etapa antigua del cliente de identidad persistente y mantener la conexión de la sesión antigua para verificar su firma.

No se asigna una fecha exacta de ejecución a ese primer sketch por el nombre de su carpeta. La revisión permite reconstruir el orden técnico; los registros de validación posteriores están fechados el **28 de noviembre de 2026**.

## 2. Aprender a permanecer

La siguiente versión conserva una identidad en NVS, el almacenamiento persistente del ESP32. El ordenador guarda la clave pública de confianza y envía retos nuevos. El cliente distingue la clave anunciada al arrancar de una respuesta de firma y evita reemplazar silenciosamente una identidad ya registrada.

La validación histórica describe una firma correcta, el rechazo de un reto alterado y autenticación después de un reinicio de la placa. Esa es evidencia documentada del protocolo UART de identidad. No debe convertirse retrospectivamente en una prueba de WebAuthn: en esa etapa, GetInfo CTAP todavía devolvía un error de comando.

La persistencia cambió la pregunta. Ya no bastaba con «¿puedes firmar?», sino «¿eres la identidad que registré antes?».

## 3. De una identidad a credenciales por sitio

El núcleo CTAP amplía el modelo: GetInfo anuncia capacidades, MakeCredential crea una credencial y GetAssertion responde usando una credencial existente. El código separa claves por credencial y las vincula al relying party, es decir, al sitio al que corresponde la operación. El subconjunto utiliza ES256, datos COSE y atestación packed propia.

La arquitectura separa el núcleo de sus instrumentos. En Linux se usa OpenSSL y un archivo de prueba; en el ESP32, mbedTLS, NVS y el botón BOOT. Esa separación permitió verificar lógica compartida sin confundir la presencia automática del simulador con una pulsación física real.

El historial registra **30 pruebas aprobadas** en una etapa inicial y **41** tras incorporar el puente. También describe una ejecución de **16 pruebas del núcleo** con sanitizadores. Son conjuntos y etapas relacionados: no se suman para anunciar 87 pruebas diferentes. En esta revisión no se ejecutó ninguna.

## 4. Los fallos también delimitan la historia

Los intentos de respaldo completo no terminaron correctamente. La documentación conserva un bloque parcial y un fallo de transferencia; no permite llamarlos una copia completa restaurable ni atribuir la causa a la criptografía o a una avería de flash demostrada.

Más tarde, una carga con stub se interrumpió. El registro posterior con el cargador ROM sí termina con la verificación del hash. Esa carga escribió la partición de aplicación; la documentación indica que no escribió NVS. El [extracto seleccionado](../evidence/flash-verification.txt) conserva únicamente las líneas finales, sin direcciones del dispositivo ni identificadores de conexión.

La compilación inicial documentada y la carga posterior muestran tamaños diferentes. Se mantienen como hitos distintos, sin afirmar que eran un único binario idéntico. Un hash de carga comprobado demuestra esa escritura, no el éxito de una autenticación posterior.

## 5. Hacerse visible para Linux

La placa usa un enlace CP2102 USB–UART. En vez de presentar ese enlace serie como si ya fuera USB FIDO nativo, el proyecto añadió un puente en Linux. UHID permite al host crear un dispositivo HID virtual; el puente gestiona canales y fragmentación CTAPHID y transporta los mensajes CTAP hasta el ESP32 por UART. Las operaciones de firma siguen en la placa según el código revisado.

El último estado documentado describe detección por Linux y python-fido2, INIT, PING fragmentado y GetInfo. Aquí importa una distinción: **INIT y PING los resuelve el puente; GetInfo sí consulta el firmware**. Ver esos resultados no demuestra que cada intercambio haya recorrido la misma ruta.

El arranque del puente comprueba GetInfo antes de presentar la llave virtual. Los scripts también incorporan un servicio de usuario y un lanzador. La documentación dice que se instalaron; esta entrega no inspecciona ni cambia su estado activo.

## 6. Detectar, registrar y autenticar

Hoy observo que las aplicaciones ya detectan la llave. Los registros revisados respaldan además la detección mediante Linux/python-fido2. Es un avance concreto: el sistema dejó de ser solamente una conversación serie que requería un cliente especial.

La siguiente afirmación exige otra evidencia. El registro y la autenticación completos aparecen en las pruebas del núcleo con un servidor de biblioteca y un simulador. En el hardware CTAP se documentan GetInfo, espera de presencia y cancelación sin crear una credencial. No se encontró un registro que cierre el ciclo completo navegador → puente → ESP32 → registro → autenticación posterior.

La implementación pide una nueva secuencia de soltar, pulsar y soltar BOOT. El diseño y las pruebas del simulador cubren esa lógica, pero la validación histórica del hardware no acredita todavía todo el recorrido del gesto aceptado. Presencia física, identidad del usuario y éxito del servidor siguen siendo preguntas distintas.

## 7. Lo que PrimeKey es hoy en esta documentación

Es un autenticador experimental con ocho espacios para credenciales no descubribles. No implementa PIN, verificación de usuario, gestión/borrado de credenciales ni todas las operaciones CTAP. Su atestación es propia, sin una cadena de fabricante reconocida. Flash y NVS no tienen cifrado ni secure boot configurados según la documentación; no hay protección física acreditada de las claves.

Por eso el proyecto no se presenta como una llave certificada FIDO2. La [certificación de FIDO Alliance](https://fidoalliance.org/fido-user-authentication-certification-programs/) es un proceso separado de la implementación y las pruebas locales. La detección de un descriptor HID no otorga esa certificación.

Quedan preguntas para una etapa futura: cerrar un flujo completo con el hardware, contrastar persistencia de las nuevas credenciales tras reinicio y evaluar compatibilidad y protección del almacenamiento. Son pendientes documentales y técnicos, no pruebas realizadas ni una autorización para ejecutarlas durante esta entrega.

No terminé con una llave certificada, pero sí con algo que antes no tenía: una comprensión más precisa de las capas que separan una firma criptográfica de una autenticación completa. Construir PrimeKey me permitió transformar una necesidad en un aprendizaje concreto. Como en Maxieri Rifas y PrimeHook, lo importante no es solamente lo que un sistema afirma, sino aquello que puedo comprobar.

La placa aprendió a responder en más capas; mi documentación debe conservar exactamente hasta dónde llegó cada respuesta.

**More curiosity than resources. More questions than certainties.**

[Volver a PrimeKey](../README.md) · [Consultar la matriz de evidencia](../evidence/README.md)
