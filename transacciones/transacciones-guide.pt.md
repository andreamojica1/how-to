# Guia de Transações

Depois de ler este guia, você vai saber o que é o módulo Transações, para que serve e como agradecer com IA, reembolsar, confirmar pagamentos pendentes, marcar fraude, baixar, filtrar, ver por que um pagamento falhou e reenviar uma transação ao Salesforce.

*Módulo: Transacciones (Transações) · Menu: **Transacciones** · Público: equipes de captação, relacionamento com doadores e financeiro*

> **Sobre os nomes de tela neste guia:** botões, campos e menus estão escritos exatamente como aparecem na versão em espanhol do console, com a explicação em português quando ajuda.

---

## O que é Transações

**Transações é a lista de todos os pagamentos da sua organização.** Aqui você vê as doações únicas e cada cobrança das doações recorrentes, com status, valor, gateway de pagamento, método de pagamento, campanha e widget de origem.

As assinaturas em si (o compromisso de doar todo mês) não ficam aqui: elas aparecem em **Suscripciones** (Assinaturas). O que aparece em Transações é cada pagamento que a assinatura gera.

## Para que serve

- **Encontrar qualquer pagamento.** Busque por nome, documento, e-mail, telefone ou ID e abra o detalhe, incluindo a resposta do gateway quando um pagamento falha.
- **Reembolsar doações.** Devolva doações aprovadas nos gateways que permitem.
- **Limpar fraudes.** Marque pagamentos fraudulentos para tirá-los da lista e da sua base.
- **Exportar para Excel.** Baixe um grupo de transações: as que você escolher ou todas as que correspondem aos seus filtros.
- **Agradecer com IA.** Envie ao doador um e-mail de agradecimento escrito com IA.
- **Manter o Salesforce em dia.** Veja na coluna **Salesforce** quais transações chegaram ao Salesforce e quais falharam, e reenvie as que não chegaram, se sua organização tem essa integração.

## Antes de começar

- **Por padrão, a lista mostra o mês atual** (**MTD**). Mude o período na barra de datas se procura pagamentos mais antigos.
- **A lista é atualizada ao abrir a tela ou mudar um filtro.** Ela não se atualiza sozinha enquanto está aberta.
- **A tabela tem duas barras de rolagem horizontal**, uma em cima e outra embaixo, que se movem juntas. Use a de cima para chegar às colunas da direita sem descer até o fim da página.

---

# Passo a passo

## Como criar um agradecimento com IA em Transações

**Você precisa:**
- que a transação esteja com status **Exitoso** (Aprovada);
- ter o **Business profile** ativo (sem ele, a opção não aparece);
- pelo menos um usuário com assinatura de e-mail configurada em **AI > Firmas de usuarios** (Assinaturas de usuários). Só esses usuários aparecem como remetentes.

1. **Abra o agradecimento.** Em **Transacciones**, abra o menu de três pontos no início da linha e escolha **Agradecimiento personalizado IA** (Agradecimento personalizado com IA). Você também pode usar o botão com ícone de brilho ao lado do status **Exitoso**.
   ![Menu de três pontos de uma transação com a opção Agradecimiento personalizado IA](img/como-crear-un-agradecimiento-con-ia-desde-transacciones-01.webp)
2. **Escolha o remetente.** Na etapa **Seleccionar el remitente con el que enviarás el agradecimiento** (Selecionar o remetente), escolha um usuário e clique em "Continuar". O e-mail sai do endereço da assinatura dele.
3. **Aguarde o rascunho.** Você verá *AI preparando tu mensaje* (A IA está preparando sua mensagem) enquanto a IA escreve o e-mail.
4. **Revise e edite.** Ajuste **Asunto** (Assunto, até 128 caracteres) e **Cuerpo del correo** (Corpo do e-mail, até 1600). "Regenerar" pede outra versão de cada campo; "Volver" (Voltar) retorna à etapa anterior.
5. **Envie.** Clique em "Enviar mensaje" (Enviar mensagem). O botão fica ativo quando assunto e corpo têm texto.

Ao terminar, você verá *Mensaje enviado* / *"El agradecimiento se ha enviado correctamente"* (O agradecimento foi enviado com sucesso). O e-mail vai para o endereço da pessoa dessa transação. Se algo falhar, você verá *"Error al enviar el agradecimiento"*.

