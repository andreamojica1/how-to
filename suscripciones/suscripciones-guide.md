# Guía de Suscripciones

Después de leer esta guía sabrás qué es el módulo Suscripciones, para qué sirve y cómo filtrar, descargar, modificar, reintentar, pausar, cancelar o marcar como fraude las donaciones recurrentes de tu organización. También sabrás cómo enviar o copiar el enlace para que el donante actualice su tarjeta, cambiar la forma de pago, generar un boleto o enviar un link de pago para el cobro de un mes, fijar montos especiales, cobrar el mes en modo manual, ver el historial de una suscripción y leer los indicadores e informes del módulo.

*Módulo: Suscripciones · Menú: **Suscripciones** · Audiencia: equipos de recaudación, atención a donantes y administración*

---

## Qué es Suscripciones

**Suscripciones es la lista de las donaciones recurrentes de tu organización.** Cada fila es una suscripción, no cada cobro mensual: los cobros de cada mes aparecen en **Transacciones** y en la tabla **Historico** del detalle de la suscripción.

Desde aquí puedes buscar y filtrar suscripciones, exportarlas, marcarlas como fraude y entrar a su detalle para modificarlas, reintentar un cobro fallido, pedir al donante una tarjeta nueva, cambiar la forma de pago, generar un boleto, pausarlas o cancelarlas. Arriba de la lista tienes los indicadores del período y los botones **Informe de suscripciones**, **Recuperación** y **KPIs de donantes mensuales**, para seguir cómo evoluciona tu programa de donantes recurrentes.

## Para qué sirve

- **Saber cuántas suscripciones tienes y en qué estado están.** Los indicadores y la columna **Estado** te muestran, por ejemplo, si están activas, rechazadas, canceladas o en churn.
- **Encontrar la suscripción de un donante.** Busca por nombre, documento, correo, teléfono o ID.
- **Descargar un grupo de suscripciones.** Exporta en Excel las suscripciones que filtraste para analizarlas o compartirlas.
- **Cambiar el monto o la fecha de cobro.** Atiende las peticiones de tus donantes sin que tengan que donar de nuevo, también para un solo cobro con un monto especial.
- **Recuperar un cobro fallido.** Reintenta el cobro con tarjeta, envía un boleto o un link de pago para ese mes, sin crear una donación nueva.
- **Actualizar la tarjeta del donante sin pedirle sus datos.** Envíale un enlace seguro, o cópialo para mandarlo tú por WhatsApp.
- **Cambiar la forma de pago.** Pasa una suscripción a tarjeta, boleto o Pix Automático sin cancelarla.
- **Ver todo lo que pasó con una suscripción.** El **Historial** reúne cobros, reintentos, cambios y envíos.
- **Medir y anticipar.** Mide cuánto recuperas de los cobros fallidos, detecta las suscripciones en riesgo de abandono y compara la retención de tus donantes mensuales.
- **Pausar una donación.** Cuando el donante pide parar unos meses, en lugar de cancelarla.
- **Cancelar una suscripción.** Cuando el donante lo pide.
- **Marcar suscripciones fraudulentas.** Para sacarlas de tus listas y reportes.

## Antes de empezar

- **Permisos.** Para cancelar o modificar suscripciones necesitas permiso para ver y operar suscripciones. Algunas opciones, como **Copiar enlace de tarjeta**, **Cambiar forma de pago** y **Montos especiales**, solo aparecen para los roles con permiso para operar suscripciones. Si no ves las opciones, pide acceso al administrador de tu organización.
- **Suscripciones que cobra el motor de AFRUS.** Varias opciones del detalle (reintentar, monto especial, link de pago, modo de recurrencia) solo funcionan en las suscripciones que cobra el motor de recurrencia de AFRUS, no en las de pasarelas que cobran por su cuenta.
- **La lista se actualiza al abrirla o al cambiar un filtro.** No se refresca sola mientras la tienes abierta.

---

# Paso a paso

## Cómo filtrar un grupo de suscripciones

1. **Abre el módulo.** Entra a **Suscripciones**.
   ![Lista de suscripciones con la barra de fechas y la fila de filtros](img/como-filtrar-un-grupo-de-suscripciones-01.webp)
   <!-- captura desactualizada: la lista ahora muestra los botones Informe de suscripciones, Recuperación y KPIs de donantes mensuales, los bloques de indicadores y la columna Riesgo -->

2. **Elige el rango de fechas.** Usa la barra de fechas: **1W**, **4W**, **1Y**, **MTD**, **QTD**, **YTD**, **ALL** o **PERSONALIZADO** (con **DESDE** y **HASTA**). Por defecto verás el mes en curso (**MTD**).

   > **Importante:** el rango filtra por la **fecha de creación** de la suscripción, no por la fecha de cobro. Si buscas una suscripción antigua, amplía el rango (por ejemplo, **ALL**).

3. **Busca un donante (opcional).** Haz clic en **Buscar por**, elige **Nombre**, **Documento de identidad**, **Correo electrónico**, **Teléfono** o **ID de subscripcion**, escribe el valor y pulsa "Buscar". La búsqueda se hace dentro del rango de fechas elegido.

4. **Aplica los filtros de la tabla.** En la fila con el ícono de embudo, elige el filtro, marca lo que necesites y pulsa "Aplicar" (o "Restablecer" para limpiarlo):
   - **Valor:** compara el monto (convertido a la moneda de tu organización) con **Mayor que**, **Igual que** o **Menor que**.
   - **Estados**
   - **Pasarela de pago**
   - **Metodo de pago**
   - **Campaña**
   - **Widgets**
   - **Nivel de riesgo:** **Alto**, **Medio** o **Bajo** (ver "Cómo usar el riesgo de churn").
   - **Motivo de riesgo:** por ejemplo, **Cobros fallidos** o **Tarjeta por vencer**.
   - **Lapsed:** botón que se activa y desactiva; muestra solo las suscripciones activas con al menos una cuota impaga (el cobro de un mes falló y se agotaron sus reintentos). Siguen contando como activas.
   - **Reset:** borra todos los filtros a la vez.

5. **Ajusta cuántas filas ves.** En la paginación puedes mostrar 10, 25, 50 o 100 filas por página.

Al terminar verás la tabla y el contador actualizados. Los filtros quedan guardados en la dirección de la página, así que puedes copiarla y compartirla con tu equipo.

> **Ten en cuenta:**
> - Los filtros **Nivel de riesgo** y **Motivo de riesgo** solo aparecen cuando tu organización ya tiene puntajes de riesgo calculados.
> - La lista no muestra las suscripciones marcadas como **Fraude**.

> **Pendiente de confirmar:** si la lista muestra las suscripciones en estado **Suspendida**, **Expirada** y **Churn**. Si no encuentras una, búscala en el **Informe de suscripciones** (tarjetas **Suspendidas** y **En churn**).

## Cómo descargar un grupo de suscripciones

1. **Filtra las suscripciones.** Ajusta las fechas y los filtros como se explica en "Cómo filtrar un grupo de suscripciones".

2. **Elige qué vas a exportar.** "Exportar" está desactivado hasta que marques al menos una fila.
   - Para exportar solo algunas, marca su casilla.
   - Para exportar todo lo filtrado, marca la casilla de la cabecera (selecciona la página) y luego haz clic en **Seleccionar las N subscripciones de la base.** Verás *"Las N subscripciones de tu base estan seleccionadas"*.
   ![Mensaje para seleccionar todas las suscripciones de la base](img/como-descargar-un-grupo-de-suscripciones-02.webp)

3. **Exporta.** Haz clic en "Acciones" y elige **Exportar**.

