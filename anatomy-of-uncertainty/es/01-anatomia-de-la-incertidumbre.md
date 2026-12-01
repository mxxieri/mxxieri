# 01 — Anatomía de la incertidumbre

**Mxxieri · Anatomy of Uncertainty**  
[English](../en/01-anatomy-of-uncertainty.md) · [Índice](../README.md)

¿Alguna vez te has puesto a pensar si lo que una persona te dice es realmente cierto?

Especialmente cuando antes ocurrieron distintos acontecimientos que te llevaron a construir tus propias respuestas, relacionar detalles e imaginar escenarios. A veces solo esperas una respuesta que confirme o contradiga tus conclusiones. Pero, cuando se trata de personas, conocer completamente la verdad no siempre es posible.

Hay que convivir con esa incertidumbre. A mí siempre me ha resultado algo caótica.

En las aplicaciones y el software ocurre algo parecido. Con una diferencia: esta vez no quería quedarme con la duda.

PrimeHook y HuntAnxiety nacieron de ese deseo de encontrar respuestas: comprender si lo que un componente afirma coincide con lo que hace, quiénes participan en sus decisiones y qué sucede cuando el origen de un comportamiento está en otro lugar, fuera de nuestra vista.

Para comenzar este recorrido, no hace falta contemplar una aplicación entera. Basta con detenernos en una respuesta.

## Una respuesta que todavía no explica lo ocurrido

En un laboratorio local de Booking and Rental Manager, versión 2.8.6, quedó registrada esta combinación:

```text
http: 200
```

Es un campo real de la matriz conservada, no una petición reconstruida para esta narración. Una matriz organiza observaciones de operaciones e identidades; aquí estamos mirando una sola de ellas. Se han omitido la ruta, los parámetros y los identificadores originales. [El cuaderno OBS-01](../observations/OBS-01.md) documenta la selección.

Si habitualmente observas tráfico con Burp Suite, este es un terreno familiar: peticiones que salen, respuestas que regresan, cabeceras, cuerpos y tiempos. Esa perspectiva permite estudiar qué intercambian los participantes de una comunicación. En esta primera escena, el código 200 nos dice algo sobre la respuesta HTTP.

Pero todavía no nos dice si la aplicación aceptó la operación solicitada.

Abramos un poco más la misma observación. El cuerpo de la respuesta contiene este campo:

```json
{"success": false}
```

Esto es una **proyección del JSON original**: se muestra únicamente el campo `success`. El resto del cuerpo se ha omitido. No es la respuesta completa.

La comunicación devolvió HTTP 200 y la aplicación declaró un rechazo. Ambas cosas aparecen en el mismo ensayo. El transporte y el resultado de negocio responden a preguntas distintas.

Ahora miremos lo que la matriz registró acerca de los efectos:

```json
{"state_changed": {}, "db_writes": []}
```

Son valores reales de esa celda. Dentro de la cobertura de ese ensayo, no quedaron registrados cambios de estado ni escrituras de base de datos. Eso respalda la lectura de un rechazo sin efecto observado. No demuestra que absolutamente nada ocurriera en todo el sistema: un instrumento solo puede hablar de aquello que alcanzó a observar.

Ya tenemos tres piezas: una respuesta HTTP, una declaración de la aplicación y un registro de efectos. Ninguna necesita sustituir a las otras.

## Lo que sucedía mientras esperábamos

La misma petición dejó acontecimientos internos. Antes de continuar, **instrumentar** significa aquí disponer de puntos de observación autorizados dentro del software. Esos puntos permiten registrar sucesos que una captura de tráfico no contiene por sí sola.

Los primeros campos seleccionados de la traza muestran:

```text
sequence: 1
event: request_start
data.phase: bootstrap
```

Y después:

```text
sequence: 2
event: capability_check
data.phase: bootstrap
data.asked: edit_others_shop_orders
data.granted: false
data.caller.name: current_user_can
data.caller.origin: plugin
data.caller.plugin: woocommerce
```

Estos campos proceden de dos registros reales. En el cuaderno, ambos comparten el alias editorial `request-A`; los originales comparten un identificador de petición. `sequence` conserva el orden registrado. No estamos midiendo con ello cuánto duró una función.

`bootstrap` identifica la fase de arranque de la aplicación en esos acontecimientos. `capability_check` registra una consulta de permisos: se preguntó por `edit_others_shop_orders`, una capacidad relacionada con editar pedidos de otros usuarios, y el resultado fue `false`. El llamador registrado pertenece a WooCommerce, otro componente presente en ese entorno.

