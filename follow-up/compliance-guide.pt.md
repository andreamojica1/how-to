# Guia do Compliance

Depois de ler este guia, você vai saber o que é o **Compliance**, para que serve e como verificar seus doadores em listas AML, a partir de uma transação, de várias ao mesmo tempo ou do perfil da pessoa, e como decidir sobre cada possível correspondência.

*Módulo: Follow up · Menu: **Follow up > Compliance** · Público: equipes de administração, financeiro, compliance e atendimento a doadores*

> **Importante:** o Compliance está disponível só para as organizações que têm o módulo contratado. Se você não o vê no menu, peça a ativação ao seu CSM. Usuários com o papel directorio nunca veem o Compliance.

> **Sobre os nomes de tela neste guia:** botões, campos e menus estão escritos exatamente como aparecem na versão em espanhol do console, com o nome do console em português entre parênteses quando ajuda.

---

## O que é o Compliance

**O Compliance verifica seus doadores em listas AML (prevenção à lavagem de dinheiro): listas de sanções internacionais, pessoas politicamente expostas (PEP), listas de vigilância e notícias negativas.**

Para buscar a pessoa, a AFRUS usa o nome (ou a razão social, se for uma empresa), o documento e o país, quando os tem. Sua equipe faz cada verificação manualmente: a partir de uma transação, de várias transações ao mesmo tempo ou do perfil da pessoa. **Não é automática**, e **cada verificação tem custo próprio**.

Todas as verificações ficam registradas em **Follow up > Compliance**, com o resultado, quem a executou e o histórico das decisões da sua equipe.

## Para que serve

- **Cumprir suas políticas de prevenção à lavagem de dinheiro e de due diligence.** Você verifica os doadores que precisam disso antes de aceitar ou continuar uma relação.
- **Ver rapidamente quais doadores precisam de atenção.** Cada verificação termina em um resultado claro: **Sin riesgo** (Sem risco), **Por revisar** (A revisar), **Con riesgo** (Com risco) ou **No verificado** (Não verificado).
- **Documentar cada decisão.** Quando sua equipe marca uma correspondência como falso positivo ou a confirma, isso fica no histórico com quem fez e uma nota opcional.
- **Encontrar o resultado onde você trabalha.** Ele aparece na lista de **Transacciones** (Transações), no detalhe de cada transação e no perfil da pessoa.
- **Exportar o registro** das verificações para suas auditorias ou relatórios internos.

## Antes de começar

