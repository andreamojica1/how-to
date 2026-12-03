# Acceso API — tutoriales web (afrus.ai/howto)

Un bloque por tutorial, listo para pegar. Orden: español, inglés, portugués.

## Español

```text
=== TUTORIAL ===
Idioma: es
Título: Qué es el Acceso API
Slug: que-es-el-acceso-api
Categoría: Configuración
Resumen: Aprende qué son las llaves de API y quién puede crearlas en tu organización.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: como-crear-una-llave-de-api, como-reemplazar-desactivar-o-revocar-una-llave-de-api
--- CUERPO (HTML) ---
<p><strong>Acceso API es la pantalla donde tu organización crea y administra sus propias llaves de API</strong>, para conectar sus sistemas con AFRUS.</p>
<p>Cada llave tiene un identificador público, un secreto que se muestra una sola vez y solo los permisos que le das. Puedes tener hasta 2 llaves en uso.</p>
<h2>Dónde lo encuentras</h2>
<p>Haz clic en el ícono de tu usuario (arriba a la derecha) y elige <strong>Ajustes de organización</strong>. Luego, en <strong>Configuración</strong>, en el menú lateral, <strong>Acceso API</strong>. Solo lo ven los administradores (rol Owner o Admin).</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo crear una llave de API
Slug: como-crear-una-llave-de-api
Categoría: Configuración
Resumen: Aprende a crear una llave de API con solo los permisos que tu sistema necesita.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-es-el-acceso-api, como-reemplazar-desactivar-o-revocar-una-llave-de-api
--- CUERPO (HTML) ---
<h2>Paso a paso</h2>
<ol>
<li><strong>Abre la pantalla.</strong> En <strong>Configuración</strong>, en el menú lateral, haz clic en <strong>Acceso API</strong>.</li>
<li><strong>Ponle un nombre.</strong> Haz clic en "Crear llave" y escribe un <strong>Nombre</strong>, por ejemplo el sistema que la usará.</li>
<li><strong>Marca solo los permisos que el sistema necesita.</strong></li>
<li><strong>Si quieres, completa IPs permitidas.</strong></li>
<li><strong>Crea la llave y guarda el secreto</strong> en un lugar seguro.</li>
</ol>
<h2>Ten en cuenta</h2>
<p>El secreto se muestra una sola vez. Nunca lo envíes por correo o chat. Los permisos de <strong>Mover dinero</strong> dalos solo a un sistema de confianza y ponles límites.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo reemplazar, desactivar o revocar una llave de API
Slug: como-reemplazar-desactivar-o-revocar-una-llave-de-api
Categoría: Configuración
Resumen: Aprende a cambiar de llave de API sin cortar el servicio y qué hace cada acción.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: que-es-el-acceso-api, como-crear-una-llave-de-api
--- CUERPO (HTML) ---
<h2>Paso a paso</h2>
<ol>
<li><strong>Crea la llave nueva</strong> y configúrala en tu sistema.</li>
<li><strong>Desactiva la llave anterior</strong> y comprueba que todo sigue funcionando.</li>
<li><strong>Revoca la llave anterior.</strong> Para confirmar, escribe su identificador.</li>
</ol>
<h2>Qué hace cada acción</h2>
<ul>
<li><strong>Desactivar:</strong> la llave deja de funcionar, pero puedes reactivarla. Sigue ocupando uno de los 2 lugares.</li>
<li><strong>Reactivar:</strong> la llave vuelve a funcionar con el mismo secreto.</li>
<li><strong>Revocar:</strong> la llave deja de funcionar para siempre y libera un lugar. No se puede deshacer.</li>
</ul>
=== FIN ===
```

## English

