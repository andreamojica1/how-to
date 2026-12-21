# Guia de Assinaturas

Depois de ler este guia, você vai saber o que é o módulo Suscripciones (Assinaturas), para que serve e como filtrar, baixar, modificar, tentar de novo, pausar, cancelar ou marcar como fraude as doações recorrentes da sua organização. Também vai saber como enviar ou copiar o link para o doador atualizar o cartão, alterar a forma de pagamento, gerar um boleto ou enviar um link de pagamento para a cobrança de um mês, definir valores especiais, cobrar o mês no modo manual, ver o histórico de uma assinatura e ler os indicadores e relatórios do módulo.

*Módulo: Suscripciones · Menu: **Suscripciones** · Público: equipes de captação, atendimento a doadores e administração*

> **Sobre os nomes de tela neste guia:** botões, campos e menus estão escritos exatamente como aparecem na versão em espanhol do console, com o nome do console em português entre parênteses quando ajuda.

---

## O que é Assinaturas

**Suscripciones é a lista das doações recorrentes da sua organização.** Cada linha é uma assinatura, não cada cobrança mensal: as cobranças de cada mês aparecem em **Transacciones** (Transações) e na tabela **Historico** do detalhe da assinatura.

A partir daqui você pode buscar e filtrar assinaturas, exportá-las, marcá-las como fraude e abrir o detalhe para modificá-las, tentar de novo uma cobrança com falha, pedir ao doador um cartão novo, alterar a forma de pagamento, gerar um boleto, pausá-las ou cancelá-las. Acima da lista você tem os indicadores do período e os botões **Informe de suscripciones** (Relatório de assinaturas), **Recuperación** (Recuperação) e **KPIs de donantes mensuales** (KPIs de doadores mensais), para acompanhar como vai o seu programa de doadores recorrentes.

## Para que serve

- **Saber quantas assinaturas você tem e em que status estão.** Os indicadores e a coluna **Estado** (Status) mostram, por exemplo, se estão ativas, recusadas, canceladas ou em churn.
- **Encontrar a assinatura de um doador.** Busque por nome, documento, e-mail, telefone ou ID.
- **Baixar um grupo de assinaturas.** Exporte em Excel as assinaturas filtradas para analisá-las ou compartilhá-las.
- **Mudar o valor ou a data de cobrança.** Atenda aos pedidos dos seus doadores sem que precisem doar de novo, inclusive para uma única cobrança com um valor especial.
- **Recuperar uma cobrança com falha.** Tente de novo a cobrança no cartão, ou envie um boleto ou um link de pagamento para esse mês, sem criar uma doação nova.
- **Atualizar o cartão do doador sem pedir os dados dele.** Envie um link seguro, ou copie e envie você mesmo pelo WhatsApp.
- **Alterar a forma de pagamento.** Passe uma assinatura para cartão, boleto ou Pix Automático sem cancelá-la.
- **Ver tudo o que aconteceu com uma assinatura.** O **Historial** (Histórico) reúne cobranças, novas tentativas, mudanças e envios.
- **Medir e antecipar.** Meça quanto você recupera das cobranças com falha, identifique as assinaturas com risco de cancelamento e compare a retenção dos seus doadores mensais.
- **Pausar uma doação.** Quando o doador pede para parar por alguns meses, em vez de cancelar.
- **Cancelar uma assinatura.** Quando o doador pedir.
- **Marcar assinaturas fraudulentas.** Para tirá-las das suas listas e relatórios.

## Antes de começar

- **Permissões.** Para cancelar ou modificar assinaturas você precisa de permissão para ver e operar assinaturas. Algumas opções, como **Copiar enlace de tarjeta** (Copiar link do cartão), **Cambiar forma de pago** (Alterar forma de pagamento) e **Montos especiales** (Valores especiais), só aparecem para os perfis com permissão para operar assinaturas. Se não vir as opções, peça acesso ao administrador da sua organização.
- **Assinaturas cobradas pelo motor da AFRUS.** Várias opções do detalhe (nova tentativa, valor especial, link de pagamento, modo de recorrência) só funcionam nas assinaturas cobradas pelo motor de recorrência da AFRUS, não nas de gateways que cobram por conta própria.
- **A lista é atualizada ao abri-la ou ao mudar um filtro.** Ela não se atualiza sozinha enquanto está aberta.

---

# Passo a passo

## Como filtrar um grupo de assinaturas

1. **Abra o módulo.** Acesse **Suscripciones**.
   ![Lista de assinaturas com a barra de datas e a linha de filtros](img/como-filtrar-un-grupo-de-suscripciones-01.webp)
   <!-- captura desactualizada: la lista ahora muestra los botones Informe de suscripciones, Recuperación y KPIs de donantes mensuales, los bloques de indicadores y la columna Riesgo -->

2. **Escolha o período.** Use a barra de datas: **1W**, **4W**, **1Y**, **MTD**, **QTD**, **YTD**, **ALL** ou **PERSONALIZADO** (Personalizado, com **DESDE** (De) e **HASTA** (Até)). Por padrão você vê o mês atual (**MTD**).

   > **Importante:** o período filtra pela **data de criação** da assinatura, não pela data de cobrança. Se procura uma assinatura antiga, amplie o período (por exemplo, **ALL**).

3. **Busque um doador (opcional).** Clique em **Buscar por**, escolha **Nombre** (Nome), **Documento de identidad** (Documento), **Correo electrónico** (E-mail), **Teléfono** (Telefone) ou **ID de subscripcion** (ID da assinatura), digite o valor e clique em "Buscar". A busca é feita dentro do período escolhido.

4. **Aplique os filtros da tabela.** Na linha com o ícone de funil, escolha o filtro, marque o que precisa e clique em "Aplicar" (ou "Restablecer" (Redefinir) para limpá-lo):
   - **Valor:** compara o valor, convertido para a moeda da sua organização, com **Mayor que** (Maior que), **Igual que** (Igual a) ou **Menor que**.
   - **Estados** (Status)
   - **Pasarela de pago** (Gateway de pagamento)
   - **Metodo de pago** (Forma de pagamento)
   - **Campaña** (Campanha)
   - **Widgets**
   - **Nivel de riesgo** (Nível de risco): **Alto**, **Medio** (Médio) ou **Bajo** (Baixo) (veja "Como usar o risco de churn").
   - **Motivo de riesgo** (Motivo de risco): por exemplo, **Cobros fallidos** (Cobranças com falha) ou **Tarjeta por vencer** (Cartão a vencer).
   - **Lapsed:** botão que liga e desliga; mostra só as assinaturas ativas com pelo menos uma parcela não paga (a cobrança de um mês falhou e as novas tentativas se esgotaram). Elas continuam contando como ativas.
   - **Reset:** limpa todos os filtros de uma vez.

5. **Ajuste quantas linhas vê.** Na paginação você pode mostrar 10, 25, 50 ou 100 linhas por página.

Ao terminar, você verá a tabela e o contador atualizados. Os filtros ficam salvos no endereço da página, então você pode copiá-lo e compartilhá-lo com sua equipe.

> **Atenção:**
> - Os filtros **Nivel de riesgo** e **Motivo de riesgo** só aparecem quando a sua organização já tem pontuações de risco calculadas.
> - A lista não mostra as assinaturas marcadas como **Fraude**.

> **Pendente de confirmação:** se a lista mostra as assinaturas com status **Suspendida** (Suspensa), **Expirada** (Expirado) e **Churn**. Se não encontrar uma, procure no **Informe de suscripciones** (cartões **Suspendidas** e **En churn**).

## Como baixar um grupo de assinaturas

1. **Filtre as assinaturas.** Ajuste as datas e os filtros como explicado em "Como filtrar um grupo de assinaturas".

2. **Escolha o que vai exportar.** "Exportar" fica desativado até você marcar pelo menos uma linha.
   - Para exportar só algumas, marque a caixa delas.
   - Para exportar tudo o que foi filtrado, marque a caixa do cabeçalho (seleciona a página) e depois clique em **Seleccionar las N subscripciones de la base.** (Selecionar as N assinaturas da base). Você verá *"Las N subscripciones de tu base estan seleccionadas"* (As N assinaturas da sua base estão selecionadas).
   ![Mensagem para selecionar todas as assinaturas da base](img/como-descargar-un-grupo-de-suscripciones-02.webp)

3. **Exporte.** Clique em "Acciones" (Ações) e escolha **Exportar**.

