# Guia de Acesso API

Com este guia você vai saber o que são as chaves de API, como criá-las e como substituí-las, desativá-las ou revogá-las com segurança.

*Módulo: Configuración (Configurações) · Menu: em **Configuración**, **Acceso API** · Público: administradores da organização (papel Owner ou Admin)*

> **Sobre os nomes de tela neste guia:** botões, campos e menus estão escritos exatamente como aparecem na versão em espanhol do console, com a explicação em português quando ajuda.

---

## O que é o Acesso API

**É a tela onde sua organização cria e administra as próprias chaves de API.** Uma chave permite que um sistema da sua organização (por exemplo, seu CRM ou seu sistema contábil) se conecte à AFRUS.

Cada chave tem um **identificador público** e um **segredo** que é mostrado uma única vez, ao criá-la. Cada chave tem só as permissões que você der a ela.

> **Importante:** só os administradores da organização (papel **Owner** ou **Admin**) veem **Acceso API**. Os demais usuários não veem.

## Para que serve

- **Conectar seus sistemas à AFRUS** sem depender da equipe da AFRUS para emitir as chaves.
- **Dar a cada sistema só as permissões de que ele precisa.**
- **Trocar de chave sem interromper o serviço.**
- **Saber quem fez o quê:** a tabela **Actividad** (Atividade) mostra quem criou, desativou, reativou ou revogou cada chave, e quando.

## Antes de começar

- **Você precisa do papel Owner ou Admin** na sua organização. Para abrir Configuración, clique no ícone do seu usuário (canto superior direito) e escolha **Ajustes de organización** (Configurações da organização).
   ![Menu do usuário aberto com a opção Ajustes de organización](img/como-abrir-ajustes-de-organizacion-01.webp)
- **No máximo 2 chaves por organização**, ativas ou inativas. Com 2 chaves em uso, o botão para criar uma nova fica desativado.
- **Tenha à mão um lugar seguro** para guardar o segredo (por exemplo, o gerenciador de senhas da sua equipe).

---

# Passo a passo

## Como criar uma chave de API

1. **Abra a tela.** Em **Configuración**, no menu lateral, clique em **Acceso API**. Você verá quantas chaves tem em uso, o aviso do máximo de 2 chaves e a tabela **Actividad**.
   ![Tela Acceso API com o botão Crear llave, o contador de chaves em uso e a tabela Actividad](img/como-crear-una-llave-de-api-01.webp)

2. **Dê um nome.** Clique em "Crear llave" (Criar chave) e escreva um **Nombre** (Nome), por exemplo o sistema que vai usá-la. Ele serve para reconhecê-la na lista e na atividade.

3. **Marque só as permissões de que o sistema precisa.** As permissões estão agrupadas em **Leer datos** (Ler dados), **Gestionar suscripciones** (Gerenciar assinaturas), **Notificaciones** (Notificações) e **Mover dinero** (Movimentar dinheiro).
   ![Janela Crear llave de API com Nombre, as permissões agrupadas e IPs permitidas](img/como-crear-una-llave-de-api-02.webp)

4. **Se quiser, limite de onde ela é usada.** Em **IPs permitidas** (IPs permitidos) você pode indicar de quais endereços a chave pode ser usada. Se deixar vazio, pode ser usada de qualquer um.

5. **Crie a chave e guarde o segredo.** Clique em "Crear llave". A janela mostra o identificador e o segredo. Copie os dois no seu sistema, confirme que guardou o segredo em um lugar seguro e feche a janela.

> **O segredo é mostrado uma única vez.** A AFRUS não consegue mostrá-lo de novo. Se ele se perder, crie uma chave nova e revogue a anterior. **Nunca envie um segredo por e-mail ou chat.**

> **Atenção:** com as permissões de **Mover dinero**, quem tiver a chave pode cobrar cartões de doadores e devolver dinheiro sem passar pelo console. Dê essas permissões só a um sistema de confiança e defina limites.

## Como substituir, desativar ou revogar uma chave

Para trocar de chave sem interromper o serviço:

1. **Crie a chave nova** (veja "Como criar uma chave de API") e configure-a no seu sistema.
2. **Desative a chave anterior** e confira se tudo continua funcionando.
3. **Revogue a chave anterior.** Para confirmar, escreva o identificador da chave; o motivo é opcional.

O que cada ação faz:
- **Desativar:** a chave para de funcionar, mas continua ocupando um dos 2 lugares e você pode reativá-la.
- **Reativar:** a chave volta a funcionar, com o mesmo segredo.
- **Revogar:** a chave para de funcionar na hora e para sempre. Libera um lugar para uma chave nova e fica no histórico.

> **Dá para desfazer?** Desativar, sim: você pode reativar a chave. **Revogar, não:** uma chave revogada não pode ser usada de novo.

---

## Perguntas frequentes

**Por que não vejo Acceso API?**
Só os administradores da organização (papel Owner ou Admin) veem.

**Por que não consigo criar outra chave?**
Você já tem 2 chaves em uso, contando as inativas. Revogue uma para liberar um lugar.

**Perdi o segredo, vocês podem me enviar?**
Não. Ninguém consegue vê-lo de novo. Crie uma chave nova, configure-a no seu sistema e revogue a anterior.

**A tabela Actividad mostra os segredos?**
Não. Ela nunca mostra segredos.

---

> **[Voltar ao índice da seção](./README.md)** · **[Voltar ao índice geral](../README.md)**

*Última atualização: 2026-12-02*
