# Guía de Personas

Después de leer esta guía sabrás qué es Personas, para qué te sirve y cómo crear, filtrar, descargar, gestionar y eliminar a tus contactos, además de usar todo lo que ofrece el perfil de cada persona, incluido el historial de cambios de sus datos.

*Módulo: Personas · Menú: **Personas** · Audiencia: equipos de recaudación, atención a donantes y comunicaciones*

---

## Qué es Personas

**Personas es la base de contactos de tu organización en AFRUS.** Aquí está cada persona que se registró, donó o que tu equipo creó a mano, con sus datos, etiquetas, consentimientos de comunicación (opt-in), métodos de pago guardados, transacciones, suscripciones, notas, recordatorios, el historial de lo que ha hecho y el historial de cambios de su perfil.

Al entrar verás los **Indicadores globales** (**Total de personas**, **Activos**, **Suscriptores** y **Monto total**), un buscador, una barra de fechas, los botones "Crear persona", "Acciones" y "Ver procesos", y la tabla de personas. Al hacer clic en el **ID** de una persona se abre su perfil, con las pestañas **Contacto**, **Transacciones**, **Subscripciones**, **Recordatorios**, **Notas**, **Eventos** e **Historial**.

## Para qué sirve

- **Encontrar a tus contactos.** Busca y filtra por etiqueta, tipo, scoring, campaña, widget, UTM, si son contactables y fechas.
- **Conocer a cada persona.** Ve su perfil completo y el historial de todo lo que ha hecho.
- **Saber quién cambió qué.** Revisa en **Historial** cada cambio en los datos de la persona, con la fecha, quién lo hizo y el valor anterior y el nuevo.
- **Registrar y cobrar donaciones.** Registra donaciones manuales, cobra con una tarjeta guardada o crea suscripciones desde su perfil.
- **Respetar sus preferencias.** Gestiona el consentimiento de comunicación (opt-in) por canal.
- **Contactarla directamente.** Envíale un link de pago personalizado o un correo.
- **Cobrar con Pix o boleto** (solo organizaciones en Brasil). Crea un Pix o un boleto puntual aunque la persona no tenga tarjeta guardada.
- **Saldar un mes de su suscripción.** Aplica una donación única que hizo aparte al cobro pendiente de su suscripción.
- **Trabajar con grupos.** Exporta, etiqueta o elimina grupos de personas.

## Antes de empezar

- **Permisos.** Para eliminar personas tu usuario necesita permiso para editar personas.
- **Cuentas Donación Segura.** Si tu cuenta tiene el rol **Donación Segura**, en Personas puedes consultar la lista y los perfiles y exportar, pero no crear, editar ni borrar personas, ni cambiar etiquetas, notas, recordatorios u opt-in, ni enviarles mensajes, ni crear transacciones, suscripciones, links de pago o reembolsos. Esas opciones no aparecen en pantalla. Las demás secciones del menú muestran *"Disponible en la versión completa"*: para usarlas, pulsa "Escríbenos" o habla con tu CSM.

---

# Paso a paso

## Cómo crear una persona

1. **Abre el formulario.** En **Personas**, pulsa "Crear persona".
   ![Formulario Crear Persona con Información Básica, Más información, Etiquetas y Opt In](img/como-crear-una-persona-01.webp)

2. **Completa los datos.** El **Correo electrónico** es obligatorio y debe tener un formato válido; **Nombre** y **Apellido** solo aceptan letras. También puedes llenar **Número de teléfono**, **Tipo de documento**, **Documento**, **Campaña**, **Widget**, fecha de nacimiento, país, estado, ciudad, código postal, zona horaria, dirección, empresa y **Etiquetas**. Cuantos más datos completes, mejor podrás segmentar después. **Tratamiento**, **Género** y **Sitio web** no están en este formulario: complétalos después con "Editar" en la pestaña **Contacto** del perfil.

3. **Completa los campos personalizados.** En la sección **Información Personalizada** aparecen los campos propios de tu organización.

4. **Registra el consentimiento, si lo dio.** Marca **Aceptación de términos y condiciones y políticas de privacidad** solo si la persona aceptó recibir comunicaciones. Esta casilla acepta **todos** los canales de comunicación a la vez.

5. **Guarda.** Pulsa "Guardar" para volver a la lista, o "Guardar y crear otro" para limpiar el formulario y crear otra persona.

Al terminar verás *"Lead creado con éxito"* y la persona aparecerá en la lista.

> **Importante:** no puedes crear una persona con un correo que ya existe en tu organización. Si lo intentas, el error puede aparecer como el texto técnico `already_exists_email`: significa que ese correo ya está registrado. Búscalo en la lista y edita esa persona.

## Cómo filtrar un grupo de personas

