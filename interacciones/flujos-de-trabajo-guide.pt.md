# Guia de Fluxos de trabalho

Com este guia você vai poder montar sequências automáticas de e-mails, etiquetas e pontos que a AFRUS executa pessoa por pessoa: quem entra, o que acontece em cada etapa, quando sai e como ler os resultados.

*Módulo: Flujos de trabajo (Fluxos de trabalho) · Menu: **Interacciones > Flujos de trabajo** (Interações > Fluxos de trabalho) · Público: equipes de comunicação, captação e relacionamento com doadores*

> **Sobre os nomes de tela neste guia:** botões, campos e menus estão escritos exatamente como aparecem na versão em espanhol do console, com o nome do console em português entre parênteses quando ajuda.

---

## O que é um fluxo de trabalho

**Um fluxo de trabalho (workflow) é uma sequência automática de etapas que a AFRUS executa para cada pessoa, uma por uma.** As etapas podem ser e-mails, etiquetas, pontos de scoring ou a passagem para outro fluxo.

Cada pessoa entra quando cumpre um **gatilho de entrada** (por exemplo, recebe uma etiqueta ou faz uma doação), avança etapa por etapa conforme as esperas que você definir e sai ao terminar ou quando cumpre uma condição de saída. O relógio de cada pessoa começa quando ela entra, então duas pessoas que entram em dias diferentes recebem as mesmas etapas, cada uma no seu ritmo.

Na tela você verá "fluxo", "workflow" ou "sequência": as três palavras significam a mesma coisa.

## Para que serve

- **Dar boas-vindas, agradecer ou fazer acompanhamento sem trabalho manual.** Depois de uma etiqueta, uma doação, um aniversário ou uma recompensa atribuída.
- **Espaçar vários e-mails no tempo.** Você define a espera entre uma etapa e outra uma única vez, sem programar cada envio.
- **Organizar e pontuar sua base.** Adicione ou remova etiquetas e some ou subtraia pontos de scoring como parte da sequência.
- **Encadear sequências.** Quando uma termina, passe a pessoa para outro fluxo.
- **Entregar incentivos.** Envie os presentes digitais e os cartões para outra pessoa (consulte o [Guia de Incentivos](../incentivos/incentivos-guide.pt.md)).
- **Parar de escrever para quem já cumpriu o objetivo.** Com uma condição de saída marcada como **Meta**, a pessoa sai e você mede quantos chegaram lá.

## Antes de começar

- **Disponível para todas as organizações.** Encontre em **Interacciones > Flujos de trabajo** (Interações > Fluxos de trabalho).
- **Domínio de e-mail verificado.** É a única condição para criar um fluxo. Acima da lista você verá um cartão com o status do seu domínio: **Dominio verificado** (Domínio Verificado), **No tienes un dominio verificado para Email** (Você não tem um domínio verificado para E-mail) ou **Error en registros DNS** (Erro nos Registros DNS). Se não estiver verificado, o botão "Nuevo workflow" (Novo workflow) aparece desativado com o aviso *"Verifica el dominio de envío de correo antes de crear un workflow."* (Verifique o domínio de envio de e-mail antes de criar um workflow.)

> **Recomendado:** o botão "Configurar DNS" do cartão abre a versão anterior da AFRUS, por isso tem outra aparência. É lá que você configura seu domínio; se precisar de ajuda, escreva para seu CSM.

---

# Passo a passo

## Como criar um fluxo de trabalho

1. **Abra a seção.** Acesse **Interacciones > Flujos de trabajo** (Interações > Fluxos de trabalho). Você verá o cartão do seu domínio, os botões "Importar de Afrus Classic" (Importar do Afrus Classic) e "Nuevo workflow" (Novo workflow), as abas **Todos** e **Archivado** (Arquivado) e a tabela de fluxos.
   <!-- captura pendiente: como-crear-un-flujo-de-trabajo-01 — lista de Fluxos de trabalho com o cartão Domínio Verificado, os botões Importar do Afrus Classic e Novo workflow, as abas Todos e Arquivado e a tabela -->

2. **Comece um novo.** Clique em "Nuevo workflow".
   <!-- captura pendiente: como-crear-un-flujo-de-trabajo-02 — diálogo Novo fluxo de trabalho com os campos Nome e Descrição -->

3. **Dê um nome.** Em **Nuevo flujo de trabajo** (Novo fluxo de trabalho), escreva o **Nombre** (Nome, obrigatório) e, se quiser, uma **Descripción** (Descrição). Use um nome que sua equipe reconheça, por exemplo "Boas-vindas novos doadores".