4. **Confirma.** En la ventana **Descargas**, elige el **Tipo de archivo** y pulsa "Confirmar". Verás *"El proceso de exportacion ha comenzado, ten en cuenta que puede demorar unos minutos en completarse."*

5. **Descarga el archivo.** Cuando esté listo, descárgalo desde **Data > Descargas**. Los archivos se pueden descargar hasta 7 días después de generarse.

Al terminar tendrás un archivo Excel (.xlsx) con una fila por suscripción. Los cobros mensuales no van en este archivo; para eso descarga desde **Transacciones**.

> **Ten en cuenta:**
> - El archivo siempre sale en Excel (.xlsx), aunque elijas CSV.
> - Si marcaste filas sueltas, se exportan solo esas filas, sin aplicar fechas ni filtros.
> - Si exportas toda la base, se aplican las fechas y los filtros **Valor**, **Estados**, **Pasarela de pago**, **Metodo de pago**, **Campaña** y **Widgets**. No se aplican **Lapsed** ni el buscador; si usaste el buscador, la exportación puede fallar. Para un resultado fiable, limpia el buscador antes de exportar toda la base.
> - Si no eliges ningún estado, el total del archivo puede no coincidir con el de la tabla. Para que coincidan, elige en **Estados** los estados que quieres exportar.

## Cómo cambiar la fecha de cobro de una suscripción

1. **Abre la suscripción.** En **Suscripciones**, haz clic en el **ID** de la fila.
   ![Detalle de la suscripción con los botones Enviar Mensaje, Modificar y Cancelar Suscripción](img/como-cambiar-la-fecha-de-cobro-01.webp)

2. **Pulsa "Modificar".** Según cómo esté conectada la pasarela de esa suscripción, se abre una de estas tres ventanas:

   **Si la ventana se llama "Modificar fecha"** (suscripciones que cobra el motor de AFRUS):
   - Elige una opción:
     - **Fecha automática (recomendada):** deja la fecha que calcula AFRUS.
     - **Fecha de creación de la suscripción:** cobra el mismo día del mes en que se creó (si ese día es mayor que 28, usa el 28).
     - **Fecha manual:** en **Fecha de cobro**, elige un día del 1 al 28.
   - Si el día elegido es posterior a hoy, el próximo cobro será ese día de este mes; si es hoy o anterior, ese día del mes siguiente.
   - También puedes cambiar el monto.

   **Si la ventana se llama "Modificar Suscripción" y muestra "Fecha actual de cobro:"**:
   - En **Fecha**, elige la nueva fecha de cobro (debe ser posterior a hoy) y, si quieres, cambia el **Monto**.

   **Si la ventana se llama "Modificar Suscripción" sin "Fecha actual de cobro:"**:
   - En **Fecha**, elige la nueva fecha de cobro (desde mañana) y, si quieres, cambia el **Monto** (mayor a 0).
   - Si la suscripción la cobra el motor de AFRUS, debajo de **Fecha** verás: *"El donante será cobrado este día todos los meses. Si el mes no tiene ese día, se cobra el último día del mes."* El día que elijas pasa a ser el día de cobro de todos los meses, no solo del próximo cobro.
   - Si solo cambias el monto, la fecha de cobro no cambia.
   <!-- captura pendiente: como-cambiar-la-fecha-de-cobro-de-una-suscripcion-02 — ventana Modificar Suscripción de una suscripción del motor con el texto "El donante será cobrado este día todos los meses…" bajo Fecha -->

3. **Guarda y confirma.** Pulsa "Guardar" y después confirma ("Confirmar", "Confirmar modificación" o "Actualizar Suscripción", según la ventana).

Al terminar verás *"Suscripción actualizada correctamente."* o *"Suscripción actualizada exitosamente"*. Si la suscripción estaba **Activa**, sigue **Activa**.

> **Ten en cuenta:**
> - En la ventana **Modificar fecha**, el mensaje de confirmación aparece en inglés (*"Update subscription"*); es normal.
> - Algunas pasarelas no permiten cambios desde AFRUS. En ese caso verás *"Este gateway actualmente no soporta la actualización de suscripciones."* o *"Esta pasarela no permite cambiar el día de cobro."*
> - Las suscripciones que esperan la aceptación del pagador no se pueden modificar: verás *"Acción no disponible"*.
> - En las suscripciones del motor de AFRUS puedes ver estos avisos: *"La fecha elegida no es válida: elige una fecha a partir de mañana."*, *"La suscripción no está activa; no se puede modificar."*, *"Esta suscripción está en modo manual; no tiene cobros automáticos."*, *"Ya hay un cobro aprobado en ese mes; elige una fecha del mes siguiente."* y *"El cobro de esta suscripción se está procesando; inténtalo más tarde."* Si ves *"La suscripción tiene más de un cobro pendiente; contacta a soporte…"*, escribe a soporte de AFRUS con el ID de la suscripción.
> - Con la pasarela Recurrent Payments no hay campo de fecha. La pantalla informa: *"Los pagos recurrentes se realizan el primer día hábil de cada mes. Si el pago falla, se reintenta semanalmente hasta que sea exitoso."* En la práctica, el día de cobro depende del día en que el donante pagó y se va adelantando, hasta posiblemente llegar al primer día del mes.
> - Para cambiar el monto de **un solo** cobro sin tocar el monto habitual, usa "Monto del próximo cobro" (ver la sección siguiente).

> **¿Se puede deshacer?** Sí. Puedes volver a pulsar "Modificar" y poner la fecha o el monto anteriores.

## Cómo fijar un monto especial para un cobro

Úsalo cuando un donante te pide pagar un monto distinto solo un mes (por ejemplo, el doble en diciembre). Después de ese cobro, vuelve el monto habitual.

**Antes de empezar:** solo para suscripciones que cobra el motor de AFRUS y que no estén en modo manual.

1. **Abre la suscripción.** En **Suscripciones**, haz clic en el **ID** de la fila.

2. **Pulsa "Monto del próximo cobro".** Se abre la ventana **Monto especial para un cobro**: *"Cambia el monto de un solo cobro de esta suscripción. Después de ese cobro y sus reintentos, vuelve el monto habitual. Si ese ciclo termina sin cobrarse, el monto especial se descarta."*
   <!-- captura pendiente: como-fijar-un-monto-especial-para-un-cobro-01 — ventana Monto especial para un cobro con Monto y ¿Qué cobro? -->

3. **Escribe el monto y elige el cobro.** En **Monto**, escribe el monto especial. En **¿Qué cobro?**, elige:
   - **El cobro de este mes:** solo si el cobro de este mes todavía no empezó.
   - **El cobro del próximo mes:** si el cobro de este mes sigue pendiente o en reintentos, no se toca y el monto se aplica al cobro siguiente.

4. **Guarda.** Pulsa "Guardar".

Al terminar verás *"Listo: el cobro del … se hará por …"* o *"Listo: el próximo cobro se hará por …"*, y en el detalle aparece la etiqueta **Monto especial:** con el monto.

> **¿Se puede deshacer?** Sí, mientras no se haya cobrado. Vuelve a pulsar "Monto del próximo cobro" y, en **Monto especial vigente**, pulsa "Quitar". Verás *"Monto especial quitado."*

> **Ten en cuenta:** si quieres cambiar el monto de todos los cobros siguientes, usa "Modificar" (ver "Cómo cambiar la fecha de cobro de una suscripción").

## Cómo cargar montos especiales desde un archivo

Úsalo para fijar el monto de un cobro en muchas suscripciones a la vez, por ejemplo después de una campaña de aumento de cuota.

**Antes de empezar:**
- Necesitas permiso para operar suscripciones. Si no ves el botón, pide acceso al administrador de tu organización.
- Prepara un archivo CSV o Excel (.xlsx) de hasta 5.000 filas y 5 MB, con una columna con el ID de la suscripción y otra con el monto. Las demás columnas no importan.

