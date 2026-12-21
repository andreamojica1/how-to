# Servicio de recurrencia — tutoriales web (afrus.ai/howto)

Un bloque por tutorial, listo para pegar. Orden: español, inglés, portugués.

## Español

```text
=== TUTORIAL ===
Idioma: es
Título: Qué es el Servicio de recurrencia
Slug: que-es-el-servicio-de-recurrencia
Categoría: Configuración
Resumen: Aprende qué es el Servicio de recurrencia: la pantalla donde configuras los cobros automáticos de tus donaciones recurrentes.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: para-que-sirve-el-servicio-de-recurrencia, como-configurar-el-servicio-de-recurrencia, como-elegir-los-ciclos-fallidos-antes-de-churn, como-restaurar-los-valores-por-defecto-del-servicio-de-recurrencia, como-activar-el-modo-manual, como-disenar-los-correos-de-servicio, como-enviar-el-enlace-para-actualizar-la-tarjeta, como-cobrar-el-mes-en-modo-manual
--- CUERPO (HTML) ---
<p><strong>El Servicio de recurrencia es la pantalla donde configuras cómo AFRUS hace los cobros automáticos de tus donaciones mensuales y recurrentes.</strong> En la pantalla aparece con el título <strong>Configuración del Motor de Recurrencia</strong>.</p>
<p>Tiene tres bloques: <strong>Cuándo se cobra</strong> (en qué días del mes), <strong>Qué pasa si un cobro falla</strong> (cuántas veces y en qué días se reintenta, y cuántos ciclos seguidos pueden fallar antes de que la suscripción pase a Churn) y <strong>Ejemplo con esta configuración</strong> (una tabla que muestra cómo quedarían los cobros antes de guardar).</p>
<p>Arriba a la derecha verás <strong>Por defecto</strong> si usas la configuración original de AFRUS, o <strong>Personalizada</strong> si cambiaste algo.</p>
<h2>Valores por defecto</h2>
<ul>
<li><strong>Modo mejorado:</strong> Charities, con los días de cobro 1, 7, 15 y 21.</li>
<li><strong>Modo de reintento:</strong> Charities retries, con Días consecutivos.</li>
<li><strong>Reintentos por ciclo:</strong> 4. <strong>Reintentos entre días de cobro:</strong> 2.</li>
<li><strong>Ciclos fallidos antes de churn:</strong> 12.</li>
</ul>
<h2>Dónde lo encuentras</h2>
<p>En <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong>.</p>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Aplica a todas mis pasarelas?</strong> No. Si tu pasarela cobra las suscripciones por su cuenta (por ejemplo Stripe, PayU o Pagar.me), es la pasarela la que decide cuándo se cobra.</p>
<p><strong>¿Aquí elijo si la donación es mensual o anual?</strong> Ya no. Cada suscripción se cobra con la frecuencia que el donante eligió en el formulario. Las frecuencias que ofreces se eligen en cada widget.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Para qué sirve el Servicio de recurrencia
Slug: para-que-sirve-el-servicio-de-recurrencia
Categoría: Configuración
Resumen: Aprende para qué sirve el Servicio de recurrencia: elegir cuándo se cobra, qué pasa cuando un cobro falla y cuándo una suscripción pasa a Churn.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-es-el-servicio-de-recurrencia, como-configurar-el-servicio-de-recurrencia, como-elegir-los-ciclos-fallidos-antes-de-churn, como-activar-el-modo-manual
--- CUERPO (HTML) ---
<p>El Servicio de recurrencia te permite:</p>
<ul>
<li><strong>Elegir cuándo se cobra:</strong> con el modo <strong>Standard</strong>, en los días de cobro de tu organización (<strong>Charities</strong>) o solo cuando tu organización crea el cobro (<strong>Manual</strong>).</li>
<li><strong>Decidir qué pasa si un cobro falla:</strong> cuántas veces se vuelve a intentar dentro del mes y en qué días.</li>
<li><strong>Decidir cuántos ciclos seguidos sin cobro aceptas</strong> antes de que una suscripción pase a <strong>Churn</strong>.</li>
<li><strong>Ver un ejemplo de cómo quedarían los cobros</strong> antes de guardar.</li>
<li><strong>Volver a la configuración original</strong> con un solo botón.</li>
</ul>
<p>Los cambios se aplican a los próximos ciclos de cobro.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo configurar el Servicio de recurrencia
Slug: como-configurar-el-servicio-de-recurrencia
Categoría: Configuración
Resumen: Aprende a configurar los días de cobro, los reintentos y los ciclos fallidos antes de churn de tus donaciones recurrentes en AFRUS.
Tiempo de lectura: 3 min
Video: no
Imagen de portada: pendiente
Relacionados: que-es-el-servicio-de-recurrencia, como-elegir-los-ciclos-fallidos-antes-de-churn, como-restaurar-los-valores-por-defecto-del-servicio-de-recurrencia, como-activar-el-modo-manual
--- CUERPO (HTML) ---
<h2>Antes de empezar</h2>
<p>Necesitas acceso a Configuración. Los cambios no son inmediatos: se aplican a los próximos ciclos de cobro.</p>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre la pantalla.</strong> Ve a <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong>.</li>
<li><strong>Elige cuándo se cobra.</strong> En <strong>Modo mejorado</strong>, elige <strong>Standard</strong> (el mismo día del mes que el cobro anterior), <strong>Charities</strong> (recomendado: en los días de cobro de tu organización) o <strong>Manual</strong>.</li>
<li><strong>Si elegiste Charities, marca los días de cobro</strong> en <strong>Días de cobro (Charities)</strong>, entre el 1 y el 28. Cada mes, el cobro pasa al día de cobro más cercano anterior, hasta llegar al más temprano. Un día 29, 30 o 31 guardado antes aparece en rojo: cámbialo.</li>
<li><strong>Decide qué pasa si un cobro falla.</strong> En <strong>Modo de reintento</strong>, elige <strong>Charities retries</strong> (recomendado) o <strong>Standard retries</strong>. Con <strong>Standard</strong>, este campo queda fijo en <strong>Standard retries</strong>.</li>
<li><strong>Define los reintentos.</strong> En <strong>Días de reintento</strong>, elige <strong>Días consecutivos</strong> e indica <strong>Reintentos por ciclo</strong> (y, solo con Charities y Charities retries, <strong>Reintentos entre días de cobro</strong>), o elige <strong>Fechas específicas</strong> y marca las <strong>Fechas específicas de reintento</strong>.</li>
<li><strong>Indica los ciclos fallidos antes de churn</strong>: entre 1 y 36 (por defecto, 12).</li>
<li><strong>Revisa el ejemplo.</strong> La tabla <strong>Ejemplo con esta configuración</strong> muestra el día, el intento y el motivo de cada cobro y reintento de un donante cuya tarjeta se rechaza, y cambia con cada opción.</li>
<li><strong>Guarda los cambios</strong> con "Guardar". Si un campo está en rojo, el botón queda gris hasta que lo corrijas.</li>
</ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Se puede deshacer?</strong> Sí. Cambia las opciones cuando quieras, o pulsa "Restaurar valores por defecto".</p>
<p><strong>¿Cuántos intentos hay en total?</strong> Con días consecutivos, <strong>Reintentos por ciclo</strong> no cuenta el cobro original: 4 reintentos son hasta 5 intentos en el ciclo. Con fechas específicas, hay un reintento en cada fecha marcada.</p>
<p><strong>¿Qué pasa con una suscripción que no se puede cobrar?</strong> Cuando llega a los <strong>Ciclos fallidos antes de churn</strong>, pasa a <strong>Churn</strong>: ya no se cobra y solo vuelve si el donante cambia su medio de pago.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo elegir los ciclos fallidos antes de churn
Slug: como-elegir-los-ciclos-fallidos-antes-de-churn
Categoría: Configuración
Resumen: Aprende a decidir cuántos ciclos de cobro seguidos pueden fallar antes de que una suscripción pase a Churn.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-es-el-servicio-de-recurrencia, como-configurar-el-servicio-de-recurrencia, como-enviar-el-enlace-para-actualizar-la-tarjeta, como-cobrar-el-mes-en-modo-manual
--- CUERPO (HTML) ---
<p>Con <strong>Ciclos fallidos antes de churn</strong> decides cuánto tiempo sigue AFRUS intentando cobrar a un donante cuya tarjeta no funciona. Cuando una suscripción llega a ese número de ciclos seguidos sin un cobro exitoso, pasa al estado <strong>Churn</strong>.</p>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre la pantalla.</strong> Ve a <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong>.</li>
<li><strong>Busca el campo.</strong> En el bloque <strong>Qué pasa si un cobro falla</strong>, encuentra <strong>Ciclos fallidos antes de churn</strong>.</li>
<li><strong>Escribe el número.</strong> Un número entero entre 1 y 36. Por defecto es 12.</li>
<li><strong>Guarda</strong> con "Guardar". Se aplica a los próximos ciclos de cobro.</li>
</ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Un cobro exitoso reinicia la cuenta?</strong> Sí. La cuenta es de ciclos seguidos con cobro fallido.</p>
<p><strong>¿Qué significa Churn?</strong> La suscripción ya no se puede cobrar y solo vuelve si el donante cambia su medio de pago. Desde la suscripción puedes enviarle un enlace para registrar una tarjeta nueva.</p>
<p><strong>¿Aparece en modo manual?</strong> No. En modo manual AFRUS no cobra solo, así que una suscripción no pasa a Churn por falta de cobro. El valor guardado se conserva.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo restaurar los valores por defecto del Servicio de recurrencia
Slug: como-restaurar-los-valores-por-defecto-del-servicio-de-recurrencia
Categoría: Configuración
Resumen: Aprende a volver a la configuración original de AFRUS en el Servicio de recurrencia.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-es-el-servicio-de-recurrencia, como-configurar-el-servicio-de-recurrencia
--- CUERPO (HTML) ---
<p>Si cambiaste la configuración de cobros y quieres volver a la original de AFRUS, puedes hacerlo con un solo botón.</p>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre la pantalla.</strong> Ve a <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong>.</li>
<li><strong>Pulsa "Restaurar valores por defecto"</strong>, abajo a la izquierda.</li>
<li><strong>Confirma.</strong> Lee el aviso <em>"¿Estás seguro de que deseas restaurar la configuración por defecto? Se eliminará tu configuración personalizada."</em> y pulsa "Confirmar".</li>
</ol>
<p>Al terminar, la etiqueta de arriba pasa a <strong>Por defecto</strong>.</p>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Se puede deshacer?</strong> Tu configuración personalizada se elimina. Para recuperarla, vuelve a elegir las opciones y guarda.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo activar el modo manual
Slug: como-activar-el-modo-manual
Categoría: Configuración
Resumen: Aprende a activar el modo manual del Servicio de recurrencia, para que tu organización decida cuándo se cobra cada mes.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-es-el-servicio-de-recurrencia, para-que-sirve-el-servicio-de-recurrencia, como-configurar-el-servicio-de-recurrencia
--- CUERPO (HTML) ---
<p>En modo manual, AFRUS no crea ni reintenta cobros: alguien de tu organización crea el cobro de cada mes. Si nadie lo hace, el mes no se cobra.</p>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre la pantalla.</strong> Ve a <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong>.</li>
<li><strong>Elige Manual</strong> en <strong>Modo mejorado</strong>. La configuración de reintentos, los ciclos fallidos antes de churn y el ejemplo dejan de aplicar.</li>
<li><strong>Guarda.</strong> El nuevo modo se aplica a las suscripciones en segundo plano.</li>
</ol>
<h2>Ten en cuenta</h2>
<ul>
<li>Al pasar a manual, se cancelan los cobros futuros ya programados. Los cobros con fecha de hoy o anterior y los boletos quedan como están.</li>
<li>Un cobro rechazado no se reintenta y no pausa ni cancela la suscripción.</li>
<li>Las suscripciones con Pix Automático (solo en Brasil) no pueden estar en modo manual, y algunas pasarelas con fecha de cobro fija tampoco lo admiten: la pantalla te lo indica al guardar.</li>
</ul>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Se puede deshacer?</strong> Sí. Vuelve a Standard o Charities cuando quieras. Los meses que se saltaron en modo manual nunca se cobran después.</p>
=== FIN ===
```

