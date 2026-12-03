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
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: para-que-sirve-el-servicio-de-recurrencia, como-configurar-el-servicio-de-recurrencia, como-activar-el-modo-manual
--- CUERPO (HTML) ---
<p><strong>El Servicio de recurrencia es la pantalla donde configuras cómo AFRUS hace los cobros automáticos de tus donaciones mensuales y recurrentes.</strong> En la pantalla aparece con el título <strong>Configuración del Motor de Recurrencia</strong>.</p>
<p>Tiene dos partes: <strong>Cuándo se cobra</strong> (en qué días del mes) y <strong>Qué pasa si un cobro falla</strong> (cuántas veces y en qué días se reintenta).</p>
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
Resumen: Aprende para qué sirve el Servicio de recurrencia: elegir cuándo se cobra y qué pasa cuando un cobro recurrente falla.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-es-el-servicio-de-recurrencia, como-configurar-el-servicio-de-recurrencia, como-activar-el-modo-manual
--- CUERPO (HTML) ---
<p>El Servicio de recurrencia te permite:</p>
<ul>
<li><strong>Elegir cuándo se cobra:</strong> con el modo <strong>Standard</strong>, en los días de cobro de tu organización (<strong>Charities</strong>) o solo cuando tu organización crea el cobro (<strong>Manual</strong>).</li>
<li><strong>Decidir qué pasa si un cobro falla:</strong> cuántas veces se vuelve a intentar dentro del mes y en qué días.</li>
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
Resumen: Aprende a configurar los días de cobro y los reintentos de tus donaciones recurrentes en AFRUS.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-es-el-servicio-de-recurrencia, para-que-sirve-el-servicio-de-recurrencia, como-activar-el-modo-manual
--- CUERPO (HTML) ---
<h2>Antes de empezar</h2>
<p>Necesitas acceso a Configuración. Los cambios no son inmediatos: se aplican a los próximos ciclos de cobro.</p>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre la pantalla.</strong> Ve a <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong>.</li>
<li><strong>Elige cuándo se cobra.</strong> En <strong>Modo mejorado</strong>, elige <strong>Standard</strong>, <strong>Charities</strong> (recomendado) o <strong>Manual</strong>.</li>
<li><strong>Si elegiste Charities, marca los días de cobro</strong> en <strong>Días de cobro (Charities)</strong>, entre el 1 y el 28. Cada mes, el cobro pasa al día de cobro más cercano anterior, hasta llegar al más temprano.</li>
<li><strong>Decide qué pasa si un cobro falla.</strong> En <strong>Modo de reintento</strong>, elige <strong>Charities retries</strong> (recomendado) o <strong>Standard retries</strong>.</li>
<li><strong>Define los reintentos:</strong> <strong>Días de reintento</strong> (<strong>Días consecutivos</strong> o <strong>Fechas específicas</strong>), <strong>Reintentos por ciclo</strong> y, solo con Charities, <strong>Reintentos entre días de cobro</strong>.</li>
<li><strong>Guarda los cambios</strong> con "Guardar".</li>
</ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Se puede deshacer?</strong> Sí. Cambia las opciones cuando quieras, o pulsa "Restaurar valores por defecto".</p>
<p><strong>¿Cuántos intentos hay en total?</strong> <strong>Reintentos por ciclo</strong> no cuenta el cobro original: 4 reintentos son hasta 5 intentos en el ciclo.</p>
<p><strong>¿Cuándo se cancela una suscripción que no se puede cobrar?</strong> Con <strong>Charities retries</strong>, tras 12 meses consecutivos sin un cobro exitoso.</p>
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
<li><strong>Elige Manual</strong> en <strong>Modo mejorado</strong>. La configuración de reintentos deja de aplicar.</li>
<li><strong>Guarda.</strong> El nuevo modo se aplica a las suscripciones en segundo plano.</li>
</ol>
<h2>Ten en cuenta</h2>
<ul>
<li>Al pasar a manual, se cancelan los cobros futuros ya programados. Los cobros con fecha de hoy o anterior y los boletos quedan como están.</li>
<li>Un cobro rechazado no se reintenta y no pausa ni cancela la suscripción.</li>
<li>Las suscripciones con Pix Automático (solo en Brasil) no pueden estar en modo manual.</li>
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
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-the-recurrence-service-for, how-to-set-up-the-recurrence-service, how-to-turn-on-manual-mode
--- CUERPO (HTML) ---
<p><strong>The Recurrence service is the screen where you set how AFRUS makes the automatic charges of your monthly and recurring donations.</strong> On screen it appears with the title <strong>Configuración del Motor de Recurrencia</strong> (Recurrence engine settings).</p>
<p>It has two parts: <strong>Cuándo se cobra</strong> (When to charge: on which days of the month) and <strong>Qué pasa si un cobro falla</strong> (What happens if a charge fails: how many times and on which days it's retried).</p>
<h2>Where to find it</h2>
<p>In <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong>.</p>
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
Resumen: Learn what the Recurrence service is for: choosing when to charge and what happens when a recurring charge fails.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-the-recurrence-service, how-to-set-up-the-recurrence-service, how-to-turn-on-manual-mode
--- CUERPO (HTML) ---
<p>The Recurrence service lets you:</p>
<ul>
<li><strong>Choose when to charge:</strong> with <strong>Standard</strong> mode, on your organization's billing days (<strong>Charities</strong>) or only when your organization creates the charge (<strong>Manual</strong>).</li>
<li><strong>Decide what happens if a charge fails:</strong> how many times it's tried again within the month and on which days.</li>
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
Resumen: Learn how to set the billing days and retries of your recurring donations in AFRUS.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-the-recurrence-service, what-is-the-recurrence-service-for, how-to-turn-on-manual-mode
--- CUERPO (HTML) ---
<h2>Before you start</h2>
<p>You need access to Configuración (Settings). Changes are not immediate: they apply to the next billing cycles.</p>
<h2>Step by step</h2>
<ol>
<li><strong>Open the screen.</strong> Go to <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong>.</li>
<li><strong>Choose when to charge.</strong> In <strong>Modo mejorado</strong> (Enhanced mode), choose <strong>Standard</strong>, <strong>Charities</strong> (recommended) or <strong>Manual</strong>.</li>
<li><strong>If you chose Charities, select the billing days</strong> in <strong>Días de cobro (Charities)</strong>, between the 1st and the 28th. Each month, the charge moves to the closest earlier billing day, until it reaches the earliest one.</li>
<li><strong>Decide what happens if a charge fails.</strong> In <strong>Modo de reintento</strong> (Retry mode), choose <strong>Charities retries</strong> (recommended) or <strong>Standard retries</strong>.</li>
<li><strong>Set the retries:</strong> <strong>Días de reintento</strong> (Retry days: <strong>Días consecutivos</strong> or <strong>Fechas específicas</strong>), <strong>Reintentos por ciclo</strong> (Retries per cycle) and, with Charities only, <strong>Reintentos entre días de cobro</strong> (Retries between billing days).</li>
<li><strong>Save the changes</strong> with "Guardar" (Save).</li>
</ol>
<h2>Frequently asked questions</h2>
<p><strong>Can it be undone?</strong> Yes. Change the options whenever you want, or click "Restaurar valores por defecto" (Restore defaults).</p>
<p><strong>How many attempts are there in total?</strong> <strong>Reintentos por ciclo</strong> doesn't count the original charge: 4 retries are up to 5 attempts in the cycle.</p>
<p><strong>When is a subscription that can't be charged cancelled?</strong> With <strong>Charities retries</strong>, after 12 consecutive months without a successful charge.</p>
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
<li><strong>Open the screen.</strong> Go to <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong>.</li>
<li><strong>Choose Manual</strong> in <strong>Modo mejorado</strong>. The retry settings no longer apply.</li>
<li><strong>Save.</strong> The new mode is applied to subscriptions in the background.</li>
</ol>
<h2>Keep in mind</h2>
<ul>
<li>When you switch to manual, future scheduled charges are cancelled. Charges dated today or earlier and boletos are left as they are.</li>
<li>A declined charge isn't retried and doesn't pause or cancel the subscription.</li>
<li>Pix Automático subscriptions (Brazil only) can't be in manual mode.</li>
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
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: para-que-serve-o-servico-de-recorrencia, como-configurar-o-servico-de-recorrencia, como-ativar-o-modo-manual
--- CUERPO (HTML) ---
<p><strong>O Serviço de recorrência é a tela onde você configura como a AFRUS faz as cobranças automáticas das suas doações mensais e recorrentes.</strong> Na tela, ele aparece com o título <strong>Configuración del Motor de Recurrencia</strong> (Configuração do motor de recorrência).</p>
<p>Tem duas partes: <strong>Cuándo se cobra</strong> (Quando cobrar: em quais dias do mês) e <strong>Qué pasa si un cobro falla</strong> (O que acontece se uma cobrança falha: quantas vezes e em quais dias se tenta de novo).</p>
<h2>Onde encontrar</h2>
<p>Em <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong>.</p>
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
Resumen: Aprenda para que serve o Serviço de recorrência: escolher quando cobrar e o que acontece quando uma cobrança recorrente falha.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-e-o-servico-de-recorrencia, como-configurar-o-servico-de-recorrencia, como-ativar-o-modo-manual
--- CUERPO (HTML) ---
<p>O Serviço de recorrência permite:</p>
<ul>
<li><strong>Escolher quando cobrar:</strong> com o modo <strong>Standard</strong>, nos dias de cobrança da sua organização (<strong>Charities</strong>) ou só quando sua organização cria a cobrança (<strong>Manual</strong>).</li>
<li><strong>Decidir o que acontece se uma cobrança falha:</strong> quantas vezes se tenta de novo dentro do mês e em quais dias.</li>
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
Resumen: Aprenda a configurar os dias de cobrança e as novas tentativas das suas doações recorrentes na AFRUS.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-e-o-servico-de-recorrencia, para-que-serve-o-servico-de-recorrencia, como-ativar-o-modo-manual
--- CUERPO (HTML) ---
<h2>Antes de começar</h2>
<p>Você precisa de acesso a Configuración (Configurações). As mudanças não são imediatas: são aplicadas aos próximos ciclos de cobrança.</p>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra a tela.</strong> Vá em <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong>.</li>
<li><strong>Escolha quando cobrar.</strong> Em <strong>Modo mejorado</strong> (Modo aprimorado), escolha <strong>Standard</strong>, <strong>Charities</strong> (recomendado) ou <strong>Manual</strong>.</li>
<li><strong>Se escolheu Charities, marque os dias de cobrança</strong> em <strong>Días de cobro (Charities)</strong>, entre o dia 1 e o 28. A cada mês, a cobrança passa para o dia de cobrança anterior mais próximo, até chegar ao mais cedo.</li>
<li><strong>Decida o que acontece se uma cobrança falha.</strong> Em <strong>Modo de reintento</strong> (Modo de nova tentativa), escolha <strong>Charities retries</strong> (recomendado) ou <strong>Standard retries</strong>.</li>
<li><strong>Defina as novas tentativas:</strong> <strong>Días de reintento</strong> (<strong>Días consecutivos</strong> ou <strong>Fechas específicas</strong>), <strong>Reintentos por ciclo</strong> e, só com Charities, <strong>Reintentos entre días de cobro</strong>.</li>
<li><strong>Salve as mudanças</strong> com "Guardar" (Salvar).</li>
</ol>
<h2>Perguntas frequentes</h2>
<p><strong>Dá para desfazer?</strong> Sim. Mude as opções quando quiser, ou clique em "Restaurar valores por defecto" (Restaurar valores padrão).</p>
<p><strong>Quantas tentativas há no total?</strong> <strong>Reintentos por ciclo</strong> não conta a cobrança original: 4 novas tentativas são até 5 tentativas no ciclo.</p>
<p><strong>Quando uma assinatura que não pode ser cobrada é cancelada?</strong> Com <strong>Charities retries</strong>, depois de 12 meses consecutivos sem uma cobrança aprovada.</p>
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
<li><strong>Abra a tela.</strong> Vá em <strong>Configuración &gt; Pagos &gt; Servicio de recurrencia</strong>.</li>
<li><strong>Escolha Manual</strong> em <strong>Modo mejorado</strong>. As configurações de novas tentativas deixam de valer.</li>
<li><strong>Salve.</strong> O novo modo é aplicado às assinaturas em segundo plano.</li>
</ol>
<h2>Atenção</h2>
<ul>
<li>Ao passar para o manual, as cobranças futuras já agendadas são canceladas. Cobranças com data de hoje ou anterior e boletos ficam como estão.</li>
<li>Uma cobrança recusada não tem nova tentativa e a assinatura não é pausada nem cancelada.</li>
<li>Assinaturas com Pix Automático (só no Brasil) não podem ficar no modo manual.</li>
</ul>
<h2>Perguntas frequentes</h2>
<p><strong>Dá para desfazer?</strong> Sim. Volte para Standard ou Charities quando quiser. Os meses pulados no modo manual nunca são cobrados depois.</p>
=== FIN ===
```
