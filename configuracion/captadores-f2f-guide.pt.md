# Guia de Captadores (F2F)

Com este guia você vai saber o que são os captadores, como cadastrá-los, como obter o link e o QR de cada um, como o captador funciona no formulário, como ver qual captador fez cada doação e como ver o relatório de resultados por captador.

*Módulo: Configuración (Configurações) · Menu: em **Configuración**, **Captadores (F2F)** · Público: equipes de captação presencial (F2F) e administradores*

> **Sobre os nomes de tela neste guia:** botões, campos e menus estão escritos exatamente como aparecem na versão em espanhol do console, com a explicação em português quando ajuda.

---

## O que são os captadores

**Os captadores são as pessoas da sua equipe que captam doações presencialmente (face a face ou F2F)** com um widget **Face to Face**, por exemplo com um tablet na rua ou em um evento.

Cada captador tem um **link pessoal para cada widget Face to Face** da sua organização. Assim, cada doação fica atribuída a quem a captou, mesmo que vários captadores usem o mesmo tablet.

## Para que serve

- **Saber qual captador fez cada doação**, mesmo que vários usem o mesmo dispositivo.
- **Compartilhar vários captadores no mesmo dispositivo**, sem criar um formulário por pessoa.
- **Abrir o formulário pronto para o turno**, com o captador já escolhido, pelo link ou QR dele.
- **Medir os resultados de cada captador** em um período: doações, aprovadas, valor e novas recorrentes.

## Antes de começar

- **Você precisa de acesso a Configuración** (Configurações) da sua organização. Para abri-la, clique no ícone do seu usuário (canto superior direito) e escolha **Ajustes de organización** (Configurações da organização).
   ![Menu do usuário aberto com a opção Ajustes de organización](img/como-abrir-ajustes-de-organizacion-01.webp)
- **Você precisa de pelo menos um widget Face to Face** para que cada captador tenha o seu link.

---

# Passo a passo

## Como cadastrar um captador

1. **Abra a lista de captadores.** Em **Configuración**, no menu lateral, clique em **Captadores (F2F)**. Você verá a lista com o nome, o código, o e-mail, o status e as doações do mês de cada captador. Você pode buscar por nome ou código e filtrar por **Estado** (Status).
   ![Lista Captadores (F2F) com a busca, o filtro Estado e o botão Nuevo captador](img/como-registrar-un-captador-01.webp)

2. **Crie o captador.** Clique em "Nuevo captador" (Novo captador) e preencha:
   - **Nombre completo** (Nome completo, obrigatório).
   - **Código** (obrigatório): é sugerido a partir do nome e você pode mudá-lo. Deve ser único na sua organização, porque é o que aparece no link do captador.
   - **Correo** (E-mail, opcional).
   ![Janela Nuevo captador com Nombre completo, Código, Correo (opcional) e os botões Cancelar e Guardar](img/como-registrar-un-captador-02.webp)

3. **Salve.** Clique em "Guardar" (Salvar). O captador aparece na lista como **Activo** (Ativo).

## Como obter o link e o QR de um captador

1. **Abra os links do captador.** Em **Captadores (F2F)**, na linha do captador, clique em **Enlaces** (Links).
   ![Lista Captadores (F2F) com o link Enlaces de um captador destacado](img/como-obtener-los-enlaces-de-un-captador-01.webp)

2. **Copie o link ou baixe o QR.** A janela **Enlaces de** *nome do captador* mostra um link e um QR para cada widget Face to Face da sua organização. Clique em "Copiar enlace" (Copiar link) ou "Descargar QR" (Baixar QR).
   ![Janela com os links de um captador, o QR do widget e os botões Copiar enlace e Descargar QR](img/como-obtener-los-enlaces-de-un-captador-02.webp)

3. **Abra no tablet no início do turno.** O formulário abre com esse captador já escolhido.

## Como o captador funciona no formulário

No formulário Face to Face, **escolher um captador é opcional**: uma doação sempre pode ser feita sem captador.

