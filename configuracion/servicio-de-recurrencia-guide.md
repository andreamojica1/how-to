# Guía de Servicio de recurrencia

Con esta guía sabrás qué es el Servicio de recurrencia, para qué sirve, cómo configurar cuándo se cobran tus donaciones recurrentes, qué pasa cuando un cobro falla y cuándo una suscripción pasa a Churn, cómo leer el ejemplo de la pantalla, cómo restaurar los valores por defecto y cómo activar el modo manual.

*Módulo: Configuración · Menú: **Configuración > Pagos > Servicio de recurrencia** · Audiencia: administradores de la organización*

---

## Qué es el Servicio de recurrencia

**Es la pantalla donde configuras cómo AFRUS hace los cobros automáticos de tus donaciones mensuales y recurrentes.** En la pantalla aparece con el título **Configuración del Motor de Recurrencia** y el texto *"Configura el comportamiento del cobro automático para tu organización."*

La pantalla tiene tres bloques:
- **Cuándo se cobra:** en qué días del mes se hacen los cobros.
- **Qué pasa si un cobro falla:** cuántas veces y en qué días se vuelve a intentar, y cuántos ciclos seguidos pueden fallar antes de que la suscripción pase a **Churn**.
- **Ejemplo con esta configuración:** una tabla que muestra cómo quedarían los cobros y reintentos de un donante con las opciones que elegiste, antes de guardar.

Arriba a la derecha verás una etiqueta: **Por defecto** si usas la configuración original de AFRUS, o **Personalizada** si cambiaste algo.

**Valores por defecto.** Si nunca cambiaste la configuración, la pantalla muestra:
- **Modo mejorado:** **Charities**, con los días de cobro **1, 7, 15 y 21**.
- **Modo de reintento:** **Charities retries**, con **Días consecutivos**.
- **Reintentos por ciclo:** 4.
- **Reintentos entre días de cobro:** 2.
- **Ciclos fallidos antes de churn:** 12.

> **Importante:** esta configuración aplica a las donaciones recurrentes que cobra AFRUS. Si tu pasarela cobra las suscripciones por su cuenta (por ejemplo Stripe, PayU o Pagar.me), es la pasarela la que decide cuándo se cobra.

**Frecuencias:** la periodicidad ya no se configura aquí. Cada suscripción se cobra con la frecuencia que el donante eligió en el formulario (mensual, trimestral, semestral o anual). Las frecuencias que ofreces se eligen en cada widget.

## Para qué sirve

- **Elegir cuándo se cobra:** con el modo **Standard**, en los días de cobro de tu organización (**Charities**) o solo cuando tu organización crea el cobro (**Manual**).
- **Decidir qué pasa si un cobro falla:** cuántas veces se vuelve a intentar dentro del mes y en qué días.
- **Decidir cuántos ciclos seguidos sin cobro aceptas** antes de que una suscripción pase a **Churn**.
- **Ver un ejemplo de cómo quedarían los cobros** antes de guardar, para evitar sorpresas.
- **Volver a la configuración original** con un solo botón si algo no te convence.

## Antes de empezar

- **Necesitas acceso a Configuración** de tu organización. Para abrirla, haz clic en el ícono de tu usuario (arriba a la derecha) y elige **Ajustes de organización**.
   ![Menú de usuario abierto con la opción Ajustes de organización](img/como-abrir-ajustes-de-organizacion-01.webp)
- **Los cambios no son inmediatos:** la pantalla avisa *"Los cambios se aplicarán a los próximos ciclos de cobro."*

---

# Paso a paso

## Cómo configurar el Servicio de recurrencia

1. **Abre la pantalla.** Ve a **Configuración > Pagos > Servicio de recurrencia**. Verás el título **Configuración del Motor de Recurrencia**, la etiqueta **Por defecto** o **Personalizada** y los bloques **Cuándo se cobra**, **Qué pasa si un cobro falla** y **Ejemplo con esta configuración**.
   ![Pantalla Configuración del Motor de Recurrencia con Modo mejorado, Días de cobro (Charities) y Modo de reintento](img/como-configurar-el-servicio-de-recurrencia-01.webp)
   <!-- captura desactualizada: la pantalla ahora tiene tres bloques (incluye Ejemplo con esta configuración) y la etiqueta Por defecto / Personalizada -->

