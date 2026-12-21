# Guia de Pix e boletos Pagar.me

Com este guia você vai poder acompanhar as cobranças por Pix, boleto Pagar.me e Pix Automático que gera para um segmento, baixar o arquivo com cada cobrança e conferir quem pagou.

*Módulo: Trackers · Menu: **Trackers > Pix**, **Trackers > Boletos Pagar.me** e **Trackers > Pix Automático** · Público: equipes de captação e financeiro de organizações no Brasil*

> **Sobre os nomes de tela neste guia:** botões, campos e menus estão escritos exatamente como aparecem na versão em espanhol do console, com o nome do console em português entre parênteses quando ajuda.

> **Importante:** estes três trackers só aparecem nas organizações com país Brasil. Se a sua organização é do Brasil e você não os vê no menu, peça a ativação ao seu CSM.

---

## O que são os trackers de Pix e boletos Pagar.me

**São três telas que mostram os processos de cobrança que você criou para um segmento de pessoas, com o andamento, o resultado de cada pessoa e o arquivo para enviar as cobranças.**

Quando você cobra um segmento em **Data > Segmentos > Básico** com a ação "Generar Pix o boleto Pagar.me" (Gerar Pix ou boleto Pagar.me), a AFRUS cria uma cobrança por pessoa em segundo plano. Cada tipo de cobrança tem o seu tracker:

| Tracker | Título da tela | O que mostra |
|---|---|---|
| **Trackers > Pix** | **Procesos de generación de Pix** (Processos de geração de Pix) | Pix únicos: cada pessoa recebe um código Pix copia e cola, válido pelo prazo que você escolheu |
| **Trackers > Boletos Pagar.me** | **Procesos de generación de boletos Pagar.me** (Processos de geração de boletos Pagar.me) | Boletos únicos emitidos pela Pagar.me, com linha digitável e PDF |
| **Trackers > Pix Automático** | **Procesos de Pix Automático** (Processos de Pix Automático) | Assinaturas mensais por Pix Automático: o doador paga o primeiro mês ao escanear o QR e autoriza o débito mensal no banco |

Os boletos do banco Itaú (arquivo remessa) não estão aqui: são acompanhados em **Trackers > Boletos Itaú** (veja o [guia do Boleto Itaú](../follow-up/boleto-itau-guide.pt.md)).

## Para que servem

- **Saber se o processo terminou** e quantas cobranças foram geradas, sem recarregar: a tela se atualiza a cada 10 segundos.
- **Baixar o arquivo com todas as cobranças** (CSV ou Excel) para enviá-las a cada pessoa com as suas próprias ferramentas, como WhatsApp ou e-mail.
- **Ver quem pagou e quem não pagou**, pessoa por pessoa, nos últimos 30 dias.
- **Entender por que alguém ficou de fora**: cada pessoa sem cobrança tem o seu motivo (por exemplo, *"Sin CPF/CNPJ válido"* (Sem CPF/CNPJ válido)).

## Antes de começar

- **Sua organização precisa ser do Brasil.**
- **As cobranças são criadas em Segmentos.** O passo a passo para gerá-las está no [guia de Segmentos básicos](../data/segmentos-basico-guide.pt.md), na ação "Generar Pix o boleto Pagar.me" (Gerar Pix ou boleto Pagar.me). Essa ação exige a permissão para operações bancárias de transações.
- **Sua organização precisa de um gateway ativo para cada método:** um gateway Pix para Pix, Pagar.me para boletos e Infopago para Pix Automático. Se não tiver, peça ao suporte da AFRUS.

---

# Passo a passo

## Como acompanhar um processo

1. **Abra o tracker.** Entre em **Trackers > Pix**, **Trackers > Boletos Pagar.me** ou **Trackers > Pix Automático**, conforme a cobrança que você gerou. Você também chega pelo botão "Ver procesos" (Ver processos) da janela que aparece ao gerar as cobranças.

   <!-- captura pendiente: como-seguir-un-proceso-de-pix-o-boletos-01 — pantalla Procesos de generación de Pix con las cuatro tarjetas y la tabla de procesos (Trackers > Pix) -->

2. **Veja o resumo dos últimos 30 dias.** Os quatro cartões de cima somam todos os processos desse tracker nos últimos 30 dias:

   | Tracker | Cartões |
   |---|---|
   | Pix | **Pix generados (30 días)** (Pix gerados (30 dias)), **Pagados** (Pagos), **Sin pagar** (Não pagos), **No generados** (Não gerados) |
   | Boletos Pagar.me | **Boletos generados (30 días)** (Boletos gerados (30 dias)), **Pagados**, **Sin pagar** (Sem pagar), **No generados** |
   | Pix Automático | **QR generados (30 días)** (QR gerados (30 dias)), **Meses pagados** (Meses pagos), **Sin pagar**, **No generados** |