1. **Abre la carga.** En **Suscripciones**, pulsa "Montos especiales" (junto a "Acciones" y "Ver Procesos"). Se abre **Montos especiales para el próximo cobro**.
   <!-- captura pendiente: como-cargar-montos-especiales-desde-un-archivo-01 — pantalla Montos especiales para el próximo cobro con el campo del archivo y la elección de columnas -->

2. **Sube el archivo.** En **Archivo CSV o Excel (.xlsx)**, elige tu archivo y pulsa "Leer archivo". Verás las **Primeras filas del archivo**.

3. **Elige las columnas.** En **Columna del ID de suscripción** y **Columna del monto**, elige las columnas correctas de tu archivo.

4. **Valida.** Pulsa "Validar". AFRUS te dice cuántas filas son válidas y cuántas tienen errores; las de **Filas con errores (no se aplican)** muestran el motivo.

5. **Aplica.** Pulsa "Aplicar N filas válidas". Al terminar verás cuántos montos se aplicaron a un cobro ya programado y cuántos esperan el próximo cobro.

6. **Descarga el reporte (opcional).** Pulsa "Descargar reporte" para guardar el resultado fila por fila.

Al terminar, en **Montos especiales vigentes** verás la lista de montos que esperan su cobro.

> **¿Se puede deshacer?** Sí, mientras no se hayan cobrado: en **Montos especiales vigentes**, pulsa "Quitar" en la fila que quieras anular.

## Cómo reintentar un cobro con tarjeta que falló

**Antes de empezar:** el reintento manual es para suscripciones con tarjeta que cobra el motor de recurrencia de AFRUS. El botón está en el detalle de la suscripción, no en el de la persona.

1. **Abre la suscripción.** En **Suscripciones**, haz clic en el **ID** de la fila. Si el cobro de este mes con tarjeta fue rechazado, verás una etiqueta como *"Cobro de diciembre fallido"* junto al estado y el botón naranja **Reintentar cobro de [mes]**.
   ![Detalle de una suscripción activa con la etiqueta Cobro de diciembre fallido y el botón Reintentar cobro de diciembre](img/como-reintentar-un-cobro-fallido-01.webp)

2. **Pulsa "Reintentar cobro de [mes]".** Se abre la ventana **Reintentar el cobro de [mes]** con el donante, el monto, la tarjeta, el último motivo de rechazo y los intentos fallidos del mes. Así compruebas que estás reintentando el cobro correcto.

3. **Escribe el motivo y confirma.** En **Motivo del reintento (obligatorio)** explica por qué reintentas (por ejemplo, *"el donante confirmó que ya tiene fondos"*). Queda registrado con tu usuario. Nunca escribas datos de la tarjeta. Luego pulsa "Reintentar cobro".
   ![Ventana Reintentar el cobro de diciembre con el campo Motivo del reintento y el botón Reintentar cobro](img/como-reintentar-un-cobro-fallido-02.webp)

Al terminar verás uno de estos resultados: **cobro aprobado** (el mes queda pagado), **cobro rechazado** (con el motivo de la pasarela; puedes intentarlo de nuevo más tarde), **en verificación** o **en curso**. En los dos últimos casos no lo reintentes: revisa el **Historico** o el **Historial** de la suscripción en unos minutos.

> **¿Se puede deshacer?** No. Si el cobro se aprueba, el dinero se cobra al donante. Si necesitas devolverlo, reembólsalo desde **Transacciones** (ver la guía de Transacciones).

> **Ten en cuenta:**
> - Se crea un cobro nuevo y el rechazado queda como está. Si el nuevo se aprueba, se cancelan los reintentos automáticos que quedaban ese mes.
> - Si el botón aparece en gris, no se puede reintentar ahora. Pasa el ratón por encima para ver el motivo, por ejemplo: *"El cobro de este mes ya está pagado."*, *"Este mes no tiene un cobro rechazado."*, *"La suscripción no está activa."*, *"Esta suscripción no la cobra Afrus."*, *"Ya hay un reintento manual en curso este mes."*, *"Hoy ya hay un reintento automático programado."* o *"Estamos confirmando con la pasarela si el reintento anterior entró. No lo reintentes."*
> - Si la tarjeta ya no sirve (vencida, bloqueada o reemplazada), pide al donante una tarjeta nueva con "Enviar enlace de tarjeta" (ver la sección siguiente).
> - Si tu organización usa el modo **Manual** (ver "Cada cuánto se cobran las recurrencias"), el motor no reintenta cobros.

## Cómo enviar al donante el enlace para actualizar su tarjeta

Úsalo cuando la tarjeta del donante fue rechazada, venció o el donante quiere usar otra. El donante registra la tarjeta nueva en un enlace seguro: tu equipo nunca ve ni escribe sus datos.

**Antes de empezar:**
- La suscripción tiene que estar **Activa** o en **Churn** y pagarse con tarjeta.
- El enlace se envía solo por correo electrónico, así que el donante necesita un correo válido.

1. **Abre la suscripción.** En **Suscripciones**, haz clic en el **ID** de la fila.

2. **Pulsa "Enviar enlace de tarjeta".** Está entre los botones del detalle.
   <!-- captura pendiente: como-enviar-el-enlace-para-actualizar-la-tarjeta-01 — detalle de una suscripción activa con tarjeta y el botón Enviar enlace de tarjeta -->

3. **Elige el remitente.** En la ventana **¿Enviar enlace de tarjeta?**, en **Enviar desde**, elige el correo desde el que se enviará. Son los mismos remitentes autorizados de tu organización que usas en los blasts.
   <!-- captura pendiente: como-enviar-el-enlace-para-actualizar-la-tarjeta-02 — ventana ¿Enviar enlace de tarjeta? con el mensaje y el campo Enviar desde -->

4. **Revisa el mensaje y confirma.** La ventana te recuerda que el enlace sirve para una actualización de tarjeta, vence en 72 horas, permite al donante reintentar hasta 5 veces si la tarjeta es rechazada y anula cualquier enlace anterior. Pulsa "Confirmar".

5. **Revisa el resultado.** Verás **Enlace de tarjeta enviado** con una línea por canal (por ejemplo, *"Correo electrónico: enviado"*). Si el correo no pudo salir, verás **No se pudo enviar el enlace por ningún canal** y el motivo (por ejemplo, que el donante no tiene correo o se dio de baja de los correos).
   <!-- captura pendiente: como-enviar-el-enlace-para-actualizar-la-tarjeta-03 — resultado Enlace de tarjeta enviado con la línea Correo electrónico: enviado -->

Al terminar, el donante recibe el correo con el enlace. Cuando registra la tarjeta, la suscripción se sigue cobrando con la nueva. Puedes seguir cada paso en el **Historial** de la suscripción: *"Enlace de tarjeta enviado al donante"*, *"El donante actualizó la tarjeta"* o *"Intento de tarjeta fallido (rechazada o error)"*.

> **Ten en cuenta:**
> - Si la suscripción está en **Churn**, que el donante registre una tarjeta nueva es la forma de recuperarla: las suscripciones en churn solo vuelven si el donante cambia su medio de pago.
> - Puedes diseñar el texto de este correo (y el de la confirmación de tarjeta) en cada idioma, en **Configuración > Organización > Correos de servicio**. Ver la [guía de Correos de servicio](../configuracion/correos-de-servicio-guide.md).
> - Si ves *"El enlace se envió, pero no se pudo registrar el envío. No envíes otro…"*, no lo reenvíes: el donante ya tiene el enlace.
> - Si ves *"La actualización de tarjeta aún no está disponible para esta pasarela de pago"* o *"Los enlaces de actualización de tarjeta aún no están configurados. Contacta a soporte."*, escribe a soporte de AFRUS.
> - El mensaje *"Solo las suscripciones activas con tarjeta pueden recibir un enlace de tarjeta"* también aplica a las suscripciones en **Churn**, aunque no las mencione.

