# Pix y boletos Pagar.me — tutoriales web (afrus.ai/howto)

Un bloque por tutorial, listo para pegar. Orden: español, inglés, portugués.

## Español

```text
=== TUTORIAL ===
Idioma: es
Título: Qué son los trackers de Pix y boletos Pagar.me
Slug: que-son-los-trackers-de-pix-y-boletos-pagarme
Categoría: Trackers
Resumen: Aprende qué son los trackers Pix, Boletos Pagar.me y Pix Automático: el seguimiento de los cobros que generas para un segmento en Brasil.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: como-seguir-un-proceso-de-pix-o-boletos, como-descargar-los-pix-de-un-segmento, como-ver-el-detalle-de-un-proceso-de-pix, como-generar-pix-o-boleto-para-un-segmento, que-es-boleto-itau
--- CUERPO (HTML) ---
<p><strong>Son tres pantallas que muestran los procesos de cobro que lanzaste sobre un segmento de personas, con su avance, el resultado de cada persona y el archivo para enviar los cobros.</strong></p>
<p>Cuando cobras a un segmento desde <strong>Data &gt; Segmentos &gt; Básico</strong> con "Generar Pix o boleto Pagar.me", AFRUS crea un cobro por persona en segundo plano. Cada tipo tiene su tracker:</p>
<ul>
<li><strong>Trackers &gt; Pix</strong>: Pix únicos con su código copia y pega.</li>
<li><strong>Trackers &gt; Boletos Pagar.me</strong>: boletos únicos emitidos por Pagar.me, con línea digitable y PDF.</li>
<li><strong>Trackers &gt; Pix Automático</strong>: suscripciones mensuales; el donante paga el primer mes al escanear el QR y autoriza el débito mensual en su banco.</li>
</ul>
<p>La pantalla se actualiza sola cada 10 segundos y muestra un resumen de los últimos 30 días.</p>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Por qué no los veo en el menú?</strong> Solo aparecen en organizaciones con país Brasil. Si tu organización es de Brasil y no los ves, pide la activación a tu CSM.</p>
<p><strong>¿Y los boletos del banco Itaú?</strong> Se siguen en <strong>Trackers &gt; Boletos Itaú</strong>.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo seguir un proceso de Pix o boletos Pagar.me
Slug: como-seguir-un-proceso-de-pix-o-boletos
Categoría: Trackers
Resumen: Aprende a seguir el avance de un cobro por Pix, boleto Pagar.me o Pix Automático lanzado sobre un segmento.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-los-trackers-de-pix-y-boletos-pagarme, como-descargar-los-pix-de-un-segmento, como-ver-el-detalle-de-un-proceso-de-pix
--- CUERPO (HTML) ---
<h2>Antes de empezar</h2>
<ul><li><strong>Tu organización debe ser de Brasil</strong> y haber generado cobros desde un segmento.</li></ul>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre el tracker.</strong> Entra a <strong>Trackers &gt; Pix</strong>, <strong>Trackers &gt; Boletos Pagar.me</strong> o <strong>Trackers &gt; Pix Automático</strong>. También llegas con "Ver procesos" al generar los cobros.</li>
<li><strong>Mira el resumen.</strong> Las tarjetas suman los últimos 30 días: generados, <strong>Pagados</strong> (en Pix Automático, <strong>Meses pagados</strong>), <strong>Sin pagar</strong> y <strong>No generados</strong>.</li>
<li><strong>Busca tu proceso.</strong> La tabla muestra <strong>ID</strong>, <strong>Segmento</strong>, <strong>Estado</strong>, <strong>Generados / personas</strong>, <strong>Fallidos</strong>, <strong>Monto</strong>, <strong>Vigencia</strong> o <strong>Vencimiento</strong>, <strong>Pasarela</strong>, <strong>Creado por</strong> y <strong>Archivo</strong>.</li>
<li><strong>Revisa el estado.</strong> <strong>En cola</strong>, <strong>Generando</strong> (con porcentaje), <strong>Completado</strong>, <strong>Completado con errores</strong> o <strong>Fallido</strong>. No hace falta recargar.</li>
</ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Qué hago si el proceso quedó Fallido?</strong> Revisa el segmento y vuelve a generarlo. Si se repite, escribe a soporte de AFRUS con el ID del proceso.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo descargar y enviar los Pix o boletos de un segmento
Slug: como-descargar-los-pix-de-un-segmento
Categoría: Trackers
Resumen: Aprende a descargar el archivo CSV o Excel con los Pix, boletos Pagar.me o QR de Pix Automático de un segmento y enviarlos.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-los-trackers-de-pix-y-boletos-pagarme, como-seguir-un-proceso-de-pix-o-boletos, como-ver-el-detalle-de-un-proceso-de-pix, como-generar-pix-o-boleto-para-un-segmento
--- CUERPO (HTML) ---
<p>AFRUS no envía los Pix ni los QR de Pix Automático al donante: descargas el archivo y los envías con tus propias herramientas.</p>
<h2>Paso a paso</h2>
<ol>
<li><strong>Espera a que el proceso termine.</strong> Mientras tanto, la columna <strong>Archivo</strong> dice "Disponible al terminar".</li>
<li><strong>Descarga el archivo.</strong> En la fila del proceso, pulsa "CSV" o "Excel" (o "Descargar CSV" / "Descargar Excel" en el detalle).</li>
<li><strong>Envía cada cobro.</strong> El archivo trae una fila por persona con su código Pix copia y pega, su línea digitable y PDF, o su QR. Úsalo con tu herramienta de envío, por ejemplo WhatsApp o correo.</li>
</ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿El archivo trae datos personales?</strong> Sí: el CPF completo de cada persona, porque las herramientas de envío lo necesitan. Guárdalo en un lugar seguro.</p>
<p><strong>¿Cuánto vale el QR de Pix Automático?</strong> 72 horas. Envíalo cuanto antes.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo ver el detalle por persona de un proceso de Pix o boletos
Slug: como-ver-el-detalle-de-un-proceso-de-pix
Categoría: Trackers
Resumen: Aprende a revisar quién pagó, copiar un Pix, abrir el PDF de un boleto y ver por qué alguien quedó sin cobro.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-los-trackers-de-pix-y-boletos-pagarme, como-seguir-un-proceso-de-pix-o-boletos, como-descargar-los-pix-de-un-segmento
--- CUERPO (HTML) ---
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre el detalle.</strong> En la fila del proceso, pulsa "Ver detalle".</li>
<li><strong>Filtra.</strong> Elige <strong>Todos</strong>, <strong>Generados</strong>, <strong>Pagados</strong> o <strong>No generados</strong>.</li>
<li><strong>Revisa cada persona.</strong> Verás <strong>Persona</strong>, <strong>CPF</strong> (enmascarado), <strong>Estado</strong> y el cobro: <strong>Pix copia e cola</strong> con "Copiar", o <strong>Línea digitable</strong> y "Abrir PDF". En Pix Automático verás la <strong>Suscripción</strong>.</li>
<li><strong>Revisa los motivos.</strong> En <strong>No generados</strong>, la columna <strong>Motivo</strong> dice por qué se omitió a la persona, por ejemplo "Sin CPF/CNPJ válido" o "Ya tiene una suscripción activa".</li>
</ol>
<h2>Estados por persona</h2>
<ul>
<li><strong>Pendiente</strong>, <strong>Pagado</strong>, <strong>Vencido</strong>, <strong>Fallido</strong> o <strong>No generado</strong>.</li>
<li>En Pix Automático, además: <strong>Autorizado</strong> (autorizó el débito mensual) y <strong>Pagó el primer mes, sin autorizar</strong>.</li>
</ul>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Cómo corrijo a alguien sin cobro por falta de datos?</strong> Completa sus datos en <strong>Personas</strong> y vuelve a cobrar al segmento.</p>
=== FIN ===
```

