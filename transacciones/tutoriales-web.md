# Transacciones — tutoriales web (afrus.ai/howto)

Un bloque por tutorial, listo para pegar. Orden: español, inglés, portugués.

## Español

```text
=== TUTORIAL ===
Idioma: es
Título: Qué son las Transacciones en AFRUS
Slug: que-son-las-transacciones
Categoría: Transacciones
Resumen: Aprende qué es el módulo Transacciones: la lista de todos los pagos de tu organización, únicos y recurrentes.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: para-que-sirven-las-transacciones, como-crear-un-agradecimiento-con-ia-desde-transacciones, como-reembolsar-una-donacion, como-marcar-como-fraude-una-transaccion, como-descargar-un-grupo-de-transacciones, como-filtrar-un-grupo-de-transacciones, como-saber-la-razon-del-fallo-de-una-transaccion, diferencia-entre-unica-y-cargo, como-reenviar-la-clave-pix-de-una-donacion-pendiente, como-confirmar-o-rechazar-una-transaccion-pendiente, como-reenviar-una-transaccion-a-salesforce
--- CUERPO (HTML) ---
<p><strong>Transacciones es la lista de todos los pagos de tu organización.</strong> Aquí ves las donaciones únicas y cada cobro de las donaciones recurrentes, con su estado, monto, pasarela, método de pago, campaña y widget de origen.</p>
<p>Las suscripciones en sí no están aquí: se ven en <strong>Suscripciones</strong>. En Transacciones aparece cada pago que una suscripción genera.</p>
<h2>Dónde lo encuentras</h2>
<p>En el menú lateral, <strong>Transacciones</strong>. Por defecto la lista muestra el mes en curso (<strong>MTD</strong>) y se actualiza al abrir la pantalla o cambiar un filtro.</p>
<h2>Estados más comunes</h2>
<ul>
<li><strong>Exitoso:</strong> el pago se completó.</li>
<li><strong>Pendiente:</strong> el pago aún no se confirma.</li>
<li><strong>Pendiente de confirmación:</strong> tu equipo debe confirmarlo o rechazarlo.</li>
<li><strong>Fallido</strong> / <strong>Rechazada:</strong> el pago no se completó.</li>
<li><strong>Reembolsado:</strong> el pago se devolvió al donante.</li>
</ul>
<p>Las transacciones marcadas como fraude no aparecen aquí: se ven en <strong>Follow up &gt; Radar - monitor de fraude</strong>. Los contracargos tampoco: se ven con el estado <strong>Contracargo</strong> en la pestaña <strong>Transacciones</strong> del perfil de la persona y en el buscador.</p>
<h2>Qué ves en el detalle</h2>
<p>Al abrir una transacción ves sus datos y, según el caso, la tarjeta <strong>CYC</strong> (<strong>Donación</strong>, <strong>Costo cubierto</strong> y <strong>Total cobrado</strong>) si el donante cubrió el costo, el panel <strong>Clave Pix</strong> en los pagos con Pix, la respuesta de la pasarela y los botones de acciones, como "Reembolsar" o "Reenviar a Salesforce".</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Para qué sirven las Transacciones
Slug: para-que-sirven-las-transacciones
Categoría: Transacciones
Resumen: Aprende para qué sirve el módulo Transacciones: buscar pagos, reembolsar, limpiar fraude, exportar y agradecer con IA.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-transacciones, como-reembolsar-una-donacion, como-descargar-un-grupo-de-transacciones, como-filtrar-un-grupo-de-transacciones
--- CUERPO (HTML) ---
<p>El módulo Transacciones te permite:</p>
<ul>
<li><strong>Encontrar cualquier pago.</strong> Busca por nombre, documento, correo, teléfono o ID y abre su detalle, incluida la respuesta de la pasarela cuando un pago falla.</li>
<li><strong>Reembolsar donaciones.</strong> Devuelve donaciones exitosas en las pasarelas que lo permiten.</li>
<li><strong>Limpiar el fraude.</strong> Marca pagos fraudulentos para sacarlos de la lista y de tu base.</li>
<li><strong>Exportar a Excel.</strong> Descarga las transacciones que elijas o todas las que coinciden con tus filtros.</li>
<li><strong>Agradecer con IA.</strong> Envía al donante un correo de agradecimiento redactado con IA.</li>
<li><strong>Mantener Salesforce al día.</strong> Revisa en la columna <strong>Salesforce</strong> qué transacciones llegaron y cuáles fallaron, y reenvía las que no llegaron, si tu organización tiene esa integración.</li>
</ul>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo crear un agradecimiento con IA desde Transacciones
Slug: como-crear-un-agradecimiento-con-ia-desde-transacciones
Categoría: Transacciones
Resumen: Aprende a enviar a un donante un correo de agradecimiento redactado con IA desde una transacción exitosa.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-transacciones, como-reembolsar-una-donacion, como-saber-la-razon-del-fallo-de-una-transaccion
--- CUERPO (HTML) ---
<h2>Antes de empezar</h2>
<ul>
<li>La transacción debe estar en estado <strong>Exitoso</strong>.</li>
<li>Tu organización debe tener activo el <strong>Business profile</strong>; si no, la opción no aparece.</li>
<li>Necesitas al menos un usuario con firma en <strong>AI &gt; Firmas de usuarios</strong>. Solo esos usuarios aparecen como remitentes.</li>
</ul>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre el agradecimiento.</strong> En <strong>Transacciones</strong>, abre el menú de tres puntos de la fila y elige <strong>Agradecimiento personalizado IA</strong> (o usa el botón con destellos junto al estado <strong>Exitoso</strong>).</li>
<li><strong>Elige el remitente.</strong> Selecciona un usuario y pulsa "Continuar". El correo sale desde la dirección de su firma.</li>
<li><strong>Espera el borrador.</strong> Verás <em>AI preparando tu mensaje</em>.</li>
<li><strong>Revisa y edita.</strong> Ajusta <strong>Asunto</strong> (máx. 128 caracteres) y <strong>Cuerpo del correo</strong> (máx. 1600). "Regenerar" pide otra versión.</li>
<li><strong>Envía.</strong> Pulsa "Enviar mensaje".</li>
</ol>
<p>Verás <em>"El agradecimiento se ha enviado correctamente"</em>. El correo llega al email de la persona de esa transacción.</p>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Puedo usar Merge tags?</strong> Por ahora no: las variables se envían como texto literal. Escribe el nombre y los datos directamente.</p>
<p><strong>¿Se puede deshacer?</strong> No. Una vez enviado, el correo ya está en la bandeja del donante.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo reembolsar una donación
Slug: como-reembolsar-una-donacion
Categoría: Transacciones
Resumen: Aprende a reembolsar una donación exitosa desde Transacciones y qué pasa después.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-transacciones, como-crear-un-agradecimiento-con-ia-desde-transacciones, como-marcar-como-fraude-una-transaccion, como-saber-la-razon-del-fallo-de-una-transaccion
--- CUERPO (HTML) ---
<h2>Antes de empezar</h2>
<ul>
<li>La transacción debe estar en estado <strong>Exitoso</strong>.</li>
<li>Su pasarela debe permitir reembolsos desde AFRUS; si no, la opción <strong>Reembolsar</strong> no aparece.</li>
<li>Tu usuario necesita permiso para operaciones bancarias con transacciones. Si el reembolso falla por eso, pide a un administrador que lo haga.</li>
</ul>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre el menú de la fila.</strong> En <strong>Transacciones</strong>, abre el menú de tres puntos y elige <strong>Reembolsar</strong>. También puedes hacerlo desde el detalle de la transacción, con el botón "Reembolsar".</li>
<li><strong>Confirma.</strong> En <strong>Reembolsar Cargo</strong> (o <strong>Reembolsar transacción</strong>, desde el detalle de una donación única), pulsa "Confirmar".</li>
</ol>
<p>Verás <em>"Reembolsado con éxito."</em> y la transacción pasará a <strong>Reembolsado</strong>. Si tenía un certificado de donación vigente, se anula.</p>
<p>En un Pix de <strong>Pagar.me v5</strong> verás <em>"Reembolso solicitado. La pasarela lo está procesando; la transacción se marcará como reembolsada cuando lo confirme."</em> Reembolsa los Pix desde el detalle de la transacción: desde la lista, por ahora el aviso dice "Reembolsado con éxito." aunque la pasarela aún esté procesando.</p>
<h2>Si el reembolso no se hace</h2>
<ul>
<li><em>"Este método de pago no se puede reembolsar desde Afrus con esta pasarela."</em> o <em>"Esta pasarela todavía no permite reembolsos desde Afrus."</em>: haz el reembolso directamente en la pasarela.</li>
<li><em>"Esta transacción ya fue reembolsada."</em> o <em>"No queda importe por reembolsar…"</em>: el reembolso ya existe o está en proceso.</li>
<li><em>"Ya hay un reembolso en curso…"</em> o <em>"No pudimos confirmar el reembolso…"</em>: espera unos minutos y revisa el estado antes de volver a intentarlo.</li>
<li><em>"La pasarela rechazó el reembolso…"</em>: revisa el motivo en tu cuenta de la pasarela (por ejemplo, saldo insuficiente) y vuelve a intentarlo.</li>
<li><em>"No tienes permiso para reembolsar transacciones."</em>: pide a un administrador que lo haga.</li>
<li><em>"AvalPay solo permite reembolsos dentro de las 24 horas posteriores al cobro."</em>: gestiona la devolución directamente con AvalPay.</li>
</ul>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Puedo reembolsar solo una parte?</strong> No. Siempre se reembolsa el monto completo.</p>
<p><strong>¿Puedo reembolsar un Pix o un boleto?</strong> Un Pix cobrado con Pagar.me v5, sí: queda como solicitado y pasa a <strong>Reembolsado</strong> cuando la pasarela lo confirma. Si la pasarela de un pago no lo permite, verás <em>"Este método de pago no se puede reembolsar desde Afrus con esta pasarela."</em> y tendrás que hacerlo en la pasarela.</p>
<p><strong>¿Cuánto tarda el dinero en llegar al donante?</strong> Depende del banco. Algunos hacen la devolución en 3 días y otros pueden tardar hasta 30 días hábiles.</p>
<p><strong>¿Hasta cuándo puedo reembolsar?</strong> Desde AFRUS, hasta 24 horas después del cobro. Si ya pasó ese tiempo, escribe a tu proveedor de la pasarela de pagos. Si usas la pasarela de pagos de AFRUS, escribe a soportepagos@afrus.ai y el equipo de AFRUS hará la devolución.</p>
<p><strong>¿Reembolsar cancela la suscripción?</strong> No. Si quieres detener los cobros futuros, cancela la suscripción directamente en <strong>Suscripciones</strong>.</p>
<p><strong>¿Se puede deshacer?</strong> No. El dinero se devuelve en la pasarela y no hay opción para revertirlo.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo marcar como fraude una transacción
Slug: como-marcar-como-fraude-una-transaccion
Categoría: Transacciones
Resumen: Aprende a marcar transacciones como fraude, qué pasa con ellas y con los donantes asociados.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-transacciones, como-reembolsar-una-donacion, como-filtrar-un-grupo-de-transacciones
--- CUERPO (HTML) ---
<p><strong>Importante:</strong> al marcar una transacción como fraude, las personas asociadas se eliminan de tu base, aunque tengan otras donaciones legítimas. Revisa bien antes de confirmar.</p>
<h2>Paso a paso</h2>
<ol>
<li><strong>Selecciona las transacciones.</strong> En <strong>Transacciones</strong>, marca la casilla de una o varias filas de la página.</li>
<li><strong>Elige la acción.</strong> Pulsa "Acciones transacciones" y elige <strong>Marcar como Fraude</strong>.</li>
<li><strong>Confirma.</strong> Lee el aviso y pulsa "Confirmar".</li>
</ol>
<p>Las transacciones pasan a <strong>Fraude</strong>, desaparecen de la lista y aparecen en <strong>Follow up &gt; Radar - monitor de fraude</strong>.</p>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Devuelve el dinero o cancela la suscripción?</strong> No. Solo cambia el estado en AFRUS. Si necesitas devolver el pago, reembólsalo antes.</p>
<p><strong>¿Puedo marcar toda la base de una vez?</strong> No. Solo se marcan las filas seleccionadas en la página actual.</p>
<p><strong>¿Se puede deshacer?</strong> No. No hay opción para revertirlo.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo descargar un grupo de transacciones
Slug: como-descargar-un-grupo-de-transacciones
Categoría: Transacciones
Resumen: Aprende a exportar a Excel las transacciones que elijas o todas las que coinciden con tus filtros.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-transacciones, como-filtrar-un-grupo-de-transacciones, diferencia-entre-unica-y-cargo
--- CUERPO (HTML) ---
<h2>Paso a paso</h2>
<ol>
<li><strong>Filtra lo que necesitas.</strong> Ajusta fechas, búsqueda y filtros.</li>
<li><strong>Selecciona.</strong> Marca las filas que quieres, o marca la casilla del encabezado y pulsa "Seleccionar las N transacciones de la base." para exportar todo lo filtrado.</li>
<li><strong>Exporta.</strong> Pulsa "Acciones transacciones" y elige <strong>Exportar</strong>.</li>
<li><strong>Confirma.</strong> En <strong>Descargas</strong>, elige <strong>Tipo de archivo</strong> y pulsa "Confirmar". La exportación puede tardar unos minutos.</li>
<li><strong>Descarga el archivo.</strong> Entra a <strong>Data &gt; Descargas</strong>.</li>
</ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿En qué formato llega?</strong> Siempre en Excel (.xlsx), aunque elijas CSV.</p>
<p><strong>¿Se aplica el filtro CYC?</strong> No al exportar toda la base. Si lo necesitas, filtra con CYC en pantalla y marca las filas una por una.</p>
<p><strong>¿Puedo exportar toda la base con el filtro Salesforce?</strong> No. Con ese filtro activo, <strong>Exportar</strong> queda desactivada para toda la base: selecciona las filas de la página que necesitas y exporta esas.</p>
<p><strong>¿Cuánto tiempo está disponible el archivo?</strong> Hasta 7 días después de generado.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo filtrar un grupo de transacciones
Slug: como-filtrar-un-grupo-de-transacciones
Categoría: Transacciones
Resumen: Aprende a filtrar transacciones por fecha, tipo, estado, pasarela, monto, campaña, widget, Salesforce y más.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-transacciones, como-descargar-un-grupo-de-transacciones, diferencia-entre-unica-y-cargo
--- CUERPO (HTML) ---
<h2>Paso a paso</h2>
<ol>
<li><strong>Elige el periodo.</strong> En la barra de fechas, pulsa <strong>1W</strong>, <strong>4W</strong>, <strong>1Y</strong>, <strong>MTD</strong>, <strong>QTD</strong>, <strong>YTD</strong>, <strong>ALL</strong> o <strong>PERSONALIZADO</strong>. Se aplica sobre la <strong>Fecha inicial</strong>, en tu zona horaria.</li>
<li><strong>Busca (opcional).</strong> Usa <strong>Buscar por</strong> con nombre, documento, correo, teléfono o ID de transacción.</li>
<li><strong>Aplica filtros.</strong> En la fila con el icono de embudo: <strong>Tipo</strong>, <strong>Tipo de origen</strong>, <strong>Estados</strong>, <strong>Pasarela de pago</strong>, <strong>Metodo de pago</strong>, <strong>Valor</strong>, <strong>Campaña</strong>, <strong>Widgets</strong>, <strong>CYC</strong>, <strong>Captador</strong> (incluye <strong>Sin captador</strong>; solo aparece si tu organización tiene captadores en su lista) y <strong>Salesforce</strong> (<strong>Éxito</strong> / <strong>Error</strong>; solo aparece si tu organización envía sus donaciones a Salesforce).</li>
<li><strong>Limpia cuando quieras.</strong> "Reset" quita todos los filtros. Para quitar uno solo, ábrelo y pulsa "Restablecer".</li>
</ol>
<p>La tabla y los totales se recalculan, y puedes compartir el enlace de la página con los mismos filtros: al abrirlo, la lista se muestra ya filtrada.</p>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Puedo ver únicas y cargos a la vez?</strong> Sí, dejando <strong>Tipo</strong> sin seleccionar. Si marcas ambos, solo se muestran las únicas.</p>
<p><strong>¿En qué moneda compara Valor?</strong> En la moneda de tu organización, con el monto convertido.</p>
<p><strong>¿Cómo llego a las columnas de la derecha?</strong> Usa la barra de desplazamiento horizontal de arriba de la tabla: se mueve junto con la de abajo.</p>
<p><strong>¿Qué significa la columna Salesforce?</strong> Indica qué pasó la última vez que AFRUS envió la transacción a Salesforce: <strong>Éxito</strong> (llegó), <strong>Error</strong> (el último envío falló y puedes reenviarla) o <strong>-</strong> (aún no se ha enviado). La columna y el filtro solo aparecen si tu organización tiene la integración con Salesforce para donaciones.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo saber la razón del fallo de una transacción
Slug: como-saber-la-razon-del-fallo-de-una-transaccion
Categoría: Transacciones
Resumen: Aprende a ver por qué falló un pago: la explicación con IA y la respuesta original de la pasarela.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-transacciones, como-reembolsar-una-donacion, como-filtrar-un-grupo-de-transacciones
--- CUERPO (HTML) ---
<p>La lista no tiene columna de motivo: la razón se ve en el detalle de la transacción.</p>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre el detalle.</strong> En una transacción <strong>Fallido</strong> o <strong>Rechazada</strong>, elige <strong>Detalles</strong> en el menú de tres puntos o haz clic en el <strong>ID</strong>.</li>
<li><strong>Lee la explicación con IA.</strong> La tarjeta <strong>Resultado de suscripción</strong> explica en lenguaje claro lo que respondió la pasarela. Requiere tener activo el <strong>Business profile</strong>.</li>
<li><strong>Consulta la respuesta original.</strong> En <strong>Respuesta</strong> &gt; <strong>Respuesta Gateway</strong> está el código o mensaje de rechazo.</li>
</ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Qué significa la etiqueta Cacheado?</strong> Que el análisis se generó la primera vez que abriste el detalle y ahora se reutiliza.</p>
<p><strong>¿Por qué no veo análisis?</strong> Si el pago no tiene respuesta de la pasarela, no hay análisis.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Diferencia entre Única y Cargo en Transacciones
Slug: diferencia-entre-unica-y-cargo
Categoría: Transacciones
Resumen: Aprende qué significan Única y Cargo en Transacciones y dónde ver las suscripciones.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-transacciones, para-que-sirven-las-transacciones, como-filtrar-un-grupo-de-transacciones
--- CUERPO (HTML) ---
<p>La columna <strong>Tipo de frecuencia</strong> y el filtro <strong>Tipo</strong> distinguen dos clases de pago:</p>
<ul>
<li><strong>Única</strong> (filtro <strong>Unicas</strong>): una donación de un solo pago. No viene de una suscripción.</li>
<li><strong>Cargo</strong> (filtro <strong>Cargos</strong>): un cobro de una donación recurrente. Cada mes o ciclo de la suscripción genera un cargo nuevo.</li>
</ul>
<p>La suscripción en sí (el registro <strong>Recurrente</strong>) no aparece en esta lista: se ve en <strong>Suscripciones</strong>.</p>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Cómo veo solo los cobros recurrentes?</strong> En el filtro <strong>Tipo</strong>, elige solo <strong>Cargos</strong>.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo reenviar la clave Pix de una donación pendiente
Slug: como-reenviar-la-clave-pix-de-una-donacion-pendiente
Categoría: Transacciones
Resumen: Aprende a copiar o reenviar al donante la clave Pix de una donación que sigue pendiente.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-transacciones, como-filtrar-un-grupo-de-transacciones, como-reembolsar-una-donacion
--- CUERPO (HTML) ---
<p><strong>Solo para organizaciones en Brasil:</strong> Pix es un medio de pago de Brasil, así que esta opción aplica solo a organizaciones que operan en ese país.</p>
<p>Si un donante perdió el código QR o la clave de un Pix pendiente, puedes reenviársela desde el detalle de la transacción.</p>
<h2>Paso a paso</h2>
<ol>
<li><strong>Busca la donación.</strong> En <strong>Transacciones</strong>, filtra por <strong>Metodo de pago</strong> Pix y <strong>Estados</strong> pendiente, con el rango de fechas en <strong>ALL</strong>.</li>
<li><strong>Abre la transacción.</strong> Haz clic en el <strong>ID</strong> y busca el panel de la clave Pix.</li>
<li><strong>Revisa el estado de la clave.</strong> Si muestra la clave con su fecha de validez, puedes copiarla o enviarla. La fecha se muestra siempre en hora de São Paulo, con la zona indicada (por ejemplo, GMT-3). Si está <strong>Vencida</strong> o no hay clave guardada, no se puede reenviar.</li>
<li><strong>Envía la clave al donante.</strong> Se abre la ventana de mensaje con la clave ya escrita. Envíala por correo o, si tu organización tiene WhatsApp conectado y una plantilla aprobada, por WhatsApp.</li>
</ol>
<p>El envío queda registrado en la pestaña <strong>Eventos</strong> de la persona.</p>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Qué hago si no hay clave guardada o venció?</strong> Crea un Pix nuevo con "Nueva transacción" en el perfil de la persona o envíale el enlace de tu página de donación.</p>
<p><strong>¿Y si el donante es mensual?</strong> Mejor genera un boleto para el mes desde la suscripción, para que el mes no cuente dos veces.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo confirmar o rechazar una transacción pendiente
Slug: como-confirmar-o-rechazar-una-transaccion-pendiente
Categoría: Transacciones
Resumen: Aprende a confirmar o rechazar una transacción en Pendiente de confirmación y qué hacer si no se puede confirmar.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-transacciones, como-reembolsar-una-donacion, como-saber-la-razon-del-fallo-de-una-transaccion, como-filtrar-un-grupo-de-transacciones
--- CUERPO (HTML) ---
<p>Algunas transacciones quedan en <strong>Pendiente de confirmación</strong>: tu equipo decide si se cobran o no.</p>
<h2>Paso a paso</h2>
<ol>
<li><strong>Busca la transacción.</strong> En <strong>Transacciones</strong>, busca las que tienen el estado <strong>Pendiente de confirmación</strong>. Puedes usar el filtro <strong>Estados</strong>.</li>
<li><strong>Elige la acción.</strong> Abre el menú de tres puntos al inicio de la fila y elige <strong>Confirmar transacción</strong> o <strong>Rechazar transacción</strong>. Las mismas opciones están en el detalle de la transacción.</li>
<li><strong>Confirma.</strong> El diálogo muestra el ID de la transacción. Revisa que sea la correcta y acepta.</li>
</ol>
<p>Verás <em>"Transacción confirmada con éxito."</em> o <em>"Transacción rechazada con éxito."</em>.</p>
<h2>Si no se puede confirmar</h2>
<ul>
<li><em>"Esta transacción no tiene una tarjeta guardada y no se puede cobrar. Recházala."</em> o <em>"Esta transacción no tiene datos de pago y no se puede cobrar. Recházala."</em>: recházala con <strong>Rechazar transacción</strong>.</li>
<li><em>"La pasarela rechazó el cobro y la transacción quedó como fallida."</em>: revisa el motivo en el detalle de la transacción.</li>
<li><em>"Esta transacción ya no está pendiente de confirmación."</em>: alguien de tu equipo ya la confirmó o la rechazó. Actualiza la página.</li>
<li><em>"No se encontró la transacción."</em>: actualiza la página y vuelve a buscarla.</li>
</ul>
<p>Si estás en el detalle y el estado cambió, la página se recarga sola a los pocos segundos.</p>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Se puede deshacer?</strong> Confirmar hace el cobro al donante. Si te equivocas, puedes reembolsarlo después.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo reenviar una transacción a Salesforce
Slug: como-reenviar-una-transaccion-a-salesforce
Categoría: Transacciones
Resumen: Aprende a reenviar a Salesforce una donación que no llegó y a entender el resultado del reenvío.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-transacciones, como-saber-la-razon-del-fallo-de-una-transaccion, como-reembolsar-una-donacion, como-filtrar-un-grupo-de-transacciones
--- CUERPO (HTML) ---
<p>Úsalo cuando una donación no llegó a Salesforce, por ejemplo porque la integración tuvo un problema de credenciales que ya resolviste. Para encontrar las que fallaron, filtra la lista con <strong>Salesforce</strong> &gt; <strong>Error</strong>: la columna <strong>Salesforce</strong> muestra <strong>Error</strong> en cada una.</p>
<h2>Antes de empezar</h2>
<ul>
<li>Tu organización debe tener la integración con Salesforce configurada para donaciones.</li>
<li>Tu usuario necesita permiso para operaciones bancarias con transacciones. Si no ves el botón, pide ayuda a un administrador de tu organización o a tu CSM.</li>
</ul>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre el detalle.</strong> En <strong>Transacciones</strong>, haz clic en el <strong>ID</strong> de la transacción o elige <strong>Detalles</strong> en el menú de tres puntos.</li>
<li><strong>Pulsa "Reenviar a Salesforce".</strong> Está en la fila de botones de acciones, junto a "Reembolsar".</li>
<li><strong>Lee el aviso y confirma.</strong> En <strong>¿Reenviar a Salesforce?</strong> verás <em>"La transacción se enviará de nuevo a Salesforce. Si ya había llegado, se creará un segundo registro. ¿Deseas continuar?"</em>. Pulsa "Confirmar".</li>
<li><strong>Revisa el resultado.</strong> Si salió bien verás <strong>Enviada a Salesforce</strong> y el número del registro (<em>"Registro en Salesforce: …"</em>). Si no, verás <strong>No se pudo reenviar a Salesforce</strong> con el motivo y, cuando Salesforce responde, su código de error y los campos que fallaron.</li>
</ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Se puede deshacer?</strong> No. Si la transacción ya estaba en Salesforce, se crea un segundo registro que tendrás que borrar en Salesforce. Búscala allí antes de reenviar.</p>
<p><strong>¿Qué hago si dice que Salesforce tardó demasiado en responder?</strong> Revisa en Salesforce si el registro se creó. Reenvía solo si no está.</p>
<p><strong>¿Y si el error es de credenciales?</strong> Actualiza el usuario, la contraseña o el token de seguridad de la integración con Salesforce y vuelve a intentarlo.</p>
<p><strong>¿Y si dice "Salesforce no aceptó la transacción."?</strong> Revisa el código de error y los campos del resultado: suelen indicar un dato que falta o que Salesforce no acepta.</p>
=== FIN ===
```

