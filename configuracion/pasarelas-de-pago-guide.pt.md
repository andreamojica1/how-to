# Guia de Gateways de pagamento

Com este guia você vai entender o que são os gateways de pagamento na AFRUS, para que você precisa deles, como ler a tela de gateways, como ativar o Cover Your Cost para que seus doadores possam cobrir a taxa e como pedir que um gateway seja conectado ou alterado.

*Módulo: Configuración (Configurações) · Menu: **Configuración > Pagos > Pasarelas de pago** (Pagamentos > Gateways de pagamento) · Público: administração e equipes de captação*

> **Sobre os nomes de tela neste guia:** botões, campos e menus estão escritos exatamente como aparecem na versão em espanhol do console, seguidos entre parênteses do nome que você vê na versão em português.

---

## O que são os gateways de pagamento

**Um gateway de pagamento é o serviço que cobra as doações da sua organização.** É ele que processa o cartão, o Pix, o boleto ou outro meio de pagamento que o doador usa.

Os gateways são configurados uma vez para toda a organização, em **Configuración > Pagos > Pasarelas de pago**. Para abrir **Configuración** (Configurações), clique no ícone do seu usuário (canto superior direito) e escolha **Ajustes de organización** (Configurações da organização).

A tela tem o título **Pasarelas de Pago** (Gateways de Pagamento), com o texto *"Configure suas integrações de gateways de pagamento."* Cada gateway aparece em uma linha com:
- o nome e o logo;
- o status: **Configurada** (Configurado: já conectado para sua organização) ou **No configurada** (Não configurado);
- o botão "Configurar", que abre a janela desse gateway;
- no Itaú e no PTESA, também o botão "Registros".

Alguns gateways novos têm a etiqueta **Beta**.

![Tela Pasarelas de pago com a lista de gateways, o status de cada um e o botão Configurar](img/que-son-las-pasarelas-de-pago-01.webp)

> **Importante:** a lista só aparece se o seu usuário tem permissão para administrar os gateways de pagamento da organização. Se a tela aparecer vazia, peça acesso a um administrador da sua organização.

## Para que servem

- **Cobrar as doações dos seus formulários.** Um formulário de doação (widget) só pode oferecer os gateways que sua organização tem conectados.
- **Decidir quais meios de pagamento o doador vê.** O que o doador vê depende dos gateways que você ativou e do que você escolhe em cada formulário.
- **Oferecer pagamentos por país e moeda.** Em cada país do formulário, só aparecem os gateways conectados que aceitam a moeda daquele país.
- **Permitir que o doador cubra a taxa (Cover Your Cost).** É configurado em cada gateway.

**Para lembrar sobre os meios de pagamento:**
- Pix, boleto e dinheiro são meios de pagamento do Brasil e só são oferecidos para doações únicas. A exceção é Pix com InfoPago, que também aceita doações mensais.
- Alguns meios de pagamento ficam **pendentes** até o gateway ou o banco confirmar o pagamento. Por isso uma doação pode aparecer primeiro como pendente e mudar depois.

Depois de conectar um gateway, você o escolhe em cada formulário, no bloco **Medio de pago** (Meio de pagamento) do editor. O guia de Widgets explica como.

## Gateways novos: CardNet e AvalPay

- **CardNet** (República Dominicana) já está disponível na lista de gateways.
- **AvalPay** pode funcionar com uma única credencial ou, se a AFRUS preparar assim para sua organização, com três credenciais separadas: uma para guardar o cartão, outra para a primeira cobrança e outra para as cobranças recorrentes. Nesse caso, a janela do AvalPay mostra os blocos **Credencial de tokenización** (Credencial de tokenização), **Credencial de primer cobro (inmediato)** (Credencial da primeira cobrança (imediata)) e **Credencial de cobros recurrentes** (Credencial de cobranças recorrentes).

Para conectar qualquer um dos dois, peça à equipe da AFRUS (veja "Conectar ou alterar um gateway").

> **Atenção:** os cartões salvos com CardNet ou AvalPay não podem ser cobrados a partir do perfil da pessoa (com **Nueva transacción** / Nova transação ou **Nueva suscripción** / Nova assinatura).

---

# Passo a passo

## Como ativar ou desativar o Cover Your Cost

Com o Cover Your Cost, o doador pode pagar um pouco mais para cobrir a taxa do gateway. Assim sua organização recebe o valor completo da doação.

**Antes de começar:** a AFRUS precisa ativar o Cover Your Cost para sua organização. Se você não vê a seção **Cover Your Cost** ao abrir um gateway, escreva para nós para ativá-la.

