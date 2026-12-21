# Guia do Reporte general (Relatório geral)

Com este guia você vai poder ver em uma única tela como está a sua organização: quanto você arrecadou, quantas pessoas novas chegaram, como estão as suas doações mensais e de onde vêm os seus doadores.

*Módulo: Data · Menu: **Data > Reporte general** · Público: direção, equipes de captação e comunicação*

> **Sobre os nomes de tela neste guia:** botões, campos e menus estão escritos exatamente como aparecem na versão em espanhol do console, com a explicação em português quando ajuda.

---

## O que é o Reporte general

**O Reporte general (Relatório geral) é um painel com os números mais importantes da sua organização no período que você escolher.** Ele reúne em um só lugar suas pessoas, suas assinaturas (doações mensais), suas transações e suas comunicações.

Na tela você verá o título **Reportes** (Relatórios) e, embaixo, **Vista general** (Visão geral). Os números são calculados na hora, com os dados mais recentes, toda vez que você abre a tela ou muda o período. Cada indicador explica o que conta quando você passa o mouse por cima.

## Para que serve

- **Ver de relance como você está.** Quanto arrecadou, quantas pessoas novas chegaram e como estão as doações mensais.
- **Saber o que funciona.** Você vê de qual campanha, formulário (widget), UTM ou página vêm suas pessoas, assinaturas e doações.
- **Compartilhar resultados.** Você pode baixar os números em CSV ou em Excel para a sua equipe ou o seu conselho.

---

# Passo a passo

## Como analisar o Reporte general

1. **Abra o relatório.** Acesse **Data > Reporte general**. Ao abrir, você verá o **mês em curso** (por exemplo, se estamos em dezembro, verá dezembro).
   ![Tela Vista general com o seletor Presets e a área Global](img/reporte-general-01.webp)
   <!-- captura desactualizada: el selector debe mostrar el mes en curso al abrir y el botón Descargar ahora abre un menú CSV / Excel -->

2. **Escolha o período.** Use os filtros de cima (explicamos em "Para que servem os filtros Presets, Año e Mes").

3. **Revise as 5 zonas, de cima para baixo.** Cada uma responde a uma pergunta diferente:

| Zona | O que mostra | O que observar |
|---|---|---|
| **01 Global** | Quantas pessoas novas chegaram e em que status estão hoje | O funil **Leads**, **Donantes** (Doadores) e **Donantes recurrentes** (Doadores recorrentes): a porcentagem é a parte das pessoas novas que está em cada etapa |
| **02 Suscripciones** (Assinaturas) | Como estão suas doações mensais | **Activas** (Ativas, com o valor mensal), **Promedio** (Média), **MRR** e **ARR**; **Pendientes** (Pendentes), **Rechazadas** (Recusadas), **Canceladas**, **Tareas totales** (Tarefas totais) e **Tareas abiertas** (Tarefas abertas); e **Conversión de suscripciones** (Conversão de assinaturas) |
| **03 Transacciones** (Transações) | Quanto você arrecadou | **Ingresos totales** (Receita total); as **Confirmadas** (**Total únicas**, **Primer cargo** / Primeira cobrança, **Cargos suscripciones** / Cobranças de assinaturas), as **Otras** (Outras: **Total pendientes** / Total pendentes, **Total rechazadas** / Total recusadas, **Cargos rechazados** / Cobranças recusadas, **Total reembolsadas**) e as **Promedios** (Médias: **Promedio · todo** / Média · todas, **Promedio · únicas** / Média · únicas, **Promedio · cargos** / Média · cobranças) |
| **04 Personas** (Pessoas) | Quantos contatos novos você tem | **Personas nuevas** (Pessoas novas), **Leads**, **Donantes** e **Donantes recurrentes** |
| **05 Comunicaciones** (Comunicações) | Quanto você se comunicou | **Emails enviados** (E-mails enviados) e **Mensajes WhatsApp enviados** (Mensagens de WhatsApp enviadas) |

   ![Áreas Suscripciones e Transacciones com seus indicadores](img/reporte-general-03.webp)

4. **Veja de onde vêm.** As tabelas "por origem" (**Nuevas suscripciones por origen**, **Transacciones por origen** e **Nuevos leads por origen**) separam os resultados em blocos, um embaixo do outro: **Por campaña** (Por campanha), **Por widget**, **Por UTM campaign**, **Por UTM medium**, **Por UTM source** e **Por URL de landing**. Cada tabela aparece fechada: clique no título para abri-la. Cada tabela tem seu próprio botão "Descargar" (Baixar). Assim você sabe qual campanha ou qual formulário traz mais doadores.
   ![Tabela Transacciones por origen aberta, com Por campaña e Por widget](img/reporte-general-04.webp)

