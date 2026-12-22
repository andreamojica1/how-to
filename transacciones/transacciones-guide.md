# Guía de Transacciones

Después de leer esta guía sabrás qué es el módulo Transacciones, para qué sirve y cómo agradecer con IA, reembolsar, confirmar pagos pendientes, marcar fraude, descargar, filtrar, revisar por qué falló un pago y reenviar una transacción a Salesforce.

*Módulo: Transacciones · Menú: **Transacciones** · Audiencia: equipos de recaudación, atención al donante y finanzas*

---

## Qué es Transacciones

**Transacciones es la lista de todos los pagos de tu organización.** Aquí ves las donaciones únicas y cada cobro de las donaciones recurrentes, con su estado, monto, pasarela, método de pago, campaña y widget de origen.

Las suscripciones en sí (el compromiso de donar cada mes) no están aquí: se ven en **Suscripciones**. Lo que aparece en Transacciones es cada pago que esa suscripción genera.

## Para qué sirve

- **Encontrar cualquier pago.** Busca por nombre, documento, correo, teléfono o ID y abre su detalle, incluida la respuesta de la pasarela cuando un pago falla.
- **Reembolsar donaciones.** Devuelve donaciones exitosas en las pasarelas que lo permiten.
- **Limpiar el fraude.** Marca pagos fraudulentos para sacarlos de la lista y de tu base.
- **Exportar a Excel.** Descarga un grupo de transacciones: las que elijas o todas las que coinciden con tus filtros.
- **Agradecer con IA.** Envía al donante un correo de agradecimiento redactado con IA.
- **Mantener Salesforce al día.** Revisa en la columna **Salesforce** qué transacciones llegaron y cuáles fallaron, y reenvía las que no llegaron, si tu organización tiene esa integración.

## Antes de empezar

- **La lista muestra por defecto el mes en curso** (**MTD**). Cambia el periodo en la barra de fechas si buscas pagos más antiguos.
- **La lista se actualiza al abrir la pantalla o cambiar un filtro.** No se refresca sola mientras está abierta.
- **La tabla tiene dos barras de desplazamiento horizontal**, una arriba y otra abajo, que se mueven juntas. Usa la de arriba para llegar a las columnas de la derecha sin bajar hasta el final de la página.

---

# Paso a paso

## Cómo crear un agradecimiento con IA desde Transacciones

**Necesitas:**
- que la transacción esté en estado **Exitoso**;
- tener activo el **Business profile** (si no lo tienes, la opción no aparece);
- al menos un usuario con firma configurada en **AI > Firmas de usuarios**. Solo esos usuarios aparecen como remitentes.

1. **Abre el agradecimiento.** En **Transacciones**, abre el menú de tres puntos al inicio de la fila y elige **Agradecimiento personalizado IA**. También puedes usar el botón con el icono de destellos que aparece junto al estado **Exitoso**.
   ![Menú de tres puntos de una transacción con la opción Agradecimiento personalizado IA](img/como-crear-un-agradecimiento-con-ia-desde-transacciones-01.webp)
2. **Elige el remitente.** En el paso **Seleccionar el remitente con el que enviarás el agradecimiento**, elige un usuario y pulsa "Continuar". El correo sale desde la dirección de su firma.
3. **Espera el borrador.** Verás *AI preparando tu mensaje* mientras la IA redacta el correo.
4. **Revisa y edita.** Ajusta **Asunto** (máximo 128 caracteres) y **Cuerpo del correo** (máximo 1600). Con "Regenerar" pides otra versión de cada campo; con "Volver" regresas al paso anterior.
5. **Envía.** Pulsa "Enviar mensaje" (se activa cuando el asunto y el cuerpo tienen texto).

Al terminar verás *Mensaje enviado* / *"El agradecimiento se ha enviado correctamente"*. El correo llega al email de la persona de esa transacción. Si algo falla, verás *"Error al enviar el agradecimiento"*.

> **Importante:** no uses los botones **Merge tags** en este correo. Por ahora las variables se envían como texto literal, sin reemplazarse por los datos del donante. Escribe el nombre y los datos directamente en el texto.