4. **Confirme.** Na janela **Descargas** (Downloads), escolha o **Tipo de archivo** (Tipo de arquivo) e clique em "Confirmar". Você verá *"El proceso de exportacion ha comenzado, ten en cuenta que puede demorar unos minutos en completarse."* (A exportação começou; pode levar alguns minutos para terminar.)

5. **Baixe o arquivo.** Quando estiver pronto, baixe em **Data > Descargas**. Os arquivos podem ser baixados por até 7 dias depois de gerados.

Ao terminar, você terá um arquivo Excel (.xlsx) com uma linha por assinatura. As cobranças mensais não vão neste arquivo; para isso, baixe em **Transacciones**.

> **Atenção:**
> - O arquivo sempre sai em Excel (.xlsx), mesmo se você escolher CSV.
> - Se você marcou linhas soltas, só essas linhas são exportadas, sem aplicar datas nem filtros.
> - Se exportar toda a base, são aplicadas as datas e os filtros **Valor**, **Estados**, **Pasarela de pago**, **Metodo de pago**, **Campaña** e **Widgets**. **Lapsed** e a busca não são aplicados; se você usou a busca, a exportação pode falhar. Para um resultado confiável, limpe a busca antes de exportar toda a base.
> - Se não escolher nenhum status, o total do arquivo pode não coincidir com o da tabela. Para que coincidam, escolha em **Estados** os status que quer exportar.

## Como mudar a data de cobrança de uma assinatura

1. **Abra a assinatura.** Em **Suscripciones**, clique no **ID** da linha.
   ![Detalhe da assinatura com os botões Enviar Mensaje, Modificar e Cancelar Suscripción](img/como-cambiar-la-fecha-de-cobro-01.webp)

2. **Clique em "Modificar".** Dependendo de como o gateway de pagamento da assinatura está conectado, abre-se uma destas três janelas:

   **Se a janela se chama "Modificar fecha" (Modificar data)** — assinaturas cobradas pelo motor da AFRUS:
   - Escolha uma opção:
     - **Fecha automática (recomendada)** (Data automática, recomendada): mantém a data que a AFRUS calcula.
     - **Fecha de creación de la suscripción** (Data de criação da assinatura): cobra no mesmo dia do mês em que foi criada (se esse dia for maior que 28, usa o dia 28).
     - **Fecha manual** (Data manual): em **Fecha de cobro** (Data de cobrança), escolha um dia de 1 a 28.
   - Se o dia escolhido for depois de hoje, a próxima cobrança será nesse dia deste mês; se for hoje ou antes, nesse dia do mês seguinte.
   - Você também pode mudar o valor.

   **Se a janela se chama "Modificar Suscripción" e mostra "Fecha actual de cobro:" (Data atual de cobrança)**:
   - Em **Fecha** (Data), escolha a nova data de cobrança (deve ser depois de hoje) e, se quiser, mude o **Monto** (Valor).

   **Se a janela se chama "Modificar Suscripción" sem "Fecha actual de cobro:"**:
   - Em **Fecha**, escolha a nova data de cobrança (a partir de amanhã) e, se quiser, mude o **Monto** (maior que 0).
   - Se a assinatura é cobrada pelo motor da AFRUS, abaixo de **Fecha** você verá: *"El donante será cobrado este día todos los meses. Si el mes no tiene ese día, se cobra el último día del mes."* (O doador será cobrado neste dia todos os meses. Se o mês não tiver esse dia, a cobrança é feita no último dia do mês.) O dia escolhido passa a ser o dia de cobrança de todos os meses, não só da próxima cobrança.
   - Se você só mudar o valor, a data de cobrança não muda.
   <!-- captura pendiente: como-cambiar-la-fecha-de-cobro-de-una-suscripcion-02 — ventana Modificar Suscripción de una suscripción del motor con el texto "El donante será cobrado este día todos los meses…" bajo Fecha -->

3. **Salve e confirme.** Clique em "Guardar" (Salvar) e depois confirme ("Confirmar", "Confirmar modificación" ou "Actualizar Suscripción", conforme a janela).

Ao terminar, você verá *"Suscripción actualizada correctamente."* ou *"Suscripción actualizada exitosamente"* (Assinatura atualizada com sucesso). Se a assinatura estava **Activa** (Ativa), continua **Activa**.

> **Atenção:**
> - Na janela **Modificar fecha**, a mensagem de confirmação aparece em inglês (*"Update subscription"*); isso é normal.
> - Alguns gateways não permitem mudanças pela AFRUS. Nesse caso você verá *"Este gateway actualmente no soporta la actualización de suscripciones."* (Este gateway não permite atualizar assinaturas no momento.) ou *"Esta pasarela no permite cambiar el día de cobro."* (Este gateway não permite mudar o dia de cobrança.)
> - Assinaturas que esperam a aceitação do pagador não podem ser modificadas: você verá *"Acción no disponible"* (Ação não disponível).
> - Nas assinaturas cobradas pelo motor da AFRUS você pode ver estes avisos: a data escolhida não é válida (escolha uma data a partir de amanhã), a assinatura não está ativa, a assinatura está no modo manual e não tem cobranças automáticas, já há uma cobrança aprovada nesse mês (escolha uma data do mês seguinte) ou a cobrança está sendo processada (tente mais tarde). Se o aviso disser que a assinatura tem mais de uma cobrança pendente, escreva para o suporte da AFRUS com o ID da assinatura.
> - Com o gateway Recurrent Payments não há campo de data. A tela informa: *"Los pagos recurrentes se realizan el primer día hábil de cada mes. Si el pago falla, se reintenta semanalmente hasta que sea exitoso."* (Os pagamentos recorrentes são feitos no primeiro dia útil de cada mês. Se o pagamento falhar, é tentado de novo toda semana até dar certo.) Na prática, o dia da cobrança depende do dia em que o doador pagou e vai sendo antecipado, até possivelmente chegar ao primeiro dia do mês.
> - Para mudar o valor de **uma única** cobrança sem mexer no valor habitual, use "Monto del próximo cobro" (Valor da próxima cobrança) — veja a próxima seção.

> **Dá para desfazer?** Sim. Clique de novo em "Modificar" e coloque a data ou o valor anteriores.

## Como definir um valor especial para uma cobrança

Use quando um doador pede para pagar um valor diferente só em um mês (por exemplo, o dobro em dezembro). Depois dessa cobrança, volta o valor habitual.

**Antes de começar:** só para assinaturas cobradas pelo motor da AFRUS que não estejam no modo manual.

1. **Abra a assinatura.** Em **Suscripciones**, clique no **ID** da linha.

2. **Clique em "Monto del próximo cobro" (Valor da próxima cobrança).** Abre a janela **Monto especial para un cobro** (Valor especial para uma cobrança). Ela explica que muda o valor de uma única cobrança; depois dessa cobrança e das suas novas tentativas, volta o valor habitual, e se esse ciclo terminar sem pagamento, o valor especial é descartado.
   <!-- captura pendiente: como-fijar-un-monto-especial-para-un-cobro-01 — ventana Monto especial para un cobro con Monto y ¿Qué cobro? -->

3. **Digite o valor e escolha a cobrança.** Em **Monto** (Valor), digite o valor especial. Em **¿Qué cobro?** (Qual cobrança?), escolha:
   - **El cobro de este mes** (A cobrança deste mês): só se a cobrança deste mês ainda não começou.
   - **El cobro del próximo mes** (A cobrança do próximo mês): se a cobrança deste mês ainda está pendente ou em novas tentativas, ela não é alterada e o valor vale para a cobrança seguinte.

4. **Salve.** Clique em "Guardar" (Salvar).

Ao terminar, você verá uma mensagem com a data e o valor da cobrança, e o detalhe mostra a etiqueta **Monto especial:** (Valor especial) com o valor.

> **Dá para desfazer?** Sim, enquanto não tiver sido cobrado. Clique de novo em "Monto del próximo cobro" e, em **Monto especial vigente** (Valor especial definido), clique em "Quitar" (Remover). Você verá *"Monto especial quitado."* (Valor especial removido.)

> **Atenção:** para mudar o valor de todas as cobranças seguintes, use "Modificar" (veja "Como mudar a data de cobrança de uma assinatura").

## Como carregar valores especiais de um arquivo

Use para definir o valor de uma cobrança em muitas assinaturas de uma vez, por exemplo depois de uma campanha de aumento de contribuição.

**Antes de começar:**
- Você precisa de permissão para operar assinaturas. Se não vir o botão, peça acesso ao administrador da sua organização.
- Prepare um arquivo CSV ou Excel (.xlsx) de até 5.000 linhas e 5 MB, com uma coluna com o ID da assinatura e outra com o valor. As demais colunas não importam.

