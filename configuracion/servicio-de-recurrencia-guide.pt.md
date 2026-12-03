# Guia do Serviço de recorrência

Com este guia você vai saber o que é o Serviço de recorrência, para que ele serve, como configurar quando suas doações recorrentes são cobradas e o que acontece quando uma cobrança falha, e como ativar o modo manual.

*Módulo: Configuración (Configurações) · Menu: **Configuración > Pagos > Servicio de recurrencia** · Público: administradores da organização*

> **Sobre os nomes de tela neste guia:** botões, campos e menus estão escritos exatamente como aparecem na versão em espanhol do console, com a explicação em português quando ajuda.

---

## O que é o Serviço de recorrência

**É a tela onde você configura como a AFRUS faz as cobranças automáticas das suas doações mensais e recorrentes.** Na tela, ela aparece com o título **Configuración del Motor de Recurrencia** (Configuração do motor de recorrência).

A tela tem duas partes:
- **Cuándo se cobra** (Quando cobrar): em quais dias do mês as cobranças são feitas.
- **Qué pasa si un cobro falla** (O que acontece se uma cobrança falha): quantas vezes e em quais dias se tenta de novo.

Se você mudou algo em relação à configuração original, verá a etiqueta **Personalizada** no canto superior direito.

> **Importante:** esta configuração vale para as doações recorrentes que a AFRUS cobra. Se o seu gateway cobra as assinaturas por conta própria (por exemplo Stripe, PayU ou Pagar.me), é o gateway que decide quando cobrar.

**Frequências:** a periodicidade não é mais configurada aqui. Cada assinatura é cobrada com a frequência que o doador escolheu no formulário (mensal, trimestral, semestral ou anual). As frequências que você oferece são escolhidas em cada widget.

## Para que serve

- **Escolher quando cobrar:** com o modo **Standard**, nos dias de cobrança da sua organização (**Charities**) ou só quando sua organização cria a cobrança (**Manual**).
- **Decidir o que acontece se uma cobrança falha:** quantas vezes se tenta de novo dentro do mês e em quais dias.
- **Voltar à configuração original** com um único botão, se algo não convencer.

## Antes de começar

- **Você precisa de acesso a Configuración** (Configurações) da sua organização. Para abri-la, clique no ícone do seu usuário (canto superior direito) e escolha **Ajustes de organización** (Configurações da organização).
   ![Menu do usuário aberto com a opção Ajustes de organización](img/como-abrir-ajustes-de-organizacion-01.webp)
- **As mudanças não são imediatas:** a tela avisa *"Los cambios se aplicarán a los próximos ciclos de cobro."* (As mudanças serão aplicadas aos próximos ciclos de cobrança.)

---

# Passo a passo

## Como configurar o Serviço de recorrência

1. **Abra a tela.** Vá em **Configuración > Pagos > Servicio de recurrencia**. Você verá o título **Configuración del Motor de Recurrencia** com as seções **Cuándo se cobra** e **Qué pasa si un cobro falla**.
   ![Tela Configuración del Motor de Recurrencia com Modo mejorado, Días de cobro (Charities) e Modo de reintento](img/como-configurar-el-servicio-de-recurrencia-01.webp)

2. **Escolha quando cobrar.** Em **Modo mejorado** (Modo aprimorado), escolha **Standard**, **Charities** ou **Manual**. Ao lado, você verá uma explicação de cada opção.
   - **Charities** (recomendado): as cobranças passam para os dias de cobrança da sua organização.
   - **Manual:** a AFRUS não cria nem tenta de novo cobranças (veja "Como ativar o modo manual").
   ![Lista Modo mejorado aberta com Standard, Charities e Manual](img/como-configurar-el-servicio-de-recurrencia-02.webp)

3. **Se escolheu Charities, marque os dias de cobrança.** Em **Días de cobro (Charities)** (Dias de cobrança), selecione os dias do mês em que as cobranças serão feitas (entre 1 e 28). A cada mês, a cobrança passa para o dia de cobrança mais próximo antes do dia da cobrança anterior, até chegar ao mais cedo, onde fica. Por exemplo, com os dias 1, 10 e 15, um doador que entrou no dia 20 é cobrado no dia 15, depois no 10 e depois no dia 1 de cada mês.

4. **Decida o que acontece se uma cobrança falha.** Em **Modo de reintento** (Modo de nova tentativa), escolha **Charities retries** (recomendado) ou **Standard retries**. Com **Charities retries**, uma cobrança com falha é tentada de novo só dentro do mesmo mês; se o mês termina sem uma cobrança aprovada, esse mês não é cobrado depois.
   ![Lista Modo de reintento aberta com Charities retries e Standard retries](img/como-configurar-el-servicio-de-recurrencia-03.webp)