## English

```text
=== TUTORIAL ===
Idioma: en
Título: What the Recurrence service is
Slug: what-is-the-recurrence-service
Categoría: Configuración
Resumen: Learn what the Recurrence service is: the screen where you set up the automatic charges of your recurring donations.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-the-recurrence-service-for, how-to-set-up-the-recurrence-service, how-to-set-failed-cycles-before-churn, how-to-restore-the-recurrence-service-defaults, how-to-turn-on-manual-mode, how-to-design-service-emails, how-to-send-the-card-update-link, how-to-charge-the-month-in-manual-mode
--- CUERPO (HTML) ---
<p><strong>The Recurrence service is the screen where you set how AFRUS makes the automatic charges of your monthly and recurring donations.</strong> On screen it appears with the title <strong>Configuración del Motor de Recurrencia</strong> (Recurrence Engine Settings).</p>
<p>It has three blocks: <strong>Cuándo se cobra</strong> (When donors are charged: on which days of the month), <strong>Qué pasa si un cobro falla</strong> (When a charge fails: how many times and on which days it's retried, and how many cycles in a row can fail before the subscription moves to Churn) and <strong>Ejemplo con esta configuración</strong> (Example with these settings: a table that shows how charges would look before you save).</p>
<p>At the top right you'll see <strong>Por defecto</strong> (Default) if you use AFRUS's original settings, or <strong>Personalizada</strong> (Custom) if you changed something.</p>
<h2>Default values</h2>
<ul>
<li><strong>Modo mejorado</strong> (Enhanced mode): Charities, with billing days 1, 7, 15 and 21.</li>
<li><strong>Modo de reintento</strong> (Retry mode): Charities retries, with Días consecutivos (Consecutive days).</li>
<li><strong>Reintentos por ciclo</strong> (Retries per cycle): 4. <strong>Reintentos entre días de cobro</strong> (Retries between payment days): 2.</li>
<li><strong>Ciclos fallidos antes de churn</strong> (Failed cycles before churn): 12.</li>
</ul>
<h2>Where to find it</h2>
<p>In <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong> (Payments &gt; Recurrence Service).</p>
<h2>Frequently asked questions</h2>
<p><strong>Does it apply to all my gateways?</strong> No. If your gateway charges subscriptions on its own (for example Stripe, PayU or Pagar.me), the gateway decides when to charge.</p>
<p><strong>Do I choose here whether the donation is monthly or annual?</strong> Not anymore. Each subscription is charged with the frequency the donor chose on the form. The frequencies you offer are chosen in each widget.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: What the Recurrence service is for
Slug: what-is-the-recurrence-service-for
Categoría: Configuración
Resumen: Learn what the Recurrence service is for: choosing when to charge, what happens when a charge fails and when a subscription moves to Churn.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-the-recurrence-service, how-to-set-up-the-recurrence-service, how-to-set-failed-cycles-before-churn, how-to-turn-on-manual-mode
--- CUERPO (HTML) ---
<p>The Recurrence service lets you:</p>
<ul>
<li><strong>Choose when to charge:</strong> with <strong>Standard</strong> mode, on your organization's billing days (<strong>Charities</strong>) or only when your organization creates the charge (<strong>Manual</strong>).</li>
<li><strong>Decide what happens if a charge fails:</strong> how many times it's tried again within the month and on which days.</li>
<li><strong>Decide how many failed cycles in a row you accept</strong> before a subscription moves to <strong>Churn</strong>.</li>
<li><strong>See an example of how charges would look</strong> before saving.</li>
<li><strong>Go back to the original settings</strong> with a single button.</li>
</ul>
<p>Changes apply to the next billing cycles.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to set up the Recurrence service
Slug: how-to-set-up-the-recurrence-service
Categoría: Configuración
Resumen: Learn how to set the billing days, retries and failed cycles before churn of your recurring donations in AFRUS.
Tiempo de lectura: 3 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-the-recurrence-service, how-to-set-failed-cycles-before-churn, how-to-restore-the-recurrence-service-defaults, how-to-turn-on-manual-mode
--- CUERPO (HTML) ---
<h2>Before you start</h2>
<p>You need access to Configuración (Settings). Changes are not immediate: they apply to the next billing cycles.</p>
<h2>Step by step</h2>
<ol>
<li><strong>Open the screen.</strong> Go to <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong> (Payments &gt; Recurrence Service).</li>
<li><strong>Choose when to charge.</strong> In <strong>Modo mejorado</strong> (Enhanced mode), choose <strong>Standard</strong> (the same day of the month as the previous charge), <strong>Charities</strong> (recommended: on your organization's billing days) or <strong>Manual</strong>.</li>
<li><strong>If you chose Charities, select the billing days</strong> in <strong>Días de cobro (Charities)</strong> (Payment days (Charities)), between the 1st and the 28th. Each month, the charge moves to the closest earlier billing day, until it reaches the earliest one. A 29th, 30th or 31st saved earlier shows in red: change it.</li>
<li><strong>Decide what happens if a charge fails.</strong> In <strong>Modo de reintento</strong> (Retry mode), choose <strong>Charities retries</strong> (recommended) or <strong>Standard retries</strong>. With <strong>Standard</strong>, this field is locked to <strong>Standard retries</strong>.</li>
<li><strong>Set the retries.</strong> In <strong>Días de reintento</strong> (Retry days), choose <strong>Días consecutivos</strong> (Consecutive days) and set <strong>Reintentos por ciclo</strong> (Retries per cycle) (and, only with Charities and Charities retries, <strong>Reintentos entre días de cobro</strong> / Retries between payment days), or choose <strong>Fechas específicas</strong> (Specific dates) and select the <strong>Fechas específicas de reintento</strong> (Specific retry dates).</li>
<li><strong>Set the failed cycles before churn</strong>: from 1 to 36 (12 by default).</li>
<li><strong>Check the example.</strong> The <strong>Ejemplo con esta configuración</strong> (Example with these settings) table shows the day, attempt and reason of each charge and retry for a donor whose card is declined, and it changes with each option.</li>
<li><strong>Save the changes</strong> with "Guardar" (Save). If a field is in red, the button stays grey until you fix it.</li>
</ol>
<h2>Frequently asked questions</h2>
<p><strong>Can it be undone?</strong> Yes. Change the options whenever you want, or click "Restaurar valores por defecto" (Restore defaults).</p>
<p><strong>How many attempts are there in total?</strong> With consecutive days, <strong>Reintentos por ciclo</strong> doesn't count the original charge: 4 retries are up to 5 attempts in the cycle. With specific dates, there's one retry on each selected date.</p>
<p><strong>What happens to a subscription that can't be charged?</strong> When it reaches the <strong>Ciclos fallidos antes de churn</strong> (Failed cycles before churn), it moves to <strong>Churn</strong>: it's no longer charged and only comes back if the donor changes their payment method.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to set the failed cycles before churn
Slug: how-to-set-failed-cycles-before-churn
Categoría: Configuración
Resumen: Learn how to decide how many billing cycles in a row can fail before a subscription moves to Churn.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-the-recurrence-service, how-to-set-up-the-recurrence-service, how-to-send-the-card-update-link, how-to-charge-the-month-in-manual-mode
--- CUERPO (HTML) ---
<p>With <strong>Ciclos fallidos antes de churn</strong> (Failed cycles before churn) you decide how long AFRUS keeps trying to charge a donor whose card isn't working. When a subscription reaches that number of cycles in a row without a successful charge, it moves to the <strong>Churn</strong> status.</p>
<h2>Step by step</h2>
<ol>
<li><strong>Open the screen.</strong> Go to <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong> (Payments &gt; Recurrence Service).</li>
<li><strong>Find the field.</strong> In the <strong>Qué pasa si un cobro falla</strong> (When a charge fails) block, find <strong>Ciclos fallidos antes de churn</strong>.</li>
<li><strong>Type the number.</strong> A whole number from 1 to 36. The default is 12.</li>
<li><strong>Save</strong> with "Guardar" (Save). It applies to the next billing cycles.</li>
</ol>
<h2>Frequently asked questions</h2>
<p><strong>Does a successful charge reset the count?</strong> Yes. The count is of failed cycles in a row.</p>
<p><strong>What does Churn mean?</strong> The subscription can no longer be charged and only comes back if the donor changes their payment method. From the subscription you can send them a link to register a new card.</p>
<p><strong>Does it show in manual mode?</strong> No. In manual mode AFRUS doesn't charge on its own, so a subscription doesn't move to Churn for lack of charges. The saved value is kept.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to restore the Recurrence service defaults
Slug: how-to-restore-the-recurrence-service-defaults
Categoría: Configuración
Resumen: Learn how to go back to AFRUS's original settings in the Recurrence service.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-the-recurrence-service, how-to-set-up-the-recurrence-service
--- CUERPO (HTML) ---
<p>If you changed the charge settings and want to go back to AFRUS's original ones, you can do it with a single button.</p>
<h2>Step by step</h2>
<ol>
<li><strong>Open the screen.</strong> Go to <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong> (Payments &gt; Recurrence Service).</li>
<li><strong>Click "Restaurar valores por defecto"</strong> (Restore defaults), at the bottom left.</li>
<li><strong>Confirm.</strong> Read the message <em>"¿Estás seguro de que deseas restaurar la configuración por defecto? Se eliminará tu configuración personalizada."</em> (Are you sure you want to restore the default configuration? Your custom configuration will be deleted.) and click "Confirmar" (Confirm).</li>
</ol>
<p>When you're done, the label at the top changes to <strong>Por defecto</strong> (Default).</p>
<h2>Frequently asked questions</h2>
<p><strong>Can it be undone?</strong> Your custom settings are deleted. To get them back, choose the options again and save.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to turn on manual mode
Slug: how-to-turn-on-manual-mode
Categoría: Configuración
Resumen: Learn how to turn on the Recurrence service's manual mode, so your organization decides when each month is charged.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-the-recurrence-service, what-is-the-recurrence-service-for, how-to-set-up-the-recurrence-service
--- CUERPO (HTML) ---
<p>In manual mode, AFRUS doesn't create or retry charges: someone in your organization creates each month's charge. If nobody does, the month isn't charged.</p>
<h2>Step by step</h2>
<ol>
<li><strong>Open the screen.</strong> Go to <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong> (Payments &gt; Recurrence Service).</li>
<li><strong>Choose Manual</strong> in <strong>Modo mejorado</strong> (Enhanced mode). The retry settings, the failed cycles before churn and the example no longer apply.</li>
<li><strong>Save.</strong> The new mode is applied to subscriptions in the background.</li>
</ol>
<h2>Keep in mind</h2>
<ul>
<li>When you switch to manual, future scheduled charges are cancelled. Charges dated today or earlier and boletos are left as they are.</li>
<li>A declined charge isn't retried and doesn't pause or cancel the subscription.</li>
<li>Pix Automático subscriptions (Brazil only) can't be in manual mode, and some gateways with a fixed charge date don't support it either: the screen tells you when you save.</li>
</ul>
<h2>Frequently asked questions</h2>
<p><strong>Can it be undone?</strong> Yes. Go back to Standard or Charities whenever you want. The months skipped in manual mode are never charged afterwards.</p>
=== FIN ===
```

