# Guía de Flujos de trabajo

Con esta guía vas a poder armar secuencias automáticas de correos, etiquetas y puntos que AFRUS ejecuta persona por persona: quién entra, qué pasa en cada paso, cuándo sale y cómo leer los resultados.

*Módulo: Flujos de trabajo · Menú: **Interacciones > Flujos de trabajo** · Audiencia: equipos de comunicaciones, recaudación y relación con donantes*

---

## Qué es un flujo de trabajo

**Un flujo de trabajo (workflow) es una secuencia automática de pasos que AFRUS ejecuta para cada persona, una por una.** Los pasos pueden ser correos, etiquetas, puntos de scoring o el paso a otro flujo.

Cada persona entra cuando cumple un **disparador de entrada** (por ejemplo, recibe una etiqueta o hace una donación), avanza paso a paso según las esperas que definas y sale al terminar o cuando cumple una condición de salida. El reloj de cada persona empieza cuando ella entra, así que dos personas que entran en días distintos reciben los mismos pasos, cada una a su ritmo.

En la pantalla verás tanto "flujo" como "workflow" o "secuencia": las tres palabras se refieren a lo mismo.

## Para qué sirve

- **Dar la bienvenida, agradecer o hacer seguimiento sin trabajo manual.** Después de una etiqueta, una donación, un cumpleaños o una recompensa asignada.
- **Escalonar varios correos en el tiempo.** Defines la espera entre un paso y otro una sola vez, sin programar cada envío.
- **Ordenar y calificar tu base.** Agrega o quita etiquetas y suma o resta puntos de scoring como parte de la secuencia.
- **Encadenar secuencias.** Cuando una termina, pasa a la persona a otro flujo.
- **Entregar incentivos.** Envía los regalos digitales y las tarjetas para otra persona (consulta la [Guía de Incentivos](../incentivos/incentivos-guide.md)).
- **Dejar de escribir a quien ya cumplió el objetivo.** Con una condición de salida marcada como **Meta**, la persona sale y tú mides cuántos lo lograron.

## Antes de empezar

- **Disponible para todas las organizaciones.** Encuéntralo en **Interacciones > Flujos de trabajo**.
- **Dominio de correo verificado.** Es la única condición para crear un flujo. Arriba de la lista verás una tarjeta con el estado de tu dominio: **Dominio verificado**, **No tienes un dominio verificado para Email** o **Error en registros DNS**. Si no está verificado, el botón "Nuevo workflow" aparece desactivado con el aviso *"Verifica el dominio de envío de correo antes de crear un workflow."*

> **Recomendado:** el botón "Configurar DNS" de la tarjeta abre la versión anterior de AFRUS, por eso se ve distinta. Ahí configuras tu dominio; si necesitas ayuda, escríbele a tu CSM.

---

# Paso a paso

## Cómo crear un flujo de trabajo

1. **Abre la sección.** Ve a **Interacciones > Flujos de trabajo**. Verás la tarjeta de tu dominio, los botones "Importar de Afrus Classic" y "Nuevo workflow", las pestañas **Todos** y **Archivado** y la tabla de flujos.
   <!-- captura pendiente: como-crear-un-flujo-de-trabajo-01 — lista de Flujos de trabajo con la tarjeta Dominio verificado, los botones Importar de Afrus Classic y Nuevo workflow, las pestañas Todos y Archivado y la tabla -->

2. **Empieza uno nuevo.** Haz clic en "Nuevo workflow".
   <!-- captura pendiente: como-crear-un-flujo-de-trabajo-02 — diálogo Nuevo flujo de trabajo con los campos Nombre y Descripción -->

3. **Ponle nombre.** En **Nuevo flujo de trabajo**, escribe el **Nombre** (obligatorio) y, si quieres, una **Descripción**. Usa un nombre que tu equipo reconozca, por ejemplo "Bienvenida nuevos donantes".

