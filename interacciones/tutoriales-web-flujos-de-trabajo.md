# Flujos de trabajo — tutoriales web (afrus.ai/howto)

Un bloque por tutorial, listo para pegar. Orden: español, inglés, portugués.

El tutorial de resumen reutiliza el slug ya publicado `guia-completa-de-flujos-de-trabajo` (también en /en y /pt-br), para no romper los enlaces existentes.

## Español

```text
=== TUTORIAL ===
Idioma: es
Título: Guía completa de Flujos de trabajo (Workflows)
Slug: guia-completa-de-flujos-de-trabajo
Categoría: Flujos de trabajo
Resumen: Aprende qué es un flujo de trabajo en AFRUS, para qué sirve, quién entra, qué pasa en cada paso y cómo leer su reporte.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: como-crear-un-flujo-de-trabajo, como-definir-quien-entra-en-un-flujo, como-armar-los-pasos-de-un-flujo, como-configurar-un-correo-en-un-flujo, como-definir-la-salida-y-la-meta-de-un-flujo, como-ajustar-la-configuracion-de-un-flujo, como-activar-pausar-y-archivar-un-flujo, como-leer-el-reporte-de-un-flujo, como-sacar-o-reactivar-a-una-persona-en-un-flujo, como-ver-los-envios-de-un-flujo-en-la-persona
--- CUERPO (HTML) ---
<p><strong>Un flujo de trabajo (workflow) es una secuencia automática de pasos que AFRUS ejecuta para cada persona, una por una:</strong> correos, etiquetas, puntos de scoring o el paso a otro flujo.</p>
<p>Cada persona entra cuando cumple un disparador de entrada (por ejemplo, recibe una etiqueta o hace una donación), avanza según las esperas que definas y sale al terminar o cuando cumple una condición de salida. Lo encuentras en <strong>Interacciones &gt; Flujos de trabajo</strong>.</p>
<h2>Para qué sirve</h2>
<ul><li><strong>Dar la bienvenida, agradecer o hacer seguimiento sin trabajo manual</strong>, después de una etiqueta, una donación, un cumpleaños o una recompensa asignada.</li>
<li><strong>Escalonar varios correos en el tiempo</strong> sin programar cada envío.</li>
<li><strong>Ordenar y calificar tu base</strong> con etiquetas y puntos de scoring.</li>
<li><strong>Encadenar secuencias</strong> y <strong>entregar incentivos</strong> digitales.</li>
<li><strong>Dejar de escribir a quien ya cumplió el objetivo</strong> con una condición de salida marcada como <strong>Meta</strong>.</li></ul>
<h2>Antes de empezar</h2>
<ul><li>Está disponible para todas las organizaciones.</li>
<li>Para crear un flujo necesitas tu <strong>dominio de correo verificado</strong>. Si no lo está, el botón "Nuevo workflow" aparece desactivado.</li></ul>
<h2>Cómo funciona, paso a paso</h2>
<ol><li><strong>Crea el flujo.</strong> Queda en <strong>Borrador</strong> y nadie entra hasta que lo actives.</li>
<li><strong>Define quién entra</strong> con los disparadores <strong>Etiqueta agregada</strong>, <strong>Evento</strong>, <strong>Cumpleaños</strong> o <strong>Recompensa asignada</strong>.</li>
<li><strong>Arma los pasos</strong> y las esperas entre ellos.</li>
<li><strong>Configura los correos</strong>: asunto, remitente, adjuntos y diseño.</li>
<li><strong>Define la salida y la meta.</strong></li>
<li><strong>Ajusta la configuración</strong>: reinscripción, inscripción de quienes ya coinciden y ventana de envío.</li>
<li><strong>Activa el flujo</strong> y luego páusalo o archívalo cuando lo necesites.</li>
<li><strong>Lee el reporte</strong>, saca o reactiva personas y mira los envíos en el perfil de cada persona.</li></ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Puedo borrar un flujo?</strong> No. Archívalo para que deje de funcionar.</p>
<p><strong>¿La secuencia puede tener ramas?</strong> No. Es lineal; para cortar antes, usa una condición de salida.</p>
<p><strong>¿Puedo inscribir personas a mano?</strong> No. Las personas entran por un disparador o con la opción de inscribir a quienes ya coinciden.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo crear un flujo de trabajo
Slug: como-crear-un-flujo-de-trabajo
Categoría: Flujos de trabajo
Resumen: Aprende a crear un flujo de trabajo en AFRUS desde cero, duplicando uno existente o importándolo de Afrus Classic.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-definir-quien-entra-en-un-flujo, como-armar-los-pasos-de-un-flujo, como-activar-pausar-y-archivar-un-flujo
--- CUERPO (HTML) ---
<h2>Antes de empezar</h2>
<ul><li>Tu dominio de correo debe estar verificado. Lo ves en la tarjeta de dominio arriba de la lista.</li></ul>
<h2>Paso a paso</h2>
<ol><li><strong>Abre la sección.</strong> Ve a <strong>Interacciones &gt; Flujos de trabajo</strong>.</li>
<li><strong>Empieza uno nuevo.</strong> Haz clic en "Nuevo workflow".</li>
<li><strong>Ponle nombre.</strong> Escribe el <strong>Nombre</strong> (obligatorio) y, si quieres, una <strong>Descripción</strong>.</li>
<li><strong>Crea el flujo.</strong> Haz clic en "Crear". Queda en <strong>Borrador</strong> y se abre el constructor.</li></ol>
<h2>Otras formas de empezar</h2>
<ul><li><strong>Duplicar:</strong> en el menú de tres puntos de un flujo, elige "Duplicar". Verás <em>"Flujo duplicado como borrador"</em>.</li>
<li><strong>Importar de Afrus Classic:</strong> haz clic en "Importar de Afrus Classic", elige la secuencia y haz clic en "Importar". Revisa los avisos y pausa la secuencia en Classic antes de activar la copia, para que nadie reciba los correos dos veces.</li></ul>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Por qué el botón "Nuevo workflow" está desactivado?</strong> Porque tu dominio de correo no está verificado. Configúralo con "Configurar DNS" en la tarjeta de dominio.</p>
<p><strong>¿Puedo borrar una copia hecha por error?</strong> No. Déjala en Borrador: no hace nada mientras no la actives.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo definir quién entra en un flujo
Slug: como-definir-quien-entra-en-un-flujo
Categoría: Flujos de trabajo
Resumen: Aprende a elegir los disparadores de entrada de un flujo: etiqueta agregada, evento, cumpleaños o recompensa asignada.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-crear-un-flujo-de-trabajo, como-armar-los-pasos-de-un-flujo, como-definir-la-salida-y-la-meta-de-un-flujo
--- CUERPO (HTML) ---
<h2>Paso a paso</h2>
<ol><li><strong>Abre la inscripción.</strong> En el constructor, haz clic en el bloque <strong>Inscripción</strong>. Verás <strong>Disparadores de entrada</strong>.</li>
<li><strong>Elige el tipo.</strong> En <strong>Tipo</strong>, elige <strong>Etiqueta agregada</strong> (eliges la etiqueta), <strong>Evento</strong> (eliges el tipo de evento y, si quieres, campaña y formulario), <strong>Cumpleaños</strong> o <strong>Recompensa asignada</strong> (si quieres, campaña, incentivo y <strong>Para terceros</strong>).</li>
<li><strong>Agrega el disparador.</strong> Haz clic en "Agregar disparador".</li></ol>
<p>Si agregas varios disparadores, basta con que la persona cumpla uno.</p>
<h2>Para tener en cuenta</h2>
<ul><li><strong>Evento:</strong> los tipos de evento se muestran con su nombre en inglés, por ejemplo <em>donation</em> (donación) o <em>recurrent_charge</em> (cobro recurrente).</li>
<li><strong>Cumpleaños:</strong> solo entran personas con fecha de nacimiento, una vez al año. Para que vuelvan a entrar cada año, activa <strong>Permitir reinscripción</strong>. La zona horaria no se puede cambiar después de crear el disparador.</li>
<li><strong>Recompensa asignada:</strong> exige <strong>Permitir reinscripción</strong> activado y funciona mejor con un solo paso.</li></ul>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Una persona con el correo dado de baja entra al flujo?</strong> No. AFRUS deja fuera a quienes tienen el correo suprimido o están marcados como spam.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo armar los pasos de un flujo
Slug: como-armar-los-pasos-de-un-flujo
Categoría: Flujos de trabajo
Resumen: Aprende a agregar, configurar, ordenar y borrar los pasos de un flujo de trabajo y a definir la espera entre ellos.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-definir-quien-entra-en-un-flujo, como-configurar-un-correo-en-un-flujo, como-definir-la-salida-y-la-meta-de-un-flujo
--- CUERPO (HTML) ---
<h2>Paso a paso</h2>
<ol><li><strong>Agrega un paso.</strong> Haz clic en "Agregar paso" o en el <strong>+</strong> de una conexión.</li>
<li><strong>Elige el tipo.</strong> <strong>Enviar correo</strong>, <strong>Agregar etiqueta</strong>, <strong>Eliminar etiqueta</strong>, <strong>Agregar puntos</strong>, <strong>Restar puntos</strong> o <strong>Iniciar otro flujo</strong>.</li>
<li><strong>Configura el paso</strong> en el panel de la derecha. Si le falta algo verás <em>"Incompleto — falta:"</em>.</li>
<li><strong>Define la espera.</strong> En <strong>Demora</strong> y <strong>Unidad</strong> (minutos, horas, días o semanas). Se cuenta desde que la persona entra o desde el paso anterior.</li>
<li><strong>Reordena</strong> arrastrando el paso desde su asa.</li></ol>
<h2>Para tener en cuenta</h2>
<ul><li>El 0 solo se permite en minutos (en cuanto sea posible).</li>
<li>El tipo de un paso no se puede cambiar: bórralo y crea otro. La papelera lo borra sin pedir confirmación.</li>
<li>En <strong>Iniciar otro flujo</strong>, si el flujo destino no está activo, el paso se omite hasta que lo actives.</li></ul>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Puedo hacer ramas del tipo "si abrió, envía A"?</strong> No. La secuencia es lineal; para cortar antes, usa una condición de salida.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo configurar un correo en un flujo
Slug: como-configurar-un-correo-en-un-flujo
Categoría: Flujos de trabajo
Resumen: Aprende a completar el asunto, el remitente, los adjuntos y el diseño de un correo dentro de un flujo de trabajo.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-armar-los-pasos-de-un-flujo, como-activar-pausar-y-archivar-un-flujo, como-crear-un-flujo-de-trabajo
--- CUERPO (HTML) ---
<h2>Paso a paso</h2>
<ol><li><strong>Abre el paso de correo.</strong> Haz clic en un paso <strong>Enviar correo</strong>; se abre <strong>Email del paso</strong>.</li>
<li><strong>Escribe el asunto.</strong> En <strong>Asunto</strong>, con "Mapa de merge tags" para agregar datos de la persona.</li>
<li><strong>Elige el remitente.</strong> Completa <strong>Nombre del remitente</strong> y <strong>Email del remitente</strong>. Si quieres, agrega <strong>Responder a</strong>.</li>
<li><strong>Adjunta un PDF (opcional).</strong> En <strong>Adjuntos</strong>, "Agregar adjunto" y elige la plantilla. Máximo 5 adjuntos por correo.</li>
<li><strong>Diseña el correo.</strong> Haz clic en "Editar correo" y parte de <strong>Diseño actual</strong>, <strong>Galería</strong>, <strong>Correos enviados</strong>, <strong>Editor HTML</strong> o "Empezar en blanco".</li>
<li><strong>Revisa.</strong> Haz clic en "Vista previa".</li></ol>
<p>Cada campo se guarda al salir de él. AFRUS agrega un enlace para darse de baja si tu correo no tiene uno.</p>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Se puede recuperar un diseño reemplazado?</strong> No. Al elegir otro diseño, AFRUS avisa que el actual se perderá.</p>
<p><strong>¿Un correo incompleto impide activar el flujo?</strong> No siempre: un correo sin nombre del remitente o sin diseño no lo impide, y sin diseño sale vacío. Revísalos antes de activar.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo definir la salida y la meta de un flujo
Slug: como-definir-la-salida-y-la-meta-de-un-flujo
Categoría: Flujos de trabajo
Resumen: Aprende a agregar condiciones de salida a un flujo de trabajo y a marcar cuál cuenta como meta.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-definir-quien-entra-en-un-flujo, como-armar-los-pasos-de-un-flujo, como-leer-el-reporte-de-un-flujo
--- CUERPO (HTML) ---
<h2>Paso a paso</h2>
<ol><li><strong>Abre la salida.</strong> Haz clic en el bloque <strong>Salida / Meta</strong>.</li>
<li><strong>Agrega una condición.</strong> Elige <strong>Etiqueta agregada</strong> o <strong>Evento</strong> y haz clic en "Agregar disparador".</li>
<li><strong>Marca la meta.</strong> Marca con el círculo el disparador que cuenta como <strong>Meta</strong>. Solo puede haber una.</li></ol>
<p>Quien cumple una condición de salida sale aunque le queden pasos. Las personas dadas de baja o suprimidas siempre salen.</p>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Qué pasa si borro la meta?</strong> El flujo se queda sin meta y su <strong>Tasa de meta</strong> será 0 %.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo ajustar la configuración de un flujo
Slug: como-ajustar-la-configuracion-de-un-flujo
Categoría: Flujos de trabajo
Resumen: Aprende a usar la reinscripción, la inscripción de quienes ya coinciden y la ventana de envío de un flujo de trabajo.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-definir-quien-entra-en-un-flujo, como-activar-pausar-y-archivar-un-flujo, como-definir-la-salida-y-la-meta-de-un-flujo
--- CUERPO (HTML) ---
<h2>Paso a paso</h2>
<ol><li><strong>Abre la configuración.</strong> En el constructor, haz clic en "Configuración".</li>
<li><strong>Decide si una persona puede volver a entrar</strong> con <strong>Permitir reinscripción</strong>.</li>
<li><strong>Decide si entran quienes ya coinciden hoy</strong> con <strong>Inscribir leads que ya coinciden con el disparador de entrada</strong>.</li>
<li><strong>Limita los horarios (opcional)</strong> con <strong>Ventana de envío</strong>: <strong>Inicio</strong>, <strong>Fin</strong> y <strong>Omitir fines de semana</strong>.</li>
<li><strong>Guarda.</strong> Haz clic en "Guardar".</li></ol>
<h2>Para tener en cuenta</h2>
<ul><li>La inscripción de quienes ya coinciden solo cuenta a quienes tienen hoy la etiqueta de entrada o una donación que coincide con un disparador de evento. Se hace una sola vez por flujo y tiene un límite de 10.000 personas.</li>
<li>Usa una ventana dentro del mismo día: una que cruza la medianoche retrasa los pasos varios días.</li></ul>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Los pasos fuera de la ventana se cancelan?</strong> No. AFRUS los deja para el siguiente momento permitido.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo activar, pausar y archivar un flujo
Slug: como-activar-pausar-y-archivar-un-flujo
Categoría: Flujos de trabajo
Resumen: Aprende a activar un flujo de trabajo, qué impide activarlo y cómo pausarlo, reanudarlo o archivarlo.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-ajustar-la-configuracion-de-un-flujo, como-leer-el-reporte-de-un-flujo, como-crear-un-flujo-de-trabajo
--- CUERPO (HTML) ---
<h2>Paso a paso</h2>
<ol><li><strong>Activa.</strong> En el constructor, haz clic en "Activar".</li>
<li><strong>Confirma.</strong> En <em>"¿Activar esta secuencia?"</em> decide si inscribes a quienes ya coinciden y haz clic en "Activar". Verás <em>"Secuencia activada"</em>.</li>
<li><strong>Pausa o reanuda</strong> con "Pausar" y "Reanudar". Al reanudar, las esperas se corren lo que duró la pausa.</li>
<li><strong>Archiva</strong> desde el menú de tres puntos de la lista con "Archivar".</li></ol>
<h2>Qué impide activar</h2>
<ul><li>No tener disparador de entrada o pasos.</li>
<li>Un correo sin asunto o sin email del remitente, un paso de etiqueta sin etiqueta, un paso de puntos sin un número entero mayor que cero o un paso <strong>Iniciar otro flujo</strong> sin destino.</li>
<li>Usar <strong>Recompensa asignada</strong> sin <strong>Permitir reinscripción</strong>.</li></ul>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Se puede reactivar un flujo archivado?</strong> No, y "Archivar" no pide confirmación. Si lo necesitas otra vez, duplícalo.</p>
<p><strong>¿Qué pasa si edito un flujo activo?</strong> El cambio se aplica de inmediato a las personas que están dentro.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo leer el reporte de un flujo
Slug: como-leer-el-reporte-de-un-flujo
Categoría: Flujos de trabajo
Resumen: Aprende a leer los indicadores, las salidas por motivo, la entrega por paso y el historial de cada persona en un flujo.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-sacar-o-reactivar-a-una-persona-en-un-flujo, como-definir-la-salida-y-la-meta-de-un-flujo, como-activar-pausar-y-archivar-un-flujo
--- CUERPO (HTML) ---
<h2>Paso a paso</h2>
<ol><li><strong>Abre el reporte.</strong> Haz clic en la fila del flujo o en "Ver reporte".</li>
<li><strong>Mira los indicadores:</strong> <strong>Inscriptos</strong>, <strong>Activos</strong>, <strong>Completados</strong> y <strong>Tasa de meta</strong>.</li>
<li><strong>Revisa Salidas por motivo</strong> para saber por qué salieron las personas.</li>
<li><strong>Revisa Entrega por paso:</strong> <strong>Enviados</strong>, <strong>Fallidos</strong> y <strong>Omitidos</strong>. Haz clic en un número para ver las personas.</li>
<li><strong>Busca a una persona</strong> en <strong>Inscripciones</strong> y abre su <strong>Historial</strong> para ver si abrió o hizo clic.</li></ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿"Enviados" quiere decir que la persona leyó el correo?</strong> No. Quiere decir que AFRUS lo entregó para su envío.</p>
<p><strong>¿El reporte se actualiza solo?</strong> No. Recarga la página para ver datos nuevos.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo sacar o reactivar a una persona en un flujo
Slug: como-sacar-o-reactivar-a-una-persona-en-un-flujo
Categoría: Flujos de trabajo
Resumen: Aprende a sacar a una persona de un flujo de trabajo y a devolverla al flujo si te equivocaste.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-leer-el-reporte-de-un-flujo, como-ver-los-envios-de-un-flujo-en-la-persona, como-activar-pausar-y-archivar-un-flujo
--- CUERPO (HTML) ---
<h2>Paso a paso</h2>
<ol><li><strong>Abre el reporte del flujo</strong> y busca a la persona en <strong>Inscripciones</strong>.</li>
<li><strong>Sácala.</strong> En una fila <strong>Activo</strong>, haz clic en "Quitar del flujo". Queda como <strong>Excluido</strong> con motivo <strong>Manual</strong>.</li>
<li><strong>Devuélvela si hace falta.</strong> En una fila excluida con motivo <strong>Manual</strong>, haz clic en "Reactivar". Sigue desde el paso que tenía pendiente.</li></ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Se puede deshacer cualquier salida?</strong> No. Solo la salida <strong>Manual</strong>, y no en un flujo archivado. "Quitar del flujo" no pide confirmación.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: es
Título: Cómo ver los envíos de un flujo en el perfil de la persona
Slug: como-ver-los-envios-de-un-flujo-en-la-persona
Categoría: Flujos de trabajo
Resumen: Aprende a reconocer en la pestaña Eventos de una persona los correos y los momentos de cada flujo de trabajo.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-leer-el-reporte-de-un-flujo, como-sacar-o-reactivar-a-una-persona-en-un-flujo, como-armar-los-pasos-de-un-flujo
--- CUERPO (HTML) ---
<h2>Paso a paso</h2>
<ol><li><strong>Abre la persona.</strong> En <strong>Personas</strong>, haz clic en su <strong>ID</strong>.</li>
<li><strong>Entra en la pestaña Eventos</strong> y revisa el <strong>Registro de eventos</strong>.</li>
<li><strong>Reconoce los envíos.</strong> Los correos de un flujo llevan la etiqueta <strong>Secuencia</strong> y la línea "nombre del flujo · Paso número". <strong>Secuencia iniciada</strong>, <strong>Secuencia completada</strong> y <strong>Secuencia finalizada</strong> muestran cuándo entró, terminó o salió.</li></ol>
<h2>Preguntas frecuentes</h2>
<p><strong>¿Qué es "Secuencia heredada"?</strong> Son los correos de las secuencias de la versión anterior de AFRUS (Afrus Classic).</p>
=== FIN ===
```

