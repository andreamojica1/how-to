# Guia de Importações

Com este guia você vai poder enviar para a AFRUS, de uma vez só, suas pessoas, suas doações e suas doações mensais (assinaturas) a partir de um Excel ou de outro sistema, revisar o resultado antes de salvar qualquer coisa e desfazer uma importação se tiver se enganado.

*Módulo: Data · Menu: **Data > Importaciones > Avanzado** (Importações > Avançado) · Público: equipes de dados, captação e administração*

> **Sobre os nomes de tela neste guia:** botões e campos estão escritos como aparecem na versão em espanhol do console, com o nome da versão em português do console entre parênteses.

> **Importante:** existem duas versões de Importações, e a **versão nova** (assistente de 5 passos, histórico e opção de desfazer) é ativada organização por organização. Olhe o menu **Data > Importaciones** (Importações):
>
> - **Se ele se abre em duas entradas, Clásico (Clássico) e Avanzado (Avançado)**, a sua organização já tem a versão nova. **Avanzado** (Avançado), com o selo "Nuevo" (Novo), abre a versão nova, a que este guia explica. **Clásico** (Clássico) abre a versão anterior: siga a parte **Versão anterior** no final deste guia. Você pode usar as duas.
> - **Se Importaciones (Importações) não se abre em entradas** e leva direto à tela anterior, com o botão "Importar", a sua organização só tem a versão anterior: siga a parte **Versão anterior**. Se você quer a versão nova, peça a ativação ao seu CSM.

---

## O que são as importações

**Importar é enviar muitos dados para a AFRUS de uma vez a partir de um arquivo**, em vez de cadastrá-los um por um. A tela resume assim: *"Trae personas, transacciones y suscripciones a Afrus desde una hoja de cálculo."* (Traga pessoas, transações e assinaturas para a Afrus a partir de uma planilha.)

Você pode importar quatro tipos de dados:

| Tipo | O que traz |
|---|---|
| **Personas** (Pessoas) | Cria ou atualiza doadores e contatos |
| **Transacciones únicas** (Transações únicas) | Doações passadas, com data, valor e status |
| **Suscripciones** (Assinaturas) | Doações recorrentes salvas **só como registro**: a AFRUS nunca as cobra |
| **Cargos de una suscripción** (Cobranças de uma assinatura) | Cobranças mensais passadas de assinaturas manuais que já estão na AFRUS |

> Se a sua organização está no Brasil e você quer enviar o arquivo de boletos pagos do banco, isso é feito em outra tela. Veja o [Guia de Importaciones - itaú](../follow-up/importaciones-itau-guide.pt.md).

## Para que servem

- **Trazer seus contatos de outro sistema** sem digitá-los.
- **Carregar seu histórico de doações e de doações mensais,** para ter na AFRUS a informação completa de cada doador.
- **Atualizar dados de pessoas que você já tem.** Se uma pessoa do arquivo já existe na AFRUS, ela é atualizada em vez de duplicada.
- **Revisar antes de salvar.** A AFRUS valida o arquivo e mostra o que vai ser criado, atualizado ou ignorado antes de gravar qualquer coisa.
- **Corrigir sem duplicar.** Se você enviar de novo um arquivo corrigido, as linhas já importadas são atualizadas, não repetidas.
- **Desfazer um erro.** Você pode desfazer uma importação até 7 dias depois de concluída.

## Antes de começar

- **O seu perfil precisa de permissão para importar.** Se você não vê o botão "Nueva importación", peça à pessoa administradora da sua organização que revise o seu perfil. Para importar assinaturas ou as cobranças delas, o seu perfil também precisa da permissão de assinaturas.
- **Os tipos Suscripciones e Cargos de una suscripción** só aparecem se a sua organização os tiver ativados. Se você não os vê, peça a ativação ao seu CSM.
- **O seu arquivo em `.xlsx` ou `.csv`**, de até 20 MB. A tela indica o máximo de linhas para o tipo que você escolher. Arquivos `.xls` não são mais aceitos: salve como `.xlsx`.
- **A primeira linha deve ter os cabeçalhos** das colunas, sem cabeçalhos vazios nem repetidos. Se for um Excel, a AFRUS só lê a primeira aba.
- **Para importar doações ou assinaturas,** a sua organização precisa de um gateway manual na moeda dessas doações. Se não tiver, fale com a gente.
- **Use o modelo.** Cada tipo tem o seu "Descargar plantilla" (Baixar modelo): um Excel com as colunas, três linhas de exemplo e uma aba **Instrucciones** (Instruções) com os formatos e valores válidos.

