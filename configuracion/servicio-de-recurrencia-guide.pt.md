# Guia do Serviço de recorrência

Com este guia você vai saber o que é o Serviço de recorrência, para que ele serve, como configurar quando suas doações recorrentes são cobradas, o que acontece quando uma cobrança falha e quando uma assinatura passa para Churn, como ler o exemplo da tela, como restaurar os valores padrão e como ativar o modo manual.

*Módulo: Configuración (Configurações) · Menu: **Configuración > Pagos > Servicio de recurrencia** (Pagamentos > Serviço de recorrência) · Público: administradores da organização*

> **Sobre os nomes de tela neste guia:** botões, campos e menus estão escritos exatamente como aparecem na versão em espanhol do console, seguidos entre parênteses do nome que você vê na versão em português.

---

## O que é o Serviço de recorrência

**É a tela onde você configura como a AFRUS faz as cobranças automáticas das suas doações mensais e recorrentes.** Na tela, ela aparece com o título **Configuración del Motor de Recurrencia** (Configurações do Motor de Recorrência) e o texto *"Configure o comportamento de cobrança automática da sua organização."*

A tela tem três blocos:
- **Cuándo se cobra** (Quando a cobrança é feita): em quais dias do mês as cobranças são feitas.
- **Qué pasa si un cobro falla** (Quando uma cobrança falha): quantas vezes e em quais dias se tenta de novo, e quantos ciclos seguidos podem falhar antes de a assinatura passar para **Churn**.
- **Ejemplo con esta configuración** (Exemplo com esta configuração): uma tabela que mostra como ficariam as cobranças e novas tentativas de um doador com as opções que você escolheu, antes de salvar.

No canto superior direito você verá uma etiqueta: **Por defecto** (Padrão) se usa a configuração original da AFRUS, ou **Personalizada** se mudou algo.

**Valores padrão.** Se você nunca mudou a configuração, a tela mostra:
- **Modo mejorado** (Modo aprimorado): **Charities**, com os dias de cobrança **1, 7, 15 e 21**.
- **Modo de reintento** (Modo de nova tentativa): **Charities retries**, com **Días consecutivos** (Dias consecutivos).
- **Reintentos por ciclo** (Novas tentativas por ciclo): 4.
- **Reintentos entre días de cobro** (Novas tentativas entre dias de cobrança): 2.
- **Ciclos fallidos antes de churn** (Ciclos com falha antes do churn): 12.

> **Importante:** esta configuração vale para as doações recorrentes que a AFRUS cobra. Se o seu gateway cobra as assinaturas por conta própria (por exemplo Stripe, PayU ou Pagar.me), é o gateway que decide quando cobrar.

**Frequências:** a periodicidade não é mais configurada aqui. Cada assinatura é cobrada com a frequência que o doador escolheu no formulário (mensal, trimestral, semestral ou anual). As frequências que você oferece são escolhidas em cada widget.

## Para que serve

- **Escolher quando cobrar:** com o modo **Standard**, nos dias de cobrança da sua organização (**Charities**) ou só quando sua organização cria a cobrança (**Manual**).
- **Decidir o que acontece se uma cobrança falha:** quantas vezes se tenta de novo dentro do mês e em quais dias.
- **Decidir quantos ciclos seguidos sem cobrança você aceita** antes de uma assinatura passar para **Churn**.
- **Ver um exemplo de como ficariam as cobranças** antes de salvar, para evitar surpresas.
- **Voltar à configuração original** com um único botão, se algo não convencer.

## Antes de começar

- **Você precisa de acesso a Configuración** (Configurações) da sua organização. Para abri-la, clique no ícone do seu usuário (canto superior direito) e escolha **Ajustes de organización** (Configurações da organização).
   ![Menu do usuário aberto com a opção Ajustes de organización](img/como-abrir-ajustes-de-organizacion-01.webp)
- **As mudanças não são imediatas:** a tela avisa *"Los cambios se aplicarán a los próximos ciclos de cobro."* (As alterações serão aplicadas nos próximos ciclos de cobrança.)

---

# Passo a passo

## Como configurar o Serviço de recorrência

1. **Abra a tela.** Vá em **Configuración > Pagos > Servicio de recurrencia**. Você verá o título **Configuración del Motor de Recurrencia**, a etiqueta **Por defecto** ou **Personalizada** e os blocos **Cuándo se cobra**, **Qué pasa si un cobro falla** e **Ejemplo con esta configuración**.
   ![Tela Configuración del Motor de Recurrencia com Modo mejorado, Días de cobro (Charities) e Modo de reintento](img/como-configurar-el-servicio-de-recurrencia-01.webp)
   <!-- captura desactualizada: la pantalla ahora tiene tres bloques (incluye Ejemplo con esta configuración) y la etiqueta Por defecto / Personalizada -->

