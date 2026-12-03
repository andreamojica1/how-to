# Guía de Servicio de recurrencia

Con esta guía sabrás qué es el Servicio de recurrencia, para qué sirve, cómo configurar cuándo se cobran tus donaciones recurrentes y qué pasa cuando un cobro falla, y cómo activar el modo manual.

*Módulo: Configuración · Menú: **Configuración > Pagos > Servicio de recurrencia** · Audiencia: administradores de la organización*

---

## Qué es el Servicio de recurrencia

**Es la pantalla donde configuras cómo AFRUS hace los cobros automáticos de tus donaciones mensuales y recurrentes.** En la pantalla aparece con el título **Configuración del Motor de Recurrencia**.

La pantalla tiene dos partes:
- **Cuándo se cobra:** en qué días del mes se hacen los cobros.
- **Qué pasa si un cobro falla:** cuántas veces y en qué días se vuelve a intentar.

Si cambiaste algo respecto a la configuración original, arriba a la derecha verás la etiqueta **Personalizada**.

> **Importante:** esta configuración aplica a las donaciones recurrentes que cobra AFRUS. Si tu pasarela cobra las suscripciones por su cuenta (por ejemplo Stripe, PayU o Pagar.me), es la pasarela la que decide cuándo se cobra.

**Frecuencias:** la periodicidad ya no se configura aquí. Cada suscripción se cobra con la frecuencia que el donante eligió en el formulario (mensual, trimestral, semestral o anual). Las frecuencias que ofreces se eligen en cada widget.

## Para qué sirve

- **Elegir cuándo se cobra:** con el modo **Standard**, en los días de cobro de tu organización (**Charities**) o solo cuando tu organización crea el cobro (**Manual**).
- **Decidir qué pasa si un cobro falla:** cuántas veces se vuelve a intentar dentro del mes y en qué días.
- **Volver a la configuración original** con un solo botón si algo no te convence.

## Antes de empezar

- **Necesitas acceso a Configuración** de tu organización. Para abrirla, haz clic en el ícono de tu usuario (arriba a la derecha) y elige **Ajustes de organización**.
   ![Menú de usuario abierto con la opción Ajustes de organización](img/como-abrir-ajustes-de-organizacion-01.webp)
- **Los cambios no son inmediatos:** la pantalla avisa *"Los cambios se aplicarán a los próximos ciclos de cobro."*

---

# Paso a paso

## Cómo configurar el Servicio de recurrencia

1. **Abre la pantalla.** Ve a **Configuración > Pagos > Servicio de recurrencia**. Verás el título **Configuración del Motor de Recurrencia** con las secciones **Cuándo se cobra** y **Qué pasa si un cobro falla**.
   ![Pantalla Configuración del Motor de Recurrencia con Modo mejorado, Días de cobro (Charities) y Modo de reintento](img/como-configurar-el-servicio-de-recurrencia-01.webp)

2. **Elige cuándo se cobra.** En **Modo mejorado**, elige **Standard**, **Charities** o **Manual**. Al lado verás una explicación de cada opción.
   - **Charities** (recomendado): los cobros se mueven a los días de cobro de tu organización.
   - **Manual:** AFRUS no crea ni reintenta cobros (ver "Cómo activar el modo manual").
   ![Lista Modo mejorado abierta con Standard, Charities y Manual](img/como-configurar-el-servicio-de-recurrencia-02.webp)

3. **Si elegiste Charities, marca los días de cobro.** En **Días de cobro (Charities)**, selecciona los días del mes en que se harán los cobros (entre 1 y 28). Cada mes, el cobro pasa al día de cobro más cercano anterior al día del cobro previo, hasta llegar al más temprano, donde se queda. Por ejemplo, con los días 1, 10 y 15, un donante que se sumó el día 20 se cobra el 15, luego el 10 y luego el 1 de cada mes.

4. **Decide qué pasa si un cobro falla.** En **Modo de reintento**, elige **Charities retries** (recomendado) o **Standard retries**. Con **Charities retries**, un cobro fallido se reintenta solo dentro del mismo mes; si el mes termina sin un cobro exitoso, ese mes no se cobra después.
   ![Lista Modo de reintento abierta con Charities retries y Standard retries](img/como-configurar-el-servicio-de-recurrencia-03.webp)