> **¿Se puede deshacer?** No. Una vez enviado, el correo ya está en la bandeja del donante: revísalo bien antes de pulsar "Enviar mensaje".

## Cómo reembolsar una donación

**Necesitas:**
- que la transacción esté en estado **Exitoso**;
- que su pasarela permita reembolsos desde AFRUS (si no, la opción **Reembolsar** no aparece);
- que tu usuario tenga permiso para hacer operaciones bancarias con transacciones. Si no lo tiene, el reembolso falla: pide a un administrador de tu organización que lo haga.

1. **Abre el menú de la fila.** En **Transacciones**, busca la donación, abre el menú de tres puntos al inicio de la fila y elige **Reembolsar**. La misma opción está en el detalle de la transacción (botón "Reembolsar"), en el menú de la pestaña **Transacciones** del perfil de la persona y en el **Historico** de una suscripción.
   ![Menú de tres puntos de una transacción exitosa con la opción Reembolsar](img/como-reembolsar-una-donacion-01.webp)
2. **Confirma.** En el diálogo **Reembolsar Cargo** (*"Estas seguro que deseas reembolsar este cargo?"*), pulsa "Confirmar". Si te arrepientes, pulsa "Cerrar". Desde el detalle de una donación única el diálogo se llama **Reembolsar transacción**.

Al terminar verás *"Reembolsado con éxito."* y la transacción pasará a **Reembolsado**. Si la donación tenía un certificado de donación vigente, se anula.

**Reembolsos de Pix.** Un Pix cobrado con **Pagar.me v5** también se puede reembolsar desde AFRUS. En ese caso la pasarela necesita un tiempo para devolver el dinero, y verás *"Reembolso solicitado. La pasarela lo está procesando; la transacción se marcará como reembolsada cuando lo confirme."* La transacción pasa a **Reembolsado** cuando la pasarela lo confirma.

> **Importante:** reembolsa los Pix desde el **detalle de la transacción** (clic en el **ID**). Si lo haces desde el menú de la lista, por ahora el aviso dice *"Reembolsado con éxito."* aunque la pasarela todavía esté procesando la devolución. El reembolso se procesa igual; solo cambia el mensaje.
<!-- captura pendiente: como-reembolsar-una-donacion-02 — aviso "Reembolso solicitado…" en el detalle de una transacción Pix de Pagar.me v5 -->

**Si el reembolso no se hace**, el aviso te dice por qué:

| Mensaje | Qué hacer |
|---|---|
| *"Este método de pago no se puede reembolsar desde Afrus con esta pasarela."* | Haz el reembolso directamente en la pasarela. |
| *"Esta pasarela todavía no permite reembolsos desde Afrus."* | Haz el reembolso directamente en la pasarela. |
| *"Esta transacción ya fue reembolsada."* / *"No queda importe por reembolsar: esta transacción ya tiene un reembolso en proceso o completado."* | No hace falta hacer nada: el reembolso ya existe o está en proceso. |
| *"Ya hay un reembolso en curso para esta transacción. Inténtalo de nuevo en unos minutos."* | Espera unos minutos y revisa el estado antes de volver a intentarlo. |
| *"No pudimos confirmar el reembolso. Revisa el estado de la transacción en unos minutos antes de intentarlo de nuevo."* | Espera unos minutos y revisa si la transacción ya está en **Reembolsado**. |
| *"La pasarela rechazó el reembolso. Revisa el motivo en la pasarela (por ejemplo, saldo insuficiente) e inténtalo de nuevo."* | Revisa tu cuenta en la pasarela, resuelve el motivo y vuelve a intentarlo. |
| *"No tienes permiso para reembolsar transacciones."* | Pide a un administrador de tu organización que haga el reembolso. |
| *"AvalPay solo permite reembolsos dentro de las 24 horas posteriores al cobro."* | Ya pasó el plazo de AvalPay: gestiona la devolución directamente con AvalPay. |
| *"AvalPay solo permite reembolsar desde Afrus los cobros con tarjeta."* / *"Los pagos PSE no se pueden reembolsar desde Afrus…"* | Gestiona la devolución con el banco o con AvalPay. |