## Cómo copiar el enlace de tarjeta para enviarlo tú (por ejemplo, por WhatsApp)

Úsalo cuando prefieres mandar el enlace por otro canal, como WhatsApp, en lugar de que AFRUS lo envíe por correo.

**Antes de empezar:** necesitas permiso para operar suscripciones. Si no ves el botón **Copiar enlace de tarjeta**, pide acceso al administrador de tu organización.

1. **Abre la suscripción.** En **Suscripciones**, haz clic en el **ID** de la fila.

2. **Pulsa "Copiar enlace de tarjeta".**

3. **Lee el aviso y confirma.** En la ventana **¿Crear un enlace de tarjeta para copiar?**, AFRUS te explica que creará el enlace y no lo enviará: tú lo copias y lo compartes. Vence en 72 horas. Pulsa "Confirmar".
   <!-- captura pendiente: como-copiar-el-enlace-de-tarjeta-01 — ventana ¿Crear un enlace de tarjeta para copiar? con el aviso y Confirmar -->

4. **Copia o abre WhatsApp.** En la ventana **Enlace de tarjeta listo**, pulsa "Copiar enlace" o "Abrir en WhatsApp". "Abrir en WhatsApp" abre WhatsApp con un mensaje listo para el donante; tú eliges el chat.
   <!-- captura pendiente: como-copiar-el-enlace-de-tarjeta-02 — ventana Enlace de tarjeta listo con Copiar enlace y Abrir en WhatsApp -->

5. **Cierra solo cuando lo hayas enviado.** La ventana avisa: *"Este enlace se muestra una sola vez. Cópialo ahora: al cerrar esta ventana tendrás que crear uno nuevo."*

Al terminar, el **Historial** muestra *"Enlace de tarjeta creado para copiar (no enviado)"*.

> **Importante:** crear un enlace nuevo anula el anterior, incluso uno que ya enviaste por correo. Si el donante ya tiene un enlace vigente, no crees otro.

## Cómo cambiar la forma de pago de una suscripción

Úsalo cuando el donante quiere pagar su donación recurrente de otra forma: con tarjeta de crédito, boleto o Pix Automático. La suscripción sigue siendo la misma: no se cancela ni se convierte en otra donación, y el día de cobro no cambia.

> **Importante:** esta función puede no estar activa para tu organización. Si no ves el botón "Cambiar forma de pago", pide la activación a tu CSM.

**Antes de empezar:**
- Necesitas permiso para operar suscripciones.
- **Boleto** y **Pix Automático** son formas de pago de Brasil: requieren la pasarela configurada para esa forma de pago y que el donante tenga CPF registrado.
- Para el cambio a tarjeta o Pix, el donante necesita un correo o teléfono donde recibir el enlace.

1. **Abre la suscripción.** En **Suscripciones**, haz clic en el **ID** de la fila.

2. **Pulsa "Cambiar forma de pago".** Si el botón está en gris, pasa el ratón por encima para ver el motivo: por ejemplo, *"Por ahora no hay otra forma de pago disponible para esta suscripción."* o que hay un cobro en proceso hoy.

3. **Elige la nueva forma de pago.** En **Nueva forma de pago**, elige **Tarjeta de crédito**, **Boleto** o **Pix Automático**. La forma actual aparece marcada con **· actual**. Las opciones que no se pueden usar muestran el motivo (por ejemplo, *"El donante no tiene CPF registrado."* o *"Pix Automático no está disponible para suscripciones con cobro los días 29, 30 o 31."*). Pulsa "Continuar".
   <!-- captura pendiente: como-cambiar-la-forma-de-pago-de-una-suscripcion-01 — ventana Cambiar forma de pago con Nueva forma de pago (Tarjeta de crédito, Boleto, Pix Automático) y la actual marcada -->

4. **Lee la confirmación y confirma.** Según lo que elegiste:
   - **Tarjeta de crédito:** por seguridad, tu equipo no escribe datos de tarjeta. AFRUS envía al donante un enlace seguro por correo para registrarla; vale 72 horas y solo se puede usar una vez. Pulsa "Enviar enlace al donante".
   - **Boleto:** el cambio se aplica en ese momento; la tarjeta deja de cobrarse y cada mes tu equipo genera el boleto de cada cobro abierto (ver "Cómo generar un boleto para el cobro de un mes"). Pulsa "Cambiar a boleto". Verás *"Forma de pago cambiada a Boleto."*
   - **Pix Automático:** AFRUS envía al donante la solicitud de autorización, válida 72 horas; el donante autoriza en la app de su banco. Pulsa "Enviar solicitud de autorización".

   Si quieres elegir otra opción, pulsa "Volver".
   <!-- captura pendiente: como-cambiar-la-forma-de-pago-de-una-suscripcion-02 — confirmación del cambio a Tarjeta de crédito con el botón Enviar enlace al donante -->

5. **Sigue el cambio.** En tarjeta y Pix, el cambio solo ocurre cuando el donante termina. Hasta entonces, los cobros siguen con la forma de pago actual. En la sección **Método de pago** del detalle verás *"Cambio a [forma de pago] pendiente · enviado … · expira …"* con los botones "Reenviar" y "Cancelar cambio".
   <!-- captura pendiente: como-cambiar-la-forma-de-pago-de-una-suscripcion-03 — sección Método de pago con el aviso de cambio pendiente y los botones Reenviar y Cancelar cambio -->

Al terminar, el **Historial** de la suscripción registra cada paso: *"Cambio de forma de pago solicitado"*, *"Forma de pago cambiada"*, o si el donante no completa, *"Cambio de forma de pago expirado"*.

> **¿Se puede deshacer?**
> - **Tarjeta y Pix:** sí, mientras el cambio esté pendiente: pulsa "Cancelar cambio". Cuando el aviso dice *"Cambio a … en curso · se está aplicando y ya no se puede cancelar"*, ya no se puede cancelar: espera a que termine.
> - **Boleto:** se aplica al instante. Para volver atrás, haz un nuevo cambio de forma de pago.

> **Ten en cuenta:**
> - "Reenviar" tiene un límite: si reenvías muy seguido verás *"El enlace se reenvió hace poco. Inténtalo de nuevo en N min."*, y si llegas al máximo, tendrás que cancelar el cambio e iniciar otro.
> - Con Pix Automático, el día de cobro no cambia. Si después el donante quiere otro día, tiene que cancelar y autorizar de nuevo en la nueva fecha (regla del Banco Central).

## Cómo generar un boleto para el cobro de un mes

Úsalo cuando un donante mensual quiere pagar un mes pendiente o fallido con boleto. El boleto pasa a ser el cobro de ese mes, así que cuenta una sola vez.

**Antes de empezar:**
- La suscripción tiene que estar **Activa**.
- Tu organización necesita la pasarela Pagar.me v5 activa y tu usuario, permiso para operar transacciones bancarias. Si no ves la opción, pide acceso al administrador de tu organización.
- El donante necesita un CPF registrado.
- Solo se puede para el mes actual y los dos anteriores, y si ese mes no está pagado ni tiene ya un boleto pendiente.

1. **Abre la suscripción y busca el cobro.** En **Suscripciones**, haz clic en el **ID** de la fila y baja hasta la tabla **Historico**. Busca el cobro del mes, en estado **Pendiente** o **Rechazado**.