---

# Passo a passo

## Como importar pessoas ou transações

O assistente tem 5 passos: **Tipo**, **Archivo** (Arquivo), **Mapeo** (Mapeamento), **Validación** (Validação) e **Resultado**. Você passa de um para outro com "Atrás" (Voltar) e "Siguiente" (Próximo).

**Parte 1 — Escolha o que importar e envie o arquivo**

1. **Abra Importações.** Acesse **Data > Importaciones > Avanzado** (Importações > Avançado) e clique em "Nueva importación" (Nova importação).
   ![Menu Data com Importaciones aberto em Clásico e Avanzado, e a tela Importaciones com o botão Nueva importación](img/como-importar-personas-o-transacciones-01.webp)

2. **Escolha o tipo.** Em *"¿Qué quieres importar?"* (O que você quer importar?), escolha **Personas** ou **Transacciones únicas**. Se precisar, clique em "Descargar plantilla" nesse cartão e prepare o seu arquivo com ele. Depois clique em "Siguiente".
   ![Etapa Tipo com os quatro cartões e Descargar plantilla](img/como-importar-personas-o-transacciones-02.webp)

   Se depois você mudar o tipo, o arquivo e o mapeamento já feitos são apagados.

3. **Envie o arquivo.** Arraste-o para a tela ou clique em "elige un archivo" (escolha um arquivo). Você verá *"Se leyeron N filas y N columnas."* (Foram lidas N linhas e N colunas.) Se errou de arquivo, clique em "Elegir otro archivo" (Escolher outro arquivo). Depois clique em "Siguiente".

   Até você validar, o arquivo não sai do seu computador: *"Afrus lee los encabezados y algunas filas en tu navegador para ayudarte a mapearlos. No se sube nada hasta que valides."* (A Afrus lê os cabeçalhos e algumas linhas no seu navegador para ajudar você a mapeá-los. Nada é enviado até você validar.)

**Parte 2 — Relacione as colunas**

4. **Revise o mapeamento.** Na tabela **Relaciona las columnas** (Relacione as colunas), cada coluna do seu arquivo (**Columna del archivo**, Coluna do arquivo) é ligada a um **Campo de Afrus** (Campo da Afrus). A AFRUS sugere o campo sozinha quando o cabeçalho se parece com o nome do campo (por exemplo, "correo" ou "e-mail" vão para Email; "monto", "valor" ou "importe" vão para Valor). O que ela não reconhece fica em **No importar** (Não importar) e é ignorado. Em **Cómo lo lee Afrus** (Como a Afrus lê) você vê como cada valor vai ficar, por exemplo *"Fecha no reconocida"* (Data não reconhecida) ou *"Monto inválido"* (Valor inválido).
   <!-- captura pendiente: como-importar-personas-o-transacciones-03 — paso Mapeo con Columna del archivo, Valores de muestra, Campo de Afrus y Cómo lo lee Afrus -->

   - Cada campo da AFRUS é usado em uma só coluna, menos **Metadatos (notas)** (Metadados (notas)), que aceita várias.
   - Você também pode ligar colunas aos **campos personalizados** da sua organização.
   - Para pessoas, você pode carregar o **Monto de cobro** (Valor de cobrança): o valor próprio de cada pessoa para as cobranças por Pix ou boleto (só Brasil; veja o [Guia de Segmentos básicos](./segmentos-basico-guide.pt.md)).

5. **Preencha os campos obrigatórios.** "Validar archivo" (Validar arquivo) é ativado quando você cumpre o mínimo de cada tipo:

| Tipo | Obrigatório | Recomendado |
|---|---|---|
| **Personas** | Email ou documento | Nome ou nome completo (as pessoas novas precisam) |
| **Transacciones únicas** | Email ou documento, Valor e Data; Moeda, Status e Método de pagamento (em uma coluna ou como valor padrão) | Nome |