2. **Elige cuándo se cobra.** En **Modo mejorado**, elige **Standard**, **Charities** o **Manual**. Debajo verás una explicación de la opción elegida.
   - **Standard:** cada cobro se mantiene en el mismo día del mes que el anterior (o en el día de cobro fijo de la suscripción, si lo tiene). No usa los días de cobro de tu organización.
   - **Charities** (recomendado): los cobros se mueven a los días de cobro de tu organización.
   - **Manual:** AFRUS no crea ni reintenta cobros (ver "Cómo activar el modo manual").
   - En **Standard** y **Charities**, si un día no existe en el mes (por ejemplo el 31), el cobro se hace el último día del mes.
   ![Lista Modo mejorado abierta con Standard, Charities y Manual](img/como-configurar-el-servicio-de-recurrencia-02.webp)

3. **Si elegiste Charities, marca los días de cobro.** En **Días de cobro (Charities)**, selecciona los días del mes en que se harán los cobros (entre 1 y 28). Cada mes, el cobro pasa al día de cobro más cercano anterior al día del cobro previo, hasta llegar al más temprano, donde se queda. Por ejemplo, con los días 1, 10 y 15, un donante que se sumó el día 20 se cobra el 15, luego el 10 y luego el 1 de cada mes.
   - Si tenías guardado un día 29, 30 o 31, aparece en rojo con el aviso *"Los días de cobro deben estar entre 1 y 28."* Quítalo y elige otro día.
   - Debes dejar al menos un día marcado.

4. **Decide qué pasa si un cobro falla.** En **Modo de reintento**, elige **Charities retries** (recomendado) o **Standard retries**. En los dos casos, un cobro fallido se reintenta solo dentro del mismo mes; si el mes termina sin un cobro exitoso, ese mes no se cobra después.
   - **Charities retries:** con días consecutivos, después de los reintentos entre días de cobro, el siguiente reintento espera al próximo día de cobro.
   - **Standard retries:** reintenta en los días siguientes o en las fechas que elijas, sin esperar a los días de cobro.
   - **Si elegiste Standard en el paso 2,** el **Modo de reintento** queda fijo en **Standard retries** y en gris, con el aviso *"En modo Standard solo se puede usar Standard retries. Para elegir otro modo de reintento, cambia el modo mejorado a Charities."*
   ![Lista Modo de reintento abierta con Charities retries y Standard retries](img/como-configurar-el-servicio-de-recurrencia-03.webp)
   <!-- captura pendiente: como-configurar-el-servicio-de-recurrencia-05 — Modo mejorado en Standard con Modo de reintento fijo en Standard retries (gris) y su aviso -->

5. **Define los reintentos.** En **Días de reintento**, elige cómo se reparten:
   - **Días consecutivos:** se reintenta en los días siguientes al cobro fallido, uno por día. Indica también **Reintentos por ciclo**: cuántas veces se reintenta, sin contar el cobro original (por ejemplo, 4 reintentos son hasta 5 intentos en el ciclo).
   - **Fechas específicas:** marca en **Fechas específicas de reintento** los días del mes en que se hará un reintento (debes elegir al menos uno). Con esta opción, los reintentos por ciclo no se aplican.
   - **Reintentos entre días de cobro** aparece solo con **Charities**, **Charities retries** y **Días consecutivos**: cuántos reintentos seguidos se hacen después de cada día de cobro antes de que el siguiente reintento pase al próximo día de cobro. Los reintentos por ciclo siguen limitando el ciclo completo.
   ![Lista Días de reintento abierta con Días consecutivos y Fechas específicas](img/como-configurar-el-servicio-de-recurrencia-04.webp)

6. **Indica los ciclos fallidos antes de churn.** En **Ciclos fallidos antes de churn**, escribe cuántos ciclos de cobro seguidos pueden fallar antes de que la suscripción pase a **Churn** (un número entero entre 1 y 36; por defecto, 12). Un cobro exitoso reinicia la cuenta. Así decides cuánto tiempo sigue AFRUS intentando cobrar a un donante cuya tarjeta no funciona.
   <!-- captura pendiente: como-configurar-el-servicio-de-recurrencia-06 — bloque Qué pasa si un cobro falla con el campo Ciclos fallidos antes de churn y su texto de ayuda -->

