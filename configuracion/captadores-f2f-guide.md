# Guía de Captadores (F2F)

Con esta guía sabrás qué son los captadores, cómo registrarlos, cómo obtener el enlace y el QR de cada uno, cómo funciona el captador en el formulario, cómo ver qué captador hizo cada donación y cómo ver el reporte de resultados por captador.

*Módulo: Configuración · Menú: en **Configuración**, **Captadores (F2F)** · Audiencia: equipos de recaudación cara a cara (F2F) y administradores*

---

## Qué son los captadores

**Los captadores son las personas de tu equipo que captan donaciones en persona (cara a cara o F2F)** con un widget **Face to Face**, por ejemplo con una tableta en la calle o en un evento.

Cada captador tiene un **enlace personal para cada widget Face to Face** de tu organización. Así, cada donación queda asignada a quien la captó, aunque varios captadores usen la misma tableta.

## Para qué sirve

- **Saber qué captador hizo cada donación**, aunque varios usen el mismo dispositivo.
- **Compartir varios captadores en un mismo dispositivo**, sin crear un formulario por persona.
- **Abrir el formulario listo para el turno**, con el captador ya elegido, con su enlace o su QR.
- **Medir los resultados de cada captador** en un período: donaciones, aprobadas, monto y nuevas recurrentes.

## Antes de empezar

- **Necesitas acceso a Configuración** de tu organización. Para abrirla, haz clic en el ícono de tu usuario (arriba a la derecha) y elige **Ajustes de organización**.
   ![Menú de usuario abierto con la opción Ajustes de organización](img/como-abrir-ajustes-de-organizacion-01.webp)
- **Necesitas al menos un widget Face to Face** para que cada captador tenga su enlace.

---

# Paso a paso

## Cómo registrar un captador

1. **Abre la lista de captadores.** En **Configuración**, en el menú lateral, haz clic en **Captadores (F2F)**. Verás la lista con el nombre, el código, el correo, el estado y las donaciones del mes de cada captador. Puedes buscar por nombre o código y filtrar por **Estado**.
   ![Lista Captadores (F2F) con el buscador, el filtro Estado y el botón Nuevo captador](img/como-registrar-un-captador-01.webp)

2. **Crea el captador.** Haz clic en "Nuevo captador" y completa:
   - **Nombre completo** (obligatorio).
   - **Código** (obligatorio): se sugiere a partir del nombre y puedes cambiarlo. Debe ser único en tu organización, porque es lo que aparece en el enlace del captador.
   - **Correo** (opcional).
   ![Ventana Nuevo captador con Nombre completo, Código, Correo (opcional) y los botones Cancelar y Guardar](img/como-registrar-un-captador-02.webp)

3. **Guarda.** Haz clic en "Guardar". El captador aparece en la lista como **Activo**.

## Cómo obtener el enlace y el QR de un captador

1. **Abre los enlaces del captador.** En **Captadores (F2F)**, en la fila del captador, haz clic en **Enlaces**.
   ![Lista Captadores (F2F) con el enlace Enlaces de un captador resaltado](img/como-obtener-los-enlaces-de-un-captador-01.webp)

2. **Copia el enlace o descarga el QR.** La ventana **Enlaces de** *nombre del captador* muestra un enlace y un QR por cada widget Face to Face de tu organización. Haz clic en "Copiar enlace" o en "Descargar QR".
   ![Ventana Enlaces de un captador con el QR del widget y los botones Copiar enlace y Descargar QR](img/como-obtener-los-enlaces-de-un-captador-02.webp)

3. **Ábrelo en la tableta al inicio del turno.** El formulario se abre con ese captador ya elegido.

## Cómo funciona el captador en el formulario

En el formulario Face to Face, **elegir un captador es opcional**: una donación siempre se puede hacer sin captador.