1. **Abra o gateway.** Acesse **Configuración > Pagos > Pasarelas de pago** e, na linha do gateway onde quer oferecê-lo, clique em "Configurar".
   ![Janela do gateway com a seção Cover Your Cost e a chave Activar Cover Your Cost](img/como-activar-o-desactivar-cover-your-cost-01.webp)
   - No topo você verá as credenciais do gateway. Por segurança, as chaves que já estão salvas não podem ser vistas: aparecem vazias, com `********` e o aviso *"Salva. Por segurança não pode ser visualizada; deixe vazia para mantê-la ou digite uma nova para substituí-la."* **Não mexa nelas:** se deixá-las vazias, elas são mantidas.

2. **Ative a opção.** Na seção **Cover Your Cost**, ative **Activar Cover Your Cost** (Ativar Cover Your Cost).

3. **Informe a taxa do gateway.** Em **Comisión de pasarela (%)** (Taxa do gateway (%)), coloque a porcentagem que esse gateway cobra (mínimo 0.01). A **Comisión AFRUS (%)** (Taxa Afrus (%)) aparece só para consulta; não pode ser alterada. Abaixo, a tela lembra que a porcentagem é aproximada: para que 100% da doação chegue à sua organização, o doador paga um total arredondado ligeiramente maior.

4. **Escolha como o doador vê.** **Preseleccionar la opción para el donante** (Pré-selecionar a opção para o doador) vem ativado. Ativado, o doador vê o botão já ligado e pode recusar. Desativado, vê o botão desligado e precisa ativá-lo se quiser.

5. **Salve.** Clique em "Guardar" (Salvar). Você verá *"Gateway de pagamento atualizado com sucesso"*. Repita em cada gateway onde quiser oferecê-lo.

Ao terminar, quando o doador paga com esse gateway, no último passo do formulário ele vê o cartão *"Cubrir el 100% los costos de donación"* (Cobrir 100% dos custos da doação), com a **Donación base** (Doação base), o **Costo aproximado de transacción** (Custo aproximado da transação) e o **Total**. O total é calculado para que, depois das taxas, sua organização receba pelo menos o valor da doação. Por isso o doador paga um pouco mais do que a soma simples das porcentagens.

**Para desativar:** abra o gateway com "Configurar", desligue **Activar Cover Your Cost** e salve. A porcentagem que você tinha é mantida: se você ligar de novo, ela reaparece.

> **Dá para desfazer?** Sim. Você pode ligar e desligar quando quiser.

**Lembre-se:**
- É configurado em cada gateway, não em cada formulário.
- A taxa do gateway mais a taxa da AFRUS precisam somar menos de 80%.
- Se aparecer *"Não foi possível carregar a taxa da Afrus. Tente novamente."*, o gateway não pode ser salvo naquele momento. Tente de novo.
- Se ao salvar aparecer *"Ocorreu um erro. Por favor, tente novamente."*, tente de novo; se continuar, escreva para nós.

---

## Conectar ou alterar um gateway

Para conectar um gateway novo (por exemplo CardNet ou AvalPay), alterar as credenciais ou ativar as credenciais separadas do AvalPay, escreva para support@afrus.ai. A equipe da AFRUS ajuda você com a ativação e orienta a configuração. Quando o gateway fica conectado, ele aparece na lista como **Configurada** (Configurado).

## Perguntas frequentes

**Por que meu gateway não aparece no formulário?**
Em cada país do formulário, só aparecem os gateways conectados que aceitam a moeda daquele país. Confira se o gateway está **Configurada** (Configurado) e aceita essa moeda.

**O que significa "No configurada" (Não configurado)?**
Que esse gateway ainda não está conectado para sua organização. Se quiser usá-lo, escreva para support@afrus.ai.

**Posso ver uma chave que já está salva?**
Não. Por segurança, uma chave salva nunca é mostrada de novo. Se você a deixar vazia ao salvar, ela é mantida.

**Posso cobrar a partir do perfil de uma pessoa com um cartão salvo no CardNet ou no AvalPay?**
Não. Esses cartões não podem ser cobrados com **Nueva transacción** (Nova transação) ou **Nueva suscripción** (Nova assinatura) a partir do perfil.

**Posso oferecer Pix em doações mensais?**
Só com InfoPago. Com os outros gateways, o Pix é só para doações únicas.

**O Cover Your Cost é ativado no formulário?**
Não. Ele é ativado em cada gateway, em **Configuración > Pagos > Pasarelas de pago**.

---

> **[Voltar ao índice da seção](./README.md)** · **[Voltar ao índice geral](../README.md)**

*Última atualização: 2026-12-21*