6. **Defina valores padrão (transações).** Em **Valores por defecto de este archivo** (Valores padrão deste arquivo) você pode escolher **Moneda** (Moeda), **Estado** (Status), **Método de pago** (Método de pagamento), **Campaña** (Campanha) e **Formulario** (Formulário). *"Se usan cuando la columna no está mapeada o la celda está vacía."* (São usados quando a coluna não está mapeada ou a célula está vazia.)

7. **Relacione os valores de Status e Método de pagamento (transações).** Para cada valor diferente do seu arquivo, escolha o valor da AFRUS que corresponde, ou deixe **Que Afrus lo reconozca** (Deixar a Afrus reconhecer). Os status de transação são **Pagada** (Paga), **Pendiente** (Pendente), **Fallida** (Falhou) e **Reembolsada**. *"Los valores sin relacionar que Afrus no reconozca se marcarán como error."* (Os valores sem relação que a Afrus não reconhecer serão marcados como erro.)

8. **Revise as opções.**
   - **Separador decimal de los montos** (Separador decimal dos valores): **Automático**, **Coma (1.234,56)** (Vírgula) ou **Punto (1,234.56)** (Ponto). No **Automático**, um valor como 1,234 é ambíguo e é marcado como erro; então escolha o separador se os seus valores tiverem milhares.
   - **Declaro que las personas nuevas de este archivo aceptaron recibir comunicaciones** (Declaro que as pessoas novas deste arquivo aceitaram receber comunicações): marque só se você tiver o consentimento delas. Sem essa opção, as pessoas novas são criadas sem canais de comunicação aceitos. As pessoas que já existem nunca mudam o consentimento.
   - **Registrar un evento de importación en cada registro** (Registrar um evento de importação em cada registro): vem desligado. Só adiciona um evento interno "importado"; nunca dispara autoresponders, CRMs nem cobranças.
   - **Etiqueta adicional:** é adicionada a todas as pessoas do arquivo, além da etiqueta automática **import-[id]**.

9. **Salve o mapeamento (opcional).** Clique em "Guardar este mapeo" (Salvar este mapeamento), dê um **Nombre del mapeo** (Nome do mapeamento) e clique em "Guardar" (Salvar). Na próxima vez que você enviar um arquivo com os mesmos cabeçalhos verá *"Un mapeo guardado coincide con estos encabezados"* (Um mapeamento salvo coincide com estes cabeçalhos): clique em "Usarlo" (Usar) e economize o trabalho.

**Parte 3 — Valide e aplique**

10. **Valide o arquivo.** Clique em "Validar archivo". A AFRUS envia o arquivo e o revisa linha por linha. Ao terminar você verá *"Todavía no se escribió nada. Revisa el resultado y aplica cuando estés listo."* (Nada foi gravado ainda. Revise o resultado e aplique quando estiver pronto.)
   ![Etapa Validación com Se crearán, Se actualizarán, Se omitirán, Con error, Motivos e Montos por moneda](img/como-importar-personas-o-transacciones-04.webp)

   - Confira as contagens **Se crearán** (Serão criados), **Se actualizarán** (Serão atualizados), **Se omitirán** (Serão ignorados) e **Con error** (Com erro).
   - Em **Motivos**, clique em um motivo para ver só as linhas dele (e em "Ver todas las filas", Ver todas as linhas, para voltar).
   - Em **Montos por moneda** (Valores por moeda), confirme que os totais fazem sentido.
   - Se houver erros, clique em "Descargar errores" (Baixar erros) para corrigi-los no seu arquivo.

   Se você enviou este mesmo arquivo nos últimos 30 dias, verá um aviso: aplicá-lo de novo **atualiza** os mesmos registros em vez de duplicá-los.

11. **Aplique a importação.** Clique em "Aplicar importación" (Aplicar importação). A validação vale 24 horas: depois disso, clique em "Validar de nuevo" (Validar de novo) antes de aplicar.