2. **Abre el menú de la fila.** Haz clic en los tres puntos al inicio de la fila y elige **Generar boleto**. Si en su lugar aparece la opción de ver el boleto, ese mes ya tiene uno: no crees otro.
   ![Tabla Historico con el menú de la fila abierto y la opción Generar boleto](img/como-generar-un-boleto-para-un-mes-01.webp)

3. **Revisa los datos y envía.** En la ventana **Generar boleto para el cobro**:
   - **Monto del boleto:** viene con el monto de la suscripción. Si lo cambias, solo cambia este cobro.
   - **Vencimiento:** por defecto, hoy + 3 días.
   - **Motivo (opcional):** por ejemplo, *"el donante pidió pagar con boleto"*.
   - **Envío al donante:** muestra a qué correo se enviará y con qué autoresponder.

   Pulsa "Generar y enviar".
   ![Ventana Generar boleto para el cobro con monto, vencimiento, motivo, envío al donante y el botón Generar y enviar](img/como-generar-un-boleto-para-un-mes-02.webp)

Al terminar, el donante recibe el boleto por correo con el autoresponder **Boleto: envío del boleto**. El boleto pasa a ser el cobro de ese mes: los reintentos pendientes con la tarjeta se cancelan y el próximo cobro mensual sigue programado. No se crea una donación nueva.

> **¿Se puede deshacer?** No desde AFRUS. Si el boleto no se paga hasta 3 días después del vencimiento, se cancela solo y el mes cuenta como fallido.

> **Ten en cuenta:**
> - Los boletos se generan uno por uno; no hay envío masivo.
> - El boleto solo se envía por correo, no por WhatsApp.
> - Puedes editar el texto del correo en **Interacciones > Autoresponders**, como cualquier otro autoresponder.

## Cómo enviar un link de pago para el cobro del mes

Úsalo cuando un donante quiere pagar el mes con otro medio (por ejemplo, otra tarjeta o Pix) sin cambiar la forma de pago de su suscripción. El donante recibe un correo con un link de un solo uso para pagar el cobro de este mes con cualquier medio que acepte el formulario.

> **Importante:** esta función puede no estar activa para tu organización. Si no ves el botón "Enviar link de pago", pide la activación a tu CSM.

**Antes de empezar:**
- Solo para suscripciones **Activas** que cobra el motor de recurrencia de AFRUS.
- Necesitas al menos un widget activo con el **Objetivo** **Pago de cuota de suscripción** (en **Fundraising > Widgets**). Sin él, el botón aparece en gris con el aviso *"Ningún formulario activo tiene el objetivo “Pago de cuota de suscripción”. Crea uno primero."*

1. **Abre la suscripción.** En **Suscripciones**, haz clic en el **ID** de la fila.

2. **Pulsa "Enviar link de pago".** Si está en gris, pasa el ratón por encima para ver el motivo: por ejemplo, *"Este mes ya está pagado."* o *"Este mes ya tiene un boleto pendiente."*

3. **Revisa el monto y el formulario.** En la ventana **Enviar un link de pago para [mes]**:
   - **Monto:** por defecto, el de la suscripción. Si lo cambias, el donante paga ese monto solo por este mes.
   - **Formulario:** elige el formulario con el objetivo **Pago de cuota de suscripción**.
   <!-- captura pendiente: como-enviar-un-link-de-pago-del-mes-01 — ventana Enviar un link de pago para [mes] con Monto, Formulario y Enviar por email -->

4. **Envía.** Pulsa "Enviar por email".

Al terminar verás **Link de pago enviado** con el monto, el mes y la fecha de vencimiento. El link vence cuando termina el mes y no cambia la forma de pago de la suscripción. El **Historial** muestra *"Link de pago enviado"*.

> **Ten en cuenta:**
> - Si había un link anterior de esta suscripción sin usar, deja de funcionar.
> - Si ves **No se pudo enviar el link**, el correo no llegó por ningún canal y el link se anuló. Revisa el correo del donante y vuelve a enviarlo.

## Cómo cobrar el mes de una suscripción en modo manual

En el modo **Manual**, el motor de AFRUS no crea ni reintenta cobros: alguien de tu organización hace el cobro de cada mes. Si nadie lo hace, el mes no se cobra. Puedes usar el modo manual para toda la organización (en **Configuración > Pagos > Servicio de recurrencia**) o solo para una suscripción.

**Parte 1 — Ver o cambiar el modo de una suscripción**

1. **Abre la suscripción.** En **Suscripciones**, haz clic en el **ID** de la fila.

2. **Ve a "Modo de recurrencia".** En el menú lateral del detalle, elige **Modo de recurrencia**. Verás el **Modo en uso** (con su origen: *Definido en esta suscripción*, *Definido por la pasarela de pago*, *De la organización* o *Modo por defecto*) y el **Modo de la organización**.
   <!-- captura pendiente: como-cobrar-el-mes-en-modo-manual-01 — sección Modo de recurrencia con Modo en uso, Modo de la organización y Modo de esta suscripción -->

3. **Cambia el modo (opcional).** En **Modo de esta suscripción**, elige **Manual**, **Standard** o **Charities** para que esta suscripción use un modo distinto al de la organización, o **Modo de la organización** para devolverla al modo general. Pulsa "Guardar modo". Verás *"Modo de recurrencia guardado."*

**Parte 2 — Cobrar el mes**

4. **Pulsa "Cobrar este mes".** Si el modo en uso es **Manual**, en la misma sección verás la explicación del modo y el botón "Cobrar este mes".

5. **Revisa el monto y cobra.** La ventana **Cobrar este mes** avisa: *"El cobro de este mes se hará ahora con el método de pago guardado en la suscripción."* En **Monto**, por defecto verás el de la suscripción. Pulsa "Cobrar".
   <!-- captura pendiente: como-cobrar-el-mes-en-modo-manual-02 — ventana Cobrar este mes con el campo Monto y el botón Cobrar -->

6. **Espera el resultado sin cerrar la ventana.** Verás *"Cobrando… Puede tardar hasta un minuto. No cierres esta ventana."*

Al terminar verás si el cobro fue **aprobado**, **rechazado** (con el motivo y el código) o **se está procesando**. Si ves que la pasarela no confirmó el cobro, no vuelvas a cobrar hasta que el **Historial** de la suscripción muestre su resultado.

> **¿Se puede deshacer?** No. Si el cobro se aprueba, el dinero se cobra al donante. Si necesitas devolverlo, reembólsalo desde **Transacciones**.

> **Ten en cuenta:**
> - Si ves *"Este cobro ya se había solicitado: no se cobró nada nuevo."*, AFRUS evitó un cobro doble: no se cobró dos veces.
> - Esta sección es para las suscripciones que cobra el motor de AFRUS.
> - Más detalles del modo manual en la [guía de Servicio de recurrencia](../configuracion/servicio-de-recurrencia-guide.md).

## Cómo pausar una donación

Úsalo cuando el donante pide dejar de donar unos meses sin cancelar. La donación vuelve sola en la fecha indicada.

1. **Abre la suscripción.** En **Suscripciones**, haz clic en el **ID** de la fila. En una suscripción activa verás la sección **Pausa de la donación**.

2. **Pulsa "Pausar donación".**
   ![Sección Pausa de la donación con el botón Pausar donación](img/como-pausar-una-donacion-01.webp)

3. **Elige los meses y confirma.** En la ventana **Pausar donación**, elige los **Meses de pausa** (de 1 a 12). La ventana te muestra la fecha en que se reanudará: *"Se reanudará automáticamente el …"*. Si quieres, escribe un **Motivo (opcional)** y pulsa "Pausar".
   ![Ventana Pausar donación con Meses de pausa, la fecha de reanudación, el motivo opcional y el botón Pausar](img/como-pausar-una-donacion-02.webp)

