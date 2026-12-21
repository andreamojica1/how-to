# Boleto Itaú — tutoriales web (afrus.ai/howto)

Un bloque por tutorial, listo para pegar. Orden: español, inglés, portugués.

## Español

```text
=== TUTORIAL ===
Idioma: es
Título: Qué es Boleto Itaú
Slug: que-es-boleto-itau
Categoría: Follow up
Resumen: Aprende qué es Boleto Itaú: el tablero donde generas y sigues los lotes de boletos del banco Itaú en Brasil, hasta su pago.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: para-que-sirve-boleto-itau, como-se-generan-los-boletos-itau, como-leer-el-tablero-de-boletos-itau, como-recuperar-boletos-pagados-sin-donacion, como-volver-a-generar-una-remesa, como-revisar-un-lote-de-boletos, que-son-las-importaciones-itau
--- CUERPO (HTML) ---
<p><strong>Boleto Itaú es el tablero donde generas y sigues los lotes de boletos bancarios del banco Itaú (Brasil): cuántos llegan al banco, cuántos se registran y cuántos se pagan.</strong></p>
<p>Cada lote prepara un boleto por persona, en reales (BRL), y produce el archivo "remessa" que se envía al banco. Cuando el banco devuelve su respuesta y la cargas en <strong>Follow up &gt; Importaciones - itaú</strong>, el tablero muestra qué pasó con cada boleto: si el banco lo registró, lo rechazó, lo dio de baja o se pagó.</p>
<p>La encuentras en <strong>Follow up &gt; Boleto Itaú</strong> y también en <strong>Trackers &gt; Boletos Itaú</strong>: es la misma pantalla, <strong>Procesos de generación de boleto</strong>.</p>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Está disponible para todas las organizaciones?</strong> Generar boletos solo está disponible para organizaciones con país Brasil. El menú aparece en todas, pero la opción para generarlos solo se muestra en las de Brasil.</p>
<p><strong>¿Es lo mismo que un boleto Pagar.me?</strong> No. Aquí AFRUS prepara el archivo y el banco Itaú emite los boletos. Los boletos Pagar.me de un segmento se siguen en <strong>Trackers &gt; Boletos Pagar.me</strong>.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Para qué sirve Boleto Itaú
Slug: para-que-sirve-boleto-itau
Categoría: Follow up
Resumen: Aprende para qué sirve Boleto Itaú: generar boletos en lote, medir cuántos se pagan y recuperar los que quedaron con problemas.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-es-boleto-itau, como-leer-el-tablero-de-boletos-itau, como-recuperar-boletos-pagados-sin-donacion, como-revisar-un-lote-de-boletos
--- CUERPO (HTML) ---
<ul>
<li><strong>Generar boletos en lote</strong> para un segmento o un grupo de personas, con un vencimiento común. Desde Segmentos, cada persona paga su propio monto si lo tiene.</li>
<li><strong>Obtener el archivo remessa</strong> de cada lote para enviarlo al banco.</li>
<li><strong>Medir la eficacia del cobro</strong> con indicadores como <strong>Tasa de registro</strong>, <strong>Tasa de pago</strong> y <strong>Recaudado</strong>, un embudo de la generación al pago y gráficos por mes o semana.</li>
<li><strong>Recuperar boletos con problemas</strong>: registrar la donación de boletos pagados que no quedaron como donación y volver a generar la remesa de los que no llegaron al banco.</li>
<li><strong>Revisar cada lote boleto por boleto</strong>, con su etapa y su motivo, y exportarlo a CSV.</li>
</ul>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Qué significa "Pagado, no registrado"?</strong> El banco confirmó el boleto como pagado, pero no quedó como donación en AFRUS, normalmente porque a la persona le faltan datos como CEP o documento. Puedes corregirlos y registrar la donación desde el tablero.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo funciona Boleto Itaú y cómo se generan los boletos
Slug: como-se-generan-los-boletos-itau
Categoría: Follow up
Resumen: Aprende a generar boletos Itaú en lote para un segmento, descargar el archivo remessa y seguir su cobro en AFRUS.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-es-boleto-itau, como-leer-el-tablero-de-boletos-itau, como-revisar-un-lote-de-boletos, como-crear-una-importacion-itau, como-generar-el-archivo-de-remesa-cnab
--- CUERPO (HTML) ---
<p>El recorrido tiene cuatro momentos: generas el lote en AFRUS, descargas el archivo remessa y lo envías al banco (fuera de AFRUS), el banco te entrega un archivo de retorno, y lo cargas en <strong>Follow up &gt; Importaciones - itaú</strong> para registrar las donaciones pagadas.</p>
<h2>Antes de empezar</h2>
<ul>
<li><strong>Tu organización debe ser de Brasil.</strong></li>
<li><strong>Cada persona necesita CEP, tipo de documento, número de documento y dirección.</strong> Si falta alguno, su boleto queda como No emitido.</li>
<li><strong>Descargar el archivo requiere el permiso bancario</strong> (operaciones bancarias de transacciones).</li>
</ul>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre Boleto Itaú.</strong> Entra a <strong>Follow up &gt; Boleto Itaú</strong> y pulsa "Crear Boleto Remessa". Te lleva a <strong>Segmentos</strong>.</li>
<li><strong>Elige el segmento.</strong> Selecciónalo y abre <strong>Acciones</strong> &gt; <strong>Archivo de remesa bancaria (CNAB)</strong>. También puedes hacerlo desde <strong>Personas</strong>, con personas seleccionadas.</li>
<li><strong>Define monto y vencimiento.</strong> Desde Segmentos, completa <strong>Monto para quien no tenga uno propio (BRL)</strong>: cada persona paga su propio monto si lo tiene (mínimo R$ 2,99). Desde Personas, el <strong>Monto (BRL)</strong> es el mismo para todos. Elige la <strong>Fecha de vencimiento</strong> (posterior a hoy; por defecto, dentro de 3 meses).</li>
<li><strong>Crea el archivo.</strong> Pulsa "Crear archivo de remessa". En unos minutos el lote estará listo.</li>
<li><strong>Descarga el archivo.</strong> En la tabla <strong>Lotes</strong> del tablero, abre el menú de tres puntos del lote, elige "Descargar" y envíalo al banco.</li>
<li><strong>Sigue el cobro.</strong> Cuando cargues el retorno del banco, el tablero y el detalle del lote muestran la etapa de cada boleto.</li>
</ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿AFRUS envía el archivo al banco?</strong> No. Lo descargas y lo envías al banco por fuera de AFRUS.</p>
<p><strong>¿La pantalla se actualiza sola?</strong> No. Vuelve a cargarla para ver el avance del lote.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo leer el tablero de Boleto Itaú
Slug: como-leer-el-tablero-de-boletos-itau
Categoría: Follow up
Resumen: Aprende a leer el tablero de Boleto Itaú: totales históricos, período, indicadores, embudo, gráficos, motivos y lotes.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-es-boleto-itau, como-recuperar-boletos-pagados-sin-donacion, como-volver-a-generar-una-remesa, como-revisar-un-lote-de-boletos
--- CUERPO (HTML) ---
<p>Entra a <strong>Follow up &gt; Boleto Itaú</strong> (o <strong>Trackers &gt; Boletos Itaú</strong>). El tablero se lee de arriba abajo.</p>
<h2>Paso a paso</h2>
<ol>
<li><strong>Mira los Totales históricos.</strong> Seis cifras de todos tus lotes desde el inicio. No dependen del filtro de fechas.</li>
<li><strong>Elige el período.</strong> En <strong>Período</strong> elige <strong>Últimos 30 días</strong>, <strong>Últimos 90 días</strong> (por defecto), <strong>Este mes</strong>, <strong>Mes anterior</strong>, <strong>Este año</strong>, <strong>Todo</strong> o <strong>Personalizado</strong> (con <strong>Desde</strong>, <strong>Hasta</strong> y "Aplicar"). Todo lo que sigue usa solo los lotes creados en ese período.</li>
<li><strong>Revisa las alertas.</strong> Los avisos de boletos pagados sin donación o sin archivo remessa tienen el botón "Revisar".</li>
<li><strong>Lee los ocho indicadores.</strong> <strong>Boletos generados</strong>, <strong>En archivo remessa</strong>, <strong>Tasa de registro</strong>, <strong>Tasa de pago</strong>, <strong>Recaudado</strong>, <strong>Tasa de rechazo</strong>, <strong>Días hasta el pago</strong> y <strong>Sin respuesta a 30 días</strong>. Cada tarjeta tiene su ayuda.</li>
<li><strong>Sigue el embudo.</strong> <strong>De la generación al pago</strong> muestra cuántos boletos avanzan en cada paso, hasta <strong>Pagados en el banco</strong>.</li>
<li><strong>Mira los gráficos.</strong> <strong>Resultados por creación del lote</strong> (por "Mes" o "Semana") y <strong>Pagos por fecha de pago</strong>, con <strong>Cantidad</strong> / <strong>Monto</strong> y <strong>Tabla</strong> / <strong>Gráfico</strong>.</li>
<li><strong>Revisa los motivos y los lotes.</strong> En <strong>Motivos principales</strong>, haz clic en una fila para ver esos boletos. La tabla <strong>Lotes</strong> muestra el resultado de cada lote.</li>
</ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Qué significa "Sin respuesta a 30 días"?</strong> Boletos en archivo de lotes con más de 30 días que todavía no tienen respuesta del banco. Confirma que el archivo llegó al banco y que cargaste el retorno.</p>
<p><strong>¿Cómo cuenta las fechas el período?</strong> Por la fecha de creación del lote, en días UTC. Un lote creado tarde en la noche, hora de Brasil, puede contar en el día siguiente.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo recuperar boletos pagados sin donación
Slug: como-recuperar-boletos-pagados-sin-donacion
Categoría: Follow up
Resumen: Aprende a corregir los datos de la persona y registrar la donación de los boletos Itaú que el banco informó como pagados.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-es-boleto-itau, como-leer-el-tablero-de-boletos-itau, como-volver-a-generar-una-remesa, como-revisar-un-lote-de-boletos
--- CUERPO (HTML) ---
<p>A veces el banco informa un boleto como pagado, pero AFRUS no puede registrar la donación, casi siempre porque a la persona le faltan datos como el CEP o el documento.</p>
<h2>Antes de empezar</h2>
<ul><li><strong>Necesitas el permiso bancario</strong> (operaciones bancarias de transacciones). Sin él, la lista se ve pero no puedes actuar.</li></ul>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre la lista.</strong> En <strong>Follow up &gt; Boleto Itaú</strong>, en la alerta de boletos pagados sin donación, pulsa "Revisar". Se abre <strong>Pagados sin donación</strong>.</li>
<li><strong>Filtra si lo necesitas.</strong> Usa <strong>Etapas</strong> y <strong>Motivo</strong>, o "Exportar CSV".</li>
<li><strong>Corrige los datos.</strong> Pulsa el icono <strong>Corregir datos del lead</strong>, completa <strong>CEP</strong>, <strong>tipo de documento</strong>, <strong>documento</strong>, <strong>dirección</strong> o <strong>Complemento de la dirección</strong>, y pulsa "Guardar". El cambio queda en el historial de la persona.</li>
<li><strong>Registra la donación.</strong> Pulsa "Registrar donación" en la fila, o selecciona varias y pulsa "Registrar N donaciones".</li>
<li><strong>Confirma.</strong> Revisa cuántos se registran y cuántos se saltan y por qué, y pulsa "Registrar N".</li>
</ol>
<p>Los boletos registrados pasan a la etapa <strong>Cobrado</strong>.</p>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Puede quedar una donación duplicada?</strong> No. Un boleto que ya tiene donación nunca recibe una segunda.</p>
<p><strong>¿Se puede deshacer?</strong> No desde esta pantalla: la donación queda registrada.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo volver a generar la remesa de boletos sin archivo
Slug: como-volver-a-generar-una-remesa
Categoría: Follow up
Resumen: Aprende a reenviar al banco, en un lote nuevo, los boletos Itaú válidos que no llegaron a un archivo remessa.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-es-boleto-itau, como-leer-el-tablero-de-boletos-itau, como-recuperar-boletos-pagados-sin-donacion, como-revisar-un-lote-de-boletos
--- CUERPO (HTML) ---
<p>Hay boletos válidos que no llegaron a un archivo remessa, porque su lote falló o quedó trabado, y boletos que no se emitieron por falta de datos. Puedes enviarlos de nuevo en un lote nuevo.</p>
<h2>Antes de empezar</h2>
<ul><li><strong>Necesitas el permiso bancario</strong> (operaciones bancarias de transacciones).</li></ul>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre la lista.</strong> En <strong>Follow up &gt; Boleto Itaú</strong>, en la alerta de boletos válidos sin archivo remessa, pulsa "Revisar". También puedes usar "Volver a generar remesa" en el detalle de un lote.</li>
<li><strong>Corrige los datos si hace falta.</strong> Usa el icono <strong>Corregir datos del lead</strong> y pulsa "Guardar".</li>
<li><strong>Elige los boletos.</strong> Pulsa "Generar remesa" en una fila, o selecciona varias y pulsa "Generar remesa para N".</li>
<li><strong>Define el nuevo vencimiento.</strong> En <strong>Generar una nueva remesa</strong>, elige el <strong>Nuevo vencimiento</strong> (posterior a hoy) y revisa el resumen.</li>
<li><strong>Confirma.</strong> Pulsa "Generar para N". Cuando el lote nuevo esté listo, descárgalo y envíalo al banco.</li>
</ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Qué conserva el lote nuevo?</strong> El formulario, la campaña y el monto del original.</p>
<p><strong>¿Se puede deshacer?</strong> No. Los boletos originales quedan como <strong>Reemitido</strong> y se cuentan en el lote nuevo.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo revisar un lote de boletos Itaú
Slug: como-revisar-un-lote-de-boletos
Categoría: Follow up
Resumen: Aprende a abrir un lote de boletos Itaú, ver en qué etapa está cada boleto y por qué, filtrar por etapa y exportar a CSV.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-es-boleto-itau, como-leer-el-tablero-de-boletos-itau, como-recuperar-boletos-pagados-sin-donacion, como-volver-a-generar-una-remesa
--- CUERPO (HTML) ---
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre el lote.</strong> En <strong>Follow up &gt; Boleto Itaú</strong>, tabla <strong>Lotes</strong>, haz clic en el número del lote o elige "Ver detalle por lead" en el menú de tres puntos.</li>
<li><strong>Mira las etapas.</strong> En <strong>Qué pasó con cada boleto</strong> hay una tarjeta por etapa, con cantidad y monto.</li>
<li><strong>Revisa la eficacia.</strong> <strong>Eficacia del lote</strong> muestra los ocho indicadores del tablero, solo para ese lote.</li>
<li><strong>Revisa los motivos.</strong> La tabla <strong>Motivos</strong> muestra cada etapa con su motivo y cantidad.</li>
<li><strong>Filtra por etapa.</strong> Haz clic en una tarjeta o usa <strong>Etapa:</strong>. Cada fila enlaza con la persona y, si hay, con la donación.</li>
<li><strong>Exporta.</strong> Pulsa "Exportar CSV" (o "Exportar CSV" de la etapa filtrada). Requiere el permiso bancario.</li>
</ol>
<h2>Etapas de un boleto</h2>
<ul>
<li><strong>No emitido</strong>: no entró al archivo por falta de monto o de datos.</li>
<li><strong>En proceso</strong>: el lote todavía está generando su archivo.</li>
<li><strong>Lote fallido</strong>: el boleto era válido, pero el lote falló.</li>
<li><strong>Sin retorno</strong>: todavía no se cargó la respuesta del banco.</li>
<li><strong>Registrado por el banco</strong>: registrado, aún sin pago.</li>
<li><strong>Rechazado</strong> o <strong>Dado de baja</strong>: el banco lo rechazó o lo dio de baja sin pago.</li>
<li><strong>Cobrado</strong>: pagado y registrado como donación.</li>
<li><strong>Pagado, no registrado</strong>: pagado, pero sin donación en AFRUS.</li>
<li><strong>Reemitido</strong>: se reenvió en un lote más nuevo.</li>
</ul>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Qué hago si el lote falló?</strong> El detalle muestra el motivo. Si falta la configuración de boleto de la organización, escribe a soporte de AFRUS; si faltan datos o monto, corrígelos y vuelve a generar la remesa.</p>
=== FIN ===
```

