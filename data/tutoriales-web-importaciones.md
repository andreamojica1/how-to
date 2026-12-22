# Importaciones — tutoriales web (afrus.ai/howto)

Un bloque por tutorial, listo para pegar. Orden: español, inglés, portugués.

## Español

```text
=== TUTORIAL ===
Idioma: es
Título: Qué son las importaciones
Slug: que-son-las-importaciones
Categoría: Data
Resumen: Aprende qué son las importaciones de AFRUS y qué puedes subir: personas, transacciones, suscripciones y sus cargos.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: para-que-sirven-las-importaciones, como-importar-un-archivo, como-importar-suscripciones-y-cargos, que-tener-en-cuenta-al-importar, resultados-de-una-importacion, como-ver-el-historial-de-importaciones, como-deshacer-una-importacion
--- CUERPO (HTML) ---
<p><em>Disponible para algunas organizaciones: la versión nueva de Importaciones se activa organización por organización. Si tu organización la tiene, <strong>Data &gt; Importaciones</strong> se despliega en <strong>Clásico</strong> (la versión anterior) y <strong>Avanzado</strong> (la versión nueva, con la insignia "Nuevo"). Si Importaciones no se despliega y ves el botón "Importar", tu organización usa la versión anterior; si quieres la nueva, pide la activación a tu CSM.</em></p>
<p><strong>Importar es subir a AFRUS muchos datos a la vez desde un archivo</strong>, en lugar de cargarlos uno por uno. Lo haces en <strong>Data &gt; Importaciones &gt; Avanzado</strong> (la versión nueva) o en <strong>Data &gt; Importaciones &gt; Clásico</strong> (la versión anterior).</p>
<p>Con la versión nueva puedes importar cuatro tipos de datos:</p>
<ul>
<li><strong>Personas:</strong> crea o actualiza donantes y contactos.</li>
<li><strong>Transacciones únicas:</strong> donaciones pasadas, con su fecha, monto y estado.</li>
<li><strong>Suscripciones:</strong> donaciones recurrentes que se guardan solo como registro; AFRUS nunca las cobra.</li>
<li><strong>Cargos de una suscripción:</strong> cobros mensuales pasados de suscripciones manuales que ya están en AFRUS.</li>
</ul>
<p>En la versión anterior puedes importar <strong>Leads</strong> (contactos) y <strong>Transacciones</strong> (donaciones).</p>
<p>Si tu organización está en Brasil y quieres subir el archivo de boletos pagados del banco, eso se hace en <strong>Follow up &gt; Importaciones - itaú</strong>.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Para qué sirven las importaciones
Slug: para-que-sirven-las-importaciones
Categoría: Data
Resumen: Aprende para qué sirven las importaciones: traer contactos e historial de donaciones, actualizar datos y corregir sin duplicar.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-importaciones, como-importar-un-archivo, que-tener-en-cuenta-al-importar
--- CUERPO (HTML) ---
<ul>
<li><strong>Traer tus contactos desde otro sistema</strong> sin escribirlos a mano.</li>
<li><strong>Cargar tu historial de donaciones y de donaciones mensuales,</strong> para tener en AFRUS la información completa de cada donante.</li>
<li><strong>Actualizar datos de personas que ya tienes.</strong> Si una persona del archivo ya existe, se actualiza.</li>
<li><strong>Revisar antes de guardar</strong> (versión nueva): AFRUS te muestra qué se va a crear, actualizar u omitir antes de escribir nada.</li>
<li><strong>Corregir sin duplicar y deshacer</strong> (versión nueva): al volver a subir un archivo corregido, las filas ya importadas se actualizan; y puedes deshacer una importación hasta 7 días después.</li>
<li><strong>Agrupar lo que importas</strong> con una etiqueta para encontrar después a esas personas.</li>
</ul>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo importar un archivo
Slug: como-importar-un-archivo
Categoría: Data
Resumen: Aprende a importar personas o transacciones a AFRUS con el asistente de 5 pasos: tipo, archivo, mapeo, validación y resultado.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-importaciones, que-tener-en-cuenta-al-importar, resultados-de-una-importacion, como-importar-suscripciones-y-cargos
--- CUERPO (HTML) ---
<p><em>Disponible para algunas organizaciones: la versión nueva de Importaciones se activa organización por organización. Si tu organización la tiene, <strong>Data &gt; Importaciones</strong> se despliega en <strong>Clásico</strong> (la versión anterior) y <strong>Avanzado</strong> (la versión nueva, con la insignia "Nuevo"). Si Importaciones no se despliega y ves el botón "Importar", tu organización usa la versión anterior; si quieres la nueva, pide la activación a tu CSM.</em></p>
<h2>Antes de empezar</h2>
<ul>
<li>Tu rol necesita permiso para importar.</li>
<li>Tu archivo en <strong>.xlsx</strong> o <strong>.csv</strong>, de hasta 20 MB, con los encabezados en la primera fila. Los archivos .xls ya no se aceptan.</li>
<li>Para importar donaciones, tu organización necesita una pasarela manual en esa moneda.</li>
</ul>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre Importaciones.</strong> Ve a <strong>Data &gt; Importaciones &gt; Avanzado</strong> y pulsa "Nueva importación".</li>
<li><strong>Elige el tipo.</strong> <strong>Personas</strong> o <strong>Transacciones únicas</strong>. Si quieres, pulsa "Descargar plantilla". Luego "Siguiente".</li>
<li><strong>Sube el archivo.</strong> Arrástralo o pulsa "elige un archivo". Hasta que valides, no se sube nada.</li>
<li><strong>Relaciona las columnas.</strong> Revisa el <strong>Campo de Afrus</strong> que AFRUS propuso para cada columna y completa los obligatorios: email o documento (y, para transacciones, monto, fecha, moneda, estado y método de pago, en una columna o como valor por defecto).</li>
<li><strong>Revisa las opciones.</strong> El <strong>Separador decimal de los montos</strong>, la declaración de consentimiento para las personas nuevas, el evento de importación (apagado) y la <strong>Etiqueta adicional</strong>. Si quieres, pulsa "Guardar este mapeo".</li>
<li><strong>Valida.</strong> Pulsa "Validar archivo" y revisa <strong>Se crearán</strong>, <strong>Se actualizarán</strong>, <strong>Se omitirán</strong> y <strong>Con error</strong>. Todavía no se escribió nada.</li>
<li><strong>Aplica.</strong> Pulsa "Aplicar importación" (la validación vale 24 horas). Puedes salir de la página: el resultado queda en el historial.</li>
<li><strong>Revisa el resultado</strong> y, si hace falta, pulsa "Descargar reporte".</li>
</ol>
<h2>Si tu organización usa la versión anterior</h2>
<p>Ve a <strong>Data &gt; Importaciones &gt; Clásico</strong> (o a <strong>Data &gt; Importaciones</strong>, si tu menú no muestra Clásico y Avanzado). Pulsa "Importar", elige <strong>Leads</strong> o <strong>Transacciones</strong>, sube el archivo, une cada columna con su campo, completa los datos de las donaciones y pulsa "Enviar". En esa versión no hay botón para deshacer, y si importas donaciones dos veces quedan repetidas.</p>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Se puede deshacer?</strong> En la versión nueva, sí: hasta 7 días después de terminada, desde el detalle de la importación.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Qué tener en cuenta al importar
Slug: que-tener-en-cuenta-al-importar
Categoría: Data
Resumen: Aprende a preparar tu archivo antes de importarlo a AFRUS para evitar errores, datos repetidos y problemas de consentimiento.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-importaciones, como-importar-un-archivo, resultados-de-una-importacion
--- CUERPO (HTML) ---
<p><em>Disponible para algunas organizaciones: la versión nueva de Importaciones se activa organización por organización. Si tu organización la tiene, <strong>Data &gt; Importaciones</strong> se despliega en <strong>Clásico</strong> (la versión anterior) y <strong>Avanzado</strong> (la versión nueva, con la insignia "Nuevo"). Si Importaciones no se despliega y ves el botón "Importar", tu organización usa la versión anterior; si quieres la nueva, pide la activación a tu CSM.</em></p>
<h2>Sobre el archivo</h2>
<ul>
<li><strong>.xlsx o .csv,</strong> de hasta 20 MB. AFRUS solo lee la primera hoja del Excel.</li>
<li><strong>La primera fila debe tener los encabezados,</strong> sin vacíos ni repetidos.</li>
<li><strong>Fechas como DD/MM/AAAA o AAAA-MM-DD,</strong> por ejemplo 25/10/2026.</li>
<li><strong>Montos:</strong> elige el separador decimal si tus montos tienen miles; en "Automático", un monto como 1,234 se marca como error.</li>
<li><strong>Nunca incluyas datos de tarjeta:</strong> AFRUS no los acepta.</li>
</ul>
<h2>Personas y donaciones repetidas</h2>
<ul>
<li><strong>AFRUS reconoce a cada persona por su email o su documento.</strong> Si ya existe, la actualiza; si no, la crea.</li>
<li><strong>Volver a subir un archivo actualiza, no duplica.</strong> Si el archivo es igual a uno de los últimos 30 días, AFRUS te avisa.</li>
</ul>
<h2>Permisos de contacto</h2>
<p>Las personas nuevas se crean <strong>sin canales de comunicación aceptados</strong>, salvo que marques <em>"Declaro que las personas nuevas de este archivo aceptaron recibir comunicaciones"</em>. Márcalo solo si tienes su consentimiento. Las personas que ya existen nunca cambian su consentimiento.</p>
<h2>Si tu organización usa la versión anterior</h2>
<p>Ahí cambian varias reglas: se acepta .xls, AFRUS reconoce a las personas solo por su correo, cada fila crea una donación nueva (subir el mismo archivo dos veces las duplica) y al importar marca a cada persona como que acepta recibir comunicaciones por todos los canales. Revisa los detalles en la guía de Importaciones.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Resultados de una importación
Slug: resultados-de-una-importacion
Categoría: Data
Resumen: Aprende a leer los estados de una importación en AFRUS y qué hacer si terminó con errores.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-importaciones, como-importar-un-archivo, como-ver-el-historial-de-importaciones, como-deshacer-una-importacion
--- CUERPO (HTML) ---
<p><em>Disponible para algunas organizaciones: la versión nueva de Importaciones se activa organización por organización. Si tu organización la tiene, <strong>Data &gt; Importaciones</strong> se despliega en <strong>Clásico</strong> (la versión anterior) y <strong>Avanzado</strong> (la versión nueva, con la insignia "Nuevo"). Si Importaciones no se despliega y ves el botón "Importar", tu organización usa la versión anterior; si quieres la nueva, pide la activación a tu CSM.</em></p>
<h2>Estados de una importación</h2>
<ul>
<li><strong>Borrador</strong>, <strong>Validando</strong> y <strong>Validada:</strong> todavía no se escribió nada.</li>
<li><strong>En cola</strong> y <strong>Aplicando:</strong> AFRUS está guardando los datos.</li>
<li><strong>Terminada:</strong> sin errores. <strong>Terminada con errores:</strong> algunas filas no se cargaron.</li>
<li><strong>Fallida:</strong> no se pudo completar. <strong>Cancelada:</strong> la cancelaste antes de aplicar. <strong>Deshecha:</strong> se deshizo.</li>
</ul>
<h2>Si terminó con errores</h2>
<ol>
<li><strong>Descarga los errores.</strong> En el detalle de la importación pulsa "Descargar errores" o "Descargar reporte": cada fila trae su <strong>Motivo</strong>.</li>
<li><strong>Corrige tu archivo</strong> según el motivo (por ejemplo, fecha no reconocida o moneda desconocida).</li>
<li><strong>Vuelve a importarlo.</strong> Las filas que ya se importaron se actualizan, no se duplican.</li>
</ol>
<h2>Si tu organización usa la versión anterior</h2>
<p>Los estados son <strong>En cola</strong>, <strong>Procesando</strong>, <strong>Finalizado</strong> y <strong>Finalizado con errores</strong>. Para ver los errores, haz clic en el lápiz de la importación; corrige esas filas en tu archivo y vuelve a importar solo esas filas.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo importar suscripciones y sus cargos
Slug: como-importar-suscripciones-y-cargos
Categoría: Data
Resumen: Aprende a traer a AFRUS tu historial de donaciones mensuales como registro, sin que AFRUS las cobre.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-importaciones, como-importar-un-archivo, que-tener-en-cuenta-al-importar, resultados-de-una-importacion
--- CUERPO (HTML) ---
<p><em>Disponible para algunas organizaciones: necesitas la versión nueva de Importaciones con los tipos Suscripciones y Cargos de una suscripción activados. Si no los ves, pide la activación a tu CSM.</em></p>
<p>Las suscripciones importadas se guardan <strong>solo como registro manual: AFRUS nunca las cobra.</strong> Los cargos se registran solo en suscripciones manuales y no se cobra nada al donante.</p>
<h2>Antes de empezar</h2>
<ul>
<li>Tu rol necesita el permiso para importar y el permiso de suscripciones. Si no, la tarjeta se ve deshabilitada con <em>"Tu rol no puede importar este tipo."</em></li>
</ul>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre el asistente.</strong> En <strong>Data &gt; Importaciones &gt; Avanzado</strong>, pulsa "Nueva importación" y elige <strong>Suscripciones</strong> o <strong>Cargos de una suscripción</strong>.</li>
<li><strong>Sube el archivo</strong> y relaciona las columnas.</li>
<li><strong>Completa los obligatorios.</strong> Suscripciones: email o documento, monto, moneda, <strong>Frecuencia</strong> (solo en una columna) y <strong>Formulario</strong>. Cargos: <strong>Suscripción</strong> (id de AFRUS o id externo), fecha, monto y estado.</li>
<li><strong>Relaciona los valores.</strong> Frecuencia: <strong>Mensual</strong>, <strong>Trimestral</strong>, <strong>Semestral</strong> o <strong>Anual</strong>. Estado de suscripción: <strong>Activa</strong> o <strong>Cancelada</strong> (vacío = activa).</li>
<li><strong>Decide si un donante puede tener varias.</strong> <strong>Permitir más de una suscripción por donante</strong> viene apagada: se omite a quien ya tiene una activa o aparece dos veces.</li>
<li><strong>Valida y aplica.</strong> Pulsa "Validar archivo", revisa el resultado, pulsa "Aplicar importación" y confirma en <em>"¿Aplicar esta importación?"</em> con "Aplicar".</li>
</ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Qué cargos no se aceptan?</strong> Los de suscripciones que cobra AFRUS, los de meses futuros y los de meses que ya tienen un cargo.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo ver el historial de importaciones
Slug: como-ver-el-historial-de-importaciones
Categoría: Data
Resumen: Aprende a buscar tus importaciones en AFRUS, filtrarlas y revisar el detalle de cada una fila por fila.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-importaciones, resultados-de-una-importacion, como-deshacer-una-importacion
--- CUERPO (HTML) ---
<p><em>Disponible para algunas organizaciones con la versión nueva de Importaciones. Si no la ves, pide la activación a tu CSM.</em></p>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre el historial.</strong> En <strong>Data &gt; Importaciones &gt; Avanzado</strong> verás el <strong>Historial de importaciones</strong> con <strong>ID</strong>, <strong>Tipo</strong>, <strong>Archivo</strong>, <strong>Usuario</strong>, <strong>Fecha</strong>, <strong>Duración</strong>, <strong>Resultado</strong> y <strong>Estado</strong>.</li>
<li><strong>Filtra.</strong> En la primera fila, por nombre de archivo, <strong>Tipo</strong> y <strong>Estado</strong>; en la segunda, por <strong>Usuario</strong> y fechas <strong>Desde</strong> y <strong>Hasta</strong>. Borra la búsqueda con la <strong>x</strong> del campo. Mientras haya un filtro puesto, junto al título aparece "Limpiar filtros", que los borra todos.</li>
<li><strong>Abre una importación.</strong> Si aún está en <strong>Borrador</strong>, <strong>Validando</strong>, <strong>Validada</strong> o <strong>Aplicando</strong>, vuelves al asistente. Si no, se abre su detalle.</li>
<li><strong>Revisa las pestañas del detalle:</strong> <strong>Resumen</strong>, <strong>Filas</strong> (resultado y motivo de cada fila), <strong>Registros creados</strong> y <strong>Actividad</strong>.</li>
</ol>
<p>Desde el detalle puedes descargar los errores o el reporte y deshacer la importación.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo deshacer una importación
Slug: como-deshacer-una-importacion
Categoría: Data
Resumen: Aprende a deshacer una importación en AFRUS hasta 7 días después de terminada y qué se elimina y qué no.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-importaciones, resultados-de-una-importacion, como-ver-el-historial-de-importaciones
--- CUERPO (HTML) ---
<p><em>Disponible para algunas organizaciones con la versión nueva de Importaciones. En la versión anterior no se puede deshacer.</em></p>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre el detalle.</strong> En <strong>Data &gt; Importaciones &gt; Avanzado</strong>, haz clic en la fila de la importación.</li>
<li><strong>Pulsa "Deshacer importación".</strong> Aparece si la importación terminó (con o sin errores), no se deshizo antes y terminó hace como máximo 7 días.</li>
<li><strong>Lee el aviso y confirma.</strong> Verás <em>"Se deshicieron N registros."</em> y la importación pasa a <strong>Deshecha</strong>.</li>
</ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Qué se elimina?</strong> Los registros que <strong>creó</strong> la importación. Los que <strong>actualizó</strong> quedan como están.</p>
<p><strong>¿Por qué algunos registros no se deshicieron?</strong> No se eliminan las suscripciones ni las personas con actividad posterior a la importación. Aparecen en <strong>No se deshicieron</strong>.</p>
=== FIN ===
```