4. **Crea el flujo.** Haz clic en "Crear".

Al terminar, el flujo queda en **Borrador** y se abre el constructor. Mientras está en Borrador nadie entra, así que puedes armarlo con calma.

### Otras formas de empezar

- **Duplicar un flujo.** En la lista, abre el menú de tres puntos del flujo y elige "Duplicar". Se crea una copia en **Borrador** con sus disparadores, pasos, correos, meta, reinscripción y ventana de envío. Verás *"Flujo duplicado como borrador"*. La inscripción de personas que ya coincidían no se copia: queda apagada.
- **Importar de Afrus Classic.** Haz clic en "Importar de Afrus Classic", elige una secuencia de la versión anterior y haz clic en "Importar". Se crea un flujo nuevo en **Borrador** y AFRUS te muestra *"Revisa antes de abrir el constructor"* con lo que debes completar (por ejemplo, *"Debes elegir el remitente antes de activar"*).

> **Importante:** si la secuencia sigue activa en Afrus Classic, verás *"La secuencia de Afrus Classic sigue activa: pausala en Afrus Classic antes de activar esta copia, o los leads recibirán ambas."* Pausa la de Classic antes de activar la nueva para que nadie reciba los correos dos veces.

> **¿Se puede deshacer?** No se puede eliminar un flujo desde la pantalla, tampoco una copia hecha por error. Si no lo vas a usar, déjalo en **Borrador** o archívalo después de activarlo.

## Cómo definir quién entra en un flujo

1. **Abre la inscripción.** En el constructor, haz clic en el bloque **Inscripción**. A la derecha verás **Disparadores de entrada**.
   <!-- captura pendiente: como-definir-quien-entra-en-un-flujo-01 — constructor con el bloque Inscripción seleccionado y el panel Disparadores de entrada con el campo Tipo abierto -->

2. **Elige el tipo de disparador.** En **Tipo**, elige una de estas opciones y complétala:

   | Tipo | Quién entra | Qué completas |
   |---|---|---|
   | **Etiqueta agregada** | Quien recibe esa etiqueta | La **Etiqueta** (el buscador te muestra tus etiquetas mientras escribes) |
   | **Evento** | Quien genera ese evento, por ejemplo una donación | El **Tipo de evento** y, si quieres, **Campaña (opcional)** y **Formulario (opcional)** |
   | **Cumpleaños** | Cada persona, el día de su fecha de nacimiento | Nada más: verás la **Zona horaria** que se usará |
   | **Recompensa asignada** | Quien recibe una recompensa pagada: al confirmarse la donación o, en obsequios programados, en la fecha elegida | Si quieres, **Campaña (opcional)**, **Incentivo (opcional)** y **Para terceros** |

3. **Agrega el disparador.** Haz clic en "Agregar disparador". El botón se activa cuando eliges la etiqueta o el tipo de evento.

Al terminar verás el disparador en la lista con su descripción completa. Puedes editarlo con el lápiz (salvo **Cumpleaños**) o borrarlo con la papelera. Si agregas varios disparadores, basta con que la persona cumpla uno.

**Para tener en cuenta en cada tipo:**

- **Evento:** si eliges una campaña o un formulario, solo cuentan los eventos de esa campaña o los que llegan por ese widget. Los tipos de evento se muestran con su nombre en inglés: `donation` (donación), `subscription` (suscripción), `recurrent_charge` (cobro recurrente), `failed_donation` (donación fallida), `failed_subscription` (suscripción fallida), `cancelled_subscription` (suscripción cancelada), `donation_pending` (donación pendiente), `lead` (nuevo lead), `registration` (registro) y `abandoned_lead` (lead abandonado).
- **Cumpleaños:** solo entran las personas que tienen su fecha de nacimiento cargada, como máximo una vez al año en cada flujo. Para que vuelvan a entrar el año siguiente, activa **Permitir reinscripción**. La zona horaria se toma de tu perfil al crear el disparador y no se puede cambiar después: si necesitas otra, borra el disparador y créalo de nuevo.
- **Recompensa asignada:** en **Para terceros** eliges **Todas las recompensas**, **Solo obsequios para terceros** o **Solo recompensas del propio donante**. Este disparador exige **Permitir reinscripción** activado (*"Requiere la reinscripción activada: cada recompensa es una nueva inscripción."*). Funciona mejor con un solo paso: si el flujo tiene más, verás un aviso. En los correos de estos flujos tienes además los merge tags de la transacción y de la persona que recibe el regalo.