## English

```text
=== TUTORIAL ===
Idioma: en
Título: What Transactions are in AFRUS
Slug: what-are-transactions
Categoría: Transacciones
Resumen: Learn what the Transactions module is: the list of every payment your organization receives, one-time and recurring.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-transactions-for, how-to-create-an-ai-thank-you-from-transactions, how-to-refund-a-donation, how-to-mark-a-transaction-as-fraud, how-to-download-a-group-of-transactions, how-to-filter-a-group-of-transactions, how-to-find-out-why-a-transaction-failed, difference-between-one-time-and-charge, how-to-resend-the-pix-key-of-a-pending-donation, how-to-confirm-or-reject-a-pending-transaction, how-to-resend-a-transaction-to-salesforce
--- CUERPO (HTML) ---
<p><em>Labels are shown as they appear in the Spanish version of the console.</em></p>
<p><strong>Transactions is the list of every payment your organization receives.</strong> Here you see one-time donations and each charge of recurring donations, with their status, amount, gateway, payment method, campaign and source widget.</p>
<p>Subscriptions themselves are not here: you see them in <strong>Suscripciones</strong> (Subscriptions). Transactions shows each payment a subscription generates.</p>
<h2>Where to find it</h2>
<p>In the side menu, <strong>Transacciones</strong>. By default the list shows the current month (<strong>MTD</strong>) and updates when you open the screen or change a filter.</p>
<h2>Most common statuses</h2>
<ul>
<li><strong>Exitoso</strong> (Successful): the payment went through.</li>
<li><strong>Pendiente</strong> (Pending): the payment is not confirmed yet.</li>
<li><strong>Pendiente de confirmación</strong> (Awaiting confirmation): your team must confirm or reject it.</li>
<li><strong>Fallido</strong> / <strong>Rechazada</strong> (Failed / Rejected): the payment did not go through.</li>
<li><strong>Reembolsado</strong> (Refunded): the payment was returned to the donor.</li>
</ul>
<p>Transactions marked as fraud don't appear here: they are in <strong>Follow up &gt; Radar - monitor de fraude</strong>. Chargebacks don't either: they are shown with <strong>Contracargo</strong> (Chargeback) status in the <strong>Transacciones</strong> tab of the person's profile and in the search.</p>
<h2>What you see in the details</h2>
<p>When you open a transaction you see its data and, depending on the case, the <strong>CYC</strong> card (<strong>Donación</strong> — Donation, <strong>Costo cubierto</strong> — Cost covered, <strong>Total cobrado</strong> — Total charged) if the donor covered the cost, the <strong>Clave Pix</strong> (Pix key) panel on Pix payments, the gateway's response and the action buttons, such as "Reembolsar" (Refund) or "Reenviar a Salesforce" (Resend to Salesforce).</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: What Transactions are for
Slug: what-are-transactions-for
Categoría: Transacciones
Resumen: Learn what the Transactions module is for: finding payments, refunding, cleaning up fraud, exporting and AI thank-yous.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-transactions, how-to-refund-a-donation, how-to-download-a-group-of-transactions, how-to-filter-a-group-of-transactions
--- CUERPO (HTML) ---
<p><em>Labels are shown as they appear in the Spanish version of the console.</em></p>
<p>The Transactions module lets you:</p>
<ul>
<li><strong>Find any payment.</strong> Search by name, ID document, email, phone or ID and open its details, including the gateway's response when a payment fails.</li>
<li><strong>Refund donations.</strong> Return successful donations on gateways that allow it.</li>
<li><strong>Clean up fraud.</strong> Mark fraudulent payments to remove them from the list and your database.</li>
<li><strong>Export to Excel.</strong> Download the transactions you choose or all those matching your filters.</li>
<li><strong>Say thank you with AI.</strong> Send the donor a thank-you email written with AI.</li>
<li><strong>Keep Salesforce up to date.</strong> See in the <strong>Salesforce</strong> column which transactions reached Salesforce and which failed, and resend the ones that didn't arrive, if your organization has that integration.</li>
</ul>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to create an AI thank-you from Transactions
Slug: how-to-create-an-ai-thank-you-from-transactions
Categoría: Transacciones
Resumen: Learn how to send a donor a thank-you email written with AI from a successful transaction.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-transactions, how-to-refund-a-donation, how-to-find-out-why-a-transaction-failed
--- CUERPO (HTML) ---
<p><em>Labels are shown as they appear in the Spanish version of the console.</em></p>
<h2>Before you start</h2>
<ul>
<li>The transaction must be <strong>Exitoso</strong> (Successful).</li>
<li>Your organization needs an active <strong>Business profile</strong>; otherwise the option doesn't appear.</li>
<li>You need at least one user with a signature in <strong>AI &gt; Firmas de usuarios</strong> (User signatures). Only those users appear as senders.</li>
</ul>
<h2>Step by step</h2>
<ol>
<li><strong>Open the thank-you.</strong> In <strong>Transacciones</strong>, open the row's three-dot menu and choose <strong>Agradecimiento personalizado IA</strong> (AI personalized thank-you), or use the sparkle button next to <strong>Exitoso</strong>.</li>
<li><strong>Choose the sender.</strong> Select a user and click "Continuar" (Continue). The email is sent from their signature address.</li>
<li><strong>Wait for the draft.</strong> You will see <em>AI preparando tu mensaje</em> (AI preparing your message).</li>
<li><strong>Review and edit.</strong> Adjust <strong>Asunto</strong> (Subject, max. 128 characters) and <strong>Cuerpo del correo</strong> (Body, max. 1600). "Regenerar" (Regenerate) asks for another version.</li>
<li><strong>Send.</strong> Click "Enviar mensaje" (Send message).</li>
</ol>
<p>You will see <em>"El agradecimiento se ha enviado correctamente"</em> (The thank-you was sent successfully). The email goes to that transaction's person.</p>
<h2>Frequently asked questions</h2>
<p><strong>Can I use Merge tags?</strong> Not for now: variables are sent as literal text. Type the name and details directly.</p>
<p><strong>Can it be undone?</strong> No. Once sent, the email is in the donor's inbox.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to refund a donation
Slug: how-to-refund-a-donation
Categoría: Transacciones
Resumen: Learn how to refund a successful donation from Transactions and what happens next.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-transactions, how-to-create-an-ai-thank-you-from-transactions, how-to-mark-a-transaction-as-fraud, how-to-find-out-why-a-transaction-failed
--- CUERPO (HTML) ---
<p><em>Labels are shown as they appear in the Spanish version of the console.</em></p>
<h2>Before you start</h2>
<ul>
<li>The transaction must be <strong>Exitoso</strong> (Successful).</li>
<li>Its gateway must allow refunds from AFRUS; otherwise the <strong>Reembolsar</strong> (Refund) option doesn't appear.</li>
<li>Your user needs permission for banking operations on transactions. If the refund fails for that reason, ask an administrator to do it.</li>
</ul>
<h2>Step by step</h2>
<ol>
<li><strong>Open the row menu.</strong> In <strong>Transacciones</strong>, open the three-dot menu and choose <strong>Reembolsar</strong>. You can also do it from the transaction details, with the "Reembolsar" button.</li>
<li><strong>Confirm.</strong> In <strong>Reembolsar Cargo</strong> (Refund charge) — or <strong>Reembolsar transacción</strong> (Refund transaction) from the details of a one-time donation — click "Confirmar" (Confirm).</li>
</ol>
<p>You will see <em>"Reembolsado con éxito."</em> (Refunded successfully) and the transaction changes to <strong>Reembolsado</strong> (Refunded). If it had a valid donation certificate, it is voided.</p>
<p>On a <strong>Pagar.me v5</strong> Pix you will see <em>"Reembolso solicitado. La pasarela lo está procesando…"</em> (Refund requested. The gateway is processing it; the transaction will be marked as refunded once it confirms.) Refund Pix payments from the transaction details: from the list, for now the message says "Reembolsado con éxito." even if the gateway is still processing.</p>
<h2>If the refund doesn't go through</h2>
<ul>
<li><em>"Este método de pago no se puede reembolsar desde Afrus con esta pasarela."</em> (This payment method can't be refunded from Afrus with this gateway) or <em>"Esta pasarela todavía no permite reembolsos desde Afrus."</em> (This gateway doesn't support refunds from Afrus yet): make the refund directly at the gateway.</li>
<li><em>"Esta transacción ya fue reembolsada."</em> (already refunded) or <em>"No queda importe por reembolsar…"</em> (nothing left to refund): the refund already exists or is in progress.</li>
<li><em>"Ya hay un reembolso en curso…"</em> (a refund is in progress) or <em>"No pudimos confirmar el reembolso…"</em> (we could not confirm the refund): wait a few minutes and check the status before trying again.</li>
<li><em>"La pasarela rechazó el reembolso…"</em> (the gateway refused the refund): check the reason in your gateway account (for example, insufficient balance) and try again.</li>
<li><em>"No tienes permiso para reembolsar transacciones."</em> (no permission): ask an administrator to do it.</li>
<li><em>"AvalPay solo permite reembolsos dentro de las 24 horas posteriores al cobro."</em> (AvalPay only allows refunds within 24 hours): handle the refund directly with AvalPay.</li>
</ul>
<h2>Frequently asked questions</h2>
<p><strong>Can I refund only part of it?</strong> No. The full amount is always refunded.</p>
<p><strong>Can I refund a Pix or a boleto?</strong> A Pix charged through Pagar.me v5, yes: it is recorded as requested and changes to <strong>Reembolsado</strong> when the gateway confirms it. If a payment's gateway doesn't allow it, you will see <em>"Este método de pago no se puede reembolsar desde Afrus con esta pasarela."</em> and you'll have to do it at the gateway.</p>
<p><strong>How long does the money take to reach the donor?</strong> It depends on the bank. Some return it in 3 days and others can take up to 30 business days.</p>
<p><strong>How long do I have to refund?</strong> From AFRUS, up to 24 hours after the charge. After that, write to your payment gateway provider. If you use the AFRUS payment gateway, write to soportepagos@afrus.ai and the AFRUS team will make the refund.</p>
<p><strong>Does refunding cancel the subscription?</strong> No. If you want to stop future charges, cancel the subscription directly in <strong>Suscripciones</strong>.</p>
<p><strong>Can it be undone?</strong> No. The money is returned through the gateway and there is no option to reverse it.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to mark a transaction as fraud
Slug: how-to-mark-a-transaction-as-fraud
Categoría: Transacciones
Resumen: Learn how to mark transactions as fraud and what happens to them and to the linked donors.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-transactions, how-to-refund-a-donation, how-to-filter-a-group-of-transactions
--- CUERPO (HTML) ---
<p><em>Labels are shown as they appear in the Spanish version of the console.</em></p>
<p><strong>Important:</strong> when you mark a transaction as fraud, the linked people are deleted from your database, even if they have other legitimate donations. Check carefully before confirming.</p>
<h2>Step by step</h2>
<ol>
<li><strong>Select the transactions.</strong> In <strong>Transacciones</strong>, tick one or more rows on the page.</li>
<li><strong>Choose the action.</strong> Click "Acciones transacciones" (Transaction actions) and choose <strong>Marcar como Fraude</strong> (Mark as fraud).</li>
<li><strong>Confirm.</strong> Read the warning and click "Confirmar" (Confirm).</li>
</ol>
<p>The transactions change to <strong>Fraude</strong>, disappear from the list and appear in <strong>Follow up &gt; Radar - monitor de fraude</strong>.</p>
<h2>Frequently asked questions</h2>
<p><strong>Does it return the money or cancel the subscription?</strong> No. It only changes the status in AFRUS. If you need to return the payment, refund it first.</p>
<p><strong>Can I mark the whole database at once?</strong> No. Only the rows selected on the current page are marked.</p>
<p><strong>Can it be undone?</strong> No. There is no option to reverse it.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to download a group of transactions
Slug: how-to-download-a-group-of-transactions
Categoría: Transacciones
Resumen: Learn how to export to Excel the transactions you choose or all those matching your filters.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-transactions, how-to-filter-a-group-of-transactions, difference-between-one-time-and-charge
--- CUERPO (HTML) ---
<p><em>Labels are shown as they appear in the Spanish version of the console.</em></p>
<h2>Step by step</h2>
<ol>
<li><strong>Filter what you need.</strong> Set dates, search and filters.</li>
<li><strong>Select.</strong> Tick the rows you want, or tick the header box and click "Seleccionar las N transacciones de la base." (Select all N transactions) to export everything filtered.</li>
<li><strong>Export.</strong> Click "Acciones transacciones" and choose <strong>Exportar</strong> (Export).</li>
<li><strong>Confirm.</strong> In <strong>Descargas</strong> (Downloads), choose <strong>Tipo de archivo</strong> (File type) and click "Confirmar". The export may take a few minutes.</li>
<li><strong>Download the file.</strong> Go to <strong>Data &gt; Descargas</strong>.</li>
</ol>
<h2>Frequently asked questions</h2>
<p><strong>What format is it?</strong> Always Excel (.xlsx), even if you choose CSV.</p>
<p><strong>Is the CYC filter applied?</strong> Not when exporting the whole database. If you need it, filter by CYC on screen and tick the rows one by one.</p>
<p><strong>Can I export the whole database with the Salesforce filter?</strong> No. With that filter active, <strong>Exportar</strong> (Export) is disabled for the whole database: select the rows you need on the page and export those.</p>
<p><strong>How long is the file available?</strong> Up to 7 days after it is generated.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to filter a group of transactions
Slug: how-to-filter-a-group-of-transactions
Categoría: Transacciones
Resumen: Learn how to filter transactions by date, type, status, gateway, amount, campaign, widget, Salesforce and more.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-transactions, how-to-download-a-group-of-transactions, difference-between-one-time-and-charge
--- CUERPO (HTML) ---
<p><em>Labels are shown as they appear in the Spanish version of the console.</em></p>
<h2>Step by step</h2>
<ol>
<li><strong>Choose the period.</strong> In the date bar, click <strong>1W</strong>, <strong>4W</strong>, <strong>1Y</strong>, <strong>MTD</strong>, <strong>QTD</strong>, <strong>YTD</strong>, <strong>ALL</strong> or <strong>PERSONALIZADO</strong> (custom). It applies to the <strong>Fecha inicial</strong> (Start date), in your time zone.</li>
<li><strong>Search (optional).</strong> Use <strong>Buscar por</strong> (Search by) with name, ID document, email, phone or transaction ID.</li>
<li><strong>Apply filters.</strong> In the funnel row: <strong>Tipo</strong> (Type), <strong>Tipo de origen</strong> (Source type), <strong>Estados</strong> (Statuses), <strong>Pasarela de pago</strong> (Gateway), <strong>Metodo de pago</strong> (Payment method), <strong>Valor</strong> (Amount), <strong>Campaña</strong> (Campaign), <strong>Widgets</strong>, <strong>CYC</strong>, <strong>Captador</strong> (Fundraiser; includes <strong>Sin captador</strong> — No fundraiser; it only appears if your organization has fundraisers on its list) and <strong>Salesforce</strong> (<strong>Éxito</strong> — Success / <strong>Error</strong>; it only appears if your organization sends its donations to Salesforce).</li>
<li><strong>Clear whenever you want.</strong> "Reset" removes all filters. To remove just one, open it and click "Restablecer" (Reset).</li>
</ol>
<p>The table and totals are recalculated, and you can share the page link with the same filters: when it is opened, the list is already filtered.</p>
<h2>Frequently asked questions</h2>
<p><strong>Can I see one-time donations and charges together?</strong> Yes, by leaving <strong>Tipo</strong> empty. If you tick both, only one-time donations are shown.</p>
<p><strong>Which currency does Valor compare?</strong> Your organization's currency, using the converted amount.</p>
<p><strong>How do I reach the columns on the right?</strong> Use the horizontal scroll bar at the top of the table: it moves together with the bottom one.</p>
<p><strong>What does the Salesforce column mean?</strong> It shows what happened the last time AFRUS sent the transaction to Salesforce: <strong>Éxito</strong> (Success: it arrived), <strong>Error</strong> (the last send failed and you can resend it) or <strong>-</strong> (not sent yet). The column and filter only appear if your organization has the Salesforce integration for donations.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to find out why a transaction failed
Slug: how-to-find-out-why-a-transaction-failed
Categoría: Transacciones
Resumen: Learn how to see why a payment failed: the AI explanation and the gateway's original response.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-transactions, how-to-refund-a-donation, how-to-filter-a-group-of-transactions
--- CUERPO (HTML) ---
<p><em>Labels are shown as they appear in the Spanish version of the console.</em></p>
<p>The list has no reason column: the reason is in the transaction details.</p>
<h2>Step by step</h2>
<ol>
<li><strong>Open the details.</strong> On a <strong>Fallido</strong> (Failed) or <strong>Rechazada</strong> (Rejected) transaction, choose <strong>Detalles</strong> (Details) in the three-dot menu or click the <strong>ID</strong>.</li>
<li><strong>Read the AI explanation.</strong> The <strong>Resultado de suscripción</strong> card explains in plain language what the gateway answered. It requires an active <strong>Business profile</strong>.</li>
<li><strong>Check the original response.</strong> Under <strong>Respuesta</strong> &gt; <strong>Respuesta Gateway</strong> (Gateway response) is the decline code or message.</li>
</ol>
<h2>Frequently asked questions</h2>
<p><strong>What does the Cacheado label mean?</strong> The analysis was generated the first time you opened the details and is now reused.</p>
<p><strong>Why don't I see an analysis?</strong> If the payment has no gateway response, there is no analysis.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: Difference between One-time and Charge in Transactions
Slug: difference-between-one-time-and-charge
Categoría: Transacciones
Resumen: Learn what Única (one-time) and Cargo (charge) mean in Transactions and where to see subscriptions.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-transactions, what-are-transactions-for, how-to-filter-a-group-of-transactions
--- CUERPO (HTML) ---
<p><em>Labels are shown as they appear in the Spanish version of the console.</em></p>
<p>The <strong>Tipo de frecuencia</strong> (Frequency type) column and the <strong>Tipo</strong> filter distinguish two kinds of payment:</p>
<ul>
<li><strong>Única</strong> (One-time; filter <strong>Unicas</strong>): a single-payment donation. It does not come from a subscription.</li>
<li><strong>Cargo</strong> (Charge; filter <strong>Cargos</strong>): a charge of a recurring donation. Each month or cycle of the subscription creates a new charge.</li>
</ul>
<p>The subscription itself (the <strong>Recurrente</strong> record) does not appear in this list: you see it in <strong>Suscripciones</strong>.</p>
<h2>Frequently asked questions</h2>
<p><strong>How do I see only recurring charges?</strong> In the <strong>Tipo</strong> filter, choose only <strong>Cargos</strong>.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to resend the Pix key of a pending donation
Slug: how-to-resend-the-pix-key-of-a-pending-donation
Categoría: Transacciones
Resumen: Learn how to copy or resend to the donor the Pix key of a donation that is still pending.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-transactions, how-to-filter-a-group-of-transactions, how-to-refund-a-donation
--- CUERPO (HTML) ---
<p><strong>Only for organizations in Brazil:</strong> Pix is a Brazilian payment method, so this option only applies to organizations operating in that country.</p>
<p>If a donor lost the QR code or key of a pending Pix, you can resend it from the transaction's detail.</p>
<h2>Step by step</h2>
<ol>
<li><strong>Find the donation.</strong> In <strong>Transacciones</strong>, filter by <strong>Metodo de pago</strong> (Payment method) Pix and <strong>Estados</strong> (Statuses) pending, with the date range set to <strong>ALL</strong>.</li>
<li><strong>Open the transaction.</strong> Click the <strong>ID</strong> and look for the Pix key panel.</li>
<li><strong>Check the key's status.</strong> If it shows the key with its expiry date, you can copy or send it. The date is always shown in São Paulo time, with the time zone (for example, GMT-3). If it's <strong>Vencida</strong> (Expired) or there's no key stored, it can't be resent.</li>
<li><strong>Send the key to the donor.</strong> The message window opens with the key already written. Send it by email or, if your organization has WhatsApp connected and an approved template, by WhatsApp.</li>
</ol>
<p>The send is recorded in the person's <strong>Eventos</strong> (Events) tab.</p>
<h2>Frequently asked questions</h2>
<p><strong>What if there's no key stored or it expired?</strong> Create a new Pix with "Nueva transacción" (New transaction) in the person's profile or send them the link to your donation page.</p>
<p><strong>What if the donor is a monthly donor?</strong> Better generate a boleto for the month from the subscription, so the month doesn't count twice.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to confirm or reject a pending transaction
Slug: how-to-confirm-or-reject-a-pending-transaction
Categoría: Transacciones
Resumen: Learn how to confirm or reject a transaction awaiting confirmation and what to do if it can't be confirmed.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-transactions, how-to-refund-a-donation, how-to-find-out-why-a-transaction-failed, how-to-filter-a-group-of-transactions
--- CUERPO (HTML) ---
<p><em>Labels are shown as they appear in the Spanish version of the console.</em></p>
<p>Some transactions stay in <strong>Pendiente de confirmación</strong> (Awaiting confirmation): your team decides whether they are charged or not.</p>
<h2>Step by step</h2>
<ol>
<li><strong>Find the transaction.</strong> In <strong>Transacciones</strong>, look for the ones with <strong>Pendiente de confirmación</strong> status. You can use the <strong>Estados</strong> (Statuses) filter.</li>
<li><strong>Choose the action.</strong> Open the three-dot menu at the start of the row and choose <strong>Confirmar transacción</strong> (Confirm transaction) or <strong>Rechazar transacción</strong> (Reject transaction). The same options are in the transaction details.</li>
<li><strong>Confirm.</strong> The dialog shows the transaction ID. Check it's the right one and accept.</li>
</ol>
<p>You will see <em>"Transacción confirmada con éxito."</em> (Transaction confirmed successfully) or <em>"Transacción rechazada con éxito."</em> (Transaction rejected successfully).</p>
<h2>If it can't be confirmed</h2>
<ul>
<li><em>"Esta transacción no tiene una tarjeta guardada y no se puede cobrar. Recházala."</em> (no saved card) or <em>"Esta transacción no tiene datos de pago y no se puede cobrar. Recházala."</em> (no payment data): reject it with <strong>Rechazar transacción</strong>.</li>
<li><em>"La pasarela rechazó el cobro y la transacción quedó como fallida."</em> (the gateway declined the charge): check the reason in the transaction details.</li>
<li><em>"Esta transacción ya no está pendiente de confirmación."</em> (no longer awaiting confirmation): someone on your team already confirmed or rejected it. Refresh the page.</li>
<li><em>"No se encontró la transacción."</em> (not found): refresh the page and look for it again.</li>
</ul>
<p>If you are in the details and the status changed, the page reloads on its own after a few seconds.</p>
<h2>Frequently asked questions</h2>
<p><strong>Can it be undone?</strong> Confirming charges the donor. If you make a mistake, you can refund it afterwards.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to resend a transaction to Salesforce
Slug: how-to-resend-a-transaction-to-salesforce
Categoría: Transacciones
Resumen: Learn how to resend to Salesforce a donation that didn't reach it and how to read the result.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-transactions, how-to-find-out-why-a-transaction-failed, how-to-refund-a-donation, how-to-filter-a-group-of-transactions
--- CUERPO (HTML) ---
<p><em>Labels are shown as they appear in the Spanish version of the console.</em></p>
<p>Use it when a donation didn't reach Salesforce, for example because the integration had a credentials problem that you've already fixed. To find the ones that failed, filter the list with <strong>Salesforce</strong> &gt; <strong>Error</strong>: the <strong>Salesforce</strong> column shows <strong>Error</strong> on each of them.</p>
<h2>Before you start</h2>
<ul>
<li>Your organization must have the Salesforce integration configured for donations.</li>
<li>Your user needs permission for banking operations on transactions. If you don't see the button, ask an administrator in your organization or your CSM.</li>
</ul>
<h2>Step by step</h2>
<ol>
<li><strong>Open the details.</strong> In <strong>Transacciones</strong>, click the transaction's <strong>ID</strong> or choose <strong>Detalles</strong> (Details) in the three-dot menu.</li>
<li><strong>Click "Reenviar a Salesforce"</strong> (Resend to Salesforce). It's in the row of action buttons, next to "Reembolsar".</li>
<li><strong>Read the warning and confirm.</strong> In <strong>¿Reenviar a Salesforce?</strong> you will see that the transaction will be sent again and that, if it already reached Salesforce, a second record will be created. Click "Confirmar".</li>
<li><strong>Check the result.</strong> If it went well you will see <strong>Enviada a Salesforce</strong> (Sent to Salesforce) and the record number (<em>"Registro en Salesforce: …"</em>). If not, you will see <strong>No se pudo reenviar a Salesforce</strong> (Could not resend to Salesforce) with the reason and, when Salesforce answers, its error code and the fields that failed.</li>
</ol>
<h2>Frequently asked questions</h2>
<p><strong>Can it be undone?</strong> No. If the transaction was already in Salesforce, a second record is created and you'll have to delete it in Salesforce. Look for it there before resending.</p>
<p><strong>What if it says Salesforce took too long to answer?</strong> Check in Salesforce whether the record was created. Resend only if it isn't there.</p>
<p><strong>What if it's a credentials error?</strong> Update the username, password or security token of the Salesforce integration and try again.</p>
<p><strong>What if it says "Salesforce no aceptó la transacción." (Salesforce did not accept the transaction)?</strong> Check the error code and fields in the result: they usually point to missing data or a value Salesforce doesn't accept.</p>
=== FIN ===
```