1. **Usa la barra de filtros.** Sobre la tabla tienes **Tags** (una etiqueta), **Tipo** (**Lead**, **Activo** o **Recurrente**), **Scoring** (un rango), **Campaña**, **Widgets**, **UtmCampaign** y el botón "Solo contactables".
   ![Barra de filtros de Personas con Tags, Tipo, Scoring, Campaña, Widgets, UtmCampaign y Solo contactables](img/como-filtrar-un-grupo-de-personas-01.webp)

2. **Busca a alguien en concreto.** En el buscador, elige buscar por **Nombre**, **Documento de identidad**, **Correo electrónico**, **Teléfono** o **ID de Lead**.

3. **Ajusta las fechas.** La barra de fechas filtra por la fecha de creación de la persona.

4. **Revisa o limpia los filtros.** Cada filtro activo aparece como una etiqueta que puedes quitar con la X. Para limpiar todo, pulsa "Restablecer".

Al terminar, la tabla y el texto *"Total de personas que coinciden: N."* se actualizan. Pasa el ratón por el icono de información junto a ese texto para ver si el total incluye o no a las personas no contactables.

> **Importante:** al abrir la lista, el rango de fechas es **el mes en curso**. En cuanto aplicas un filtro o una búsqueda, el rango pasa a **ALL** (todas las fechas).

- **Widget de origen** y **UTM Campaign de origen** muestran la primera inscripción de la persona. Si filtras por otro widget o UTM y aparece, es porque también pertenece a ese, aunque se registró primero en el que se muestra.
- **Solo contactables** deja fuera los rebotes duros, las bajas y los correos deshabilitados. Por eso los totales pueden ser menores que los de Segmentos.

## Cómo descargar un grupo de personas

1. **Filtra la lista.** Aplica los filtros, la búsqueda y las fechas que necesites.

2. **Elige qué filas exportar (opcional).** Marca las filas que quieras. Si marcas toda la página, aparece el enlace **Seleccionar las N personas de la base.** El contador verde junto a la paginación muestra cuántas personas tienes seleccionadas: se queda en 0 hasta que marcas filas o seleccionas toda la base.

3. **Abre la exportación.** Pulsa "Acciones" y elige "Exportar".
   ![Ventana Descargas con Fuente de datos y Tipo de archivo](img/como-descargar-un-grupo-de-personas-03.webp)

4. **Elige la fuente de datos.** En **Fuente de datos**, elige **Base de datos en tiempo real** (datos actuales) o **Datos analizados** (*"Estos datos se actualizan cada 24 horas"*).

5. **Elige el formato y confirma.** En **Tipo de archivo** elige xlsx o csv y pulsa "Confirmar".

Al terminar verás *"El proceso de exportacion ha comenzado, ten en cuenta que puede demorar unos minutos en completarse."* con el enlace **Ir a descargas**. El archivo queda en **Data > Descargas** y puedes descargarlo hasta 7 días después de generado.

- Si marcaste filas (sin seleccionar toda la base), se exportan solo esas. Si no marcaste nada o elegiste toda la base, se exportan las personas que cumplen los filtros, la búsqueda y las fechas.
- La exportación en tiempo real incluye una columna por cada campo personalizado.
- Las personas marcadas como spam no se exportan.
- Si ninguna persona coincide verás *"No se encontraron personas que coincidan con los filtros seleccionados. Ajusta los criterios e intenta nuevamente."*

> **Importante:** el filtro "Solo contactables" no se aplica a la exportación: el archivo puede incluir personas no contactables aunque el filtro esté activo. Por ahora no hay una alternativa dentro de esta pantalla; revisa el archivo antes de usarlo para un envío.

## Cómo ver los eventos que ha hecho una persona

1. **Abre el perfil.** En **Personas**, haz clic en el **ID** de la persona.

2. **Entra en la pestaña Eventos.** Arriba verás el **Estado opt-in / opt-out** de cada canal (*"Activo desde …"* o *"No registrado"*).
   ![Pestaña Eventos del perfil con el Estado opt-in / opt-out y el Registro de eventos](img/como-ver-los-eventos-de-una-persona-02.webp)

3. **Recorre el historial.** En **Registro de eventos** verás el **Total de eventos**, agrupado por mes. Se cargan 10 eventos y aparecen más al desplazarte. Puedes filtrar por fechas.

4. **Abre un evento.** Haz clic en él para ver su detalle: **ID del evento**, **Monto**, **Score** y, si es un mensaje, la plantilla, el remitente y el destinatario, entre otros datos.

5. **Actualiza la lista si hace falta.** El botón con la hora de la última actualización recarga los eventos.