## Cómo armar los pasos de un flujo

1. **Agrega un paso.** Haz clic en "Agregar paso" (arriba a la derecha del lienzo) o en el **+** que aparece sobre una conexión para insertarlo justo ahí.
   <!-- captura pendiente: como-armar-los-pasos-de-un-flujo-01 — lienzo del constructor con Inscripción, dos pasos unidos por "esperar 2 días", Salida / Meta y el menú de tipos de paso abierto -->

2. **Elige el tipo de paso.**

   | Paso | Qué hace |
   |---|---|
   | **Enviar correo** | Envía un correo a la persona (ver la sección siguiente) |
   | **Agregar etiqueta** / **Eliminar etiqueta** | Pone o quita una **Etiqueta** a la persona |
   | **Agregar puntos** / **Restar puntos** | Suma o resta **Puntos** de scoring (un número entero mayor que cero) |
   | **Iniciar otro flujo** | Pasa a la persona al **Flujo destino** que elijas |

3. **Configura el paso.** Haz clic en el paso y completa sus datos en el panel de la derecha. Un paso al que le falta algo obligatorio muestra *"Incompleto — falta:"* con lo que le falta.

4. **Define la espera.** En **Demora** y **Unidad** (**minutos**, **horas**, **días** o **semanas**) indica cuánto esperar antes de ejecutar el paso. Para el primer paso se cuenta desde que la persona entra; para los demás, desde el paso anterior. La conexión entre pasos lo muestra, por ejemplo "esperar 2 días".

5. **Reordena si lo necesitas.** Arrastra el paso desde su asa. El nuevo orden se guarda al soltarlo.

**Para tener en cuenta:**

- Un paso nuevo empieza con una espera de 0 minutos, es decir, en cuanto sea posible. El 0 solo se permite en minutos: con horas, días o semanas verás *"Usa 1 o más, o cambia la unidad a minutos."*
- El tipo de un paso no se puede cambiar: bórralo y crea otro.
- La papelera del paso lo borra sin pedir confirmación. Si había personas esperando ese paso, pasan al siguiente (o terminan el flujo si no queda ninguno).
- En **Iniciar otro flujo**, si el flujo destino no está activo verás *"Este flujo no está activo. El paso se omitirá hasta que se active."* Activa el flujo destino para que las personas pasen a él.

## Cómo configurar un correo en un flujo

Haz clic en un paso **Enviar correo**. A la derecha se abre **Email del paso**. Cada campo se guarda al salir de él.

1. **Escribe el asunto.** En **Asunto**, escribe lo que verá la persona en su bandeja. Con "Mapa de merge tags" agregas datos de la persona (por ejemplo, su nombre) donde está el cursor.
   <!-- captura pendiente: como-configurar-un-correo-en-un-flujo-01 — panel Email del paso con Asunto, Mapa de merge tags, Nombre del remitente, Email del remitente, Responder a, Adjuntos y los botones Editar correo y Vista previa -->

2. **Elige el remitente.** Completa **Nombre del remitente** y elige el **Email del remitente** en la lista: verás las direcciones autorizadas de tu organización y la de AFRUS.

3. **Agrega una dirección de respuesta (opcional).** En **Responder a**, escribe el correo que recibirá las respuestas.