1. **Abra a carga.** Em **Suscripciones**, clique em "Montos especiales" (Valores especiais), ao lado de "Acciones" e "Ver Procesos". Abre a tela **Montos especiales para el próximo cobro** (Valores especiais para a próxima cobrança).
   <!-- captura pendiente: como-cargar-montos-especiales-desde-un-archivo-01 — pantalla Montos especiales para el próximo cobro con el campo del archivo y la elección de columnas -->

2. **Envie o arquivo.** Em **Archivo CSV o Excel (.xlsx)** (Arquivo CSV ou Excel (.xlsx)), escolha o arquivo e clique em "Leer archivo" (Ler arquivo). Você verá as primeiras linhas do arquivo.

3. **Escolha as colunas.** Em **Columna del ID de suscripción** (Coluna do ID da assinatura) e **Columna del monto** (Coluna do valor), escolha as colunas certas do seu arquivo.

4. **Valide.** Clique em "Validar". A AFRUS informa quantas linhas são válidas e quantas têm erros; as de **Filas con errores (no se aplican)** (Linhas com erros, não são aplicadas) mostram o motivo.

5. **Aplique.** Clique em "Aplicar N filas válidas" (Aplicar N linhas válidas). Ao terminar, você verá quantos valores foram aplicados a uma cobrança já agendada e quantos esperam a próxima cobrança.

6. **Baixe o relatório (opcional).** Clique em "Descargar reporte" (Baixar relatório) para guardar o resultado linha por linha.

Ao terminar, em **Montos especiales vigentes** (Valores especiais vigentes) você verá a lista de valores que esperam sua cobrança.

> **Dá para desfazer?** Sim, enquanto não tiverem sido cobrados: em **Montos especiales vigentes**, clique em "Quitar" (Remover) na linha que quer anular.

## Como tentar de novo uma cobrança com cartão que falhou

**Antes de começar:** a nova tentativa manual é para assinaturas com cartão cobradas pelo motor de recorrência da AFRUS. O botão fica no detalhe da assinatura, não no da pessoa.

1. **Abra a assinatura.** Em **Suscripciones**, clique no **ID** da linha. Se a cobrança deste mês com cartão foi recusada, você verá uma etiqueta como *"Cobro de diciembre fallido"* (Cobrança de dezembro com falha) ao lado do status e o botão laranja **Reintentar cobro de [mes]** (Tentar de novo a cobrança de [mês]).
   ![Detalhe de uma assinatura ativa com a etiqueta Cobro de diciembre fallido e o botão Reintentar cobro de diciembre](img/como-reintentar-un-cobro-fallido-01.webp)

2. **Clique em "Reintentar cobro de [mes]".** Abre a janela **Reintentar el cobro de [mes]** com o doador, o valor, o cartão, o último motivo de recusa e as tentativas com falha do mês. Assim você confere que está tentando de novo a cobrança certa.

3. **Escreva o motivo e confirme.** Em **Motivo del reintento (obligatorio)** (Motivo da nova tentativa, obrigatório), explique por que está tentando de novo (por exemplo, *"o doador confirmou que já tem saldo"*). Fica registrado com o seu usuário. Nunca escreva dados do cartão. Depois clique em "Reintentar cobro" (Tentar de novo).
   ![Janela Reintentar el cobro de diciembre com o campo Motivo del reintento e o botão Reintentar cobro](img/como-reintentar-un-cobro-fallido-02.webp)

Ao terminar, você verá um destes resultados: **cobrança aprovada** (o mês fica pago), **cobrança recusada** (com o motivo do gateway; você pode tentar de novo mais tarde), **em verificação** ou **em andamento**. Nos dois últimos casos, não tente de novo: confira o **Historico** ou o **Historial** da assinatura em alguns minutos.

> **Dá para desfazer?** Não. Se a cobrança for aprovada, o doador é cobrado. Se precisar devolver o valor, faça o reembolso em **Transacciones** (veja o guia de Transações).

> **Atenção:**
> - É criada uma cobrança nova e a recusada fica como estava. Se a nova for aprovada, as novas tentativas automáticas que restavam no mês são canceladas.
> - Se o botão estiver cinza, não dá para tentar de novo agora. Passe o mouse por cima para ver o motivo, por exemplo: a cobrança do mês já está paga, este mês não tem cobrança recusada, a assinatura não está ativa, a AFRUS não cobra esta assinatura, já há uma nova tentativa manual em andamento neste mês, já há uma nova tentativa automática agendada para hoje, ou a AFRUS ainda está confirmando com o gateway se a tentativa anterior entrou (não tente de novo).
> - Se o cartão não serve mais (vencido, bloqueado ou substituído), peça ao doador um cartão novo com "Enviar enlace de tarjeta" (Enviar link do cartão) — veja a próxima seção.
> - Se a sua organização usa o modo **Manual** (veja "De quanto em quanto tempo as recorrências são cobradas"), o motor não faz novas tentativas.

## Como enviar ao doador o link para atualizar o cartão

Use quando o cartão do doador foi recusado, venceu ou o doador quer usar outro. O doador cadastra o cartão novo num link seguro: sua equipe nunca vê nem digita os dados dele.

**Antes de começar:**
- A assinatura precisa estar **Activa** (Ativa) ou em **Churn** e ser paga com cartão.
- O link é enviado só por e-mail, então o doador precisa de um e-mail válido.

1. **Abra a assinatura.** Em **Suscripciones**, clique no **ID** da linha.

2. **Clique em "Enviar enlace de tarjeta" (Enviar link do cartão).** Fica entre os botões do detalhe.
   <!-- captura pendiente: como-enviar-el-enlace-para-actualizar-la-tarjeta-01 — detalle de una suscripción activa con tarjeta y el botón Enviar enlace de tarjeta -->

3. **Escolha o remetente.** Na janela **¿Enviar enlace de tarjeta?** (Enviar link do cartão?), em **Enviar desde** (Enviar de), escolha o e-mail de onde será enviado. São os mesmos remetentes autorizados da sua organização que você usa nos blasts.
   <!-- captura pendiente: como-enviar-el-enlace-para-actualizar-la-tarjeta-02 — ventana ¿Enviar enlace de tarjeta? con el mensaje y el campo Enviar desde -->

4. **Leia a mensagem e confirme.** A janela lembra que o link serve para uma atualização de cartão, vence em 72 horas, permite ao doador tentar de novo até 5 vezes se o cartão for recusado e anula qualquer link anterior. Clique em "Confirmar".

5. **Confira o resultado.** Você verá **Enlace de tarjeta enviado** (Link do cartão enviado) com uma linha por canal (por exemplo, *"Correo electrónico: enviado"* — E-mail: enviado). Se o e-mail não pôde sair, você verá **No se pudo enviar el enlace por ningún canal** (Não foi possível enviar o link por nenhum canal) e o motivo (por exemplo, o doador não tem e-mail ou cancelou o recebimento de e-mails).
   <!-- captura pendiente: como-enviar-el-enlace-para-actualizar-la-tarjeta-03 — resultado Enlace de tarjeta enviado con la línea Correo electrónico: enviado -->

Ao terminar, o doador recebe o e-mail com o link. Quando ele cadastra o cartão, a assinatura continua sendo cobrada no novo. Você pode acompanhar cada passo no **Historial** da assinatura: *"Enlace de tarjeta enviado al donante"* (Link do cartão enviado ao doador), *"El donante actualizó la tarjeta"* (Doador atualizou o cartão) ou *"Intento de tarjeta fallido (rechazada o error)"* (Tentativa de cartão com falha).

> **Atenção:**
> - Se a assinatura está em **Churn**, o doador cadastrar um cartão novo é a forma de recuperá-la: as assinaturas em churn só voltam se o doador trocar a forma de pagamento.
> - Você pode desenhar o texto deste e-mail (e o da confirmação de cartão) em cada idioma, em **Configuración > Organización > Correos de servicio** (Configuração > Organização > E-mails de serviço). Veja o [guia de E-mails de serviço](../configuracion/correos-de-servicio-guide.pt.md).
> - Se você vir *"El enlace se envió, pero no se pudo registrar el envío. No envíes otro…"* (O link foi enviado, mas não foi possível registrar o envio. Não envie outro), não reenvie: o doador já tem o link.
> - Se aparecer que a atualização de cartão ainda não está disponível para este gateway, ou que os links de atualização de cartão ainda não estão configurados, escreva para o suporte da AFRUS.
> - A mensagem *"Solo las suscripciones activas con tarjeta pueden recibir un enlace de tarjeta"* (Só assinaturas ativas com cartão podem receber um link de cartão) também vale para as assinaturas em **Churn**, embora não as mencione.

