# Guía de Correos de servicio

Con esta guía sabrás qué son los Correos de servicio, para qué sirven y cómo diseñar con tu marca los correos que reciben tus donantes cuando actualizan la tarjeta de su donación recurrente.

*Módulo: Configuración · Menú: **Configuración > Organización > Correos de servicio** · Audiencia: administradores de la organización y equipos de comunicaciones*

---

## Qué son los Correos de servicio

**Son los correos que AFRUS envía a tus donantes sobre su donación recurrente, y que puedes diseñar con la imagen de tu organización.** Mientras no diseñes uno, los donantes reciben el texto de AFRUS.

Hoy puedes diseñar dos correos:
- **Enlace para actualizar la tarjeta:** el que recibe el donante cuando le envías, desde su suscripción, el enlace para registrar una tarjeta nueva.
- **Confirmación de tarjeta actualizada:** el que recibe cuando termina de actualizar la tarjeta.

Cada correo se diseña por separado en cada idioma: **Portugués**, **Español** e **Inglés**.

## Para qué sirven

- **Mantener tu marca en todos los mensajes:** el donante reconoce a tu organización y confía en el enlace.
- **Escribir con tu tono:** adapta el asunto y el texto a la forma en que le hablas a tus donantes.
- **Atender a donantes en varios idiomas:** cada idioma tiene su propio diseño.
- **Volver al texto de AFRUS cuando quieras**, con un solo botón.

## Antes de empezar

- **Necesitas acceso a Configuración** de tu organización. Para abrirla, haz clic en el ícono de tu usuario (arriba a la derecha) y elige **Ajustes de organización**.
   ![Menú de usuario abierto con la opción Ajustes de organización](img/como-abrir-ajustes-de-organizacion-01.webp)
- **Tu rol debe poder cambiar estos correos.** Si al guardar ves *"Tu rol no puede cambiar estos correos. Pídeselo a un administrador de tu organización."*, pide a un administrador que lo haga.

---

# Paso a paso

## Cómo diseñar los correos de servicio

1. **Abre la pantalla.** Ve a **Configuración > Organización > Correos de servicio**. En el menú aparece con la descripción *"Diseña los correos que reciben los donantes sobre su donación recurrente"*.
   <!-- captura pendiente: como-disenar-los-correos-de-servicio-01 — pantalla Correos de servicio con los selectores Correo e Idioma, el estado del correo y el panel Variables -->

2. **Elige el correo y el idioma.** En **Correo**, elige **Enlace para actualizar la tarjeta** o **Confirmación de tarjeta actualizada**. En **Idioma**, elige el idioma que vas a diseñar. Debajo verás si los donantes reciben *"el texto de Afrus"* o *"tu diseño"* para ese correo.

3. **Escribe el asunto.** En **Asunto**, escribe el título que verá el donante en su bandeja (hasta 255 caracteres).

4. **Diseña el correo.** Pulsa "Diseñar correo" (o "Editar diseño" si ya tenías uno). Se abre el editor de correos, donde armas el mensaje con tu marca.
   - En el panel **Variables**, haz clic en una variable para copiarla y pégala en el texto. AFRUS la reemplaza por el dato real al enviar el correo:
     - `{{organization_name}}`: el nombre de tu organización.
     - `{{link}}`: el enlace seguro del donante para actualizar la tarjeta (solo en **Enlace para actualizar la tarjeta**).
     - `{{ttl_hours}}`: las horas que el enlace sigue vigente.
     - `{{next_charge_day}}`: el día del mes del próximo cobro (solo en **Confirmación de tarjeta actualizada**).
   - En el correo del enlace, pon `{{link}}` **una sola vez, como enlace de un botón o de un texto**. Es la única forma en que el donante llega a la página segura.

5. **Revisa y guarda.** Mira la **Vista previa** y pulsa "Guardar diseño". Verás *"Diseño guardado"* y el estado cambia a *"Los donantes reciben tu diseño para este correo."*
   <!-- captura pendiente: como-disenar-los-correos-de-servicio-02 — Vista previa de un correo diseñado con el botón Guardar diseño -->

6. **Repite por cada correo e idioma que uses.** Si tienes donantes en más de un idioma, diseña cada versión; los idiomas que no diseñes siguen con el texto de AFRUS.

> **Importante:** no incluyas el monto de la donación ni datos sensibles del donante o de su donación. Cualquiera con acceso al buzón del donante puede leer este correo.

> **Si AFRUS no deja guardar el diseño,** el mensaje te dice qué corregir:
> - el diseño usa una variable que ese correo no ofrece (usa solo las de la lista);
> - falta `{{link}}`, aparece más de una vez, está escrito como texto visible en lugar de ser la dirección de un botón o enlace, o está en el asunto.

## Cómo volver al texto de AFRUS

1. **Abre el correo.** En **Configuración > Organización > Correos de servicio**, elige el **Correo** y el **Idioma**.

2. **Pulsa "Usar el texto de Afrus".** Lee el aviso *"Se elimina tu diseño para este correo e idioma y los donantes vuelven a recibir el texto de Afrus."* y confirma con "Usar el texto de Afrus".

> **¿Se puede deshacer?** Tu diseño de ese correo e idioma se elimina. Si quieres recuperarlo, tendrás que diseñarlo de nuevo.

---

## Preguntas frecuentes

**¿Qué correo recibe el donante si no diseño uno?**
Recibe el texto de AFRUS. Solo cambia cuando guardas tu diseño para ese correo e idioma.

**¿Tengo que diseñar los dos correos?**
No. Puedes diseñar solo uno; el otro sigue con el texto de AFRUS.

**¿Dónde se envía el enlace para actualizar la tarjeta?**
Desde el detalle de la suscripción. Te lo explicamos en la [guía de Suscripciones](../suscripciones/suscripciones-guide.md).

**¿Puedo poner el monto de la donación en el correo?**
No es recomendable: cualquiera con acceso al buzón del donante puede leerlo. Por eso las variables no incluyen el monto.

---

> **[Volver al índice de la sección](./README.md)** · **[Volver al índice general](../README.md)**

*Última actualización: 2026-12-21*
