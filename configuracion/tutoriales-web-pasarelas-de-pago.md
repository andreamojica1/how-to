# Pasarelas de pago — tutoriales web (afrus.ai/howto)

Un bloque por tutorial, listo para pegar. Orden: español, inglés, portugués.

## Español

```text
=== TUTORIAL ===
Idioma: es
Título: Qué son las pasarelas de pago
Slug: que-son-las-pasarelas-de-pago
Categoría: Configuración
Resumen: Aprende qué es una pasarela de pago en AFRUS, dónde se configuran las de tu organización y cómo leer su estado.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: para-que-sirven-las-pasarelas-de-pago, como-activar-o-desactivar-cover-your-cost
--- CUERPO (HTML) ---
<p><strong>Una pasarela de pago es el servicio que cobra las donaciones de tu organización.</strong> Es la que procesa la tarjeta, el Pix, el boleto u otro medio de pago que use el donante.</p>
<p>Las pasarelas se configuran una vez para toda tu organización, en <strong>Configuración &gt; Pagos &gt; Pasarelas de pago</strong>. Para abrir <strong>Configuración</strong>, haz clic en el ícono de tu usuario (arriba a la derecha) y elige <strong>Ajustes de organización</strong>.</p>
<h2>Cómo leer la pantalla</h2>
<ul>
<li>Cada pasarela aparece con su estado: <strong>Configurada</strong> (ya está conectada para tu organización) o <strong>No configurada</strong>.</li>
<li>El botón "Configurar" abre la ventana de la pasarela, donde está la sección <strong>Cover Your Cost</strong>.</li>
<li>Por seguridad, las claves guardadas no se pueden ver: aparecen vacías con <em>********</em>. Si las dejas vacías al guardar, se conservan.</li>
<li>La lista solo aparece si tu usuario tiene permiso para administrar las pasarelas de pago.</li>
</ul>
<h2>Pasarelas nuevas</h2>
<p><strong>CardNet</strong> (República Dominicana) ya está disponible, y <strong>AvalPay</strong> puede funcionar con una credencial o con tres credenciales separadas (para guardar la tarjeta, el primer cobro y los cobros recurrentes). Para conectar una pasarela o cambiar sus credenciales, escribe a support@afrus.ai.</p>
<p>Después, en cada formulario de donación (widget) eliges cuáles de tus pasarelas ofrecer, en el bloque <strong>Medio de pago</strong> del editor.</p>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Por qué no aparece mi pasarela en el formulario?</strong> En cada país del formulario solo aparecen las pasarelas conectadas que aceptan la moneda de ese país.</p>
<p><strong>¿Puedo cobrar desde el perfil de una persona con una tarjeta guardada en CardNet o AvalPay?</strong> No. Esas tarjetas no se pueden cobrar con <strong>Nueva transacción</strong> o <strong>Nueva suscripción</strong>.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Para qué sirven las pasarelas de pago
Slug: para-que-sirven-las-pasarelas-de-pago
Categoría: Configuración
Resumen: Aprende para qué sirven las pasarelas de pago: cobrar tus donaciones, elegir medios de pago por país y ofrecer Cover Your Cost.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-pasarelas-de-pago, como-activar-o-desactivar-cover-your-cost
--- CUERPO (HTML) ---
<ul>
<li><strong>Cobrar las donaciones de tus formularios.</strong> Un formulario solo puede ofrecer las pasarelas que tu organización tiene conectadas.</li>
<li><strong>Decidir qué medios de pago ve el donante.</strong> Depende de las pasarelas que activaste y de lo que elijas en cada formulario.</li>
<li><strong>Ofrecer pagos según el país y la moneda.</strong> En cada país del formulario solo aparecen las pasarelas que aceptan su moneda.</li>
<li><strong>Permitir que el donante cubra la comisión.</strong> Cover Your Cost se configura en cada pasarela.</li>
</ul>
<h2>Para tener en cuenta</h2>
<ul>
<li>Pix, boleto y efectivo son medios de pago de Brasil y solo se ofrecen para donaciones únicas. La excepción es Pix con InfoPago, que también admite donaciones mensuales.</li>
<li>Algunos medios de pago quedan pendientes hasta que la pasarela o el banco confirman el pago.</li>
</ul>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo activar o desactivar Cover Your Cost
Slug: como-activar-o-desactivar-cover-your-cost
Categoría: Configuración
Resumen: Aprende a activar Cover Your Cost en tus pasarelas para que el donante pueda cubrir la comisión y tu organización reciba el monto completo.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-son-las-pasarelas-de-pago, para-que-sirven-las-pasarelas-de-pago
--- CUERPO (HTML) ---
<p>Con Cover Your Cost, el donante puede pagar un poco más para cubrir la comisión de la pasarela. Así tu organización recibe el monto completo de la donación.</p>
<h2>Antes de empezar</h2>
<ul><li><strong>AFRUS tiene que activar Cover Your Cost para tu organización.</strong> Si no ves la sección <strong>Cover Your Cost</strong> al abrir una pasarela, escríbenos para activarla.</li></ul>
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre la pasarela.</strong> Ve a <strong>Configuración &gt; Pagos &gt; Pasarelas de pago</strong> y pulsa "Configurar" en la pasarela donde quieres ofrecerlo. Las claves guardadas aparecen vacías por seguridad: déjalas así para conservarlas.</li>
<li><strong>Enciende la opción.</strong> En la sección <strong>Cover Your Cost</strong>, activa <strong>Activar Cover Your Cost</strong>.</li>
<li><strong>Escribe la comisión de la pasarela.</strong> En <strong>Comisión de pasarela (%)</strong> pon el porcentaje que te cobra esa pasarela (mínimo 0.01). Es aproximado: al donante se le cobra un total redondeado ligeramente mayor. La <strong>Comisión AFRUS (%)</strong> aparece solo para que la veas.</li>
<li><strong>Elige cómo la ve el donante.</strong> <strong>Preseleccionar la opción para el donante</strong> viene encendido: el donante la ve ya activada y puede rechazarla. Apagado, la activa si quiere.</li>
<li><strong>Guarda.</strong> Pulsa "Guardar" y repite en cada pasarela donde quieras ofrecerlo.</li>
</ol>
<p>Al terminar, el donante que paga con esa pasarela ve en el último paso del formulario la tarjeta <em>"Cubrir el 100% los costos de donación"</em>, con su donación base, el costo aproximado y el total.</p>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Cómo lo desactivo?</strong> Abre la pasarela, apaga <strong>Activar Cover Your Cost</strong> y guarda. El porcentaje se conserva para cuando lo vuelvas a encender.</p>
<p><strong>¿Se activa en el formulario?</strong> No. Se configura en cada pasarela, no en cada formulario.</p>
<p><strong>¿Hay algún límite?</strong> La comisión de la pasarela más la de AFRUS tienen que sumar menos de 80 %.</p>
=== FIN ===
```