- **Sin captador:** el formulario se abre listo para donar. Las donaciones sin captador se guardan normalmente.
- **Elegir un captador:** desde el formulario se abre la lista de captadores activos, con buscador por nombre o código. Se toca un nombre y se confirma. También se puede continuar sin captador.
- **Con un captador elegido:** arriba del formulario se ve el nombre del captador. Todas las donaciones hechas en ese dispositivo se asignan a ese captador hasta que se cambie. Desde ahí mismo se puede cambiar de captador o seguir sin uno.
- **Con el enlace del captador:** el formulario se abre con su nombre ya elegido.

## Cómo ver qué captador hizo cada donación

1. **Abre Transacciones.** En el menú, haz clic en **Transacciones**.

2. **Busca la columna Captador.** Desplaza la tabla hacia la derecha hasta la columna **Captador**, junto a **Widget** y **Campaña**. Las donaciones sin captador muestran un guion (-).
   ![Tabla de Transacciones con la columna Captador junto a Widget y Campaña](img/como-ver-el-captador-de-cada-donacion-01.webp)

## Cómo ver y exportar el reporte por captador

Úsalo para saber cuántas donaciones consiguió cada captador en un período, cuántas se aprobaron y cuánto recaudó.

1. **Abre el reporte.** En el menú, ve a **Data > F2F por captador**. Verás el título **Reportes › F2F por captador** y el texto *"Donaciones captadas en persona, por captador, en el período."*
   <!-- captura pendiente: como-ver-el-reporte-por-captador-01 — reporte F2F por captador con los filtros Desde, Hasta y Widget y la tabla por captador -->

2. **Elige el período y el widget.** En **Desde** y **Hasta**, elige las fechas (al abrir, el reporte muestra desde el día 1 del mes en curso hasta hoy). En **Widget**, deja **Todos los widgets F2F** o elige uno.

3. **Lee la tabla.** Cada fila es un captador, con estas columnas:
   - **Donaciones:** todas las donaciones hechas con el enlace del captador.
   - **Aprobadas**, **Rechazadas** (incluye pagos fallidos y rechazados) y **Pendientes / otros** (pendientes, reembolsadas y otros estados; pasa el cursor sobre el número para ver el detalle). **Donaciones** es la suma de las tres.
   - **Valor aprobado:** el monto de las donaciones aprobadas.
   - **Nuevas recurrentes:** solo los primeros cobros aprobados de donaciones recurrentes.
   - **Tasa de aprobación:** Aprobadas / (Aprobadas + Rechazadas).
   Al final verás la fila **Total** y la fila **Sin captador**, con las donaciones hechas sin elegir captador.

4. **Exporta si lo necesitas.** Pulsa "Exportar" y elige CSV o Excel (XLSX). Si ves *"No se pudo exportar el reporte. Inténtalo de nuevo."*, vuelve a intentarlo.
   <!-- captura pendiente: como-ver-el-reporte-por-captador-02 — menú del botón Exportar con las opciones CSV y Excel (XLSX) -->

> **Ten en cuenta:** el reporte cuenta las donaciones únicas y el primer cobro de las recurrentes. Los cobros recurrentes de los meses siguientes no se incluyen. Si la fecha inicial es posterior a la final, la pantalla te pide corregirla.

---

## Preguntas frecuentes

**¿Un donante puede donar si nadie eligió un captador?**
Sí. El captador es opcional y la donación se guarda normalmente, sin captador.

**¿Puedo cambiar el código de un captador?**
Al crearlo, el código se sugiere a partir del nombre y puedes cambiarlo. Recuerda que debe ser único en tu organización y que es lo que aparece en su enlace.

**¿Dónde veo qué captador hizo una donación?**
En **Transacciones**, en la columna **Captador** (ver "Cómo ver qué captador hizo cada donación").

**¿Cada widget Face to Face tiene un enlace distinto?**
Sí. Cada captador tiene un enlace y un QR por cada widget Face to Face de tu organización.

**¿El reporte por captador incluye los cobros mensuales de las donaciones recurrentes?**
No. Cuenta las donaciones únicas y solo el primer cobro de las recurrentes, que es lo que consiguió el captador en persona.

---

> **[Volver al índice de la sección](./README.md)** · **[Volver al índice general](../README.md)**

*Última actualización: 2026-12-21*
