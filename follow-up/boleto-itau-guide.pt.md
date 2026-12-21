# Guia do Boleto Itaú

Depois de ler este guia, você vai saber o que é o **Boleto Itaú**, como gerar boletos em lote, como ler o painel de resultados e como recuperar os boletos que foram pagos sem doação ou que ficaram sem arquivo remessa.

*Módulo: Follow up · Menu: **Follow up > Boleto Itaú** (também em **Trackers > Boletos Itaú**) · Público: equipes de captação e financeiro de organizações no Brasil*

> **Sobre os nomes de tela neste guia:** botões, campos e menus estão escritos exatamente como aparecem na versão em espanhol do console, com o nome do console em português entre parênteses quando ajuda.

---

## O que é o Boleto Itaú

**O Boleto Itaú é o painel onde você gera e acompanha os lotes de boletos bancários do Itaú: quantos chegam ao banco, quantos são registrados e quantos são pagos.**

Cada lote prepara um boleto por pessoa, em reais (BRL), e gera o arquivo remessa que é enviado ao banco. Quando o banco devolve a resposta e você a carrega em **Follow up > Importaciones - itaú** (Follow up > Importações - itaú), o painel mostra o que aconteceu com cada boleto: se o banco registrou, rejeitou, baixou ou se foi pago.

A tela se chama **Procesos de generación de boleto** (Processos de geração de boleto) e é a mesma em **Follow up > Boleto Itaú** e em **Trackers > Boletos Itaú**.

> **Importante:** gerar boletos só está disponível para organizações com país Brasil. O menu aparece em todas as organizações, mas a opção de gerar só aparece nas do Brasil.

## Para que serve

- **Gerar boletos em lote** para um segmento ou um grupo de pessoas, com vencimento comum. A partir de Segmentos, cada pessoa paga o próprio valor, se tiver.
- **Obter o arquivo remessa** de cada lote para enviar ao banco.
- **Medir a eficácia da cobrança** com indicadores, um funil da geração ao pagamento e gráficos por mês ou semana, para o período que você escolher.
- **Recuperar boletos com problemas**: registrar a doação de boletos pagos que não viraram doação e gerar de novo a remessa de boletos que não chegaram ao banco.
- **Revisar cada lote boleto a boleto**: em que etapa está cada um e por quê, com exportação em CSV.

## Antes de começar

- **Sua organização precisa ser do Brasil.**
- **Cada pessoa precisa de CEP, tipo de documento, número de documento e endereço.** Se faltar algum, o boleto dela fica como **No emitido** (Não emitido). Confira isso no segmento antes de gerar.
- **Tenha o segmento pronto** com as pessoas para quem quer enviar boletos, em **Data > Segmentos > Básico**.
- **Se as suas pessoas têm um valor próprio** (por exemplo, importado com os dados delas), ao gerar a partir de Segmentos cada uma paga o seu.
- **Algumas ações exigem a permissão bancária.** Baixar o arquivo remessa, exportar CSV, registrar doações, gerar (ou gerar de novo) a remessa e corrigir os dados de uma pessoa neste painel só estão disponíveis para usuários com a permissão para operações bancárias de transações. Sem ela, você verá *"Solo los usuarios con el permiso bancario pueden exportar o actuar sobre estos boletos."* (Só usuários com a permissão bancária podem exportar ou agir sobre estes boletos.) Se precisar, peça a um administrador da sua organização.

---

# Passo a passo

## Como funciona e como os boletos são gerados

O caminho completo tem quatro momentos:

1. **Você gera o lote** na AFRUS (passos abaixo).
2. **Você baixa o arquivo remessa** e envia ao banco Itaú. Esse envio é feito fora da AFRUS.
3. **O banco entrega um arquivo de retorno** com o resultado de cada boleto.
4. **Você carrega esse arquivo** em **Follow up > Importaciones - itaú** (Follow up > Importações - itaú): a AFRUS registra as doações pagas e atualiza o painel (veja o [guia de Importações - itaú](./importaciones-itau-guide.pt.md)).