## Português

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: O que é o Serviço de recorrência
Slug: o-que-e-o-servico-de-recorrencia
Categoría: Configuración
Resumen: Aprenda o que é o Serviço de recorrência: a tela onde você configura as cobranças automáticas das suas doações recorrentes.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: para-que-serve-o-servico-de-recorrencia, como-configurar-o-servico-de-recorrencia, como-definir-os-ciclos-com-falha-antes-do-churn, como-restaurar-os-padroes-do-servico-de-recorrencia, como-ativar-o-modo-manual, como-criar-os-e-mails-de-servico, como-enviar-o-link-para-atualizar-o-cartao, como-cobrar-o-mes-no-modo-manual
--- CUERPO (HTML) ---
<p><strong>O Serviço de recorrência é a tela onde você configura como a AFRUS faz as cobranças automáticas das suas doações mensais e recorrentes.</strong> Na tela, ele aparece com o título <strong>Configuración del Motor de Recurrencia</strong> (Configurações do Motor de Recorrência).</p>
<p>Tem três blocos: <strong>Cuándo se cobra</strong> (Quando a cobrança é feita: em quais dias do mês), <strong>Qué pasa si un cobro falla</strong> (Quando uma cobrança falha: quantas vezes e em quais dias se tenta de novo, e quantos ciclos seguidos podem falhar antes de a assinatura passar para Churn) e <strong>Ejemplo con esta configuración</strong> (Exemplo com esta configuração: uma tabela que mostra como ficariam as cobranças antes de salvar).</p>
<p>No canto superior direito você verá <strong>Por defecto</strong> (Padrão) se usa a configuração original da AFRUS, ou <strong>Personalizada</strong> se mudou algo.</p>
<h2>Valores padrão</h2>
<ul>
<li><strong>Modo mejorado</strong> (Modo aprimorado): Charities, com os dias de cobrança 1, 7, 15 e 21.</li>
<li><strong>Modo de reintento</strong> (Modo de nova tentativa): Charities retries, com Días consecutivos (Dias consecutivos).</li>
<li><strong>Reintentos por ciclo</strong> (Novas tentativas por ciclo): 4. <strong>Reintentos entre días de cobro</strong> (Novas tentativas entre dias de cobrança): 2.</li>
<li><strong>Ciclos fallidos antes de churn</strong> (Ciclos com falha antes do churn): 12.</li>
</ul>
<h2>Onde encontrar</h2>
<p>Em <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong> (Pagamentos &gt; Serviço de recorrência).</p>
<h2>Perguntas frequentes</h2>
<p><strong>Vale para todos os meus gateways?</strong> Não. Se o seu gateway cobra as assinaturas por conta própria (por exemplo Stripe, PayU ou Pagar.me), é o gateway que decide quando cobrar.</p>
<p><strong>Escolho aqui se a doação é mensal ou anual?</strong> Não mais. Cada assinatura é cobrada com a frequência que o doador escolheu no formulário. As frequências que você oferece são escolhidas em cada widget.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Para que serve o Serviço de recorrência
Slug: para-que-serve-o-servico-de-recorrencia
Categoría: Configuración
Resumen: Aprenda para que serve o Serviço de recorrência: escolher quando cobrar, o que acontece quando uma cobrança falha e quando a assinatura passa para Churn.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-e-o-servico-de-recorrencia, como-configurar-o-servico-de-recorrencia, como-definir-os-ciclos-com-falha-antes-do-churn, como-ativar-o-modo-manual
--- CUERPO (HTML) ---
<p>O Serviço de recorrência permite:</p>
<ul>
<li><strong>Escolher quando cobrar:</strong> com o modo <strong>Standard</strong>, nos dias de cobrança da sua organização (<strong>Charities</strong>) ou só quando sua organização cria a cobrança (<strong>Manual</strong>).</li>
<li><strong>Decidir o que acontece se uma cobrança falha:</strong> quantas vezes se tenta de novo dentro do mês e em quais dias.</li>
<li><strong>Decidir quantos ciclos seguidos sem cobrança você aceita</strong> antes de uma assinatura passar para <strong>Churn</strong>.</li>
<li><strong>Ver um exemplo de como ficariam as cobranças</strong> antes de salvar.</li>
<li><strong>Voltar à configuração original</strong> com um único botão.</li>
</ul>
<p>As mudanças são aplicadas aos próximos ciclos de cobrança.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como configurar o Serviço de recorrência
Slug: como-configurar-o-servico-de-recorrencia
Categoría: Configuración
Resumen: Aprenda a configurar os dias de cobrança, as novas tentativas e os ciclos com falha antes do churn das suas doações recorrentes na AFRUS.
Tiempo de lectura: 3 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-e-o-servico-de-recorrencia, como-definir-os-ciclos-com-falha-antes-do-churn, como-restaurar-os-padroes-do-servico-de-recorrencia, como-ativar-o-modo-manual
--- CUERPO (HTML) ---
<h2>Antes de começar</h2>
<p>Você precisa de acesso a Configuración (Configurações). As mudanças não são imediatas: são aplicadas aos próximos ciclos de cobrança.</p>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra a tela.</strong> Vá em <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong> (Pagamentos &gt; Serviço de recorrência).</li>
<li><strong>Escolha quando cobrar.</strong> Em <strong>Modo mejorado</strong> (Modo aprimorado), escolha <strong>Standard</strong> (o mesmo dia do mês da cobrança anterior), <strong>Charities</strong> (recomendado: nos dias de cobrança da sua organização) ou <strong>Manual</strong>.</li>
<li><strong>Se escolheu Charities, marque os dias de cobrança</strong> em <strong>Días de cobro (Charities)</strong> (Dias de cobrança (Charities)), entre o dia 1 e o 28. A cada mês, a cobrança passa para o dia de cobrança anterior mais próximo, até chegar ao mais cedo. Um dia 29, 30 ou 31 salvo antes aparece em vermelho: troque-o.</li>
<li><strong>Decida o que acontece se uma cobrança falha.</strong> Em <strong>Modo de reintento</strong> (Modo de nova tentativa), escolha <strong>Charities retries</strong> (recomendado) ou <strong>Standard retries</strong>. Com <strong>Standard</strong>, este campo fica fixo em <strong>Standard retries</strong>.</li>
<li><strong>Defina as novas tentativas.</strong> Em <strong>Días de reintento</strong> (Dias de nova tentativa), escolha <strong>Días consecutivos</strong> (Dias consecutivos) e indique <strong>Reintentos por ciclo</strong> (Novas tentativas por ciclo) (e, só com Charities e Charities retries, <strong>Reintentos entre días de cobro</strong> / Novas tentativas entre dias de cobrança), ou escolha <strong>Fechas específicas</strong> (Datas específicas) e marque as <strong>Fechas específicas de reintento</strong> (Datas específicas de nova tentativa).</li>
<li><strong>Indique os ciclos com falha antes do churn</strong>: entre 1 e 36 (o padrão é 12).</li>
<li><strong>Confira o exemplo.</strong> A tabela <strong>Ejemplo con esta configuración</strong> (Exemplo com esta configuração) mostra o dia, a tentativa e o motivo de cada cobrança e nova tentativa de um doador cujo cartão é recusado, e muda a cada opção.</li>
<li><strong>Salve as mudanças</strong> com "Guardar" (Salvar). Se um campo estiver em vermelho, o botão fica cinza até você corrigir.</li>
</ol>
<h2>Perguntas frequentes</h2>
<p><strong>Dá para desfazer?</strong> Sim. Mude as opções quando quiser, ou clique em "Restaurar valores por defecto" (Restaurar padrões).</p>
<p><strong>Quantas tentativas há no total?</strong> Com dias consecutivos, <strong>Reintentos por ciclo</strong> não conta a cobrança original: 4 novas tentativas são até 5 tentativas no ciclo. Com datas específicas, há uma nova tentativa em cada data marcada.</p>
<p><strong>O que acontece com uma assinatura que não pode ser cobrada?</strong> Quando chega aos <strong>Ciclos fallidos antes de churn</strong> (Ciclos com falha antes do churn), ela passa para <strong>Churn</strong>: não é mais cobrada e só volta se o doador mudar o meio de pagamento.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como definir os ciclos com falha antes do churn
Slug: como-definir-os-ciclos-com-falha-antes-do-churn
Categoría: Configuración
Resumen: Aprenda a decidir quantos ciclos de cobrança seguidos podem falhar antes de uma assinatura passar para Churn.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-e-o-servico-de-recorrencia, como-configurar-o-servico-de-recorrencia, como-enviar-o-link-para-atualizar-o-cartao, como-cobrar-o-mes-no-modo-manual
--- CUERPO (HTML) ---
<p>Com <strong>Ciclos fallidos antes de churn</strong> (Ciclos com falha antes do churn) você decide por quanto tempo a AFRUS continua tentando cobrar um doador cujo cartão não funciona. Quando uma assinatura chega a esse número de ciclos seguidos sem uma cobrança aprovada, ela passa para o status <strong>Churn</strong>.</p>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra a tela.</strong> Vá em <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong> (Pagamentos &gt; Serviço de recorrência).</li>
<li><strong>Encontre o campo.</strong> No bloco <strong>Qué pasa si un cobro falla</strong> (Quando uma cobrança falha), encontre <strong>Ciclos fallidos antes de churn</strong>.</li>
<li><strong>Escreva o número.</strong> Um número inteiro entre 1 e 36. O padrão é 12.</li>
<li><strong>Salve</strong> com "Guardar" (Salvar). Vale para os próximos ciclos de cobrança.</li>
</ol>
<h2>Perguntas frequentes</h2>
<p><strong>Uma cobrança aprovada reinicia a contagem?</strong> Sim. A contagem é de ciclos seguidos com cobrança com falha.</p>
<p><strong>O que significa Churn?</strong> A assinatura não pode mais ser cobrada e só volta se o doador mudar o meio de pagamento. Na assinatura, você pode enviar a ele um link para cadastrar um cartão novo.</p>
<p><strong>Aparece no modo manual?</strong> Não. No modo manual a AFRUS não cobra sozinha, então uma assinatura não passa para Churn por falta de cobrança. O valor salvo é mantido.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como restaurar os padrões do Serviço de recorrência
Slug: como-restaurar-os-padroes-do-servico-de-recorrencia
Categoría: Configuración
Resumen: Aprenda a voltar à configuração original da AFRUS no Serviço de recorrência.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-e-o-servico-de-recorrencia, como-configurar-o-servico-de-recorrencia
--- CUERPO (HTML) ---
<p>Se você mudou a configuração de cobranças e quer voltar à original da AFRUS, pode fazer isso com um único botão.</p>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra a tela.</strong> Vá em <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong> (Pagamentos &gt; Serviço de recorrência).</li>
<li><strong>Clique em "Restaurar valores por defecto"</strong> (Restaurar padrões), no canto inferior esquerdo.</li>
<li><strong>Confirme.</strong> Leia o aviso <em>"¿Estás seguro de que deseas restaurar la configuración por defecto? Se eliminará tu configuración personalizada."</em> (Tem certeza de que deseja restaurar a configuração padrão? Sua configuração personalizada será excluída.) e clique em "Confirmar".</li>
</ol>
<p>Ao terminar, a etiqueta do topo passa para <strong>Por defecto</strong> (Padrão).</p>
<h2>Perguntas frequentes</h2>
<p><strong>Dá para desfazer?</strong> Sua configuração personalizada é excluída. Para recuperá-la, escolha as opções de novo e salve.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como ativar o modo manual
Slug: como-ativar-o-modo-manual
Categoría: Configuración
Resumen: Aprenda a ativar o modo manual do Serviço de recorrência, para que sua organização decida quando cada mês é cobrado.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-e-o-servico-de-recorrencia, para-que-serve-o-servico-de-recorrencia, como-configurar-o-servico-de-recorrencia
--- CUERPO (HTML) ---
<p>No modo manual, a AFRUS não cria nem tenta de novo cobranças: alguém da sua organização cria a cobrança de cada mês. Se ninguém fizer, o mês não é cobrado.</p>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra a tela.</strong> Vá em <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong> (Pagamentos &gt; Serviço de recorrência).</li>
<li><strong>Escolha Manual</strong> em <strong>Modo mejorado</strong> (Modo aprimorado). As configurações de novas tentativas, os ciclos com falha antes do churn e o exemplo deixam de valer.</li>
<li><strong>Salve.</strong> O novo modo é aplicado às assinaturas em segundo plano.</li>
</ol>
<h2>Atenção</h2>
<ul>
<li>Ao passar para o manual, as cobranças futuras já agendadas são canceladas. Cobranças com data de hoje ou anterior e boletos ficam como estão.</li>
<li>Uma cobrança recusada não tem nova tentativa e a assinatura não é pausada nem cancelada.</li>
<li>Assinaturas com Pix Automático (só no Brasil) não podem ficar no modo manual, e alguns gateways com data de cobrança fixa também não aceitam: a tela avisa ao salvar.</li>
</ul>
<h2>Perguntas frequentes</h2>
<p><strong>Dá para desfazer?</strong> Sim. Volte para Standard ou Charities quando quiser. Os meses pulados no modo manual nunca são cobrados depois.</p>
=== FIN ===
```