> **Importante:** não use os botões **Merge tags** neste e-mail. Por enquanto, as variáveis são enviadas como texto literal, sem serem substituídas pelos dados do doador. Escreva o nome e os dados diretamente no texto.

> **Dá para desfazer?** Não. Depois de enviado, o e-mail já está na caixa do doador: revise bem antes de clicar em "Enviar mensaje".

## Como reembolsar uma doação

**Você precisa:**
- que a transação esteja com status **Exitoso**;
- que o gateway dela permita reembolsos pela AFRUS (senão, a opção **Reembolsar** não aparece);
- que seu usuário tenha permissão para operações bancárias com transações. Sem ela, o reembolso falha: peça a um administrador da sua organização.

1. **Abra o menu da linha.** Em **Transacciones**, encontre a doação, abra o menu de três pontos no início da linha e escolha **Reembolsar**. A mesma opção fica no detalhe da transação (botão "Reembolsar"), no menu da aba **Transacciones** do perfil da pessoa e no **Historico** de uma assinatura.
   ![Menu de três pontos de uma transação bem-sucedida com a opção Reembolsar](img/como-reembolsar-una-donacion-01.webp)
2. **Confirme.** Na janela **Reembolsar Cargo** (Reembolsar cobrança) — *"Estas seguro que deseas reembolsar este cargo?"* (Tem certeza de que deseja reembolsar esta cobrança?) —, clique em "Confirmar". Para cancelar, clique em "Cerrar" (Fechar). No detalhe de uma doação única, a janela se chama **Reembolsar transacción** (Reembolsar transação).

Ao terminar, você verá *"Reembolsado con éxito."* (Reembolsado com sucesso) e a transação passará para **Reembolsado**. Se a doação tinha um certificado de doação válido, ele é anulado.

**Reembolsos de Pix.** Um Pix cobrado pela **Pagar.me v5** também pode ser reembolsado pela AFRUS. Nesse caso o gateway precisa de um tempo para devolver o dinheiro, e você verá *"Reembolso solicitado. La pasarela lo está procesando; la transacción se marcará como reembolsada cuando lo confirme."* (Reembolso solicitado. O gateway está processando; a transação será marcada como reembolsada quando ele confirmar.) A transação passa para **Reembolsado** quando o gateway confirma.

> **Importante:** reembolse os Pix pelo **detalhe da transação** (clique no **ID**). Se fizer pelo menu da lista, por enquanto o aviso diz *"Reembolsado con éxito."* mesmo que o gateway ainda esteja processando a devolução. O reembolso é processado do mesmo jeito; só muda a mensagem.
<!-- captura pendiente: como-reembolsar-una-donacion-02 — aviso "Reembolso solicitado…" en el detalle de una transacción Pix de Pagar.me v5 -->

**Se o reembolso não for feito**, o aviso diz o motivo:

| Mensagem | O que fazer |
|---|---|
| *"Este método de pago no se puede reembolsar desde Afrus con esta pasarela."* (Este método de pagamento não pode ser reembolsado pela Afrus com este gateway.) | Faça o reembolso diretamente no gateway. |
| *"Esta pasarela todavía no permite reembolsos desde Afrus."* (Este gateway ainda não permite reembolsos pela Afrus.) | Faça o reembolso diretamente no gateway. |
| *"Esta transacción ya fue reembolsada."* (já reembolsada) / *"No queda importe por reembolsar…"* (Não há valor a reembolsar: já existe um reembolso em andamento ou concluído.) | Não precisa fazer nada: o reembolso já existe ou está em andamento. |
| *"Ya hay un reembolso en curso para esta transacción…"* (Já existe um reembolso em andamento. Tente novamente em alguns minutos.) | Espere alguns minutos e confira o status antes de tentar de novo. |
| *"No pudimos confirmar el reembolso…"* (Não foi possível confirmar o reembolso. Verifique o status em alguns minutos.) | Espere alguns minutos e veja se a transação já está em **Reembolsado**. |
| *"La pasarela rechazó el reembolso…"* (O gateway recusou o reembolso. Verifique o motivo no gateway, por exemplo saldo insuficiente, e tente novamente.) | Revise sua conta no gateway, resolva o motivo e tente de novo. |
| *"No tienes permiso para reembolsar transacciones."* (Você não tem permissão para reembolsar transações.) | Peça a um administrador da sua organização que faça o reembolso. |
| *"AvalPay solo permite reembolsos dentro de las 24 horas posteriores al cobro."* (A AvalPay só permite reembolsos em até 24 horas após a cobrança.) | O prazo da AvalPay já passou: faça a devolução diretamente com a AvalPay. |
| *"AvalPay solo permite reembolsar desde Afrus los cobros con tarjeta."* (só cartão) / *"Los pagos PSE no se pueden reembolsar desde Afrus…"* (pagamentos PSE não podem ser reembolsados pela Afrus) | Faça a devolução com o banco ou com a AvalPay. |