Al terminar, la suscripción queda en pausa hasta la fecha indicada y su estado se muestra como **Suspendida**. Puedes terminar la pausa antes desde la misma sección.

> **¿Se puede deshacer?** Sí. Puedes terminar la pausa antes de tiempo desde la sección **Pausa de la donación**.

> **Ten en cuenta:** los meses en pausa no se cobran, ni ahora ni después. Al reanudar, el siguiente cobro sigue la periodicidad de la donación (mensual, trimestral, semestral o anual).

## Cómo cancelar una suscripción

**Antes de empezar:** solo se pueden cancelar suscripciones en estado **Activa** o **Rechazado** (con algunas pasarelas, también **Pendiente** y **Revisión pendiente**). El botón aparece en cualquier estado, pero en los demás la cancelación da error.

1. **Abre la suscripción.** En **Suscripciones**, haz clic en el **ID** de la fila.

2. **Pulsa "Cancelar Suscripción".** Es el texto en rojo del detalle.
   ![Botón Cancelar Suscripción en el detalle de la suscripción](img/como-cancelar-una-suscripcion-02.webp)

3. **Confirma.** En la ventana *"¿Estás seguro de que deseas cancelar tu suscripción?"*, pulsa "Confirmar" (o "Cerrar" para salir sin cancelar).

Al terminar verás *"La suscripción se ha cancelado correctamente"*. La suscripción pasa a **Cancelada** y se borran los cobros pendientes que AFRUS tenía programados. La cancelación es inmediata; no existe la opción de cancelar al final del período.

> **¿Se puede deshacer?** No. No hay botón para reactivar la suscripción: como avisa la ventana, *"no podrá ser reactivada automáticamente"*. Si el donante quiere volver, tendrá que crear una nueva donación recurrente.

> **Si algo falla:**
> - Si ves *"Error al cancelar la suscripción"*, revisa el estado. Según cómo esté conectada tu organización, algunas pasarelas tampoco permiten cancelar desde AFRUS.
> - Si al pulsar "Confirmar" no pasa nada y no aparece ningún mensaje, la suscripción no se canceló.
>
> En ambos casos, escribe a soporte de AFRUS con el ID de la suscripción.

> **Ten en cuenta:** aunque la ventana dice que se notificará al donante, el aviso depende de su banco emisor, que es quien puede informarle de la reversión. Por eso es mejor que tu organización le avise.

## Cómo marcar como fraude una suscripción

> **Importante:** marcar como fraude hace tres cosas a la vez: la suscripción pasa a **Fraude**, desaparece de la lista **Suscripciones** y **la persona donante asociada se elimina de tu base de Personas**. No se puede deshacer.

**Antes de empezar:** marcar como fraude solo cambia el estado dentro de AFRUS; no cancela nada en la pasarela de pago. Si la pasarela cobra por su cuenta (por ejemplo Stripe), **cancela primero la suscripción** (ver "Cómo cancelar una suscripción") para que no se sigan haciendo cobros.

1. **Selecciona las suscripciones.** En **Suscripciones**, marca la casilla de cada una. Sin ninguna marcada, las opciones de "Acciones" están desactivadas.

2. **Elige la acción.** Haz clic en "Acciones" y elige **Marcar como Fraude**.
   ![Menú Acciones con la opción Marcar como Fraude](img/como-marcar-como-fraude-una-suscripcion-02.webp)

3. **Confirma.** En la ventana **Marcar como fraude** pulsa "Confirmar". La ventana habla de "transacción(es)": es normal, aplica a las suscripciones que marcaste.

Al terminar verás *"Transacciones marcadas como fraude"* y la tabla se recargará sin esas suscripciones.

> **¿Se puede deshacer?** No. La pantalla lo advierte y no hay botón para revertirlo.

> **Ten en cuenta:** si usaste **Seleccionar las N subscripciones de la base**, solo se marcan las filas de la página actual, aunque el mensaje mencione más. Marca las suscripciones página por página.

## Cómo ver el historial de una suscripción

El **Historial** reúne todo lo que le pasó a una suscripción: cobros, reintentos, cambios de fecha o monto, pausas, envíos de enlaces y cambios de forma de pago. Úsalo para responder a un donante o para saber si un cobro ya se hizo antes de repetirlo.

1. **Abre la suscripción.** En **Suscripciones**, haz clic en el **ID** de la fila.

2. **Ve a "Historial".** En el menú lateral del detalle, elige **Historial**.
   <!-- captura pendiente: como-ver-el-historial-de-una-suscripcion-01 — sección Historial con las columnas Fecha, Evento, Gateway, Código, Decisión y Por -->

3. **Lee los eventos.** Cada fila muestra la **Fecha**, el **Evento**, la **Gateway**, el **Código** y la **Decisión** de la pasarela cuando los hay, y **Por** quién se hizo: *Usuario de la organización*, *Equipo Afrus*, *API* o *Sistema*.

Algunos eventos que verás a menudo:

| Evento | Qué significa |
|---|---|
| *Intento de cobro* / *Cobro exitoso* / *Cobro rechazado* | Un intento de cobro y su resultado |
| *Reintento programado* | El motor volverá a intentar el cobro |
| *Próximo cobro programado* | Ya está fijada la fecha del siguiente cobro |
| *Fecha de cobro modificada* / *Monto modificado* | Alguien cambió la fecha o el monto |
| *Suscripción suspendida* / *Suscripción reanudada* | Empezó o terminó una pausa |
| *Pasó a Churn* | La suscripción ya no se puede cobrar |
| *Enlace de tarjeta enviado al donante* / *El donante actualizó la tarjeta* | Envío del enlace de tarjeta y su resultado |
| *Boleto emitido* / *Boleto vencido* | Boleto generado para un cobro |
| *Link de pago enviado* | Se envió un link de pago para el mes |
| *Monto especial definido* / *Monto especial cobrado* | Monto especial para un cobro |
| *Mes saldado manualmente* | El mes se dio por pagado por otra vía |

Si la suscripción no tiene eventos, verás *"No hay eventos registrados"*.

> **Ten en cuenta:** el **Historial** (eventos) no es lo mismo que la tabla **Historico** (cobros). En el **Historico** ves cada cobro y desde ahí generas un boleto.

---

# Indicadores e informes

## Cómo leer los indicadores de suscripciones

Arriba de la lista de **Suscripciones** hay dos bloques:

- **Indicadores globales:** el total de **Suscripciones Activas** de tu organización, el **MRR** (ingreso mensual recurrente, con 2 decimales) y el **ARR** (el MRR por 12). No dependen de las fechas elegidas.
- **Indicadores** *durante el periodo seleccionado*: el **Total de suscripciones** creadas en el período, en cualquier estado, y seis tarjetas que suman ese total. Cada tarjeta muestra cuántas son y la suma de sus montos en la moneda de tu organización.

| Tarjeta | Qué cuenta |
|---|---|
| **Activas** | Se cobran normalmente. Las lapsed (con una cuota impaga) siguen contando aquí |
| **Pendientes** | Esperan su primer cobro, la confirmación del donante (por ejemplo, Pix) o una revisión |
| **Rechazadas** | Su cobro fue rechazado o falló |
| **Canceladas** | Canceladas por el donante o por la organización |
| **Churn** | Ya no se pueden cobrar; solo vuelven si el donante cambia su medio de pago |
| **Otros** | Suspendidas (en pausa), reembolsadas, marcadas como fraude y otros estados poco frecuentes |

Pasa el ratón por encima de cada tarjeta para ver su explicación.
<!-- captura pendiente: indicadores-de-suscripciones-01 — bloques Indicadores globales e Indicadores con Total de suscripciones y las seis tarjetas -->