> **Importante:** este arquivo não é o boleto Pagar.me. Aqui a AFRUS prepara o arquivo para o banco, e é o banco que emite os boletos ao processá-lo. Os boletos Pagar.me de um segmento são acompanhados em **Trackers > Boletos Pagar.me** (veja o [guia de Pix e boletos Pagar.me](../trackers/pix-y-boletos-guide.pt.md)).

### Parte 1 — Gerar o lote

1. **Abra o Boleto Itaú.** Entre em **Follow up > Boleto Itaú** (ou **Trackers > Boletos Itaú**) e clique em "Crear Boleto Remessa" (Criar Boleto Remessa). Você vai para **Segmentos** (também pode ir direto a **Data > Segmentos > Básico**).

   ![Tela Processos de geração de boleto com o botão Criar Boleto Remessa](img/boleto-itau-01.webp)
   <!-- captura desactualizada: muestra la lista anterior (Resultados generales y columnas ID de usuario, Total de leads); la pantalla ahora es un tablero con Totales históricos, En el período, indicadores, gráficos y la tabla Lotes. Retomar en la cuenta demo. -->

2. **Escolha o segmento.** Selecione o segmento e abra **Acciones** (Ações) > **Archivo de remesa bancaria (CNAB)** (Arquivo de remessa bancária (CNAB)). Também é possível fazer isso em **Personas** (Pessoas): selecione as pessoas e use a mesma opção em **Acciones**. O passo a passo do arquivo está em [Como gerar o arquivo de remessa bancária (CNAB)](../data/segmentos-basico-guide.pt.md#como-gerar-o-arquivo-de-remessa-bancária-cnab).

   <!-- captura pendiente: boleto-itau-02 — menú Acciones de Segmentos con la opción Archivo de remesa bancaria (CNAB) (Data > Segmentos > Básico) -->

3. **Defina valor e vencimento.** Na janela **Archivo de remesa bancaria (CNAB)**:
   - **A partir de Segmentos**, preencha **Monto para quien no tenga uno propio (BRL)** (Valor para quem não tiver um próprio (BRL)): cada pessoa paga o próprio valor, se tiver, e este valor é cobrado de quem não tiver (mínimo R$ 2,99).
   - **A partir de Personas**, preencha **Monto (BRL)** (Valor (BRL)) (mínimo 2.99 BRL): é o mesmo para todos os boletos do lote.
   - Nos dois casos, escolha a **Fecha de vencimiento** (Data de vencimento) (precisa ser posterior a hoje; por padrão, daqui a 3 meses).

   <!-- captura pendiente: boleto-itau-03 — diálogo Archivo de remesa bancaria (CNAB) abierto desde Segmentos, con Monto para quien no tenga uno propio (BRL) y Fecha de vencimiento -->

4. **Crie o arquivo.** Clique em "Crear archivo de remessa" (Criar arquivo de remessa).

Você verá *"El archivo de Remessa se está generando. En unos minutos podrás descargar el archivo."* (O arquivo de Remessa está sendo gerado. Em alguns minutos você poderá baixar o arquivo.) com o botão "Ver procesos" (Ver processos), que leva ao painel. O lote novo aparece na tabela **Lotes**.

### Parte 2 — Baixar o arquivo remessa

5. **Espere o lote terminar.** Na tabela **Lotes** você verá o lote com o **Estado** (Status). A tela não se atualiza sozinha: recarregue para ver o andamento.

6. **Baixe o arquivo.** Quando o lote tiver arquivo, abra o menu de três pontos da linha e escolha "Descargar" (Baixar). Esse é o arquivo que você envia ao banco. A opção só aparece se o lote tiver arquivo e você tiver a permissão bancária.

   <!-- captura pendiente: boleto-itau-06 — tabla Lotes con el menú de tres puntos abierto (Ver detalle por lead, Descargar) -->

## Como ler o painel

Ao abrir **Follow up > Boleto Itaú** você vê, de cima para baixo:

1. **Totales históricos** (Totais históricos). Seis números de todos os seus lotes desde o início: **Boletos generados** (Boletos gerados), **En archivo remessa** (No arquivo remessa), **Tasa de pago** (Taxa de pagamento), **Recaudado** (Arrecadado), **Tasa de registro** (Taxa de registro) e **Sin respuesta a 30 días** (Sem resposta após 30 dias). Eles têm a etiqueta **No dependen del filtro de fechas** (Não dependem do filtro de datas).

   <!-- captura pendiente: como-leer-el-tablero-de-boletos-itau-01 — tablero completo: Totales históricos, En el período con el filtro Período y las alertas (Follow up > Boleto Itaú) -->

2. **En el período** (No período). Tudo o que vem depois é calculado só com os lotes criados no período escolhido. Por padrão, **Últimos 90 días** (Últimos 90 dias).

3. **Mude o período se precisar.** Em **Período** escolha **Últimos 30 días** (Últimos 30 dias), **Últimos 90 días** (Últimos 90 dias), **Este mes** (Este mês), **Mes anterior** (Mês anterior), **Este año** (Este ano), **Todo** (Tudo) ou **Personalizado** (preencha **Desde** (De) e **Hasta** (Até) e clique em "Aplicar"). O período fica salvo no endereço da página, então você pode compartilhar o link com a sua equipe.

   <!-- captura pendiente: como-leer-el-tablero-de-boletos-itau-03 — filtro Período abierto con sus opciones y Personalizado (Desde / Hasta / Aplicar) -->

4. **Confira os alertas.** Se houver boletos que precisam de atenção, você verá avisos como *"N boletos pagados sin donación en Afrus"* (N boletos pagos sem doação na Afrus) ou *"N boletos válidos sin archivo remessa"* (N boletos válidos sem arquivo remessa), cada um com o botão "Revisar" (veja as duas seções seguintes).

5. **Leia os indicadores.** Oito cartões, cada um com a sua ajuda (veja a tabela **Indicadores** mais abaixo).

   <!-- captura pendiente: como-leer-el-tablero-de-boletos-itau-05 — las ocho tarjetas de indicadores del período -->

6. **Acompanhe o funil.** **De la generación al pago** (Da geração ao pagamento) mostra quantos boletos passam de **Generados** (Gerados) a **En archivo remessa** (No arquivo remessa), **Con respuesta del banco** (Com resposta do banco), **Aceptados por el banco** (Aceitos pelo banco) e **Pagados en el banco** (Pagos no banco), com a porcentagem de cada etapa. **Qué pasó con los boletos en archivo** (O que aconteceu com os boletos no arquivo) distribui esses boletos por etapa.

7. **Veja a evolução.** **Resultados por creación del lote** (Resultados por criação do lote) agrupa os lotes por "Mes" (Mês) ou "Semana" e mostra quantos boletos deles foram pagos, quando quer que tenham sido pagos. **Pagos por fecha de pago** (Pagamentos por data de pagamento) mostra os pagamentos pela data informada pelo banco, de qualquer lote. Em cada gráfico você alterna **Cantidad** (Quantidade) / **Monto** (Valor) e **Tabla** (Tabela) / **Gráfico**.

8. **Confira os motivos.** **Motivos principales** (Principais motivos) lista por que há boletos não emitidos, rejeitados ou pagos sem registro. Clique em uma linha para abrir a lista desses boletos.

9. **Revise os lotes.** A tabela **Lotes** (filtrada pelo período) mostra o número de cada lote com a data e quem o criou, o **Estado** (Status), quantos **Boletos** estão no arquivo, uma barra de **Resultado**, a porcentagem de **Registrados** e **Pagados** (Pagos), e o **Recaudado** (Arrecadado).

> **Dica:** se **Sin respuesta a 30 días** (Sem resposta após 30 dias) for maior que zero, o cartão mostra um aviso para verificar se o arquivo chegou ao banco. Confirme com o banco que ele recebeu o arquivo remessa desses lotes e entregou o retorno.

## Como registrar a doação de boletos pagos sem doação

Às vezes o banco informa um boleto como pago, mas a AFRUS não consegue registrar a doação, quase sempre porque faltam dados da pessoa, como CEP ou documento. Esses boletos aparecem no alerta *"N boletos pagados sin donación en Afrus"* (N boletos pagos sem doação na Afrus).

1. **Abra a lista.** No alerta de boletos pagos sem doação, clique em "Revisar". Abre o painel **Pagados sin donación** (Pagos sem doação). Você também chega aqui por uma linha de **Motivos principales** (Principais motivos).

   <!-- captura pendiente: como-recuperar-boletos-pagados-sin-donacion-01 — alerta "boletos pagados sin donación en Afrus" con el botón Revisar -->

2. **Filtre se precisar.** Use **Etapas** e **Motivo** para ver só um grupo. Com "Exportar CSV" você baixa a lista.

3. **Corrija os dados da pessoa.** Clique no ícone **Corregir datos del lead** (Corrigir dados do lead) na linha e complete o que faltar: **CEP**, **tipo de documento**, **documento**, **dirección** (endereço) ou **Complemento de la dirección** (Complemento do endereço). Clique em "Guardar" (Salvar). Só os campos alterados são salvos, e a alteração fica no histórico da pessoa.

   <!-- captura pendiente: como-recuperar-boletos-pagados-sin-donacion-03 — diálogo Corregir datos del lead con CEP, tipo de documento, documento y dirección -->

4. **Registre a doação.** Clique em "Registrar donación" (Registrar doação) na linha, ou selecione várias linhas e clique em "Registrar N donaciones" (Registrar N doações).

5. **Confira a confirmação e confirme.** A janela **Registrar donaciones** (Registrar doações) mostra quantos boletos serão registrados e quantos serão ignorados e por quê (por exemplo, *"N ya tienen donación"* (N já têm doação)). Clique em "Registrar N".

   <!-- captura pendiente: como-recuperar-boletos-pagados-sin-donacion-05 — diálogo Registrar donaciones con el resumen de boletos a registrar y saltados -->

Você verá *"Se iniciaron N registros. La lista se actualiza cuando terminan."* (N registros iniciados. A lista é atualizada quando terminarem.) Os boletos registrados passam para a etapa **Cobrado** (Pago).

> **Dá para desfazer?** Não por esta tela: a doação fica registrada. Um boleto que já tem doação nunca recebe uma segunda, então não há risco de duplicar.

## Como gerar de novo a remessa de boletos sem arquivo

Há boletos válidos que não chegaram a um arquivo remessa (porque o lote falhou ou travou) e boletos não emitidos por falta de dados. Você pode enviá-los de novo ao banco em um lote novo.

1. **Abra a lista.** No alerta *"N boletos válidos sin archivo remessa"* (N boletos válidos sem arquivo remessa), clique em "Revisar". Abre o painel **Boletos sin archivo remessa** (Boletos sem arquivo remessa).

   <!-- captura pendiente: como-volver-a-generar-una-remesa-01 — panel Boletos sin archivo remessa con filtros Etapas y Motivo -->

   Também é possível fazer isso no detalhe de um lote, com o botão "Volver a generar remesa" (Gerar remessa de novo) (veja *Como revisar um lote*).

2. **Corrija os dados se precisar.** Para os boletos não emitidos por falta de dados, use o ícone **Corregir datos del lead** (Corrigir dados do lead) e clique em "Guardar" (Salvar).

3. **Escolha os boletos.** Clique em "Generar remesa" (Gerar remessa) em uma linha, ou selecione várias e clique em "Generar remesa para N" (Gerar remessa para N).

4. **Defina o novo vencimento.** Em **Generar una nueva remesa** (Gerar uma nova remessa), escolha o **Nuevo vencimiento** (Novo vencimento) (posterior a hoje). Confira quantos boletos irão em lotes novos e quantos serão ignorados e por quê.

   <!-- captura pendiente: como-volver-a-generar-una-remesa-04 — diálogo Generar una nueva remesa con Nuevo vencimiento y el resumen -->

5. **Confirme.** Clique em "Generar para N" (Gerar para N).

Você verá *"N boletos reenviados en los lotes …."* (N boletos reenviados nos lotes …). Cada lote novo mantém o formulário, a campanha e o valor do original. Quando estiver pronto, baixe e envie ao banco como qualquer outro lote.

> **Dá para desfazer?** Não. Os boletos originais ficam na etapa **Reemitido** e deixam de ser contados: a partir daí contam no lote novo.

## Como revisar um lote

1. **Abra o lote.** Na tabela **Lotes**, clique no número do lote, ou abra o menu de três pontos e escolha "Ver detalle por lead" (Ver detalhes por lead). Abre **Lote de boletos #N**, com o status, a quantidade de pessoas e a data de criação.

   <!-- captura pendiente: como-revisar-un-lote-de-boletos-01 — detalle Lote de boletos con las tarjetas de Qué pasó con cada boleto y Eficacia del lote -->

2. **Veja o que aconteceu com cada boleto.** Em **Qué pasó con cada boleto** (O que aconteceu com cada boleto) há um cartão por etapa, com quantidade e valor. Cada boleto está em uma única etapa (veja a tabela **Etapas de um boleto**).

3. **Confira a eficácia do lote.** **Eficacia del lote** (Eficácia do lote) mostra os mesmos oito indicadores do painel, só para este lote.

4. **Confira os motivos.** A tabela **Motivos** mostra cada **Etapa** com o **Motivo** e a **Cantidad** (Quantidade) de boletos. Quando o motivo vem do banco, você verá o código e a descrição.

5. **Filtre por etapa.** Clique em um cartão ou use **Etapa:** (**Todas** ou uma etapa com a sua contagem). A tabela mostra **Nosso número**, **ID lead** (ID do lead, abre a pessoa), **Nombre** (Nome), **Monto** (Valor), **Etapa**, **Motivo**, **Monto del retorno** (Valor do retorno), **ID donación** (ID da doação, abre a transação) e **Fecha del retorno** (Data do retorno).

   <!-- captura pendiente: como-revisar-un-lote-de-boletos-05 — tabla del lote filtrada por una etapa (Etapa: con pastillas por etapa) -->

6. **Exporte o CSV.** Clique em "Exportar CSV" para o lote inteiro, ou em "Exportar CSV (etapa)" se filtrou uma etapa. Exige a permissão bancária.

7. **Gere a remessa de novo se precisar.** Se o lote tiver boletos sem arquivo, você verá o botão "Volver a generar remesa" (Gerar remessa de novo) (veja a seção anterior).

Se o lote falhou, o detalhe mostra **El lote falló** (O lote falhou) com o motivo, por exemplo, que nenhuma pessoa tinha um valor válido, que ninguém passou na validação (CEP, documento ou endereço) ou que faltam as configurações de boleto da organização. Neste último caso, fale com o suporte da AFRUS.

---

## Indicadores

Aparecem em **En el período** (No período) (só os lotes do período) e em **Eficacia del lote** (Eficácia do lote) (só esse lote). Cada cartão tem a sua ajuda na tela.

| Indicador | O que significa |
|---|---|
| **Boletos generados** (Boletos gerados) | Todos os boletos que os lotes tentaram gerar, válidos ou não. Um boleto reenviado em um lote mais novo é contado só lá |
| **En archivo remessa** (No arquivo remessa) | Boletos que entraram em um arquivo remessa para o banco, com ou sem resposta ainda |
| **Tasa de registro** (Taxa de registro) | Boletos que o banco aceitou (registrados, baixados ou pagos) sobre os boletos no arquivo |
| **Tasa de pago** (Taxa de pagamento) | Boletos pagos no banco (com ou sem doação na AFRUS) sobre os boletos no arquivo |
| **Recaudado** (Arrecadado) | Valor dos boletos pagos, segundo o banco, frente ao valor dos boletos no arquivo |
| **Tasa de rechazo** (Taxa de rejeição) | Boletos que o banco rejeitou sobre os boletos no arquivo |
| **Días hasta el pago** (Dias até o pagamento) | Média de dias desde a criação do lote até a data de pagamento informada pelo banco |
| **Sin respuesta a 30 días** (Sem resposta após 30 dias) | Boletos no arquivo de lotes com mais de 30 dias que ainda não têm resposta do banco |

## Etapas de um boleto

| Etapa | O que significa | O que você pode fazer |
|---|---|---|
| **No emitido** (Não emitido) | Não entrou no arquivo remessa: sem valor, ou a pessoa está sem CEP, documento ou endereço | Corrigir os dados e gerar a remessa de novo |
| **En proceso** (Em processamento) | O lote ainda está gerando o arquivo | Esperar e recarregar a tela |
| **Lote fallido** (Lote com falha) | O boleto era válido, mas o lote falhou antes de gerar o arquivo | Gerar a remessa de novo |
| **Sem retorno** | Está no arquivo remessa, mas a resposta do banco ainda não foi carregada | Carregar o arquivo de retorno em **Follow up > Importaciones - itaú** (Follow up > Importações - itaú) quando o banco entregar |
| **Registrado por el banco** (Registrado pelo banco) | O banco registrou e ainda não foi pago, rejeitado nem baixado | Esperar o pagamento |
| **Rechazado** (Rejeitado) | O banco rejeitou o boleto | Ver o motivo e falar com a pessoa |
| **Dado de baja** (Baixado) | O banco baixou o boleto sem pagamento | Falar com a pessoa |
| **Cobrado** (Pago) | Pago no banco e registrado como doação na AFRUS | Nada |
| **Pagado, no registrado** (Pago, não registrado) | Pago no banco, mas a doação não pôde ser registrada na AFRUS | Corrigir os dados e registrar a doação |
| **Reemitido** | Foi reenviado em um lote mais novo e é contado lá | Acompanhar no lote novo |

## Status de um lote

Na tabela **Lotes** e no detalhe, o status do lote aparece em inglês: `created` (criado), `queued` (na fila), `pending` (em processamento), `succeeded` (concluído com sucesso) e `failed` (falhou). Se o lote falhou, um ícone ao lado do status explica o motivo.

## Com que frequência é atualizado

- **A geração é feita em segundo plano** e leva alguns minutos, segundo a mensagem da tela.
- **A tela não se atualiza sozinha.** Carrega ao abrir e ao mudar o período ou a página.
- **As etapas e os indicadores de cobrança** mudam quando o arquivo de retorno do banco é carregado em **Follow up > Importaciones - itaú** (Follow up > Importações - itaú).
- **O período é contado pela data de criação do lote, em dias UTC.** Um lote criado tarde da noite, no horário do Brasil, pode contar no dia seguinte.

## Perguntas frequentes

**A AFRUS envia o arquivo ao banco?**
Não. Você baixa o arquivo remessa e envia ao banco fora da AFRUS.

**Por que não consigo baixar, exportar nem registrar doações?**
Essas ações exigem a permissão para operações bancárias de transações. Peça a um administrador da sua organização.

**O que significa "Sin respuesta a 30 días" (Sem resposta após 30 dias)?**
São boletos que estão em um arquivo remessa de um lote com mais de 30 dias e que ainda não têm resposta do banco. O mais comum é que o arquivo não tenha chegado ao banco ou que o retorno não tenha sido carregado.

**Por que os "Totales históricos" (Totais históricos) não mudam quando escolho outro período?**
Porque os totais históricos somam todos os seus lotes desde o início. O período só afeta o que está em **En el período** (No período).

**Qual é a diferença para os boletos Pagar.me?**
No Boleto Itaú, a AFRUS prepara o arquivo remessa e é o banco Itaú que emite os boletos. No boleto Pagar.me, o gateway emite cada boleto e entrega a linha digitável e o PDF. Esses são acompanhados em **Trackers > Boletos Pagar.me**.

---

> **[Voltar ao índice da seção](./README.md)** · **[Voltar ao índice geral](../README.md)**

*Última atualização: 2026-12-21*