4. **Crie o fluxo.** Clique em "Crear" (Criar).

Ao terminar, o fluxo fica em **Borrador** (Rascunho) e o construtor se abre. Enquanto estiver em Rascunho ninguém entra, então você pode montá-lo com calma.

### Outras formas de começar

- **Duplicar um fluxo.** Na lista, abra o menu de três pontos do fluxo e escolha "Duplicar". É criada uma cópia em **Borrador** (Rascunho) com seus gatilhos, etapas, e-mails, meta, reinscrição e janela de envio. Você verá *"Flujo duplicado como borrador"* (Fluxo duplicado como rascunho). A inscrição de pessoas que já correspondiam não é copiada: fica desligada.
- **Importar do Afrus Classic.** Clique em "Importar de Afrus Classic" (Importar do Afrus Classic), escolha uma sequência da versão anterior e clique em "Importar". É criado um fluxo novo em **Borrador** e a AFRUS mostra *"Revisa antes de abrir el constructor"* (Revise antes de abrir o construtor) com o que você precisa completar (por exemplo, *"Debes elegir el remitente antes de activar"* (Escolha o remetente antes de ativar)).

> **Importante:** se a sequência continuar ativa no Afrus Classic, você verá *"La secuencia de Afrus Classic sigue activa: pausala en Afrus Classic antes de activar esta copia, o los leads recibirán ambas."* (A sequência do Afrus Classic ainda está ativa: pause-a no Afrus Classic antes de ativar esta cópia, ou os leads receberão ambas.) Pause a do Classic antes de ativar a nova para que ninguém receba os e-mails duas vezes.

> **Dá para desfazer?** Não é possível excluir um fluxo pela tela, nem uma cópia feita por engano. Se não for usá-lo, deixe-o em **Borrador** ou arquive-o depois de ativá-lo.

## Como definir quem entra em um fluxo

1. **Abra a inscrição.** No construtor, clique no bloco **Inscripción** (Inscrição). À direita você verá **Disparadores de entrada** (Gatilhos de entrada).
   <!-- captura pendiente: como-definir-quien-entra-en-un-flujo-01 — construtor com o bloco Inscrição selecionado e o painel Gatilhos de entrada com o campo Tipo aberto -->

2. **Escolha o tipo de gatilho.** Em **Tipo**, escolha uma destas opções e complete:

   | Tipo | Quem entra | O que você preenche |
   |---|---|---|
   | **Etiqueta agregada** (Etiqueta adicionada) | Quem recebe essa etiqueta | A **Etiqueta** (a busca mostra suas etiquetas enquanto você digita) |
   | **Evento** | Quem gera esse evento, por exemplo uma doação | O **Tipo de evento** e, se quiser, **Campaña (opcional)** (Campanha, opcional) e **Formulario (opcional)** (Formulário, opcional) |
   | **Cumpleaños** (Aniversário) | Cada pessoa, na sua data de nascimento | Nada mais: você verá o **Zona horaria** (Fuso horário) que será usado |
   | **Recompensa asignada** (Recompensa atribuída) | Quem recebe uma recompensa paga: quando a doação é confirmada ou, em presentes programados, na data escolhida | Se quiser, **Campaña (opcional)**, **Incentivo (opcional)** e **Para terceros** (Para terceiros) |

3. **Adicione o gatilho.** Clique em "Agregar disparador" (Adicionar gatilho). O botão é ativado quando você escolhe a etiqueta ou o tipo de evento.

Ao terminar você verá o gatilho na lista com sua descrição completa. Você pode editá-lo com o lápis (exceto **Cumpleaños**) ou excluí-lo com a lixeira. Se adicionar vários gatilhos, basta que a pessoa cumpra um.

**O que considerar em cada tipo:**

- **Evento:** se você escolher uma campanha ou um formulário, só contam os eventos dessa campanha ou os que chegam por esse widget. Os tipos de evento aparecem com o nome técnico em inglês: `donation` (doação), `subscription` (assinatura), `recurrent_charge` (cobrança recorrente), `failed_donation` (doação com falha), `failed_subscription` (assinatura com falha), `cancelled_subscription` (assinatura cancelada), `donation_pending` (doação pendente), `lead` (novo lead), `registration` (cadastro) e `abandoned_lead` (lead abandonado).
- **Cumpleaños**: só entram as pessoas que têm data de nascimento cadastrada, no máximo uma vez por ano em cada fluxo. Para que entrem de novo no ano seguinte, ative **Permitir reinscripción** (Permitir reinscrição). O fuso horário é tomado do seu perfil ao criar o gatilho e não pode ser alterado depois: se precisar de outro, exclua o gatilho e crie-o de novo.
- **Recompensa asignada**: em **Para terceros** escolha **Todas las recompensas** (Todas as recompensas), **Solo obsequios para terceros** (Somente presentes para terceiros) ou **Solo recompensas del propio donante** (Somente recompensas do próprio doador). Este gatilho exige **Permitir reinscripción** ativado (*"Requiere la reinscripción activada: cada recompensa es una nueva inscripción."* (Requer a reinscrição ativada: cada recompensa é uma nova inscrição.)). Funciona melhor com uma única etapa: se o fluxo tiver mais, você verá um aviso. Nos e-mails desses fluxos você tem também as merge tags da transação e da pessoa que recebe o presente.