## English

```text
=== TUTORIAL ===
Idioma: en
Título: What the Pix and Pagar.me boleto trackers are
Slug: what-are-the-pix-and-pagarme-boleto-trackers
Categoría: Trackers
Resumen: Learn what the Pix, Pagar.me boletos and Pix Automático trackers are: tracking the charges you generate for a segment in Brazil.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: how-to-track-a-pix-or-boleto-process, how-to-download-a-segments-pix, how-to-see-the-detail-of-a-pix-process, how-to-generate-pix-or-boleto-for-a-segment, what-is-boleto-itau
--- CUERPO (HTML) ---
<p><strong>They are three screens that show the charge processes you ran on a segment of people, with their progress, each person's result and the file to send the charges.</strong></p>
<p>When you charge a segment from <strong>Data &gt; Segmentos &gt; Básico</strong> (Data &gt; Segments &gt; Basic) with "Generar Pix o boleto Pagar.me" (Generate Pix or Pagar.me boleto), AFRUS creates one charge per person in the background. Each type has its own tracker:</p>
<ul>
<li><strong>Trackers &gt; Pix</strong>: one-off Pix with their copy-and-paste code.</li>
<li><strong>Trackers &gt; Boletos Pagar.me</strong> (Trackers &gt; Pagar.me boletos): one-off boletos issued by Pagar.me, with digitable line and PDF.</li>
<li><strong>Trackers &gt; Pix Automático</strong>: monthly subscriptions; the donor pays the first month when scanning the QR code and authorizes the monthly debit in their bank.</li>
</ul>
<p>The screen refreshes by itself every 10 seconds and shows a summary of the last 30 days.</p>
<h2>Frequently asked questions</h2>
<p><strong>Why don't I see them in the menu?</strong> They only appear for organizations whose country is Brazil. If your organization is in Brazil and you don't see them, ask your CSM to turn them on.</p>
<p><strong>What about Itaú bank boletos?</strong> They are tracked in <strong>Trackers &gt; Boletos Itaú</strong>.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to track a Pix or Pagar.me boleto process
Slug: how-to-track-a-pix-or-boleto-process
Categoría: Trackers
Resumen: Learn to track the progress of a Pix, Pagar.me boleto or Pix Automático charge run on a segment.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-the-pix-and-pagarme-boleto-trackers, how-to-download-a-segments-pix, how-to-see-the-detail-of-a-pix-process
--- CUERPO (HTML) ---
<h2>Before you start</h2>
<ul><li><strong>Your organization must be in Brazil</strong> and have generated charges from a segment.</li></ul>
<h2>Step by step</h2>
<ol>
<li><strong>Open the tracker.</strong> Go to <strong>Trackers &gt; Pix</strong>, <strong>Trackers &gt; Boletos Pagar.me</strong> (Trackers &gt; Pagar.me boletos) or <strong>Trackers &gt; Pix Automático</strong>. You can also get there with "Ver procesos" (View processes) when you generate the charges.</li>
<li><strong>Look at the summary.</strong> The cards add up the last 30 days: generated, <strong>Pagados</strong> (Paid) (in Pix Automático, <strong>Meses pagados</strong> (Months paid)), <strong>Sin pagar</strong> (Unpaid) and <strong>No generados</strong> (Not generated).</li>
<li><strong>Find your process.</strong> The table shows <strong>ID</strong>, <strong>Segmento</strong> (Segment), <strong>Estado</strong> (Status), <strong>Generados / personas</strong> (Generated / people), <strong>Fallidos</strong> (Failed), <strong>Monto</strong> (Amount), <strong>Vigencia</strong> (Validity) or <strong>Vencimiento</strong> (Due), <strong>Pasarela</strong> (Gateway), <strong>Creado por</strong> (Created by) and <strong>Archivo</strong> (File).</li>
<li><strong>Check the status.</strong> <strong>En cola</strong> (Queued), <strong>Generando</strong> (Generating, with percentage), <strong>Completado</strong> (Completed), <strong>Completado con errores</strong> (Completed with errors) or <strong>Fallido</strong> (Failed). No need to reload.</li>
</ol>
<h2>Frequently asked questions</h2>
<p><strong>What do I do if the process Failed?</strong> Check the segment and generate it again. If it happens again, contact AFRUS support with the process ID.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to download and send a segment's Pix or boletos
Slug: how-to-download-a-segments-pix
Categoría: Trackers
Resumen: Learn to download the CSV or Excel file with a segment's Pix, Pagar.me boletos or Pix Automático QR codes and send them.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-the-pix-and-pagarme-boleto-trackers, how-to-track-a-pix-or-boleto-process, how-to-see-the-detail-of-a-pix-process, how-to-generate-pix-or-boleto-for-a-segment
--- CUERPO (HTML) ---
<p>AFRUS doesn't send the Pix or Pix Automático QR codes to the donor: you download the file and send them with your own tools.</p>
<h2>Step by step</h2>
<ol>
<li><strong>Wait for the process to finish.</strong> Until then, the <strong>Archivo</strong> (File) column says "Disponible al terminar" (Available when done).</li>
<li><strong>Download the file.</strong> On the process row, click "CSV" or "Excel" (or "Descargar CSV" (Download CSV) / "Descargar Excel" (Download Excel) in the detail).</li>
<li><strong>Send each charge.</strong> The file has one row per person with their Pix copy-and-paste code, their digitable line and PDF, or their QR code. Use it with your sending tool, for example WhatsApp or email.</li>
</ol>
<h2>Frequently asked questions</h2>
<p><strong>Does the file contain personal data?</strong> Yes: each person's full CPF, because the sending tools need it. Keep it somewhere safe.</p>
<p><strong>How long is the Pix Automático QR code valid?</strong> 72 hours. Send it as soon as possible.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to see the per-person detail of a Pix or boleto process
Slug: how-to-see-the-detail-of-a-pix-process
Categoría: Trackers
Resumen: Learn to check who paid, copy a Pix, open a boleto's PDF and see why someone got no charge.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-the-pix-and-pagarme-boleto-trackers, how-to-track-a-pix-or-boleto-process, how-to-download-a-segments-pix
--- CUERPO (HTML) ---
<h2>Step by step</h2>
<ol>
<li><strong>Open the detail.</strong> On the process row, click "Ver detalle" (View detail).</li>
<li><strong>Filter.</strong> Choose <strong>Todos</strong> (All), <strong>Generados</strong> (Generated), <strong>Pagados</strong> (Paid) or <strong>No generados</strong> (Not generated).</li>
<li><strong>Check each person.</strong> You will see <strong>Persona</strong> (Person), <strong>CPF</strong> (masked), <strong>Estado</strong> (Status) and the charge: <strong>Pix copia e cola</strong> (Pix copy and paste) with "Copiar" (Copy), or <strong>Línea digitable</strong> (Digitable line) and "Abrir PDF" (Open PDF). In Pix Automático you will see the <strong>Suscripción</strong> (Subscription).</li>
<li><strong>Check the reasons.</strong> Under <strong>No generados</strong>, the <strong>Motivo</strong> (Reason) column says why the person was skipped, for example "Sin CPF/CNPJ válido" (No valid CPF/CNPJ) or "Ya tiene una suscripción activa" (Already has an active subscription).</li>
</ol>
<h2>Statuses per person</h2>
<ul>
<li><strong>Pendiente</strong> (Pending), <strong>Pagado</strong> (Paid), <strong>Vencido</strong> (Expired), <strong>Fallido</strong> (Failed) or <strong>No generado</strong> (Not generated).</li>
<li>In Pix Automático, also: <strong>Autorizado</strong> (Authorized: authorized the monthly debit) and <strong>Pagó el primer mes, sin autorizar</strong> (Month 1 paid, not authorized).</li>
</ul>
<h2>Frequently asked questions</h2>
<p><strong>How do I fix someone with no charge because of missing data?</strong> Complete their data in <strong>Personas</strong> (People) and charge the segment again.</p>
=== FIN ===
```