- **Sua organização precisa ter o módulo Compliance contratado.** Se você não vê **Follow up > Compliance**, peça a ativação ao seu CSM.
- **O doador precisa de nome e sobrenome, ou razão social.** Se faltarem, a AFRUS não faz a consulta e a verificação não tem custo. O documento e o país melhoram a busca: preencha-os na pessoa se você os tiver.
- **Cada verificação tem custo.** Verifique só os doadores que valham a pena analisar. Para saber o preço, fale com seu CSM. Você pode ver quantas verificações sua organização fez neste mês no menu de perfil (veja [Quantas verificações você fez neste mês](#quantas-verificações-você-fez-neste-mês)).

---

# Passo a passo

## Como verificar o doador de uma transação

1. **Abra a transação.** Entre em **Transacciones** (Transações) e clique na transação que você quer verificar.
2. **Encontre o cartão Verificación del donante (Verificação do doador).** Ele fica no detalhe da transação. Se o doador nunca foi verificado, o cartão explica o que é verificado e mostra o botão "Verificar donante" (Verificar doador).
3. **Clique em "Verificar donante".** A AFRUS começa a busca nas listas.
   <!-- captura pendiente: como-verificar-al-donante-de-una-transaccion-03 — tarjeta Verificación del donante sin verificar, con el botón Verificar donante -->
4. **Aguarde o resultado.** Você verá *"Verificando… puede tardar ~30 segundos (incluye noticias negativas)."* (Verificando… pode levar ~30 segundos (inclui notícias negativas).) Se depois de uns dois minutos ainda estiver em andamento, verá *"La verificación sigue en curso. Revisa el resultado en Compliance en unos minutos."* (A verificação ainda está em andamento. Veja o resultado em Compliance em alguns minutos.): você pode fechar a transação e conferir depois em **Follow up > Compliance**.

Ao terminar, o cartão mostra o resultado (**Sin riesgo** (Sem risco), **Por revisar** (A revisar), **Con riesgo** (Com risco) ou **No verificado** (Não verificado)), quantas possíveis correspondências houve, o quadro **Riesgo** (Risco) com a pontuação, as listas em que o doador aparece (**Aparece en** (Aparece em)), a data e quem executou. A partir dali, clique em "Ver detalle" (Ver detalhes) para revisar as correspondências, ou em "Ver todas las verificaciones" (Ver todas as verificações) para ir à lista do Compliance.

<!-- captura pendiente: como-verificar-al-donante-de-una-transaccion-04 — tarjeta Verificación del donante con resultado Por revisar, coincidencias, Riesgo y Aparece en -->

> **E se falhar?** Se a verificação não pôde ser concluída ou faltavam dados, o cartão avisa e mostra "Volver a intentar" (Tentar novamente). Se faltavam nome e sobrenome (ou razão social), preencha-os na pessoa antes de tentar de novo: essa consulta não teve custo.

## Como verificar várias transações ao mesmo tempo

1. **Selecione as transações.** Em **Transacciones** (Transações), marque as caixas das transações da página que você quer verificar.
2. **Abra a ação.** Clique em "Acciones transacciones" (Ações de transações) e escolha **Revisar en listas** (Verificar em listas). A opção fica desativada se nada estiver selecionado.
   <!-- captura pendiente: como-verificar-varias-transacciones-a-la-vez-02 — lista de Transacciones con casillas marcadas y el menú Acciones transacciones abierto en Revisar en listas -->
3. **Confirme.** O diálogo **Revisar donantes en listas AML** (Verificar doadores em listas AML) mostra quantas transações serão verificadas e avisa que cada uma é uma verificação com custo próprio. Clique em "Confirmar".
   <!-- captura pendiente: como-verificar-varias-transacciones-a-la-vez-03 — diálogo Revisar donantes en listas AML con el botón Confirmar -->
4. **Acompanhe o andamento.** Você verá *"Verificando {n} transacciones. Puedes seguir el avance en Procesos."* (Verificando {n} transações. Acompanhe o andamento em Processos.) Clique em "Ver procesos" (Ver processos): abre **Trackers > Procesos en ejecucion** (Processos em execução), onde a verificação aparece com o tipo **Verificación de donantes** (Verificação de doadores) (veja o [guia de Procesos en ejecucion](../trackers/procesos-en-ejecucion-guide.pt.md)).

Ao terminar, cada transação mostra o resultado na coluna **Verificación** (Verificação) da lista.

Leve em conta:

- **Você pode verificar até 1.000 transações por vez.**
- **Só uma verificação em massa por vez.** Se já houver uma em andamento, aguarde terminar para iniciar outra.
- **Só funciona com as transações selecionadas na página**, não com "toda a base".

> **Dá para desfazer?** Não. Ao confirmar, cada transação é verificada e cobrada separadamente. Revise bem a seleção antes de clicar em "Confirmar".

## Como verificar uma pessoa pelo perfil

Assim você verifica um doador mesmo que ele não tenha uma transação.

1. **Abra a pessoa.** Entre em **Personas** (Pessoas) e abra o perfil.
2. **Veja o cartão Compliance no cabeçalho.** Ele mostra o último resultado da pessoa ou **Sin verificar** (Não verificado). Se já houver resultado, clique nele para abrir a lista do Compliance filtrada por essa pessoa.
3. **Vá para a aba Contacto (Contato).** Ali está o mesmo cartão **Verificación del donante** (Verificação do doador).
4. **Clique em "Verificar donante" (Verificar doador).** O resultado aparece no cartão em alguns segundos, igual a partir de uma transação. O detalhe dessa verificação se chama *"Verificación AML · persona"* (Verificação AML · pessoa).
   <!-- captura pendiente: como-verificar-a-una-persona-desde-su-perfil-04 — perfil de la persona con la tarjeta Compliance en la cabecera y la tarjeta Verificación del donante en la pestaña Contacto -->

## Como revisar a lista do Compliance

1. **Abra o Compliance.** Entre em **Follow up > Compliance**. É o registro de cada verificação de doadores, feita a partir de uma transação ou do perfil da pessoa.
   <!-- captura pendiente: como-revisar-la-lista-de-compliance-01 — lista Compliance con la barra de fechas, el buscador, el filtro Resultado y la tabla -->
2. **Escolha as datas.** Por padrão você vê as verificações do mês em curso. Mude o período na barra de datas.
3. **Busque uma pessoa.** Digite o nome, documento, e-mail, telefone ou ID do lead. Uma busca considera todas as datas.
4. **Filtre por resultado.** Use o filtro **Resultado** (por exemplo, **Por revisar** (A revisar) para ver o que está pendente). Cada filtro ativo aparece como uma etiqueta que você pode remover; "Restablecer" (Redefinir) remove todos.
5. **Aja em cada linha.** Em **Acciones** (Ações), "Ver detalle" (Ver detalhes) abre a verificação. Se não foi possível verificar, você verá "Reintentar" (Tentar de novo; abre a transação para fazer de novo) ou "Abrir persona" (Abrir pessoa; se a verificação era de uma pessoa).
6. **Exporte se precisar.** Clique em "Exportar": a lista é exportada com os filtros aplicados. Você verá *"La exportación ha comenzado. Puede tardar unos minutos; encontrarás el archivo en Descargas."* (A exportação começou. Pode levar alguns minutos; você encontrará o arquivo em Downloads.)

**As colunas da lista:**

| Coluna | O que mostra |
|---|---|
| **Fecha** (Data) | Quando a verificação foi solicitada |
| **Nombre** (Nome) | O doador (com link para o perfil) e o documento |
| **Transacción** (Transação) | A transação de onde foi feita, com link (vazia se foi feita pela pessoa) |
| **Tipo** | O tipo de verificação: **AML** |
| **Resultado** | **Sin riesgo** (Sem risco), **Por revisar** (A revisar), **Con riesgo** (Com risco), **No verificado** (Não verificado) ou **Verificando…** |
| **Puntaje** (Pontuação) | A pontuação de risco da correspondência mais grave |
| **Listas** | As listas com correspondências, ou "Sin coincidencias" (Sem correspondências) |
| **Ejecutada por** (Executada por) | Quem da sua equipe solicitou a verificação |
| **Acciones** (Ações) | "Ver detalle" (Ver detalhes), "Reintentar" (Tentar de novo) ou "Abrir persona" (Abrir pessoa) |

## Como revisar uma correspondência

Quando o resultado é **Por revisar** (A revisar), sua equipe precisa olhar cada possível correspondência e decidir se é a mesma pessoa.

1. **Abra o detalhe.** Clique em "Ver detalle" (Ver detalhes) no cartão da transação ou da pessoa, ou na linha de **Follow up > Compliance**. Você verá o resultado, o número de correspondências, o **Riesgo** (Risco), quantas já foram revisadas (*"Revisadas 1 de 3"* (1 de 3 revisadas)), o doador, a transação e quem executou.
   <!-- captura pendiente: como-revisar-una-coincidencia-en-compliance-01 — detalle de una verificación con el resultado, Datos enviados al proveedor y Posibles coincidencias -->
2. **Confira os dados usados.** Em **Datos enviados al proveedor** (Dados enviados ao provedor) aparecem **Nombre completo** (Nome completo), **Documento**, **Nacionalidad** (Nacionalidade) e **Tipo**: **Persona** (Pessoa) ou **Empresa**. "No enviado" (Não enviado) indica um dado que faltava.
3. **Filtre as pendentes.** Em **Posibles coincidencias** (Possíveis correspondências), escolha **Pendientes** (Pendentes) para ver só as que ninguém revisou.
4. **Compare cada correspondência.** Cada uma mostra **Coincidencia** (Correspondência; o quanto se parece com o doador), **Riesgo** (Risco), as etiquetas **PEP**, **Sanción** (Sanção) ou **Noticias negativas** (Notícias negativas), as **Listas**, o **Cargo** (em PEP) e as manchetes de notícias. Clique em "Ver fuente" (Ver fonte) para ver a origem.
5. **Decida.** Clique em "Marcar falso positivo" se não for a mesma pessoa, ou em "Confirmar coincidencia" (Confirmar correspondência) se for.
   <!-- captura pendiente: como-revisar-una-coincidencia-en-compliance-05 — una coincidencia con los botones Marcar falso positivo y Confirmar coincidencia -->
6. **Escreva uma nota e salve.** Escreva em **Nota (opcional)** por que você decidiu assim e clique em "Guardar" (Salvar).

Ao terminar, a correspondência fica como **Falso positivo** ou **Coincidencia confirmada** (Correspondência confirmada), e o resultado muda:

- se você confirmar pelo menos uma correspondência, o resultado passa a **Con riesgo** (Com risco);
- se marcar todas como falso positivo, passa a **Sin riesgo** (Sem risco).

Se você vir *"La revisión se aplica a todas las transacciones de este donante verificadas con este resultado."* (A revisão vale para todas as transações deste doador verificadas com este resultado.), sua decisão vale para todas essas transações de uma vez.

> **Dá para desfazer?** Não pela tela. Uma correspondência já decidida não mostra mais os botões, e a decisão fica no **Historial** (Histórico). Antes de salvar, confira a fonte e deixe uma nota que explique sua decisão.

**O Historial (Histórico)** da verificação mostra, em ordem: a **Solicitud** (Solicitação), com *"Verificación solicitada"* (Verificação solicitada), a resposta do **Proveedor** (Provedor), cada **Revisión** (Revisão) da sua equipe (decisão, correspondência e quem fez) e, se for o caso, **Persona eliminada** (Pessoa excluída): a pessoa foi excluída ou mesclada com outra; a verificação mantém os dados salvos dela.

---

## Resultados e o que fazer em cada um

| Resultado | O que significa | O que você pode fazer |
|---|---|---|
| **Sin riesgo** (Sem risco) | Não houve correspondências relevantes, ou sua equipe marcou todas como falso positivo | Nada |
| **Por revisar** (A revisar) | Há possíveis correspondências com pontuação alta | Revisar cada correspondência (veja [Como revisar uma correspondência](#como-revisar-uma-correspondência)) |
| **Con riesgo** (Com risco) | Sua equipe confirmou pelo menos uma correspondência | Seguir sua política interna com esse doador |
| **No verificado** (Não verificado) | Não foi possível consultar, ou nunca foi verificado | Ver o motivo abaixo e tentar de novo |
| **Verificando…** | A verificação está em andamento | Aguardar alguns segundos ou minutos |

Uma pontuação alta não confirma que o doador é a pessoa da lista: ela mede o quanto é arriscada a pessoa da lista com quem ele se parece. Por isso sua equipe revisa cada correspondência.

**Por que uma verificação fica como No verificado (Não verificado)** (passe o cursor sobre o resultado na lista para ver o motivo):

- **O provedor demorou demais**, **o serviço não estava disponível** ou houve **um erro inesperado**: abra a transação (ou a pessoa) e verifique novamente.
- **Faltam dados do doador** (nome e sobrenome, ou razão social): preencha-os e verifique novamente. Essa consulta não teve custo.
- **O serviço de verificação não está configurado ou não tem saldo**: fale com o suporte da AFRUS.

## Onde ver o resultado em Transações

- **Coluna e filtro Verificación (Verificação).** A lista de **Transacciones** (Transações) mostra o resultado de cada transação e permite filtrar por **Sin riesgo** (Sem risco), **Por revisar** (A revisar), **Con riesgo** (Com risco) ou **No verificado** (Não verificado). "No verificado" inclui as que nunca foram verificadas e as que estão em andamento.
- **Um clique abre o detalhe.** O resultado de cada linha (*"Ver la verificación"* (Ver a verificação)) abre a transação.
- **Para exportar por resultado, use o Compliance.** Se você filtrar por **Verificación** e escolher exportar toda a base, a exportação fica desativada com o aviso *"Para exportar transacciones por resultado de verificación, usa la exportación de Compliance."* (Para exportar transações por resultado de verificação, use a exportação de Compliance.)

## Quantas verificações você fez neste mês

Abra o menu de perfil (canto superior). No bloco **Uso de servicios** (Uso de serviços), a linha **Revisar en listas** (Verificar em listas) mostra quantas verificações sua organização fez neste mês.

<!-- captura pendiente: compliance-uso-de-servicios-01 — menú de perfil con el bloque Uso de servicios y la fila Revisar en listas -->

---

## Limitações conhecidas

- **Não é automática.** Sua equipe faz cada verificação, a partir de uma transação, de várias ao mesmo tempo ou do perfil da pessoa.
- **Quando já existe um resultado final, o cartão não oferece repetir a verificação.** Só mostra "Volver a intentar" (Tentar novamente) quando a verificação falhou ou faltavam dados.
  > **Pendente de confirmação:** como verificar de novo um doador que já tem resultado final.
- **A verificação em massa só usa as transações selecionadas na página**, até 1.000 por vez e só uma em andamento.
- **O botão "Acciones transacciones" (Ações de transações) aparece em espanhol** mesmo com o console em português ou inglês.

## Perguntas frequentes

**Quanto custa cada verificação?**
Depende do seu contrato. Fale com seu CSM. As consultas que não são feitas por falta de nome não têm custo.

**Uma pontuação alta significa que o doador é a pessoa da lista?**
Não. A pontuação indica o quanto é arriscada a pessoa da lista com quem ele se parece, não que seja a mesma. Uma pontuação alta deixa o resultado em **Por revisar** (A revisar) para sua equipe decidir.

**O Compliance é o mesmo que o Radar - monitor de fraude?**
Não. O [Radar](./radar-monitor-de-fraude-guide.pt.md) mostra as transações marcadas como fraude. O Compliance verifica os doadores em listas AML.

**O que acontece se eu excluir ou mesclar a pessoa?**
A verificação é mantida com os dados salvos da pessoa, e o histórico mostra **Persona eliminada** (Pessoa excluída).

**Quem vê o Compliance?**
Todos os usuários das organizações que têm o módulo contratado, exceto os usuários com o papel directorio.

---

> **[Voltar ao índice da seção](./README.md)** · **[Voltar ao índice geral](../README.md)**

*Última atualização: 2026-12-21*