5. **Passe o mouse por um indicador para ver o que ele conta.** Os indicadores de Assinaturas e Comunicações, o funil e as tabelas por origem trazem a sua explicação (nas tabelas, ao lado do título). Resumimos em "O que significa cada indicador".
   <!-- captura pendiente: reporte-general-05 — explicación abierta al pasar el ratón por el indicador Activas (o por el título del embudo) -->

**Algumas dicas para ler bem:**

- **Total rechazadas** (Total recusadas) conta só as doações únicas recusadas. As cobranças mensais recusadas ficam em **Cargos rechazados** (Cobranças recusadas).
- As porcentagens do funil não são taxas de conversão: são a parte das pessoas novas que está em cada etapa.
- Os valores estão na moeda da sua organização.
- **ARR** é uma projeção (o MRR multiplicado por 12), não dinheiro recebido.

## O que significa cada indicador

Estas são as explicações que você vê ao passar o mouse por cada indicador. Quase todas se referem ao que foi **criado ou captado no período escolhido**.

**Zona 01 Global (funil Personas):**

| Indicador | O que conta |
|---|---|
| Funil **Personas** (Pessoas) | As pessoas captadas no período, agrupadas pelo status atual. Cada pessoa está no máximo em uma etapa. Pessoas abandonadas e descartadas contam no total, mas não aparecem em nenhuma etapa. Embaixo você verá *"Nota: adquisición en el período seleccionado"* (Nota: aquisição no período selecionado) |
| **Leads** | Pessoas novas do período que não são doadoras nem doadoras recorrentes (status Lead, sem status, ou outro status como comprador, bloqueado ou rejeitado) |
| **Donantes** (Doadores) | Pessoas novas do período cujo status atual é Doador: fizeram uma doação única |
| **Donantes recurrentes** (Doadores recorrentes) | Pessoas novas do período cujo status atual é Doador recorrente. Conta pessoas, não assinaturas. Quem foi captado antes do período não conta aqui, mesmo que tenha iniciado uma assinatura agora |

**Zona 02 Suscripciones (Assinaturas):**

| Indicador | O que conta |
|---|---|
| **Activas** (Ativas) | As assinaturas criadas no período que estão ativas hoje, inclusive as de doadores antigos. Conta assinaturas, não pessoas: uma pessoa com duas assinaturas conta duas vezes |
| **Promedio** (Média) | O valor mensal médio dessas assinaturas ativas |
| **MRR** | Receita Recorrente Mensal: o valor mensal total dessas assinaturas ativas |
| **ARR** | Receita Recorrente Anual: o MRR projetado em 12 meses. É uma projeção, não dinheiro já arrecadado |
| **Pendientes** (Pendentes) | Assinaturas criadas no período que ainda aguardam o primeiro pagamento (pendente ou pré-notificação) |
| **Rechazadas** (Recusadas) | Assinaturas criadas no período cujo estado atual é recusada |
| **Canceladas** | Assinaturas criadas no período que estão canceladas hoje |
| **Tareas totales** (Tarefas totais) | Todas as tarefas vinculadas a uma assinatura criadas no período, abertas ou fechadas |
| **Tareas abiertas** (Tarefas abertas) | As tarefas vinculadas a uma assinatura criadas no período que continuam abertas |
| **Conversión de suscripciones** (Conversão de assinaturas) | A porcentagem das assinaturas criadas no período que tiveram ao menos uma cobrança aprovada |

**Zona 03 Transacciones (Transações):** mostra a **Ingresos totales** (Receita total) e, para o período escolhido, as **Confirmadas** (**Total únicas**, **Primer cargo** e **Cargos suscripciones**), as **Otras** (Outras: **Total pendientes**, **Total rechazadas**, **Cargos rechazados** e **Total reembolsadas**) e as **Promedios** (Médias: **Promedio · todo**, **Promedio · únicas** e **Promedio · cargos**).

**Zona 05 Comunicaciones (Comunicações):**

| Indicador | O que conta |
|---|---|
| **Emails enviados** (E-mails enviados) | Os e-mails de Blast e de autoresponders |
| **Mensajes WhatsApp enviados** (Mensagens WhatsApp enviadas) | As mensagens de WhatsApp Meta individuais e de Blast |

**Tabelas por origem:**

| Tabela | De onde vem a origem |
|---|---|
| **Nuevas suscripciones por origen** (Novas assinaturas por origem) | A origem salva em cada assinatura no momento da criação |
| **Transacciones por origen** (Transações por origem) | A origem salva em cada transação bem-sucedida |
| **Nuevos leads por origen** (Novos leads por origem) | A campanha e o widget vêm das doações e dos formulários da pessoa; a UTM e a URL, do seu primeiro registro |

## Para que servem os filtros Presets, Año e Mes