## Como montar as etapas de um fluxo

1. **Adicione uma etapa.** Clique em "Agregar paso" (Adicionar etapa) (no canto superior direito da tela de montagem) ou no **+** que aparece sobre uma conexão para inseri-la ali mesmo.
   <!-- captura pendiente: como-armar-los-pasos-de-un-flujo-01 — tela do construtor com Inscrição, duas etapas unidas por "aguardar 2 dias", Saída / Meta e o menu de tipos de etapa aberto -->

2. **Escolha o tipo de etapa.**

   | Etapa | O que faz |
   |---|---|
   | **Enviar correo** (Enviar e-mail) | Envia um e-mail para a pessoa (veja a seção seguinte) |
   | **Agregar etiqueta** (Adicionar etiqueta) / **Eliminar etiqueta** (Remover etiqueta) | Coloca ou tira uma **Etiqueta** da pessoa |
   | **Agregar puntos** (Adicionar pontos) / **Restar puntos** (Subtrair pontos) | Soma ou subtrai **Puntos** (Pontos) de scoring (um número inteiro maior que zero) |
   | **Iniciar otro flujo** (Iniciar outro fluxo) | Passa a pessoa para o **Flujo destino** (Fluxo de destino) que você escolher |

3. **Configure a etapa.** Clique na etapa e preencha os dados no painel da direita. Uma etapa sem algum dado obrigatório mostra *"Incompleto — falta:"* com o que está faltando.

4. **Defina a espera.** Em **Demora** (Atraso) e **Unidad** (Unidade) (**minutos**, **horas**, **días** (dias) ou **semanas**) indique quanto esperar antes de executar a etapa. Para a primeira etapa conta a partir do momento em que a pessoa entra; para as demais, a partir da etapa anterior. A conexão entre as etapas mostra isso, por exemplo "esperar 2 días" (aguardar 2 dias).

5. **Reordene se precisar.** Arraste a etapa pela alça. A nova ordem é salva ao soltar.

**Para considerar:**

- Uma etapa nova começa com espera de 0 minutos, ou seja, assim que possível. O 0 só é permitido em minutos: com horas, dias ou semanas você verá *"Usa 1 o más, o cambia la unidad a minutos."* (Use 1 ou mais, ou mude a unidade para minutos.)
- O tipo de uma etapa não pode ser alterado: exclua-a e crie outra.
- A lixeira da etapa a exclui sem pedir confirmação. Se havia pessoas esperando essa etapa, elas passam para a seguinte (ou terminam o fluxo se não sobrar nenhuma).
- Em **Iniciar otro flujo**, se o fluxo de destino não estiver ativo você verá *"Este flujo no está activo. El paso se omitirá hasta que se active."* (Este fluxo não está ativo. A etapa será ignorada até que seja ativado.) Ative o fluxo de destino para que as pessoas passem para ele.

## Como configurar um e-mail em um fluxo

Clique em uma etapa **Enviar correo** (Enviar e-mail). À direita abre **Email del paso** (E-mail da etapa). Cada campo é salvo ao sair dele.

1. **Escreva o assunto.** Em **Asunto** (Assunto), escreva o que a pessoa verá na caixa de entrada. Com "Mapa de merge tags" você adiciona dados da pessoa (por exemplo, o nome) onde está o cursor.
   <!-- captura pendiente: como-configurar-un-correo-en-un-flujo-01 — painel E-mail da etapa com Assunto, Mapa de merge tags, Nome do remetente, E-mail do remetente, Responder para, Anexos e os botões Editar e-mail e Pré-visualizar -->

2. **Escolha o remetente.** Preencha **Nombre del remitente** (Nome do remetente) e escolha o **Email del remitente** (E-mail do remetente) na lista: você verá os endereços autorizados da sua organização e o da AFRUS.