> **Importante:** siempre se reembolsa el monto completo. Desde esta pantalla no se pueden hacer reembolsos parciales.

> **¿Se puede deshacer?** No. El dinero se devuelve en la pasarela y no hay opción para revertir el reembolso.

> **Ten en cuenta:**
> - **Cuánto tarda el dinero en llegar al donante:** depende del banco. Algunos hacen la devolución en 3 días y otros pueden tardar hasta 30 días hábiles.
> - **Plazo para reembolsar:** desde AFRUS puedes hacer reembolsos hasta 24 horas después del cobro. Si ya pasó ese tiempo, escribe a tu proveedor de la pasarela de pagos. Si usas la pasarela de pagos de AFRUS, escribe a soportepagos@afrus.ai y el equipo de AFRUS hará la devolución.
>
> **Pendiente de confirmar:** si el plazo de 24 horas aplica a todas las pasarelas. La consola solo muestra ese límite para AvalPay.
> - **Si falla:** espera unos minutos y revisa el estado de la transacción antes de volver a intentarlo. Volver a intentarlo sobre el mismo cobro nunca lo reembolsa dos veces.
> - **Suscripciones:** reembolsar un **Cargo** no cancela la suscripción. Si quieres detener los cobros futuros, cancela la suscripción directamente en **Suscripciones**.

## Cómo confirmar o rechazar una transacción pendiente de confirmación

Algunas transacciones quedan en **Pendiente de confirmación**: tu equipo decide si se cobran o no.

1. **Busca la transacción.** En **Transacciones**, busca las que tienen el estado **Pendiente de confirmación**. Puedes usar el filtro **Estados**.
2. **Elige la acción.** Abre el menú de tres puntos al inicio de la fila y elige **Confirmar transacción** o **Rechazar transacción**. Las mismas opciones están en el detalle de la transacción.
![Menú de tres puntos de una transacción Pendiente de confirmación con Confirmar transacción y Rechazar transacción](img/como-confirmar-o-rechazar-una-transaccion-pendiente-01.webp)
3. **Confirma.** El diálogo muestra el ID de la transacción (*"Estás a punto de confirmar la transacción con ID…"*). Revisa que sea la correcta y acepta.

Al terminar verás *"Transacción confirmada con éxito."* o *"Transacción rechazada con éxito."*.

**Si no se puede confirmar**, el aviso te dice por qué:

| Mensaje | Qué hacer |
|---|---|
| *"Esta transacción no tiene una tarjeta guardada y no se puede cobrar. Recházala."* | Recházala con **Rechazar transacción**. |
| *"Esta transacción no tiene datos de pago y no se puede cobrar. Recházala."* | Recházala con **Rechazar transacción**. |
| *"La pasarela rechazó el cobro y la transacción quedó como fallida."* | La transacción ya no está pendiente: revisa el motivo en el detalle (ver "Cómo saber la razón del fallo de una transacción"). |
| *"Esta transacción ya no está pendiente de confirmación."* | Otra persona de tu equipo ya la confirmó o la rechazó. Actualiza la página para ver su estado. |
| *"No se encontró la transacción."* | Actualiza la página y vuelve a buscarla. |

Si estás en el detalle y el estado cambió, la página se recarga sola a los pocos segundos para mostrar el estado nuevo.
<!-- captura pendiente: como-confirmar-o-rechazar-una-transaccion-pendiente-02 — aviso con el motivo por el que no se pudo confirmar una transacción -->

> **¿Se puede deshacer?** Confirmar hace el cobro al donante. Si te equivocas, puedes reembolsarlo después (ver "Cómo reembolsar una donación").

## Cómo reenviar la clave Pix de una donación pendiente

> **Solo para organizaciones en Brasil:** Pix es un medio de pago de Brasil, así que esta opción aplica solo a organizaciones que operan en ese país.

Úsalo cuando un donante con un Pix pendiente perdió el código QR o la clave y todavía quiere pagar.