## English

```text
=== TUTORIAL ===
Idioma: en
Título: Complete guide to Workflows
Slug: guia-completa-de-flujos-de-trabajo
Categoría: Flujos de trabajo
Resumen: Learn what a workflow is in AFRUS, what it is for, who enters, what happens at each step and how to read its report.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: how-to-create-a-workflow, how-to-define-who-enters-a-workflow, how-to-build-the-steps-of-a-workflow, how-to-set-up-an-email-in-a-workflow, how-to-define-the-exit-and-goal-of-a-workflow, how-to-adjust-a-workflows-settings, how-to-activate-pause-and-archive-a-workflow, how-to-read-a-workflow-report, how-to-remove-or-reactivate-a-person-in-a-workflow, how-to-see-workflow-sends-in-a-persons-profile
--- CUERPO (HTML) ---
<p><strong>A workflow is an automated sequence of steps that AFRUS runs for each person, one by one:</strong> emails, tags, scoring points or moving the person to another workflow.</p>
<p>Each person enters when they meet an entry trigger (for example, they receive a tag or make a donation), moves forward according to the waits you set, and leaves when they finish or meet an exit condition. You will find it in <strong>Interacciones &gt; Flujos de trabajo</strong> (Interactions &gt; Workflows).</p>
<h2>What it is for</h2>
<ul><li><strong>Welcome, thank or follow up with no manual work</strong>, after a tag, a donation, a birthday or an assigned reward.</li>
<li><strong>Space several emails over time</strong> without scheduling each send.</li>
<li><strong>Organize and score your database</strong> with tags and scoring points.</li>
<li><strong>Chain sequences</strong> and <strong>deliver digital incentives</strong>.</li>
<li><strong>Stop writing to people who already reached the goal</strong> with an exit condition marked as <strong>Meta</strong> (Goal).</li></ul>
<h2>Before you start</h2>
<ul><li>It is available to every organization.</li>
<li>To create a workflow you need a <strong>verified email domain</strong>. If it isn't verified, the "Nuevo workflow" (New workflow) button is disabled.</li></ul>
<h2>How it works, step by step</h2>
<ol><li><strong>Create the workflow.</strong> It stays in <strong>Borrador</strong> (Draft) and nobody enters until you activate it.</li>
<li><strong>Define who enters</strong> with the <strong>Etiqueta agregada</strong> (Tag added), <strong>Evento</strong> (Event), <strong>Cumpleaños</strong> (Birthday) or <strong>Recompensa asignada</strong> (Reward assigned) triggers.</li>
<li><strong>Build the steps</strong> and the waits between them.</li>
<li><strong>Set up the emails</strong>: subject, sender, attachments and design.</li>
<li><strong>Define the exit and the goal.</strong></li>
<li><strong>Adjust the settings</strong>: re-enrollment, enrolling people who already match and send window.</li>
<li><strong>Activate the workflow</strong>, then pause or archive it when you need to.</li>
<li><strong>Read the report</strong>, remove or reactivate people and see the sends in each person's profile.</li></ol>
<h2>Frequently asked questions</h2>
<p><strong>Can I delete a workflow?</strong> No. Archive it so it stops working.</p>
<p><strong>Can the sequence have branches?</strong> No. It is linear; to stop early, use an exit condition.</p>
<p><strong>Can I enroll people by hand?</strong> No. People enter through a trigger or with the option to enroll people who already match.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to create a workflow
Slug: how-to-create-a-workflow
Categoría: Flujos de trabajo
Resumen: Learn how to create a workflow in AFRUS from scratch, by duplicating an existing one or by importing it from Afrus Classic.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, how-to-define-who-enters-a-workflow, how-to-build-the-steps-of-a-workflow, how-to-activate-pause-and-archive-a-workflow
--- CUERPO (HTML) ---
<h2>Before you start</h2>
<ul><li>Your email domain must be verified. You can see it on the domain card above the list.</li></ul>
<h2>Step by step</h2>
<ol><li><strong>Open the section.</strong> Go to <strong>Interacciones &gt; Flujos de trabajo</strong> (Interactions &gt; Workflows).</li>
<li><strong>Start a new one.</strong> Click "Nuevo workflow" (New workflow).</li>
<li><strong>Name it.</strong> Type the <strong>Nombre</strong> (Name) (required) and, if you like, a <strong>Descripción</strong> (Description).</li>
<li><strong>Create the workflow.</strong> Click "Crear" (Create). It stays in <strong>Borrador</strong> (Draft) and the builder opens.</li></ol>
<h2>Other ways to start</h2>
<ul><li><strong>Duplicar</strong> (Duplicate): in a workflow's three-dot menu, choose "Duplicar" (Duplicate). You will see <em>"Flujo duplicado como borrador"</em> (Workflow duplicated as a draft).</li>
<li><strong>Importar de Afrus Classic</strong> (Import from Afrus Classic): click "Importar de Afrus Classic" (Import from Afrus Classic), choose the sequence and click "Importar" (Import). Review the notices and pause the sequence in Classic before activating the copy, so nobody gets the emails twice.</li></ul>
<h2>Frequently asked questions</h2>
<p><strong>Why is the "New workflow" button disabled?</strong> Because your email domain is not verified. Set it up with "Configurar DNS" (Configure DNS) on the domain card.</p>
<p><strong>Can I delete a copy made by mistake?</strong> No. Leave it in Draft: it does nothing until you activate it.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to define who enters a workflow
Slug: how-to-define-who-enters-a-workflow
Categoría: Flujos de trabajo
Resumen: Learn how to choose a workflow's entry triggers: tag added, event, birthday or reward assigned.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, how-to-create-a-workflow, how-to-build-the-steps-of-a-workflow, how-to-define-the-exit-and-goal-of-a-workflow
--- CUERPO (HTML) ---
<h2>Step by step</h2>
<ol><li><strong>Open enrollment.</strong> In the builder, click the <strong>Inscripción</strong> (Enrollment) block. You will see <strong>Disparadores de entrada</strong> (Entry triggers).</li>
<li><strong>Choose the type.</strong> In <strong>Tipo</strong> (Type), choose <strong>Etiqueta agregada</strong> (Tag added) (you pick the tag), <strong>Evento</strong> (Event) (you pick the event type and, optionally, campaign and form), <strong>Cumpleaños</strong> (Birthday) or <strong>Recompensa asignada</strong> (Reward assigned) (optionally, campaign, incentive and <strong>Para terceros</strong> (For third parties)).</li>
<li><strong>Add the trigger.</strong> Click "Agregar disparador" (Add trigger).</li></ol>
<p>If you add several triggers, the person only needs to meet one.</p>
<h2>Keep in mind</h2>
<ul><li><strong>Evento</strong>: event types are shown with their technical names, for example <em>donation</em> or <em>recurrent_charge</em> (recurring charge).</li>
<li><strong>Cumpleaños</strong>: only people with a date of birth enter, once a year. For them to enter every year, turn on <strong>Permitir reinscripción</strong> (Allow re-enrollment). The timezone cannot be changed after creating the trigger.</li>
<li><strong>Recompensa asignada</strong>: requires <strong>Permitir reinscripción</strong> on and works best with a single step.</li></ul>
<h2>Frequently asked questions</h2>
<p><strong>Does a person whose email is unsubscribed enter the workflow?</strong> No. AFRUS leaves out people whose email is suppressed or who are marked as spam.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to build the steps of a workflow
Slug: how-to-build-the-steps-of-a-workflow
Categoría: Flujos de trabajo
Resumen: Learn how to add, set up, reorder and delete the steps of a workflow and how to set the wait between them.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, how-to-define-who-enters-a-workflow, how-to-set-up-an-email-in-a-workflow, how-to-define-the-exit-and-goal-of-a-workflow
--- CUERPO (HTML) ---
<h2>Step by step</h2>
<ol><li><strong>Add a step.</strong> Click "Agregar paso" (Add step) or the <strong>+</strong> on a connection.</li>
<li><strong>Choose the type.</strong> <strong>Enviar correo</strong> (Send email), <strong>Agregar etiqueta</strong> (Add tag), <strong>Eliminar etiqueta</strong> (Remove tag), <strong>Agregar puntos</strong> (Add points), <strong>Restar puntos</strong> (Subtract points) or <strong>Iniciar otro flujo</strong> (Start another workflow).</li>
<li><strong>Set up the step</strong> in the right-hand panel. If something is missing you will see <em>"Incompleto — falta:"</em> (Incomplete — missing:).</li>
<li><strong>Set the wait.</strong> In <strong>Demora</strong> (Delay) and <strong>Unidad</strong> (Unit) (minutes, hours, days or weeks). It counts from when the person enters or from the previous step.</li>
<li><strong>Reorder</strong> by dragging the step by its handle.</li></ol>
<h2>Keep in mind</h2>
<ul><li>0 is only allowed in minutes (as soon as possible).</li>
<li>A step's type cannot be changed: delete it and create another. The trash can deletes it without asking for confirmation.</li>
<li>In <strong>Iniciar otro flujo</strong>, if the target workflow is not active, the step is skipped until you activate it.</li></ul>
<h2>Frequently asked questions</h2>
<p><strong>Can I make branches like "if they opened, send A"?</strong> No. The sequence is linear; to stop early, use an exit condition.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to set up an email in a workflow
Slug: how-to-set-up-an-email-in-a-workflow
Categoría: Flujos de trabajo
Resumen: Learn how to fill in the subject, sender, attachments and design of an email inside a workflow.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, how-to-build-the-steps-of-a-workflow, how-to-activate-pause-and-archive-a-workflow, how-to-create-a-workflow
--- CUERPO (HTML) ---
<h2>Step by step</h2>
<ol><li><strong>Open the email step.</strong> Click a <strong>Enviar correo</strong> (Send email) step; <strong>Email del paso</strong> (Step email) opens.</li>
<li><strong>Write the subject.</strong> In <strong>Asunto</strong> (Subject), with "Mapa de merge tags" (Merge Tags Map) to add the person's details.</li>
<li><strong>Choose the sender.</strong> Fill in <strong>Nombre del remitente</strong> (From name) and <strong>Email del remitente</strong> (From email). If you like, add <strong>Responder a</strong> (Reply-to).</li>
<li><strong>Attach a PDF (optional).</strong> In <strong>Adjuntos</strong> (Attachments), "Agregar adjunto" (Add attachment) and choose the template. Up to 5 attachments per email.</li>
<li><strong>Design the email.</strong> Click "Editar correo" (Edit email) and start from <strong>Diseño actual</strong> (Current design), <strong>Galería</strong> (Gallery), <strong>Correos enviados</strong> (Sent emails), <strong>Editor HTML</strong> (HTML editor) or "Empezar en blanco" (Start blank).</li>
<li><strong>Check it.</strong> Click "Vista previa" (Preview email).</li></ol>
<p>Each field is saved when you leave it. AFRUS adds an unsubscribe link if your email doesn't have one.</p>
<h2>Frequently asked questions</h2>
<p><strong>Can a replaced design be recovered?</strong> No. When you choose another design, AFRUS warns that the current one will be lost.</p>
<p><strong>Does an incomplete email stop the workflow from being activated?</strong> Not always: an email without a from name or without a design doesn't stop it, and without a design it goes out empty. Check them before activating.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to define the exit and goal of a workflow
Slug: how-to-define-the-exit-and-goal-of-a-workflow
Categoría: Flujos de trabajo
Resumen: Learn how to add exit conditions to a workflow and mark which one counts as the goal.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, how-to-define-who-enters-a-workflow, how-to-build-the-steps-of-a-workflow, how-to-read-a-workflow-report
--- CUERPO (HTML) ---
<h2>Step by step</h2>
<ol><li><strong>Open the exit.</strong> Click the <strong>Salida / Meta</strong> (Exit / Goal) block.</li>
<li><strong>Add a condition.</strong> Choose <strong>Etiqueta agregada</strong> (Tag added) or <strong>Evento</strong> (Event) and click "Agregar disparador" (Add trigger).</li>
<li><strong>Mark the goal.</strong> Mark with the circle the trigger that counts as the <strong>Meta</strong> (Goal). There can only be one.</li></ol>
<p>Anyone who meets an exit condition leaves even if they have steps left. Unsubscribed or suppressed people always leave.</p>
<h2>Frequently asked questions</h2>
<p><strong>What happens if I delete the goal?</strong> The workflow has no goal and its <strong>Tasa de meta</strong> (Goal rate) will be 0%.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to adjust a workflow's settings
Slug: how-to-adjust-a-workflows-settings
Categoría: Flujos de trabajo
Resumen: Learn how to use re-enrollment, enrolling people who already match and a workflow's send window.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, how-to-define-who-enters-a-workflow, how-to-activate-pause-and-archive-a-workflow, how-to-define-the-exit-and-goal-of-a-workflow
--- CUERPO (HTML) ---
<h2>Step by step</h2>
<ol><li><strong>Open the settings.</strong> In the builder, click "Configuración" (Settings).</li>
<li><strong>Decide whether a person can enter again</strong> with <strong>Permitir reinscripción</strong> (Allow re-enrollment).</li>
<li><strong>Decide whether people who already match today enter</strong> with <strong>Inscribir leads que ya coinciden con el disparador de entrada</strong> (Enroll leads who already match the entry trigger).</li>
<li><strong>Limit the hours (optional)</strong> with <strong>Ventana de envío</strong> (Send window): <strong>Inicio</strong> (Start), <strong>Fin</strong> (End) and <strong>Omitir fines de semana</strong> (Skip weekends).</li>
<li><strong>Save.</strong> Click "Guardar" (Save).</li></ol>
<h2>Keep in mind</h2>
<ul><li>Enrolling people who already match only counts those who have the entry tag today or a donation matching an event trigger. It runs only once per workflow and has a limit of 10,000 people.</li>
<li>Use a window within the same day: one that crosses midnight delays steps by several days.</li></ul>
<h2>Frequently asked questions</h2>
<p><strong>Are steps outside the window cancelled?</strong> No. AFRUS moves them to the next allowed time.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to activate, pause and archive a workflow
Slug: how-to-activate-pause-and-archive-a-workflow
Categoría: Flujos de trabajo
Resumen: Learn how to activate a workflow, what prevents activation and how to pause, resume or archive it.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, how-to-adjust-a-workflows-settings, how-to-read-a-workflow-report, how-to-create-a-workflow
--- CUERPO (HTML) ---
<h2>Step by step</h2>
<ol><li><strong>Activate.</strong> In the builder, click "Activar" (Activate).</li>
<li><strong>Confirm.</strong> In <em>"¿Activar esta secuencia?"</em> (Activate this workflow?) decide whether to enroll people who already match and click "Activar". You will see <em>"Secuencia activada"</em> (Sequence activated).</li>
<li><strong>Pause or resume</strong> with "Pausar" (Pause) and "Reanudar" (Resume). When you resume, waits are pushed back by as long as the pause lasted.</li>
<li><strong>Archive</strong> from the list's three-dot menu with "Archivar" (Archive).</li></ol>
<h2>What prevents activation</h2>
<ul><li>Having no entry trigger or no steps.</li>
<li>An email without a subject or from email, a tag step without a tag, a points step without a whole number greater than zero, or a <strong>Iniciar otro flujo</strong> (Start another workflow) step without a target.</li>
<li>Using <strong>Recompensa asignada</strong> (Reward assigned) without <strong>Permitir reinscripción</strong> (Allow re-enrollment).</li></ul>
<h2>Frequently asked questions</h2>
<p><strong>Can an archived workflow be reactivated?</strong> No, and "Archivar" doesn't ask for confirmation. If you need it again, duplicate it.</p>
<p><strong>What happens if I edit an active workflow?</strong> The change applies immediately to the people inside.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to read a workflow's report
Slug: how-to-read-a-workflow-report
Categoría: Flujos de trabajo
Resumen: Learn how to read the indicators, exits by reason, per-step delivery and each person's history in a workflow.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, how-to-remove-or-reactivate-a-person-in-a-workflow, how-to-define-the-exit-and-goal-of-a-workflow, how-to-activate-pause-and-archive-a-workflow
--- CUERPO (HTML) ---
<h2>Step by step</h2>
<ol><li><strong>Open the report.</strong> Click the workflow's row or "Ver reporte" (View report).</li>
<li><strong>Look at the indicators:</strong> <strong>Inscriptos</strong> (Enrolled), <strong>Activos</strong> (Active), <strong>Completados</strong> (Completed) and <strong>Tasa de meta</strong> (Goal rate).</li>
<li><strong>Check Exited by reason</strong> to know why people left.</li>
<li><strong>Check Per-step delivery:</strong> <strong>Enviados</strong> (Sent), <strong>Fallidos</strong> (Failed) and <strong>Omitidos</strong> (Skipped). Click a number to see the people.</li>
<li><strong>Find a person</strong> in <strong>Inscripciones</strong> (Enrollments) and open their <strong>Historial</strong> (History) to see whether they opened or clicked.</li></ol>
<h2>Frequently asked questions</h2>
<p><strong>Does "Sent" mean the person read the email?</strong> No. It means AFRUS handed it over for sending.</p>
<p><strong>Does the report refresh on its own?</strong> No. Reload the page to see new data.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to remove or reactivate a person in a workflow
Slug: how-to-remove-or-reactivate-a-person-in-a-workflow
Categoría: Flujos de trabajo
Resumen: Learn how to remove a person from a workflow and how to bring them back if you made a mistake.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, how-to-read-a-workflow-report, how-to-see-workflow-sends-in-a-persons-profile, how-to-activate-pause-and-archive-a-workflow
--- CUERPO (HTML) ---
<h2>Step by step</h2>
<ol><li><strong>Open the workflow's report</strong> and find the person in <strong>Inscripciones</strong> (Enrollments).</li>
<li><strong>Remove them.</strong> On an <strong>Activo</strong> (Active) row, click "Quitar del flujo" (Remove from workflow). They show as <strong>Excluido</strong> (Exited) with reason <strong>Manual</strong>.</li>
<li><strong>Bring them back if needed.</strong> On an exited row with reason <strong>Manual</strong>, click "Reactivar" (Reactivate). They continue from the step they had pending.</li></ol>
<h2>Frequently asked questions</h2>
<p><strong>Can any exit be undone?</strong> No. Only a <strong>Manual</strong> exit, and not in an archived workflow. "Quitar del flujo" doesn't ask for confirmation.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: en
Título: How to see a workflow's sends in a person's profile
Slug: how-to-see-workflow-sends-in-a-persons-profile
Categoría: Flujos de trabajo
Resumen: Learn how to recognize each workflow's emails and milestones in a person's Eventos (Events) tab.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, how-to-read-a-workflow-report, how-to-remove-or-reactivate-a-person-in-a-workflow, how-to-build-the-steps-of-a-workflow
--- CUERPO (HTML) ---
<h2>Step by step</h2>
<ol><li><strong>Open the person.</strong> In <strong>Personas</strong> (People), click their <strong>ID</strong>.</li>
<li><strong>Go to the Eventos (Events) tab</strong> and check the <strong>Registro de eventos</strong> (Event log).</li>
<li><strong>Recognize the sends.</strong> Emails from a workflow carry the <strong>Secuencia</strong> (Sequence) label and the line "nombre del flujo · Paso número" (workflow name · Step number). <strong>Secuencia iniciada</strong> (Sequence started), <strong>Secuencia completada</strong> (Sequence completed) and <strong>Secuencia finalizada</strong> (Sequence exited) show when they entered, finished or left.</li></ol>
<h2>Frequently asked questions</h2>
<p><strong>What is "Legacy sequence"?</strong> Emails from sequences in the previous version of AFRUS (Afrus Classic).</p>
=== FIN ===
```