12. **Confira o resultado.** Você verá o andamento (*"Aplicando… N de N filas"*, Aplicando… N de N linhas). Você pode sair da página: a importação continua e o resultado fica no histórico. Ao terminar você verá as contagens **Creados** (Criados), **Actualizados** (Atualizados), **Omitidos** (Ignorados) e **Con error** (Com erro), e os botões "Descargar reporte" (Baixar relatório), "Ver detalle" (Ver detalhe) e "Nueva importación".
   <!-- captura pendiente: como-importar-personas-o-transacciones-05 — paso Resultado con Importación terminada, los conteos y los botones Descargar reporte, Ver detalle y Nueva importación -->

> **Dá para desfazer?** Sim, até 7 dias depois de concluída. Veja "Como desfazer uma importação".

**Se mudar de ideia antes de aplicar,** clique em "Cancelar importación" (Cancelar importação) enquanto ela estiver em **Borrador** (Rascunho) ou **Validada**: *"No se escribió nada. El archivo subido se descarta."* (Nada foi gravado. O arquivo enviado é descartado.)

## Como importar assinaturas e as cobranças delas

Serve para trazer para a AFRUS o histórico de doações mensais que você cobrava por fora (outra plataforma, débito no banco). Os passos são os mesmos de "Como importar pessoas ou transações", com estas diferenças.

> **Importante:** as assinaturas importadas são salvas **só como registro manual: a AFRUS nunca as cobra.** As cobranças importadas são registradas só em assinaturas manuais e nada é cobrado do doador. Esses dois tipos só aparecem se a sua organização os tiver ativados, e o seu perfil precisa da permissão de assinaturas; se não, você verá o cartão desativado com *"Tu rol no puede importar este tipo."* (O seu perfil não pode importar este tipo.)

**Suscripciones (Assinaturas):**

- **Obrigatórios:** Email ou documento, Valor, Moeda (coluna ou valor padrão), **Frecuencia** (Frequência; só em uma coluna) e **Formulario** (Formulário; coluna ou valor padrão).
- **Frequência:** relacione os valores do seu arquivo com **Mensual** (Mensal), **Trimestral**, **Semestral** ou **Anual**.
- **Status:** **Activa** (Ativa) ou **Cancelada**. Se ficar vazio, é importada como ativa.
- **Permitir más de una suscripción por donante** (Permitir mais de uma assinatura por doador): vem desligada. Assim é ignorado o doador que já tem uma assinatura ativa ou que aparece duas vezes no arquivo.
- **Día de pago** (Dia de pagamento, de 1 a 28) é só informativo.

**Cargos de una suscripción (Cobranças de uma assinatura):**

- **Obrigatórios:** **Suscripción** (Assinatura; o id da AFRUS ou o id externo), Data, Valor e Status (coluna ou valor padrão). Os status são **Pagada** (Paga), **Fallida** (Falhou) e **Reembolsada**.
- **Só em assinaturas manuais.** Se a AFRUS cobra a assinatura, a linha é recusada.
- **Uma cobrança por mês.** Não são aceitos meses futuros nem meses que já tenham uma cobrança.

**Ao aplicar,** a AFRUS pede que você confirme na janela *"¿Aplicar esta importación?"* (Aplicar esta importação?). Leia o aviso e clique em "Aplicar".
<!-- captura pendiente: como-importar-suscripciones-y-cargos-01 — ventana ¿Aplicar esta importación? con el aviso de que las suscripciones importadas nunca se cobran -->

## Como corrigir linhas com erro

1. **Baixe os erros.** No passo **Validación** ou no detalhe da importação, clique em "Descargar errores" (Baixar erros), ou em "Descargar reporte" (Baixar relatório) ao terminar. Cada linha traz o seu **Motivo**.
2. **Corrija o seu arquivo.** Use a tabela "Motivos de erro frequentes" deste guia para saber o que mudar.
3. **Importe de novo.** Envie o arquivo corrigido com "Nueva importación". As linhas já importadas são **atualizadas, não duplicadas**.

## Como ver o histórico e o detalhe de uma importação