4. **Adjunta un PDF (opcional).** En **Adjuntos**, haz clic en "Agregar adjunto", elige la **Plantilla** y, si quieres, escribe el **Nombre del archivo (opcional)**. AFRUS genera el PDF para cada persona con los mismos merge tags del correo, por ejemplo un certificado. *"Máximo 5 adjuntos por email."*

5. **Diseña el correo.** Haz clic en "Editar correo". Se abre el editor a pantalla completa, donde puedes partir de:
   - **Diseño actual**: el diseño que ya tiene el paso, si lo hiciste antes en el editor visual.
   - **Galería**: tus [Plantillas AFRUS](./plantillas-afrus-guide.md) de tipo correo.
   - **Correos enviados**: correos que ya enviaste desde AFRUS.
   - **Editor HTML**: pega tu propio HTML.
   - "Empezar en blanco": diseña desde cero.
   <!-- captura pendiente: como-configurar-un-correo-en-un-flujo-05 — editor de correo del paso a pantalla completa con las pestañas Diseño actual, Galería, Correos enviados y Editor HTML y el botón Empezar en blanco -->

6. **Revisa cómo se ve.** Cuando el correo ya tiene contenido, haz clic en "Vista previa".

Al enviarse, AFRUS agrega un enlace para darse de baja si tu correo no tiene uno.

> **¿Se puede deshacer?** No. Si el paso ya tenía un diseño y eliges otro, AFRUS pregunta *"¿Reemplazar el diseño actual?"* y te avisa *"El diseño actual se perderá."* Confirma solo si ya no lo necesitas.

> **Importante:** un correo sin **Nombre del remitente** o sin diseño aparece como "Incompleto", pero no impide activar el flujo. Un correo sin diseño sale vacío, solo con el enlace de baja. Revisa todos los pasos de correo antes de activar.

## Cómo definir la salida y la meta de un flujo

1. **Abre la salida.** Haz clic en el bloque **Salida / Meta**. A la derecha verás **Disparadores de salida** y el aviso *"Los leads dados de baja o suprimidos siempre salen (siempre activo)"*.
   <!-- captura pendiente: como-definir-la-salida-y-la-meta-de-un-flujo-01 — panel Disparadores de salida con un disparador Etiqueta agregada marcado como Meta y el aviso de dados de baja -->

2. **Agrega una condición de salida.** Elige **Etiqueta agregada** o **Evento** (con los mismos campos que en la entrada, incluidos **Campaña (opcional)** y **Formulario (opcional)**) y haz clic en "Agregar disparador".

3. **Marca la meta.** Marca con el círculo el disparador que cuenta como **Meta** (*"Elige qué disparador de salida cuenta como meta"*). Solo puede haber una.

Al terminar, quien cumpla una condición de salida sale del flujo aunque le queden pasos. Si es la marcada como meta, su salida cuenta como **Meta** en el reporte. Por ejemplo: en un flujo para convertir registros en donantes, usa el evento de donación como meta y la persona deja de recibir correos en cuanto dona.

> **Importante:** si borras el disparador marcado como meta, el flujo se queda sin meta y su **Tasa de meta** será 0 %.

## Cómo ajustar la configuración de un flujo

En el constructor, haz clic en "Configuración". Ahí puedes cambiar el **Nombre** y la **Descripción**, y estas opciones:

1. **Decide si una persona puede volver a entrar.** Activa **Permitir reinscripción** si quieres que la misma persona pase por el flujo varias veces (por ejemplo, en cada cumpleaños o en cada recompensa). Viene desactivado.
   <!-- captura pendiente: como-ajustar-la-configuracion-de-un-flujo-01 — panel Configuración con Permitir reinscripción, Inscribir leads que ya coinciden con el disparador de entrada y Ventana de envío -->

2. **Decide si entran quienes ya coinciden hoy.** Con **Inscribir leads que ya coinciden con el disparador de entrada** activado, además de quienes cumplan el disparador desde ahora entran quienes ya lo cumplen. Viene desactivado. Lee "Inscribir a quienes ya coinciden" más abajo antes de usarlo.