5. **Defina as novas tentativas.**
   - **Días de reintento** (Dias de nova tentativa): escolha **Días consecutivos** (Dias consecutivos: tenta de novo nos dias seguintes à cobrança com falha, uma por dia) ou **Fechas específicas** (Datas específicas).
   - **Reintentos por ciclo** (Novas tentativas por ciclo): quantas vezes se tenta de novo, sem contar a cobrança original. Por exemplo, 4 novas tentativas são até 5 tentativas no ciclo.
   - **Reintentos entre días de cobro** (Novas tentativas entre dias de cobrança; só Charities): quantas novas tentativas seguidas são feitas depois de cada dia de cobrança antes que a próxima passe para o próximo dia de cobrança.
   ![Lista Días de reintento aberta com Días consecutivos e Fechas específicas](img/como-configurar-el-servicio-de-recurrencia-04.webp)

6. **Salve as mudanças.** Clique em "Guardar" (Salvar). Elas serão aplicadas aos próximos ciclos de cobrança.

> **Dá para desfazer?** Sim. Você pode mudar as opções quando quiser, ou clicar em "Restaurar valores por defecto" (Restaurar valores padrão) para voltar à configuração original.

> **Atenção:** com **Charities retries**, depois de 12 meses consecutivos sem uma cobrança aprovada, a assinatura é cancelada automaticamente.

## Como ativar o modo manual

Use se sua organização quer decidir ela mesma quando cada mês é cobrado, em vez de a AFRUS cobrar pelo calendário.

1. **Abra a tela.** Vá em **Configuración > Pagos > Servicio de recurrencia**.
   ![Lista Modo mejorado aberta com Standard, Charities e Manual](img/como-activar-el-modo-manual-01.webp)

2. **Escolha Manual.** Em **Modo mejorado**, escolha **Manual**. A tela explica: *"El motor no crea ni reintenta cobros. Alguien de tu organización crea el cobro de cada mes. Si nadie lo hace, el mes no se cobra."* (O motor não cria nem tenta de novo cobranças. Alguém da sua organização cria a cobrança de cada mês. Se ninguém fizer, o mês não é cobrado.) A seção de novas tentativas indica que não se aplica neste modo.
   ![Modo mejorado em Manual com a explicação e os botões Guardar e Restaurar valores por defecto](img/como-activar-el-modo-manual-02.webp)

3. **Salve.** Clique em "Guardar". Uma mensagem avisa que o novo modo está sendo aplicado às assinaturas em segundo plano.

> **Dá para desfazer?** Sim, você pode voltar para **Standard** ou **Charities** quando quiser. A próxima cobrança será no próximo dia de cobrança, e **os meses pulados no modo manual nunca são cobrados depois**.

> **Atenção:**
> - Ao passar para o manual, as cobranças futuras já agendadas das assinaturas são canceladas. Cobranças com data de hoje ou anterior e boletos ficam como estão.
> - No modo manual, uma cobrança recusada só falha essa cobrança: não há nova tentativa e a assinatura não é pausada nem cancelada.
> - Assinaturas com **Pix Automático** (só no Brasil) são cobradas pelo gateway em uma data fixa e não podem ficar no modo manual.
> - Ative este modo só se sua organização já definiu como vai criar a cobrança de cada mês. Se tiver dúvidas, fale com a equipe da AFRUS antes de mudar.

---

## Perguntas frequentes

**A que horas as cobranças são feitas?**
Começam às 5h, mas são processadas em filas e o horário pode variar um pouco.

**Onde escolho se uma doação é mensal, trimestral, semestral ou anual?**
Não mais nesta tela. Cada assinatura é cobrada com a frequência escolhida no formulário. As frequências que você oferece são configuradas em cada widget.

**Quantas vezes uma cobrança com falha é tentada de novo?**
Depende de **Reintentos por ciclo**. O número não conta a cobrança original: 4 novas tentativas são até 5 tentativas no ciclo.

**As mudanças afetam as assinaturas que já existem?**
Sim, a partir dos próximos ciclos de cobrança.

**O que acontece com os meses que não foram cobrados no modo manual?**
Não são cobrados depois, nem se você voltar para Standard ou Charities.

---

> **[Voltar ao índice da seção](./README.md)** · **[Voltar ao índice geral](../README.md)**

*Última atualização: 2026-12-02*