> **Importante:** o valor total é sempre reembolsado. Nesta tela não é possível fazer reembolsos parciais.

> **Dá para desfazer?** Não. O dinheiro é devolvido pelo gateway e não há opção para reverter o reembolso.

> **Atenção:**
> - **Quanto tempo o dinheiro leva para chegar ao doador:** depende do banco. Alguns fazem a devolução em 3 dias e outros podem levar até 30 dias úteis.
> - **Prazo para reembolsar:** pela AFRUS você pode fazer reembolsos até 24 horas depois da cobrança. Se esse prazo já passou, escreva para o seu provedor do gateway de pagamento. Se você usa o gateway de pagamento da AFRUS, escreva para soportepagos@afrus.ai e a equipe da AFRUS fará a devolução.
>
> **Pendente de confirmação:** se o prazo de 24 horas vale para todos os gateways. O console só mostra esse limite para a AvalPay.
> - **Se falhar:** espere alguns minutos e confira o status da transação antes de tentar de novo. Tentar de novo na mesma cobrança nunca reembolsa duas vezes.
> - **Assinaturas:** reembolsar um **Cargo** (cobrança) não cancela a assinatura. Se quiser parar as cobranças futuras, cancele a assinatura diretamente em **Suscripciones**.

## Como confirmar ou rejeitar uma transação pendente de confirmação

Algumas transações ficam em **Pendiente de confirmación** (Pendente de confirmar): sua equipe decide se elas são cobradas ou não.

1. **Encontre a transação.** Em **Transacciones**, procure as que estão com o status **Pendiente de confirmación**. Você pode usar o filtro **Estados** (Status).
2. **Escolha a ação.** Abra o menu de três pontos no início da linha e escolha **Confirmar transacción** (Confirmar transação) ou **Rechazar transacción** (Rejeitar transação). As mesmas opções ficam no detalhe da transação.
![Menu de três pontos de uma transação Pendente de confirmação com Confirmar transação e Rejeitar transação](img/como-confirmar-o-rechazar-una-transaccion-pendiente-01.webp)
3. **Confirme.** A janela mostra o ID da transação (*"Estás a punto de confirmar la transacción con ID…"* — Você está prestes a confirmar a transação com o ID…). Confira se é a correta e aceite.

Ao terminar, você verá *"Transacción confirmada con éxito."* (Transação confirmada com sucesso) ou *"Transacción rechazada con éxito."* (Transação rejeitada com sucesso).

**Se não for possível confirmar**, o aviso diz o motivo:

| Mensagem | O que fazer |
|---|---|
| *"Esta transacción no tiene una tarjeta guardada y no se puede cobrar. Recházala."* (Sem cartão salvo; não pode ser cobrada. Rejeite-a.) | Rejeite com **Rechazar transacción**. |
| *"Esta transacción no tiene datos de pago y no se puede cobrar. Recházala."* (Sem dados de pagamento; não pode ser cobrada. Rejeite-a.) | Rejeite com **Rechazar transacción**. |
| *"La pasarela rechazó el cobro y la transacción quedó como fallida."* (O gateway recusou a cobrança e a transação foi marcada como falha.) | Ela não está mais pendente: veja o motivo no detalhe (veja "Como saber o motivo da falha de uma transação"). |
| *"Esta transacción ya no está pendiente de confirmación."* (Não está mais pendente de confirmação.) | Alguém da sua equipe já a confirmou ou rejeitou. Atualize a página para ver o status. |
| *"No se encontró la transacción."* (A transação não foi encontrada.) | Atualize a página e procure de novo. |

Se você está no detalhe e o status mudou, a página recarrega sozinha depois de alguns segundos para mostrar o novo status.
<!-- captura pendiente: como-confirmar-o-rechazar-una-transaccion-pendiente-02 — aviso con el motivo por el que no se pudo confirmar una transacción -->