1. **Busca la donación.** En **Transacciones**, filtra por **Metodo de pago** Pix y **Estados** pendiente, y pon el rango de fechas en **ALL** para ver también las donaciones más antiguas.

2. **Abre la transacción.** Haz clic en el **ID**. En el detalle verás el panel de la clave Pix.
   ![Detalle de una transacción Pix pendiente con el panel Clave Pix y los botones Copiar clave y Enviar al donante (datos del donante difuminados)](img/como-reenviar-una-clave-pix-01.webp)

3. **Revisa el estado de la clave.** El panel puede mostrar:
   - **La clave copia y pega con su fecha de validez** (*"Válido hasta…"*): puedes copiarla con "Copiar clave" o enviarla con "Enviar al donante". La fecha se muestra siempre en hora de São Paulo, con la zona indicada (por ejemplo, GMT-3), no en la hora de tu computadora.
   - **Vencida:** ya no se puede pagar; copiar y enviar quedan desactivados. Crea un Pix nuevo para el donante con "Nueva transacción" en su perfil (ver "Cómo crear un Pix o un boleto puntual" en la guía de Personas) o envíale tu página de donación.
   - **Sin clave guardada:** no hay nada que reenviar. Crea un Pix nuevo desde el perfil de la persona (ver la guía de Personas) o envíale el enlace de tu página de donación.

4. **Envía la clave al donante.** Pulsa "Enviar al donante". Se abre la ventana **Enviar un mensaje al donante** con el asunto y la clave ya escritos: puedes enviarla por correo o, si tu organización tiene WhatsApp conectado y una plantilla aprobada, por WhatsApp.
   ![Ventana Enviar un mensaje al donante con el asunto y la clave Pix ya escrita en el mensaje (datos difuminados)](img/como-reenviar-una-clave-pix-02.webp)

Al terminar, el envío queda registrado en la pestaña **Eventos** de la persona. Cuando el donante paga, la pasarela lo confirma y la donación queda pagada sola.

> **Ten en cuenta:**
> - La clave nunca se vuelve a generar: se reenvía la que está guardada.
> - Por WhatsApp solo se puede enviar un Pix que sigue pendiente y no ha vencido. Si se pagó, se canceló o venció, la ventana te avisa y puedes enviarlo por correo.
> - Si el donante es mensual, es mejor generar un boleto para el mes desde la suscripción (ver la guía de Suscripciones), para que el mes no cuente dos veces.

## Cómo marcar como fraude una transacción

> **Importante:** al marcar una transacción como fraude, **las personas (donantes) asociadas se eliminan de tu base**, aunque tengan otras donaciones legítimas. Revisa bien antes de confirmar.

1. **Selecciona las transacciones.** En la tabla de **Transacciones**, marca la casilla de una o varias filas de la página.
   ![Dos transacciones seleccionadas y el menú Acciones transacciones abierto con Marcar como Fraude](img/como-marcar-como-fraude-una-transaccion-01.webp)
2. **Elige la acción.** Pulsa "Acciones transacciones" y elige **Marcar como Fraude** (la opción está desactivada si no hay nada seleccionado).
3. **Confirma.** En el diálogo **Marcar como fraude**, lee el aviso (*"…Esta acción no se puede deshacer."*) y pulsa "Confirmar".

Al terminar verás *Transacciones marcadas como fraude*. Cada transacción pasa al estado **Fraude**, desaparece de **Transacciones** y aparece en **Follow up > Radar - monitor de fraude**, donde ves su **Estado anterior** y la fecha en **Marcada como fraude el**.

> **Importante:** marcar como fraude solo cambia el estado en AFRUS. No reembolsa el pago ni cancela ninguna suscripción en la pasarela.

> **Importante:** solo se marcan las filas seleccionadas en la página actual. Aunque uses "Seleccionar las N transacciones de la base.", esta acción no se aplica a toda la base. Si son muchas, márcalas página por página.

> **¿Se puede deshacer?** No. El propio diálogo lo advierte y en el Radar no hay opción para revertirlo.