7. **Revisa el ejemplo.** En **Ejemplo con esta configuración** verás una tabla con un donante cuya tarjeta se rechaza en todos los intentos del mes: cada fila indica el **Día**, el **Intento** (**Cobro mensual**, **Reintento 1**, **Reintento 2**…) y el **Motivo** (por ejemplo *"Día de cobro"* o *"Día siguiente al intento anterior"*). La última fila muestra el **Siguiente cobro mensual** y por qué terminan los reintentos de ese mes. La tabla cambia en cuanto modificas una opción, así compruebas el resultado antes de guardar.
   <!-- captura pendiente: como-configurar-el-servicio-de-recurrencia-07 — tarjeta Ejemplo con esta configuración con las columnas Día, Intento y Motivo -->

8. **Guarda los cambios.** Pulsa "Guardar". Se aplicarán a los próximos ciclos de cobro. Si algún campo está en rojo (por ejemplo un número fuera de rango, con el aviso *"Ingresa un número entero entre…"*), el botón "Guardar" queda gris hasta que lo corrijas.

> **¿Se puede deshacer?** Sí. Puedes cambiar las opciones cuando quieras, o volver a la configuración original (ver "Cómo restaurar los valores por defecto").

> **Ten en cuenta:**
> - Cuando una suscripción llega a los **Ciclos fallidos antes de churn**, pasa al estado **Churn**: ya no se puede cobrar y solo vuelve si el donante cambia su medio de pago. Desde la suscripción puedes enviarle un enlace para registrar una tarjeta nueva (ver la [guía de Suscripciones](../suscripciones/suscripciones-guide.md)).
> - La explicación de **Charities retries** en la pantalla todavía dice que la suscripción se cancela tras 12 meses sin cobro. Lo que manda es el número que pongas en **Ciclos fallidos antes de churn**, y la suscripción pasa a **Churn**.
> - Si AFRUS no puede guardar la configuración (por ejemplo, porque una de tus pasarelas no admite el modo elegido), verás un mensaje con el motivo y la configuración anterior se mantiene.
> - Puedes poner una sola suscripción en un modo distinto al de tu organización desde su detalle, en la sección **Modo de recurrencia**. Te lo explicamos en la [guía de Suscripciones](../suscripciones/suscripciones-guide.md).

## Cómo restaurar los valores por defecto

Úsalo si cambiaste la configuración y quieres volver a la original de AFRUS.

1. **Abre la pantalla.** Ve a **Configuración > Pagos > Servicio de recurrencia**.

2. **Pulsa "Restaurar valores por defecto".** Está abajo a la izquierda, en rojo.

3. **Confirma.** Lee el aviso *"¿Estás seguro de que deseas restaurar la configuración por defecto? Se eliminará tu configuración personalizada."* y pulsa "Confirmar". Si te arrepientes, pulsa "Cancelar".
   <!-- captura pendiente: como-restaurar-los-valores-por-defecto-01 — diálogo de confirmación de Restaurar valores por defecto con los botones Cancelar y Confirmar -->

Al terminar, la etiqueta de arriba pasa a **Por defecto** y la pantalla muestra los valores por defecto.

> **¿Se puede deshacer?** Tu configuración personalizada se elimina. Si quieres recuperarla, tendrás que volver a elegir las opciones y guardar.

## Cómo activar el modo manual

Úsalo si tu organización quiere decidir ella misma cuándo se cobra cada mes, en lugar de que AFRUS cobre según el calendario.

1. **Abre la pantalla.** Ve a **Configuración > Pagos > Servicio de recurrencia**.
   ![Lista Modo mejorado abierta con Standard, Charities y Manual](img/como-activar-el-modo-manual-01.webp)

2. **Elige Manual.** En **Modo mejorado**, elige **Manual**. La pantalla explica: *"El motor no crea ni reintenta cobros. Alguien de tu organización crea el cobro de cada mes. Si nadie lo hace, el mes no se cobra."* En lugar de los reintentos verás que esa configuración no aplica en el modo manual, y desaparecen **Ciclos fallidos antes de churn** y el ejemplo (en modo manual una suscripción no pasa a Churn por falta de cobro). El valor que tenías guardado se conserva para cuando vuelvas a otro modo.
   ![Modo mejorado en Manual con su explicación y los botones Guardar y Restaurar valores por defecto](img/como-activar-el-modo-manual-02.webp)