1. **Abra o histórico.** Em **Data > Importaciones > Avanzado** (Importações > Avançado) você verá o **Historial de importaciones** (Histórico de importações) com as colunas **ID**, **Tipo**, **Archivo** (Arquivo), **Usuario** (Usuário), **Fecha** (Data), **Duración** (Duração), **Resultado** e **Estado** (Status).
   ![Menu Data com a entrada Avanzado e o Historial de importaciones com os filtros em duas linhas e as colunas](img/como-ver-el-historial-de-importaciones-01.webp)

2. **Filtre se precisar.** Os filtros ficam em duas linhas: em cima **Buscar por nombre de archivo** (Buscar pelo nome do arquivo), **Tipo** e **Estado** (Status); embaixo **Usuario** (Usuário), **Desde** (De) e **Hasta** (Até). Para apagar a busca, clique no **x** do campo. Enquanto houver algum filtro, ao lado do título **Historial de importaciones** (Histórico de importações) aparece "Limpiar filtros" (Limpar filtros), que apaga todos de uma vez.

3. **Abra uma importação.** Clique na linha dela. Se ainda estiver em **Borrador**, **Validando**, **Validada** ou **Aplicando**, você volta ao assistente onde parou. Se não, abre o detalhe dela, **Importación #id** (Importação #id).

4. **Revise o detalhe.** Ele tem quatro abas:
   - **Resumen** (Resumo): as contagens da importação.
   - **Filas** (Linhas): cada linha com o seu **Resultado** e o seu **Motivo**, com filtros.
   - **Registros creados** (Registros criados): o que a importação criou.
   - **Actividad** (Atividade): quem a enviou e quando foi validada, aplicada, concluída ou desfeita.
   ![Detalhe de uma importação com as abas Resumen, Filas, Registros creados e Actividad](img/como-ver-el-historial-de-importaciones-02.webp)

No detalhe você também pode usar "Descargar errores", "Descargar reporte" e "Deshacer importación" (Desfazer importação), e "Volver al historial" (Voltar ao histórico).

## Como desfazer uma importação

1. **Abra o detalhe da importação.** No histórico, clique na linha dela.
2. **Clique em "Deshacer importación" (Desfazer importação).** Só aparece se a importação terminou (com ou sem erros), não foi desfeita antes e terminou há no máximo 7 dias: *"Disponible hasta 7 días después de terminada la importación."* (Disponível até 7 dias depois de concluída a importação.)
3. **Leia o aviso e confirme.** Ao terminar você verá *"Se deshicieron N registros."* (N registros foram desfeitos.) e a importação passa para **Deshecha** (Desfeita).
   ![Janela ¿Deshacer esta importación? com os botões Cancelar e Deshacer](img/como-deshacer-una-importacion-01.webp)

> **O que é desfeito e o que não é?** São excluídos os registros que a importação **criou**. Os registros que ela **atualizou** ficam como estão. Não são excluídas as assinaturas nem as pessoas que tiveram atividade depois da importação: você as verá em **No se deshicieron** (Não desfeitos), com o motivo *"No se deshizo: el registro tiene actividad posterior a la importación."* (Não desfeito: o registro tem atividade posterior à importação.)

---

## Status de uma importação

| Status | O que significa |
|---|---|
| **Borrador** (Rascunho) | Você começou e ainda não validou |
| **Validando** | A AFRUS está revisando o arquivo |
| **Validada** | Pronta para aplicar (a validação vale 24 horas) |
| **En cola** (Na fila) | Esperando a vez de ser aplicada |
| **Aplicando** | A AFRUS está salvando os dados |
| **Terminada** (Concluída) | Terminou sem erros |
| **Terminada con errores** (Concluída com erros) | Algumas linhas não puderam ser carregadas |
| **Fallida** (Falhou) | A importação não pôde ser concluída |
| **Cancelada** | Você a cancelou antes de aplicar; nada foi gravado |
| **Deshecha** (Desfeita) | Foi desfeita |

Cada linha mostra **Se creará** (Será criado), **Se actualizará** (Será atualizado) ou **Se omitirá** (Será ignorado) ao validar, e **Creado** (Criado), **Actualizado** (Atualizado), **Omitido** (Ignorado) ou **Error** (Erro) ao aplicar.

## Motivos de erro frequentes