3. **Adicione um endereço de resposta (opcional).** Em **Responder a** (Responder para), escreva o e-mail que receberá as respostas.

4. **Anexe um PDF (opcional).** Em **Adjuntos** (Anexos), clique em "Agregar adjunto" (Adicionar anexo), escolha o **Plantilla** (Modelo) e, se quiser, escreva o **Nombre del archivo (opcional)** (Nome do arquivo, opcional). A AFRUS gera o PDF para cada pessoa com as mesmas merge tags do e-mail, por exemplo um certificado. *"Máximo 5 adjuntos por email."* (Máximo de 5 anexos por email.)

5. **Desenhe o e-mail.** Clique em "Editar correo" (Editar e-mail). O editor abre em tela cheia, onde você pode partir de:
   - **Diseño actual** (Design atual): o design que a etapa já tem, se você o fez antes no editor visual.
   - **Galería** (Galeria): suas [Plantillas AFRUS](./plantillas-afrus-guide.pt.md) do tipo e-mail.
   - **Correos enviados** (E-mails enviados): e-mails que você já enviou pela AFRUS.
   - **Editor HTML**: cole seu próprio HTML.
   - "Empezar en blanco" (Começar em branco): desenhe do zero.
   <!-- captura pendiente: como-configurar-un-correo-en-un-flujo-05 — editor de e-mail da etapa em tela cheia com as abas Design atual, Galeria, E-mails enviados e Editor HTML e o botão Começar em branco -->

6. **Confira como ficou.** Quando o e-mail já tiver conteúdo, clique em "Vista previa" (Pré-visualizar).

Ao ser enviado, a AFRUS adiciona um link de descadastro se o seu e-mail não tiver um.

> **Dá para desfazer?** Não. Se a etapa já tinha um design e você escolhe outro, a AFRUS pergunta *"¿Reemplazar el diseño actual?"* (Substituir o design atual?) e avisa *"El diseño actual se perderá."* (O design atual será perdido.) Confirme só se não precisar mais dele.

> **Importante:** um e-mail sem **Nombre del remitente** ou sem design aparece como "Incompleto", mas não impede ativar o fluxo. Um e-mail sem design sai vazio, só com o link de descadastro. Revise todas as etapas de e-mail antes de ativar.

## Como definir a saída e a meta de um fluxo

1. **Abra a saída.** Clique no bloco **Salida / Meta** (Saída / Meta). À direita você verá **Disparadores de salida** (Gatilhos de saída) e o aviso *"Los leads dados de baja o suprimidos siempre salen (siempre activo)"* (Leads cancelados ou suprimidos sempre saem (sempre ativo)).
   <!-- captura pendiente: como-definir-la-salida-y-la-meta-de-un-flujo-01 — painel Gatilhos de saída com um gatilho Etiqueta adicionada marcado como Meta e o aviso de cancelados -->

2. **Adicione uma condição de saída.** Escolha **Etiqueta agregada** (Etiqueta adicionada) ou **Evento** (com os mesmos campos da entrada, incluindo **Campaña (opcional)** (Campanha, opcional) e **Formulario (opcional)** (Formulário, opcional)) e clique em "Agregar disparador" (Adicionar gatilho).

3. **Marque a meta.** Marque com o círculo o gatilho que conta como **Meta** (*"Elige qué disparador de salida cuenta como meta"* (Escolha qual gatilho de saída conta como meta)). Só pode haver um.

Ao terminar, quem cumprir uma condição de saída sai do fluxo mesmo que ainda tenha etapas. Se for a marcada como meta, a saída conta como **Meta** no relatório. Por exemplo: em um fluxo para transformar cadastros em doadores, use o evento de doação como meta e a pessoa para de receber e-mails assim que doa.

> **Importante:** se você excluir o gatilho marcado como meta, o fluxo fica sem meta e a **Tasa de meta** (Taxa de meta) será 0%.

## Como ajustar as configurações de um fluxo

No construtor, clique em "Configuración" (Configurações). Ali você pode mudar o **Nombre** (Nome) e a **Descripción** (Descrição), e estas opções:

1. **Decida se uma pessoa pode entrar de novo.** Ative **Permitir reinscripción** (Permitir reinscrição) se quiser que a mesma pessoa passe pelo fluxo várias vezes (por exemplo, a cada aniversário ou a cada recompensa). Vem desativado.
   <!-- captura pendiente: como-ajustar-la-configuracion-de-un-flujo-01 — painel Configurações com Permitir reinscrição, Inscrever leads que já correspondem ao gatilho de entrada e Janela de envio -->