## English

```text
=== TUTORIAL ===
Idioma: en
Título: What payment gateways are
Slug: what-are-payment-gateways
Categoría: Configuración
Resumen: Learn what a payment gateway is in AFRUS, where your organization's gateways are set up and how to read their status.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-payment-gateways-for, how-to-turn-cover-your-cost-on-or-off
--- CUERPO (HTML) ---
<p><strong>A payment gateway is the service that charges your organization's donations.</strong> It processes the card, Pix, boleto or other payment method the donor uses.</p>
<p>Gateways are set up once for your whole organization, in <strong>Configuración &gt; Pagos &gt; Pasarelas de pago</strong> (Payments &gt; Gateway Payments). To open <strong>Configuración</strong> (Settings), click your user icon (top right) and choose <strong>Ajustes de organización</strong> (Organization settings).</p>
<h2>How to read the screen</h2>
<ul>
<li>Each gateway shows its status: <strong>Configurada</strong> (Configured: already connected for your organization) or <strong>No configurada</strong> (Not configured).</li>
<li>The "Configurar" (Set up) button opens the gateway's window, where the <strong>Cover Your Cost</strong> section is.</li>
<li>For security, saved keys can't be viewed: they show empty with <em>********</em>. If you leave them empty when saving, they're kept.</li>
<li>The list only shows if your user has permission to manage payment gateways.</li>
</ul>
<h2>New gateways</h2>
<p><strong>CardNet</strong> (Dominican Republic) is now available, and <strong>AvalPay</strong> can work with one credential or with three separate credentials (to save the card, for the first charge and for recurring charges). To connect a gateway or change its credentials, write to support@afrus.ai.</p>
<p>Then, in each donation form (widget), you choose which of your gateways to offer, in the <strong>Medio de pago</strong> (Payment method) block of the editor.</p>
<h2>Frequently asked questions</h2>
<p><strong>Why doesn't my gateway appear in the form?</strong> In each country of the form, only the connected gateways that accept that country's currency appear.</p>
<p><strong>Can I charge a card saved with CardNet or AvalPay from a person's profile?</strong> No. Those cards can't be charged with <strong>Nueva transacción</strong> (New transaction) or <strong>Nueva suscripción</strong> (New subscription).</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: What payment gateways are for
Slug: what-are-payment-gateways-for
Categoría: Configuración
Resumen: Learn what payment gateways are for: charging your donations, choosing payment methods by country and offering Cover Your Cost.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-payment-gateways, how-to-turn-cover-your-cost-on-or-off
--- CUERPO (HTML) ---
<ul>
<li><strong>Charging the donations from your forms.</strong> A form can only offer the gateways your organization has connected.</li>
<li><strong>Deciding which payment methods donors see.</strong> It depends on the gateways you turned on and what you choose in each form.</li>
<li><strong>Offering payments by country and currency.</strong> In each country of a form, only the gateways that accept its currency appear.</li>
<li><strong>Letting the donor cover the fee.</strong> Cover Your Cost is set up in each gateway.</li>
</ul>
<h2>Good to know</h2>
<ul>
<li>Pix, boleto and cash are payment methods for Brazil and are only offered for one-time donations. The exception is Pix with InfoPago, which also allows monthly donations.</li>
<li>Some payment methods stay pending until the gateway or the bank confirms the payment.</li>
</ul>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to turn Cover Your Cost on or off
Slug: how-to-turn-cover-your-cost-on-or-off
Categoría: Configuración
Resumen: Learn how to turn on Cover Your Cost in your gateways so donors can cover the fee and your organization receives the full amount.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-are-payment-gateways, what-are-payment-gateways-for
--- CUERPO (HTML) ---
<p>With Cover Your Cost, the donor can pay a little more to cover the gateway fee. That way your organization receives the full donation amount.</p>
<h2>Before you start</h2>
<ul><li><strong>AFRUS has to turn on Cover Your Cost for your organization.</strong> If you don't see the <strong>Cover Your Cost</strong> section when you open a gateway, write to us to turn it on.</li></ul>
<h2>Step by step</h2>
<ol>
<li><strong>Open the gateway.</strong> Go to <strong>Configuración &gt; Pagos &gt; Pasarelas de pago</strong> (Payments &gt; Gateway Payments) and click "Configurar" (Set up) on the gateway where you want to offer it. Saved keys show empty for security: leave them that way to keep them.</li>
<li><strong>Turn the option on.</strong> In the <strong>Cover Your Cost</strong> section, turn on <strong>Activar Cover Your Cost</strong> (Enable Cover Your Cost).</li>
<li><strong>Enter the gateway fee.</strong> In <strong>Comisión de pasarela (%)</strong> (Gateway fee (%)), enter the percentage that gateway charges you (minimum 0.01). It's approximate: the donor is charged a slightly higher, rounded total. The <strong>Comisión AFRUS (%)</strong> (Afrus fee (%)) is shown for reference only.</li>
<li><strong>Choose how the donor sees it.</strong> <strong>Preseleccionar la opción para el donante</strong> (Pre-select the option for the donor) comes turned on: the donor sees it already enabled and can decline it. Off, they turn it on if they want.</li>
<li><strong>Save.</strong> Click "Guardar" (Save) and repeat in every gateway where you want to offer it.</li>
</ol>
<p>When you're done, a donor paying with that gateway sees, in the last step of the form, the <em>"Cubrir el 100% los costos de donación"</em> (Cover 100% of the donation costs) card, with their base donation, the approximate cost and the total.</p>
<h2>Frequently asked questions</h2>
<p><strong>How do I turn it off?</strong> Open the gateway, turn off <strong>Activar Cover Your Cost</strong> and save. The percentage is kept for when you turn it back on.</p>
<p><strong>Is it turned on in the form?</strong> No. It's set up in each gateway, not in each form.</p>
<p><strong>Is there a limit?</strong> The gateway fee plus the AFRUS fee must add up to less than 80%.</p>
=== FIN ===
```