## Cómo descargar un grupo de transacciones

1. **Filtra lo que necesitas.** Ajusta las fechas, la búsqueda y los filtros (ver "Cómo filtrar un grupo de transacciones").
2. **Selecciona las transacciones.** Marca las casillas de las filas que quieres. Para exportar todo lo filtrado, marca la casilla del encabezado y pulsa "Seleccionar las N transacciones de la base."
   ![Casilla del encabezado marcada y enlace para seleccionar todas las transacciones de la base](img/como-descargar-un-grupo-de-transacciones-02.webp)
3. **Exporta.** Pulsa "Acciones transacciones" y elige **Exportar** (está desactivada si no hay nada seleccionado).
4. **Confirma el archivo.** En el diálogo **Descargas**, elige **Tipo de archivo** y pulsa "Confirmar". Verás *Exportar archivo* (*"El proceso de exportacion ha comenzado, ten en cuenta que puede demorar unos minutos en completarse."*).
5. **Descarga el archivo.** Entra a **Data > Descargas** y descárgalo cuando esté listo.

Al terminar tendrás un archivo de Excel. Si seleccionaste filas sueltas, trae exactamente esas, sin importar el rango de fechas; si elegiste toda la base, trae todo lo que coincide con fechas, búsqueda y filtros.

> **Importante:** el archivo siempre se genera en Excel (.xlsx), aunque elijas CSV. Además, el filtro **CYC** no se aplica a la exportación con "toda la base": si lo necesitas, filtra con **CYC** en pantalla y marca las filas una por una, porque así se exportan exactamente las que eliges.

> **Importante:** con el filtro **Salesforce** activo no puedes exportar toda la base: si seleccionas "Seleccionar las N transacciones de la base.", **Exportar** queda desactivada y verás *"Exportar toda la base no aplica el filtro de Salesforce. Selecciona las transacciones en la página para exportarlas."* Marca las filas de la página que quieres y exporta esas.

> **Importante:** los archivos se pueden descargar hasta 7 días después de generados.

## Cómo filtrar un grupo de transacciones

1. **Elige el periodo.** En la barra de fechas, pulsa **1W**, **4W**, **1Y**, **MTD**, **QTD**, **YTD**, **ALL** o **PERSONALIZADO**. Por defecto es **MTD** (desde el inicio del mes hasta hoy). El periodo se aplica sobre la **Fecha inicial** de la transacción, en tu zona horaria.
   ![Barra de fechas con los periodos y fila de filtros de Transacciones](img/como-filtrar-un-grupo-de-transacciones-01.webp)