## English

```text
=== TUTORIAL ===
Idioma: en
Título: What Boleto Itaú is
Slug: what-is-boleto-itau
Categoría: Follow up
Resumen: Learn what Boleto Itaú is: the dashboard where you generate and track batches of Itaú bank boletos in Brazil, up to payment.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-boleto-itau-for, how-boleto-itau-works, how-to-read-the-boleto-itau-dashboard, how-to-recover-paid-boletos-without-a-donation, how-to-generate-a-remessa-again, how-to-review-a-boleto-batch, what-are-itau-imports
--- CUERPO (HTML) ---
<p><strong>Boleto Itaú is the dashboard where you generate and track batches of Itaú bank boletos (Brazil): how many reach the bank, how many are registered and how many get paid.</strong> A boleto is a Brazilian bank payment slip.</p>
<p>Each batch prepares one boleto per person, in Brazilian reais (BRL), and produces the "remessa" file that is sent to the bank. When the bank sends back its response and you upload it in <strong>Follow up &gt; Importaciones - itaú</strong> (Follow up &gt; Imports - itaú), the dashboard shows what happened to each boleto: registered, rejected, written off or paid.</p>
<p>You will find it in <strong>Follow up &gt; Boleto Itaú</strong> and also in <strong>Trackers &gt; Boletos Itaú</strong>: it is the same screen, <strong>Procesos de generación de boleto</strong> (Boleto generation processes).</p>
<h2>Frequently asked questions</h2>
<p><strong>Is it available to every organization?</strong> Generating boletos is only available for organizations whose country is Brazil. The menu appears for all, but the option to generate them only shows for Brazilian ones.</p>
<p><strong>Is it the same as a Pagar.me boleto?</strong> No. Here AFRUS prepares the file and Itaú bank issues the boletos. Pagar.me boletos for a segment are tracked in <strong>Trackers &gt; Boletos Pagar.me</strong> (Trackers &gt; Pagar.me boletos).</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: What Boleto Itaú is for
Slug: what-is-boleto-itau-for
Categoría: Follow up
Resumen: Learn what Boleto Itaú is for: generating boletos in batches, measuring how many get paid and recovering the ones with problems.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-boleto-itau, how-to-read-the-boleto-itau-dashboard, how-to-recover-paid-boletos-without-a-donation, how-to-review-a-boleto-batch
--- CUERPO (HTML) ---
<ul>
<li><strong>Generating boletos in batches</strong> for a segment or a group of people, with a common due date. From Segments, each person pays their own amount if they have one.</li>
<li><strong>Getting the remessa file</strong> for each batch to send to the bank.</li>
<li><strong>Measuring collection performance</strong> with indicators such as <strong>Tasa de registro</strong> (Registration rate), <strong>Tasa de pago</strong> (Payment rate) and <strong>Recaudado</strong> (Collected), a funnel from generation to payment and charts by month or week.</li>
<li><strong>Recovering problem boletos</strong>: registering the donation of paid boletos that were not recorded, and generating the remessa again for those that never reached the bank.</li>
<li><strong>Reviewing each batch boleto by boleto</strong>, with its stage and reason, and exporting it to CSV.</li>
</ul>
<h2>Frequently asked questions</h2>
<p><strong>What does "Pagado, no registrado" (Paid, not recorded) mean?</strong> The bank confirmed the boleto as paid, but it wasn't recorded as a donation in AFRUS, usually because the person is missing data such as CEP or document. You can fix it and register the donation from the dashboard.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How Boleto Itaú works and how boletos are generated
Slug: how-boleto-itau-works
Categoría: Follow up
Resumen: Learn how to generate Itaú boletos in batches for a segment, download the remessa file and track collection in AFRUS.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-boleto-itau, how-to-read-the-boleto-itau-dashboard, how-to-review-a-boleto-batch, how-to-create-an-itau-import, how-to-generate-the-cnab-remittance-file
--- CUERPO (HTML) ---
<p>The journey has four moments: you generate the batch in AFRUS, download the remessa file and send it to the bank (outside AFRUS), the bank gives you a return file, and you upload it in <strong>Follow up &gt; Importaciones - itaú</strong> (Follow up &gt; Imports - itaú) to record the paid donations.</p>
<h2>Before you start</h2>
<ul>
<li><strong>Your organization must be in Brazil.</strong></li>
<li><strong>Each person needs a CEP, document type, document number and address.</strong> If any is missing, their boleto is <strong>No emitido</strong> (Not issued).</li>
<li><strong>Downloading the file requires the banking permission</strong> (transaction banking operations).</li>
</ul>
<h2>Step by step</h2>
<ol>
<li><strong>Open Boleto Itaú.</strong> Go to <strong>Follow up &gt; Boleto Itaú</strong> and click "Crear Boleto Remessa" (Create Boleto Remessa). It takes you to <strong>Segmentos</strong> (Segments).</li>
<li><strong>Choose the segment.</strong> Select it and open <strong>Acciones</strong> (Actions) &gt; <strong>Archivo de remesa bancaria (CNAB)</strong> (Bank remittance file (CNAB)). You can also do it from <strong>Personas</strong> (People), with people selected.</li>
<li><strong>Set amount and due date.</strong> From Segmentos, fill in <strong>Monto para quien no tenga uno propio (BRL)</strong> (Amount for those without their own (BRL)): each person pays their own amount if they have one (minimum R$ 2.99). From Personas, <strong>Monto (BRL)</strong> (Amount (BRL)) is the same for everyone. Choose the <strong>Fecha de vencimiento</strong> (Expiration date) (after today; by default, 3 months from now).</li>
<li><strong>Create the file.</strong> Click "Crear archivo de remessa" (Create remessa file). In a few minutes the batch will be ready.</li>
<li><strong>Download the file.</strong> In the dashboard's <strong>Lotes</strong> (Batches) table, open the batch's three-dot menu, choose "Descargar" (Download) and send it to the bank.</li>
<li><strong>Track collection.</strong> Once you upload the bank's return file, the dashboard and the batch detail show each boleto's stage.</li>
</ol>
<h2>Frequently asked questions</h2>
<p><strong>Does AFRUS send the file to the bank?</strong> No. You download it and send it to the bank outside AFRUS.</p>
<p><strong>Does the screen refresh by itself?</strong> No. Reload it to see the batch's progress.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to read the Boleto Itaú dashboard
Slug: how-to-read-the-boleto-itau-dashboard
Categoría: Follow up
Resumen: Learn to read the Boleto Itaú dashboard: historical totals, period, indicators, funnel, charts, reasons and batches.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-boleto-itau, how-to-recover-paid-boletos-without-a-donation, how-to-generate-a-remessa-again, how-to-review-a-boleto-batch
--- CUERPO (HTML) ---
<p>Go to <strong>Follow up &gt; Boleto Itaú</strong> (or <strong>Trackers &gt; Boletos Itaú</strong>). The dashboard reads from top to bottom.</p>
<h2>Step by step</h2>
<ol>
<li><strong>Look at the Totales históricos (Historical totals).</strong> Six figures for all your batches since the start. They are not affected by the date filter.</li>
<li><strong>Choose the period.</strong> In <strong>Período</strong> (Period) choose <strong>Últimos 30 días</strong> (Last 30 days), <strong>Últimos 90 días</strong> (Last 90 days, default), <strong>Este mes</strong> (This month), <strong>Mes anterior</strong> (Previous month), <strong>Este año</strong> (This year), <strong>Todo</strong> (All) or <strong>Personalizado</strong> (Custom) (with <strong>Desde</strong> (From), <strong>Hasta</strong> (To) and "Aplicar" (Apply)). Everything below uses only the batches created in that period.</li>
<li><strong>Check the alerts.</strong> Notices about paid boletos without a donation or without a remessa file have a "Revisar" (Review) button.</li>
<li><strong>Read the eight indicators.</strong> <strong>Boletos generados</strong> (Boletos generated), <strong>En archivo remessa</strong> (In a remessa file), <strong>Tasa de registro</strong> (Registration rate), <strong>Tasa de pago</strong> (Payment rate), <strong>Recaudado</strong> (Collected), <strong>Tasa de rechazo</strong> (Rejection rate), <strong>Días hasta el pago</strong> (Days to payment) and <strong>Sin respuesta a 30 días</strong> (No answer after 30 days). Each card has its own tooltip.</li>
<li><strong>Follow the funnel.</strong> <strong>De la generación al pago</strong> (From generation to payment) shows how many boletos move forward at each step, up to <strong>Pagados en el banco</strong> (Paid at the bank).</li>
<li><strong>Look at the charts.</strong> <strong>Resultados por creación del lote</strong> (Results by batch creation; by "Mes" (Month) or "Semana" (Week)) and <strong>Pagos por fecha de pago</strong> (Payments by payment date), with <strong>Cantidad</strong> (Count) / <strong>Monto</strong> (Amount) and <strong>Tabla</strong> (Table) / <strong>Gráfico</strong> (Chart).</li>
<li><strong>Check reasons and batches.</strong> In <strong>Motivos principales</strong> (Top reasons), click a row to see those boletos. The <strong>Lotes</strong> (Batches) table shows each batch's outcome.</li>
</ol>
<h2>Frequently asked questions</h2>
<p><strong>What does "Sin respuesta a 30 días" (No answer after 30 days) mean?</strong> Boletos in a file whose batch is more than 30 days old and still have no answer from the bank. Confirm that the file reached the bank and that you uploaded the return file.</p>
<p><strong>How does the period count dates?</strong> By batch creation date, in UTC days. A batch created late at night, Brazil time, may count on the next day.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to recover paid boletos without a donation
Slug: how-to-recover-paid-boletos-without-a-donation
Categoría: Follow up
Resumen: Learn to fix the person's data and register the donation of Itaú boletos the bank reported as paid.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-boleto-itau, how-to-read-the-boleto-itau-dashboard, how-to-generate-a-remessa-again, how-to-review-a-boleto-batch
--- CUERPO (HTML) ---
<p>Sometimes the bank reports a boleto as paid, but AFRUS cannot record the donation, almost always because the person is missing data such as CEP or document.</p>
<h2>Before you start</h2>
<ul><li><strong>You need the banking permission</strong> (transaction banking operations). Without it you can see the list but cannot act on it.</li></ul>
<h2>Step by step</h2>
<ol>
<li><strong>Open the list.</strong> In <strong>Follow up &gt; Boleto Itaú</strong>, on the alert for paid boletos without a donation, click "Revisar" (Review). <strong>Pagados sin donación</strong> (Paid without a donation) opens.</li>
<li><strong>Filter if you need to.</strong> Use <strong>Etapas</strong> (Stages) and <strong>Motivo</strong> (Reason), or "Exportar CSV" (Export CSV).</li>
<li><strong>Fix the data.</strong> Click the <strong>Corregir datos del lead</strong> (Fix lead data) icon, fill in <strong>CEP</strong>, <strong>tipo de documento</strong> (document type), <strong>documento</strong> (document), <strong>dirección</strong> (address) or <strong>Complemento de la dirección</strong> (Address details), and click "Guardar" (Save). The change is kept in the person's change log.</li>
<li><strong>Register the donation.</strong> Click "Registrar donación" (Register donation) on the row, or select several and click "Registrar N donaciones" (Register N donations).</li>
<li><strong>Confirm.</strong> Check how many are registered and how many are skipped and why, then click "Registrar N" (Register N).</li>
</ol>
<p>Registered boletos move to the <strong>Cobrado</strong> (Paid) stage.</p>
<h2>Frequently asked questions</h2>
<p><strong>Can a donation be duplicated?</strong> No. A boleto that already has a donation never gets a second one.</p>
<p><strong>Can it be undone?</strong> Not from this screen: the donation stays recorded.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to generate the remessa again for boletos without a file
Slug: how-to-generate-a-remessa-again
Categoría: Follow up
Resumen: Learn to send valid Itaú boletos that never made it into a remessa file to the bank again, in a new batch.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-boleto-itau, how-to-read-the-boleto-itau-dashboard, how-to-recover-paid-boletos-without-a-donation, how-to-review-a-boleto-batch
--- CUERPO (HTML) ---
<p>Some valid boletos never made it into a remessa file because their batch failed or got stuck, and some were not issued because of missing data. You can send them again in a new batch.</p>
<h2>Before you start</h2>
<ul><li><strong>You need the banking permission</strong> (transaction banking operations).</li></ul>
<h2>Step by step</h2>
<ol>
<li><strong>Open the list.</strong> In <strong>Follow up &gt; Boleto Itaú</strong>, on the alert for valid boletos not in a remessa file, click "Revisar" (Review). You can also use "Volver a generar remesa" (Generate remessa again) in a batch's detail.</li>
<li><strong>Fix the data if needed.</strong> Use the <strong>Corregir datos del lead</strong> (Fix lead data) icon and click "Guardar" (Save).</li>
<li><strong>Choose the boletos.</strong> Click "Generar remesa" (Generate remessa) on a row, or select several and click "Generar remesa para N" (Generate remessa for N).</li>
<li><strong>Set the new due date.</strong> In <strong>Generar una nueva remesa</strong> (Generate a new remessa), choose the <strong>Nuevo vencimiento</strong> (New due date) (after today) and check the summary.</li>
<li><strong>Confirm.</strong> Click "Generar para N" (Generate for N). When the new batch is ready, download it and send it to the bank.</li>
</ol>
<h2>Frequently asked questions</h2>
<p><strong>What does the new batch keep?</strong> The form, campaign and amount of the original.</p>
<p><strong>Can it be undone?</strong> No. The original boletos move to <strong>Reemitido</strong> (Sent again) and are counted in the new batch.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to review an Itaú boleto batch
Slug: how-to-review-a-boleto-batch
Categoría: Follow up
Resumen: Learn to open an Itaú boleto batch, see each boleto's stage and reason, filter by stage and export to CSV.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-boleto-itau, how-to-read-the-boleto-itau-dashboard, how-to-recover-paid-boletos-without-a-donation, how-to-generate-a-remessa-again
--- CUERPO (HTML) ---
<h2>Step by step</h2>
<ol>
<li><strong>Open the batch.</strong> In <strong>Follow up &gt; Boleto Itaú</strong>, <strong>Lotes</strong> (Batches) table, click the batch number or choose "Ver detalle por lead" (View lead details) in the three-dot menu.</li>
<li><strong>Look at the stages.</strong> In <strong>Qué pasó con cada boleto</strong> (What happened to each boleto) there is one card per stage, with count and amount.</li>
<li><strong>Check performance.</strong> <strong>Eficacia del lote</strong> (Efficacy of the batch) shows the dashboard's eight indicators, for that batch only.</li>
<li><strong>Check the reasons.</strong> The <strong>Motivos</strong> (Reasons) table shows each stage with its reason and count.</li>
<li><strong>Filter by stage.</strong> Click a card or use <strong>Etapa:</strong> (Stage:). Each row links to the person and, if there is one, to the donation.</li>
<li><strong>Export.</strong> Click "Exportar CSV" (Export CSV), or "Exportar CSV (etapa)" (Export CSV (stage)) for the stage. Requires the banking permission.</li>
</ol>
<h2>Boleto stages</h2>
<ul>
<li><strong>No emitido</strong> (Not issued): not in the file because of a missing amount or data.</li>
<li><strong>En proceso</strong> (In progress): the batch is still generating its file.</li>
<li><strong>Lote fallido</strong> (Batch failed): the boleto was valid, but the batch failed.</li>
<li><strong>Sin retorno</strong> (No return yet): the bank's response hasn't been uploaded yet.</li>
<li><strong>Registrado por el banco</strong> (Registered by the bank): registered, not paid yet.</li>
<li><strong>Rechazado</strong> (Rejected) or <strong>Dado de baja</strong> (Written off): the bank rejected it or wrote it off without payment.</li>
<li><strong>Cobrado</strong> (Paid): paid and recorded as a donation.</li>
<li><strong>Pagado, no registrado</strong> (Paid, not recorded): paid, but no donation in AFRUS.</li>
<li><strong>Reemitido</strong> (Sent again): sent again in a newer batch.</li>
</ul>
<h2>Frequently asked questions</h2>
<p><strong>What do I do if the batch failed?</strong> The detail shows the reason. If the organization's boleto settings are missing, contact AFRUS support; if data or the amount is missing, fix it and generate the remessa again.</p>
=== FIN ===
```