## Português

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: O que são os gateways de pagamento
Slug: o-que-sao-os-gateways-de-pagamento
Categoría: Configuración
Resumen: Aprenda o que é um gateway de pagamento na AFRUS, onde são configurados os gateways da sua organização e como ler o status deles.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: para-que-servem-os-gateways-de-pagamento, como-ativar-ou-desativar-o-cover-your-cost
--- CUERPO (HTML) ---
<p><strong>Um gateway de pagamento é o serviço que cobra as doações da sua organização.</strong> É ele que processa o cartão, o Pix, o boleto ou outro meio de pagamento que o doador usa.</p>
<p>Os gateways são configurados uma vez para toda a organização, em <strong>Configuración &gt; Pagos &gt; Pasarelas de pago</strong> (Pagamentos &gt; Gateways de pagamento). Para abrir <strong>Configuración</strong> (Configurações), clique no ícone do seu usuário (canto superior direito) e escolha <strong>Ajustes de organización</strong> (Configurações da organização).</p>
<h2>Como ler a tela</h2>
<ul>
<li>Cada gateway aparece com o status: <strong>Configurada</strong> (Configurado: já conectado para sua organização) ou <strong>No configurada</strong> (Não configurado).</li>
<li>O botão "Configurar" abre a janela do gateway, onde fica a seção <strong>Cover Your Cost</strong>.</li>
<li>Por segurança, as chaves salvas não podem ser vistas: aparecem vazias com <em>********</em>. Se você as deixar vazias ao salvar, elas são mantidas.</li>
<li>A lista só aparece se o seu usuário tem permissão para administrar os gateways de pagamento.</li>
</ul>
<h2>Gateways novos</h2>
<p><strong>CardNet</strong> (República Dominicana) já está disponível, e o <strong>AvalPay</strong> pode funcionar com uma credencial ou com três credenciais separadas (para guardar o cartão, a primeira cobrança e as cobranças recorrentes). Para conectar um gateway ou alterar as credenciais, escreva para support@afrus.ai.</p>
<p>Depois, em cada formulário de doação (widget), você escolhe quais gateways oferecer, no bloco <strong>Medio de pago</strong> (Meio de pagamento) do editor.</p>
<h2>Perguntas frequentes</h2>
<p><strong>Por que meu gateway não aparece no formulário?</strong> Em cada país do formulário, só aparecem os gateways conectados que aceitam a moeda daquele país.</p>
<p><strong>Posso cobrar a partir do perfil de uma pessoa com um cartão salvo no CardNet ou no AvalPay?</strong> Não. Esses cartões não podem ser cobrados com <strong>Nueva transacción</strong> (Nova transação) ou <strong>Nueva suscripción</strong> (Nova assinatura).</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Para que servem os gateways de pagamento
Slug: para-que-servem-os-gateways-de-pagamento
Categoría: Configuración
Resumen: Aprenda para que servem os gateways de pagamento: cobrar suas doações, escolher meios de pagamento por país e oferecer Cover Your Cost.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-os-gateways-de-pagamento, como-ativar-ou-desativar-o-cover-your-cost
--- CUERPO (HTML) ---
<ul>
<li><strong>Cobrar as doações dos seus formulários.</strong> Um formulário só pode oferecer os gateways que sua organização tem conectados.</li>
<li><strong>Decidir quais meios de pagamento o doador vê.</strong> Depende dos gateways que você ativou e do que escolhe em cada formulário.</li>
<li><strong>Oferecer pagamentos por país e moeda.</strong> Em cada país do formulário só aparecem os gateways que aceitam a moeda dele.</li>
<li><strong>Permitir que o doador cubra a taxa.</strong> O Cover Your Cost é configurado em cada gateway.</li>
</ul>
<h2>Para lembrar</h2>
<ul>
<li>Pix, boleto e dinheiro são meios de pagamento do Brasil e só são oferecidos para doações únicas. A exceção é Pix com InfoPago, que também aceita doações mensais.</li>
<li>Alguns meios de pagamento ficam pendentes até o gateway ou o banco confirmar o pagamento.</li>
</ul>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como ativar ou desativar o Cover Your Cost
Slug: como-ativar-ou-desativar-o-cover-your-cost
Categoría: Configuración
Resumen: Aprenda a ativar o Cover Your Cost nos seus gateways para que o doador cubra a taxa e sua organização receba o valor completo.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-sao-os-gateways-de-pagamento, para-que-servem-os-gateways-de-pagamento
--- CUERPO (HTML) ---
<p>Com o Cover Your Cost, o doador pode pagar um pouco mais para cobrir a taxa do gateway. Assim sua organização recebe o valor completo da doação.</p>
<h2>Antes de começar</h2>
<ul><li><strong>A AFRUS precisa ativar o Cover Your Cost para sua organização.</strong> Se você não vê a seção <strong>Cover Your Cost</strong> ao abrir um gateway, escreva para nós para ativá-la.</li></ul>
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra o gateway.</strong> Acesse <strong>Configuración &gt; Pagos &gt; Pasarelas de pago</strong> (Pagamentos &gt; Gateways de pagamento) e clique em "Configurar" no gateway onde quer oferecê-lo. As chaves salvas aparecem vazias por segurança: deixe assim para mantê-las.</li>
<li><strong>Ative a opção.</strong> Na seção <strong>Cover Your Cost</strong>, ative <strong>Activar Cover Your Cost</strong> (Ativar Cover Your Cost).</li>
<li><strong>Informe a taxa do gateway.</strong> Em <strong>Comisión de pasarela (%)</strong> (Taxa do gateway (%)), coloque a porcentagem que esse gateway cobra (mínimo 0.01). Ela é aproximada: o doador paga um total arredondado ligeiramente maior. A <strong>Comisión AFRUS (%)</strong> (Taxa Afrus (%)) aparece só para consulta.</li>
<li><strong>Escolha como o doador vê.</strong> <strong>Preseleccionar la opción para el donante</strong> (Pré-selecionar a opção para o doador) vem ativado: o doador vê a opção já ligada e pode recusar. Desativado, ele a ativa se quiser.</li>
<li><strong>Salve.</strong> Clique em "Guardar" (Salvar) e repita em cada gateway onde quiser oferecê-lo.</li>
</ol>
<p>Ao terminar, o doador que paga com esse gateway vê no último passo do formulário o cartão <em>"Cubrir el 100% los costos de donación"</em> (Cobrir 100% dos custos da doação), com a doação base, o custo aproximado e o total.</p>
<h2>Perguntas frequentes</h2>
<p><strong>Como desativo?</strong> Abra o gateway, desligue <strong>Activar Cover Your Cost</strong> e salve. A porcentagem é mantida para quando você ligar de novo.</p>
<p><strong>É ativado no formulário?</strong> Não. É configurado em cada gateway, não em cada formulário.</p>
<p><strong>Existe algum limite?</strong> A taxa do gateway mais a da AFRUS precisam somar menos de 80%.</p>
=== FIN ===
```