## Como copiar o link do cartão para enviar você mesmo (por exemplo, pelo WhatsApp)

Use quando prefere mandar o link por outro canal, como o WhatsApp, em vez de a AFRUS enviá-lo por e-mail.

**Antes de começar:** você precisa de permissão para operar assinaturas. Se não vir o botão **Copiar enlace de tarjeta** (Copiar link do cartão), peça acesso ao administrador da sua organização.

1. **Abra a assinatura.** Em **Suscripciones**, clique no **ID** da linha.

2. **Clique em "Copiar enlace de tarjeta" (Copiar link do cartão).**

3. **Leia o aviso e confirme.** Na janela **¿Crear un enlace de tarjeta para copiar?** (Criar um link de cartão para copiar?), a AFRUS explica que vai criar o link e não vai enviá-lo: você copia e compartilha. Ele vence em 72 horas. Clique em "Confirmar".
   <!-- captura pendiente: como-copiar-el-enlace-de-tarjeta-01 — ventana ¿Crear un enlace de tarjeta para copiar? con el aviso y Confirmar -->

4. **Copie ou abra o WhatsApp.** Na janela **Enlace de tarjeta listo** (Link do cartão pronto), clique em "Copiar enlace" (Copiar link) ou "Abrir en WhatsApp" (Abrir no WhatsApp). "Abrir en WhatsApp" abre o WhatsApp com uma mensagem pronta para o doador; você escolhe a conversa.
   <!-- captura pendiente: como-copiar-el-enlace-de-tarjeta-02 — ventana Enlace de tarjeta listo con Copiar enlace y Abrir en WhatsApp -->

5. **Feche só depois de enviar.** A janela avisa: *"Este enlace se muestra una sola vez. Cópialo ahora: al cerrar esta ventana tendrás que crear uno nuevo."* (Este link é mostrado uma única vez. Copie agora: ao fechar esta janela, você terá que criar um novo.)

Ao terminar, o **Historial** mostra *"Enlace de tarjeta creado para copiar (no enviado)"* (Link do cartão criado para copiar, não enviado).

> **Importante:** criar um link novo anula o anterior, inclusive um que você já enviou por e-mail. Se o doador já tem um link válido, não crie outro.

## Como alterar a forma de pagamento de uma assinatura

Use quando o doador quer pagar a doação recorrente de outra forma: cartão de crédito, boleto ou Pix Automático. A assinatura continua a mesma: não é cancelada nem vira outra doação, e o dia de cobrança não muda.

> **Importante:** esta função pode não estar ativa para a sua organização. Se não vir o botão "Cambiar forma de pago" (Alterar forma de pagamento), peça a ativação ao seu CSM.

**Antes de começar:**
- Você precisa de permissão para operar assinaturas.
- **Boleto** e **Pix Automático** exigem o gateway configurado para essa forma de pagamento e o CPF do doador cadastrado.
- Para a troca para cartão ou Pix, o doador precisa de um e-mail ou telefone para receber o link.

1. **Abra a assinatura.** Em **Suscripciones**, clique no **ID** da linha.

2. **Clique em "Cambiar forma de pago" (Alterar forma de pagamento).** Se o botão estiver cinza, passe o mouse por cima para ver o motivo: por exemplo, *"Por ahora no hay otra forma de pago disponible para esta suscripción."* (Por enquanto não há outra forma de pagamento disponível para esta assinatura.) ou que há uma cobrança em processamento hoje.

3. **Escolha a nova forma de pagamento.** Em **Nueva forma de pago** (Nova forma de pagamento), escolha **Tarjeta de crédito** (Cartão de crédito), **Boleto** ou **Pix Automático**. A forma atual aparece marcada com **· actual** (· atual). As opções que não podem ser usadas mostram o motivo (por exemplo, o doador não tem CPF cadastrado, ou o Pix Automático não está disponível para assinaturas com cobrança nos dias 29, 30 ou 31). Clique em "Continuar".
   <!-- captura pendiente: como-cambiar-la-forma-de-pago-de-una-suscripcion-01 — ventana Cambiar forma de pago con Nueva forma de pago (Tarjeta de crédito, Boleto, Pix Automático) y la actual marcada -->

4. **Leia a confirmação e confirme.** Conforme o que você escolheu:
   - **Tarjeta de crédito:** por segurança, sua equipe não digita dados de cartão. A AFRUS envia ao doador um link seguro por e-mail para cadastrá-lo; vale 72 horas e só pode ser usado uma vez. Clique em "Enviar enlace al donante" (Enviar link ao doador).
   - **Boleto:** a troca vale na hora; o cartão deixa de ser cobrado e todo mês sua equipe gera o boleto de cada cobrança em aberto (veja "Como gerar um boleto para a cobrança de um mês"). Clique em "Cambiar a boleto" (Alterar para boleto). Você verá *"Forma de pago cambiada a Boleto."* (Forma de pagamento alterada para Boleto.)
   - **Pix Automático:** a AFRUS envia ao doador o pedido de autorização, válido por 72 horas; o doador autoriza no app do banco. Clique em "Enviar solicitud de autorización" (Enviar pedido de autorização).

   Para escolher outra opção, clique em "Volver" (Voltar).
   <!-- captura pendiente: como-cambiar-la-forma-de-pago-de-una-suscripcion-02 — confirmación del cambio a Tarjeta de crédito con el botón Enviar enlace al donante -->

5. **Acompanhe a troca.** No cartão e no Pix, a troca só acontece quando o doador conclui. Até lá, as cobranças continuam pela forma de pagamento atual. Na seção **Método de pago** (Forma de pagamento) do detalhe você verá *"Cambio a [forma de pago] pendiente · enviado … · expira …"* (Troca pendente para [forma] · enviado … · expira …) com os botões "Reenviar" e "Cancelar cambio" (Cancelar troca).
   <!-- captura pendiente: como-cambiar-la-forma-de-pago-de-una-suscripcion-03 — sección Método de pago con el aviso de cambio pendiente y los botones Reenviar y Cancelar cambio -->

Ao terminar, o **Historial** da assinatura registra cada passo: *"Cambio de forma de pago solicitado"* (Troca de forma de pagamento solicitada), *"Forma de pago cambiada"* (Forma de pagamento alterada) ou, se o doador não concluir, *"Cambio de forma de pago expirado"* (Troca de forma de pagamento expirada).

> **Dá para desfazer?**
> - **Cartão e Pix:** sim, enquanto a troca estiver pendente: clique em "Cancelar cambio". Quando o aviso diz *"Cambio a … en curso · se está aplicando y ya no se puede cancelar"* (Troca para … em andamento · está sendo aplicada e não pode mais ser cancelada), não dá mais para cancelar: espere terminar.
> - **Boleto:** vale na hora. Para voltar atrás, faça uma nova troca de forma de pagamento.

> **Atenção:**
> - "Reenviar" tem limite: se você reenviar muito seguido, terá que esperar alguns minutos, e se chegar ao máximo, terá que cancelar a troca e iniciar outra.
> - Com o Pix Automático, o dia de cobrança não muda. Se depois o doador quiser outro dia, ele precisa cancelar e autorizar de novo na nova data (regra do Banco Central).

## Como gerar um boleto para a cobrança de um mês

Use quando um doador mensal quer pagar com boleto um mês pendente ou com falha. O boleto passa a ser a cobrança desse mês, então conta uma única vez.

**Antes de começar:**
- A assinatura precisa estar **Activa** (Ativa).
- Sua organização precisa do gateway Pagar.me v5 ativo e o seu usuário, de permissão para operar transações bancárias. Se não vir a opção, peça acesso ao administrador da sua organização.
- O doador precisa ter CPF cadastrado.
- Só é possível para o mês atual e os dois anteriores, e se esse mês não estiver pago nem já tiver um boleto pendente.

1. **Abra a assinatura e encontre a cobrança.** Em **Suscripciones**, clique no **ID** da linha e desça até a tabela **Historico** (Histórico). Encontre a cobrança do mês, com status **Pendiente** (Pendente) ou **Rechazado** (Recusado).

2. **Abra o menu da linha.** Clique nos três pontos no início da linha e escolha **Generar boleto** (Gerar boleto). Se aparecer a opção para ver o boleto, esse mês já tem um: não crie outro.
   ![Tabela Historico com o menu da linha aberto e a opção Generar boleto](img/como-generar-un-boleto-para-un-mes-01.webp)