| Motivo | O que fazer |
|---|---|
| *"Sin email ni documento para identificar a la persona."* (Sem e-mail nem documento para identificar a pessoa.) | Adicione o e-mail ou o documento nessa linha |
| *"Una persona nueva necesita nombre o nombre completo."* (Uma pessoa nova precisa de nome ou nome completo.) | Adicione o nome ou ligue a coluna de nome |
| *"Tu organización exige documento y la fila no lo tiene."* (A sua organização exige documento e a linha não tem.) | Adicione o documento da pessoa |
| *"Fecha no reconocida. Usa DD/MM/AAAA o AAAA-MM-DD."* ou *"Fecha ambigua (parece MM/DD)…"* (Data não reconhecida / Data ambígua) | Escreva a data como 25/10/2026 ou 2026-10-25 |
| *"Monto inválido o ambiguo."* (Valor inválido ou ambíguo.) | Use só números e escolha o **Separador decimal de los montos** |
| *"Moneda desconocida. Usa un código ISO como COP, BRL o USD."* (Moeda desconhecida.) | Escreva o código da moeda |
| *"Estado no reconocido."* / *"Método de pago no reconocido."* / *"Frecuencia no reconocida."* (Status / Método de pagamento / Frequência não reconhecido) | Relacione esse valor no passo **Mapeo** |
| *"Campaña no encontrada en tu organización."* / *"Formulario no encontrado en tu organización."* (Campanha / Formulário não encontrado na sua organização.) | Revise o nome ou o id, ou escolha um valor padrão |
| *"Tu organización no tiene pasarela manual para esta moneda."* (A sua organização não tem gateway manual para esta moeda.) | Fale com a gente para ativá-lo |
| *"El donante ya tiene una suscripción activa."* / *"El donante aparece más de una vez en el archivo."* (O doador já tem uma assinatura ativa / aparece mais de uma vez no arquivo.) | Veja se é duplicado, ou ative **Permitir más de una suscripción por donante** |
| *"Esta suscripción la cobra el motor de Afrus. Solo se pueden cargar cargos en suscripciones manuales."* (A AFRUS cobra esta assinatura. Só é possível carregar cobranças em assinaturas manuais.) | A AFRUS já registra essa cobrança: tire-a do arquivo |
| *"El mes del cargo es futuro."* / *"Ese mes ya tiene un cargo."* (O mês da cobrança é futuro / Esse mês já tem uma cobrança.) | Revise a data da cobrança |
| *"Fila repetida en el archivo."* / *"Ya importado."* (Linha repetida no arquivo / Já importado.) | Essa linha já está lá; não precisa enviá-la de novo |
| *"El archivo contiene algo que parece un número de tarjeta…"* (O arquivo contém algo que parece um número de cartão…) | A AFRUS nunca aceita dados de cartão: apague essa informação do arquivo |

## Perguntas frequentes

**Qual é a diferença entre Clásico (Clássico) e Avanzado (Avançado)?**
**Avanzado** (Avançado) é a versão nova de Importações: o assistente de 5 passos, a validação antes de salvar, o histórico e a opção de desfazer. **Clásico** (Clássico) é a versão anterior. As duas ficam em **Data > Importaciones** (Importações) quando a sua organização tem a versão nova.

**A AFRUS cobra as assinaturas que eu importo?**
Não. As assinaturas importadas são só um registro manual; a AFRUS nunca as cobra.

**São enviados e-mails automáticos para as pessoas importadas?**
Não por causa da importação. A opção **Registrar un evento de importación en cada registro** vem desligada e, mesmo que você a ative, nunca dispara autoresponders, CRMs nem cobranças.

**O que acontece se eu enviar o mesmo arquivo duas vezes?**
As linhas já importadas são atualizadas, não duplicadas. Se o arquivo for idêntico a um dos últimos 30 dias, a AFRUS avisa antes de aplicar.

**Posso enviar um arquivo .xls?**
Não. Abra-o no Excel e salve como `.xlsx`, ou como `.csv` UTF-8.

**Até quando posso desfazer uma importação?**
Até 7 dias depois de concluída.