2. **Decida se entram os que já correspondem hoje.** Com **Inscribir leads que ya coinciden con el disparador de entrada** (Inscrever leads que já correspondem ao gatilho de entrada) ativado, além de quem cumprir o gatilho a partir de agora, entram os que já o cumprem. Vem desativado. Leia "Inscrever quem já corresponde" abaixo antes de usar.

3. **Limite os horários (opcional).** Ative **Ventana de envío** (Janela de envio) para que as etapas só sejam executadas entre um **Inicio** (Início) e um **Fin** (Fim). Ao ligá-la, vem de 09:00 a 18:00, com **Omitir fines de semana** (Pular fins de semana) ativado e o **Zona horaria** (Fuso horário) do seu perfil (aparece, mas não pode ser alterado aqui). Se uma etapa vencer fora da janela, a AFRUS a deixa para o próximo horário permitido; não a cancela.

4. **Salve.** Clique em "Guardar" (Salvar).

> **Importante:** use sempre uma janela dentro do mesmo dia (por exemplo, de 08:00 a 20:00). Uma janela que atravessa a meia-noite, como de 22:00 a 06:00, é aceita, mas atrasa as etapas vários dias. O **Fin** não está incluído: uma etapa que vence às 18:00 em ponto passa para o dia seguinte.

### Inscrever quem já corresponde

- **Só conta dois grupos:** as pessoas que hoje têm a etiqueta de um gatilho **Etiqueta agregada** (Etiqueta adicionada), e as pessoas com alguma doação (de qualquer data) que corresponde a um gatilho **Evento** de doação, assinatura, cobrança recorrente, doação ou assinatura com falha, assinatura cancelada ou doação pendente (respeitando a campanha e o formulário, se você os escolheu). Os gatilhos **Cumpleaños** (Aniversário), **Recompensa asignada** (Recompensa atribuída) e os eventos `lead`, `registration` e `abandoned_lead` não somam ninguém.
- **É feito uma única vez por fluxo.** Se já foi feito, você verá *"Configuración guardada. Ya se ejecutó una inscripción retroactiva para este workflow, así que no se inició una nueva."* (Configurações salvas. Uma inscrição retroativa já foi executada para este workflow, então nenhuma nova foi iniciada.) Duplicar o fluxo não a copia.
- **Tem um limite de 10.000 pessoas.** Se as pessoas que correspondem forem mais, a AFRUS não inscreve ninguém e o fluxo não é ativado.
- **Respeita as mesmas regras** de "Quem não entra mesmo cumprindo o gatilho".
- Enquanto é feito, o construtor mostra o progresso. Ao terminar, abra o relatório para ver quantas pessoas entraram.

## Como ativar, pausar e arquivar um fluxo

### Ativar

1. **Ative o fluxo.** No construtor, clique em "Activar" (Ativar). Você também encontra a opção no menu de três pontos da lista, para fluxos em **Borrador** (Rascunho).

2. **Confirme.** Em *"¿Activar esta secuencia?"* (Ativar esta sequência?) decida se ativa **Inscribir leads que ya coinciden con el disparador de entrada** (Inscrever leads que já correspondem ao gatilho de entrada) e clique em "Activar".
   <!-- captura pendiente: como-activar-pausar-y-archivar-un-flujo-02 — diálogo Ativar esta sequência? com a chave Inscrever leads que já correspondem ao gatilho de entrada e os botões Cancelar e Ativar -->

Ao terminar você verá *"Secuencia activada"* (Sequência ativada) com os botões "Seguir editando" (Continuar editando) e "Ver reporte" (Ver relatório). A partir desse momento entram as pessoas que cumprirem o gatilho.

Se faltar algo, você verá *"No se puede activar"* (Não é possível ativar) e *"Corrige esto antes de activar:"* (Corrija isto antes de ativar:) com a lista. A AFRUS não ativa o fluxo se:

- não tiver nenhum gatilho de entrada ou nenhuma etapa;
- uma etapa de e-mail não tiver **Asunto** (Assunto) ou **Email del remitente** (E-mail do remetente);
- uma etapa de etiqueta não tiver etiqueta, ou uma etapa de pontos não tiver um número inteiro maior que zero;
- uma etapa **Iniciar otro flujo** (Iniciar outro fluxo) não tiver **Flujo destino** (Fluxo de destino);
- usar **Recompensa asignada** (Recompensa atribuída) e **Permitir reinscripción** (Permitir reinscrição) estiver desligado.

> **Importante:** em um fluxo ativo, cada alteração que você fizer se aplica imediatamente às pessoas que estão dentro.