3. **Encontre o seu processo na tabela.** Cada linha é um processo: **ID**, **Segmento** (ou *"Segmento sin guardar"* (Segmento não salvo) se você cobrou sem salvar o segmento), **Estado** (Status), **Generados / personas** (Gerados / pessoas), **Fallidos** (Falhas), **Monto** (Valor), **Vigencia** (Validade) (Pix) ou **Vencimiento** (boletos), **Pasarela** (Gateway), **Creado por** (Criado por) com a data, e **Archivo** (Arquivo).

4. **Confira o status.** Enquanto gera, o processo mostra **Generando** (Gerando) com a porcentagem de andamento. Quando termina, passa para **Completado** (Concluído) ou **Completado con errores** (Concluído com erros) (veja a tabela **Status de um processo**). Não precisa recarregar: a tela se atualiza a cada 10 segundos.

5. **Confira o valor.** A coluna **Monto** diz *"Por donante · por defecto R$ …"* (Por doador · padrão R$ …): cada pessoa paga o próprio valor, se tiver, e o valor padrão é cobrado de quem não tiver.

Ao terminar, você verá os botões do arquivo na coluna **Archivo**.

## Como baixar o arquivo e enviar as cobranças

1. **Espere o processo terminar.** Até lá, a coluna **Archivo** (Arquivo) diz *"Disponible al terminar"* (Disponível ao terminar).

2. **Baixe o arquivo.** Na linha do processo, clique em "CSV" ou "Excel". Também pode abrir o detalhe com "Ver detalle" (Ver detalhe) e clicar em "Descargar CSV" (Baixar CSV) ou "Descargar Excel" (Baixar Excel).

   <!-- captura pendiente: como-descargar-los-pix-de-un-segmento-02 — fila de un proceso Completado con los botones CSV y Excel en la columna Archivo (Trackers > Pix) -->

3. **Envie cada cobrança para a sua pessoa.** O arquivo traz uma linha por pessoa com a sua cobrança: o código Pix copia e cola (Pix), a linha digitável e o PDF (boletos) ou o QR (Pix Automático). Use-o com as suas próprias ferramentas de envio, por exemplo uma lista de WhatsApp ou um e-mail.

> **Importante:** o arquivo baixado leva o CPF completo de cada pessoa, porque as ferramentas de envio precisam dele. Na tela o CPF aparece mascarado. Guarde o arquivo em um lugar seguro e compartilhe só com quem precisar.

> **Importante:** no Pix Automático o QR vale 72 horas. Envie o quanto antes para que a pessoa pague o primeiro mês e autorize o débito mensal.

> **Pendente de confirmação:** se a Pagar.me também envia o boleto para o e-mail do doador. Enquanto isso, envie você mesmo com a linha digitável ou o PDF do arquivo.

## Como ver o detalhe por pessoa

1. **Abra o detalhe.** Na linha do processo, clique em "Ver detalle" (Ver detalhe). Abre **Proceso #número** (Processo #número).

   <!-- captura pendiente: como-ver-el-detalle-de-un-proceso-de-pix-01 — detalle Proceso # de Pix con el filtro Todos / Generados / Pagados / No generados y la columna Pix copia e cola -->

2. **Filtre.** Escolha **Todos**, **Generados** (Gerados), **Pagados** (Pagos) ou **No generados** (Não gerados).

3. **Confira cada pessoa.** A tabela mostra **Persona** (Pessoa), **CPF** (mascarado), **Estado** (Status) e, conforme o tracker:
   - **Pix:** **Pix copia e cola** (com o botão "Copiar") e **Vence**.
   - **Boletos Pagar.me:** **Línea digitable** (Linha digitável), **PDF** (com "Abrir PDF") e **Vence**.

     <!-- captura pendiente: como-ver-el-detalle-de-un-proceso-de-pix-03 — detalle de un proceso de Boletos Pagar.me con Línea digitable y Abrir PDF (Trackers > Boletos Pagar.me) -->

   - **Pix Automático:** a **Suscripción** (Assinatura) criada para cada pessoa.

     <!-- captura pendiente: como-ver-el-detalle-de-un-proceso-de-pix-04 — detalle de un proceso de Pix Automático con los estados Autorizado y Pagó el primer mes, sin autorizar (Trackers > Pix Automático) -->

   Em Pix e boletos, a coluna **Donación** (Doação) leva à transação.

4. **Copie uma cobrança se precisar reenviar a uma só pessoa.** No Pix, clique em "Copiar" ao lado do código; nos boletos, clique em "Abrir PDF".

5. **Veja por que alguém não tem cobrança.** Em **No generados**, a coluna **Motivo** diz por que a pessoa foi ignorada (veja a tabela **Motivos frequentes**).

---

## Status de um processo