## Português

```text
=== TUTORIAL ===
Idioma: pt
Título: O que é o Boleto Itaú
Slug: o-que-e-o-boleto-itau
Categoría: Follow up
Resumen: Aprenda o que é o Boleto Itaú: o painel onde você gera e acompanha os lotes de boletos do Itaú, até o pagamento.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: para-que-serve-o-boleto-itau, como-sao-gerados-os-boletos-itau, como-ler-o-painel-de-boletos-itau, como-recuperar-boletos-pagos-sem-doacao, como-gerar-uma-remessa-de-novo, como-revisar-um-lote-de-boletos, o-que-sao-as-importacoes-itau
--- CUERPO (HTML) ---
<p><strong>O Boleto Itaú é o painel onde você gera e acompanha os lotes de boletos bancários do Itaú: quantos chegam ao banco, quantos são registrados e quantos são pagos.</strong></p>
<p>Cada lote prepara um boleto por pessoa, em reais (BRL), e gera o arquivo remessa que é enviado ao banco. Quando o banco devolve a resposta e você a carrega em <strong>Follow up &gt; Importaciones - itaú</strong> (Follow up &gt; Importações - itaú), o painel mostra o que aconteceu com cada boleto: registrado, rejeitado, baixado ou pago.</p>
<p>Você o encontra em <strong>Follow up &gt; Boleto Itaú</strong> e também em <strong>Trackers &gt; Boletos Itaú</strong>: é a mesma tela, <strong>Procesos de generación de boleto</strong> (Processos de geração de boleto).</p>
<h2>Perguntas frequentes</h2>
<p><strong>Está disponível para todas as organizações?</strong> Gerar boletos só está disponível para organizações com país Brasil. O menu aparece em todas, mas a opção de gerar só aparece nas do Brasil.</p>
<p><strong>É o mesmo que um boleto Pagar.me?</strong> Não. Aqui a AFRUS prepara o arquivo e o banco Itaú emite os boletos. Os boletos Pagar.me de um segmento são acompanhados em <strong>Trackers &gt; Boletos Pagar.me</strong>.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt
Título: Para que serve o Boleto Itaú
Slug: para-que-serve-o-boleto-itau
Categoría: Follow up
Resumen: Aprenda para que serve o Boleto Itaú: gerar boletos em lote, medir quantos são pagos e recuperar os que tiveram problemas.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-e-o-boleto-itau, como-ler-o-painel-de-boletos-itau, como-recuperar-boletos-pagos-sem-doacao, como-revisar-um-lote-de-boletos
--- CUERPO (HTML) ---
<ul>
<li><strong>Gerar boletos em lote</strong> para um segmento ou um grupo de pessoas, com vencimento comum. A partir de Segmentos, cada pessoa paga o próprio valor, se tiver.</li>
<li><strong>Obter o arquivo remessa</strong> de cada lote para enviar ao banco.</li>
<li><strong>Medir a eficácia da cobrança</strong> com indicadores como <strong>Tasa de registro</strong> (Taxa de registro), <strong>Tasa de pago</strong> (Taxa de pagamento) e <strong>Recaudado</strong> (Arrecadado), um funil da geração ao pagamento e gráficos por mês ou semana.</li>
<li><strong>Recuperar boletos com problemas</strong>: registrar a doação de boletos pagos que não viraram doação e gerar de novo a remessa dos que não chegaram ao banco.</li>
<li><strong>Revisar cada lote boleto a boleto</strong>, com etapa e motivo, e exportar em CSV.</li>
</ul>
<h2>Perguntas frequentes</h2>
<p><strong>O que significa "Pagado, no registrado" (Pago, não registrado)?</strong> O banco confirmou o boleto como pago, mas ele não virou doação na AFRUS, normalmente porque faltam dados da pessoa, como CEP ou documento. Você pode corrigir e registrar a doação pelo painel.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt
Título: Como funciona o Boleto Itaú e como os boletos são gerados
Slug: como-sao-gerados-os-boletos-itau
Categoría: Follow up
Resumen: Aprenda a gerar boletos Itaú em lote para um segmento, baixar o arquivo remessa e acompanhar a cobrança na AFRUS.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-e-o-boleto-itau, como-ler-o-painel-de-boletos-itau, como-revisar-um-lote-de-boletos, como-criar-uma-importacao-itau, como-gerar-o-arquivo-de-remessa-cnab
--- CUERPO (HTML) ---
<p>O caminho tem quatro momentos: você gera o lote na AFRUS, baixa o arquivo remessa e envia ao banco (fora da AFRUS), o banco entrega um arquivo de retorno, e você o carrega em <strong>Follow up &gt; Importaciones - itaú</strong> (Follow up &gt; Importações - itaú) para registrar as doações pagas.</p>
<h2>Antes de começar</h2>
<ul>
<li><strong>Sua organização precisa ser do Brasil.</strong></li>
<li><strong>Cada pessoa precisa de CEP, tipo de documento, número de documento e endereço.</strong> Se faltar algum, o boleto fica como <strong>No emitido</strong> (Não emitido).</li>
<li><strong>Baixar o arquivo exige a permissão bancária</strong> (operações bancárias de transações).</li>
</ul>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra o Boleto Itaú.</strong> Entre em <strong>Follow up &gt; Boleto Itaú</strong> e clique em "Crear Boleto Remessa" (Criar Boleto Remessa). Você vai para <strong>Segmentos</strong>.</li>
<li><strong>Escolha o segmento.</strong> Selecione-o e abra <strong>Acciones</strong> (Ações) &gt; <strong>Archivo de remesa bancaria (CNAB)</strong> (Arquivo de remessa bancária (CNAB)). Também é possível fazer isso em <strong>Personas</strong> (Pessoas), com pessoas selecionadas.</li>
<li><strong>Defina valor e vencimento.</strong> A partir de Segmentos, preencha <strong>Monto para quien no tenga uno propio (BRL)</strong> (Valor para quem não tiver um próprio (BRL)): cada pessoa paga o próprio valor, se tiver (mínimo R$ 2,99). A partir de Personas, o <strong>Monto (BRL)</strong> (Valor (BRL)) é o mesmo para todos. Escolha a <strong>Fecha de vencimiento</strong> (Data de vencimento) (posterior a hoje; por padrão, daqui a 3 meses).</li>
<li><strong>Crie o arquivo.</strong> Clique em "Crear archivo de remessa" (Criar arquivo de remessa). Em alguns minutos o lote estará pronto.</li>
<li><strong>Baixe o arquivo.</strong> Na tabela <strong>Lotes</strong> do painel, abra o menu de três pontos do lote, escolha "Descargar" (Baixar) e envie ao banco.</li>
<li><strong>Acompanhe a cobrança.</strong> Quando você carregar o retorno do banco, o painel e o detalhe do lote mostram a etapa de cada boleto.</li>
</ol>
<h2>Perguntas frequentes</h2>
<p><strong>A AFRUS envia o arquivo ao banco?</strong> Não. Você baixa e envia ao banco fora da AFRUS.</p>
<p><strong>A tela se atualiza sozinha?</strong> Não. Recarregue para ver o andamento do lote.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt
Título: Como ler o painel do Boleto Itaú
Slug: como-ler-o-painel-de-boletos-itau
Categoría: Follow up
Resumen: Aprenda a ler o painel do Boleto Itaú: totais históricos, período, indicadores, funil, gráficos, motivos e lotes.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-e-o-boleto-itau, como-recuperar-boletos-pagos-sem-doacao, como-gerar-uma-remessa-de-novo, como-revisar-um-lote-de-boletos
--- CUERPO (HTML) ---
<p>Entre em <strong>Follow up &gt; Boleto Itaú</strong> (ou <strong>Trackers &gt; Boletos Itaú</strong>). O painel se lê de cima para baixo.</p>
<h2>Passo a passo</h2>
<ol>
<li><strong>Veja os Totales históricos (Totais históricos).</strong> Seis números de todos os seus lotes desde o início. Não dependem do filtro de datas.</li>
<li><strong>Escolha o período.</strong> Em <strong>Período</strong> escolha <strong>Últimos 30 días</strong> (Últimos 30 dias), <strong>Últimos 90 días</strong> (Últimos 90 dias, padrão), <strong>Este mes</strong> (Este mês), <strong>Mes anterior</strong> (Mês anterior), <strong>Este año</strong> (Este ano), <strong>Todo</strong> (Tudo) ou <strong>Personalizado</strong> (com <strong>Desde</strong> (De), <strong>Hasta</strong> (Até) e "Aplicar"). Tudo o que vem depois usa só os lotes criados nesse período.</li>
<li><strong>Confira os alertas.</strong> Os avisos de boletos pagos sem doação ou sem arquivo remessa têm o botão "Revisar".</li>
<li><strong>Leia os oito indicadores.</strong> <strong>Boletos generados</strong> (Boletos gerados), <strong>En archivo remessa</strong> (No arquivo remessa), <strong>Tasa de registro</strong> (Taxa de registro), <strong>Tasa de pago</strong> (Taxa de pagamento), <strong>Recaudado</strong> (Arrecadado), <strong>Tasa de rechazo</strong> (Taxa de rejeição), <strong>Días hasta el pago</strong> (Dias até o pagamento) e <strong>Sin respuesta a 30 días</strong> (Sem resposta após 30 dias). Cada cartão tem a sua ajuda.</li>
<li><strong>Acompanhe o funil.</strong> <strong>De la generación al pago</strong> (Da geração ao pagamento) mostra quantos boletos avançam em cada etapa, até <strong>Pagados en el banco</strong> (Pagos no banco).</li>
<li><strong>Veja os gráficos.</strong> <strong>Resultados por creación del lote</strong> (Resultados por criação do lote; por "Mes" (Mês) ou "Semana") e <strong>Pagos por fecha de pago</strong> (Pagamentos por data de pagamento), com <strong>Cantidad</strong> (Quantidade) / <strong>Monto</strong> (Valor) e <strong>Tabla</strong> (Tabela) / <strong>Gráfico</strong>.</li>
<li><strong>Confira motivos e lotes.</strong> Em <strong>Motivos principales</strong> (Principais motivos), clique em uma linha para ver esses boletos. A tabela <strong>Lotes</strong> mostra o resultado de cada lote.</li>
</ol>
<h2>Perguntas frequentes</h2>
<p><strong>O que significa "Sin respuesta a 30 días" (Sem resposta após 30 dias)?</strong> Boletos no arquivo de lotes com mais de 30 dias que ainda não têm resposta do banco. Confirme que o arquivo chegou ao banco e que você carregou o retorno.</p>
<p><strong>Como o período conta as datas?</strong> Pela data de criação do lote, em dias UTC. Um lote criado tarde da noite, no horário do Brasil, pode contar no dia seguinte.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt
Título: Como recuperar boletos pagos sem doação
Slug: como-recuperar-boletos-pagos-sem-doacao
Categoría: Follow up
Resumen: Aprenda a corrigir os dados da pessoa e registrar a doação dos boletos Itaú que o banco informou como pagos.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-e-o-boleto-itau, como-ler-o-painel-de-boletos-itau, como-gerar-uma-remessa-de-novo, como-revisar-um-lote-de-boletos
--- CUERPO (HTML) ---
<p>Às vezes o banco informa um boleto como pago, mas a AFRUS não consegue registrar a doação, quase sempre porque faltam dados da pessoa, como CEP ou documento.</p>
<h2>Antes de começar</h2>
<ul><li><strong>Você precisa da permissão bancária</strong> (operações bancárias de transações). Sem ela, você vê a lista mas não pode agir.</li></ul>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra a lista.</strong> Em <strong>Follow up &gt; Boleto Itaú</strong>, no alerta de boletos pagos sem doação, clique em "Revisar". Abre <strong>Pagados sin donación</strong> (Pagos sem doação).</li>
<li><strong>Filtre se precisar.</strong> Use <strong>Etapas</strong> e <strong>Motivo</strong>, ou "Exportar CSV".</li>
<li><strong>Corrija os dados.</strong> Clique no ícone <strong>Corregir datos del lead</strong> (Corrigir dados do lead), complete <strong>CEP</strong>, <strong>tipo de documento</strong>, <strong>documento</strong>, <strong>dirección</strong> (endereço) ou <strong>Complemento de la dirección</strong> (Complemento do endereço), e clique em "Guardar" (Salvar). A alteração fica no histórico da pessoa.</li>
<li><strong>Registre a doação.</strong> Clique em "Registrar donación" (Registrar doação) na linha, ou selecione várias e clique em "Registrar N donaciones" (Registrar N doações).</li>
<li><strong>Confirme.</strong> Confira quantos serão registrados e quantos serão ignorados e por quê, e clique em "Registrar N".</li>
</ol>
<p>Os boletos registrados passam para a etapa <strong>Cobrado</strong> (Pago).</p>
<h2>Perguntas frequentes</h2>
<p><strong>Pode ficar uma doação duplicada?</strong> Não. Um boleto que já tem doação nunca recebe uma segunda.</p>
<p><strong>Dá para desfazer?</strong> Não por esta tela: a doação fica registrada.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt
Título: Como gerar de novo a remessa de boletos sem arquivo
Slug: como-gerar-uma-remessa-de-novo
Categoría: Follow up
Resumen: Aprenda a reenviar ao banco, em um lote novo, os boletos Itaú válidos que não chegaram a um arquivo remessa.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-e-o-boleto-itau, como-ler-o-painel-de-boletos-itau, como-recuperar-boletos-pagos-sem-doacao, como-revisar-um-lote-de-boletos
--- CUERPO (HTML) ---
<p>Há boletos válidos que não chegaram a um arquivo remessa, porque o lote falhou ou travou, e boletos não emitidos por falta de dados. Você pode enviá-los de novo em um lote novo.</p>
<h2>Antes de começar</h2>
<ul><li><strong>Você precisa da permissão bancária</strong> (operações bancárias de transações).</li></ul>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra a lista.</strong> Em <strong>Follow up &gt; Boleto Itaú</strong>, no alerta de boletos válidos sem arquivo remessa, clique em "Revisar". Também é possível usar "Volver a generar remesa" (Gerar remessa de novo) no detalhe de um lote.</li>
<li><strong>Corrija os dados se precisar.</strong> Use o ícone <strong>Corregir datos del lead</strong> (Corrigir dados do lead) e clique em "Guardar" (Salvar).</li>
<li><strong>Escolha os boletos.</strong> Clique em "Generar remesa" (Gerar remessa) em uma linha, ou selecione várias e clique em "Generar remesa para N" (Gerar remessa para N).</li>
<li><strong>Defina o novo vencimento.</strong> Em <strong>Generar una nueva remesa</strong> (Gerar uma nova remessa), escolha o <strong>Nuevo vencimiento</strong> (Novo vencimento) (posterior a hoje) e confira o resumo.</li>
<li><strong>Confirme.</strong> Clique em "Generar para N" (Gerar para N). Quando o lote novo estiver pronto, baixe e envie ao banco.</li>
</ol>
<h2>Perguntas frequentes</h2>
<p><strong>O que o lote novo mantém?</strong> O formulário, a campanha e o valor do original.</p>
<p><strong>Dá para desfazer?</strong> Não. Os boletos originais ficam como <strong>Reemitido</strong> e são contados no lote novo.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt
Título: Como revisar um lote de boletos Itaú
Slug: como-revisar-um-lote-de-boletos
Categoría: Follow up
Resumen: Aprenda a abrir um lote de boletos Itaú, ver a etapa e o motivo de cada boleto, filtrar por etapa e exportar em CSV.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-e-o-boleto-itau, como-ler-o-painel-de-boletos-itau, como-recuperar-boletos-pagos-sem-doacao, como-gerar-uma-remessa-de-novo
--- CUERPO (HTML) ---
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra o lote.</strong> Em <strong>Follow up &gt; Boleto Itaú</strong>, tabela <strong>Lotes</strong>, clique no número do lote ou escolha "Ver detalle por lead" (Ver detalhes por lead) no menu de três pontos.</li>
<li><strong>Veja as etapas.</strong> Em <strong>Qué pasó con cada boleto</strong> (O que aconteceu com cada boleto) há um cartão por etapa, com quantidade e valor.</li>
<li><strong>Confira a eficácia.</strong> <strong>Eficacia del lote</strong> (Eficácia do lote) mostra os oito indicadores do painel, só para esse lote.</li>
<li><strong>Confira os motivos.</strong> A tabela <strong>Motivos</strong> mostra cada etapa com o motivo e a quantidade.</li>
<li><strong>Filtre por etapa.</strong> Clique em um cartão ou use <strong>Etapa:</strong>. Cada linha leva à pessoa e, se houver, à doação.</li>
<li><strong>Exporte.</strong> Clique em "Exportar CSV" (ou em "Exportar CSV (etapa)" se filtrou uma etapa). Exige a permissão bancária.</li>
</ol>
<h2>Etapas de um boleto</h2>
<ul>
<li><strong>No emitido</strong> (Não emitido): não entrou no arquivo por falta de valor ou de dados.</li>
<li><strong>En proceso</strong> (Em processamento): o lote ainda está gerando o arquivo.</li>
<li><strong>Lote fallido</strong> (Lote com falha): o boleto era válido, mas o lote falhou.</li>
<li><strong>Sem retorno</strong>: a resposta do banco ainda não foi carregada.</li>
<li><strong>Registrado por el banco</strong> (Registrado pelo banco): registrado, ainda sem pagamento.</li>
<li><strong>Rechazado</strong> (Rejeitado) ou <strong>Dado de baja</strong> (Baixado): o banco rejeitou ou baixou sem pagamento.</li>
<li><strong>Cobrado</strong> (Pago): pago e registrado como doação.</li>
<li><strong>Pagado, no registrado</strong> (Pago, não registrado): pago, mas sem doação na AFRUS.</li>
<li><strong>Reemitido</strong>: foi reenviado em um lote mais novo.</li>
</ul>
<h2>Perguntas frequentes</h2>
<p><strong>O que faço se o lote falhou?</strong> O detalhe mostra o motivo. Se faltam as configurações de boleto da organização, fale com o suporte da AFRUS; se faltam dados ou valor, corrija e gere a remessa de novo.</p>
=== FIN ===
```