> **Dá para desfazer?** Confirmar faz a cobrança ao doador. Se você errar, pode reembolsar depois (veja "Como reembolsar uma doação").

## Como reenviar a chave Pix de uma doação pendente

> **Só para organizações no Brasil:** o Pix é um meio de pagamento do Brasil, então esta opção só se aplica a organizações que atuam no país.

Use quando um doador com um Pix pendente perdeu o QR code ou a chave e ainda quer pagar.

1. **Encontre a doação.** Em **Transacciones**, filtre por **Metodo de pago** (Método de pagamento) Pix e **Estados** pendente, e coloque o período em **ALL** para ver também as doações mais antigas.

2. **Abra a transação.** Clique no **ID**. No detalhe, você verá o painel da chave Pix.
   ![Detalhe de uma transação Pix pendente com o painel Clave Pix e os botões Copiar clave e Enviar al donante (dados do doador desfocados)](img/como-reenviar-una-clave-pix-01.webp)

3. **Confira o estado da chave.** O painel pode mostrar:
   - **A chave copia e cola com a validade** (*"Válido hasta…"* — Válido até…): você pode copiá-la com "Copiar clave" (Copiar chave) ou enviá-la com "Enviar al donante" (Enviar ao doador). A data aparece sempre no horário de São Paulo, com o fuso indicado (por exemplo, GMT-3), e não no horário do seu computador.
   - **Vencida** (Expirada): não pode mais ser paga; copiar e enviar ficam desativados. Crie um Pix novo para o doador com "Nueva transacción" (Nova transação) no perfil dele (veja "Como criar um Pix ou boleto avulso" no guia de Pessoas) ou envie a sua página de doação.
   - **Sem chave guardada:** não há nada para reenviar. Crie um Pix novo pelo perfil da pessoa (veja o guia de Pessoas) ou envie o link da sua página de doação.

4. **Envie a chave ao doador.** Clique em "Enviar al donante". Abre a janela **Enviar un mensaje al donante** (Enviar uma mensagem ao doador) com o assunto e a chave já escritos: você pode enviar por e-mail ou, se sua organização tem o WhatsApp conectado e um modelo aprovado, por WhatsApp.
   ![Janela Enviar un mensaje al donante com o assunto e a chave Pix já escrita na mensagem (dados desfocados)](img/como-reenviar-una-clave-pix-02.webp)

Ao terminar, o envio fica registrado na aba **Eventos** da pessoa. Quando o doador paga, o gateway confirma e a doação fica paga sozinha.

> **Atenção:**
> - A chave nunca é gerada de novo: é reenviada a que está guardada.
> - Por WhatsApp só dá para enviar um Pix que continua pendente e não venceu. Se foi pago, cancelado ou venceu, a janela avisa e você pode enviar por e-mail.
> - Se o doador é mensal, é melhor gerar um boleto do mês pela assinatura (veja o guia de Assinaturas), para que o mês não conte duas vezes.

## Como marcar uma transação como fraude

> **Importante:** ao marcar uma transação como fraude, **as pessoas (doadores) vinculadas a ela são excluídas da sua base**, mesmo que tenham outras doações legítimas. Revise bem antes de confirmar.

1. **Selecione as transações.** Na tabela de **Transacciones**, marque a caixa de uma ou mais linhas da página.
   ![Duas transações selecionadas e o menu Acciones transacciones aberto com Marcar como Fraude](img/como-marcar-como-fraude-una-transaccion-01.webp)
2. **Escolha a ação.** Clique em "Acciones transacciones" (Ações de transações) e escolha **Marcar como Fraude**. A opção fica desativada se nada estiver selecionado.
3. **Confirme.** Na janela **Marcar como fraude**, leia o aviso (*"…Esta acción no se puede deshacer."* — Esta ação não pode ser desfeita) e clique em "Confirmar".

Ao terminar, você verá *Transacciones marcadas como fraude* (Transações marcadas como fraude). Cada transação passa para o status **Fraude**, some de **Transacciones** e aparece em **Follow up > Radar - monitor de fraude**, onde você vê o **Estado anterior** (Status anterior) e a data em **Marcada como fraude el** (Marcada como fraude em).

> **Importante:** marcar como fraude só muda o status na AFRUS. Não reembolsa o pagamento nem cancela nenhuma assinatura no gateway.