2. **Escolha quando cobrar.** Em **Modo mejorado** (Modo aprimorado), escolha **Standard**, **Charities** ou **Manual**. Abaixo, você verá uma explicação da opção escolhida.
   - **Standard:** cada cobrança fica no mesmo dia do mês da anterior (ou no dia de cobrança fixo da assinatura, se houver). Não usa os dias de cobrança da sua organização.
   - **Charities** (recomendado): as cobranças passam para os dias de cobrança da sua organização.
   - **Manual:** a AFRUS não cria nem tenta de novo cobranças (veja "Como ativar o modo manual").
   - Em **Standard** e **Charities**, se um dia não existe no mês (por exemplo o 31), a cobrança é feita no último dia do mês.
   ![Lista Modo mejorado aberta com Standard, Charities e Manual](img/como-configurar-el-servicio-de-recurrencia-02.webp)

3. **Se escolheu Charities, marque os dias de cobrança.** Em **Días de cobro (Charities)** (Dias de cobrança (Charities)), selecione os dias do mês em que as cobranças serão feitas (entre 1 e 28). A cada mês, a cobrança passa para o dia de cobrança mais próximo antes do dia da cobrança anterior, até chegar ao mais cedo, onde fica. Por exemplo, com os dias 1, 10 e 15, um doador que entrou no dia 20 é cobrado no dia 15, depois no 10 e depois no dia 1 de cada mês.
   - Se você tinha salvo um dia 29, 30 ou 31, ele aparece em vermelho com o aviso *"Los días de cobro deben estar entre 1 y 28."* (Os dias de cobrança devem estar entre 1 e 28.) Tire-o e escolha outro dia.
   - Deixe pelo menos um dia marcado.

4. **Decida o que acontece se uma cobrança falha.** Em **Modo de reintento** (Modo de nova tentativa), escolha **Charities retries** (recomendado) ou **Standard retries**. Nos dois casos, uma cobrança com falha é tentada de novo só dentro do mesmo mês; se o mês termina sem uma cobrança aprovada, esse mês não é cobrado depois.
   - **Charities retries:** com dias consecutivos, depois das novas tentativas entre dias de cobrança, a próxima espera o próximo dia de cobrança.
   - **Standard retries:** tenta de novo nos dias seguintes ou nas datas que você escolher, sem esperar os dias de cobrança.
   - **Se você escolheu Standard no passo 2,** o **Modo de reintento** fica fixo em **Standard retries** e em cinza, com o aviso *"En modo Standard solo se puede usar Standard retries. Para elegir otro modo de reintento, cambia el modo mejorado a Charities."* (O modo Standard permite apenas Standard retries. Para escolher outro modo de nova tentativa, mude o modo aprimorado para Charities.)
   ![Lista Modo de reintento aberta com Charities retries e Standard retries](img/como-configurar-el-servicio-de-recurrencia-03.webp)
   <!-- captura pendiente: como-configurar-el-servicio-de-recurrencia-05 — Modo mejorado en Standard con Modo de reintento fijo en Standard retries (gris) y su aviso -->

5. **Defina as novas tentativas.** Em **Días de reintento** (Dias de nova tentativa), escolha como elas se distribuem:
   - **Días consecutivos** (Dias consecutivos): tenta de novo nos dias seguintes à cobrança com falha, uma por dia. Indique também **Reintentos por ciclo** (Novas tentativas por ciclo): quantas vezes se tenta de novo, sem contar a cobrança original (por exemplo, 4 novas tentativas são até 5 tentativas no ciclo).
   - **Fechas específicas** (Datas específicas): marque em **Fechas específicas de reintento** (Datas específicas de nova tentativa) os dias do mês em que haverá uma nova tentativa (escolha pelo menos um). Com esta opção, as novas tentativas por ciclo não se aplicam.
   - **Reintentos entre días de cobro** (Novas tentativas entre dias de cobrança) aparece só com **Charities**, **Charities retries** e **Días consecutivos**: quantas novas tentativas seguidas são feitas depois de cada dia de cobrança antes que a próxima passe para o próximo dia de cobrança. As novas tentativas por ciclo continuam limitando o ciclo inteiro.
   ![Lista Días de reintento aberta com Días consecutivos e Fechas específicas](img/como-configurar-el-servicio-de-recurrencia-04.webp)