```text
=== TUTORIAL ===
Idioma: en
Título: What API access is
Slug: what-is-api-access
Categoría: Configuración
Resumen: Learn what API keys are and who can create them in your organization.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: how-to-create-an-api-key, how-to-replace-deactivate-or-revoke-an-api-key
--- CUERPO (HTML) ---
<p><strong>Acceso API (API access) is the screen where your organization creates and manages its own API keys</strong>, to connect its systems to AFRUS.</p>
<p>Each key has a public identifier, a secret that's shown only once and only the permissions you give it. You can have up to 2 keys in use.</p>
<h2>Where to find it</h2>
<p>Click your user icon (top right) and choose <strong>Ajustes de organización</strong> (Organization settings). Then, in <strong>Configuración</strong>, in the side menu, <strong>Acceso API</strong>. Only administrators (Owner or Admin role) see it.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to create an API key
Slug: how-to-create-an-api-key
Categoría: Configuración
Resumen: Learn how to create an API key with only the permissions your system needs.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-api-access, how-to-replace-deactivate-or-revoke-an-api-key
--- CUERPO (HTML) ---
<h2>Step by step</h2>
<ol>
<li><strong>Open the screen.</strong> In <strong>Configuración</strong>, in the side menu, click <strong>Acceso API</strong>.</li>
<li><strong>Give it a name.</strong> Click "Crear llave" (Create key) and type a <strong>Nombre</strong> (Name), for example the system that will use it.</li>
<li><strong>Tick only the permissions the system needs.</strong></li>
<li><strong>If you want, fill in IPs permitidas</strong> (Allowed IPs).</li>
<li><strong>Create the key and store the secret</strong> in a safe place.</li>
</ol>
<h2>Keep in mind</h2>
<p>The secret is shown only once. Never send it by email or chat. Give the <strong>Mover dinero</strong> (Move money) permissions only to a trusted system and set limits.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to replace, deactivate or revoke an API key
Slug: how-to-replace-deactivate-or-revoke-an-api-key
Categoría: Configuración
Resumen: Learn how to change API keys without interrupting the service and what each action does.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: what-is-api-access, how-to-create-an-api-key
--- CUERPO (HTML) ---
<h2>Step by step</h2>
<ol>
<li><strong>Create the new key</strong> and set it up in your system.</li>
<li><strong>Deactivate the old key</strong> and check that everything still works.</li>
<li><strong>Revoke the old key.</strong> To confirm, type its identifier.</li>
</ol>
<h2>What each action does</h2>
<ul>
<li><strong>Deactivate:</strong> the key stops working, but you can reactivate it. It still takes one of the 2 places.</li>
<li><strong>Reactivate:</strong> the key works again with the same secret.</li>
<li><strong>Revoke:</strong> the key stops working for good and frees a place. It can't be undone.</li>
</ul>
=== FIN ===
```

## Português

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: O que é o Acesso API
Slug: o-que-e-o-acesso-api
Categoría: Configuración
Resumen: Aprenda o que são as chaves de API e quem pode criá-las na sua organização.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: como-criar-uma-chave-de-api, como-substituir-desativar-ou-revogar-uma-chave-de-api
--- CUERPO (HTML) ---
<p><strong>Acceso API (Acesso API) é a tela onde sua organização cria e administra as próprias chaves de API</strong>, para conectar seus sistemas à AFRUS.</p>
<p>Cada chave tem um identificador público, um segredo que é mostrado uma única vez e só as permissões que você der a ela. Você pode ter até 2 chaves em uso.</p>
<h2>Onde encontrar</h2>
<p>Clique no ícone do seu usuário (canto superior direito) e escolha <strong>Ajustes de organización</strong>. Depois, em <strong>Configuración</strong>, no menu lateral, <strong>Acceso API</strong>. Só os administradores (papel Owner ou Admin) veem.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como criar uma chave de API
Slug: como-criar-uma-chave-de-api
Categoría: Configuración
Resumen: Aprenda a criar uma chave de API só com as permissões de que seu sistema precisa.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-e-o-acesso-api, como-substituir-desativar-ou-revogar-uma-chave-de-api
--- CUERPO (HTML) ---
<h2>Passo a passo</h2>
<ol>
<li><strong>Abra a tela.</strong> Em <strong>Configuración</strong>, no menu lateral, clique em <strong>Acceso API</strong>.</li>
<li><strong>Dê um nome.</strong> Clique em "Crear llave" (Criar chave) e escreva um <strong>Nombre</strong> (Nome), por exemplo o sistema que vai usá-la.</li>
<li><strong>Marque só as permissões de que o sistema precisa.</strong></li>
<li><strong>Se quiser, preencha IPs permitidas</strong> (IPs permitidos).</li>
<li><strong>Crie a chave e guarde o segredo</strong> em um lugar seguro.</li>
</ol>
<h2>Atenção</h2>
<p>O segredo é mostrado uma única vez. Nunca o envie por e-mail ou chat. Dê as permissões de <strong>Mover dinero</strong> (Movimentar dinheiro) só a um sistema de confiança e defina limites.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como substituir, desativar ou revogar uma chave de API
Slug: como-substituir-desativar-ou-revogar-uma-chave-de-api
Categoría: Configuración
Resumen: Aprenda a trocar de chave de API sem interromper o serviço e o que cada ação faz.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: o-que-e-o-acesso-api, como-criar-uma-chave-de-api
--- CUERPO (HTML) ---
<h2>Passo a passo</h2>
<ol>
<li><strong>Crie a chave nova</strong> e configure-a no seu sistema.</li>
<li><strong>Desative a chave anterior</strong> e confira se tudo continua funcionando.</li>
<li><strong>Revogue a chave anterior.</strong> Para confirmar, escreva o identificador dela.</li>
</ol>
<h2>O que cada ação faz</h2>
<ul>
<li><strong>Desativar:</strong> a chave para de funcionar, mas você pode reativá-la. Continua ocupando um dos 2 lugares.</li>
<li><strong>Reativar:</strong> a chave volta a funcionar com o mesmo segredo.</li>
<li><strong>Revogar:</strong> a chave para de funcionar para sempre e libera um lugar. Não dá para desfazer.</li>
</ul>
=== FIN ===
```