3. **Limita los horarios (opcional).** Activa **Ventana de envío** para que los pasos solo se ejecuten entre un **Inicio** y un **Fin**. Al encenderla viene de 09:00 a 18:00, con **Omitir fines de semana** activado y la **Zona horaria** de tu perfil (se muestra, pero no se puede cambiar aquí). Si un paso vence fuera de la ventana, AFRUS lo deja para el siguiente momento permitido; no lo cancela.

4. **Guarda.** Haz clic en "Guardar".

> **Importante:** usa siempre una ventana dentro del mismo día (por ejemplo, de 08:00 a 20:00). Una ventana que cruza la medianoche, como de 22:00 a 06:00, se acepta pero retrasa los pasos varios días. El **Fin** no está incluido: un paso que vence a las 18:00 en punto pasa al día siguiente.

### Inscribir a quienes ya coinciden

- **Solo cuenta a dos grupos:** las personas que hoy tienen la etiqueta de un disparador **Etiqueta agregada**, y las personas con alguna donación (de cualquier fecha) que coincide con un disparador **Evento** de donación, suscripción, cobro recurrente, donación o suscripción fallida, suscripción cancelada o donación pendiente (respetando la campaña y el formulario si los elegiste). Los disparadores de **Cumpleaños**, **Recompensa asignada** y los eventos `lead`, `registration` y `abandoned_lead` no suman a nadie.
- **Se hace una sola vez por flujo.** Si ya se hizo, verás *"Configuración guardada. Ya se ejecutó una inscripción retroactiva para este workflow, así que no se inició una nueva."* Duplicar el flujo no la copia.
- **Tiene un límite de 10.000 personas.** Si las personas que coinciden son más, AFRUS no inscribe a nadie y el flujo no se activa.
- **Respeta las mismas reglas** de "Quién no entra aunque cumpla el disparador".
- Mientras se hace, el constructor muestra el avance. Al terminar, abre el reporte para ver cuántas personas entraron.

## Cómo activar, pausar y archivar un flujo

### Activar

1. **Activa el flujo.** En el constructor, haz clic en "Activar". También lo encuentras en el menú de tres puntos de la lista, para flujos en **Borrador**.

2. **Confirma.** En *"¿Activar esta secuencia?"* decide si activas **Inscribir leads que ya coinciden con el disparador de entrada** y haz clic en "Activar".
   <!-- captura pendiente: como-activar-pausar-y-archivar-un-flujo-02 — diálogo ¿Activar esta secuencia? con el interruptor Inscribir leads que ya coinciden con el disparador de entrada y los botones Cancelar y Activar -->

Al terminar verás *"Secuencia activada"* con los botones "Seguir editando" y "Ver reporte". Desde ese momento entran las personas que cumplan el disparador.

Si falta algo, verás *"No se puede activar"* y *"Corrige esto antes de activar:"* con la lista. AFRUS no activa el flujo si:

- no tiene ningún disparador de entrada o ningún paso;
- un paso de correo no tiene **Asunto** o **Email del remitente**;
- un paso de etiqueta no tiene etiqueta, o un paso de puntos no tiene un número entero mayor que cero;
- un paso **Iniciar otro flujo** no tiene **Flujo destino**;
- usa **Recompensa asignada** y **Permitir reinscripción** está apagado.

> **Importante:** en un flujo activo, cada cambio que hagas se aplica de inmediato a las personas que están dentro.

### Pausar y reanudar

- **Pausar:** haz clic en "Pausar" en el constructor o en el menú de la lista. Mientras está pausado nadie entra y los pasos pendientes no se ejecutan.
- **Reanudar:** haz clic en "Reanudar". La fecha del próximo paso de cada persona se corre lo mismo que duró la pausa, así que los pasos pendientes no salen todos de golpe.