3. **Confira os dados e envie.** Na janela **Generar boleto para el cobro** (Gerar boleto para a cobrança):
   - **Monto del boleto** (Valor do boleto): vem com o valor da assinatura. Se você mudar, só esta cobrança muda.
   - **Vencimiento** (Vencimento): por padrão, hoje + 3 dias.
   - **Motivo (opcional)**: por exemplo, *"o doador pediu para pagar com boleto"*.
   - **Envío al donante** (Envio ao doador): mostra para qual e-mail vai e com qual resposta automática.

   Clique em "Generar y enviar" (Gerar e enviar).
   ![Janela Generar boleto para el cobro com valor, vencimento, motivo, envio ao doador e o botão Generar y enviar](img/como-generar-un-boleto-para-un-mes-02.webp)

Ao terminar, o doador recebe o boleto por e-mail com a resposta automática **Boleto: envío del boleto** (Boleto: envio do boleto). O boleto passa a ser a cobrança desse mês: as novas tentativas pendentes no cartão são canceladas e a próxima cobrança mensal continua agendada. Nenhuma doação nova é criada.

> **Dá para desfazer?** Não pela AFRUS. Se o boleto não for pago até 3 dias depois do vencimento, ele é cancelado sozinho e o mês conta como falho.

> **Atenção:**
> - Os boletos são gerados um por um; não há envio em massa.
> - O boleto só é enviado por e-mail, não por WhatsApp.
> - Você pode editar o texto do e-mail em **Interacciones > Autoresponders**, como qualquer outra resposta automática.

## Como enviar um link de pagamento para a cobrança do mês

Use quando um doador quer pagar o mês de outra forma (por exemplo, outro cartão ou Pix) sem mudar a forma de pagamento da assinatura. O doador recebe um e-mail com um link de uso único para pagar a cobrança deste mês com qualquer meio aceito pelo formulário.

> **Importante:** esta função pode não estar ativa para a sua organização. Se não vir o botão "Enviar link de pago" (Enviar link de pagamento), peça a ativação ao seu CSM.

**Antes de começar:**
- Só para assinaturas **Activas** (Ativas) cobradas pelo motor de recorrência da AFRUS.
- Você precisa de pelo menos um widget ativo com o **Objetivo** **Pago de cuota de suscripción** (Pagamento de parcela da assinatura), em **Fundraising > Widgets**. Sem ele, o botão fica cinza com o aviso de que nenhum formulário ativo tem esse objetivo.

1. **Abra a assinatura.** Em **Suscripciones**, clique no **ID** da linha.

2. **Clique em "Enviar link de pago" (Enviar link de pagamento).** Se estiver cinza, passe o mouse por cima para ver o motivo: por exemplo, o mês já está pago ou já tem um boleto pendente.

3. **Confira o valor e o formulário.** Na janela **Enviar un link de pago para [mes]** (Enviar um link de pagamento para [mês]):
   - **Monto** (Valor): por padrão, o da assinatura. Se você mudar, o doador paga esse valor só neste mês.
   - **Formulario** (Formulário): escolha o formulário com o objetivo **Pago de cuota de suscripción**.
   <!-- captura pendiente: como-enviar-un-link-de-pago-del-mes-01 — ventana Enviar un link de pago para [mes] con Monto, Formulario y Enviar por email -->

4. **Envie.** Clique em "Enviar por email" (Enviar por e-mail).

Ao terminar, você verá **Link de pago enviado** (Link de pagamento enviado) com o valor, o mês e a data de vencimento. O link vence quando o mês termina e não altera a forma de pagamento da assinatura. O **Historial** mostra *"Link de pago enviado"* (Link de pagamento enviado).

> **Atenção:**
> - Se havia um link anterior desta assinatura sem uso, ele deixa de funcionar.
> - Se você vir **No se pudo enviar el link** (Não foi possível enviar o link), o e-mail não saiu por nenhum canal e o link foi anulado. Confira o e-mail do doador e envie de novo.

## Como cobrar o mês de uma assinatura no modo manual

No modo **Manual**, o motor da AFRUS não cria nem tenta de novo cobranças: alguém da sua organização faz a cobrança de cada mês. Se ninguém fizer, o mês não é cobrado. Você pode usar o modo manual para toda a organização (em **Configuración > Pagos > Servicio de recurrencia**) ou só para uma assinatura.

**Parte 1 — Ver ou mudar o modo de uma assinatura**

1. **Abra a assinatura.** Em **Suscripciones**, clique no **ID** da linha.

2. **Vá para "Modo de recurrencia" (Modo de recorrência).** No menu lateral do detalhe, escolha **Modo de recurrencia**. Você verá o **Modo en uso** (Modo em uso), com a origem (*Definido en esta suscripción* — Definido nesta assinatura, *Definido por la pasarela de pago* — Definido pelo gateway de pagamento, *De la organización* — Da organização, ou *Modo por defecto* — Modo padrão), e o **Modo de la organización** (Modo da organização).
   <!-- captura pendiente: como-cobrar-el-mes-en-modo-manual-01 — sección Modo de recurrencia con Modo en uso, Modo de la organización y Modo de esta suscripción -->

3. **Mude o modo (opcional).** Em **Modo de esta suscripción** (Modo desta assinatura), escolha **Manual**, **Standard** ou **Charities** para que esta assinatura use um modo diferente do da organização, ou **Modo de la organización** para devolvê-la ao modo geral. Clique em "Guardar modo" (Salvar modo). Você verá *"Modo de recurrencia guardado."* (Modo de recorrência salvo.)

**Parte 2 — Cobrar o mês**

4. **Clique em "Cobrar este mes" (Cobrar este mês).** Se o modo em uso é **Manual**, a mesma seção mostra a explicação do modo e o botão "Cobrar este mes".

5. **Confira o valor e cobre.** A janela **Cobrar este mes** avisa: *"El cobro de este mes se hará ahora con el método de pago guardado en la suscripción."* (A cobrança deste mês será feita agora com o método de pagamento salvo na assinatura.) Em **Monto** (Valor), por padrão aparece o da assinatura. Clique em "Cobrar".
   <!-- captura pendiente: como-cobrar-el-mes-en-modo-manual-02 — ventana Cobrar este mes con el campo Monto y el botón Cobrar -->

6. **Espere o resultado sem fechar a janela.** Você verá *"Cobrando… Puede tardar hasta un minuto. No cierres esta ventana."* (Cobrando… Pode levar até um minuto. Não feche esta janela.)

Ao terminar, você verá se a cobrança foi **aprovada**, **recusada** (com o motivo e o código) ou **está sendo processada**. Se aparecer que o gateway não confirmou a cobrança, não cobre de novo até o **Historial** da assinatura mostrar o resultado.

> **Dá para desfazer?** Não. Se a cobrança for aprovada, o doador é cobrado. Se precisar devolver o valor, faça o reembolso em **Transacciones**.

> **Atenção:**
> - Se você vir *"Este cobro ya se había solicitado: no se cobró nada nuevo."* (Esta cobrança já tinha sido solicitada: nada novo foi cobrado.), a AFRUS evitou uma cobrança duplicada.
> - Esta seção é para as assinaturas cobradas pelo motor da AFRUS.
> - Mais detalhes do modo manual no [guia de Serviço de recorrência](../configuracion/servicio-de-recurrencia-guide.pt.md).

## Como pausar uma doação

Use quando o doador pede para parar de doar por alguns meses sem cancelar. A doação volta sozinha na data indicada.

1. **Abra a assinatura.** Em **Suscripciones**, clique no **ID** da linha. Numa assinatura ativa, você verá a seção **Pausa de la donación** (Pausa da doação).

2. **Clique em "Pausar donación"** (Pausar doação).
   ![Seção Pausa de la donación com o botão Pausar donación](img/como-pausar-una-donacion-01.webp)

3. **Escolha os meses e confirme.** Na janela **Pausar donación**, escolha os **Meses de pausa** (de 1 a 12). A janela mostra a data em que a doação volta: *"Se reanudará automáticamente el …"* (Será retomada automaticamente em …). Se quiser, escreva um **Motivo (opcional)** e clique em "Pausar".
   ![Janela Pausar donación com Meses de pausa, a data de retomada, o motivo opcional e o botão Pausar](img/como-pausar-una-donacion-02.webp)

Ao terminar, a assinatura fica pausada até a data indicada e o status aparece como **Suspendida** (Suspensa). Você pode encerrar a pausa antes, na mesma seção.