**As pessoas importadas ficam com permissão para receber mensagens?**
Só as pessoas novas, e só se você marcar *"Declaro que las personas nuevas de este archivo aceptaron recibir comunicaciones"*. As que já existem nunca mudam o consentimento.

---

# Versão anterior

Esta parte é para as organizações que ainda usam a versão anterior de Importações. Esta tela abre na versão anterior da AFRUS, por isso tem outra aparência. Nela você pode enviar dois tipos de listas: **Leads** (seus contatos) e **Transacciones** (Transações: doações que você recebeu antes ou fora da AFRUS).

### Antes de começar (versão anterior)

- **Seu arquivo em Excel ou CSV** (`.xlsx`, `.xls` ou `.csv`), de até 20 MB.
- **Para importar doações:** sua organização precisa ter ativo o gateway "Simple AFRUS" na moeda dessas doações. Se não tiver, fale com a gente.
- **Revise seu arquivo** com a lista "O que considerar ao importar" deste guia. Isso evita erros.

### Como importar um arquivo (versão anterior)

1. **Abra as importações.** Acesse **Data > Importaciones > Clásico** (Importações > Clássico), ou **Data > Importaciones** se o seu menu não mostra Clásico e Avanzado, e clique em "Importar".
   ![Lista de importações com o botão Importar](img/como-importar-un-archivo-01.webp)

2. **Escolha o que vai importar.** Em "¿Qué desea importar?" (O que deseja importar?) escolha **Leads** (contatos) ou **Transacciones** (doações) e clique em "Continuar".
   ![Tela O que deseja importar com as opções Leads e Transacciones](img/como-importar-un-archivo-02.webp)

3. **Suba seu arquivo.** Clique em "Añadir archivos" (Adicionar arquivos) ou arraste o arquivo. Você pode subir vários de uma vez.

4. **Confirme a permissão dos seus contatos (só Leads).** Marque a caixa *"Certifico que cuento con el consentimiento de las personas incluidas en este archivo para importar sus datos y enviarles comunicaciones multicanal (email, WhatsApp, SMS)."* (Certifico que tenho o consentimento das pessoas deste arquivo para importar seus dados e enviar comunicações multicanal) e clique em "Importar".

5. **Ligue cada coluna ao seu campo na AFRUS.** Para cada coluna do seu arquivo ("Datos archivos importados", dados dos arquivos importados), escolha a qual dado da AFRUS ela corresponde ("Campos de AFRUS", campos da AFRUS). Por exemplo: sua coluna "Mail" vai com e-mail. Assim a AFRUS sabe onde guardar cada dado.
   ![Tela para ligar as colunas do arquivo aos campos da AFRUS](img/como-importar-un-archivo-05.webp)

6. **Coloque uma tag (opcional).** Em **Tag** você pode escrever uma etiqueta para todas as pessoas do arquivo, por exemplo o nome do evento onde você as conheceu.

7. **Só para doações, preencha:** a moeda (**Selección de moneda**), o status das doações (**Estatus de la transacción**: Exitosa/Bem-sucedida, Pendiente/Pendente, Fallida/Falhou ou Reembolsado) e a **Campaña** (Campanha) a que pertencem. A caixa **Disparar eventos** já vem marcada; deixe assim se quiser que essas doações sejam compartilhadas com os sistemas conectados à AFRUS.

8. **Envie.** Clique em "Siguiente" (Próximo) e depois em "Enviar". Você verá *"¡Listo!"* (Pronto!); clique em "Aceptar" (OK).

Ao terminar, sua importação aparece na lista. Primeiro ela mostra **En cola** (Na fila) ou **Procesando** (Processando) e, quando termina, **Finalizado** (Finalizado) ou **Finalizado con errores** (Finalizado com erros). Dentro do console você verá o aviso *"Importación finalizada"* (Importação finalizada).

> **Dá para desfazer?** Não há um botão para desfazer uma importação. Se você importar doações duas vezes, elas ficam repetidas. Revise bem o arquivo antes de enviar.

### O que considerar ao importar (versão anterior)

**Sobre o arquivo:**