> **Ten en cuenta:** el **Total de suscripciones** es el mismo número que **Creadas** en el **Informe de suscripciones** para el mismo período.

## Cómo usar el Informe de suscripciones

El informe muestra las suscripciones creadas, perdidas y rechazadas en el período, y la foto de hoy, con un gráfico de los últimos 12 meses.

1. **Abre el informe.** En **Suscripciones**, pulsa "Informe de suscripciones" (arriba a la derecha).

2. **Elige el período.** Usa la barra de fechas, igual que en la lista.

3. **Lee las tarjetas.** El informe tiene dos tipos de tarjetas:
   - **En el período** (cambian con las fechas): **Creadas** (todas las creadas en el período, estén como estén hoy), **Perdidas** (canceladas o que pasaron a churn en el período, aunque se hayan creado antes) y **Rechazadas** (creadas en el período cuyo primer cobro falló y nunca se recuperó).
   - **Hoy** (la foto actual, no cambia con el período): **Lapsed**, **En churn** y **Suspendidas**.

   Pasa el ratón por encima de cada tarjeta para ver su explicación. Debajo verás **Creadas en el período: cómo están hoy**, con los mismos grupos que las tarjetas de la lista.

4. **Abre la lista de una tarjeta.** Haz clic en una tarjeta para ver sus suscripciones (correo, nombre, monto, estado, pasarela y fecha de creación).

5. **Mira la evolución.** En **Evolución mensual — últimos 12 meses**, haz clic en un punto para ver ese mes en las tarjetas.
   <!-- captura pendiente: como-usar-el-informe-de-suscripciones-01 — Informe de suscripciones con las tarjetas En el período y Hoy y el gráfico Evolución mensual — últimos 12 meses -->

> **Ten en cuenta:**
> - **Lapsed**, **En churn** y **Suspendidas** solo están disponibles a hoy: no hay un historial mensual de esos estados en el gráfico.
> - Si una suscripción perdida no tiene registro de cancelación, se fecha por su última modificación, así que esa fecha es aproximada. El informe te indica cuántas están en ese caso.

## Cómo ver cuánto recuperas de los cobros fallidos

La pantalla **Recuperación de cobros fallidos** sigue cada ciclo de cobro con al menos un intento fallido y te dice cómo terminó: recuperado, cancelado, perdido o en curso. Te ayuda a saber si tus reintentos y los cambios de tarjeta están funcionando.

**Antes de empezar:** solo incluye suscripciones que cobra el motor de AFRUS. Si tu organización no cobra con él, verás que no hay datos de recuperación.

1. **Abre la vista.** En **Suscripciones**, pulsa "Recuperación".

2. **Elige el período.** En **Primer fallo en**, elige **Últimos 3 meses**, **Últimos 6 meses** o **Últimos 12 meses**.

3. **Lee los indicadores.** Verás **Ciclos con fallo**, **Tasa de recuperación**, **Monto recuperado** y **En curso**. Pasa el ratón por encima para ver cómo se calcula cada uno. Si es tu primera vez, abre **¿Qué es esta vista?** para leer la explicación y dónde actuar.
   <!-- captura pendiente: como-ver-la-recuperacion-de-cobros-fallidos-01 — vista Recuperación de cobros fallidos con Primer fallo en, los cuatro indicadores y el gráfico Resultado por mes del primer fallo -->

4. **Revisa el detalle.** El gráfico **Resultado por mes del primer fallo** (puedes pulsar "Ver como tabla" o "Ver como gráfico") y las tablas **Por pasarela de pago** y **Por motivo de rechazo** muestran cada ciclo según su resultado: *Recuperado por reintento*, *Recuperado por cambio de medio de pago*, *Recuperado por otro medio*, *Cancelado*, *Perdido* o *En curso*.

5. **Actúa sobre las suscripciones.** Haz clic en una fila, una cifra o una barra. Se abre la ventana **Ciclos con fallo** con la suscripción, el donante, el primer rechazo, el motivo, la pasarela, el resultado y el monto fallido. Haz clic en una suscripción para abrirla en una pestaña nueva y gestionarla: reintentar el cobro, enviar el enlace de tarjeta, cambiar la forma de pago o cancelarla.
   <!-- captura pendiente: como-ver-la-recuperacion-de-cobros-fallidos-02 — ventana Ciclos con fallo con las columnas Suscripción, Donante, Primer rechazo, Motivo de rechazo, Pasarela, Resultado y Monto fallido -->

> **Ten en cuenta:** los meses recientes aún pueden cambiar: un ciclo se reclasifica si después se cobra o se cancela.

## Cómo usar el riesgo de churn

AFRUS calcula cada semana un nivel de riesgo de abandono para tus suscripciones, para que puedas actuar antes de perder al donante. Se calcula cada lunes con reglas: cobros fallidos, monto rebajado, suspensiones, captación cara a cara reciente, correos sin abrir y tarjeta por vencer.

1. **Mira la columna "Riesgo".** En la lista de **Suscripciones**, la columna **Riesgo** muestra **Alto**, **Medio** o **Bajo** (o **Sin puntaje** si aún no tiene). Puedes ordenar la lista por esa columna.

2. **Filtra las suscripciones en riesgo.** Usa los filtros **Nivel de riesgo** y **Motivo de riesgo** (por ejemplo, **Cobros fallidos**, **Monto rebajado**, **Suspendida o reanudada**, **Captación cara a cara reciente**, **No abre emails** o **Tarjeta por vencer**).

3. **Revisa el motivo en el detalle.** Abre la suscripción: la tarjeta **Riesgo de abandono** muestra los puntos de la semana, las señales detectadas (por ejemplo, *"La tarjeta vence …"*) y las **Semanas anteriores**.
   <!-- captura pendiente: como-usar-el-riesgo-de-churn-01 — tarjeta Riesgo de abandono en el detalle de una suscripción con puntos, señales y Semanas anteriores -->

4. **Actúa.** Según el motivo, por ejemplo: envía el enlace de tarjeta si la tarjeta está por vencer, o contacta al donante si dejó de abrir tus correos.

> **Ten en cuenta:** la columna y los filtros aparecen cuando tu organización ya tiene puntajes calculados. Una suscripción nueva puede mostrar *"Todavía no tiene puntaje."*

## Qué muestran los KPIs de donantes mensuales

La pantalla **KPIs de donantes mensuales** muestra el churn, la retención y el valor de vida de tus donantes mensuales, junto a una referencia de mercado cuando existe una comparable. Ábrela en **Suscripciones** con el botón "KPIs de donantes mensuales" y elige el **Período**: **Últimos 12 meses**, **Últimos 24 meses** o **Últimos 36 meses**.

- **Indicadores principales:** **Churn mensual, primer año**, **Churn mensual, todos los donantes**, **Perdidos por problemas de pago** y **Vida media (meses)**.
- **Retención por meses desde el alta** y **Retención por mes de alta:** qué proporción de tus donantes sigue donando N meses después de empezar.
- **Churn mensual:** activos al empezar cada mes, perdidos y la tasa resultante.
- **Por qué se perdieron donantes:** canceladas por el donante o la organización, problemas de pago o sin clasificar.
- **Valor de vida de los donantes perdidos**, **Retención por canal (fuente UTM)** y **Retención por medio de pago**.

Abre **¿Qué es esta vista?** para leer cómo se calcula cada cifra y dónde actuar. Cada tabla y gráfico tiene una explicación al pasar el ratón.
<!-- captura pendiente: kpis-de-donantes-mensuales-01 — pantalla KPIs de donantes mensuales con Período, los cuatro indicadores y la curva de retención con la referencia -->