## Português

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: O que são as Transações na AFRUS
Slug: o-que-sao-as-transacoes
Categoría: Transacciones
Resumen: Aprenda o que é o módulo Transações: a lista de todos os pagamentos da sua organização, únicos e recorrentes.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: para-que-servem-as-transacoes, como-criar-um-agradecimento-com-ia-em-transacoes, como-reembolsar-uma-doacao, como-marcar-uma-transacao-como-fraude, como-baixar-um-grupo-de-transacoes, como-filtrar-um-grupo-de-transacoes, como-saber-o-motivo-da-falha-de-uma-transacao, diferenca-entre-unica-e-cargo, como-reenviar-a-chave-pix-de-uma-doacao-pendente, como-confirmar-ou-rejeitar-uma-transacao-pendente, como-reenviar-uma-transacao-ao-salesforce
--- CUERPO (HTML) ---
<p><em>Os nomes de tela aparecem como na versão em espanhol do console.</em></p>
<p><strong>Transações é a lista de todos os pagamentos da sua organização.</strong> Aqui você vê as doações únicas e cada cobrança das doações recorrentes, com status, valor, gateway, método de pagamento, campanha e widget de origem.</p>
<p>As assinaturas em si não ficam aqui: elas aparecem em <strong>Suscripciones</strong> (Assinaturas). Em Transações aparece cada pagamento que uma assinatura gera.</p>
<h2>Onde encontrar</h2>
<p>No menu lateral, <strong>Transacciones</strong>. Por padrão a lista mostra o mês atual (<strong>MTD</strong>) e é atualizada ao abrir a tela ou mudar um filtro.</p>
<h2>Status mais comuns</h2>
<ul>
<li><strong>Exitoso</strong> (Aprovada): o pagamento foi concluído.</li>
<li><strong>Pendiente</strong> (Pendente): o pagamento ainda não foi confirmado.</li>
<li><strong>Pendiente de confirmación</strong> (Aguardando confirmação): sua equipe precisa confirmar ou recusar.</li>
<li><strong>Fallido</strong> / <strong>Rechazada</strong> (Falhou / Recusada): o pagamento não foi concluído.</li>
<li><strong>Reembolsado</strong>: o pagamento foi devolvido ao doador.</li>
</ul>
<p>As transações marcadas como fraude não aparecem aqui: elas ficam em <strong>Follow up &gt; Radar - monitor de fraude</strong>. Os estornos também não: eles aparecem com o status <strong>Contracargo</strong> (Estorno) na aba <strong>Transacciones</strong> do perfil da pessoa e na busca.</p>
<h2>O que você vê no detalhe</h2>
<p>Ao abrir uma transação você vê os dados dela e, conforme o caso, o cartão <strong>CYC</strong> (<strong>Donación</strong> — Doação, <strong>Costo cubierto</strong> — Custo coberto, <strong>Total cobrado</strong>) se o doador cobriu o custo, o painel <strong>Clave Pix</strong> (Chave Pix) nos pagamentos com Pix, a resposta do gateway e os botões de ações, como "Reembolsar" ou "Reenviar a Salesforce" (Reenviar ao Salesforce).</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Para que servem as Transações
Slug: para-que-servem-as-transacoes
Categoría: Transacciones
Resumen: Aprenda para que serve o módulo Transações: buscar pagamentos, reembolsar, limpar fraudes, exportar e agradecer com IA.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-transacoes, como-reembolsar-uma-doacao, como-baixar-um-grupo-de-transacoes, como-filtrar-um-grupo-de-transacoes
--- CUERPO (HTML) ---
<p><em>Os nomes de tela aparecem como na versão em espanhol do console.</em></p>
<p>O módulo Transações permite:</p>
<ul>
<li><strong>Encontrar qualquer pagamento.</strong> Busque por nome, documento, e-mail, telefone ou ID e abra o detalhe, incluindo a resposta do gateway quando um pagamento falha.</li>
<li><strong>Reembolsar doações.</strong> Devolva doações aprovadas nos gateways que permitem.</li>
<li><strong>Limpar fraudes.</strong> Marque pagamentos fraudulentos para tirá-los da lista e da sua base.</li>
<li><strong>Exportar para Excel.</strong> Baixe as transações que escolher ou todas as que correspondem aos seus filtros.</li>
<li><strong>Agradecer com IA.</strong> Envie ao doador um e-mail de agradecimento escrito com IA.</li>
<li><strong>Manter o Salesforce em dia.</strong> Veja na coluna <strong>Salesforce</strong> quais transações chegaram ao Salesforce e quais falharam, e reenvie as que não chegaram, se sua organização tem essa integração.</li>
</ul>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como criar um agradecimento com IA em Transações
Slug: como-criar-um-agradecimento-com-ia-em-transacoes
Categoría: Transacciones
Resumen: Aprenda a enviar a um doador um e-mail de agradecimento escrito com IA a partir de uma transação aprovada.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-transacoes, como-reembolsar-uma-doacao, como-saber-o-motivo-da-falha-de-uma-transacao
--- CUERPO (HTML) ---
<p><em>Os nomes de tela aparecem como na versão em espanhol do console.</em></p>
<h2>Antes de começar</h2>
<ul>
<li>A transação precisa estar com status <strong>Exitoso</strong> (Aprovada).</li>
<li>Sua organização precisa ter o <strong>Business profile</strong> ativo; senão, a opção não aparece.</li>
<li>É preciso ter pelo menos um usuário com assinatura em <strong>AI &gt; Firmas de usuarios</strong> (Assinaturas de usuários). Só esses usuários aparecem como remetentes.</li>
</ul>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra o agradecimento.</strong> Em <strong>Transacciones</strong>, abra o menu de três pontos da linha e escolha <strong>Agradecimiento personalizado IA</strong> (Agradecimento personalizado com IA), ou use o botão de brilho ao lado de <strong>Exitoso</strong>.</li>
<li><strong>Escolha o remetente.</strong> Selecione um usuário e clique em "Continuar". O e-mail sai do endereço da assinatura dele.</li>
<li><strong>Aguarde o rascunho.</strong> Você verá <em>AI preparando tu mensaje</em> (A IA está preparando sua mensagem).</li>
<li><strong>Revise e edite.</strong> Ajuste <strong>Asunto</strong> (Assunto, máx. 128 caracteres) e <strong>Cuerpo del correo</strong> (Corpo, máx. 1600). "Regenerar" pede outra versão.</li>
<li><strong>Envie.</strong> Clique em "Enviar mensaje" (Enviar mensagem).</li>
</ol>
<p>Você verá <em>"El agradecimiento se ha enviado correctamente"</em> (O agradecimento foi enviado com sucesso). O e-mail vai para a pessoa dessa transação.</p>
<h2>Perguntas frequentes</h2>
<p><strong>Posso usar Merge tags?</strong> Por enquanto, não: as variáveis são enviadas como texto literal. Escreva o nome e os dados diretamente.</p>
<p><strong>Dá para desfazer?</strong> Não. Depois de enviado, o e-mail já está na caixa do doador.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como reembolsar uma doação
Slug: como-reembolsar-uma-doacao
Categoría: Transacciones
Resumen: Aprenda a reembolsar uma doação aprovada em Transações e o que acontece depois.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-transacoes, como-criar-um-agradecimento-com-ia-em-transacoes, como-marcar-uma-transacao-como-fraude, como-saber-o-motivo-da-falha-de-uma-transacao
--- CUERPO (HTML) ---
<p><em>Os nomes de tela aparecem como na versão em espanhol do console.</em></p>
<h2>Antes de começar</h2>
<ul>
<li>A transação precisa estar com status <strong>Exitoso</strong> (Aprovada).</li>
<li>O gateway dela precisa permitir reembolsos pela AFRUS; senão, a opção <strong>Reembolsar</strong> não aparece.</li>
<li>Seu usuário precisa de permissão para operações bancárias com transações. Se o reembolso falhar por isso, peça a um administrador.</li>
</ul>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra o menu da linha.</strong> Em <strong>Transacciones</strong>, abra o menu de três pontos e escolha <strong>Reembolsar</strong>. Você também pode fazer isso no detalhe da transação, com o botão "Reembolsar".</li>
<li><strong>Confirme.</strong> Em <strong>Reembolsar Cargo</strong> (Reembolsar cobrança) — ou <strong>Reembolsar transacción</strong> (Reembolsar transação), no detalhe de uma doação única —, clique em "Confirmar".</li>
</ol>
<p>Você verá <em>"Reembolsado con éxito."</em> (Reembolsado com sucesso) e a transação passará para <strong>Reembolsado</strong>. Se havia um certificado de doação válido, ele é anulado.</p>
<p>Em um Pix da <strong>Pagar.me v5</strong> você verá <em>"Reembolso solicitado. La pasarela lo está procesando…"</em> (Reembolso solicitado. O gateway está processando; a transação será marcada como reembolsada quando ele confirmar.) Reembolse os Pix pelo detalhe da transação: pela lista, por enquanto o aviso diz "Reembolsado con éxito." mesmo que o gateway ainda esteja processando.</p>
<h2>Se o reembolso não for feito</h2>
<ul>
<li><em>"Este método de pago no se puede reembolsar desde Afrus con esta pasarela."</em> (este método não pode ser reembolsado pela Afrus com este gateway) ou <em>"Esta pasarela todavía no permite reembolsos desde Afrus."</em> (este gateway ainda não permite reembolsos pela Afrus): faça o reembolso diretamente no gateway.</li>
<li><em>"Esta transacción ya fue reembolsada."</em> (já reembolsada) ou <em>"No queda importe por reembolsar…"</em> (não há valor a reembolsar): o reembolso já existe ou está em andamento.</li>
<li><em>"Ya hay un reembolso en curso…"</em> (reembolso em andamento) ou <em>"No pudimos confirmar el reembolso…"</em> (não foi possível confirmar): espere alguns minutos e confira o status antes de tentar de novo.</li>
<li><em>"La pasarela rechazó el reembolso…"</em> (o gateway recusou): veja o motivo na sua conta do gateway (por exemplo, saldo insuficiente) e tente de novo.</li>
<li><em>"No tienes permiso para reembolsar transacciones."</em> (sem permissão): peça a um administrador.</li>
<li><em>"AvalPay solo permite reembolsos dentro de las 24 horas posteriores al cobro."</em> (a AvalPay só permite reembolsos em até 24 horas): faça a devolução diretamente com a AvalPay.</li>
</ul>
<h2>Perguntas frequentes</h2>
<p><strong>Posso reembolsar só uma parte?</strong> Não. O valor total é sempre reembolsado.</p>
<p><strong>Posso reembolsar um Pix ou um boleto?</strong> Um Pix cobrado pela Pagar.me v5, sim: fica como solicitado e passa para <strong>Reembolsado</strong> quando o gateway confirma. Se o gateway de um pagamento não permite, você verá <em>"Este método de pago no se puede reembolsar desde Afrus con esta pasarela."</em> e terá que fazer isso no gateway.</p>
<p><strong>Quanto tempo o dinheiro leva para chegar ao doador?</strong> Depende do banco. Alguns fazem a devolução em 3 dias e outros podem levar até 30 dias úteis.</p>
<p><strong>Até quando posso reembolsar?</strong> Pela AFRUS, até 24 horas depois da cobrança. Se esse prazo já passou, escreva para o seu provedor do gateway de pagamento. Se você usa o gateway de pagamento da AFRUS, escreva para soportepagos@afrus.ai e a equipe da AFRUS fará a devolução.</p>
<p><strong>Reembolsar cancela a assinatura?</strong> Não. Se quiser parar as cobranças futuras, cancele a assinatura diretamente em <strong>Suscripciones</strong>.</p>
<p><strong>Dá para desfazer?</strong> Não. O dinheiro é devolvido pelo gateway e não há opção para reverter.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como marcar uma transação como fraude
Slug: como-marcar-uma-transacao-como-fraude
Categoría: Transacciones
Resumen: Aprenda a marcar transações como fraude e o que acontece com elas e com os doadores vinculados.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-transacoes, como-reembolsar-uma-doacao, como-filtrar-um-grupo-de-transacoes
--- CUERPO (HTML) ---
<p><em>Os nomes de tela aparecem como na versão em espanhol do console.</em></p>
<p><strong>Importante:</strong> ao marcar uma transação como fraude, as pessoas vinculadas são excluídas da sua base, mesmo que tenham outras doações legítimas. Revise bem antes de confirmar.</p>
<h2>Passo a passo</h2>
<ol>
<li><strong>Selecione as transações.</strong> Em <strong>Transacciones</strong>, marque uma ou mais linhas da página.</li>
<li><strong>Escolha a ação.</strong> Clique em "Acciones transacciones" (Ações de transações) e escolha <strong>Marcar como Fraude</strong>.</li>
<li><strong>Confirme.</strong> Leia o aviso e clique em "Confirmar".</li>
</ol>
<p>As transações passam para <strong>Fraude</strong>, somem da lista e aparecem em <strong>Follow up &gt; Radar - monitor de fraude</strong>.</p>
<h2>Perguntas frequentes</h2>
<p><strong>Devolve o dinheiro ou cancela a assinatura?</strong> Não. Só muda o status na AFRUS. Se precisar devolver o pagamento, reembolse antes.</p>
<p><strong>Posso marcar a base inteira de uma vez?</strong> Não. Só as linhas selecionadas na página atual são marcadas.</p>
<p><strong>Dá para desfazer?</strong> Não. Não há opção para reverter.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como baixar um grupo de transações
Slug: como-baixar-um-grupo-de-transacoes
Categoría: Transacciones
Resumen: Aprenda a exportar para Excel as transações que escolher ou todas as que correspondem aos seus filtros.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-transacoes, como-filtrar-um-grupo-de-transacoes, diferenca-entre-unica-e-cargo
--- CUERPO (HTML) ---
<p><em>Os nomes de tela aparecem como na versão em espanhol do console.</em></p>
<h2>Passo a passo</h2>
<ol>
<li><strong>Filtre o que precisa.</strong> Ajuste datas, busca e filtros.</li>
<li><strong>Selecione.</strong> Marque as linhas que quer, ou marque a caixa do cabeçalho e clique em "Seleccionar las N transacciones de la base." (Selecionar as N transações da base) para exportar tudo o que foi filtrado.</li>
<li><strong>Exporte.</strong> Clique em "Acciones transacciones" e escolha <strong>Exportar</strong>.</li>
<li><strong>Confirme.</strong> Em <strong>Descargas</strong> (Downloads), escolha <strong>Tipo de archivo</strong> (Tipo de arquivo) e clique em "Confirmar". A exportação pode levar alguns minutos.</li>
<li><strong>Baixe o arquivo.</strong> Acesse <strong>Data &gt; Descargas</strong>.</li>
</ol>
<h2>Perguntas frequentes</h2>
<p><strong>Em que formato chega?</strong> Sempre em Excel (.xlsx), mesmo que você escolha CSV.</p>
<p><strong>O filtro CYC é aplicado?</strong> Não ao exportar a base inteira. Se precisar dele, filtre por CYC na tela e marque as linhas uma a uma.</p>
<p><strong>Posso exportar a base inteira com o filtro Salesforce?</strong> Não. Com esse filtro ativo, <strong>Exportar</strong> fica desativada para a base inteira: selecione as linhas da página que precisa e exporte essas.</p>
<p><strong>Por quanto tempo o arquivo fica disponível?</strong> Até 7 dias depois de gerado.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como filtrar um grupo de transações
Slug: como-filtrar-um-grupo-de-transacoes
Categoría: Transacciones
Resumen: Aprenda a filtrar transações por data, tipo, status, gateway, valor, campanha, widget, Salesforce e mais.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-transacoes, como-baixar-um-grupo-de-transacoes, diferenca-entre-unica-e-cargo
--- CUERPO (HTML) ---
<p><em>Os nomes de tela aparecem como na versão em espanhol do console.</em></p>
<h2>Passo a passo</h2>
<ol>
<li><strong>Escolha o período.</strong> Na barra de datas, clique em <strong>1W</strong>, <strong>4W</strong>, <strong>1Y</strong>, <strong>MTD</strong>, <strong>QTD</strong>, <strong>YTD</strong>, <strong>ALL</strong> ou <strong>PERSONALIZADO</strong>. Ele se aplica à <strong>Fecha inicial</strong> (Data inicial), no seu fuso horário.</li>
<li><strong>Busque (opcional).</strong> Use <strong>Buscar por</strong> com nome, documento, e-mail, telefone ou ID da transação.</li>
<li><strong>Aplique filtros.</strong> Na linha do funil: <strong>Tipo</strong>, <strong>Tipo de origen</strong> (Tipo de origem), <strong>Estados</strong> (Status), <strong>Pasarela de pago</strong> (Gateway), <strong>Metodo de pago</strong> (Método de pagamento), <strong>Valor</strong>, <strong>Campaña</strong> (Campanha), <strong>Widgets</strong>, <strong>CYC</strong>, <strong>Captador</strong> (inclui <strong>Sin captador</strong> — Sem captador; só aparece se sua organização tem captadores na lista) e <strong>Salesforce</strong> (<strong>Éxito</strong> — Sucesso / <strong>Error</strong> — Erro; só aparece se sua organização envia as doações ao Salesforce).</li>
<li><strong>Limpe quando quiser.</strong> "Reset" remove todos os filtros. Para remover só um, abra-o e clique em "Restablecer" (Redefinir).</li>
</ol>
<p>A tabela e os totais são recalculados, e você pode compartilhar o link da página com os mesmos filtros: ao abri-lo, a lista já aparece filtrada.</p>
<h2>Perguntas frequentes</h2>
<p><strong>Posso ver únicas e cobranças juntas?</strong> Sim, deixando <strong>Tipo</strong> vazio. Se marcar as duas, só as únicas aparecem.</p>
<p><strong>Em que moeda o Valor compara?</strong> Na moeda da sua organização, com o valor convertido.</p>
<p><strong>Como chego às colunas da direita?</strong> Use a barra de rolagem horizontal de cima da tabela: ela se move junto com a de baixo.</p>
<p><strong>O que significa a coluna Salesforce?</strong> Indica o que aconteceu na última vez que a AFRUS enviou a transação ao Salesforce: <strong>Éxito</strong> (Sucesso: chegou), <strong>Error</strong> (Erro: o último envio falhou e você pode reenviá-la) ou <strong>-</strong> (ainda não foi enviada). A coluna e o filtro só aparecem se sua organização tem a integração com o Salesforce para doações.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como saber o motivo da falha de uma transação
Slug: como-saber-o-motivo-da-falha-de-uma-transacao
Categoría: Transacciones
Resumen: Aprenda a ver por que um pagamento falhou: a explicação com IA e a resposta original do gateway.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-transacoes, como-reembolsar-uma-doacao, como-filtrar-um-grupo-de-transacoes
--- CUERPO (HTML) ---
<p><em>Os nomes de tela aparecem como na versão em espanhol do console.</em></p>
<p>A lista não tem coluna de motivo: ele aparece no detalhe da transação.</p>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra o detalhe.</strong> Em uma transação <strong>Fallido</strong> (Falhou) ou <strong>Rechazada</strong> (Recusada), escolha <strong>Detalles</strong> (Detalhes) no menu de três pontos ou clique no <strong>ID</strong>.</li>
<li><strong>Leia a explicação da IA.</strong> O cartão <strong>Resultado de suscripción</strong> explica em linguagem simples o que o gateway respondeu. Exige o <strong>Business profile</strong> ativo.</li>
<li><strong>Consulte a resposta original.</strong> Em <strong>Respuesta</strong> &gt; <strong>Respuesta Gateway</strong> (Resposta do gateway) está o código ou a mensagem de recusa.</li>
</ol>
<h2>Perguntas frequentes</h2>
<p><strong>O que significa a etiqueta Cacheado?</strong> Que a análise foi gerada na primeira vez que você abriu o detalhe e agora é reutilizada.</p>
<p><strong>Por que não vejo análise?</strong> Se o pagamento não tem resposta do gateway, não há análise.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Diferença entre Única e Cargo em Transações
Slug: diferenca-entre-unica-e-cargo
Categoría: Transacciones
Resumen: Aprenda o que significam Única e Cargo (cobrança) em Transações e onde ver as assinaturas.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-transacoes, para-que-servem-as-transacoes, como-filtrar-um-grupo-de-transacoes
--- CUERPO (HTML) ---
<p><em>Os nomes de tela aparecem como na versão em espanhol do console.</em></p>
<p>A coluna <strong>Tipo de frecuencia</strong> (Tipo de frequência) e o filtro <strong>Tipo</strong> distinguem dois tipos de pagamento:</p>
<ul>
<li><strong>Única</strong> (filtro <strong>Unicas</strong>): uma doação de pagamento único. Não vem de uma assinatura.</li>
<li><strong>Cargo</strong> (Cobrança; filtro <strong>Cargos</strong>): uma cobrança de uma doação recorrente. Cada mês ou ciclo da assinatura gera uma nova cobrança.</li>
</ul>
<p>A assinatura em si (o registro <strong>Recurrente</strong>) não aparece nesta lista: ela fica em <strong>Suscripciones</strong>.</p>
<h2>Perguntas frequentes</h2>
<p><strong>Como vejo só as cobranças recorrentes?</strong> No filtro <strong>Tipo</strong>, escolha só <strong>Cargos</strong>.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como reenviar a chave Pix de uma doação pendente
Slug: como-reenviar-a-chave-pix-de-uma-doacao-pendente
Categoría: Transacciones
Resumen: Aprenda a copiar ou reenviar ao doador a chave Pix de uma doação que continua pendente.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-transacoes, como-filtrar-um-grupo-de-transacoes, como-reembolsar-uma-doacao
--- CUERPO (HTML) ---
<p><strong>Só para organizações no Brasil:</strong> o Pix é um meio de pagamento do Brasil, então esta opção só se aplica a organizações que atuam no país.</p>
<p>Se um doador perdeu o QR code ou a chave de um Pix pendente, você pode reenviá-la pelo detalhe da transação.</p>
<h2>Passo a passo</h2>
<ol>
<li><strong>Encontre a doação.</strong> Em <strong>Transacciones</strong>, filtre por <strong>Metodo de pago</strong> Pix e <strong>Estados</strong> pendente, com o período em <strong>ALL</strong>.</li>
<li><strong>Abra a transação.</strong> Clique no <strong>ID</strong> e procure o painel da chave Pix.</li>
<li><strong>Confira o estado da chave.</strong> Se mostrar a chave com a validade, você pode copiá-la ou enviá-la. A data aparece sempre no horário de São Paulo, com o fuso indicado (por exemplo, GMT-3). Se estiver <strong>Vencida</strong> (Expirada) ou não houver chave guardada, não dá para reenviar.</li>
<li><strong>Envie a chave ao doador.</strong> Abre a janela de mensagem com a chave já escrita. Envie por e-mail ou, se sua organização tem o WhatsApp conectado e um modelo aprovado, por WhatsApp.</li>
</ol>
<p>O envio fica registrado na aba <strong>Eventos</strong> da pessoa.</p>
<h2>Perguntas frequentes</h2>
<p><strong>E se não houver chave guardada ou ela venceu?</strong> Crie um Pix novo com "Nueva transacción" (Nova transação) no perfil da pessoa ou envie o link da sua página de doação.</p>
<p><strong>E se o doador for mensal?</strong> É melhor gerar um boleto do mês pela assinatura, para que o mês não conte duas vezes.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como confirmar ou rejeitar uma transação pendente
Slug: como-confirmar-ou-rejeitar-uma-transacao-pendente
Categoría: Transacciones
Resumen: Aprenda a confirmar ou rejeitar uma transação pendente de confirmação e o que fazer se não der para confirmar.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-transacoes, como-reembolsar-uma-doacao, como-saber-o-motivo-da-falha-de-uma-transacao, como-filtrar-um-grupo-de-transacoes
--- CUERPO (HTML) ---
<p><em>Os nomes de tela aparecem como na versão em espanhol do console.</em></p>
<p>Algumas transações ficam em <strong>Pendiente de confirmación</strong> (Pendente de confirmar): sua equipe decide se elas são cobradas ou não.</p>
<h2>Passo a passo</h2>
<ol>
<li><strong>Encontre a transação.</strong> Em <strong>Transacciones</strong>, procure as que estão com o status <strong>Pendiente de confirmación</strong>. Você pode usar o filtro <strong>Estados</strong> (Status).</li>
<li><strong>Escolha a ação.</strong> Abra o menu de três pontos no início da linha e escolha <strong>Confirmar transacción</strong> (Confirmar transação) ou <strong>Rechazar transacción</strong> (Rejeitar transação). As mesmas opções ficam no detalhe da transação.</li>
<li><strong>Confirme.</strong> A janela mostra o ID da transação. Confira se é a correta e aceite.</li>
</ol>
<p>Você verá <em>"Transacción confirmada con éxito."</em> (Transação confirmada com sucesso) ou <em>"Transacción rechazada con éxito."</em> (Transação rejeitada com sucesso).</p>
<h2>Se não for possível confirmar</h2>
<ul>
<li><em>"Esta transacción no tiene una tarjeta guardada y no se puede cobrar. Recházala."</em> (sem cartão salvo) ou <em>"Esta transacción no tiene datos de pago y no se puede cobrar. Recházala."</em> (sem dados de pagamento): rejeite com <strong>Rechazar transacción</strong>.</li>
<li><em>"La pasarela rechazó el cobro y la transacción quedó como fallida."</em> (o gateway recusou a cobrança): veja o motivo no detalhe da transação.</li>
<li><em>"Esta transacción ya no está pendiente de confirmación."</em> (não está mais pendente): alguém da sua equipe já a confirmou ou rejeitou. Atualize a página.</li>
<li><em>"No se encontró la transacción."</em> (não encontrada): atualize a página e procure de novo.</li>
</ul>
<p>Se você está no detalhe e o status mudou, a página recarrega sozinha depois de alguns segundos.</p>
<h2>Perguntas frequentes</h2>
<p><strong>Dá para desfazer?</strong> Confirmar faz a cobrança ao doador. Se você errar, pode reembolsar depois.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como reenviar uma transação ao Salesforce
Slug: como-reenviar-uma-transacao-ao-salesforce
Categoría: Transacciones
Resumen: Aprenda a reenviar ao Salesforce uma doação que não chegou e a entender o resultado do reenvio.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-transacoes, como-saber-o-motivo-da-falha-de-uma-transacao, como-reembolsar-uma-doacao, como-filtrar-um-grupo-de-transacoes
--- CUERPO (HTML) ---
<p><em>Os nomes de tela aparecem como na versão em espanhol do console.</em></p>
<p>Use quando uma doação não chegou ao Salesforce, por exemplo porque a integração teve um problema de credenciais que você já resolveu. Para encontrar as que falharam, filtre a lista com <strong>Salesforce</strong> &gt; <strong>Error</strong> (Erro): a coluna <strong>Salesforce</strong> mostra <strong>Error</strong> em cada uma.</p>
<h2>Antes de começar</h2>
<ul>
<li>Sua organização precisa ter a integração com o Salesforce configurada para doações.</li>
<li>Seu usuário precisa de permissão para operações bancárias com transações. Se não vê o botão, peça ajuda a um administrador da sua organização ou ao seu CSM.</li>
</ul>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra o detalhe.</strong> Em <strong>Transacciones</strong>, clique no <strong>ID</strong> da transação ou escolha <strong>Detalles</strong> (Detalhes) no menu de três pontos.</li>
<li><strong>Clique em "Reenviar a Salesforce"</strong> (Reenviar ao Salesforce). Ele fica na linha de botões de ações, ao lado de "Reembolsar".</li>
<li><strong>Leia o aviso e confirme.</strong> Em <strong>¿Reenviar a Salesforce?</strong> você verá que a transação será enviada de novo e que, se ela já tiver chegado, será criado um segundo registro. Clique em "Confirmar".</li>
<li><strong>Confira o resultado.</strong> Se deu certo, você verá <strong>Enviada a Salesforce</strong> (Enviada ao Salesforce) e o número do registro (<em>"Registro en Salesforce: …"</em>). Se não, verá <strong>No se pudo reenviar a Salesforce</strong> (Não foi possível reenviar ao Salesforce) com o motivo e, quando o Salesforce responde, o código de erro e os campos que falharam.</li>
</ol>
<h2>Perguntas frequentes</h2>
<p><strong>Dá para desfazer?</strong> Não. Se a transação já estava no Salesforce, é criado um segundo registro que você terá que excluir no Salesforce. Procure-a lá antes de reenviar.</p>
<p><strong>E se disser que o Salesforce demorou demais para responder?</strong> Verifique no Salesforce se o registro foi criado. Reenvie só se ele não estiver lá.</p>
<p><strong>E se o erro for de credenciais?</strong> Atualize o usuário, a senha ou o token de segurança da integração com o Salesforce e tente de novo.</p>
<p><strong>E se disser "Salesforce no aceptó la transacción." (O Salesforce não aceitou a transação)?</strong> Veja o código de erro e os campos do resultado: costumam indicar um dado que falta ou que o Salesforce não aceita.</p>
=== FIN ===
```