> **Dá para desfazer?** Sim. Você pode encerrar a pausa antes do prazo na seção **Pausa de la donación**.

> **Atenção:** os meses pausados não são cobrados, nem agora nem depois. Na retomada, a próxima cobrança segue a periodicidade da doação (mensal, trimestral, semestral ou anual).

## Como cancelar uma assinatura

**Antes de começar:** só podem ser canceladas assinaturas com status **Activa** ou **Rechazado** (Recusado) — com alguns gateways, também **Pendiente** (Pendente) e **Revisión pendiente** (Revisão pendente). O botão aparece em qualquer status, mas nos demais o cancelamento dá erro.

1. **Abra a assinatura.** Em **Suscripciones**, clique no **ID** da linha.

2. **Clique em "Cancelar Suscripción" (Cancelar assinatura).** É o texto em vermelho do detalhe.
   ![Botão Cancelar Suscripción no detalhe da assinatura](img/como-cancelar-una-suscripcion-02.webp)

3. **Confirme.** Na janela *"¿Estás seguro de que deseas cancelar tu suscripción?"* (Tem certeza de que deseja cancelar sua assinatura?), clique em "Confirmar" (ou "Cerrar" (Fechar) para sair sem cancelar).

Ao terminar, você verá *"La suscripción se ha cancelado correctamente"* (A assinatura foi cancelada com sucesso). A assinatura passa para **Cancelada** e as cobranças pendentes que a AFRUS tinha programado são apagadas. O cancelamento é imediato; não existe a opção de cancelar no fim do período.

> **Dá para desfazer?** Não. Não há botão para reativar a assinatura: como a janela avisa, ela *"no podrá ser reactivada automáticamente"* (não poderá ser reativada automaticamente). Se o doador quiser voltar, precisará criar uma nova doação recorrente.

> **Se algo der errado:**
> - Se você vir *"Error al cancelar la suscripción"* (Erro ao cancelar a assinatura), verifique o status. Dependendo de como sua organização está conectada, alguns gateways também não permitem cancelar pela AFRUS.
> - Se nada acontecer ao clicar em "Confirmar" e nenhuma mensagem aparecer, a assinatura não foi cancelada.
>
> Nos dois casos, escreva para o suporte da AFRUS com o ID da assinatura.

> **Atenção:** embora a janela diga que o doador será notificado, o aviso depende do banco emissor dele, que é quem pode informá-lo sobre a reversão. Por isso, é melhor que sua organização avise o doador.

## Como marcar uma assinatura como fraude

> **Importante:** marcar como fraude faz três coisas ao mesmo tempo: a assinatura passa para **Fraude**, some da lista **Suscripciones** e **a pessoa doadora associada é excluída da sua base de Personas (Pessoas)**. Não dá para desfazer.

**Antes de começar:** marcar como fraude só muda o status dentro da AFRUS; não cancela nada no gateway de pagamento. Se o gateway cobra por conta própria (por exemplo Stripe), **cancele a assinatura primeiro** (veja "Como cancelar uma assinatura") para que as cobranças parem.

1. **Selecione as assinaturas.** Em **Suscripciones**, marque a caixa de cada uma. Sem nenhuma marcada, as opções de "Acciones" ficam desativadas.

2. **Escolha a ação.** Clique em "Acciones" e escolha **Marcar como Fraude**.
   ![Menu Acciones com a opção Marcar como Fraude](img/como-marcar-como-fraude-una-suscripcion-02.webp)

3. **Confirme.** Na janela **Marcar como fraude**, clique em "Confirmar". A janela fala em "transacción(es)" (transações): é normal, vale para as assinaturas que você marcou.

Ao terminar, você verá *"Transacciones marcadas como fraude"* (Transações marcadas como fraude) e a tabela será recarregada sem essas assinaturas.

> **Dá para desfazer?** Não. A tela avisa e não há botão para reverter.

> **Atenção:** se você usou **Seleccionar las N subscripciones de la base**, só as linhas da página atual são marcadas, mesmo que a mensagem mencione mais. Marque as assinaturas página por página.

## Como ver o histórico de uma assinatura

O **Historial** (Histórico) reúne tudo o que aconteceu com uma assinatura: cobranças, novas tentativas, mudanças de data ou valor, pausas, envios de links e trocas de forma de pagamento. Use para responder a um doador ou para saber se uma cobrança já foi feita antes de repeti-la.

1. **Abra a assinatura.** Em **Suscripciones**, clique no **ID** da linha.

2. **Vá para "Historial".** No menu lateral do detalhe, escolha **Historial**.
   <!-- captura pendiente: como-ver-el-historial-de-una-suscripcion-01 — sección Historial con las columnas Fecha, Evento, Gateway, Código, Decisión y Por -->

3. **Leia os eventos.** Cada linha mostra a **Fecha** (Data), o **Evento**, o **Gateway**, o **Código** e a **Decisión** (Decisão) do gateway quando houver, e **Por** quem foi feito: *Usuario de la organización* (Usuário da organização), *Equipo Afrus* (Equipe Afrus), *API* ou *Sistema*.

Alguns eventos que você verá com frequência:

| Evento | O que significa |
|---|---|
| *Intento de cobro* / *Cobro exitoso* / *Cobro rechazado* (Tentativa de cobrança / Cobrança bem-sucedida / Cobrança recusada) | Uma tentativa de cobrança e o resultado |
| *Reintento programado* (Nova tentativa agendada) | O motor vai tentar a cobrança de novo |
| *Próximo cobro programado* | A data da próxima cobrança já está definida |
| *Fecha de cobro modificada* / *Monto modificado* (Data de cobrança alterada / Valor alterado) | Alguém mudou a data ou o valor |
| *Suscripción suspendida* / *Suscripción reanudada* (Assinatura suspensa / retomada) | Começou ou terminou uma pausa |
| *Pasó a Churn* (Passou a Churn) | A assinatura não pode mais ser cobrada |
| *Enlace de tarjeta enviado al donante* / *El donante actualizó la tarjeta* (Link do cartão enviado / Doador atualizou o cartão) | Envio do link do cartão e o resultado |
| *Boleto emitido* / *Boleto vencido* | Boleto gerado para uma cobrança |
| *Link de pago enviado* (Link de pagamento enviado) | Foi enviado um link de pagamento para o mês |
| *Monto especial definido* / *Monto especial cobrado* (Valor especial definido / cobrado) | Valor especial para uma cobrança |
| *Mes saldado manualmente* (Mês baixado manualmente) | O mês foi dado como pago por outra via |

Se a assinatura não tiver eventos, você verá *"No hay eventos registrados"* (Nenhum evento registrado).

> **Atenção:** o **Historial** (eventos) não é o mesmo que a tabela **Historico** (cobranças). No **Historico** você vê cada cobrança e gera um boleto a partir dela.

---

# Indicadores e relatórios

## Como ler os indicadores de assinaturas

Acima da lista de **Suscripciones** há dois blocos:

- **Indicadores globales** (Indicadores globais): o total de **Suscripciones Activas** (Assinaturas ativas) da sua organização, o **MRR** (receita mensal recorrente, com 2 casas decimais) e o **ARR** (o MRR vezes 12). Não dependem das datas escolhidas.
- **Indicadores** *durante el periodo seleccionado* (durante o período selecionado): o **Total de suscripciones** (Total de assinaturas) criadas no período, em qualquer status, e seis cartões que somam esse total. Cada cartão mostra quantas são e a soma dos valores na moeda da sua organização.

| Cartão | O que conta |
|---|---|
| **Activas** (Ativas) | São cobradas normalmente. As em lapsed (com uma parcela não paga) continuam contando aqui |
| **Pendientes** (Pendentes) | Esperam a primeira cobrança, a confirmação do doador (por exemplo, Pix) ou uma revisão |
| **Rechazadas** (Recusadas) | A cobrança foi recusada ou falhou |
| **Canceladas** | Canceladas pelo doador ou pela organização |
| **Churn** | Não podem mais ser cobradas; só voltam se o doador trocar a forma de pagamento |
| **Otros** (Outros) | Suspensas (em pausa), reembolsadas, marcadas como fraude e outros status pouco frequentes |

Passe o mouse por cima de cada cartão para ver a explicação.
<!-- captura pendiente: indicadores-de-suscripciones-01 — bloques Indicadores globales e Indicadores con Total de suscripciones y las seis tarjetas -->

> **Atenção:** o **Total de suscripciones** é o mesmo número de **Creadas** (Criadas) no **Informe de suscripciones** para o mesmo período.

## Como usar o Relatório de assinaturas