La aplicación que observamos tiene más participantes de los que su nombre sugiere. Durante una petición intervienen componentes que inicializan funciones, consultan permisos y preparan su propia parte del sistema.

Aquí aparece una tentación: unir el permiso denegado con el rechazo de la respuesta y dar por encontrada la causa.

La traza seleccionada no permite hacerlo.

La comprobación aparece durante el arranque. Por sí sola no demuestra que sea la comprobación que decidió el resultado de la operación. Compartir petición establece un contexto registrado; no prueba una relación causal entre todos los acontecimientos de ese contexto.

Esta distinción marca el tono de la serie. Podemos observar más sin tener todavía una explicación completa.

## Aprender a preguntar con lo observado

Un componente puede revelar algo sobre otros mediante sus decisiones, estados y efectos. Llamo a esta forma de orientar mis investigaciones **The Delator Theory — la teoría del delator**.

En esta escena, el registro de una consulta de permisos nos permite reconocer a otro participante. A partir de ahí nace una pregunta: ¿qué papel tuvo en el recorrido de la petición? La respuesta requeriría más evidencia que la mostrada aquí. La pregunta es legítima; la conclusión causal todavía no está respaldada.

**Observar → Cuestionar → Correlacionar → Experimentar → Verificar.**

Correlacionar es relacionar observaciones mediante un criterio explícito. Puede tratarse de una identidad compartida o de una ventana temporal. Ese criterio debe acompañar a la relación: dos sucesos cercanos en el tiempo no se convierten por ello en causa y consecuencia.

PrimeHook creció alrededor de la necesidad de reunir perspectivas como estas. HuntAnxiety añade una preocupación que aparece después: qué conservar de lo aprendido, con qué procedencia y con qué grado de certeza. Recordar que algo ocurrió sirve de poco si se pierde la diferencia entre una observación, una hipótesis y una comprobación respaldada por controles.

Un **control experimental** es una comparación que ayuda a poner a prueba una explicación. También puede revelar que la prueba no estaba midiendo lo que creíamos. En esta serie, los rechazos, los resultados inconclusos y las contradicciones tendrán un lugar junto a las observaciones que parezcan confirmar una idea.

## Conservar también el límite

Los archivos de este ensayo incluyen hashes y una cadena de acontecimientos. Un hash es una huella calculada sobre unos bytes; permite comprobar si esos bytes coinciden con una referencia. La cadena enlaza los registros entre sí.

Durante la preparación editorial se recalcularon los hashes enumerados en el manifiesto de este ensayo y su cadena, con coincidencia en ambos casos. Esa comprobación respalda la conservación de los archivos respecto de esas referencias. No demuestra que el sensor fuera infalible, que lo registrara todo o que nuestra interpretación sea correcta.

El extracto público es un documento derivado. Al quitar campos cambiamos sus bytes; por eso no lo presentamos como si fuera el original sellado.

También hay una frontera entre investigaciones. El reconocimiento público de Patchstack para Booking and Rental Manager corresponde a **CVE-2026-135031**, publicado el **25 de noviembre de 2026**, con versiones afectadas hasta **2.8.5** y corrección indicada en **2.8.6**. La entrada acredita a **mxxieri**. [Fuente pública de Patchstack](https://patchstack.com/database/wordpress/plugin/booking-and-rental-manager-for-woocommerce/vulnerability/wordpress-booking-and-rental-manager-plugin-2-8-5-broken-access-control-vulnerability-2).

El control local de 2.8.6 mostrado aquí es otra observación. No es la prueba de aquel CVE ni una afirmación de una vulnerabilidad nueva. El reconocimiento forma parte de la trayectoria; no reemplaza el trabajo de distinguir qué demuestra cada archivo.

## Una primera ventana

Empezamos con `200`. Después apareció `success: false`. Más adentro encontramos una consulta de permisos y un componente que participaba durante el arranque. La matriz no registró cambios de estado ni escrituras. Al reunirlo, la escena ganó detalle, pero una pregunta siguió abierta: qué decisión concreta produjo aquel rechazo.

En adelante exploraremos cómo se construyen esas conexiones, cómo se ponen a prueba y cómo se corrigen cuando nuestros propios instrumentos conservan una imagen insuficiente.

Por ahora, deja estas piezas sobre la mesa. Observa qué dicen. Observa también hasta dónde llegan.

**More curiosity than resources.**  
**More questions than certainties.**

---

[Cuaderno y límites de OBS-01](../observations/OBS-01.md) · [Diagrama conceptual](../diagrams/perspectivas.md) · [Volver al índice](../README.md)