## Português

```text
=== TUTORIAL ===
Idioma: pt
Título: O que são os trackers de Pix e boletos Pagar.me
Slug: o-que-sao-os-trackers-de-pix-e-boletos-pagarme
Categoría: Trackers
Resumen: Aprenda o que são os trackers Pix, Boletos Pagar.me e Pix Automático: o acompanhamento das cobranças que você gera para um segmento.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: como-acompanhar-um-processo-de-pix-ou-boletos, como-baixar-os-pix-de-um-segmento, como-ver-o-detalhe-de-um-processo-de-pix, como-gerar-pix-ou-boleto-para-um-segmento, o-que-e-o-boleto-itau
--- CUERPO (HTML) ---
<p><strong>São três telas que mostram os processos de cobrança que você criou para um segmento de pessoas, com o andamento, o resultado de cada pessoa e o arquivo para enviar as cobranças.</strong></p>
<p>Quando você cobra um segmento em <strong>Data &gt; Segmentos &gt; Básico</strong> com "Generar Pix o boleto Pagar.me" (Gerar Pix ou boleto Pagar.me), a AFRUS cria uma cobrança por pessoa em segundo plano. Cada tipo tem o seu tracker:</p>
<ul>
<li><strong>Trackers &gt; Pix</strong>: Pix únicos com o código copia e cola.</li>
<li><strong>Trackers &gt; Boletos Pagar.me</strong>: boletos únicos emitidos pela Pagar.me, com linha digitável e PDF.</li>
<li><strong>Trackers &gt; Pix Automático</strong>: assinaturas mensais; o doador paga o primeiro mês ao escanear o QR e autoriza o débito mensal no banco.</li>
</ul>
<p>A tela se atualiza sozinha a cada 10 segundos e mostra um resumo dos últimos 30 dias.</p>
<h2>Perguntas frequentes</h2>
<p><strong>Por que não os vejo no menu?</strong> Só aparecem em organizações com país Brasil. Se a sua organização é do Brasil e você não os vê, peça a ativação ao seu CSM.</p>
<p><strong>E os boletos do banco Itaú?</strong> São acompanhados em <strong>Trackers &gt; Boletos Itaú</strong>.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt
Título: Como acompanhar um processo de Pix ou boletos Pagar.me
Slug: como-acompanhar-um-processo-de-pix-ou-boletos
Categoría: Trackers
Resumen: Aprenda a acompanhar o andamento de uma cobrança por Pix, boleto Pagar.me ou Pix Automático criada para um segmento.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-os-trackers-de-pix-e-boletos-pagarme, como-baixar-os-pix-de-um-segmento, como-ver-o-detalhe-de-um-processo-de-pix
--- CUERPO (HTML) ---
<h2>Antes de começar</h2>
<ul><li><strong>Sua organização precisa ser do Brasil</strong> e ter gerado cobranças a partir de um segmento.</li></ul>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra o tracker.</strong> Entre em <strong>Trackers &gt; Pix</strong>, <strong>Trackers &gt; Boletos Pagar.me</strong> ou <strong>Trackers &gt; Pix Automático</strong>. Você também chega por "Ver procesos" (Ver processos) ao gerar as cobranças.</li>
<li><strong>Veja o resumo.</strong> Os cartões somam os últimos 30 dias: gerados, <strong>Pagados</strong> (Pagos) (no Pix Automático, <strong>Meses pagados</strong> (Meses pagos)), não pagos e <strong>No generados</strong> (Não gerados).</li>
<li><strong>Encontre o seu processo.</strong> A tabela mostra <strong>ID</strong>, <strong>Segmento</strong>, <strong>Estado</strong> (Status), <strong>Generados / personas</strong> (Gerados / pessoas), <strong>Fallidos</strong> (Falhas), <strong>Monto</strong> (Valor), <strong>Vigencia</strong> (Validade) ou <strong>Vencimiento</strong>, <strong>Pasarela</strong> (Gateway), <strong>Creado por</strong> (Criado por) e <strong>Archivo</strong> (Arquivo).</li>
<li><strong>Confira o status.</strong> <strong>En cola</strong> (Na fila), <strong>Generando</strong> (Gerando, com porcentagem), <strong>Completado</strong> (Concluído), <strong>Completado con errores</strong> (Concluído com erros) ou <strong>Fallido</strong> (Falhou). Não precisa recarregar.</li>
</ol>
<h2>Perguntas frequentes</h2>
<p><strong>O que faço se o processo Falhou?</strong> Revise o segmento e gere de novo. Se acontecer de novo, fale com o suporte da AFRUS com o ID do processo.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt
Título: Como baixar e enviar os Pix ou boletos de um segmento
Slug: como-baixar-os-pix-de-um-segmento
Categoría: Trackers
Resumen: Aprenda a baixar o arquivo CSV ou Excel com os Pix, boletos Pagar.me ou QR de Pix Automático de um segmento e enviá-los.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-os-trackers-de-pix-e-boletos-pagarme, como-acompanhar-um-processo-de-pix-ou-boletos, como-ver-o-detalhe-de-um-processo-de-pix, como-gerar-pix-ou-boleto-para-um-segmento
--- CUERPO (HTML) ---
<p>A AFRUS não envia os Pix nem os QR do Pix Automático ao doador: você baixa o arquivo e envia com as suas próprias ferramentas.</p>
<h2>Passo a passo</h2>
<ol>
<li><strong>Espere o processo terminar.</strong> Até lá, a coluna <strong>Archivo</strong> (Arquivo) diz "Disponible al terminar" (Disponível ao terminar).</li>
<li><strong>Baixe o arquivo.</strong> Na linha do processo, clique em "CSV" ou "Excel" (ou "Descargar CSV" (Baixar CSV) / "Descargar Excel" (Baixar Excel) no detalhe).</li>
<li><strong>Envie cada cobrança.</strong> O arquivo traz uma linha por pessoa com o código Pix copia e cola, a linha digitável e o PDF, ou o QR. Use-o com a sua ferramenta de envio, por exemplo WhatsApp ou e-mail.</li>
</ol>
<h2>Perguntas frequentes</h2>
<p><strong>O arquivo tem dados pessoais?</strong> Sim: o CPF completo de cada pessoa, porque as ferramentas de envio precisam dele. Guarde-o em um lugar seguro.</p>
<p><strong>Quanto tempo vale o QR do Pix Automático?</strong> 72 horas. Envie o quanto antes.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt
Título: Como ver o detalhe por pessoa de um processo de Pix ou boletos
Slug: como-ver-o-detalhe-de-um-processo-de-pix
Categoría: Trackers
Resumen: Aprenda a conferir quem pagou, copiar um Pix, abrir o PDF de um boleto e ver por que alguém ficou sem cobrança.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-os-trackers-de-pix-e-boletos-pagarme, como-acompanhar-um-processo-de-pix-ou-boletos, como-baixar-os-pix-de-um-segmento
--- CUERPO (HTML) ---
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra o detalhe.</strong> Na linha do processo, clique em "Ver detalle" (Ver detalhe).</li>
<li><strong>Filtre.</strong> Escolha <strong>Todos</strong>, <strong>Generados</strong> (Gerados), <strong>Pagados</strong> (Pagos) ou <strong>No generados</strong> (Não gerados).</li>
<li><strong>Confira cada pessoa.</strong> Você verá <strong>Persona</strong> (Pessoa), <strong>CPF</strong> (mascarado), <strong>Estado</strong> (Status) e a cobrança: <strong>Pix copia e cola</strong> com "Copiar", ou <strong>Línea digitable</strong> (Linha digitável) e "Abrir PDF". No Pix Automático você verá a <strong>Suscripción</strong> (Assinatura).</li>
<li><strong>Confira os motivos.</strong> Em <strong>No generados</strong> (Não gerados), a coluna <strong>Motivo</strong> diz por que a pessoa foi ignorada, por exemplo "Sin CPF/CNPJ válido" (Sem CPF/CNPJ válido) ou "Ya tiene una suscripción activa" (Já tem uma assinatura ativa).</li>
</ol>
<h2>Status por pessoa</h2>
<ul>
<li><strong>Pendiente</strong> (Pendente), <strong>Pagado</strong> (Pago), <strong>Vencido</strong>, <strong>Fallido</strong> (Falhou) ou <strong>No generado</strong> (Não gerado).</li>
<li>No Pix Automático, também: <strong>Autorizado</strong> (autorizou o débito mensal) e <strong>Pagó el primer mes, sin autorizar</strong> (Pagou o 1º mês, sem autorização).</li>
</ul>
<h2>Perguntas frequentes</h2>
<p><strong>Como corrijo alguém sem cobrança por falta de dados?</strong> Complete os dados em <strong>Personas</strong> (Pessoas) e cobre o segmento de novo.</p>
=== FIN ===
```