6. **Indique os ciclos com falha antes do churn.** Em **Ciclos fallidos antes de churn** (Ciclos com falha antes do churn), escreva quantos ciclos de cobrança seguidos podem falhar antes de a assinatura passar para **Churn** (um número inteiro entre 1 e 36; o padrão é 12). Uma cobrança aprovada reinicia a contagem. Assim você decide por quanto tempo a AFRUS continua tentando cobrar um doador cujo cartão não funciona.
   <!-- captura pendiente: como-configurar-el-servicio-de-recurrencia-06 — bloque Qué pasa si un cobro falla con el campo Ciclos fallidos antes de churn y su texto de ayuda -->

7. **Confira o exemplo.** Em **Ejemplo con esta configuración** (Exemplo com esta configuração) você verá uma tabela com um doador cujo cartão é recusado em todas as tentativas do mês: cada linha indica o **Día** (Dia), a **Intento** (Tentativa: **Cobro mensual** / Cobrança mensal, **Reintento 1** / Nova tentativa 1, **Reintento 2** / Nova tentativa 2…) e o **Motivo** (por exemplo *"Día de cobro"* / Dia de cobrança ou *"Día siguiente al intento anterior"* / Dia seguinte à tentativa anterior). A última linha mostra a **Siguiente cobro mensual** (Próxima cobrança mensal) e por que as novas tentativas daquele mês terminam. A tabela muda assim que você altera uma opção, então você confere o resultado antes de salvar.
   <!-- captura pendiente: como-configurar-el-servicio-de-recurrencia-07 — tarjeta Ejemplo con esta configuración con las columnas Día, Intento y Motivo -->

8. **Salve as mudanças.** Clique em "Guardar" (Salvar). Elas serão aplicadas aos próximos ciclos de cobrança. Se algum campo estiver em vermelho (por exemplo um número fora do intervalo, com o aviso *"Ingresa un número entero entre…"* / Informe um número inteiro entre…), o botão "Guardar" fica cinza até você corrigir.

> **Dá para desfazer?** Sim. Você pode mudar as opções quando quiser, ou voltar à configuração original (veja "Como restaurar os valores padrão").

> **Atenção:**
> - Quando uma assinatura chega aos **Ciclos fallidos antes de churn**, ela passa para o status **Churn**: não pode mais ser cobrada e só volta se o doador mudar o meio de pagamento. Na assinatura, você pode enviar a ele um link para cadastrar um cartão novo (veja o [guia de Assinaturas](../suscripciones/suscripciones-guide.pt.md)).
> - A explicação de **Charities retries** na tela ainda diz que a assinatura é cancelada depois de 12 meses sem cobrança. O que vale é o número que você colocar em **Ciclos fallidos antes de churn**, e a assinatura passa para **Churn**.
> - Se a AFRUS não conseguir salvar a configuração (por exemplo, porque um dos seus gateways não aceita o modo escolhido), você verá uma mensagem com o motivo e a configuração anterior é mantida.
> - Você pode colocar uma única assinatura em um modo diferente do da sua organização a partir do detalhe dela, na seção **Modo de recurrencia** (Modo de recorrência). Explicamos no [guia de Assinaturas](../suscripciones/suscripciones-guide.pt.md).

## Como restaurar os valores padrão

Use se você mudou a configuração e quer voltar à original da AFRUS.

1. **Abra a tela.** Vá em **Configuración > Pagos > Servicio de recurrencia**.

2. **Clique em "Restaurar valores por defecto"** (Restaurar padrões). Fica no canto inferior esquerdo, em vermelho.

3. **Confirme.** Leia o aviso *"¿Estás seguro de que deseas restaurar la configuración por defecto? Se eliminará tu configuración personalizada."* (Tem certeza de que deseja restaurar a configuração padrão? Sua configuração personalizada será excluída.) e clique em "Confirmar". Se mudar de ideia, clique em "Cancelar".
   <!-- captura pendiente: como-restaurar-los-valores-por-defecto-01 — diálogo de confirmación de Restaurar valores por defecto con los botones Cancelar y Confirmar -->

Ao terminar, a etiqueta do topo passa para **Por defecto** (Padrão) e a tela mostra os valores padrão.

> **Dá para desfazer?** Sua configuração personalizada é excluída. Para recuperá-la, você terá que escolher as opções de novo e salvar.

## Como ativar o modo manual

Use se sua organização quer decidir ela mesma quando cada mês é cobrado, em vez de a AFRUS cobrar pelo calendário.

1. **Abra a tela.** Vá em **Configuración > Pagos > Servicio de recurrencia**.
   ![Lista Modo mejorado aberta com Standard, Charities e Manual](img/como-activar-el-modo-manual-01.webp)