O relatório mostra as assinaturas criadas, perdidas e recusadas no período, e a foto de hoje, com um gráfico dos últimos 12 meses.

1. **Abra o relatório.** Em **Suscripciones**, clique em "Informe de suscripciones" (Relatório de assinaturas), no alto à direita.

2. **Escolha o período.** Use a barra de datas, como na lista.

3. **Leia os cartões.** O relatório tem dois tipos de cartões:
   - **En el período** (No período; mudam com as datas): **Creadas** (Criadas: todas as criadas no período, estejam como estiverem hoje), **Perdidas** (canceladas ou que passaram a churn no período, mesmo que criadas antes) e **Rechazadas** (Recusadas: criadas no período, cuja primeira cobrança falhou e nunca foi recuperada).
   - **Hoy** (Hoje; a foto atual, não muda com o período): **Lapsed**, **En churn** (Em churn) e **Suspendidas** (Suspensas).

   Passe o mouse por cima de cada cartão para ver a explicação. Abaixo, **Creadas en el período: cómo están hoy** (Criadas no período: como estão hoje) usa os mesmos grupos dos cartões da lista.

4. **Abra a lista de um cartão.** Clique num cartão para ver as assinaturas (e-mail, nome, valor, status, gateway e data de criação).

5. **Veja a evolução.** Em **Evolución mensual — últimos 12 meses** (Evolução mensal — últimos 12 meses), clique num ponto para ver esse mês nos cartões.
   <!-- captura pendiente: como-usar-el-informe-de-suscripciones-01 — Informe de suscripciones con las tarjetas En el período y Hoy y el gráfico Evolución mensual — últimos 12 meses -->

> **Atenção:**
> - **Lapsed**, **En churn** e **Suspendidas** só estão disponíveis na data de hoje: o gráfico não tem histórico mensal desses status.
> - Se uma assinatura perdida não tem registro de cancelamento, ela é datada pela última modificação, então essa data é aproximada. O relatório indica quantas estão nesse caso.

## Como ver quanto você recupera das cobranças com falha

A tela **Recuperación de cobros fallidos** (Recuperação de cobranças com falha) acompanha cada ciclo de cobrança com pelo menos uma tentativa com falha e mostra como terminou: recuperado, cancelado, perdido ou em andamento. Ajuda você a saber se as novas tentativas e as trocas de cartão estão funcionando.

**Antes de começar:** inclui apenas assinaturas cobradas pelo motor da AFRUS. Se a sua organização não cobra com ele, você verá que não há dados de recuperação.

1. **Abra a visão.** Em **Suscripciones**, clique em "Recuperación" (Recuperação).

2. **Escolha o período.** Em **Primer fallo en** (Primeira falha em), escolha **Últimos 3 meses**, **Últimos 6 meses** ou **Últimos 12 meses**.

3. **Leia os indicadores.** Você verá **Ciclos con fallo** (Ciclos com falha), **Tasa de recuperación** (Taxa de recuperação), **Monto recuperado** (Valor recuperado) e **En curso** (Em andamento). Passe o mouse por cima para ver como cada um é calculado. Se for a primeira vez, abra **¿Qué es esta vista?** (O que é esta visão?) para ler a explicação e onde agir.
   <!-- captura pendiente: como-ver-la-recuperacion-de-cobros-fallidos-01 — vista Recuperación de cobros fallidos con Primer fallo en, los cuatro indicadores y el gráfico Resultado por mes del primer fallo -->

4. **Confira o detalhe.** O gráfico **Resultado por mes del primer fallo** (Resultado por mês da primeira falha) — você pode clicar em "Ver como tabla" (Ver como tabela) ou "Ver como gráfico" — e as tabelas **Por pasarela de pago** (Por gateway de pagamento) e **Por motivo de rechazo** (Por motivo de recusa) mostram cada ciclo pelo resultado: *Recuperado por reintento* (Recuperado por nova tentativa), *Recuperado por cambio de medio de pago* (Recuperado por troca de forma de pagamento), *Recuperado por otro medio* (Recuperado por outro meio), *Cancelado*, *Perdido* ou *En curso* (Em andamento).

5. **Aja sobre as assinaturas.** Clique numa linha, num número ou numa barra. Abre a janela **Ciclos con fallo** (Ciclos com falha) com a assinatura, o doador, a primeira recusa, o motivo, o gateway, o resultado e o valor com falha. Clique numa assinatura para abri-la numa nova aba e gerenciá-la: tentar de novo a cobrança, enviar o link do cartão, alterar a forma de pagamento ou cancelá-la.
   <!-- captura pendiente: como-ver-la-recuperacion-de-cobros-fallidos-02 — ventana Ciclos con fallo con las columnas Suscripción, Donante, Primer rechazo, Motivo de rechazo, Pasarela, Resultado y Monto fallido -->

> **Atenção:** os meses recentes ainda podem mudar: um ciclo é reclassificado se depois for cobrado ou cancelado.

## Como usar o risco de churn

Toda semana a AFRUS calcula um nível de risco de cancelamento para as suas assinaturas, para você agir antes de perder o doador. É calculado toda segunda-feira por regras: cobranças com falha, valor reduzido, suspensões, captação presencial recente, e-mails não abertos e cartão a vencer.

1. **Veja a coluna "Riesgo" (Risco).** Na lista de **Suscripciones**, a coluna **Riesgo** mostra **Alto**, **Medio** (Médio) ou **Bajo** (Baixo), ou **Sin puntaje** (Sem pontuação) se ainda não tiver. Você pode ordenar a lista por essa coluna.

2. **Filtre as assinaturas em risco.** Use os filtros **Nivel de riesgo** (Nível de risco) e **Motivo de riesgo** (Motivo de risco) — por exemplo, **Cobros fallidos** (Cobranças com falha), **Monto rebajado** (Valor reduzido), **Suspendida o reanudada** (Suspensa ou retomada), **Captación cara a cara reciente** (Captação presencial recente), **No abre emails** (Não abre e-mails) ou **Tarjeta por vencer** (Cartão a vencer).

3. **Confira o motivo no detalhe.** Abra a assinatura: o cartão **Riesgo de abandono** (Risco de cancelamento) mostra os pontos da semana, os sinais detectados (por exemplo, quando o cartão vence) e as **Semanas anteriores**.
   <!-- captura pendiente: como-usar-el-riesgo-de-churn-01 — tarjeta Riesgo de abandono en el detalle de una suscripción con puntos, señales y Semanas anteriores -->

4. **Aja.** Conforme o motivo, por exemplo: envie o link do cartão se o cartão está para vencer, ou entre em contato com o doador se ele parou de abrir seus e-mails.

> **Atenção:** a coluna e os filtros aparecem quando a sua organização já tem pontuações calculadas. Uma assinatura nova pode mostrar *"Todavía no tiene puntaje."* (Ainda não tem pontuação.)

## O que mostram os KPIs de doadores mensais

A tela **KPIs de donantes mensuales** (KPIs de doadores mensais) mostra o churn, a retenção e o valor do ciclo de vida dos seus doadores mensais, ao lado de uma referência de mercado quando existe uma comparável. Abra em **Suscripciones** com o botão "KPIs de donantes mensuales" e escolha o **Período**: **Últimos 12 meses**, **Últimos 24 meses** ou **Últimos 36 meses**.

- **Indicadores principais:** **Churn mensual, primer año** (Churn mensal, primeiro ano), **Churn mensual, todos los donantes** (Churn mensal, todos os doadores), **Perdidos por problemas de pago** (Perdidos por problemas de pagamento) e **Vida media (meses)** (Tempo médio de vida, meses).
- **Retención por meses desde el alta** (Retenção por meses desde a adesão) e **Retención por mes de alta** (Retenção por mês de adesão): que proporção dos seus doadores continua doando N meses depois de começar.
- **Churn mensual** (Churn mensal): ativos no início de cada mês, perdidos e a taxa resultante.
- **Por qué se perdieron donantes** (Por que doadores foram perdidos): cancelada pelo doador ou pela organização, problemas de pagamento ou sem classificação.
- **Valor de vida de los donantes perdidos** (Valor do ciclo de vida dos doadores perdidos), **Retención por canal (fuente UTM)** (Retenção por canal, fonte UTM) e **Retención por medio de pago** (Retenção por meio de pagamento).

Abra **¿Qué es esta vista?** (O que é esta visão?) para ler como cada número é calculado e onde agir. Cada tabela e gráfico tem uma explicação ao passar o mouse.
<!-- captura pendiente: kpis-de-donantes-mensuales-01 — pantalla KPIs de donantes mensuales con Período, los cuatro indicadores y la curva de retención con la referencia -->