### Archivar

En la lista, abre el menú de tres puntos de un flujo **Activo** o **Pausado** y elige "Archivar". Las personas que estaban dentro salen con el motivo **Archivado**. El flujo pasa a la pestaña **Archivado**, donde puedes ver su reporte, editarlo o duplicarlo.

> **¿Se puede deshacer?** No. "Archivar" no pide confirmación y un flujo archivado no se puede volver a activar. Si lo necesitas otra vez, duplícalo y activa la copia.

## Cómo leer el reporte de un flujo

1. **Abre el reporte.** En la lista, haz clic en la fila del flujo o elige "Ver reporte" en su menú. Un flujo en **Borrador** no tiene reporte: se abre el constructor.
   <!-- captura pendiente: como-leer-el-reporte-de-un-flujo-01 — reporte de un flujo con los indicadores Inscriptos, Activos, Completados y Tasa de meta, Salidas por motivo y Entrega por paso -->

2. **Mira los indicadores.**
   - **Inscriptos:** todas las inscripciones desde que se activó.
   - **Activos:** las personas que están dentro ahora.
   - **Completados:** quienes terminaron todos los pasos.
   - **Tasa de meta:** las salidas por **Meta** divididas entre todos los **Inscriptos** (incluye a quienes siguen dentro). Sin meta marcada, siempre es 0 %.

3. **Revisa por qué salieron.** **Salidas por motivo** muestra cuántas personas salieron por cada motivo (ver la tabla de motivos más abajo).

4. **Revisa cada paso.** En **Entrega por paso** verás, por cada paso, **Enviados**, **Fallidos** y **Omitidos**. Haz clic en un número para ver la lista de personas con **Enviado el** y **Detalle**.
   - **Enviados:** el paso se ejecutó. En un correo significa que AFRUS lo entregó para su envío, no que la persona lo abrió.
   - **Fallidos:** el paso no se pudo ejecutar. La persona sigue al paso siguiente.
   - **Omitidos:** no se ejecutó por una causa esperada, por ejemplo porque el flujo destino de **Iniciar otro flujo** no está activo.

5. **Busca a una persona.** En **Inscripciones** usa "Buscar leads" (nombre, apellido, correo o ID) y los filtros **Estado** y **Motivo de salida**. La columna **Próximo vencimiento** muestra la fecha de su siguiente paso (en blanco si ya terminó o salió).

6. **Mira su historial.** Haz clic en una fila para abrir el **Historial**: cada paso ejecutado con su resultado y fecha y, en los correos enviados, si fue **Abierto**, **Clicado** o *Sin datos de interacción*.

> **Importante:** el reporte se calcula al abrirlo; para ver datos nuevos, recarga la página. Las personas que no pudieron entrar (por ejemplo, porque su correo está suprimido) no aparecen en el reporte.

## Cómo sacar o reactivar a una persona en un flujo

1. **Abre el reporte del flujo** y busca a la persona en **Inscripciones**.
   <!-- captura pendiente: como-sacar-o-reactivar-a-una-persona-en-un-flujo-01 — tabla Inscripciones del reporte con el buscador, los filtros Estado y Motivo de salida y los iconos Quitar del flujo y Reactivar -->

2. **Sácala del flujo.** En una fila **Activo**, haz clic en el icono "Quitar del flujo". Verás *"{nombre} se quitó del flujo."* y la persona queda como **Excluido** con el motivo **Manual**.

3. **Devuélvela si te equivocaste.** En una fila **Excluido** con motivo **Manual**, haz clic en "Reactivar". Verás *"{nombre} se reactivó y continuará el flujo."* La persona sigue desde el paso que tenía pendiente y la espera se calcula desde su último paso ejecutado.

> **¿Se puede deshacer?** Solo la salida **Manual**, con "Reactivar", y no en un flujo **Archivado**. Las salidas por meta, etiqueta, evento, baja o archivado no se pueden deshacer. "Quitar del flujo" no pide confirmación. Si ya no le quedaban pasos, verás que la inscripción se marcó como completada.

