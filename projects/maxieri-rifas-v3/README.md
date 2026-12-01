# Maxieri Rifas v3

**Más allá de un boleto / Beyond a Ticket**

*Cada número tiene una historia. / Every number has a story.*

[Volver al portafolio / Back to the portfolio](../../README.md#maxieri-rifas-v3)

## Una necesidad real / A real need

**ES.** Cuando desarrollé Maxieri Rifas para un pequeño emprendimiento personal, me hice una pregunta: después de entregar su dinero, ¿cómo puede alguien comprobar que su participación quedó registrada?

No quería que la única referencia del participante fuera la palabra de quien organizaba la rifa. Quería darle algo que pudiera consultar por sí mismo: un número con un estado visible, un boleto y un historial. De ahí nació la idea de la **transparencia verificable**.

**EN.** When I developed Maxieri Rifas for a small personal venture, I asked myself a question: after handing over their money, how can someone check that their participation was recorded?

I did not want the organizer's word to be the participant's only reference. I wanted to give them something they could inspect for themselves: a number with a visible status, a ticket, and a history. That is where the idea of **verifiable transparency** came from.

> **Etapa / Stage.** Las imágenes muestran la **versión restaurada localmente**, con fechas de archivo del **28 de noviembre de 2026**. El proyecto se utilizó anteriormente a pequeña escala en mi emprendimiento; las capturas documentan su restauración, no las ventas de aquella etapa. / These images show the **locally restored version**, with filenames dated **28 November 2026**. I previously used the project on a small commercial scale in my venture; the screenshots document its restoration, not sales from that period.

## 01. La promesa de la portada / The promise on the home page

[![Portada original de Maxieri Rifas, restauración local / Original Maxieri Rifas home page, local restoration](images/01-purpose.png)](images/01-purpose.png)

**ES.** «Transparencia verificable» aparece junto al acceso para verificar un número. Para mí, la posibilidad de volver y comprobar una participación debía ser parte central del servicio, no una opción escondida.

**EN.** “Verifiable transparency” appears beside the number-verification entry point. For me, the ability to return and check a participation record had to be central to the service, not a hidden option.

## 02. Elegir con información / Choosing with information

[![Disponibilidad de números: 99 disponibles y uno vendido en la restauración / Number availability: 99 available and one sold in the restoration](images/02-availability.png)](images/02-availability.png)

**ES.** El tablero distingue disponibilidad y estado: esta toma conserva **99 disponibles, 0 reservados y 1 vendido**; el número 10 aparece rojo. Quería que elegir un número comenzara con información visible para todos, no con una lista que solo conociera el organizador.

**EN.** The board distinguishes availability and status: this view retains **99 available, 0 reserved, and 1 sold**, with number 10 in red. I wanted choosing a number to begin with information visible to everyone, not a list known only to the organizer.

## 03. Organizar antes de registrar / Organizing before recording

[![Panel administrativo sin rifas ni ingresos en esta toma local / Administrative dashboard with no raffles or revenue in this local view](images/03-administration.png)](images/03-administration.png)

**ES.** El panel reúne rifas, reservas, ventas e ingresos. Aquí está vacío: conserva el punto de partida de la restauración, no un balance del emprendimiento histórico. Separé la administración de la consulta pública porque organizar una rifa y comprobar una participación son necesidades distintas.

**EN.** The dashboard brings raffles, reservations, sales, and revenue together. It is empty here: a starting point in the restoration, not a statement of historical business activity. I separated administration from public lookup because organizing a raffle and checking participation serve different needs.

## 04. Registrar una participación / Recording a participation

[![Formulario administrativo de participación con datos personales ocultos / Administrative participation form with personal details redacted](images/04-participation.png)](images/04-participation.png)

**ES.** El formulario reúne estado, datos del comprador y accesos al boleto y a la vista pública. Nombre, teléfono, ciudad y observaciones están cubiertos. Seleccionar «Vendido» en un formulario no demuestra por sí solo que se haya guardado la operación o recibido un pago.

**EN.** The form brings status, buyer details, and links to the ticket and public view together. Name, phone, city, and notes are covered. Selecting “Sold” in a form alone does not establish that the operation was saved or payment received.

## 05. Llevarse una referencia / Taking away a reference

<p>
  <a href="images/05-ticket.png"><img src="images/05-ticket.png" width="340" alt="Printable ticket from the local restoration; QR code, buyer name, and local URL fully redacted." /></a>
</p>

**ES.** Quería que el participante pudiera llevarse una referencia y regresar a ella. El boleto vincula el número con el estado y los datos del sorteo; su diseño incorpora un QR hacia la consulta pública. Esta toma procede de la vista de impresión local. El QR, el nombre del comprador y la dirección local están ocultos; no se ha sustituido el código por otro inventado.

**EN.** I wanted participants to take a reference with them and return to it. The ticket connects a number with its status and raffle information; its design includes a QR link to the public lookup. This crop comes from the local print view. The QR code, buyer name, and local address are hidden; no invented replacement code was added.

## 06. Volver y comprobar / Returning to check

<p>
  <a href="images/06-public-history.png"><img src="images/06-public-history.png" width="400" alt="Public number-10 lookup and sale-history entry in the local restoration, with QR and buyer name redacted." /></a>
</p>

**ES.** Aquí se completa el recorrido que quería ofrecer: elegir, registrar y volver a consultar. La consulta pública muestra el número 10 como vendido y una entrada «Venta de número» en su historial. El comprador y el QR están cubiertos. La fecha de registro y la del historial son distintas en el original y se conservan: esta selección no resuelve esa diferencia ni transforma un registro administrativo en una certificación independiente.

**EN.** This completes the journey I wanted to offer: choose, record, and return to check. The public lookup shows number 10 as sold and a “Number sale” entry in its history. The buyer and QR are covered. The registration and history timestamps differ in the original and are retained: this selection does not resolve that difference or turn an administrative record into independent certification.

## Decisiones que sostienen el propósito / Decisions behind the purpose

**ES.** La documentación histórica y la lectura del código restaurado permiten explicar estas decisiones sin deducirlas únicamente de una captura. La aplicación no se ejecutó ni se modificó para esta entrega.

**EN.** Historical documentation and a reading of the restored source support these design decisions beyond what a screenshot alone can show. The application was neither run nor modified for this delivery.

| Decisión / Decision | Propósito / Purpose | Respaldo y alcance / Basis and scope |
|---|---|---|
| Estados disponible, reservado y vendido / Available, reserved, and sold states | Hacer visible qué se puede elegir / Make available choices visible | Interfaz y lógica de estados revisadas / Reviewed interface and state logic |
| Gestión transaccional / Transactional updates | Coordinar cambios sobre un número / Coordinate changes to a number | El código utiliza transacciones y bloqueo de fila; no se hizo una nueva prueba de concurrencia / Source uses transactions and row locking; no new concurrency test was performed |
| Boleto y QR / Ticket and QR | Conectar una referencia entregable con la consulta / Connect a takeaway reference to the lookup | La plantilla enlaza el QR con la página pública del número; los códigos de estas copias están ocultos / The template links the QR to the public number page; codes in these copies are hidden |
| Historial público / Public history | Permitir consultar acontecimientos registrados / Allow recorded events to be inspected | La página consulta hasta cinco entradas recientes; no equivale a publicar todo el registro interno / The page retrieves up to five recent entries; it does not publish the full internal log |

**ES.** Ese es el sentido de la transparencia verificable en este proyecto: permitir consultar lo que el sistema registra y dejar una referencia para volver a ello. La calidad de los datos y la responsabilidad de quien los administra siguen siendo parte del problema de confianza.

**EN.** That is what verifiable transparency means in this project: making the system’s records inspectable and providing a reference to return to them. Data quality and the administrator’s responsibility remain part of the trust problem.

## Una pregunta que une mis proyectos / A question that connects my projects

**ES.** Maxieri Rifas y PrimeHook pertenecen a ámbitos distintos, pero encuentro una relación entre sus propósitos. En uno buscaba hacer consultable una participación; en el otro, comprender el comportamiento del software mediante distintas observaciones. En ambos me interesa que una afirmación pueda contrastarse con un registro, sin confundir ese registro con una garantía absoluta de verdad.

**EN.** Maxieri Rifas and PrimeHook belong to different domains, but I see a connection between their purposes. In one, I wanted to make a participation record accessible; in the other, to understand software behavior through different observations. In both, I am interested in comparing a claim with a record without treating that record as an absolute guarantee of truth.

[Anatomía de la incertidumbre / Anatomy of Uncertainty](../../anatomy-of-uncertainty/README.md)

## Sobre esta selección / About this selection

**ES.** Se examinaron las 12 capturas y se encontró un duplicado exacto. Se eligieron seis vistas complementarias. Los originales permanecen intactos y privados; aquí solo hay recortes saneados, sin metadatos heredados. Las barras negras son ocultamientos sólidos de datos, códigos QR y direcciones. No se recrearon interfaces ni se cambiaron estados, cifras o fechas. Las imágenes se abren a resolución completa para ampliar los detalles en móvil. [Hashes de las copias](SHA256SUMS).

**EN.** All 12 captures were reviewed; one was an exact duplicate. Six complementary views were selected. Originals remain intact and private; only sanitized crops without inherited metadata are included here. Black bars are solid redactions of data, QR codes, and addresses. No interfaces were recreated and no states, figures, or dates were changed. Images open at full resolution for closer inspection on mobile. [Copy hashes](SHA256SUMS).

[Volver al portafolio / Back to the portfolio](../../README.md#maxieri-rifas-v3)