> **Importante:** só as linhas selecionadas na página atual são marcadas. Mesmo usando "Seleccionar las N transacciones de la base." (Selecionar as N transações da base), esta ação não se aplica à base inteira. Se forem muitas, marque página por página.

> **Dá para desfazer?** Não. A própria janela avisa, e no Radar não há opção para reverter.

## Como baixar um grupo de transações

1. **Filtre o que precisa.** Ajuste datas, busca e filtros (veja "Como filtrar um grupo de transações").
2. **Selecione as transações.** Marque as linhas que quer. Para exportar tudo o que foi filtrado, marque a caixa do cabeçalho e clique em "Seleccionar las N transacciones de la base."
   ![Caixa do cabeçalho marcada e link para selecionar todas as transações da base](img/como-descargar-un-grupo-de-transacciones-02.webp)
3. **Exporte.** Clique em "Acciones transacciones" e escolha **Exportar**. A opção fica desativada se nada estiver selecionado.
4. **Confirme o arquivo.** Na janela **Descargas** (Downloads), escolha **Tipo de archivo** (Tipo de arquivo) e clique em "Confirmar". Você verá *Exportar archivo* (*"El proceso de exportacion ha comenzado…"* — a exportação começou e pode levar alguns minutos).
5. **Baixe o arquivo.** Acesse **Data > Descargas** e baixe quando estiver pronto.

Você terá um arquivo Excel. Se selecionou linhas avulsas, ele traz exatamente essas, independentemente do período; se escolheu a base inteira, traz tudo o que corresponde a datas, busca e filtros.

> **Importante:** o arquivo é sempre gerado em Excel (.xlsx), mesmo que você escolha CSV. Além disso, o filtro **CYC** não é aplicado na exportação com "base inteira": se precisar dele, filtre por **CYC** na tela e marque as linhas uma a uma, porque assim são exportadas exatamente as que você escolher.

> **Importante:** com o filtro **Salesforce** ativo, você não pode exportar a base inteira: se clicar em "Seleccionar las N transacciones de la base.", **Exportar** fica desativada e você verá *"Exportar toda la base no aplica el filtro de Salesforce. Selecciona las transacciones en la página para exportarlas."* (exportar a base inteira não aplica o filtro do Salesforce; selecione as transações na página para exportá-las). Marque as linhas da página que quer e exporte essas.

> **Importante:** os arquivos podem ser baixados por até 7 dias depois de gerados.

## Como filtrar um grupo de transações

1. **Escolha o período.** Na barra de datas, clique em **1W**, **4W**, **1Y**, **MTD**, **QTD**, **YTD**, **ALL** ou **PERSONALIZADO** (personalizado). O padrão é **MTD** (do início do mês até hoje). O período se aplica à **Fecha inicial** (Data inicial) da transação, no seu fuso horário.
   ![Barra de datas com os períodos e linha de filtros de Transacciones](img/como-filtrar-un-grupo-de-transacciones-01.webp)