| Status | O que significa | O que você pode fazer |
|---|---|---|
| **En cola** (Na fila) | O processo espera a sua vez | Esperar |
| **Generando** (Gerando) | A AFRUS está criando as cobranças; você verá a porcentagem | Esperar |
| **Completado** (Concluído) | Terminou e todas as cobranças possíveis foram geradas | Baixar o arquivo |
| **Completado con errores** (Concluído com erros) | Terminou, mas algumas cobranças falharam | Baixar o arquivo e conferir os **No generados** no detalhe |
| **Fallido** (Falhou) | O processo não conseguiu terminar | Revisar o segmento e gerar de novo; se acontecer de novo, falar com o suporte da AFRUS com o **ID** |

## Status por pessoa

| Status | O que significa |
|---|---|
| **Pendiente** (Pendente) | A cobrança foi gerada e ainda não foi paga |
| **Pagado** (Pago) | A pessoa pagou |
| **Vencido** | O Pix ou o boleto venceu sem pagamento |
| **Fallido** (Falhou) | O gateway não conseguiu gerar a cobrança |
| **No generado** (Não gerado) | A pessoa foi ignorada (veja o **Motivo**) |
| **Autorizado** | Pix Automático: a pessoa autorizou o débito mensal |
| **Pagó el primer mes, sin autorizar** (Pagou o 1º mês, sem autorização) | Pix Automático: pagou o primeiro mês, mas não autorizou o débito mensal |

## Motivos frequentes

| Motivo | O que fazer |
|---|---|
| *"Sin CPF/CNPJ válido"* (Sem CPF/CNPJ válido), *"Sin email"* (Sem e-mail), *"Sin dirección completa (CEP y calle)"* (Sem endereço completo (CEP e rua)), *"Sin nombre"* (Sem nome) | Completar os dados da pessoa e cobrar de novo |
| *"Ya tiene un Pix vigente"* (Já tem um Pix válido) / *"Ya tiene un boleto vigente"* (Já tem um boleto vigente) | Esperar vencer ou enviar a cobrança que ela já tem |
| *"Ya tiene una suscripción activa"* (Já tem uma assinatura ativa) / *"Ya pagó un Pix este mes"* (Já pagou um Pix neste mês) | Nada: a AFRUS evita cobrar duas vezes |
| *"Sin monto propio ni monto por defecto"* (Sem valor próprio nem valor padrão) / *"Monto propio inválido o menor al mínimo"* (Valor próprio inválido ou abaixo do mínimo) | Revisar o valor da pessoa ou o valor padrão |
| *"Donante eliminado o en cuarentena"* (Doador excluído ou em quarentena) | Revisar a pessoa em **Personas** (Pessoas) |
| *"La pasarela no respondió"* (O gateway não respondeu) / *"Rechazado por la pasarela"* (Recusado pelo gateway) | Tentar mais tarde; se acontecer de novo, falar com o suporte da AFRUS |

## Com que frequência é atualizado

- **A tela se atualiza sozinha a cada 10 segundos.** Você não precisa recarregar.
- **Os cartões de cima** somam os últimos 30 dias.
- **A geração é feita em segundo plano** e pode levar alguns minutos. Você pode fechar a janela de geração: o processo continua.

## Limitações conhecidas

- **A AFRUS não envia os Pix nem os QR do Pix Automático ao doador.** Você baixa o arquivo e envia.
- **Só aparecem as cobranças geradas a partir de um segmento.** Um Pix ou boleto criado para uma só pessoa não aparece nestes trackers.
- **As assinaturas mensais com boleto criadas a partir de um segmento não aparecem nestes trackers.**
- **Há um máximo de pessoas por processo.** Se o segmento for maior, a janela de geração pede para dividi-lo.

## Perguntas frequentes

**Por que não vejo estes trackers no menu?**
Porque só aparecem nas organizações com país Brasil. Se a sua organização é do Brasil e você não os vê, peça a ativação ao seu CSM.

**Por que não vejo meus Pix em Procesos en ejecucion (Processos em execução)?**
Porque as cobranças por segmento têm o seu próprio tracker. **Trackers > Procesos en ejecucion** (Trackers > Processos em execução) só mostra ações em massa, como etiquetas ou exclusões.

**Qual é a diferença para o Boleto Itaú?**
No Boleto Itaú, a AFRUS prepara um arquivo remessa e o banco Itaú emite os boletos. Nos Boletos Pagar.me, o gateway emite cada boleto e entrega a linha digitável e o PDF.

**O arquivo tem dados pessoais?**
Sim. Tem o CPF completo e a cobrança de cada pessoa. Trate-o com cuidado.

---

> **[Voltar ao índice da seção](./README.md)** · **[Voltar ao índice geral](../README.md)**

*Última atualização: 2026-12-21*