> **Atenção:**
> - A única referência externa é a curva de retenção da M+R, de programas dos EUA. Não há referência publicada para a América Latina; os demais números são comparados com o seu próprio histórico.
> - O "churn" desta tela é uma taxa de doadores perdidos (assinaturas canceladas ou em churn). Não é o mesmo que o status **Churn** de uma assinatura.

---

## De quanto em quanto tempo as recorrências são cobradas

Depende do gateway de pagamento de cada assinatura:

| Caso | Quem decide a data | O que sabemos |
|---|---|---|
| Gateways que cobram por conta própria (Stripe, PayU, Pagar.me) | O gateway | O gateway decide quando cobra, não a AFRUS |
| Recurrent Payments | O gateway | O dia da cobrança depende do dia em que o doador pagou e vai sendo antecipado, até possivelmente chegar ao primeiro dia do mês |
| Assinaturas cobradas pelo motor da AFRUS | A AFRUS | Você pode escolher o dia de cobrança com "Modificar" (veja "Como mudar a data de cobrança") |

Além disso, em **Configuración > Pagos > Servicio de recurrencia** (Configuração > Pagamentos > Serviço de recorrência; tela **Configuración del Motor de Recurrencia**) sua organização escolhe o **Modo mejorado** (Modo aprimorado: Standard, Charities ou Manual), o **Modo de reintento** (Modo de nova tentativa) e quantos ciclos seguidos podem falhar antes de uma assinatura passar para **Churn**. A tela informa: *"Los cambios se aplicarán a los próximos ciclos de cobro."* (As mudanças serão aplicadas aos próximos ciclos de cobrança.) No modo **Manual**, o motor não cria nem tenta de novo cobranças: alguém da sua organização cria a cobrança de cada mês (veja "Como cobrar o mês de uma assinatura no modo manual"). Mais detalhes no [guia de Serviço de recorrência](../configuracion/servicio-de-recurrencia-guide.pt.md).

**Frequências.** A periodicidade não é mais configurada no Serviço de recorrência: cada assinatura é cobrada com a frequência que o doador escolheu no formulário (mensal, trimestral, semestral ou anual). As trimestrais, semestrais e anuais são cobradas no mesmo dia a cada 3, 6 ou 12 meses; se esse dia não existir no mês, usa-se o último dia do mês. Se uma cobrança falhar, as novas tentativas ficam dentro desse ciclo.

> **Novas tentativas e churn:**
> - **Recurrent Payments:** são feitas de 7 a 10 tentativas de cobrança por mês, e a cobrança é mensal, sem limite, até que sua organização cancele a assinatura.
> - **Assinaturas cobradas pelo motor da AFRUS:** por padrão, são feitas até 4 novas tentativas em cada ciclo de cobrança (sem contar a cobrança original). Se o ciclo termina sem uma cobrança bem-sucedida, o mês fica sem pagamento (a assinatura aparece como **Lapsed**) e o motor segue para o ciclo seguinte. Se 12 ciclos seguidos falharem (valor padrão; sua organização pode escolher de 1 a 36), a assinatura passa para **Churn**: não é mais cobrada e só volta se o doador trocar a forma de pagamento. Uma cobrança bem-sucedida reinicia a contagem. Você pode ajustar as novas tentativas e os ciclos em **Configuración > Pagos > Servicio de recurrencia**.
> - A passagem automática para **Churn** depende de estar ativada para a sua organização; enquanto não estiver, a AFRUS não muda o status da assinatura. Em caso de dúvida, consulte o seu CSM.

## Status de uma assinatura

| Status (coluna **Estado**) | O que significa |
|---|---|
| **Activa** (Ativo) | É cobrada normalmente. Se tem uma parcela não paga, você também verá a marca **Lapsed** |
| **Pendiente** (Pendente) | Espera a primeira cobrança, a confirmação do doador (por exemplo, Pix) ou uma revisão. Qualquer status que a tela não reconhece também aparece assim |
| **Rechazado** (Recusado) | A cobrança foi recusada ou falhou |
| **Bloqueado** | Ao passar o mouse: *"Detenido por las reglas de seguridad o rechazado manualmente; no se intentó el cobro."* (Interrompido pelas regras de segurança ou recusado manualmente; a cobrança não foi tentada.) |
| **Cancelada** (Cancelado) | Cancelada pelo doador ou pela organização |
| **Prenotificada** (Pré-notificada) | Espera a aceitação do pagador; não pode ser modificada |
| **Pendiente de confirmación** (Pendente de confirmação) | Espera uma confirmação antes da cobrança |
| **Revisión pendiente** (Revisão pendente) | Há dados do pagador a corrigir (veja abaixo) |
| **Suspendida** (Suspensa) | Em pausa (veja "Como pausar uma doação") |
| **Expirada** (Expirado) | Expirada ou caducada |
| **Churn** | Não pode mais ser cobrada; só volta se o doador trocar a forma de pagamento (veja "Como enviar ao doador o link para atualizar o cartão") |
| **Fraude** | Marcada como fraude; não aparece na lista |

**Lapsed** não é um status, e sim uma marca: você a vê no filtro **Lapsed** e na seção **Status & stats** do detalhe das assinaturas ativas com pelo menos uma parcela não paga. Ela sai de lapsed com a próxima cobrança bem-sucedida.

**Revisión pendiente:** ao lado do status aparece um lápis. Clique nele, preencha **Número de documento**, **Tipo de documento**, **Número de cuenta** (Número da conta), **Banco**, **Tipo de cuenta** (Tipo de conta) e **Monto** (Valor) em **Editar datos del pagador** (Editar dados do pagador) e clique em "Guardar y reenviar" (Salvar e reenviar). Você verá *"Datos del pagador actualizados y reenvío iniciado"* (Dados do pagador atualizados e reenvio iniciado).

## Perguntas frequentes

**Por que não encontro uma assinatura que sei que existe?**
Verifique o período: ele filtra pela data de criação da assinatura. Tente **ALL**. Lembre também que assinaturas em **Fraude** não aparecem na lista.

**Onde vejo as cobranças de cada mês?**
Em **Transacciones**, ou na tabela **Historico** do detalhe da assinatura.

**Qual é a diferença entre Historial e Historico?**
O **Historico** é a tabela de cobranças da assinatura (e de onde você gera um boleto). O **Historial** é a lista de tudo o que aconteceu: cobranças, novas tentativas, mudanças, pausas e envios de links.

**Por que minha assinatura está em Churn e como recuperá-la?**
Ela passou para **Churn** porque não pode mais ser cobrada, por exemplo depois de muitos ciclos seguidos sem cobrança. Só volta se o doador trocar a forma de pagamento: envie o link do cartão (veja "Como enviar ao doador o link para atualizar o cartão") ou altere a forma de pagamento.

**O link do cartão vence?**
Sim. Vence em 72 horas e serve para uma única atualização. Cada link novo, enviado ou copiado, anula o anterior.

**Posso mandar o link do cartão pelo WhatsApp?**
Sim. Use "Copiar enlace de tarjeta" (Copiar link do cartão) e depois "Abrir en WhatsApp" (Abrir no WhatsApp), ou cole o link na conversa. A AFRUS só o envia diretamente por e-mail.

**Posso mudar o valor de um único mês?**
Sim. Use "Monto del próximo cobro" (Valor da próxima cobrança) no detalhe, ou "Montos especiales" (Valores especiais) para muitas assinaturas de uma vez. Depois dessa cobrança, volta o valor habitual.

**Posso cancelar no fim do período?**
Não. O cancelamento pela AFRUS é sempre imediato.

**Posso reativar uma assinatura cancelada?**
Não. O doador precisará criar uma nova doação recorrente. Se o doador só quer parar por alguns meses, pause a doação (veja "Como pausar uma doação").

**Por que não vejo o botão para tentar de novo uma cobrança?**
Ele fica no detalhe da assinatura, não no da pessoa. Se estiver cinza, passe o mouse por cima para ver o motivo.

**Posso enviar os boletos de vários doadores de uma vez?**
Não. Cada boleto é gerado a partir da sua própria assinatura.

**Como sei se um mês já tem boleto?**
No menu da linha do **Historico**, em vez de **Generar boleto** aparece a opção para ver o boleto. Não crie outro.

---

> **[Voltar ao índice da seção](./README.md)** · **[Voltar ao índice geral](../README.md)**

*Última atualização: 2026-12-21*