5. **Define los reintentos.**
   - **Días de reintento:** elige **Días consecutivos** (se reintenta en los días siguientes al cobro fallido, uno por día) o **Fechas específicas**.
   - **Reintentos por ciclo:** cuántas veces se reintenta, sin contar el cobro original. Por ejemplo, 4 reintentos son hasta 5 intentos en el ciclo.
   - **Reintentos entre días de cobro** (solo Charities): cuántos reintentos seguidos se hacen después de cada día de cobro antes de que el siguiente reintento pase al próximo día de cobro.
   ![Lista Días de reintento abierta con Días consecutivos y Fechas específicas](img/como-configurar-el-servicio-de-recurrencia-04.webp)

6. **Guarda los cambios.** Pulsa "Guardar". Se aplicarán a los próximos ciclos de cobro.

> **¿Se puede deshacer?** Sí. Puedes cambiar las opciones cuando quieras, o pulsar "Restaurar valores por defecto" para volver a la configuración original.

> **Ten en cuenta:** con **Charities retries**, tras 12 meses consecutivos sin un cobro exitoso, la suscripción se cancela automáticamente.

## Cómo activar el modo manual

Úsalo si tu organización quiere decidir ella misma cuándo se cobra cada mes, en lugar de que AFRUS cobre según el calendario.

1. **Abre la pantalla.** Ve a **Configuración > Pagos > Servicio de recurrencia**.
   ![Lista Modo mejorado abierta con Standard, Charities y Manual](img/como-activar-el-modo-manual-01.webp)

2. **Elige Manual.** En **Modo mejorado**, elige **Manual**. La pantalla explica: *"El motor no crea ni reintenta cobros. Alguien de tu organización crea el cobro de cada mes. Si nadie lo hace, el mes no se cobra."* La sección de reintentos indica que no aplica en este modo.
   ![Modo mejorado en Manual con su explicación y los botones Guardar y Restaurar valores por defecto](img/como-activar-el-modo-manual-02.webp)

3. **Guarda.** Pulsa "Guardar". Un mensaje te avisa que el nuevo modo se está aplicando a las suscripciones en segundo plano.

> **¿Se puede deshacer?** Sí, puedes volver a **Standard** o **Charities** cuando quieras. El siguiente cobro será en el próximo día de cobro, y **los meses que se saltaron en modo manual nunca se cobran después**.

> **Ten en cuenta:**
> - Al pasar a manual, se cancelan los cobros futuros ya programados de las suscripciones. Los cobros con fecha de hoy o anterior y los boletos quedan como están.
> - En modo manual, un cobro rechazado solo falla ese cobro: no se reintenta y no pausa ni cancela la suscripción.
> - Las suscripciones con **Pix Automático** (solo en Brasil) las cobra su pasarela en una fecha fija y no pueden estar en modo manual.
> - Activa este modo solo si tu organización ya tiene definido cómo creará el cobro de cada mes. Si tienes dudas, consulta con el equipo de AFRUS antes de cambiarlo.

---

## Preguntas frecuentes

**¿A qué hora se hacen los cobros?**
Inician a las 5 a. m., pero se procesan en colas y la hora puede variar un poco.

**¿Dónde elijo si una donación es mensual, trimestral, semestral o anual?**
Ya no en esta pantalla. Cada suscripción se cobra con la frecuencia elegida en su formulario. Las frecuencias que ofreces se configuran en cada widget.

**¿Cuántas veces se reintenta un cobro fallido?**
Depende de **Reintentos por ciclo**. El número no cuenta el cobro original: 4 reintentos son hasta 5 intentos en el ciclo.

**¿Los cambios afectan a las suscripciones que ya existen?**
Sí, a partir de los próximos ciclos de cobro.

**¿Qué pasa con los meses que no se cobraron en modo manual?**
No se cobran después, ni siquiera si vuelves a Standard o Charities.

---

> **[Volver al índice de la sección](./README.md)** · **[Volver al índice general](../README.md)**

*Última actualización: 2026-12-02*