3. **Guarda.** Pulsa "Guardar". Un mensaje te avisa que el nuevo modo se está aplicando a tus suscripciones en segundo plano (a veces indica cuántas).

> **¿Se puede deshacer?** Sí, puedes volver a **Standard** o **Charities** cuando quieras. El siguiente cobro será en el próximo día de cobro, y **los meses que se saltaron en modo manual nunca se cobran después**.

> **Ten en cuenta:**
> - Al pasar a manual, se cancelan los cobros futuros ya programados de las suscripciones. Los cobros con fecha de hoy o anterior y los boletos quedan como están.
> - En modo manual, un cobro rechazado solo falla ese cobro: no se reintenta y no pausa ni cancela la suscripción.
> - Las suscripciones con **Pix Automático** (solo en Brasil) las cobra su pasarela en una fecha fija y no pueden estar en modo manual. Algunas pasarelas con fecha de cobro fija tampoco lo admiten: si es tu caso, la pantalla te lo indica al guardar.
> - Activa este modo solo si tu organización ya tiene definido cómo creará el cobro de cada mes. Si tienes dudas, consulta con el equipo de AFRUS antes de cambiarlo.

---

## Correos que reciben tus donantes

Cuando envías a un donante el enlace para actualizar su tarjeta, AFRUS le manda un correo, y otro de confirmación cuando la actualiza. Puedes diseñar esos correos con tu marca en **Correos de servicio**. Te lo explicamos en la [guía de Correos de servicio](./correos-de-servicio-guide.md).

---

## Preguntas frecuentes

**¿A qué hora se hacen los cobros?**
Inician a las 5 a. m., pero se procesan en colas y la hora puede variar un poco.

**¿Dónde elijo si una donación es mensual, trimestral, semestral o anual?**
Ya no en esta pantalla. Cada suscripción se cobra con la frecuencia elegida en su formulario. Las frecuencias que ofreces se configuran en cada widget.

**¿Cuántas veces se reintenta un cobro fallido?**
Con **Días consecutivos**, depende de **Reintentos por ciclo**: el número no cuenta el cobro original, así que 4 reintentos son hasta 5 intentos en el ciclo. Con **Fechas específicas**, se hace un reintento en cada fecha que marcaste.

**¿Qué pasa cuando una suscripción llega a los ciclos fallidos antes de churn?**
Pasa al estado **Churn**: ya no se puede cobrar y solo vuelve si el donante cambia su medio de pago. Un cobro exitoso antes de llegar a ese número reinicia la cuenta.

**¿Por qué no puedo cambiar el modo de reintento?**
Porque elegiste **Standard** en **Modo mejorado**. En ese modo solo se puede usar **Standard retries**. Para elegir otro, cambia el modo mejorado a **Charities**.

**¿Por qué un día de cobro aparece en rojo?**
Los días de cobro deben estar entre el 1 y el 28. Si tenías guardado un 29, 30 o 31, quítalo y elige otro día; mientras tanto, no podrás guardar.

**¿Por qué el ejemplo no coincide con un donante concreto?**
El ejemplo usa un donante imaginario en un mes de 31 días. Sirve para ver la lógica de tu configuración; las fechas reales de cada donante dependen de su día de cobro y del mes.

**¿Los cambios afectan a las suscripciones que ya existen?**
Sí, a partir de los próximos ciclos de cobro.

**¿Qué pasa con los meses que no se cobraron en modo manual?**
No se cobran después, ni siquiera si vuelves a Standard o Charities.

**¿Qué correo recibe el donante si no diseño uno?**
Recibe el texto de AFRUS. Puedes diseñar el tuyo en **Correos de servicio** (ver la [guía de Correos de servicio](./correos-de-servicio-guide.md)).

---

> **[Volver al índice de la sección](./README.md)** · **[Volver al índice general](../README.md)**

*Última actualización: 2026-12-21*