## Português

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Guia completo de Fluxos de trabalho (Workflows)
Slug: guia-completa-de-flujos-de-trabajo
Categoría: Flujos de trabajo
Resumen: Aprenda o que é um fluxo de trabalho na AFRUS, para que serve, quem entra, o que acontece em cada etapa e como ler o relatório.
Tiempo de lectura: 2 min
Video: no
Imagen de portada: pendiente
Relacionados: como-criar-um-fluxo-de-trabalho, como-definir-quem-entra-em-um-fluxo, como-montar-as-etapas-de-um-fluxo, como-configurar-um-e-mail-em-um-fluxo, como-definir-a-saida-e-a-meta-de-um-fluxo, como-ajustar-as-configuracoes-de-um-fluxo, como-ativar-pausar-e-arquivar-um-fluxo, como-ler-o-relatorio-de-um-fluxo, como-tirar-ou-reativar-uma-pessoa-em-um-fluxo, como-ver-os-envios-de-um-fluxo-no-perfil-da-pessoa
--- CUERPO (HTML) ---
<p><strong>Um fluxo de trabalho (workflow) é uma sequência automática de etapas que a AFRUS executa para cada pessoa, uma por uma:</strong> e-mails, etiquetas, pontos de scoring ou a passagem para outro fluxo.</p>
<p>Cada pessoa entra quando cumpre um gatilho de entrada (por exemplo, recebe uma etiqueta ou faz uma doação), avança conforme as esperas que você definir e sai ao terminar ou quando cumpre uma condição de saída. Você encontra em <strong>Interacciones &gt; Flujos de trabajo</strong> (Interações &gt; Fluxos de trabalho).</p>
<h2>Para que serve</h2>
<ul><li><strong>Dar boas-vindas, agradecer ou fazer acompanhamento sem trabalho manual</strong>, depois de uma etiqueta, uma doação, um aniversário ou uma recompensa atribuída.</li>
<li><strong>Espaçar vários e-mails no tempo</strong> sem programar cada envio.</li>
<li><strong>Organizar e pontuar sua base</strong> com etiquetas e pontos de scoring.</li>
<li><strong>Encadear sequências</strong> e <strong>entregar incentivos</strong> digitais.</li>
<li><strong>Parar de escrever para quem já cumpriu o objetivo</strong> com uma condição de saída marcada como <strong>Meta</strong>.</li></ul>
<h2>Antes de começar</h2>
<ul><li>Está disponível para todas as organizações.</li>
<li>Para criar um fluxo você precisa do <strong>domínio de e-mail verificado</strong>. Se não estiver, o botão "Nuevo workflow" (Novo workflow) aparece desativado.</li></ul>
<h2>Como funciona, passo a passo</h2>
<ol><li><strong>Crie o fluxo.</strong> Ele fica em <strong>Borrador</strong> (Rascunho) e ninguém entra até você ativá-lo.</li>
<li><strong>Defina quem entra</strong> com os gatilhos <strong>Etiqueta agregada</strong> (Etiqueta adicionada), <strong>Evento</strong>, <strong>Cumpleaños</strong> (Aniversário) ou <strong>Recompensa asignada</strong> (Recompensa atribuída).</li>
<li><strong>Monte as etapas</strong> e as esperas entre elas.</li>
<li><strong>Configure os e-mails</strong>: assunto, remetente, anexos e design.</li>
<li><strong>Defina a saída e a meta.</strong></li>
<li><strong>Ajuste as configurações</strong>: reinscrição, inscrição de quem já corresponde e janela de envio.</li>
<li><strong>Ative o fluxo</strong> e depois pause ou arquive quando precisar.</li>
<li><strong>Leia o relatório</strong>, tire ou reative pessoas e veja os envios no perfil de cada pessoa.</li></ol>
<h2>Perguntas frequentes</h2>
<p><strong>Posso excluir um fluxo?</strong> Não. Arquive-o para que pare de funcionar.</p>
<p><strong>A sequência pode ter ramificações?</strong> Não. Ela é linear; para encerrar antes, use uma condição de saída.</p>
<p><strong>Posso inscrever pessoas manualmente?</strong> Não. As pessoas entram por um gatilho ou com a opção de inscrever quem já corresponde.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como criar um fluxo de trabalho
Slug: como-criar-um-fluxo-de-trabalho
Categoría: Flujos de trabajo
Resumen: Aprenda a criar um fluxo de trabalho na AFRUS do zero, duplicando um existente ou importando do Afrus Classic.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-definir-quem-entra-em-um-fluxo, como-montar-as-etapas-de-um-fluxo, como-ativar-pausar-e-arquivar-um-fluxo
--- CUERPO (HTML) ---
<h2>Antes de começar</h2>
<ul><li>Seu domínio de e-mail deve estar verificado. Você vê isso no cartão de domínio acima da lista.</li></ul>
<h2>Passo a passo</h2>
<ol><li><strong>Abra a seção.</strong> Acesse <strong>Interacciones &gt; Flujos de trabajo</strong> (Interações &gt; Fluxos de trabalho).</li>
<li><strong>Comece um novo.</strong> Clique em "Nuevo workflow" (Novo workflow).</li>
<li><strong>Dê um nome.</strong> Escreva o <strong>Nombre</strong> (Nome) (obrigatório) e, se quiser, uma <strong>Descripción</strong> (Descrição).</li>
<li><strong>Crie o fluxo.</strong> Clique em "Crear" (Criar). Ele fica em <strong>Borrador</strong> (Rascunho) e o construtor se abre.</li></ol>
<h2>Outras formas de começar</h2>
<ul><li><strong>Duplicar:</strong> no menu de três pontos de um fluxo, escolha "Duplicar". Você verá <em>"Flujo duplicado como borrador"</em> (Fluxo duplicado como rascunho).</li>
<li><strong>Importar de Afrus Classic</strong> (Importar do Afrus Classic): clique em "Importar de Afrus Classic" (Importar do Afrus Classic), escolha a sequência e clique em "Importar". Revise os avisos e pause a sequência no Classic antes de ativar a cópia, para que ninguém receba os e-mails duas vezes.</li></ul>
<h2>Perguntas frequentes</h2>
<p><strong>Por que o botão "Novo workflow" está desativado?</strong> Porque seu domínio de e-mail não está verificado. Configure-o com "Configurar DNS" no cartão de domínio.</p>
<p><strong>Posso excluir uma cópia feita por engano?</strong> Não. Deixe-a em Rascunho: ela não faz nada enquanto você não a ativar.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como definir quem entra em um fluxo
Slug: como-definir-quem-entra-em-um-fluxo
Categoría: Flujos de trabajo
Resumen: Aprenda a escolher os gatilhos de entrada de um fluxo: etiqueta adicionada, evento, aniversário ou recompensa atribuída.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-criar-um-fluxo-de-trabalho, como-montar-as-etapas-de-um-fluxo, como-definir-a-saida-e-a-meta-de-um-fluxo
--- CUERPO (HTML) ---
<h2>Passo a passo</h2>
<ol><li><strong>Abra a inscrição.</strong> No construtor, clique no bloco <strong>Inscripción</strong> (Inscrição). Você verá <strong>Disparadores de entrada</strong> (Gatilhos de entrada).</li>
<li><strong>Escolha o tipo.</strong> Em <strong>Tipo</strong>, escolha <strong>Etiqueta agregada</strong> (Etiqueta adicionada) (você escolhe a etiqueta), <strong>Evento</strong> (você escolhe o tipo de evento e, se quiser, campanha e formulário), <strong>Cumpleaños</strong> (Aniversário) ou <strong>Recompensa asignada</strong> (Recompensa atribuída) (se quiser, campanha, incentivo e <strong>Para terceros</strong> (Para terceiros)).</li>
<li><strong>Adicione o gatilho.</strong> Clique em "Agregar disparador" (Adicionar gatilho).</li></ol>
<p>Se adicionar vários gatilhos, basta que a pessoa cumpra um.</p>
<h2>Para considerar</h2>
<ul><li><strong>Evento:</strong> os tipos de evento aparecem com o nome técnico em inglês, por exemplo <em>donation</em> (doação) ou <em>recurrent_charge</em> (cobrança recorrente).</li>
<li><strong>Cumpleaños</strong>: só entram pessoas com data de nascimento, uma vez por ano. Para que entrem todo ano, ative <strong>Permitir reinscripción</strong> (Permitir reinscrição). O fuso horário não pode ser alterado depois de criar o gatilho.</li>
<li><strong>Recompensa asignada</strong>: exige <strong>Permitir reinscripción</strong> ativado e funciona melhor com uma única etapa.</li></ul>
<h2>Perguntas frequentes</h2>
<p><strong>Uma pessoa com o e-mail descadastrado entra no fluxo?</strong> Não. A AFRUS deixa de fora quem tem o e-mail suprimido ou está marcado como spam.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como montar as etapas de um fluxo
Slug: como-montar-as-etapas-de-um-fluxo
Categoría: Flujos de trabajo
Resumen: Aprenda a adicionar, configurar, reordenar e excluir as etapas de um fluxo de trabalho e a definir a espera entre elas.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-definir-quem-entra-em-um-fluxo, como-configurar-um-e-mail-em-um-fluxo, como-definir-a-saida-e-a-meta-de-um-fluxo
--- CUERPO (HTML) ---
<h2>Passo a passo</h2>
<ol><li><strong>Adicione uma etapa.</strong> Clique em "Agregar paso" (Adicionar etapa) ou no <strong>+</strong> de uma conexão.</li>
<li><strong>Escolha o tipo.</strong> <strong>Enviar correo</strong> (Enviar e-mail), <strong>Agregar etiqueta</strong> (Adicionar etiqueta), <strong>Eliminar etiqueta</strong> (Remover etiqueta), <strong>Agregar puntos</strong> (Adicionar pontos), <strong>Restar puntos</strong> (Subtrair pontos) ou <strong>Iniciar otro flujo</strong> (Iniciar outro fluxo).</li>
<li><strong>Configure a etapa</strong> no painel da direita. Se faltar algo você verá <em>"Incompleto — falta:"</em>.</li>
<li><strong>Defina a espera.</strong> Em <strong>Demora</strong> (Atraso) e <strong>Unidad</strong> (Unidade) (minutos, horas, dias ou semanas). Conta a partir da entrada da pessoa ou da etapa anterior.</li>
<li><strong>Reordene</strong> arrastando a etapa pela alça.</li></ol>
<h2>Para considerar</h2>
<ul><li>O 0 só é permitido em minutos (assim que possível).</li>
<li>O tipo de uma etapa não pode ser alterado: exclua-a e crie outra. A lixeira a exclui sem pedir confirmação.</li>
<li>Em <strong>Iniciar otro flujo</strong>, se o fluxo de destino não estiver ativo, a etapa é ignorada até você ativá-lo.</li></ul>
<h2>Perguntas frequentes</h2>
<p><strong>Posso criar ramificações do tipo "se abriu, envie A"?</strong> Não. A sequência é linear; para encerrar antes, use uma condição de saída.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como configurar um e-mail em um fluxo
Slug: como-configurar-um-e-mail-em-um-fluxo
Categoría: Flujos de trabajo
Resumen: Aprenda a preencher o assunto, o remetente, os anexos e o design de um e-mail dentro de um fluxo de trabalho.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-montar-as-etapas-de-um-fluxo, como-ativar-pausar-e-arquivar-um-fluxo, como-criar-um-fluxo-de-trabalho
--- CUERPO (HTML) ---
<h2>Passo a passo</h2>
<ol><li><strong>Abra a etapa de e-mail.</strong> Clique em uma etapa <strong>Enviar correo</strong> (Enviar e-mail); abre <strong>Email del paso</strong> (E-mail da etapa).</li>
<li><strong>Escreva o assunto.</strong> Em <strong>Asunto</strong> (Assunto), com "Mapa de merge tags" para adicionar dados da pessoa.</li>
<li><strong>Escolha o remetente.</strong> Preencha <strong>Nombre del remitente</strong> (Nome do remetente) e <strong>Email del remitente</strong> (E-mail do remetente). Se quiser, adicione <strong>Responder a</strong> (Responder para).</li>
<li><strong>Anexe um PDF (opcional).</strong> Em <strong>Adjuntos</strong> (Anexos), "Agregar adjunto" (Adicionar anexo) e escolha o modelo. Máximo de 5 anexos por e-mail.</li>
<li><strong>Desenhe o e-mail.</strong> Clique em "Editar correo" (Editar e-mail) e parta de <strong>Diseño actual</strong> (Design atual), <strong>Galería</strong> (Galeria), <strong>Correos enviados</strong> (E-mails enviados), <strong>Editor HTML</strong> ou "Empezar en blanco" (Começar em branco).</li>
<li><strong>Confira.</strong> Clique em "Vista previa" (Pré-visualizar).</li></ol>
<p>Cada campo é salvo ao sair dele. A AFRUS adiciona um link de descadastro se o seu e-mail não tiver um.</p>
<h2>Perguntas frequentes</h2>
<p><strong>É possível recuperar um design substituído?</strong> Não. Ao escolher outro design, a AFRUS avisa que o atual será perdido.</p>
<p><strong>Um e-mail incompleto impede ativar o fluxo?</strong> Nem sempre: um e-mail sem nome do remetente ou sem design não impede, e sem design sai vazio. Revise antes de ativar.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como definir a saída e a meta de um fluxo
Slug: como-definir-a-saida-e-a-meta-de-um-fluxo
Categoría: Flujos de trabajo
Resumen: Aprenda a adicionar condições de saída a um fluxo de trabalho e a marcar qual conta como meta.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-definir-quem-entra-em-um-fluxo, como-montar-as-etapas-de-um-fluxo, como-ler-o-relatorio-de-um-fluxo
--- CUERPO (HTML) ---
<h2>Passo a passo</h2>
<ol><li><strong>Abra a saída.</strong> Clique no bloco <strong>Salida / Meta</strong> (Saída / Meta).</li>
<li><strong>Adicione uma condição.</strong> Escolha <strong>Etiqueta agregada</strong> (Etiqueta adicionada) ou <strong>Evento</strong> e clique em "Agregar disparador" (Adicionar gatilho).</li>
<li><strong>Marque a meta.</strong> Marque com o círculo o gatilho que conta como <strong>Meta</strong>. Só pode haver um.</li></ol>
<p>Quem cumpre uma condição de saída sai mesmo que ainda tenha etapas. Pessoas descadastradas ou suprimidas sempre saem.</p>
<h2>Perguntas frequentes</h2>
<p><strong>O que acontece se eu excluir a meta?</strong> O fluxo fica sem meta e a <strong>Tasa de meta</strong> (Taxa de meta) será 0%.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como ajustar as configurações de um fluxo
Slug: como-ajustar-as-configuracoes-de-um-fluxo
Categoría: Flujos de trabajo
Resumen: Aprenda a usar a reinscrição, a inscrição de quem já corresponde e a janela de envio de um fluxo de trabalho.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-definir-quem-entra-em-um-fluxo, como-ativar-pausar-e-arquivar-um-fluxo, como-definir-a-saida-e-a-meta-de-um-fluxo
--- CUERPO (HTML) ---
<h2>Passo a passo</h2>
<ol><li><strong>Abra as configurações.</strong> No construtor, clique em "Configuración" (Configurações).</li>
<li><strong>Decida se uma pessoa pode entrar de novo</strong> com <strong>Permitir reinscripción</strong> (Permitir reinscrição).</li>
<li><strong>Decida se entram os que já correspondem hoje</strong> com <strong>Inscribir leads que ya coinciden con el disparador de entrada</strong> (Inscrever leads que já correspondem ao gatilho de entrada).</li>
<li><strong>Limite os horários (opcional)</strong> com <strong>Ventana de envío</strong> (Janela de envio): <strong>Inicio</strong> (Início), <strong>Fin</strong> (Fim) e <strong>Omitir fines de semana</strong> (Pular fins de semana).</li>
<li><strong>Salve.</strong> Clique em "Guardar" (Salvar).</li></ol>
<h2>Para considerar</h2>
<ul><li>A inscrição de quem já corresponde só conta quem tem hoje a etiqueta de entrada ou uma doação que corresponde a um gatilho de evento. É feita uma única vez por fluxo e tem limite de 10.000 pessoas.</li>
<li>Use uma janela dentro do mesmo dia: uma que atravessa a meia-noite atrasa as etapas vários dias.</li></ul>
<h2>Perguntas frequentes</h2>
<p><strong>As etapas fora da janela são canceladas?</strong> Não. A AFRUS as deixa para o próximo horário permitido.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como ativar, pausar e arquivar um fluxo
Slug: como-ativar-pausar-e-arquivar-um-fluxo
Categoría: Flujos de trabajo
Resumen: Aprenda a ativar um fluxo de trabalho, o que impede a ativação e como pausar, retomar ou arquivar.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-ajustar-as-configuracoes-de-um-fluxo, como-ler-o-relatorio-de-um-fluxo, como-criar-um-fluxo-de-trabalho
--- CUERPO (HTML) ---
<h2>Passo a passo</h2>
<ol><li><strong>Ative.</strong> No construtor, clique em "Activar" (Ativar).</li>
<li><strong>Confirme.</strong> Em <em>"¿Activar esta secuencia?"</em> (Ativar esta sequência?) decida se inscreve quem já corresponde e clique em "Activar". Você verá <em>"Secuencia activada"</em> (Sequência ativada).</li>
<li><strong>Pause ou retome</strong> com "Pausar" e "Reanudar" (Retomar). Ao retomar, as esperas são adiadas pelo tempo que durou a pausa.</li>
<li><strong>Arquive</strong> pelo menu de três pontos da lista com "Archivar" (Arquivar).</li></ol>
<h2>O que impede a ativação</h2>
<ul><li>Não ter gatilho de entrada ou etapas.</li>
<li>Um e-mail sem assunto ou sem e-mail do remetente, uma etapa de etiqueta sem etiqueta, uma etapa de pontos sem um número inteiro maior que zero ou uma etapa <strong>Iniciar otro flujo</strong> (Iniciar outro fluxo) sem destino.</li>
<li>Usar <strong>Recompensa asignada</strong> (Recompensa atribuída) sem <strong>Permitir reinscripción</strong> (Permitir reinscrição).</li></ul>
<h2>Perguntas frequentes</h2>
<p><strong>Um fluxo arquivado pode ser reativado?</strong> Não, e "Archivar" não pede confirmação. Se precisar dele de novo, duplique-o.</p>
<p><strong>O que acontece se eu editar um fluxo ativo?</strong> A alteração se aplica imediatamente às pessoas que estão dentro.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como ler o relatório de um fluxo
Slug: como-ler-o-relatorio-de-um-fluxo
Categoría: Flujos de trabajo
Resumen: Aprenda a ler os indicadores, as saídas por motivo, a entrega por etapa e o histórico de cada pessoa em um fluxo.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-tirar-ou-reativar-uma-pessoa-em-um-fluxo, como-definir-a-saida-e-a-meta-de-um-fluxo, como-ativar-pausar-e-arquivar-um-fluxo
--- CUERPO (HTML) ---
<h2>Passo a passo</h2>
<ol><li><strong>Abra o relatório.</strong> Clique na linha do fluxo ou em "Ver reporte" (Ver relatório).</li>
<li><strong>Veja os indicadores:</strong> <strong>Inscriptos</strong> (Inscritos), <strong>Activos</strong> (Ativos), <strong>Completados</strong> (Concluídos) e <strong>Tasa de meta</strong> (Taxa de meta).</li>
<li><strong>Revise Saídas por motivo</strong> para saber por que as pessoas saíram.</li>
<li><strong>Revise Entrega por etapa:</strong> <strong>Enviados</strong>, <strong>Fallidos</strong> (Falhados) e <strong>Omitidos</strong> (Ignorados). Clique em um número para ver as pessoas.</li>
<li><strong>Procure uma pessoa</strong> em <strong>Inscripciones</strong> (Inscrições) e abra o <strong>Historial</strong> (Histórico) para ver se abriu ou clicou.</li></ol>
<h2>Perguntas frequentes</h2>
<p><strong>"Enviados" quer dizer que a pessoa leu o e-mail?</strong> Não. Quer dizer que a AFRUS o entregou para envio.</p>
<p><strong>O relatório se atualiza sozinho?</strong> Não. Recarregue a página para ver dados novos.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como tirar ou reativar uma pessoa em um fluxo
Slug: como-tirar-ou-reativar-uma-pessoa-em-um-fluxo
Categoría: Flujos de trabajo
Resumen: Aprenda a tirar uma pessoa de um fluxo de trabalho e a trazê-la de volta se você se enganou.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-ler-o-relatorio-de-um-fluxo, como-ver-os-envios-de-um-fluxo-no-perfil-da-pessoa, como-ativar-pausar-e-arquivar-um-fluxo
--- CUERPO (HTML) ---
<h2>Passo a passo</h2>
<ol><li><strong>Abra o relatório do fluxo</strong> e procure a pessoa em <strong>Inscripciones</strong> (Inscrições).</li>
<li><strong>Tire a pessoa.</strong> Em uma linha <strong>Activo</strong> (Ativo), clique em "Quitar del flujo" (Remover do fluxo). Ela fica como <strong>Excluido</strong> (Excluído) com motivo <strong>Manual</strong>.</li>
<li><strong>Traga de volta se precisar.</strong> Em uma linha excluída com motivo <strong>Manual</strong>, clique em "Reactivar" (Reativar). Ela continua a partir da etapa pendente.</li></ol>
<h2>Perguntas frequentes</h2>
<p><strong>Qualquer saída pode ser desfeita?</strong> Não. Só a saída <strong>Manual</strong>, e não em um fluxo arquivado. "Quitar del flujo" não pede confirmação.</p>
=== FIN ===
```

```text
=== TUTORIAL ===
Idioma: pt-BR
Título: Como ver os envios de um fluxo no perfil da pessoa
Slug: como-ver-os-envios-de-um-fluxo-no-perfil-da-pessoa
Categoría: Flujos de trabajo
Resumen: Aprenda a reconhecer na aba Eventos de uma pessoa os e-mails e os momentos de cada fluxo de trabalho.
Tiempo de lectura: 1 min
Video: no
Imagen de portada: pendiente
Relacionados: guia-completa-de-flujos-de-trabajo, como-ler-o-relatorio-de-um-fluxo, como-tirar-ou-reativar-uma-pessoa-em-um-fluxo, como-montar-as-etapas-de-um-fluxo
--- CUERPO (HTML) ---
<h2>Passo a passo</h2>
<ol><li><strong>Abra a pessoa.</strong> Em <strong>Personas</strong> (Pessoas), clique no <strong>ID</strong> dela.</li>
<li><strong>Entre na aba Eventos</strong> e revise o <strong>Registro de eventos</strong>.</li>
<li><strong>Reconheça os envios.</strong> Os e-mails de um fluxo levam a etiqueta <strong>Secuencia</strong> (Sequência) e a linha "nombre del flujo · Paso número" (nome do fluxo · Etapa número). <strong>Secuencia iniciada</strong> (Sequência iniciada), <strong>Secuencia completada</strong> (Sequência concluída) e <strong>Secuencia finalizada</strong> (Sequência encerrada) mostram quando entrou, terminou ou saiu.</li></ol>
<h2>Perguntas frequentes</h2>
<p><strong>O que é "Sequência legada"?</strong> São os e-mails das sequências da versão anterior da AFRUS (Afrus Classic).</p>
=== FIN ===
```