### Pausar e retomar

- **Pausar:** clique em "Pausar" no construtor ou no menu da lista. Enquanto estiver pausado ninguém entra e as etapas pendentes não são executadas.
- **Reanudar** (Retomar): clique em "Reanudar" (Retomar). A data da próxima etapa de cada pessoa é adiada pelo mesmo tempo que durou a pausa, então as etapas pendentes não saem todas de uma vez.

### Arquivar

Na lista, abra o menu de três pontos de um fluxo **Activo** (Ativo) ou **Pausado** e escolha "Archivar" (Arquivar). As pessoas que estavam dentro saem com o motivo **Archivado** (Arquivado). O fluxo passa para a aba **Archivado**, onde você pode ver o relatório, editá-lo ou duplicá-lo.

> **Dá para desfazer?** Não. "Archivar" não pede confirmação e um fluxo arquivado não pode ser ativado de novo. Se precisar dele outra vez, duplique-o e ative a cópia.

## Como ler o relatório de um fluxo

1. **Abra o relatório.** Na lista, clique na linha do fluxo ou escolha "Ver reporte" (Ver relatório) no menu. Um fluxo em **Borrador** (Rascunho) não tem relatório: o construtor se abre.
   <!-- captura pendiente: como-leer-el-reporte-de-un-flujo-01 — relatório de um fluxo com os indicadores Inscritos, Ativos, Concluídos e Taxa de meta, Saídas por motivo e Entrega por etapa -->

2. **Veja os indicadores.**
   - **Inscriptos** (Inscritos): todas as inscrições desde que foi ativado.
   - **Activos** (Ativos): as pessoas que estão dentro agora.
   - **Completados** (Concluídos): quem terminou todas as etapas.
   - **Tasa de meta** (Taxa de meta): as saídas por **Meta** divididas por todos os **Inscriptos** (inclui quem ainda está dentro). Sem meta marcada, é sempre 0%.

3. **Veja por que saíram.** **Salidas por motivo** (Saídas por motivo) mostra quantas pessoas saíram por cada motivo (veja a tabela de motivos abaixo).

4. **Revise cada etapa.** Em **Entrega por paso** (Entrega por etapa) você verá, para cada etapa, **Enviados**, **Fallidos** (Falhados) e **Omitidos** (Ignorados). Clique em um número para ver a lista de pessoas com **Enviado el** (Enviado em) e **Detalle** (Detalhe).
   - **Enviados:** a etapa foi executada. Em um e-mail significa que a AFRUS o entregou para envio, não que a pessoa o abriu.
   - **Fallidos**: a etapa não pôde ser executada. A pessoa segue para a etapa seguinte.
   - **Omitidos**: não foi executada por um motivo esperado, por exemplo porque o fluxo de destino de **Iniciar otro flujo** (Iniciar outro fluxo) não está ativo.

5. **Procure uma pessoa.** Em **Inscripciones** (Inscrições) use "Buscar leads" (nome, sobrenome, e-mail ou ID) e os filtros **Estado** (Status) e **Motivo de salida** (Motivo de saída). A coluna **Próximo vencimiento** (Próximo vencimento) mostra a data da próxima etapa (em branco se já terminou ou saiu).

6. **Veja o histórico.** Clique em uma linha para abrir o **Historial** (Histórico): cada etapa executada com resultado e data e, nos e-mails enviados, se foi **Abierto** (Aberto), **Clicado** ou *Sin datos de interacción* (Sem dados de interação).

> **Importante:** o relatório é calculado ao abri-lo; para ver dados novos, recarregue a página. As pessoas que não puderam entrar (por exemplo, porque o e-mail está suprimido) não aparecem no relatório.

## Como tirar ou reativar uma pessoa em um fluxo

1. **Abra o relatório do fluxo** e procure a pessoa em **Inscripciones** (Inscrições).
   <!-- captura pendiente: como-sacar-o-reactivar-a-una-persona-en-un-flujo-01 — tabela Inscrições do relatório com a busca, os filtros Status e Motivo de saída e os ícones Remover do fluxo e Reativar -->

2. **Tire a pessoa do fluxo.** Em uma linha **Activo** (Ativo), clique no ícone "Quitar del flujo" (Remover do fluxo). Você verá *"{nombre} se quitó del flujo."* ({nome} foi removido do fluxo.) e a pessoa fica como **Excluido** (Excluído) com o motivo **Manual**.