- **Use só a primeira planilha.** Se seu Excel tem várias abas, a AFRUS só lê a primeira.
- **A primeira linha deve ter os títulos** de cada coluna (Nome, E-mail, Valor…).
- **Escreva as datas como dia/mês/ano**, por exemplo 25/10/2026.

**Dados obrigatórios:**

| Se você importa… | Seu arquivo deve ter |
|---|---|
| **Leads** (contatos) | E-mail e nome |
| **Transacciones** (doações) | Valor (só números), e-mail e nome |

Se faltar o e-mail, a tela deixa você continuar, mas todas as linhas falham. Confira se você o ligou ao campo certo.

**Sobre nomes, telefones e documentos:**

- **Nome e sobrenome:** você pode usar uma só coluna com o nome completo ou colunas separadas para nome e sobrenome. A AFRUS aceita as duas formas. Para que as informações fiquem salvas corretamente na AFRUS, o melhor é sempre enviar nome e sobrenome em colunas separadas.
- **Telefones:** devem ter o código do país e o sinal "+".
- **Tipo de documento:** escreva o número que corresponde a cada tipo:
  - National Identification Document: **4**
  - CPF: **8** (Brasil)
  - CNPJ: **9**
  - NIE: **13** (Espanha)
  - NIF: **14** (Espanha)
  - Passport: **1**
  - Cédula de ciudadanía: **16**
  - Cédula de extranjería: **17**
  - RUC: **18**

**Pessoas repetidas:**

- A AFRUS reconhece cada pessoa pelo **e-mail**. Se ela já existe, é **atualizada** com os dados do arquivo que não estejam vazios. Se não existe, é criada.

**Doações repetidas:**

- Cada linha cria uma doação nova. **Se você subir o mesmo arquivo duas vezes, as doações ficam duplicadas.**

> **Importante, permissões de contato:** ao importar, a AFRUS marca cada pessoa do arquivo como **aceitando comunicações por todos os canais**, mesmo que antes tenha pedido para sair. Por isso, inclua só pessoas que deram permissão e tire do arquivo quem pediu para não receber mensagens.

**O que a AFRUS adiciona sozinha:**

- Cada pessoa importada recebe uma tag automática com a data e a hora da importação (começa com "import-"). Assim você sempre sabe de qual importação ela veio.
- As doações importadas não enviam avisos para sua equipe.

### Resultados de uma importação (versão anterior)

Na lista de **Data > Importaciones > Clásico** (Importações > Clássico), ou **Data > Importaciones** se você não vê Clásico e Avanzado, você vê todas as suas importações com o **Status**, o **Archivo** (Arquivo), a **Fecha** (Data) e quem fez (**Importación por**, Importado por). Por padrão aparecem as do mês; você pode buscar e mudar as datas.
![Lista de importações com as colunas Status, Archivo, Fecha e Importación por](img/como-importar-un-archivo-01.webp)

| Status | O que significa |
|---|---|
| **En cola** (Na fila) | Esperando a vez |
| **Procesando** (Processando) | A AFRUS está carregando |
| **Finalizado** | Terminou sem erros |
| **Finalizado con errores** (com erros) | Algumas linhas (ou todas) não puderam ser carregadas |

**Se mostrar "Finalizado con errores":**

1. **Abra os erros.** Clique no lápis dessa importação. Você verá as linhas que falharam.
2. **Corrija o arquivo.** Por enquanto, corrigir as linhas nessa tela e reenviá-las não funciona. O mais seguro é corrigir essas linhas no seu arquivo e importar de novo **só essas linhas**.

> **Importante:** "Finalizado con errores" aparece tanto se falharam poucas linhas quanto se falharam todas. Sempre revise o detalhe.

Cada usuário vê só as importações que ele fez. Se não encontrar uma, pergunte à pessoa da sua equipe que a subiu.

### Perguntas frequentes (versão anterior)

**Quantas linhas posso subir?**
O arquivo pode ter até 20 MB. Não há limite de linhas.

**Recebo um e-mail quando a importação termina?**
Não. O aviso *"Importación finalizada"* aparece dentro do console.

---

> **[Voltar ao índice da seção](./README.md)** · **[Voltar ao índice geral](../README.md)**

*Última atualização: 2026-12-21*