2. **Busca (opcional).** Usa **Buscar por** con **Nombre**, **Documento de identidad**, **Correo electrónico**, **Teléfono** o **ID de transaccion**.
3. **Aplica filtros.** En la fila con el icono de embudo elige:
   - **Tipo** (**Unicas** / **Cargos**)
   - **Tipo de origen** (Estándar, Incentivo, Peer to peer, Producto)
   - **Estados**, **Pasarela de pago**, **Metodo de pago**
   - **Valor** (Mayor que / Igual que / Menor que), que compara el monto convertido a la moneda de tu organización
   - **Campaña**, **Widgets**
   - **CYC** (Con CYC / Sin CYC), para ver donaciones en las que el donante cubrió el costo
   - **Captador**, para ver las donaciones de un captador F2F o las que no tienen captador (**Sin captador**). Este filtro solo aparece si tu organización tiene captadores en su lista. Los captadores inactivos aparecen con "(Inactivo)".
   - **Salesforce** (**Éxito** / **Error**), para ver las transacciones que llegaron a Salesforce o las que fallaron al enviarse. Este filtro y la columna **Salesforce** solo aparecen si tu organización envía sus donaciones a Salesforce (ver "Qué significa la columna Salesforce").
   - **Verificación** (**Sin riesgo**, **Por revisar**, **Con riesgo**, **No verificado**), si tu organización tiene Compliance. La lista también muestra la columna **Verificación** (ver [Dónde ves el resultado en Transacciones](../follow-up/compliance-guide.md#dónde-ves-el-resultado-en-transacciones)).
4. **Limpia cuando quieras.** "Reset" quita todos los filtros. Para quitar uno solo, ábrelo y pulsa "Restablecer".

Al terminar, la tabla y los totales se recalculan, y algunos filtros activos se muestran como una etiqueta (por ejemplo, *Captador: …*). Los filtros quedan en la dirección de la página, así que puedes copiar el enlace y compartir la misma vista con tu equipo: al abrirlo, la lista se muestra ya filtrada, también con el filtro **Salesforce**.
![Lista de Transacciones con la columna Salesforce junto a Estado y el filtro Salesforce abierto con las opciones Éxito y Error](img/como-filtrar-un-grupo-de-transacciones-02.webp)

### Qué significa la columna Salesforce

Si tu organización envía sus donaciones a Salesforce, la lista muestra la columna **Salesforce** junto a **Estado**. Indica qué pasó la última vez que AFRUS envió esa transacción a Salesforce:

| En la columna | Qué significa |
|---|---|
| **Éxito** (en verde) | La transacción llegó a Salesforce |
| **Error** (en rojo) | El último envío a Salesforce falló. Puedes reenviarla (ver "Cómo reenviar una transacción a Salesforce") |
| **-** | La transacción aún no se ha enviado a Salesforce |

> **Importante:** la columna y el filtro **Salesforce** solo aparecen si tu organización tiene la integración con Salesforce para donaciones. Si no los ves, pide ayuda a tu CSM.

> **Importante:** si marcas a la vez **Unicas** y **Cargos** en **Tipo**, solo se muestran las únicas. Para ver ambas, deja **Tipo** sin seleccionar.

## Cómo saber la razón del fallo de una transacción

La lista no tiene una columna de motivo: la razón se ve en el detalle de la transacción.

1. **Abre el detalle.** En la fila de una transacción **Fallido** o **Rechazada**, abre el menú de tres puntos y elige **Detalles**, o haz clic en el **ID**. Se abre en una pestaña nueva.
   ![Detalle de una transacción fallida con la tarjeta Resultado de suscripción y el análisis con IA](img/como-saber-la-razon-del-fallo-de-una-transaccion-01.webp)
2. **Lee la explicación con IA.** En la tarjeta **Resultado de suscripción** (**Analisis de la respuesta con IA**) verás una explicación en lenguaje claro de lo que respondió la pasarela. Requiere tener activo el **Business profile**; si no lo está, verás *Activación necesaria para ver la respuesta con IA* y el botón "Ir a business profile".
3. **Consulta la respuesta original.** En **Respuesta** > **Respuesta Gateway** está la respuesta de la pasarela, con el código o mensaje de rechazo que envió.

El análisis se genera la primera vez que abres el detalle y después se muestra con la etiqueta **Cacheado**. Si el pago no tiene respuesta de la pasarela, no hay análisis.

## Cómo reenviar una transacción a Salesforce

Úsalo cuando una donación no llegó a Salesforce, por ejemplo porque la integración tuvo un problema de credenciales que ya resolviste. Para encontrar las que fallaron, filtra la lista con **Salesforce** > **Error**: la columna **Salesforce** muestra **Error** en cada una (ver "Qué significa la columna Salesforce").

> **Importante:** el botón "Reenviar a Salesforce" solo aparece si tu organización tiene la integración con Salesforce configurada para donaciones y tu usuario tiene permiso para hacer operaciones bancarias con transacciones. Si no lo ves, pide ayuda a un administrador de tu organización o a tu CSM.

1. **Abre el detalle.** En **Transacciones**, haz clic en el **ID** de la transacción o elige **Detalles** en el menú de tres puntos.
2. **Pulsa "Reenviar a Salesforce".** Está en la fila de botones de acciones del detalle, junto a "Reembolsar".
![Detalle de una transacción con el botón Reenviar a Salesforce en la fila de acciones](img/como-reenviar-una-transaccion-a-salesforce-01.webp)
3. **Lee el aviso y confirma.** En **¿Reenviar a Salesforce?** verás *"La transacción se enviará de nuevo a Salesforce. Si ya había llegado, se creará un segundo registro. ¿Deseas continuar?"*. Pulsa "Confirmar", o "Cancelar" si no estás seguro.
![Diálogo de confirmación ¿Reenviar a Salesforce? con los botones Cancelar y Confirmar](img/como-reenviar-una-transaccion-a-salesforce-02.webp)
4. **Revisa el resultado.** Si todo salió bien verás **Enviada a Salesforce** (*"Salesforce aceptó la transacción."*) y el número del registro creado (*"Registro en Salesforce: …"*). Si no, verás **No se pudo reenviar a Salesforce** con el motivo y, cuando Salesforce responde, su código de error y los campos que fallaron (*"Campos: …"*).
<!-- captura pendiente: como-reenviar-una-transaccion-a-salesforce-03 — resultado No se pudo reenviar a Salesforce con el código de error y los campos -->

> **¿Se puede deshacer?** No. Si la transacción ya estaba en Salesforce, el reenvío crea un segundo registro y tendrás que borrarlo en Salesforce. Antes de reenviar, búscala en Salesforce.

**Motivos más frecuentes si no se reenvía:**

| Mensaje | Qué hacer |
|---|---|
| *"Salesforce tardó demasiado en responder. Revisa en Salesforce si el registro se creó antes de reenviar."* | Busca la transacción en Salesforce. Reenvíala solo si no está. |
| *"A la integración con Salesforce le falta el usuario, la contraseña o el token de seguridad."* / *"Salesforce rechazó las credenciales de la integración…"* / *"No se puede leer la contraseña guardada de Salesforce…"* | Actualiza las credenciales de la integración con Salesforce y vuelve a intentarlo. |
| *"Salesforce no aceptó la transacción."* | Revisa el código de error y los campos que muestra el resultado: suelen indicar un dato que falta o que Salesforce no acepta. |
| *"El servicio que envía a Salesforce no está disponible. Inténtalo de nuevo en unos minutos."* | Espera unos minutos y vuelve a intentarlo. |
| *"Tu rol no permite reenviar transacciones."* | Pide a un administrador de tu organización que lo haga. |
| *"Esta organización no tiene la integración con Salesforce configurada para donaciones."* | Pide a tu CSM que revise la integración. |
| *"Esta transacción es de una pasarela retirada y no se puede reenviar."* | Esta transacción no se puede reenviar. |

## Qué ves en el detalle de una transacción

Al abrir una transacción (clic en el **ID** o **Detalles**) ves sus datos y, según el caso:

- **Tarjeta CYC:** si el donante cubrió el costo de la transacción, una tarjeta **CYC** muestra **Donación**, **Costo cubierto** y **Total cobrado**, en la moneda de la transacción.
- **Panel Clave Pix:** en las transacciones con Pix, la clave copia y pega y su vigencia (ver "Cómo reenviar la clave Pix de una donación pendiente").
- **Resultado de suscripción** y **Respuesta:** la explicación con IA y la respuesta de la pasarela (ver "Cómo saber la razón del fallo de una transacción").
- **Tarjeta Verificación del donante:** si tu organización tiene Compliance, muestra el resultado de la revisión del donante en listas AML o el botón "Verificar donante" (ver [Cómo verificar al donante de una transacción](../follow-up/compliance-guide.md#cómo-verificar-al-donante-de-una-transacción)).
- **Botones de acciones:** según el estado y tus permisos, "Reembolsar", **Confirmar transacción** / **Rechazar transacción** y "Reenviar a Salesforce".
<!-- captura pendiente: que-ves-en-el-detalle-de-una-transaccion-01 — detalle de una transacción con la tarjeta CYC (Donación, Costo cubierto, Total cobrado) -->

---

## Única y Cargo: cuál es la diferencia

La columna **Tipo de frecuencia** y el filtro **Tipo** distinguen dos clases de pago:

| En la columna | En el filtro **Tipo** | Qué es |
|---|---|---|
| **Única** | **Unicas** | Una donación de un solo pago. No viene de una suscripción. |
| **Cargo** | **Cargos** | Un cobro de una donación recurrente. Cada mes o ciclo de la suscripción genera un cargo nuevo. |

La suscripción en sí (el registro "madre", **Recurrente**) no aparece en esta lista: se ve en **Suscripciones**.

## Estados de una transacción

| Estado | Qué significa |
|---|---|
| **Exitoso** | El pago se completó. Puedes agradecer con IA o reembolsar |
| **Pendiente** | El pago aún no se confirma (algunos métodos tardan) |
| **Pendiente de confirmación** | Requiere que tu equipo lo confirme o rechace con **Confirmar transacción** / **Rechazar transacción** |
| **Fallido** / **Rechazada** | El pago no se completó. Revisa la razón en el detalle |
| **Reembolsado** | El pago se devolvió al donante |
| "PRENOTIFICATION_OK" | Se muestra así, con texto técnico, para transacciones prenotificadas |

Las transacciones en **Fraude**, **Cancelada** o **Contracargo** no aparecen en **Transacciones**. Las de fraude se ven en **Follow up > Radar - monitor de fraude**. Las de **Contracargo** se ven con ese estado, en color naranja, en la pestaña **Transacciones** del perfil de la persona y en los resultados del buscador.

## Preguntas frecuentes

**¿Puedo hacer un reembolso parcial?**
No. Desde AFRUS siempre se reembolsa el monto completo de la transacción.

**¿Por qué no veo la opción Reembolsar?**
Aparece solo en transacciones **Exitoso** cuya pasarela permite reembolsos desde AFRUS.

**¿Dónde veo qué captador hizo una donación F2F?**
En la columna **Captador** de la tabla de Transacciones. Usa la barra de desplazamiento de arriba de la tabla para llegar a ella sin bajar. La columna y el filtro **Captador** solo aparecen si tu organización tiene captadores en su lista. Más detalles en la guía de Captadores (F2F).

**¿Cómo veo qué transacciones no llegaron a Salesforce?**
En la columna **Salesforce** de la lista: las que fallaron muestran **Error**. Usa el filtro **Salesforce** > **Error** para ver solo esas y reenviarlas desde su detalle. La columna y el filtro solo aparecen si tu organización tiene la integración con Salesforce para donaciones.

**¿Por qué no puedo exportar toda la base con el filtro Salesforce?**
Porque la exportación de toda la base no aplica ese filtro. Selecciona las filas de la página que necesitas y exporta esas.

**¿Puedo reembolsar un Pix o un boleto?**
Un Pix cobrado con **Pagar.me v5**, sí: el reembolso queda primero como solicitado y la transacción pasa a **Reembolsado** cuando la pasarela lo confirma. Si la pasarela de un pago no permite reembolsarlo desde AFRUS, verás *"Este método de pago no se puede reembolsar desde Afrus con esta pasarela."* y tendrás que hacerlo directamente en la pasarela.

**¿Por qué no puedo confirmar una transacción pendiente?**
El aviso te dice el motivo. Si la transacción no tiene tarjeta guardada ni datos de pago, no se puede cobrar: recházala. Ver "Cómo confirmar o rechazar una transacción pendiente de confirmación".

**¿Dónde veo los contracargos?**
En la pestaña **Transacciones** del perfil de la persona y en el buscador, con el estado **Contracargo**. No aparecen en la lista de **Transacciones**.

**¿Dónde exporto las transacciones marcadas como fraude?**
En **Follow up > Radar - monitor de fraude**. Consulta la guía del Radar.

**¿Marcar como fraude devuelve el dinero?**
No. Solo cambia el estado en AFRUS. Si además necesitas devolver el pago, reembólsalo antes de marcarlo como fraude.

**¿Dónde veo las suscripciones?**
En **Suscripciones**. En Transacciones ves cada cobro (**Cargo**) que generan.

---

> **[Volver al índice de la sección](./README.md)** · **[Volver al índice general](../README.md)**

*Última actualización: 2026-12-21*