Eles servem para escolher o período que você quer ver e baixar. Acima do seletor você verá *"Selecciona el periodo para ver y descargar tu reporte"* (Selecione o período para ver e baixar o seu relatório). Ao abrir o relatório, **Año** e **Mes** mostram o mês em curso.

**Presets** são atalhos de um clique:

| Preset | Período que mostra |
|---|---|
| **Todo** (Tudo) | Toda a história da sua organização |
| **Año anterior** (Ano anterior) | O ano passado completo |
| **YTD** | De 1º de janeiro deste ano até hoje |
| **Trimestre anterior** | Os três meses do trimestre passado |
| **QTD** | Do início deste trimestre até hoje |
| **Mes anterior** (Mês anterior) | O mês passado completo |
| **MTD** | Do início deste mês até hoje |

**Año** (Ano) e **Mes** (Mês) servem para escolher um mês ou um ano específico, até 8 anos atrás. No ano atual, a lista **Mes** vai só até o mês em curso. Por exemplo, para comparar a campanha de dezembro deste ano com a do ano passado, veja primeiro um dezembro e depois o outro.

![Seletor de período com o menu Presets aberto e os seletores Año e Mes](img/para-que-son-los-filtros-presets-ano-y-mes-01.webp)

> **Atenção:** não há filtro por campanha nem por moeda, nem intervalo de datas livre, nem comparação automática com o período anterior.

## Como baixar o relatório em CSV ou Excel

1. **Escolha o período.** Use **Presets**, **Año** e **Mes**. O arquivo traz os números do período que você está vendo.

2. **Clique em "Descargar" (Baixar) no topo da tela.** Abre um menu com dois formatos: **CSV (separado por comas)** (CSV (separado por vírgulas)) e **Excel (XLSX)**. Escolha um e o arquivo é baixado na hora. Ele traz todos os indicadores do período, em quatro colunas: **Sección** (Seção), **KPI**, **Actual** (Atual) e **Unidad** (Unidade).
   ![Botão Descargar no topo da tela do relatório](img/que-descarga-el-boton-descargar-01.webp)
   <!-- captura desactualizada: el botón Descargar ahora abre un menú con CSV (separado por comas) y Excel (XLSX) -->
   <!-- captura pendiente: como-descargar-el-reporte-general-01 — menú del botón Descargar de arriba abierto con CSV (separado por comas) y Excel (XLSX) -->

3. **Para uma tabela só, use o "Descargar" dela.** Abra a tabela por origem, clique no botão "Descargar" dela e escolha o formato. O arquivo traz as colunas **ID** (quando se aplica), **Origen** (Origem), **%**, **Cantidad** (Quantidade), **Promedio** (Média) e **Valor**.
   <!-- captura pendiente: como-descargar-el-reporte-general-02 — tabla Transacciones por origen abierta con el menú de su botón Descargar (CSV / Excel) -->

> **Atenção:**
> - O botão "Descargar" é ativado quando os números terminam de carregar.
> - O arquivo é baixado direto no seu computador: ele não aparece em **Data > Descargas** (Downloads).
> - No Excel, as porcentagens e os valores ficam como números, então você pode somá-los e ordená-los.
> - Se uma tabela por origem tiver mais de 5.000 linhas, ela não pode ser baixada e você verá uma mensagem de erro. Escolha um período mais curto e tente de novo.

---

## Perguntas frequentes

**Os números estão atualizados?**
Sim. São calculados na hora, toda vez que você abre a tela ou muda o período.

**Posso ver o relatório de uma única campanha?**
Não com um filtro, mas nas tabelas por origem, em **Por campaña**, você vê os resultados de cada campanha.

**Onde vejo as doações por captador F2F?**
Em **Data > F2F por captador**, não neste relatório (veja o [guia de Captadores (F2F)](../configuracion/captadores-f2f-guide.pt.md#como-ver-e-exportar-o-relatório-por-captador)).

**Por que o relatório abre no mês atual?**
Porque mostra o mês em curso, para você ver como está indo. Se quiser ver o mês passado completo, use **Mes anterior** (Mês anterior).

**Posso abrir o arquivo no Excel?**
Sim. Ao clicar em "Descargar", escolha **Excel (XLSX)**. Se preferir CSV, ele também abre no Excel ou no Google Sheets.

**Por que antes eu via "Fallidas" e agora "Rechazadas"?**
A tela agora usa os nomes **Rechazadas** (Recusadas), **Total rechazadas** (Total recusadas) e **Cargos rechazados** (Cobranças recusadas) onde antes dizia Fallidas, Total fallidas e Cargos fallidos.

---

> **[Voltar ao índice da seção](./README.md)** · **[Voltar ao índice geral](../README.md)**

*Última atualização: 2026-12-21*