3. **Traga de volta se você se enganou.** Em uma linha **Excluido** com motivo **Manual**, clique em "Reactivar" (Reativar). Você verá *"{nombre} se reactivó y continuará el flujo."* ({nome} foi reativado e continuará o fluxo.) A pessoa continua a partir da etapa pendente e a espera é calculada desde a última etapa executada.

> **Dá para desfazer?** Só a saída **Manual**, com "Reactivar", e não em um fluxo **Archivado** (Arquivado). As saídas por meta, etiqueta, evento, cancelamento ou arquivamento não podem ser desfeitas. "Quitar del flujo" não pede confirmação. Se não restavam etapas, você verá que a inscrição foi marcada como concluída.

## Onde ver os envios de um fluxo no perfil da pessoa

1. **Abra a pessoa.** Em **Personas** (Pessoas), clique no **ID** da pessoa para abrir o perfil.

2. **Entre na aba Eventos.** Em **Registro de eventos** você verá tudo o que aconteceu com essa pessoa, agrupado por mês.
   <!-- captura pendiente: como-ver-los-envios-de-un-flujo-en-la-persona-02 — aba Eventos do perfil de uma pessoa com um e-mail marcado Sequência e a linha "<fluxo> · Etapa 2", e os eventos Sequência iniciada e Sequência concluída -->

3. **Reconheça os envios do fluxo.**
   - Os e-mails de um fluxo levam a etiqueta **Secuencia** (Sequência) e a linha "<nombre del flujo> · Paso <número>" (<nome do fluxo> · Etapa <número>), para você saber de qual fluxo e de qual etapa vêm.
   - **Secuencia iniciada** (Sequência iniciada), **Secuencia completada** (Sequência concluída) e **Secuencia finalizada** (Sequência encerrada) mostram quando a pessoa entrou, terminou todas as etapas ou saiu antes, com o nome do fluxo.
   - **Secuencia heredada** (Sequência legada) são os e-mails das sequências da versão anterior da AFRUS (Afrus Classic).

Assim você pode responder a um doador que pergunta por que recebeu um e-mail sem sair do perfil dele.

---

## Status de um fluxo

| Status | Quem entra | Etapas pendentes | O que você pode fazer |
|---|---|---|---|
| **Borrador** (Rascunho) | Ninguém | — | Editar tudo, "Activar" (Ativar), "Duplicar". Não tem relatório. |
| **Activo** (Ativo) | Quem cumprir um gatilho de entrada | São executadas | Editar (aplica-se na hora), "Pausar", "Archivar" (Arquivar), inscrever quem já corresponde. |
| **Pausado** | Ninguém | Não são executadas | Editar, "Reanudar" (Retomar), "Archivar". |
| **Archivado** (Arquivado) | Ninguém | São encerradas: as pessoas saem com motivo **Archivado** | Ver relatório, "Editar", "Duplicar". Não pode ser ativado de novo. |

A aba **Todos** mostra todos os fluxos menos os arquivados; os arquivados só aparecem em **Archivado**.

Cada inscrição pode estar **Activo** (Ativo, continua dentro), **Completado** (Concluído, terminou todas as etapas) ou **Excluido** (Excluído, saiu antes, por algum dos motivos abaixo).

## Motivos de saída

| Motivo | Quando |
|---|---|
| **Meta** | Cumpriu a condição de saída marcada como meta. |
| **Etiqueta** | Cumpriu uma condição de saída por etiqueta que não é a meta. |
| **Evento** | Cumpriu uma condição de saída por evento que não é a meta. |
| **Dado de baja** (Cancelado) | Antes de uma etapa, o e-mail estava suprimido (rejeição permanente, descadastro ou desabilitado) ou a pessoa foi marcada como spam. |
| **Manual** | Alguém da sua equipe a tirou com "Quitar del flujo" (Remover do fluxo). |
| **Archivado** (Arquivado) | O fluxo foi arquivado com a pessoa dentro. |
| **Entrega fallida (se reintentará)** (Falha na entrega, será reenviada) | Só em fluxos de **Recompensa asignada** (Recompensa atribuída): o e-mail de entrega falhou e a AFRUS tenta de novo. |

## Quem não entra mesmo cumprindo o gatilho

A AFRUS não inscreve uma pessoa se:

1. Ela estiver marcada como spam.
2. O e-mail dela estiver suprimido: **Hard Bounce**, **Opt Out** ou **Deshabilitado** (Desabilitado). Um **Soft Bounce** não impede a entrada. Isso vale mesmo que o fluxo não tenha e-mails.
3. Ela já esteve alguma vez no fluxo e **Permitir reinscripción** (Permitir reinscrição) está desligado. Com a reinscrição ligada, não entra se já estiver dentro naquele momento: nunca está duas vezes ao mesmo tempo.
4. Ela já tem a etiqueta de uma condição de saída por etiqueta.