2. **Escolha Manual.** Em **Modo mejorado**, escolha **Manual**. A tela explica: *"El motor no crea ni reintenta cobros. Alguien de tu organización crea el cobro de cada mes. Si nadie lo hace, el mes no se cobra."* (O motor não cria nem tenta de novo cobranças. Alguém da sua organização cria a cobrança de cada mês. Se ninguém fizer, o mês não é cobrado.) No lugar das novas tentativas, você verá que essa configuração não se aplica no modo manual, e **Ciclos fallidos antes de churn** e o exemplo desaparecem (no modo manual uma assinatura não passa para Churn por falta de cobrança). O valor que você tinha salvo é mantido para quando voltar a outro modo.
   ![Modo mejorado em Manual com a explicação e os botões Guardar e Restaurar valores por defecto](img/como-activar-el-modo-manual-02.webp)

3. **Salve.** Clique em "Guardar". Uma mensagem avisa que o novo modo está sendo aplicado às suas assinaturas em segundo plano (às vezes indica quantas).

> **Dá para desfazer?** Sim, você pode voltar para **Standard** ou **Charities** quando quiser. A próxima cobrança será no próximo dia de cobrança, e **os meses pulados no modo manual nunca são cobrados depois**.

> **Atenção:**
> - Ao passar para o manual, as cobranças futuras já agendadas das assinaturas são canceladas. Cobranças com data de hoje ou anterior e boletos ficam como estão.
> - No modo manual, uma cobrança recusada só falha essa cobrança: não há nova tentativa e a assinatura não é pausada nem cancelada.
> - Assinaturas com **Pix Automático** (só no Brasil) são cobradas pelo gateway em uma data fixa e não podem ficar no modo manual. Alguns gateways com data de cobrança fixa também não aceitam: se for o seu caso, a tela avisa ao salvar.
> - Ative este modo só se sua organização já definiu como vai criar a cobrança de cada mês. Se tiver dúvidas, fale com a equipe da AFRUS antes de mudar.

---

## E-mails que seus doadores recebem

Quando você envia a um doador o link para atualizar o cartão, a AFRUS manda um e-mail, e outro de confirmação quando ele atualiza. Você pode criar esses e-mails com a sua marca em **Correos de servicio** (E-mails de serviço). Explicamos no [guia de E-mails de serviço](./correos-de-servicio-guide.pt.md).

---

## Perguntas frequentes

**A que horas as cobranças são feitas?**
Começam às 5h, mas são processadas em filas e o horário pode variar um pouco.

**Onde escolho se uma doação é mensal, trimestral, semestral ou anual?**
Não mais nesta tela. Cada assinatura é cobrada com a frequência escolhida no formulário. As frequências que você oferece são configuradas em cada widget.

**Quantas vezes uma cobrança com falha é tentada de novo?**
Com **Días consecutivos**, depende de **Reintentos por ciclo**: o número não conta a cobrança original, então 4 novas tentativas são até 5 tentativas no ciclo. Com **Fechas específicas**, há uma nova tentativa em cada data que você marcou.

**O que acontece quando uma assinatura chega aos ciclos com falha antes do churn?**
Ela passa para o status **Churn**: não pode mais ser cobrada e só volta se o doador mudar o meio de pagamento. Uma cobrança aprovada antes de chegar a esse número reinicia a contagem.

**Por que não consigo mudar o modo de nova tentativa?**
Porque você escolheu **Standard** em **Modo mejorado**. Nesse modo só é possível usar **Standard retries**. Para escolher outro, mude o modo aprimorado para **Charities**.

**Por que um dia de cobrança aparece em vermelho?**
Os dias de cobrança devem estar entre 1 e 28. Se você tinha salvo um 29, 30 ou 31, tire-o e escolha outro dia; enquanto isso, não será possível salvar.

**Por que o exemplo não coincide com um doador específico?**
O exemplo usa um doador imaginário em um mês de 31 dias. Serve para ver a lógica da sua configuração; as datas reais de cada doador dependem do dia de cobrança dele e do mês.

**As mudanças afetam as assinaturas que já existem?**
Sim, a partir dos próximos ciclos de cobrança.

**O que acontece com os meses que não foram cobrados no modo manual?**
Não são cobrados depois, nem se você voltar para Standard ou Charities.

**Qual e-mail o doador recebe se eu não criar um?**
Ele recebe o texto da AFRUS. Você pode criar o seu em **Correos de servicio** (veja o [guia de E-mails de serviço](./correos-de-servicio-guide.pt.md)).

---

> **[Voltar ao índice da seção](./README.md)** · **[Voltar ao índice geral](../README.md)**

*Última atualização: 2026-12-21*
