# Guia de E-mails de serviço

Com este guia você vai saber o que são os E-mails de serviço, para que servem e como criar, com a sua marca, os e-mails que seus doadores recebem quando atualizam o cartão da doação recorrente.

*Módulo: Configuración (Configurações) · Menu: **Configuración > Organización > Correos de servicio** (Organização > E-mails de serviço) · Público: administradores da organização e equipes de comunicação*

> **Sobre os nomes de tela neste guia:** botões, campos e menus estão escritos exatamente como aparecem na versão em espanhol do console, seguidos entre parênteses do nome que você vê na versão em português.

---

## O que são os E-mails de serviço

**São os e-mails que a AFRUS envia aos seus doadores sobre a doação recorrente, e que você pode criar com a identidade da sua organização.** Enquanto você não criar um, os doadores recebem o texto da AFRUS.

Hoje você pode criar dois e-mails:
- **Enlace para actualizar la tarjeta** (Link para atualizar o cartão): o que o doador recebe quando você envia, a partir da assinatura dele, o link para cadastrar um cartão novo.
- **Confirmación de tarjeta actualizada** (Confirmação de cartão atualizado): o que ele recebe quando termina de atualizar o cartão.

Cada e-mail é criado separadamente em cada idioma: **Portugués** (Português), **Español** (Espanhol) e **Inglés** (Inglês).

## Para que servem

- **Manter a sua marca em todas as mensagens:** o doador reconhece sua organização e confia no link.
- **Escrever com o seu tom:** adapte o assunto e o texto à forma como você fala com seus doadores.
- **Atender doadores em vários idiomas:** cada idioma tem o seu próprio design.
- **Voltar ao texto da AFRUS quando quiser**, com um único botão.

## Antes de começar

- **Você precisa de acesso a Configuración** (Configurações) da sua organização. Para abri-la, clique no ícone do seu usuário (canto superior direito) e escolha **Ajustes de organización** (Configurações da organização).
   ![Menu do usuário aberto com a opção Ajustes de organización](img/como-abrir-ajustes-de-organizacion-01.webp)
- **Seu perfil precisa poder alterar estes e-mails.** Se ao salvar você vir *"Tu rol no puede cambiar estos correos. Pídeselo a un administrador de tu organización."* (Seu perfil não pode alterar estes e-mails. Peça a um administrador da sua organização.), peça a um administrador que faça isso.

---

# Passo a passo

## Como criar os e-mails de serviço

1. **Abra a tela.** Vá em **Configuración > Organización > Correos de servicio** (Organização > E-mails de serviço). No menu, ela aparece com a descrição *"Crie os e-mails que os doadores recebem sobre a doação recorrente"*.
   <!-- captura pendiente: como-disenar-los-correos-de-servicio-01 — pantalla Correos de servicio con los selectores Correo e Idioma, el estado del correo y el panel Variables -->

2. **Escolha o e-mail e o idioma.** Em **Correo** (E-mail), escolha **Enlace para actualizar la tarjeta** (Link para atualizar o cartão) ou **Confirmación de tarjeta actualizada** (Confirmação de cartão atualizado). Em **Idioma**, escolha o idioma que vai criar. Abaixo, você verá se os doadores recebem *"o texto da Afrus"* ou *"o seu design"* para esse e-mail.

3. **Escreva o assunto.** Em **Asunto** (Assunto), escreva o título que o doador verá na caixa de entrada (até 255 caracteres).

4. **Crie o e-mail.** Clique em "Diseñar correo" (Criar e-mail), ou em "Editar diseño" (Editar design) se já tinha um. Abre-se o editor de e-mails, onde você monta a mensagem com a sua marca.
   - No painel **Variables** (Variáveis), clique em uma variável para copiá-la e cole no texto. A AFRUS a substitui pelo dado real ao enviar o e-mail:
     - `{{organization_name}}`: o nome da sua organização.
     - `{{link}}`: o link seguro do doador para atualizar o cartão (só em **Enlace para actualizar la tarjeta**).
     - `{{ttl_hours}}`: as horas em que o link continua válido.
     - `{{next_charge_day}}`: o dia do mês da próxima cobrança (só em **Confirmación de tarjeta actualizada**).
   - No e-mail do link, coloque `{{link}}` **uma única vez, como link de um botão ou texto**. É a única forma de o doador chegar à página segura.

5. **Revise e salve.** Veja a **Vista previa** (Pré-visualização) e clique em "Guardar diseño" (Salvar design). Você verá *"Diseño guardado"* (Design salvo) e o status muda para *"Os doadores recebem o seu design para este e-mail."*
   <!-- captura pendiente: como-disenar-los-correos-de-servicio-02 — Vista previa de un correo diseñado con el botón Guardar diseño -->

6. **Repita para cada e-mail e idioma que você usa.** Se você tem doadores em mais de um idioma, crie cada versão; os idiomas que você não criar continuam com o texto da AFRUS.

> **Importante:** não inclua o valor da doação nem dados sensíveis do doador ou da doação. Qualquer pessoa com acesso à caixa de e-mail do doador pode ler esta mensagem.

> **Se a AFRUS não deixar salvar o design,** a mensagem diz o que corrigir:
> - o design usa uma variável que esse e-mail não oferece (use apenas as da lista);
> - falta `{{link}}`, ele aparece mais de uma vez, está escrito como texto visível em vez de ser o endereço de um botão ou link, ou está no assunto.

## Como voltar ao texto da AFRUS

1. **Abra o e-mail.** Em **Configuración > Organización > Correos de servicio**, escolha o **Correo** (E-mail) e o **Idioma**.

2. **Clique em "Usar el texto de Afrus"** (Usar o texto da Afrus). Leia o aviso *"Se elimina tu diseño para este correo e idioma y los donantes vuelven a recibir el texto de Afrus."* (Seu design para este e-mail e idioma é removido e os doadores voltam a receber o texto da Afrus.) e confirme com "Usar el texto de Afrus".

> **Dá para desfazer?** Seu design desse e-mail e idioma é excluído. Para recuperá-lo, você terá que criá-lo de novo.

---

## Perguntas frequentes

**Qual e-mail o doador recebe se eu não criar um?**
Ele recebe o texto da AFRUS. Só muda quando você salva o seu design para esse e-mail e idioma.

**Preciso criar os dois e-mails?**
Não. Você pode criar só um; o outro continua com o texto da AFRUS.

**De onde é enviado o link para atualizar o cartão?**
Do detalhe da assinatura. Explicamos no [guia de Assinaturas](../suscripciones/suscripciones-guide.pt.md).

**Posso colocar o valor da doação no e-mail?**
Não é recomendável: qualquer pessoa com acesso à caixa de e-mail do doador pode lê-lo. Por isso as variáveis não incluem o valor.

---

> **[Voltar ao índice da seção](./README.md)** · **[Voltar ao índice geral](../README.md)**

*Última atualização: 2026-12-21*