- **Sem captador:** o formulário abre pronto para doar. As doações sem captador são salvas normalmente.
- **Escolher um captador:** pelo formulário, abre-se a lista de captadores ativos, com busca por nome ou código. Toque em um nome e confirme. Também dá para continuar sem captador.
- **Com um captador escolhido:** o nome do captador aparece no topo do formulário. Todas as doações feitas nesse dispositivo ficam atribuídas a esse captador até que ele seja trocado. Dali mesmo dá para trocar de captador ou seguir sem um.
- **Com o link do captador:** o formulário abre com o nome dele já escolhido.

## Como ver qual captador fez cada doação

1. **Abra Transacciones.** No menu, clique em **Transacciones** (Transações).

2. **Encontre a coluna Captador.** Role a tabela para a direita até a coluna **Captador**, ao lado de **Widget** e **Campaña** (Campanha). As doações sem captador mostram um traço (-).
   ![Tabela de Transacciones com a coluna Captador ao lado de Widget e Campaña](img/como-ver-el-captador-de-cada-donacion-01.webp)

## Como ver e exportar o relatório por captador

Use para saber quantas doações cada captador conseguiu em um período, quantas foram aprovadas e quanto ele arrecadou.

1. **Abra o relatório.** No menu, vá em **Data > F2F por captador**. Você verá o título **Reportes › F2F por captador** (Relatórios › F2F por captador) e o texto *"Doações captadas presencialmente, por captador, no período."*
   <!-- captura pendiente: como-ver-el-reporte-por-captador-01 — reporte F2F por captador con los filtros Desde, Hasta y Widget y la tabla por captador -->

2. **Escolha o período e o widget.** Em **Desde** (De) e **Hasta** (Até), escolha as datas (ao abrir, o relatório mostra do dia 1 do mês atual até hoje). Em **Widget**, deixe **Todos los widgets F2F** (Todos os widgets F2F) ou escolha um.

3. **Leia a tabela.** Cada linha é um captador, com estas colunas:
   - **Donaciones** (Doações): todas as doações feitas pelo link do captador.
   - **Aprobadas** (Aprovadas), **Rechazadas** (Recusadas: inclui pagamentos falhados e recusados) e **Pendientes / otros** (Pendentes / outros: pendentes, reembolsadas e outros status; passe o cursor sobre o número para ver o detalhe). **Donaciones** é a soma das três.
   - **Valor aprobado** (Valor aprovado): o valor das doações aprovadas.
   - **Nuevas recurrentes** (Novas recorrentes): só as primeiras cobranças aprovadas de doações recorrentes.
   - **Tasa de aprobación** (Taxa de aprovação): Aprovadas / (Aprovadas + Recusadas).
   No final você verá a linha **Total** e a linha **Sin captador** (Sem captador), com as doações feitas sem escolher captador.

4. **Exporte se precisar.** Clique em "Exportar" e escolha CSV ou Excel (XLSX). Se aparecer *"Não foi possível exportar o relatório. Tente novamente."*, tente de novo.
   <!-- captura pendiente: como-ver-el-reporte-por-captador-02 — menú del botón Exportar con las opciones CSV y Excel (XLSX) -->

> **Atenção:** o relatório conta as doações únicas e a primeira cobrança das recorrentes. As cobranças recorrentes dos meses seguintes não entram. Se a data inicial for posterior à final, a tela pede para corrigir.

---

## Perguntas frequentes

**Um doador pode doar se ninguém escolheu um captador?**
Sim. O captador é opcional e a doação é salva normalmente, sem captador.

**Posso mudar o código de um captador?**
Ao criá-lo, o código é sugerido a partir do nome e você pode mudá-lo. Lembre que ele deve ser único na sua organização e é o que aparece no link.

**Onde vejo qual captador fez uma doação?**
Em **Transacciones**, na coluna **Captador** (veja "Como ver qual captador fez cada doação").

**Cada widget Face to Face tem um link diferente?**
Sim. Cada captador tem um link e um QR para cada widget Face to Face da sua organização.

**O relatório por captador inclui as cobranças mensais das doações recorrentes?**
Não. Ele conta as doações únicas e só a primeira cobrança das recorrentes, que é o que o captador conseguiu presencialmente.

---

> **[Voltar ao índice da seção](./README.md)** · **[Voltar ao índice geral](../README.md)**

*Última atualização: 2026-12-21*