## Dónde ver los envíos de un flujo en el perfil de la persona

1. **Abre la persona.** En **Personas**, haz clic en el **ID** de la persona para abrir su perfil.

2. **Entra en la pestaña Eventos.** En **Registro de eventos** verás todo lo que le pasó a esa persona, agrupado por mes.
   <!-- captura pendiente: como-ver-los-envios-de-un-flujo-en-la-persona-02 — pestaña Eventos del perfil de una persona con un correo marcado Secuencia y la línea "<flujo> · Paso 2", y los eventos Secuencia iniciada y Secuencia completada -->

3. **Reconoce los envíos del flujo.**
   - Los correos de un flujo llevan la etiqueta **Secuencia** y la línea "<nombre del flujo> · Paso <número>", para que sepas de qué flujo y de qué paso vienen.
   - **Secuencia iniciada**, **Secuencia completada** y **Secuencia finalizada** muestran cuándo la persona entró, terminó todos los pasos o salió antes, con el nombre del flujo.
   - **Secuencia heredada** son los correos de las secuencias de la versión anterior de AFRUS (Afrus Classic).

Así puedes responder a un donante que pregunta por qué recibió un correo sin salir de su perfil.

---

## Estados de un flujo

| Estado | Quién entra | Pasos pendientes | Qué puedes hacer |
|---|---|---|---|
| **Borrador** | Nadie | — | Editar todo, "Activar", "Duplicar". No tiene reporte. |
| **Activo** | Quien cumpla un disparador de entrada | Se ejecutan | Editar (se aplica de inmediato), "Pausar", "Archivar", inscribir a quienes ya coinciden. |
| **Pausado** | Nadie | No se ejecutan | Editar, "Reanudar", "Archivar". |
| **Archivado** | Nadie | Se cierran: las personas salen con motivo **Archivado** | Ver reporte, "Editar", "Duplicar". No se puede volver a activar. |

La pestaña **Todos** muestra todos los flujos menos los archivados; los archivados solo se ven en **Archivado**.

Cada inscripción puede estar **Activo** (sigue dentro), **Completado** (terminó todos los pasos) o **Excluido** (salió antes, por alguno de los motivos de abajo).

## Motivos de salida

| Motivo | Cuándo |
|---|---|
| **Meta** | Cumplió la condición de salida marcada como meta. |
| **Etiqueta** | Cumplió una condición de salida por etiqueta que no es la meta. |
| **Evento** | Cumplió una condición de salida por evento que no es la meta. |
| **Dado de baja** | Antes de un paso, su correo estaba suprimido (rebote duro, baja o deshabilitado) o la persona fue marcada como spam. |
| **Manual** | Alguien de tu equipo la sacó con "Quitar del flujo". |
| **Archivado** | Se archivó el flujo con la persona dentro. |
| **Entrega fallida (se reintentará)** | Solo en flujos de **Recompensa asignada**: falló el correo de entrega y AFRUS lo reintenta. |

## Quién no entra aunque cumpla el disparador

AFRUS no inscribe a una persona si:

1. Está marcada como spam.
2. Su correo está suprimido: **Hard Bounce**, **Opt Out** o **Deshabilitado**. Un **Soft Bounce** no impide entrar. Esto vale aunque el flujo no tenga correos.
3. Ya estuvo alguna vez en el flujo y **Permitir reinscripción** está apagado. Con la reinscripción encendida, no entra si ya está dentro en ese momento: nunca está dos veces a la vez.
4. Ya tiene la etiqueta de una condición de salida por etiqueta.

Estas personas no aparecen en el reporte.

## Cada cuánto se ejecuta