2. **Busque (opcional).** Use **Buscar por** com **Nombre** (Nome), **Documento de identidad** (Documento), **Correo electrónico** (E-mail), **Teléfono** (Telefone) ou **ID de transaccion** (ID da transação).
3. **Aplique filtros.** Na linha com o ícone de funil, escolha:
   - **Tipo**: **Unicas** (Únicas) / **Cargos** (Cobranças)
   - **Tipo de origen** (Tipo de origem): Estándar, Incentivo, Peer to peer, Producto
   - **Estados** (Status), **Pasarela de pago** (Gateway), **Metodo de pago** (Método de pagamento)
   - **Valor**: Mayor que / Igual que / Menor que (maior / igual / menor que), comparando o valor convertido para a moeda da sua organização
   - **Campaña** (Campanha), **Widgets**
   - **CYC**: Con CYC / Sin CYC, para ver doações em que o doador cobriu o custo
   - **Captador**, para ver as doações de um captador F2F ou as que não têm captador (**Sin captador** — Sem captador). Este filtro só aparece se sua organização tem captadores na lista. Os captadores inativos aparecem com "(Inactivo)".
   - **Salesforce**: **Éxito** (Sucesso) / **Error** (Erro), para ver as transações que chegaram ao Salesforce ou as que falharam ao ser enviadas. Este filtro e a coluna **Salesforce** só aparecem se sua organização envia as doações ao Salesforce (veja "O que significa a coluna Salesforce").
   - **Verificação** (**Sem risco**, **A revisar**, **Com risco**, **Não verificado**), se a sua organização tem Compliance. A lista também mostra a coluna **Verificação** (veja [Onde ver o resultado em Transações](../follow-up/compliance-guide.pt.md#onde-ver-o-resultado-em-transações)).
4. **Limpe quando quiser.** "Reset" remove todos os filtros. Para remover só um, abra-o e clique em "Restablecer" (Redefinir).

A tabela e os totais são recalculados, e alguns filtros ativos aparecem como uma etiqueta (por exemplo, *Captador: …*). Os filtros ficam no endereço da página, então você pode copiar o link e compartilhar a mesma visão com sua equipe: ao abri-lo, a lista já aparece filtrada, inclusive com o filtro **Salesforce**.
![Lista de Transacciones com a coluna Salesforce ao lado de Estado e o filtro Salesforce aberto com as opções Éxito e Error](img/como-filtrar-un-grupo-de-transacciones-02.webp)

### O que significa a coluna Salesforce

Se sua organização envia as doações ao Salesforce, a lista mostra a coluna **Salesforce** ao lado de **Estado** (Status). Ela indica o que aconteceu na última vez que a AFRUS enviou essa transação ao Salesforce:

| Na coluna | O que significa |
|---|---|
| **Éxito** (Sucesso, em verde) | A transação chegou ao Salesforce |
| **Error** (Erro, em vermelho) | O último envio ao Salesforce falhou. Você pode reenviá-la (veja "Como reenviar uma transação ao Salesforce") |
| **-** | A transação ainda não foi enviada ao Salesforce |

> **Importante:** a coluna e o filtro **Salesforce** só aparecem se sua organização tem a integração com o Salesforce para doações. Se não os vê, peça ajuda ao seu CSM.

> **Importante:** se marcar ao mesmo tempo **Unicas** e **Cargos** em **Tipo**, só as doações únicas aparecem. Para ver as duas, deixe **Tipo** vazio.

## Como saber o motivo da falha de uma transação

A lista não tem uma coluna de motivo: ele aparece no detalhe da transação.

1. **Abra o detalhe.** Na linha de uma transação **Fallido** (Falhou) ou **Rechazada** (Recusada), abra o menu de três pontos e escolha **Detalles** (Detalhes), ou clique no **ID**. Ele abre em uma nova aba.
   ![Detalhe de uma transação com falha com o cartão Resultado de suscripción e a análise com IA](img/como-saber-la-razon-del-fallo-de-una-transaccion-01.webp)
2. **Leia a explicação da IA.** O cartão **Resultado de suscripción** (**Analisis de la respuesta con IA** — Análise da resposta com IA) explica em linguagem simples o que o gateway respondeu. Exige o **Business profile** ativo; sem ele, você verá *Activación necesaria para ver la respuesta con IA* (Ativação necessária) e o botão "Ir a business profile".
3. **Consulte a resposta original.** Em **Respuesta** > **Respuesta Gateway** (Resposta do gateway) está a resposta do gateway, com o código ou a mensagem de recusa que ele enviou.

A análise é gerada na primeira vez que você abre o detalhe e depois aparece com a etiqueta **Cacheado** (Em cache). Se o pagamento não tem resposta do gateway, não há análise.

## Como reenviar uma transação ao Salesforce

Use quando uma doação não chegou ao Salesforce, por exemplo porque a integração teve um problema de credenciais que você já resolveu. Para encontrar as que falharam, filtre a lista com **Salesforce** > **Error** (Erro): a coluna **Salesforce** mostra **Error** em cada uma (veja "O que significa a coluna Salesforce").

> **Importante:** o botão "Reenviar a Salesforce" (Reenviar ao Salesforce) só aparece se sua organização tem a integração com o Salesforce configurada para doações e seu usuário tem permissão para operações bancárias com transações. Se não o vê, peça ajuda a um administrador da sua organização ou ao seu CSM.

1. **Abra o detalhe.** Em **Transacciones**, clique no **ID** da transação ou escolha **Detalles** (Detalhes) no menu de três pontos.
2. **Clique em "Reenviar a Salesforce".** Ele fica na linha de botões de ações do detalhe, ao lado de "Reembolsar".
![Detalhe de uma transação com o botão Reenviar ao Salesforce na linha de ações](img/como-reenviar-una-transaccion-a-salesforce-01.webp)
3. **Leia o aviso e confirme.** Em **¿Reenviar a Salesforce?** (Reenviar ao Salesforce?) você verá *"La transacción se enviará de nuevo a Salesforce. Si ya había llegado, se creará un segundo registro. ¿Deseas continuar?"* (A transação será enviada novamente ao Salesforce. Se ela já tiver chegado, será criado um segundo registro. Deseja continuar?). Clique em "Confirmar", ou em "Cancelar" se não tiver certeza.
![Diálogo de confirmação Reenviar ao Salesforce? com os botões Cancelar e Confirmar](img/como-reenviar-una-transaccion-a-salesforce-02.webp)
4. **Confira o resultado.** Se deu certo, você verá **Enviada a Salesforce** (Enviada ao Salesforce) — *"Salesforce aceptó la transacción."* (O Salesforce aceitou a transação.) — e o número do registro criado (*"Registro en Salesforce: …"* — Registro no Salesforce). Se não, verá **No se pudo reenviar a Salesforce** (Não foi possível reenviar ao Salesforce) com o motivo e, quando o Salesforce responde, o código de erro e os campos que falharam (*"Campos: …"*).
<!-- captura pendiente: como-reenviar-una-transaccion-a-salesforce-03 — resultado No se pudo reenviar a Salesforce con el código de error y los campos -->

> **Dá para desfazer?** Não. Se a transação já estava no Salesforce, o reenvio cria um segundo registro e você terá que excluí-lo no Salesforce. Antes de reenviar, procure a transação no Salesforce.

**Motivos mais comuns se não for reenviada:**

| Mensagem | O que fazer |
|---|---|
| *"Salesforce tardó demasiado en responder…"* (O Salesforce demorou demais para responder. Verifique no Salesforce se o registro foi criado antes de reenviar.) | Procure a transação no Salesforce. Reenvie só se ela não estiver lá. |
| *"A la integración con Salesforce le falta el usuario, la contraseña o el token de seguridad."* (falta usuário, senha ou token de segurança) / *"Salesforce rechazó las credenciales de la integración…"* (credenciais recusadas) / *"No se puede leer la contraseña guardada de Salesforce…"* (não é possível ler a senha salva) | Atualize as credenciais da integração com o Salesforce e tente de novo. |
| *"Salesforce no aceptó la transacción."* (O Salesforce não aceitou a transação.) | Veja o código de erro e os campos do resultado: costumam indicar um dado que falta ou que o Salesforce não aceita. |
| *"El servicio que envía a Salesforce no está disponible…"* (O serviço não está disponível. Tente novamente em alguns minutos.) | Espere alguns minutos e tente de novo. |
| *"Tu rol no permite reenviar transacciones."* (Seu perfil não permite reenviar transações.) | Peça a um administrador da sua organização que faça isso. |
| *"Esta organización no tiene la integración con Salesforce configurada para donaciones."* (Sem integração com o Salesforce configurada para doações.) | Peça ao seu CSM que revise a integração. |
| *"Esta transacción es de una pasarela retirada y no se puede reenviar."* (É de um gateway desativado.) | Esta transação não pode ser reenviada. |

## O que você vê no detalhe de uma transação

Ao abrir uma transação (clique no **ID** ou em **Detalles**) você vê os dados dela e, conforme o caso:

- **Cartão CYC:** se o doador cobriu o custo da transação, um cartão **CYC** mostra **Donación** (Doação), **Costo cubierto** (Custo coberto) e **Total cobrado**, na moeda da transação.
- **Painel Clave Pix** (Chave Pix): nas transações com Pix, a chave copia e cola e a validade (veja "Como reenviar a chave Pix de uma doação pendente").
- **Resultado de suscripción** e **Respuesta**: a explicação com IA e a resposta do gateway (veja "Como saber o motivo da falha de uma transação").
- **Cartão Verificação do doador:** se a sua organização tem Compliance, mostra o resultado da verificação do doador nas listas AML ou o botão "Verificar doador" (veja [Como verificar o doador de uma transação](../follow-up/compliance-guide.pt.md#como-verificar-o-doador-de-uma-transação)).
- **Botões de ações:** conforme o status e suas permissões, "Reembolsar", **Confirmar transacción** / **Rechazar transacción** e "Reenviar a Salesforce".
<!-- captura pendiente: que-ves-en-el-detalle-de-una-transaccion-01 — detalle de una transacción con la tarjeta CYC (Donación, Costo cubierto, Total cobrado) -->

---

## Única e Cargo: qual é a diferença

A coluna **Tipo de frecuencia** (Tipo de frequência) e o filtro **Tipo** distinguem dois tipos de pagamento:

| Na coluna | No filtro **Tipo** | O que é |
|---|---|---|
| **Única** | **Unicas** | Uma doação de pagamento único. Não vem de uma assinatura. |
| **Cargo** (Cobrança) | **Cargos** | Uma cobrança de uma doação recorrente. Cada mês ou ciclo da assinatura gera uma nova cobrança. |

A assinatura em si (o registro "mãe", **Recurrente**) não aparece nesta lista: ela fica em **Suscripciones**.

## Status de uma transação

| Status | O que significa |
|---|---|
| **Exitoso** (Aprovada) | O pagamento foi concluído. Você pode agradecer com IA ou reembolsar |
| **Pendiente** (Pendente) | O pagamento ainda não foi confirmado (alguns métodos demoram) |
| **Pendiente de confirmación** (Aguardando confirmação) | Sua equipe precisa confirmar ou recusar com **Confirmar transacción** / **Rechazar transacción** |
| **Fallido** / **Rechazada** (Falhou / Recusada) | O pagamento não foi concluído. Veja o motivo no detalhe |
| **Reembolsado** | O pagamento foi devolvido ao doador |
| "PRENOTIFICATION_OK" | Aparece assim, como texto técnico, em transações pré-notificadas |

Transações em **Fraude**, **Cancelada** ou **Contracargo** (Estorno) não aparecem em **Transacciones**. As de fraude ficam em **Follow up > Radar - monitor de fraude**. As de **Contracargo** aparecem com esse status, em laranja, na aba **Transacciones** do perfil da pessoa e nos resultados da busca.

## Perguntas frequentes

**Posso fazer um reembolso parcial?**
Não. Pela AFRUS, o valor total da transação é sempre reembolsado.

**Por que não vejo a opção Reembolsar?**
Ela só aparece em transações **Exitoso** cujo gateway permite reembolsos pela AFRUS.

**Onde vejo qual captador fez uma doação F2F?**
Na coluna **Captador** da tabela de Transacciones. Use a barra de rolagem de cima da tabela para chegar até ela sem descer. A coluna e o filtro **Captador** só aparecem se sua organização tem captadores na lista. Mais detalhes no guia de Captadores (F2F).

**Como vejo quais transações não chegaram ao Salesforce?**
Na coluna **Salesforce** da lista: as que falharam mostram **Error** (Erro). Use o filtro **Salesforce** > **Error** para ver só essas e reenviá-las pelo detalhe. A coluna e o filtro só aparecem se sua organização tem a integração com o Salesforce para doações.

**Por que não consigo exportar a base inteira com o filtro Salesforce?**
Porque a exportação da base inteira não aplica esse filtro. Selecione as linhas da página que precisa e exporte essas.

**Posso reembolsar um Pix ou um boleto?**
Um Pix cobrado pela **Pagar.me v5**, sim: o reembolso fica primeiro como solicitado e a transação passa para **Reembolsado** quando o gateway confirma. Se o gateway de um pagamento não permite reembolsá-lo pela AFRUS, você verá *"Este método de pago no se puede reembolsar desde Afrus con esta pasarela."* e terá que fazer isso diretamente no gateway.

**Por que não consigo confirmar uma transação pendente?**
O aviso diz o motivo. Se a transação não tem cartão salvo nem dados de pagamento, não pode ser cobrada: rejeite-a. Veja "Como confirmar ou rejeitar uma transação pendente de confirmação".

**Onde vejo os estornos (contracargos)?**
Na aba **Transacciones** do perfil da pessoa e na busca, com o status **Contracargo** (Estorno). Eles não aparecem na lista de **Transacciones**.

**Onde exporto as transações marcadas como fraude?**
Em **Follow up > Radar - monitor de fraude**. Veja o guia do Radar.

**Marcar como fraude devolve o dinheiro?**
Não. Só muda o status na AFRUS. Se também precisar devolver o pagamento, reembolse antes de marcar como fraude.

**Onde vejo as assinaturas?**
Em **Suscripciones**. Em Transações você vê cada cobrança (**Cargo**) que elas geram.

---

> **[Voltar ao índice da seção](./README.md)** · **[Voltar ao índice geral](../README.md)**

*Última atualização: 2026-12-21*