> **Ten en cuenta:**
> - La única referencia externa es la curva de retención de M+R, de programas de EE. UU. No hay una referencia publicada para América Latina; las demás cifras se comparan con tu propio historial.
> - El "churn" de esta pantalla es una tasa de donantes perdidos (suscripciones canceladas o en churn). No es lo mismo que el estado **Churn** de una suscripción.

---

## Cada cuánto se cobran las recurrencias

Depende de la pasarela de pago de cada suscripción:

| Caso | Quién decide la fecha | Qué sabemos |
|---|---|---|
| Pasarelas que cobran por su cuenta (Stripe, PayU, Pagar.me) | La pasarela | La pasarela decide cuándo cobra, no AFRUS |
| Recurrent Payments | La pasarela | El día de cobro depende del día en que el donante pagó y se va adelantando, hasta posiblemente llegar al primer día del mes |
| Suscripciones que cobra el motor de AFRUS | AFRUS | Puedes elegir el día de cobro con "Modificar" (ver "Cómo cambiar la fecha de cobro") |

Además, en **Configuración > Pagos > Servicio de recurrencia** (pantalla **Configuración del Motor de Recurrencia**) tu organización elige el **Modo mejorado** (Standard, Charities o Manual), el **Modo de reintento** y cuántos ciclos seguidos pueden fallar antes de que una suscripción pase a **Churn**. La pantalla indica: *"Los cambios se aplicarán a los próximos ciclos de cobro."* Con el modo **Manual**, el motor no crea ni reintenta cobros: alguien de tu organización crea el cobro de cada mes (ver "Cómo cobrar el mes de una suscripción en modo manual"). Más detalles en la [guía de Servicio de recurrencia](../configuracion/servicio-de-recurrencia-guide.md).

**Frecuencias.** La periodicidad ya no se configura en el Servicio de recurrencia: cada suscripción se cobra con la frecuencia que el donante eligió en el formulario (mensual, trimestral, semestral o anual). Las trimestrales, semestrales y anuales se cobran el mismo día cada 3, 6 o 12 meses; si ese día no existe en el mes, se usa el último día del mes. Si un cobro falla, los reintentos quedan dentro de ese ciclo.

> **Reintentos y churn:**
> - **Recurrent Payments:** se hacen de 7 a 10 intentos de cobro al mes y se cobra de forma mensual, sin límite, hasta que tu organización cancele la suscripción.
> - **Suscripciones que cobra el motor de AFRUS:** por defecto se hacen hasta 4 reintentos en cada ciclo de cobro (sin contar el cobro original). Si el ciclo termina sin un cobro exitoso, el mes queda impago (la suscripción aparece como **Lapsed**) y el motor sigue con el ciclo siguiente. Si fallan 12 ciclos seguidos (valor por defecto; tu organización puede elegir entre 1 y 36), la suscripción pasa a **Churn**: ya no se cobra y solo vuelve si el donante cambia su medio de pago. Un cobro exitoso reinicia la cuenta. Puedes ajustar los reintentos y los ciclos en **Configuración > Pagos > Servicio de recurrencia**.
> - El paso automático a **Churn** depende de que esté activado para tu organización; mientras no lo esté, AFRUS no cambia el estado de la suscripción. Si tienes dudas, consulta a tu CSM.

## Estados de una suscripción

| Estado (columna **Estado**) | Qué significa |
|---|---|
| **Activa** | Se cobra normalmente. Si tiene una cuota impaga, también la verás con la marca **Lapsed** |
| **Pendiente** | Espera su primer cobro, la confirmación del donante (por ejemplo, Pix) o una revisión. También se muestra así cualquier estado que la pantalla no reconoce |
| **Rechazado** | Su cobro fue rechazado o falló |
| **Bloqueado** | Al pasar el ratón: *"Detenido por las reglas de seguridad o rechazado manualmente; no se intentó el cobro."* |
| **Cancelada** | Cancelada por el donante o por la organización |
| **Prenotificada** | Espera la aceptación del pagador; no se puede modificar |
| **Pendiente de confirmación** | Espera una confirmación antes del cobro |
| **Revisión pendiente** | Hay datos del pagador por corregir (ver abajo) |
| **Suspendida** | En pausa (ver "Cómo pausar una donación") |
| **Expirada** | Expirada o caducada |
| **Churn** | Ya no se puede cobrar; solo vuelve si el donante cambia su medio de pago (ver "Cómo enviar al donante el enlace para actualizar su tarjeta") |
| **Fraude** | Marcada como fraude; no aparece en la lista |

**Lapsed** no es un estado sino una marca: la verás en el filtro **Lapsed** y en la sección **Status & stats** del detalle de las suscripciones activas con al menos una cuota impaga. Sale de lapsed con el próximo cobro exitoso.

**Revisión pendiente:** junto al estado aparece un lápiz. Haz clic, completa **Número de documento**, **Tipo de documento**, **Número de cuenta**, **Banco**, **Tipo de cuenta** y **Monto** en **Editar datos del pagador**, y pulsa "Guardar y reenviar". Verás *"Datos del pagador actualizados y reenvío iniciado"*.

## Preguntas frecuentes

**¿Por qué no encuentro una suscripción que sé que existe?**
Revisa el rango de fechas: filtra por la fecha de creación de la suscripción. Prueba con **ALL**. Recuerda también que las suscripciones en **Fraude** no aparecen en la lista.

**¿Dónde veo los cobros de cada mes?**
En **Transacciones**, o en la tabla **Historico** del detalle de la suscripción.

**¿Cuál es la diferencia entre Historial e Historico?**
El **Historico** es la tabla de cobros de la suscripción (y desde donde generas un boleto). El **Historial** es la lista de todo lo que pasó: cobros, reintentos, cambios, pausas y envíos de enlaces.

**¿Por qué mi suscripción está en Churn y cómo la recupero?**
Pasó a **Churn** porque ya no se puede cobrar, por ejemplo después de muchos ciclos seguidos sin cobro. Solo vuelve si el donante cambia su medio de pago: envíale el enlace de tarjeta (ver "Cómo enviar al donante el enlace para actualizar su tarjeta") o cambia su forma de pago.

**¿El enlace de tarjeta caduca?**
Sí. Vence a las 72 horas y sirve para una sola actualización. Cada enlace nuevo, enviado o copiado, anula el anterior.

**¿Puedo mandar el enlace de tarjeta por WhatsApp?**
Sí. Usa "Copiar enlace de tarjeta" y luego "Abrir en WhatsApp" o pega el enlace en el chat. AFRUS solo lo envía directamente por correo.

**¿Puedo cambiar el monto de un solo mes?**
Sí. Usa "Monto del próximo cobro" en el detalle, o "Montos especiales" para muchas suscripciones a la vez. Después de ese cobro vuelve el monto habitual.

**¿Puedo cancelar al final del período?**
No. La cancelación desde AFRUS es siempre inmediata.

**¿Puedo reactivar una suscripción cancelada?**
No. El donante tendrá que crear una nueva donación recurrente. Si el donante solo quiere parar unos meses, mejor pausa la donación (ver "Cómo pausar una donación").

**¿Por qué no veo el botón para reintentar un cobro?**
Está en el detalle de la suscripción, no en el de la persona. Si aparece en gris, pasa el ratón por encima para ver el motivo.

**¿Puedo enviar los boletos de varios donantes a la vez?**
No. Cada boleto se genera desde su propia suscripción.

**¿Cómo sé si un mes ya tiene boleto?**
En el menú de la fila del **Historico**, en lugar de **Generar boleto** verás la opción para ver el boleto. No crees otro.

---

> **[Volver al índice de la sección](./README.md)** · **[Volver al índice general](../README.md)**

*Última actualización: 2026-12-21*