- **Pasos:** AFRUS revisa los pasos vencidos cada minuto, así que un paso puede salir hasta un minuto después de su hora.
- **Cumpleaños:** se revisa cada hora. La persona entra en la primera revisión después de la medianoche de su cumpleaños, en la zona horaria del disparador. Quienes nacieron el 29 de febrero entran el 28 de febrero en los años no bisiestos.
- **Salidas:** las condiciones de salida por etiqueta se revisan justo antes de cada paso; las de evento, cuando llega el evento.
- **Reporte:** se calcula al abrirlo y no se actualiza solo.

## Limitaciones conocidas

- **La secuencia es lineal.** No hay ramas del tipo "si abrió, envía A; si no, B". Para cortar antes, usa una condición de salida.
- **Las salidas solo pueden ser por Etiqueta agregada o Evento.** No hay salida por etiqueta eliminada ni por segmento.
- **No se puede inscribir a personas a mano.** Para que entren, usa un disparador (por ejemplo, agrégales una etiqueta) o la opción de inscribir a quienes ya coinciden.
- **No se puede eliminar un flujo.** Archívalo para que deje de funcionar.
- **Un correo incompleto no frena la activación.** Revisa remitente y diseño de cada correo antes de activar.
- **Durante una pausa, las salidas por evento no actúan.** Si alguien dona mientras el flujo está pausado, al reanudar sigue dentro. Si es importante, sácalo con "Quitar del flujo".
- **Algunos textos aparecen en inglés o con códigos técnicos:** los tipos de evento y el **Detalle** de los pasos fallidos u omitidos (por ejemplo `target_inactive`, flujo destino no activo).
- **Avisos de la inscripción de quienes ya coinciden:** el aviso *"no se inscribió a nadie"* habla solo de etiquetas, aunque el flujo use donaciones. Si superas las 10.000 personas, el error aparece en inglés y sugiere inscribir por partes, algo que la pantalla no ofrece: en ese caso, usa filtros más precisos (campaña o formulario) o una etiqueta. Los avisos te invitan a ver en el reporte por qué se omitió a alguien, pero el reporte no muestra a esas personas.
- **Quitar del flujo, borrar un paso y Archivar no piden confirmación.** Revisa antes de hacer clic.
- **El título de la página aparece como "workflows",** en minúscula.

## Preguntas frecuentes

**¿Por qué no puedo crear un flujo?**
Porque tu dominio de correo no está verificado. Mira la tarjeta de dominio arriba de la lista y configúralo con "Configurar DNS", o pide ayuda a tu CSM.

**¿Puedo borrar un flujo?**
No. Archívalo para que deje de inscribir personas y cerrar sus pasos pendientes. Un flujo en **Borrador** no hace nada mientras no lo actives.

**¿Una persona puede estar dos veces en el mismo flujo?**
No a la vez. Con **Permitir reinscripción** activado puede volver a entrar cuando termine o salga; con la opción apagada, solo entra una vez en la vida del flujo.

**¿Qué pasa si edito un flujo activo?**
El cambio se aplica de inmediato a todas las personas que están dentro. Si es un cambio grande, pausa el flujo, edítalo y reanúdalo.

**¿Cómo uso un flujo para entregar incentivos?**
Con el disparador **Recompensa asignada**, **Permitir reinscripción** activado y un solo paso de correo. Te lo explicamos en la [Guía de Incentivos](../incentivos/incentivos-guide.md).

**¿"Enviados" quiere decir que la persona leyó el correo?**
No. Quiere decir que AFRUS entregó el correo para su envío. Para saber si lo abrió o hizo clic, mira el **Historial** de la persona en el reporte.

**¿Puedo traer mis secuencias de Afrus Classic?**
Sí, con "Importar de Afrus Classic". La copia queda en **Borrador**: revisa los avisos, elige el remitente y pausa la secuencia en Classic antes de activarla.

---

> **[Volver al índice de la sección](./README.md)** · **[Volver al índice general](../README.md)**

*Última actualización: 2026-12-21*