Essas pessoas não aparecem no relatório.

## Com que frequência é executado

- **Etapas:** a AFRUS verifica as etapas vencidas a cada minuto, então uma etapa pode sair até um minuto depois do horário.
- **Cumpleaños** (Aniversário): é verificado a cada hora. A pessoa entra na primeira verificação depois da meia-noite do aniversário, no fuso horário do gatilho. Quem nasceu em 29 de fevereiro entra em 28 de fevereiro nos anos não bissextos.
- **Saídas:** as condições de saída por etiqueta são verificadas logo antes de cada etapa; as de evento, quando o evento chega.
- **Relatório:** é calculado ao abri-lo e não se atualiza sozinho.

## Limitações conhecidas

- **A sequência é linear.** Não há ramificações do tipo "se abriu, envie A; se não, B". Para encerrar antes, use uma condição de saída.
- **As saídas só podem ser por Etiqueta adicionada ou Evento.** Não há saída por etiqueta removida nem por segmento.
- **Não é possível inscrever pessoas manualmente.** Para que entrem, use um gatilho (por exemplo, adicione uma etiqueta a elas) ou a opção de inscrever quem já corresponde.
- **Não é possível excluir um fluxo.** Arquive-o para que pare de funcionar.
- **Um e-mail incompleto não impede a ativação.** Revise o remetente e o design de cada e-mail antes de ativar.
- **Durante uma pausa, as saídas por evento não atuam.** Se alguém doar enquanto o fluxo estiver pausado, continuará dentro ao retomar. Se for importante, tire a pessoa com "Quitar del flujo" (Remover do fluxo).
- **Alguns textos aparecem com códigos técnicos:** os tipos de evento e o **Detalle** (Detalhe) das etapas com falha ou ignoradas (por exemplo `target_inactive`, fluxo de destino não ativo).
- **Avisos ao inscrever quem já corresponde:** o aviso *"no se inscribió a nadie"* (ninguém foi inscrito) fala só de etiquetas, mesmo que o fluxo use doações. Se passar de 10.000 pessoas, o erro aparece em inglês e sugere inscrever por partes, algo que a tela não oferece: nesse caso, use filtros mais precisos (campanha ou formulário) ou uma etiqueta. Os avisos convidam a ver no relatório por que alguém foi ignorado, mas o relatório não mostra essas pessoas.
- **Remover do fluxo, excluir uma etapa e Arquivar não pedem confirmação.** Revise antes de clicar.
- **O título da página aparece como "workflows",** em minúscula.

## Perguntas frequentes

**Por que não consigo criar um fluxo?**
Porque seu domínio de e-mail não está verificado. Veja o cartão de domínio acima da lista e configure-o com "Configurar DNS", ou peça ajuda ao seu CSM.

**Posso excluir um fluxo?**
Não. Arquive-o para que pare de inscrever pessoas e encerre as etapas pendentes. Um fluxo em **Borrador** (Rascunho) não faz nada enquanto você não o ativar.

**Uma pessoa pode estar duas vezes no mesmo fluxo?**
Não ao mesmo tempo. Com **Permitir reinscripción** (Permitir reinscrição) ativado ela pode entrar de novo quando terminar ou sair; com a opção desligada, só entra uma vez na vida do fluxo.

**O que acontece se eu editar um fluxo ativo?**
A alteração se aplica imediatamente a todas as pessoas que estão dentro. Se for uma mudança grande, pause o fluxo, edite e retome.

**Como uso um fluxo para entregar incentivos?**
Com o gatilho **Recompensa asignada** (Recompensa atribuída), **Permitir reinscripción** ativado e uma única etapa de e-mail. Explicamos no [Guia de Incentivos](../incentivos/incentivos-guide.pt.md).

**"Enviados" quer dizer que a pessoa leu o e-mail?**
Não. Quer dizer que a AFRUS entregou o e-mail para envio. Para saber se a pessoa abriu ou clicou, veja o **Historial** (Histórico) dela no relatório.

**Posso trazer minhas sequências do Afrus Classic?**
Sim, com "Importar de Afrus Classic" (Importar do Afrus Classic). A cópia fica em **Borrador**: revise os avisos, escolha o remetente e pause a sequência no Classic antes de ativá-la.

---

> **[Voltar ao índice da seção](./README.md)** · **[Voltar ao índice geral](../README.md)**

*Última atualização: 2026-12-21*