## English

```text
=== TUTORIAL ===
Idioma: en
Título: What imports are
Slug: what-are-imports
Categoría: Data
Resumen: Learn what AFRUS imports are and what you can upload: people, transactions, subscriptions and their charges.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-imports-for, how-to-import-a-file, how-to-import-subscriptions-and-charges, what-to-check-before-importing, import-results, how-to-view-the-import-history, how-to-undo-an-import
--- CUERPO (HTML) ---
<p><em>Available for some organizations: the new version of Imports is turned on organization by organization. If your organization has it, <strong>Data &gt; Importaciones</strong> (Imports) opens into <strong>Clásico</strong> (Classic, the previous version) and <strong>Avanzado</strong> (Advanced, the new version, with the "Nuevo" (New) badge). If Importaciones doesn't open into entries and you see the "Importar" (Import) button, your organization uses the previous version; if you want the new one, ask your CSM to turn it on. Labels are shown as they appear in the Spanish version of the console.</em></p>
<p><strong>Importing means uploading a lot of data to AFRUS at once from a file</strong>, instead of entering it one by one. You do it in <strong>Data &gt; Importaciones &gt; Avanzado</strong> (Imports &gt; Advanced, the new version) or in <strong>Data &gt; Importaciones &gt; Clásico</strong> (Imports &gt; Classic, the previous version).</p>
<p>With the new version you can import four types of data:</p>
<ul>
<li><strong>Personas</strong> (People): creates or updates donors and contacts.</li>
<li><strong>Transacciones únicas</strong> (One-off transactions): past donations, with their date, amount and status.</li>
<li><strong>Suscripciones</strong> (Subscriptions): recurring donations saved as a record only; AFRUS never charges them.</li>
<li><strong>Cargos de una suscripción</strong> (Charges of a subscription): past monthly charges of manual subscriptions already in AFRUS.</li>
</ul>
<p>In the previous version you can import <strong>Leads</strong> (contacts) and <strong>Transacciones</strong> (Transactions: donations).</p>
<p>If your organization is in Brazil and you want to upload the bank's file of paid boletos, that is done in <strong>Follow up &gt; Importaciones - itaú</strong>.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: What imports are for
Slug: what-are-imports-for
Categoría: Data
Resumen: Learn what imports are for: bringing in contacts and donation history, updating data and fixing without duplicating.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-imports, how-to-import-a-file, what-to-check-before-importing
--- CUERPO (HTML) ---
<ul>
<li><strong>Bringing your contacts from another system</strong> without typing them in.</li>
<li><strong>Loading your donation and monthly donation history,</strong> so AFRUS has each donor's full information.</li>
<li><strong>Updating people you already have.</strong> If a person in the file already exists, they are updated.</li>
<li><strong>Checking before saving</strong> (new version): AFRUS shows you what will be created, updated or skipped before writing anything.</li>
<li><strong>Fixing without duplicating and undoing</strong> (new version): when you upload a corrected file again, rows already imported are updated; and you can undo an import up to 7 days later.</li>
<li><strong>Grouping what you import</strong> with a tag to find those people later.</li>
</ul>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to import a file
Slug: how-to-import-a-file
Categoría: Data
Resumen: Learn how to import people or transactions into AFRUS with the 5-step wizard: type, file, mapping, validation and result.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-imports, what-to-check-before-importing, import-results, how-to-import-subscriptions-and-charges
--- CUERPO (HTML) ---
<p><em>Available for some organizations: the new version of Imports is turned on organization by organization. If your organization has it, <strong>Data &gt; Importaciones</strong> (Imports) opens into <strong>Clásico</strong> (Classic, the previous version) and <strong>Avanzado</strong> (Advanced, the new version, with the "Nuevo" (New) badge). If Importaciones doesn't open into entries and you see the "Importar" (Import) button, your organization uses the previous version; if you want the new one, ask your CSM to turn it on. Labels are shown as they appear in the Spanish version of the console.</em></p>
<h2>Before you start</h2>
<ul>
<li>Your role needs permission to import.</li>
<li>Your file in <strong>.xlsx</strong> or <strong>.csv</strong>, up to 20 MB, with the headers in the first row. .xls files are no longer accepted.</li>
<li>To import donations, your organization needs a manual gateway in that currency.</li>
</ul>
<h2>Step by step</h2>
<ol>
<li><strong>Open Imports.</strong> Go to <strong>Data &gt; Importaciones &gt; Avanzado</strong> (Imports &gt; Advanced) and click "Nueva importación" (New import).</li>
<li><strong>Choose the type.</strong> <strong>Personas</strong> (People) or <strong>Transacciones únicas</strong> (One-off transactions). If you want, click "Descargar plantilla" (Download template). Then "Siguiente" (Next).</li>
<li><strong>Upload the file.</strong> Drag it or click "elige un archivo" (choose a file). Nothing is uploaded until you validate.</li>
<li><strong>Match the columns.</strong> Check the <strong>Campo de Afrus</strong> (Afrus field) AFRUS suggested for each column and fill in the required ones: email or document (and, for transactions, amount, date, currency, status and payment method, in a column or as a default value).</li>
<li><strong>Review the options.</strong> The <strong>Separador decimal de los montos</strong> (Decimal separator for amounts), the consent declaration for new people, the import event (off) and the <strong>Etiqueta adicional</strong> (Additional tag). If you want, click "Guardar este mapeo" (Save this mapping).</li>
<li><strong>Validate.</strong> Click "Validar archivo" (Validate file) and check <strong>Se crearán</strong> (Will be created), <strong>Se actualizarán</strong> (Will be updated), <strong>Se omitirán</strong> (Will be skipped) and <strong>Con error</strong> (With errors). Nothing has been written yet.</li>
<li><strong>Apply.</strong> Click "Aplicar importación" (Apply import); the validation is valid for 24 hours. You can leave the page: the result stays in the history.</li>
<li><strong>Check the result</strong> and, if needed, click "Descargar reporte" (Download report).</li>
</ol>
<h2>If your organization uses the previous version</h2>
<p>Go to <strong>Data &gt; Importaciones &gt; Clásico</strong> (Imports &gt; Classic), or to <strong>Data &gt; Importaciones</strong> if your menu doesn't show Clásico and Avanzado. Click "Importar" (Import), choose <strong>Leads</strong> or <strong>Transacciones</strong>, upload the file, match each column with its field, fill in the donation details and click "Enviar" (Send). That version has no undo button, and if you import donations twice they are duplicated.</p>
<h2>Frequently asked questions</h2>
<p><strong>Can it be undone?</strong> In the new version, yes: up to 7 days after it finished, from the import's detail.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: What to check before importing
Slug: what-to-check-before-importing
Categoría: Data
Resumen: Learn how to prepare your file before importing it into AFRUS to avoid errors, duplicates and consent problems.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-imports, how-to-import-a-file, import-results
--- CUERPO (HTML) ---
<p><em>Available for some organizations: the new version of Imports is turned on organization by organization. If your organization has it, <strong>Data &gt; Importaciones</strong> (Imports) opens into <strong>Clásico</strong> (Classic, the previous version) and <strong>Avanzado</strong> (Advanced, the new version, with the "Nuevo" (New) badge). If Importaciones doesn't open into entries and you see the "Importar" (Import) button, your organization uses the previous version; if you want the new one, ask your CSM to turn it on. Labels are shown as they appear in the Spanish version of the console.</em></p>
<h2>About the file</h2>
<ul>
<li><strong>.xlsx or .csv,</strong> up to 20 MB. AFRUS only reads the first sheet of the Excel file.</li>
<li><strong>The first row must have the headers,</strong> with no empty or repeated ones.</li>
<li><strong>Dates as DD/MM/YYYY or YYYY-MM-DD,</strong> for example 25/10/2026.</li>
<li><strong>Amounts:</strong> choose the decimal separator if your amounts have thousands; in "Automático" (Automatic), an amount like 1,234 is marked as an error.</li>
<li><strong>Never include card data:</strong> AFRUS doesn't accept it.</li>
</ul>
<h2>Repeated people and donations</h2>
<ul>
<li><strong>AFRUS recognizes each person by their email or document.</strong> If they exist, it updates them; if not, it creates them.</li>
<li><strong>Uploading a file again updates, it doesn't duplicate.</strong> If the file is the same as one from the last 30 days, AFRUS warns you.</li>
</ul>
<h2>Contact permissions</h2>
<p>New people are created <strong>with no accepted communication channels</strong>, unless you tick <em>"Declaro que las personas nuevas de este archivo aceptaron recibir comunicaciones"</em> (I declare that the new people in this file agreed to receive communications). Only tick it if you have their consent. People who already exist never change their consent.</p>
<h2>If your organization uses the previous version</h2>
<p>Several rules change there: .xls is accepted, AFRUS recognizes people only by their email, each row creates a new donation (uploading the same file twice duplicates them) and importing marks each person as accepting communications on all channels. See the details in the Imports guide.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: Import results
Slug: import-results
Categoría: Data
Resumen: Learn how to read the statuses of an import in AFRUS and what to do if it finished with errors.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-imports, how-to-import-a-file, how-to-view-the-import-history, how-to-undo-an-import
--- CUERPO (HTML) ---
<p><em>Available for some organizations: the new version of Imports is turned on organization by organization. If your organization has it, <strong>Data &gt; Importaciones</strong> (Imports) opens into <strong>Clásico</strong> (Classic, the previous version) and <strong>Avanzado</strong> (Advanced, the new version, with the "Nuevo" (New) badge). If Importaciones doesn't open into entries and you see the "Importar" (Import) button, your organization uses the previous version; if you want the new one, ask your CSM to turn it on. Labels are shown as they appear in the Spanish version of the console.</em></p>
<h2>Import statuses</h2>
<ul>
<li><strong>Borrador</strong> (Draft), <strong>Validando</strong> (Validating) and <strong>Validada</strong> (Validated): nothing has been written yet.</li>
<li><strong>En cola</strong> (Queued) and <strong>Aplicando</strong> (Applying): AFRUS is saving the data.</li>
<li><strong>Terminada</strong> (Finished): no errors. <strong>Terminada con errores</strong> (Finished with errors): some rows weren't loaded.</li>
<li><strong>Fallida</strong> (Failed): it couldn't be completed. <strong>Cancelada</strong> (Canceled): you canceled it before applying. <strong>Deshecha</strong> (Undone): it was undone.</li>
</ul>
<h2>If it finished with errors</h2>
<ol>
<li><strong>Download the errors.</strong> In the import's detail click "Descargar errores" (Download errors) or "Descargar reporte" (Download report): each row has its <strong>Motivo</strong> (Reason).</li>
<li><strong>Fix your file</strong> according to the reason (for example, date not recognized or unknown currency).</li>
<li><strong>Import it again.</strong> Rows already imported are updated, not duplicated.</li>
</ol>
<h2>If your organization uses the previous version</h2>
<p>The statuses are <strong>En cola</strong> (Queued), <strong>Procesando</strong> (Processing), <strong>Finalizado</strong> (Finished) and <strong>Finalizado con errores</strong> (Finished with errors). To see the errors, click the pencil on the import; fix those rows in your file and import only those rows again.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to import subscriptions and their charges
Slug: how-to-import-subscriptions-and-charges
Categoría: Data
Resumen: Learn how to bring your monthly donation history into AFRUS as a record, without AFRUS charging them.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-imports, how-to-import-a-file, what-to-check-before-importing, import-results
--- CUERPO (HTML) ---
<p><em>Available for some organizations: you need the new version of Imports with the Suscripciones (Subscriptions) and Cargos de una suscripción (Charges of a subscription) types turned on. If you don't see them, ask your CSM to turn them on.</em></p>
<p>Imported subscriptions are saved <strong>as a manual record only: AFRUS never charges them.</strong> Charges are only recorded on manual subscriptions and nothing is charged to the donor.</p>
<h2>Before you start</h2>
<ul>
<li>Your role needs the import permission and the subscriptions permission. Otherwise, the card is disabled with <em>"Tu rol no puede importar este tipo."</em> (Your role can't import this type.)</li>
</ul>
<h2>Step by step</h2>
<ol>
<li><strong>Open the wizard.</strong> In <strong>Data &gt; Importaciones &gt; Avanzado</strong> (Imports &gt; Advanced), click "Nueva importación" (New import) and choose <strong>Suscripciones</strong> or <strong>Cargos de una suscripción</strong>.</li>
<li><strong>Upload the file</strong> and match the columns.</li>
<li><strong>Fill in the required fields.</strong> Subscriptions: email or document, amount, currency, <strong>Frecuencia</strong> (Frequency; only in a column) and <strong>Formulario</strong> (Form). Charges: <strong>Suscripción</strong> (Subscription; AFRUS id or external id), date, amount and status.</li>
<li><strong>Match the values.</strong> Frequency: <strong>Mensual</strong> (Monthly), <strong>Trimestral</strong> (Quarterly), <strong>Semestral</strong> (Semiannual) or <strong>Anual</strong> (Annual). Subscription status: <strong>Activa</strong> (Active) or <strong>Cancelada</strong> (Canceled); empty = active.</li>
<li><strong>Decide whether a donor can have several.</strong> <strong>Permitir más de una suscripción por donante</strong> (Allow more than one subscription per donor) is off: anyone who already has an active one or appears twice is skipped.</li>
<li><strong>Validate and apply.</strong> Click "Validar archivo" (Validate file), check the result, click "Aplicar importación" (Apply import) and confirm in <em>"¿Aplicar esta importación?"</em> (Apply this import?) with "Aplicar" (Apply).</li>
</ol>
<h2>Frequently asked questions</h2>
<p><strong>Which charges are not accepted?</strong> Charges of subscriptions that AFRUS charges, charges for future months and charges for months that already have one.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to view the import history
Slug: how-to-view-the-import-history
Categoría: Data
Resumen: Learn how to find your imports in AFRUS, filter them and review the detail of each one row by row.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-imports, import-results, how-to-undo-an-import
--- CUERPO (HTML) ---
<p><em>Available for some organizations with the new version of Imports. If you don't see it, ask your CSM to turn it on.</em></p>
<h2>Step by step</h2>
<ol>
<li><strong>Open the history.</strong> In <strong>Data &gt; Importaciones &gt; Avanzado</strong> (Imports &gt; Advanced) you will see the <strong>Historial de importaciones</strong> (Import history) with <strong>ID</strong>, <strong>Tipo</strong> (Type), <strong>Archivo</strong> (File), <strong>Usuario</strong> (User), <strong>Fecha</strong> (Date), <strong>Duración</strong> (Duration), <strong>Resultado</strong> (Result) and <strong>Estado</strong> (Status).</li>
<li><strong>Filter.</strong> In the first row, by file name, <strong>Tipo</strong> (Type) and <strong>Estado</strong> (Status); in the second, by <strong>Usuario</strong> (User) and the <strong>Desde</strong> (From) and <strong>Hasta</strong> (To) dates. Clear the search with the <strong>x</strong> in the field. While a filter is set, "Limpiar filtros" (Clear filters) appears next to the title and clears them all.</li>
<li><strong>Open an import.</strong> If it is still <strong>Borrador</strong> (Draft), <strong>Validando</strong> (Validating), <strong>Validada</strong> (Validated) or <strong>Aplicando</strong> (Applying), you go back to the wizard. Otherwise its detail opens.</li>
<li><strong>Review the detail tabs:</strong> <strong>Resumen</strong> (Summary), <strong>Filas</strong> (Rows: result and reason for each row), <strong>Registros creados</strong> (Created records) and <strong>Actividad</strong> (Activity).</li>
</ol>
<p>From the detail you can download the errors or the report and undo the import.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to undo an import
Slug: how-to-undo-an-import
Categoría: Data
Resumen: Learn how to undo an import in AFRUS up to 7 days after it finished, and what is deleted and what isn't.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-imports, import-results, how-to-view-the-import-history
--- CUERPO (HTML) ---
<p><em>Available for some organizations with the new version of Imports. The previous version can't undo imports.</em></p>
<h2>Step by step</h2>
<ol>
<li><strong>Open the detail.</strong> In <strong>Data &gt; Importaciones &gt; Avanzado</strong> (Imports &gt; Advanced), click the import's row.</li>
<li><strong>Click "Deshacer importación" (Undo import).</strong> It appears if the import finished (with or without errors), hasn't been undone before and finished at most 7 days ago.</li>
<li><strong>Read the notice and confirm.</strong> You will see <em>"Se deshicieron N registros."</em> (N records were undone.) and the import changes to <strong>Deshecha</strong> (Undone).</li>
</ol>
<h2>Frequently asked questions</h2>
<p><strong>What is deleted?</strong> The records the import <strong>created</strong>. The ones it <strong>updated</strong> stay as they are.</p>
<p><strong>Why were some records not undone?</strong> Subscriptions and people with activity after the import are not deleted. They appear in <strong>No se deshicieron</strong> (Not undone).</p>
=== FIN ===
```