Los correos de un flujo de trabajo aparecen con la etiqueta **Secuencia**, el nombre del flujo y el paso; los de las secuencias antiguas, como **Secuencia heredada** (ver [Dónde ver los envíos de un flujo en el perfil de la persona](../interacciones/flujos-de-trabajo-guide.md#dónde-ver-los-envíos-de-un-flujo-en-el-perfil-de-la-persona)).

## Cómo ver qué cambió en el perfil de una persona

Úsalo cuando quieras saber quién cambió un dato de la persona (por ejemplo, su correo o su teléfono), cuándo lo hizo y qué valor tenía antes.

1. **Abre el perfil.** En **Personas**, haz clic en el **ID** de la persona.
2. **Entra en la pestaña Historial.** Es la última pestaña, después de **Eventos**. Verás la tabla *Historial de cambios*.
<!-- captura pendiente: como-ver-el-historial-de-cambios-de-una-persona-01 — pestaña Historial del perfil con la tabla Historial de cambios y varias filas (datos difuminados) -->
3. **Lee cada fila.** Cada cambio muestra:
   - **Fecha:** día y hora del cambio.
   - **Modificado por:** el usuario que hizo el cambio, o **Sistema** si no lo hizo una persona de tu equipo.
   - **Campo:** el dato que cambió (por ejemplo, **Correo electrónico**, **Teléfono**, **Tratamiento**, **Empresa**, **Campos personalizados**, **Estado del correo** o **Etiquetas**).
   - **Antes** y **Después:** el valor anterior y el nuevo. Un valor vacío aparece como **(vacío)**, y los datos de sí o no, como **Sí** o **No**. En las etiquetas verás **Etiqueta añadida** o **Etiqueta eliminada**.
4. **Cambia de página o el número de filas.** Con los controles de abajo de la tabla puedes ver 10, 25, 50 o 100 cambios por página (por defecto, 25).

Si todavía no hay cambios verás *"Aún no hay cambios registrados"*. Así tu equipo puede revisar un dato que cambió sin tener que preguntar quién lo tocó.

## Cómo activar o desactivar el opt-in

1. **Abre la ventana de opt-in.** En el perfil de la persona, pulsa "Editar Opt In".
   ![Ventana Editar Opt In con la aceptación universal y los canales de comunicación](img/como-activar-o-desactivar-el-opt-in-01.webp)

2. **Marca o desmarca los consentimientos.**
   - **Aceptación de terminos y Condiciones Universal**: marca todo y bloquea el resto de opciones.
   - **Aceptación de terminos condiciones**.
   - **Aceptación de comunicaciones de marketing**: marca o desmarca todos los canales a la vez.
   - **Recibir comunicaciones por**, canal por canal: email, sms, whatsapp, voice (voz) y direct_mail (correo postal).

3. **Guarda.** Pulsa "Guardar". Así tus envíos respetan lo que la persona aceptó.

Al terminar verás *"El Opt In se ha cambiado correctamente"*. La tarjeta **Opt in** del perfil muestra **Sí** si hay consentimiento en al menos un canal (al pasar el ratón ves cuáles), y la pestaña **Contacto** muestra **Opt In WhatsApp**, **Opt In Email** y **Opt In SMS**.

> **Importante:** mientras **Aceptación de terminos y Condiciones Universal** esté marcada, las demás opciones quedan bloqueadas. Para quitar un canal, primero desmárcala.

> **¿Se puede deshacer?** Sí. Vuelve a abrir "Editar Opt In" y cambia las casillas.

## Cómo eliminar una persona

**Una persona, desde su perfil:**

1. **Abre el perfil y pulsa "Borrar".**
2. **Confirma.** En la ventana *"Eliminar persona"* / *"¿Estás seguro que deseas eliminar esta persona?"*, confirma.

Verás *"La persona se ha eliminado correctamente"* y volverás a **Personas**. Si la persona tenía suscripciones con Débito Recurrente Bancario o Recurrent Payments, se cancelan de inmediato en esa pasarela.

**Varias personas, desde la lista:**

1. **Marca las filas.** Marca al menos una fila, o selecciona toda la base.
2. **Elige Eliminar.** Pulsa "Acciones" y elige "Eliminar". Confirma *"¿Estás seguro de que deseas eliminar a las personas seleccionadas?"*.
3. **Si elegiste toda la base, confirma por escrito.** Aparece *"[CUIDADO] Zona de peligro"* y debes escribir `borrar_toda_la_base` para confirmar.

Verás *"El proceso de borrado de leads ha comenzado, ten en cuenta que puede demorar unos minutos en completarse."*

> **¿Se puede deshacer?** No. *"Esta acción es irreversible. Eliminará permanentemente a la persona, junto con todas sus acciones, eventos, transacciones y suscripciones asociadas."* Si solo quieres dejar de comunicarte con ella, desactiva su opt-in en lugar de borrarla.

> **Importante:** evita eliminar personas que tengan o hayan tenido transacciones o suscripciones: al borrarlas también se eliminan todas sus transacciones y suscripciones, y se pierde su historial.

## Cómo ver las transacciones y suscripciones de una persona

1. **Abre el perfil.** En **Personas**, haz clic en el **ID** de la persona.

2. **Revisa el resumen.** En la pestaña **Contacto** verás las tarjetas **Total transacciones**, **Valor de transacciones**, **Valor Medio**, **Ingresos por suscripciones** y **Scoring**.

3. **Abre la pestaña Transacciones.** Verás cada pago con **ID**, **Fecha**, **Tipo de frecuencia**, **Estado**, **Valor**, **Pasarela de pago**, **Metodo de pago**, **Email**, **Widget**, **Campaña**, **URL**, **Campaign Code** y **UTM campaign**. En el menú de cada fila, **Detalles** abre la transacción en otra pestaña y **Reembolsar** aparece solo en transacciones exitosas de pasarelas que permiten reembolsos.
   ![Pestaña Transacciones del perfil con la lista de pagos de la persona](img/como-ver-las-transacciones-y-suscripciones-de-una-persona-03.webp)

4. **Abre la pestaña Subscripciones.** En la *"Lista de Subscripciones"* verás **ID de subscripción**, **Monto**, **Estado** y **Fecha de creación**.

## Para qué sirven y cómo se usan los recordatorios y las notas

**Recordatorios: para no olvidar un seguimiento.** Programas un aviso sobre la persona y, al llegar la fecha, AFRUS te envía un correo (a ti, el usuario que lo creó) con el nombre, el correo y el teléfono de la persona y tu mensaje.

1. **Crea el recordatorio.** En el perfil, pestaña **Recordatorios**, pulsa "Crear recordatorio".
2. **Complétalo.** Escribe **Nombre** y **Mensaje**, elige la fecha en **Seleccionar Fecha** y la hora, y guarda.

Verás *"El recordatorio se ha creado correctamente"*. La *"Lista de recordatorios"* muestra **ID**, **Nombre**, fecha de creación y **Estado**, con filtros por **Estado** (**Creado**, **Completado**, **Programado**, **Todos**) y por fechas. Cada fila se puede editar o eliminar. AFRUS revisa los recordatorios cada 10 minutos, así que el correo puede llegar hasta unos 10 minutos después de la hora elegida; una vez enviado, el estado pasa a **Completado**.

**Notas: para dejar constancia de lo que ya pasó.** Sirven para registrar una interacción que ya ocurrió con la persona, de modo que todo tu equipo tenga el contexto.

1. **Crea la nota.** En el perfil, pestaña **Notas**, pulsa "Crear nota".
2. **Complétala.** Elige la **Categoría** (**General**, **Correo**, **Teléfono** o **Reunión**) y la **Fecha**, y escribe la **Descripción** (hasta 500 caracteres).
3. **Guarda.** Pulsa "Crear nota".

Verás *"La nota se ha creado correctamente"*. La *"Lista de notas"* muestra **Responsable** (quien la creó), **Fecha**, **Categoría** y **Nota**; puedes filtrar por categoría, actualizar y eliminar notas.

## Qué datos ves en la pestaña Contacto

La pestaña **Contacto** reúne los datos de la persona. Además de los datos de siempre, verás:

- **En Información Básica:** **Tratamiento** (**Sr.**, **Sra.** o **Sres.**) y **Género** (**Masculino** o **Femenino**). Se eligen con "Editar".
- **En Más información:** **Empresa** y **Sitio web** (con "-" si están vacíos) y **Estado del lead**, que muestra el estado de la persona en color. Pasa el ratón por encima para ver qué significa (ver "Datos y estados").
- **Métodos de pago:** cada tarjeta guardada de la persona aparece como un panel con el logo y el nombre de la marca y los últimos 4 dígitos. Ábrelo para ver **Número de tarjeta**, **Fecha de vencimiento** y **Pasarela de pago**. Si la marca no se reconoce, verás **No especificado**. Solo aparecen las tarjetas que la pasarela tiene guardadas y que se pueden volver a usar; si no hay ninguna, verás *"No hay métodos de pago registrados"*.
<!-- captura pendiente: que-datos-ves-en-la-pestana-contacto-01 — pestaña Contacto con Información Básica (Tratamiento, Género) y Más información (Empresa, Sitio web, Estado del lead con su explicación al pasar el ratón) -->
<!-- captura pendiente: que-datos-ves-en-la-pestana-contacto-02 — tarjeta Métodos de pago con un panel abierto (Número de tarjeta, Fecha de vencimiento, Pasarela de pago) -->

Si tu organización tiene Compliance, verás la tarjeta **Compliance** en la cabecera del perfil y, en esta pestaña, la tarjeta **Verificación del donante** con el botón "Verificar donante" (ver [Cómo verificar a una persona desde su perfil](../follow-up/compliance-guide.md#cómo-verificar-a-una-persona-desde-su-perfil)).

Si al guardar los cambios de "Editar" ves *"Este correo ya está en uso por otro contacto"*, ese correo ya pertenece a otra persona de tu base: búscala en la lista antes de seguir.

## Dónde se ve la información de los campos personalizados

- **En el perfil:** pestaña **Contacto**, tarjeta **Más información**, sección **Información Personalizada**. Cada campo aparece con su valor, o con "-" si está vacío. La sección solo aparece si la persona tiene algún campo personalizado.
- **Al crear o editar:** se completan en la sección **Información Personalizada** de "Crear persona" o de "Editar" (en la pestaña **Contacto**).
- **En la exportación:** salen como columnas al descargar con **Base de datos en tiempo real**.
- **Dónde se definen:** en **Ajustes de Organización > Campos personalizados**.

## Cómo enviar links personalizados a una persona

**Antes de empezar:** tu organización necesita un Business profile con URL y un widget predeterminado de donación.

1. **Abre el recuadro de link de pago.** En el perfil de la persona, pestaña **Contacto**, busca el recuadro **Link de pago**. El nombre y el correo de la persona ya vienen puestos.
   ![Recuadro Link de pago en la pestaña Contacto del perfil](img/como-enviar-links-personalizados-01.webp)

2. **Elige la frecuencia.** En **Seleccionar la frecuencia**, elige **Único** o **Mensual**.

3. **Define el monto.** Escribe el **Monto** (mayor a 0) o activa **Valor abierto** para que la persona elija cuánto donar.

4. **Personaliza el mensaje.** Escribe el **Mensaje personalizado**. Un mensaje cercano aumenta las posibilidades de que done.

5. **Pon fecha de caducidad (opcional).** Marca **Caducar enalce** y elige fecha y hora.

6. **Envía.** Pulsa "Enviar" y confirma *"Desea enviar el link de pago?"*.

Al terminar verás *"¡Link de pago creado con éxito!"* y *"Link de pago enviado exitosamente al siguiente correo: …"*. El enlace lleva a la página de tu Business profile.

- Desde el perfil, el link se envía solo por correo electrónico, al correo de la persona.
- Enviar el link registra a la persona en el widget predeterminado.
- **Otra opción:** para enviar un correo libre a la persona, usa el botón "Mensaje por email" (ver "Cómo enviar un correo a la persona").

## Cómo crear una nueva transacción y una nueva suscripción desde el perfil de una persona

### Nueva transacción

1. **Abre la ventana.** En el perfil, pulsa "Nueva transacción".

2. **Elige el tipo y pulsa "Continuar".**
   - **Electrónica** (*"Pagos con tarjeta, Paypal u otros medios digitales"*): cobra con una tarjeta guardada de la persona o con otro medio configurado.
   - **Manual** (*"Pagos en efectivo, consignación, billetera o cheque"*): registra un pago que ya recibiste fuera de AFRUS.

3. **Completa los datos.**
   - En **Electrónica**: **Método de pago** (la tarjeta usada más recientemente aparece primero, marcada **Usado recientemente**), **Monto**, **Moneda**, **Campaña** y **Widget**. Las tarjetas guardadas en AvalPay o CardNet aparecen en **Métodos de pago** del perfil, pero no se ofrecen aquí para cobrar.
   - En **Manual**: **Método de pago** (**Efectivo**, **Cheque**, **Transferencia** o **Billetera digital**), **Monto**, **Moneda**, **Referencia (Opcional)**, **Fecha de transacción**, **Fecha de registro en afrus**, **Campaña** y **Widget**. Si el widget es de productos, eliges productos y cantidades y el monto se calcula solo.
   - El **Widget** se elige después de la **Campaña**.

4. **Crea la transacción.** Pulsa "Crear transacción".

Verás *"La transacción se ha creado correctamente"*.

> **Importante:** la opción **Electrónica** está disponible si la persona tiene una tarjeta guardada en una pasarela que permite cobros manuales, o si tu organización puede emitir Pix o boleto (solo en Brasil; ver "Cómo crear un Pix o un boleto puntual desde el perfil de una persona"). Si no hay ninguna de las dos, **Electrónica** queda desactivada con el aviso de que no hay pasarelas de pago configuradas; en ese caso puedes registrar un pago ya recibido con **Manual**.

### Nueva suscripción

1. **Abre la ventana.** En el perfil, pulsa "Nueva suscripción" (se abre la ventana *"Nueva subscripcion"*).

2. **Elige el método de pago y el monto.** En **Metodo de pago** elige una tarjeta guardada de la persona u otro medio configurado, y escribe el **Monto** (obligatorio, mayor a 0). Las tarjetas guardadas en AvalPay o CardNet no se ofrecen aquí.

3. **Elige el día de cobro, si aparece.** Si la tarjeta usa el motor de recurrencias de AFRUS, elige **Fecha automática (recomendada)**, **Fecha de creación de la suscripción** o **Fecha de cobro** (un día del 1 al 28).

4. **Asocia la campaña y el widget.** Elige **Campaña** y luego **Widget**, para que la suscripción cuente en sus resultados.

5. **Crea la suscripción.** Pulsa "Crear subscripcion".

Verás *"La subscripción se ha creado correctamente"* y la suscripción aparecerá en la pestaña **Subscripciones**.

> **Importante:** en esta ventana, las opciones **Modo enhanced** y **Modo de reintentos** no se guardan: la suscripción se crea sin ellas. Por ahora no hay una alternativa dentro de esta ventana.

## Cómo crear un Pix o un boleto puntual desde el perfil de una persona

> **Solo para organizaciones en Brasil:** Pix y boleto son medios de pago de Brasil, así que esta opción aplica solo a organizaciones que operan en ese país.

Úsalo cuando una persona quiere hacer una donación única con Pix o con boleto y te lo pide directamente, aunque no tenga una tarjeta guardada.

**Antes de empezar:**
- Para Pix, tu organización necesita una pasarela de Pix activa (Infopago o Pagar.me v5). Para boleto, Pagar.me v5 activa.
- Tu usuario necesita permiso para operar transacciones bancarias. Si no ves Pix ni boleto, pide acceso al administrador de tu organización.
- La persona necesita un CPF o CNPJ registrado en su perfil.

1. **Abre la ventana.** En el perfil de la persona, pulsa "Nueva transacción".
   ![Perfil de la persona con el botón Nueva transacción](img/como-crear-un-pix-o-boleto-puntual-01.webp)

2. **Elige "Electrónica" y pulsa "Continuar".** La tarjeta indica *"Pix o boleto disponibles, aunque no haya tarjeta guardada."*
   ![Ventana Nueva transacción con la opción Electrónica seleccionada y el botón Continuar](img/como-crear-un-pix-o-boleto-puntual-02.webp)

3. **Abre el método de pago.** En la ventana **Transacción electrónica**, abre **Método de pago**.
   ![Ventana Transacción electrónica con Método de pago, Monto, Moneda, Campaña y Widget](img/como-crear-un-pix-o-boleto-puntual-03.webp)

4. **Elige Pix o Boleto bancario.** Verás las tarjetas guardadas de la persona (si tiene), **Pix** y **Boleto Bancario**, cada una con el nombre de su pasarela.
   ![Lista Método de pago con una tarjeta guardada, Pix y Boleto Bancario](img/como-crear-un-pix-o-boleto-puntual-04.webp)

5. **Completa los datos.** **Monto**, **Campaña** y **Widget** son obligatorios; la moneda es BRL.
   - **Si elegiste Pix:** si tu organización tiene dos pasarelas de Pix, elige una en **Pasarela de Pix**; con una sola, se usa directamente. En **Expira en** puedes dejar **Predeterminado de la organización** o elegir **1 hora**, **6 horas**, **24 horas**, **3 días** o **7 días**; el vencimiento se muestra en hora de São Paulo. Pulsa "Generar Pix".
   ![Formulario de Pix con Pasarela de Pix, Expira en y el botón Generar Pix](img/como-crear-un-pix-o-boleto-puntual-05.webp)
   - **Si elegiste boleto:** revisa el **Vencimiento** (por defecto, hoy + 3 días) y pulsa "Generar boleto y enviar".
   ![Formulario de Boleto bancario con Vencimiento y el botón Generar boleto y enviar](img/como-crear-un-pix-o-boleto-puntual-06.webp)

Al terminar:
- **Pix:** verás la clave Pix copia y pega con su fecha de validez, y podrás copiarla con "Copiar clave" o enviarla con "Enviar al donante". Al enviarla eliges el **Canal**: **Email** (AFRUS redacta el correo en el idioma del donante y añade la clave) o **WhatsApp**, si tu organización tiene WhatsApp Business conectado y al menos una plantilla aprobada por Meta sin encabezado de imagen, video o documento. Con WhatsApp eliges la **Plantilla**, completas cada variable (el botón "Usar código Pix" pone la clave), revisas la **Vista previa** y envías. La donación aparece como un Pix pendiente en las **Transacciones** de la persona y se marca como pagada sola cuando la pasarela confirma el pago.
- **Boleto:** la persona recibe el boleto por correo con el autoresponder **Boleto: envío del boleto**. Verás la línea digitable, el PDF y la opción de reenviar el correo.

> **¿Se puede deshacer?** No desde AFRUS. Si no se paga, el Pix vence en su plazo y el boleto se cancela 3 días después del vencimiento.

> **Ten en cuenta:**
> - Se crea una donación única nueva. No lo uses para el mes atrasado de un donante mensual: para eso genera un boleto desde la suscripción (ver la guía de Suscripciones) o aplica la donación a la suscripción (ver "Cómo aplicar una donación única a una suscripción").
> - Si no se puede crear el cobro, el motivo aparece en rojo y no se crea nada. El más común: la persona no tiene CPF o CNPJ registrado. Regístralo en su perfil y vuelve a intentarlo.
> - Si la pasarela no responde, puedes volver a pulsar el botón: la misma ventana nunca crea un segundo cobro. Si la pasarela no confirma el boleto, no emitas otro: se revisa solo.

## Cómo enviar un correo a la persona

1. **Abre la ventana.** En el perfil de la persona, pulsa "Mensaje por email".
   ![Perfil de la persona con el botón Mensaje por email](img/como-enviar-un-correo-al-donante-01.webp)

2. **Escribe el asunto y el mensaje.** En la ventana **Enviar un mensaje al donante**, completa **Asunto del email** y **Mensaje**. El texto se envía tal cual, en texto plano; si pegas un enlace, se podrá hacer clic en él.
   ![Ventana Enviar un mensaje al donante con Asunto del email, Mensaje y el botón Enviar](img/como-enviar-un-correo-al-donante-02.webp)

3. **Envía.** Pulsa "Enviar". La ventana te indica si el correo quedó en cola, si no se envió (con el motivo) o si falló.

Al terminar, cada envío queda registrado en la pestaña **Eventos** de la persona.

> **Ten en cuenta:** desde el perfil, este mensaje se envía solo por correo electrónico. WhatsApp solo está disponible para enviar la clave de un Pix pendiente con "Enviar al donante", usando una plantilla aprobada por Meta (ver "Cómo crear un Pix o un boleto puntual desde el perfil de una persona" y, en la guía de Transacciones, "Cómo reenviar la clave Pix de una donación pendiente").

> **Ten en cuenta:** el mensaje solo se envía si la persona aceptó el canal y se le puede contactar. Motivos comunes para que no se envíe: no tiene correo, su correo rebotó o pidió no recibir correos. Si la ventana dice que el envío no se pudo confirmar, revisa **Eventos** antes de enviarlo de nuevo.

## Cómo aplicar una donación única a una suscripción

Úsalo cuando un donante mensual pagó el mes con una donación única aparte (por ejemplo, en Brasil, un Pix en tu página de donación). Así el mes queda pagado y la donación cuenta una sola vez.

**Antes de empezar:** solo sirve una donación única aprobada y no reembolsada, de la misma persona y en la misma moneda que la suscripción, y solo para el mes actual y los dos anteriores.

1. **Abre el menú de la donación.** En el perfil de la persona, pestaña **Transacciones**, haz clic en los tres puntos de la donación **Única** y elige **Aplicar a una suscripción**.
   ![Pestaña Transacciones con el menú de una donación única abierto y la opción Aplicar a una suscripción](img/como-aplicar-una-donacion-a-una-suscripcion-01.webp)

2. **Elige el cobro y confirma.** En la ventana **Aplicar donación a una suscripción**, elige el cobro de la suscripción que quieres saldar (solo aparecen cobros sin pagar del mismo mes que la donación), escribe un motivo y confirma.
   ![Ventana Aplicar donación a una suscripción](img/como-aplicar-una-donacion-a-una-suscripcion-02.webp)

Al terminar, la donación única pasa a ser el cobro de ese mes. El cobro con tarjeta pendiente de ese mes y sus reintentos se cancelan, y no se crea ninguna donación nueva. Si los montos son distintos, la donación conserva su propio monto.

> **Ten en cuenta:** si la persona no tiene cobros de suscripción sin pagar en el mes de esa donación, la ventana lo indica (*"Este donante no tiene cobros de suscripción impagos en el mes de esta donación"*) y no hay nada que aplicar.

---

## Datos y estados

| Dato | Valores |
|---|---|
| **Tipo** | **Lead**, **Activo**, **Recurrente** |
| **Estado del lead** | **Lead**, **Donante**, **Recurrente**, **Abandonado**, **Comprador**, **Inactivo**, **Permanente**, **Bloqueado**, **Anónimo**, **Fraude**, **Rechazado** |
| Estado del correo | **No verificado**, **Verificado**, **Soft Bounce**, **Hard Bounce**, **Opt Out**, **Deshabilitado** |
| Columnas de la lista | **ID**, **Nombre**, **Correo electrónico**, **Fecha**, **Tipo**, **Scoring**, **Total de transacciones ($)**, **Campaña**, **Widget de origen**, **UTM Campaign de origen**, **Tags** |

> **Qué significa cada tipo:** **Lead** es una persona que no tiene ninguna transacción; **Activo** es una persona que tiene al menos una transacción; y **Recurrente** es una persona que tiene una suscripción.

**Tipo** y **Estado del lead** son datos distintos: **Tipo** es la etiqueta del encabezado del perfil y el filtro de la lista; **Estado del lead** se ve en **Más información** de la pestaña **Contacto**. Al pasar el ratón por el estado, AFRUS explica qué significa:

| Estado del lead | Qué significa |
|---|---|
| **Lead** | Se registró pero aún no realizó ninguna donación |
| **Donante** | Realizó al menos una donación |
| **Recurrente** | Tiene una suscripción de donación recurrente activa |
| **Abandonado** | Inició una donación pero no la completó |
| **Comprador** | Completó una compra |
| **Inactivo** | Ya no está activo ni interactuando |
| **Permanente** | Donante de larga trayectoria con actividad sostenida |
| **Bloqueado** | La cuenta fue bloqueada |
| **Anónimo** | Donó de forma anónima sin datos identificatorios |
| **Fraude** | Marcado por actividad fraudulenta |
| **Rechazado** | El registro o la donación fue rechazada |

Si el correo rebotó, el perfil muestra *"Tiene Hard Bounce"* o *"Tiene Soft Bounce"*. Si la persona fue marcada como spam, el perfil muestra *"Esta persona fue marcada como spam y está oculta de listas, segmentos, exportaciones y envíos."* con el botón "No es spam".

## Frecuencias y tiempos

| Qué | Cuándo |
|---|---|
| Lista de Personas | Se actualiza al abrirla o cambiar un filtro; el rango inicial es el mes en curso |
| Descarga con **Datos analizados** | Cada 24 horas |
| Archivos en **Data > Descargas** | Disponibles 7 días |
| Exportación y borrado masivo | En segundo plano; puede tardar unos minutos |
| Recordatorios | AFRUS los revisa cada 10 minutos |

## Preguntas frecuentes

**¿Por qué la lista muestra menos personas de las que esperaba?**
Al abrirla, el rango de fechas es el mes en curso. Aplica cualquier filtro o búsqueda (el rango pasa a **ALL**) o ajusta la barra de fechas.

**¿Por qué no coinciden los totales con y sin "Solo contactables"?**
Porque ese filtro deja fuera los rebotes duros, las bajas y los correos deshabilitados.

**¿Puedo enviar el link de pago por WhatsApp desde el perfil?**
No. Desde el perfil, el link se envía solo por correo electrónico, al correo de la persona.

**¿Por qué no veo Pix ni boleto en "Nueva transacción"?**
Pix y boleto aplican solo a organizaciones en Brasil. Además, tu usuario necesita permiso para operar transacciones bancarias y tu organización, una pasarela de Pix o de boleto activa. Pide ayuda al administrador de tu organización.

**¿Dónde veo lo que se le envió a una persona?**
En la pestaña **Eventos** de su perfil.

**¿Puedo ver quién cambió el correo de una persona?**
Sí. En la pestaña **Historial** del perfil verás la fecha, quién hizo el cambio y el correo anterior y el nuevo.

**¿Puedo enviar un WhatsApp a una persona desde su perfil?**
Solo para enviarle la clave de un Pix pendiente, con "Enviar al donante" y una plantilla aprobada por Meta. "Mensaje por email" envía solo correos.

**¿Por qué no puedo crear ni editar personas?**
Si tu cuenta tiene el rol **Donación Segura**, en Personas solo puedes consultar y exportar. Si necesitas más, habla con tu CSM. Si no es tu caso, pide al administrador de tu organización que revise los permisos de tu usuario.

**¿Por qué no veo una tarjeta de la persona al cobrar desde "Nueva transacción"?**
Las tarjetas guardadas en AvalPay o CardNet se ven en **Métodos de pago**, pero no se pueden usar para cobrar desde el perfil.

**¿Puedo recuperar una persona que eliminé?**
No. Eliminar es permanente e incluye sus eventos, transacciones y suscripciones.

---

> **[Volver al índice de la sección](./README.md)** · **[Volver al índice general](../README.md)**

*Última actualización: 2026-12-21*