## Português

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: O que são as importações
Slug: o-que-sao-as-importacoes
Categoría: Data
Resumen: Aprenda o que são as importações da AFRUS e o que você pode enviar: pessoas, transações, assinaturas e as cobranças delas.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: para-que-servem-as-importacoes, como-importar-um-arquivo, como-importar-assinaturas-e-cobrancas, o-que-considerar-ao-importar, resultados-de-uma-importacao, como-ver-o-historico-de-importacoes, como-desfazer-uma-importacao
--- CUERPO (HTML) ---
<p><em>Disponível para algumas organizações: a versão nova de Importações é ativada organização por organização. Se a sua organização a tem, <strong>Data &gt; Importaciones</strong> (Importações) se abre em <strong>Clásico</strong> (Clássico, a versão anterior) e <strong>Avanzado</strong> (Avançado, a versão nova, com o selo "Nuevo" (Novo)). Se Importaciones não se abre em entradas e você vê o botão "Importar", a sua organização usa a versão anterior; se quiser a nova, peça a ativação ao seu CSM. Os nomes aparecem como na versão em espanhol do console.</em></p>
<p><strong>Importar é enviar muitos dados para a AFRUS de uma vez a partir de um arquivo</strong>, em vez de cadastrá-los um por um. Você faz isso em <strong>Data &gt; Importaciones &gt; Avanzado</strong> (Importações &gt; Avançado, a versão nova) ou em <strong>Data &gt; Importaciones &gt; Clásico</strong> (Importações &gt; Clássico, a versão anterior).</p>
<p>Com a versão nova você pode importar quatro tipos de dados:</p>
<ul>
<li><strong>Personas</strong> (Pessoas): cria ou atualiza doadores e contatos.</li>
<li><strong>Transacciones únicas</strong> (Transações únicas): doações passadas, com data, valor e status.</li>
<li><strong>Suscripciones</strong> (Assinaturas): doações recorrentes salvas só como registro; a AFRUS nunca as cobra.</li>
<li><strong>Cargos de una suscripción</strong> (Cobranças de uma assinatura): cobranças mensais passadas de assinaturas manuais que já estão na AFRUS.</li>
</ul>
<p>Na versão anterior você pode importar <strong>Leads</strong> (contatos) e <strong>Transacciones</strong> (Transações: doações).</p>
<p>Se a sua organização está no Brasil e você quer enviar o arquivo de boletos pagos do banco, isso é feito em <strong>Follow up &gt; Importaciones - itaú</strong>.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Para que servem as importações
Slug: para-que-servem-as-importacoes
Categoría: Data
Resumen: Aprenda para que servem as importações: trazer contatos e histórico de doações, atualizar dados e corrigir sem duplicar.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-importacoes, como-importar-um-arquivo, o-que-considerar-ao-importar
--- CUERPO (HTML) ---
<ul>
<li><strong>Trazer seus contatos de outro sistema</strong> sem digitá-los.</li>
<li><strong>Carregar seu histórico de doações e de doações mensais,</strong> para ter na AFRUS a informação completa de cada doador.</li>
<li><strong>Atualizar dados de pessoas que você já tem.</strong> Se uma pessoa do arquivo já existe, ela é atualizada.</li>
<li><strong>Revisar antes de salvar</strong> (versão nova): a AFRUS mostra o que vai ser criado, atualizado ou ignorado antes de gravar qualquer coisa.</li>
<li><strong>Corrigir sem duplicar e desfazer</strong> (versão nova): ao enviar de novo um arquivo corrigido, as linhas já importadas são atualizadas; e você pode desfazer uma importação até 7 dias depois.</li>
<li><strong>Agrupar o que você importa</strong> com uma etiqueta para encontrar essas pessoas depois.</li>
</ul>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como importar um arquivo
Slug: como-importar-um-arquivo
Categoría: Data
Resumen: Aprenda a importar pessoas ou transações para a AFRUS com o assistente de 5 passos: tipo, arquivo, mapeamento, validação e resultado.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-importacoes, o-que-considerar-ao-importar, resultados-de-uma-importacao, como-importar-assinaturas-e-cobrancas
--- CUERPO (HTML) ---
<p><em>Disponível para algumas organizações: a versão nova de Importações é ativada organização por organização. Se a sua organização a tem, <strong>Data &gt; Importaciones</strong> (Importações) se abre em <strong>Clásico</strong> (Clássico, a versão anterior) e <strong>Avanzado</strong> (Avançado, a versão nova, com o selo "Nuevo" (Novo)). Se Importaciones não se abre em entradas e você vê o botão "Importar", a sua organização usa a versão anterior; se quiser a nova, peça a ativação ao seu CSM. Os nomes aparecem como na versão em espanhol do console.</em></p>
<h2>Antes de começar</h2>
<ul>
<li>O seu perfil precisa de permissão para importar.</li>
<li>O seu arquivo em <strong>.xlsx</strong> ou <strong>.csv</strong>, de até 20 MB, com os cabeçalhos na primeira linha. Arquivos .xls não são mais aceitos.</li>
<li>Para importar doações, a sua organização precisa de um gateway manual nessa moeda.</li>
</ul>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra Importações.</strong> Acesse <strong>Data &gt; Importaciones &gt; Avanzado</strong> (Importações &gt; Avançado) e clique em "Nueva importación" (Nova importação).</li>
<li><strong>Escolha o tipo.</strong> <strong>Personas</strong> (Pessoas) ou <strong>Transacciones únicas</strong> (Transações únicas). Se quiser, clique em "Descargar plantilla" (Baixar modelo). Depois em "Siguiente" (Próximo).</li>
<li><strong>Envie o arquivo.</strong> Arraste-o ou clique em "elige un archivo" (escolha um arquivo). Nada é enviado até você validar.</li>
<li><strong>Relacione as colunas.</strong> Confira o <strong>Campo de Afrus</strong> (Campo da Afrus) sugerido para cada coluna e preencha os obrigatórios: email ou documento (e, para transações, valor, data, moeda, status e método de pagamento, em uma coluna ou como valor padrão).</li>
<li><strong>Revise as opções.</strong> O <strong>Separador decimal de los montos</strong> (Separador decimal dos valores), a declaração de consentimento para as pessoas novas, o evento de importação (desligado) e a <strong>Etiqueta adicional</strong>. Se quiser, clique em "Guardar este mapeo" (Salvar este mapeamento).</li>
<li><strong>Valide.</strong> Clique em "Validar archivo" (Validar arquivo) e confira <strong>Se crearán</strong> (Serão criados), <strong>Se actualizarán</strong> (Serão atualizados), <strong>Se omitirán</strong> (Serão ignorados) e <strong>Con error</strong> (Com erro). Nada foi gravado ainda.</li>
<li><strong>Aplique.</strong> Clique em "Aplicar importación" (Aplicar importação); a validação vale 24 horas. Você pode sair da página: o resultado fica no histórico.</li>
<li><strong>Confira o resultado</strong> e, se precisar, clique em "Descargar reporte" (Baixar relatório).</li>
</ol>
<h2>Se a sua organização usa a versão anterior</h2>
<p>Acesse <strong>Data &gt; Importaciones &gt; Clásico</strong> (Importações &gt; Clássico), ou <strong>Data &gt; Importaciones</strong> se o seu menu não mostra Clásico e Avanzado. Clique em "Importar", escolha <strong>Leads</strong> ou <strong>Transacciones</strong>, envie o arquivo, ligue cada coluna ao seu campo, preencha os dados das doações e clique em "Enviar". Nessa versão não há botão para desfazer, e se você importar doações duas vezes elas ficam duplicadas.</p>
<h2>Perguntas frequentes</h2>
<p><strong>Dá para desfazer?</strong> Na versão nova, sim: até 7 dias depois de concluída, no detalhe da importação.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: O que considerar ao importar
Slug: o-que-considerar-ao-importar
Categoría: Data
Resumen: Aprenda a preparar o seu arquivo antes de importá-lo para a AFRUS e evitar erros, duplicados e problemas de consentimento.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-importacoes, como-importar-um-arquivo, resultados-de-uma-importacao
--- CUERPO (HTML) ---
<p><em>Disponível para algumas organizações: a versão nova de Importações é ativada organização por organização. Se a sua organização a tem, <strong>Data &gt; Importaciones</strong> (Importações) se abre em <strong>Clásico</strong> (Clássico, a versão anterior) e <strong>Avanzado</strong> (Avançado, a versão nova, com o selo "Nuevo" (Novo)). Se Importaciones não se abre em entradas e você vê o botão "Importar", a sua organização usa a versão anterior; se quiser a nova, peça a ativação ao seu CSM. Os nomes aparecem como na versão em espanhol do console.</em></p>
<h2>Sobre o arquivo</h2>
<ul>
<li><strong>.xlsx ou .csv,</strong> de até 20 MB. A AFRUS só lê a primeira aba do Excel.</li>
<li><strong>A primeira linha deve ter os cabeçalhos,</strong> sem vazios nem repetidos.</li>
<li><strong>Datas como DD/MM/AAAA ou AAAA-MM-DD,</strong> por exemplo 25/10/2026.</li>
<li><strong>Valores:</strong> escolha o separador decimal se os seus valores tiverem milhares; no "Automático", um valor como 1,234 é marcado como erro.</li>
<li><strong>Nunca inclua dados de cartão:</strong> a AFRUS não os aceita.</li>
</ul>
<h2>Pessoas e doações repetidas</h2>
<ul>
<li><strong>A AFRUS reconhece cada pessoa pelo e-mail ou pelo documento.</strong> Se já existe, atualiza; se não, cria.</li>
<li><strong>Enviar um arquivo de novo atualiza, não duplica.</strong> Se o arquivo for igual a um dos últimos 30 dias, a AFRUS avisa.</li>
</ul>
<h2>Permissões de contato</h2>
<p>As pessoas novas são criadas <strong>sem canais de comunicação aceitos</strong>, a menos que você marque <em>"Declaro que las personas nuevas de este archivo aceptaron recibir comunicaciones"</em> (Declaro que as pessoas novas deste arquivo aceitaram receber comunicações). Marque só se tiver o consentimento delas. As pessoas que já existem nunca mudam o consentimento.</p>
<h2>Se a sua organização usa a versão anterior</h2>
<p>Lá várias regras mudam: o .xls é aceito, a AFRUS reconhece as pessoas só pelo e-mail, cada linha cria uma doação nova (enviar o mesmo arquivo duas vezes as duplica) e, ao importar, cada pessoa é marcada como aceitando comunicações por todos os canais. Veja os detalhes no guia de Importações.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Resultados de uma importação
Slug: resultados-de-uma-importacao
Categoría: Data
Resumen: Aprenda a ler os status de uma importação na AFRUS e o que fazer se ela terminou com erros.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-importacoes, como-importar-um-arquivo, como-ver-o-historico-de-importacoes, como-desfazer-uma-importacao
--- CUERPO (HTML) ---
<p><em>Disponível para algumas organizações: a versão nova de Importações é ativada organização por organização. Se a sua organização a tem, <strong>Data &gt; Importaciones</strong> (Importações) se abre em <strong>Clásico</strong> (Clássico, a versão anterior) e <strong>Avanzado</strong> (Avançado, a versão nova, com o selo "Nuevo" (Novo)). Se Importaciones não se abre em entradas e você vê o botão "Importar", a sua organização usa a versão anterior; se quiser a nova, peça a ativação ao seu CSM. Os nomes aparecem como na versão em espanhol do console.</em></p>
<h2>Status de uma importação</h2>
<ul>
<li><strong>Borrador</strong> (Rascunho), <strong>Validando</strong> e <strong>Validada:</strong> nada foi gravado ainda.</li>
<li><strong>En cola</strong> (Na fila) e <strong>Aplicando:</strong> a AFRUS está salvando os dados.</li>
<li><strong>Terminada</strong> (Concluída): sem erros. <strong>Terminada con errores</strong> (Concluída com erros): algumas linhas não foram carregadas.</li>
<li><strong>Fallida</strong> (Falhou): não pôde ser concluída. <strong>Cancelada:</strong> você a cancelou antes de aplicar. <strong>Deshecha</strong> (Desfeita): foi desfeita.</li>
</ul>
<h2>Se terminou com erros</h2>
<ol>
<li><strong>Baixe os erros.</strong> No detalhe da importação, clique em "Descargar errores" (Baixar erros) ou "Descargar reporte" (Baixar relatório): cada linha traz o seu <strong>Motivo</strong>.</li>
<li><strong>Corrija o seu arquivo</strong> conforme o motivo (por exemplo, data não reconhecida ou moeda desconhecida).</li>
<li><strong>Importe de novo.</strong> As linhas já importadas são atualizadas, não duplicadas.</li>
</ol>
<h2>Se a sua organização usa a versão anterior</h2>
<p>Os status são <strong>En cola</strong> (Na fila), <strong>Procesando</strong> (Processando), <strong>Finalizado</strong> e <strong>Finalizado con errores</strong> (Finalizado com erros). Para ver os erros, clique no lápis da importação; corrija essas linhas no seu arquivo e importe de novo só essas linhas.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como importar assinaturas e as cobranças delas
Slug: como-importar-assinaturas-e-cobrancas
Categoría: Data
Resumen: Aprenda a trazer para a AFRUS o seu histórico de doações mensais como registro, sem que a AFRUS as cobre.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-importacoes, como-importar-um-arquivo, o-que-considerar-ao-importar, resultados-de-uma-importacao
--- CUERPO (HTML) ---
<p><em>Disponível para algumas organizações: você precisa da versão nova de Importações com os tipos Suscripciones (Assinaturas) e Cargos de una suscripción (Cobranças de uma assinatura) ativados. Se não os vê, peça a ativação ao seu CSM.</em></p>
<p>As assinaturas importadas são salvas <strong>só como registro manual: a AFRUS nunca as cobra.</strong> As cobranças são registradas só em assinaturas manuais e nada é cobrado do doador.</p>
<h2>Antes de começar</h2>
<ul>
<li>O seu perfil precisa da permissão para importar e da permissão de assinaturas. Se não, o cartão fica desativado com <em>"Tu rol no puede importar este tipo."</em> (O seu perfil não pode importar este tipo.)</li>
</ul>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra o assistente.</strong> Em <strong>Data &gt; Importaciones &gt; Avanzado</strong> (Importações &gt; Avançado), clique em "Nueva importación" (Nova importação) e escolha <strong>Suscripciones</strong> ou <strong>Cargos de una suscripción</strong>.</li>
<li><strong>Envie o arquivo</strong> e relacione as colunas.</li>
<li><strong>Preencha os obrigatórios.</strong> Assinaturas: email ou documento, valor, moeda, <strong>Frecuencia</strong> (Frequência; só em uma coluna) e <strong>Formulario</strong> (Formulário). Cobranças: <strong>Suscripción</strong> (Assinatura; id da AFRUS ou id externo), data, valor e status.</li>
<li><strong>Relacione os valores.</strong> Frequência: <strong>Mensual</strong> (Mensal), <strong>Trimestral</strong>, <strong>Semestral</strong> ou <strong>Anual</strong>. Status da assinatura: <strong>Activa</strong> (Ativa) ou <strong>Cancelada</strong>; vazio = ativa.</li>
<li><strong>Decida se um doador pode ter várias.</strong> <strong>Permitir más de una suscripción por donante</strong> (Permitir mais de uma assinatura por doador) vem desligada: quem já tem uma ativa ou aparece duas vezes é ignorado.</li>
<li><strong>Valide e aplique.</strong> Clique em "Validar archivo" (Validar arquivo), confira o resultado, clique em "Aplicar importación" (Aplicar importação) e confirme em <em>"¿Aplicar esta importación?"</em> (Aplicar esta importação?) com "Aplicar".</li>
</ol>
<h2>Perguntas frequentes</h2>
<p><strong>Quais cobranças não são aceitas?</strong> As de assinaturas que a AFRUS cobra, as de meses futuros e as de meses que já têm uma cobrança.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como ver o histórico de importações
Slug: como-ver-o-historico-de-importacoes
Categoría: Data
Resumen: Aprenda a encontrar as suas importações na AFRUS, filtrá-las e revisar o detalhe de cada uma linha por linha.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-importacoes, resultados-de-uma-importacao, como-desfazer-uma-importacao
--- CUERPO (HTML) ---
<p><em>Disponível para algumas organizações com a versão nova de Importações. Se você não a vê, peça a ativação ao seu CSM.</em></p>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra o histórico.</strong> Em <strong>Data &gt; Importaciones &gt; Avanzado</strong> (Importações &gt; Avançado) você verá o <strong>Historial de importaciones</strong> (Histórico de importações) com <strong>ID</strong>, <strong>Tipo</strong>, <strong>Archivo</strong> (Arquivo), <strong>Usuario</strong> (Usuário), <strong>Fecha</strong> (Data), <strong>Duración</strong> (Duração), <strong>Resultado</strong> e <strong>Estado</strong> (Status).</li>
<li><strong>Filtre.</strong> Na primeira linha, por nome do arquivo, <strong>Tipo</strong> e <strong>Estado</strong> (Status); na segunda, por <strong>Usuario</strong> (Usuário) e as datas <strong>Desde</strong> (De) e <strong>Hasta</strong> (Até). Apague a busca com o <strong>x</strong> do campo. Enquanto houver um filtro, ao lado do título aparece "Limpiar filtros" (Limpar filtros), que apaga todos.</li>
<li><strong>Abra uma importação.</strong> Se ainda estiver em <strong>Borrador</strong> (Rascunho), <strong>Validando</strong>, <strong>Validada</strong> ou <strong>Aplicando</strong>, você volta ao assistente. Se não, abre o detalhe.</li>
<li><strong>Revise as abas do detalhe:</strong> <strong>Resumen</strong> (Resumo), <strong>Filas</strong> (Linhas: resultado e motivo de cada linha), <strong>Registros creados</strong> (Registros criados) e <strong>Actividad</strong> (Atividade).</li>
</ol>
<p>No detalhe você pode baixar os erros ou o relatório e desfazer a importação.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como desfazer uma importação
Slug: como-desfazer-uma-importacao
Categoría: Data
Resumen: Aprenda a desfazer uma importação na AFRUS até 7 dias depois de concluída, e o que é excluído e o que não é.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-as-importacoes, resultados-de-uma-importacao, como-ver-o-historico-de-importacoes
--- CUERPO (HTML) ---
<p><em>Disponível para algumas organizações com a versão nova de Importações. Na versão anterior não é possível desfazer.</em></p>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra o detalhe.</strong> Em <strong>Data &gt; Importaciones &gt; Avanzado</strong> (Importações &gt; Avançado), clique na linha da importação.</li>
<li><strong>Clique em "Deshacer importación" (Desfazer importação).</strong> Aparece se a importação terminou (com ou sem erros), não foi desfeita antes e terminou há no máximo 7 dias.</li>
<li><strong>Leia o aviso e confirme.</strong> Você verá <em>"Se deshicieron N registros."</em> (N registros foram desfeitos.) e a importação passa para <strong>Deshecha</strong> (Desfeita).</li>
</ol>
<h2>Perguntas frequentes</h2>
<p><strong>O que é excluído?</strong> Os registros que a importação <strong>criou</strong>. Os que ela <strong>atualizou</strong> ficam como estão.</p>
<p><strong>Por que alguns registros não foram desfeitos?</strong> Não são excluídas as assinaturas nem as pessoas com atividade posterior à importação. Elas aparecem em <strong>No se deshicieron</strong> (Não desfeitos).</p>
=== FIN ===
```
