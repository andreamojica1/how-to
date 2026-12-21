# Guía de Reporte general

Con esta guía vas a poder ver en una sola pantalla cómo le va a tu organización: cuánto recaudaste, cuántas personas nuevas llegaron, cómo van tus donaciones mensuales y de dónde vienen tus donantes.

*Módulo: Data · Menú: **Data > Reporte general** · Audiencia: dirección, equipos de recaudación y comunicaciones*

---

## Qué es el Reporte general

**El Reporte general es un tablero con los números más importantes de tu organización para el período que elijas.** Reúne en un solo lugar tus personas, tus suscripciones (donaciones mensuales), tus transacciones y tus comunicaciones.

En la pantalla verás el título **Reportes** y, debajo, **Vista general**. Los números se calculan en el momento, con los datos más recientes, cada vez que abres la pantalla o cambias el período. Cada indicador te explica qué cuenta cuando pasas el ratón por encima.

## Para qué sirve

- **Ver de un vistazo cómo vas.** Cuánto recaudaste, cuántas personas nuevas llegaron y cómo van las donaciones mensuales.
- **Saber qué funciona.** Ves de qué campaña, formulario (widget), UTM o página vienen tus personas, suscripciones y donaciones.
- **Compartir resultados.** Puedes descargar los números en CSV o en Excel para tu equipo o tu junta directiva.

---

# Paso a paso

## Cómo analizar el Reporte general

1. **Abre el reporte.** Ve a **Data > Reporte general**. Al abrirlo, verás el **mes en curso** (por ejemplo, si estamos en diciembre, verás diciembre).
   ![Pantalla Vista general con el selector Presets y la zona Global](img/reporte-general-01.webp)
   <!-- captura desactualizada: el selector debe mostrar el mes en curso al abrir y el botón Descargar ahora abre un menú CSV / Excel -->

2. **Elige el período.** Usa los filtros de arriba (te los explicamos en "Para qué son los filtros Presets, Año y Mes").

3. **Revisa las 5 zonas, de arriba hacia abajo.** Cada una responde una pregunta distinta:

| Zona | Qué te dice | Qué mirar |
|---|---|---|
| **01 Global** | Cuántas personas nuevas llegaron y en qué estado están hoy | El embudo **Leads**, **Donantes** y **Donantes recurrentes**: el porcentaje es la parte de las personas nuevas que está en cada etapa |
| **02 Suscripciones** | Cómo van tus donaciones mensuales | **Activas** (con su valor mensual), **Promedio**, **MRR** y **ARR**; **Pendientes**, **Rechazadas**, **Canceladas**, **Tareas totales** y **Tareas abiertas**; y **Conversión de suscripciones** |
| **03 Transacciones** | Cuánto recaudaste | **Ingresos totales**; las **Confirmadas** (**Total únicas**, **Primer cargo**, **Cargos suscripciones**), las **Otras** (**Total pendientes**, **Total rechazadas**, **Cargos rechazados**, **Total reembolsadas**) y los **Promedios** (**Promedio · todo**, **Promedio · únicas**, **Promedio · cargos**) |
| **04 Personas** | Cuántos contactos nuevos tienes | **Personas nuevas**, **Leads**, **Donantes** y **Donantes recurrentes** |
| **05 Comunicaciones** | Cuánto te comunicaste | **Emails enviados** y **Mensajes WhatsApp enviados** |

   ![Zonas Suscripciones y Transacciones con sus indicadores](img/reporte-general-03.webp)

4. **Mira de dónde vienen.** Las tablas "por origen" (**Nuevas suscripciones por origen**, **Transacciones por origen** y **Nuevos leads por origen**) separan los resultados en bloques, uno debajo de otro: **Por campaña**, **Por widget**, **Por UTM campaign**, **Por UTM medium**, **Por UTM source** y **Por URL de landing**. Cada tabla aparece cerrada: haz clic en su título para abrirla. Cada tabla tiene su propio botón "Descargar". Así sabes qué campaña o qué formulario te trae más donantes.
   ![Tabla Transacciones por origen abierta, con Por campaña y Por widget](img/reporte-general-04.webp)

5. **Pasa el ratón por un indicador para ver qué cuenta.** Los indicadores de Suscripciones y Comunicaciones, el embudo y las tablas por origen traen su explicación (en las tablas, junto al título). Te las resumimos en "Qué significa cada indicador".
   <!-- captura pendiente: reporte-general-05 — explicación abierta al pasar el ratón por el indicador Activas (o por el título del embudo) -->

**Algunas claves para leerlo bien:**

- **Total rechazadas** cuenta solo las donaciones únicas rechazadas. Los cobros mensuales rechazados están en **Cargos rechazados**.
- Los porcentajes del embudo no son tasas de conversión: son la parte de las personas nuevas que está en cada etapa.
- Los montos están en la moneda de tu organización.
- **ARR** es una proyección (el MRR multiplicado por 12), no dinero recibido.

## Qué significa cada indicador

Estas son las explicaciones que ves al pasar el ratón por cada indicador. Casi todas se refieren a lo **creado o captado en el período elegido**.

**Zona 01 Global (embudo Personas):**

| Indicador | Qué cuenta |
|---|---|
| Embudo **Personas** | Las personas captadas en el período, agrupadas por su estado actual. Cada persona está como máximo en una etapa. Las personas abandonadas y descartadas cuentan en el total, pero no aparecen en ninguna etapa. Debajo verás *"Nota: adquisición en el período seleccionado"* |
| **Leads** | Personas nuevas del período que no son donantes ni donantes recurrentes (estado Lead, sin estado, u otro estado como comprador, bloqueado o rechazado) |
| **Donantes** | Personas nuevas del período cuyo estado actual es Donante: hicieron una donación única |
| **Donantes recurrentes** | Personas nuevas del período cuyo estado actual es Donante recurrente. Cuenta personas, no suscripciones. Quien fue captado antes del período no cuenta aquí, aunque haya empezado una suscripción ahora |

**Zona 02 Suscripciones:**

| Indicador | Qué cuenta |
|---|---|
| **Activas** | Las suscripciones creadas en el período que hoy están activas, también las de donantes antiguos. Cuenta suscripciones, no personas: una persona con dos suscripciones cuenta dos veces |
| **Promedio** | El valor mensual promedio de esas suscripciones activas |
| **MRR** | Ingreso Recurrente Mensual: el valor mensual total de esas suscripciones activas |
| **ARR** | Ingreso Recurrente Anual: el MRR proyectado a 12 meses. Es una proyección, no dinero ya recaudado |
| **Pendientes** | Suscripciones creadas en el período que aún esperan su primer pago (pendiente o prenotificación) |
| **Rechazadas** | Suscripciones creadas en el período cuyo estado actual es rechazada |
| **Canceladas** | Suscripciones creadas en el período que hoy están canceladas |
| **Tareas totales** | Todas las tareas vinculadas a una suscripción creadas en el período, abiertas o cerradas |
| **Tareas abiertas** | Las tareas vinculadas a una suscripción creadas en el período que siguen abiertas |
| **Conversión de suscripciones** | El porcentaje de suscripciones creadas en el período que lograron al menos un cobro aprobado |

**Zona 03 Transacciones:** muestra los **Ingresos totales** y, para el período elegido, las **Confirmadas** (**Total únicas**, **Primer cargo** y **Cargos suscripciones**), las **Otras** (**Total pendientes**, **Total rechazadas**, **Cargos rechazados** y **Total reembolsadas**) y los **Promedios** (**Promedio · todo**, **Promedio · únicas** y **Promedio · cargos**).

**Zona 05 Comunicaciones:**

| Indicador | Qué cuenta |
|---|---|
| **Emails enviados** | Los correos de Blast y de autoresponders |
| **Mensajes WhatsApp enviados** | Los mensajes de WhatsApp Meta individuales y de Blast |

**Tablas por origen:**

| Tabla | De dónde sale el origen |
|---|---|
| **Nuevas suscripciones por origen** | El origen que se guardó en cada suscripción al crearse |
| **Transacciones por origen** | El origen que se guardó en cada transacción exitosa |
| **Nuevos leads por origen** | La campaña y el widget salen de las donaciones y los formularios de la persona; la UTM y la URL, de su primer registro |

## Para qué son los filtros Presets, Año y Mes

Sirven para elegir el período que quieres ver y descargar. Encima del selector verás *"Selecciona el periodo para ver y descargar tu reporte"*. Al abrir el reporte, **Año** y **Mes** muestran el mes en curso.

**Presets** son atajos de un clic:

| Preset | Qué período muestra |
|---|---|
| **Todo** | Toda la historia de tu organización |
| **Año anterior** | El año pasado completo |
| **YTD** | Desde el 1 de enero de este año hasta hoy |
| **Trimestre anterior** | Los tres meses del trimestre pasado |
| **QTD** | Desde el inicio de este trimestre hasta hoy |
| **Mes anterior** | El mes pasado completo |
| **MTD** | Desde el inicio de este mes hasta hoy |

**Año** y **Mes** sirven para elegir un mes o un año concreto, hasta 8 años atrás. En el año actual, la lista **Mes** llega solo hasta el mes en curso. Por ejemplo, para comparar tu campaña de diciembre de este año con la del año pasado, mira primero un diciembre y luego el otro.

![Selector de período con el menú Presets abierto y los selectores Año y Mes](img/para-que-son-los-filtros-presets-ano-y-mes-01.webp)

> **Ten en cuenta:** no hay filtro por campaña ni por moneda, ni un rango de fechas libre, ni comparación automática con el período anterior.

## Cómo descargar el reporte en CSV o Excel

1. **Elige el período.** Usa **Presets**, **Año** y **Mes**. El archivo trae los números del período que estás viendo.

2. **Pulsa "Descargar" arriba de la pantalla.** Se abre un menú con dos formatos: **CSV (separado por comas)** y **Excel (XLSX)**. Elige uno y el archivo baja al momento. Trae todos los indicadores del período, en cuatro columnas: **Sección**, **KPI**, **Actual** y **Unidad**.
   ![Botón Descargar arriba de la pantalla del reporte](img/que-descarga-el-boton-descargar-01.webp)
   <!-- captura desactualizada: el botón Descargar ahora abre un menú con CSV (separado por comas) y Excel (XLSX) -->
   <!-- captura pendiente: como-descargar-el-reporte-general-01 — menú del botón Descargar de arriba abierto con CSV (separado por comas) y Excel (XLSX) -->

3. **Para una sola tabla, usa su propio "Descargar".** Abre la tabla por origen, pulsa su botón "Descargar" y elige el formato. El archivo trae las columnas **ID** (cuando aplica), **Origen**, **%**, **Cantidad**, **Promedio** y **Valor**.
   <!-- captura pendiente: como-descargar-el-reporte-general-02 — tabla Transacciones por origen abierta con el menú de su botón Descargar (CSV / Excel) -->

> **Ten en cuenta:**
> - El botón "Descargar" se activa cuando terminan de cargar los números.
> - El archivo baja directo a tu computador: no aparece en **Data > Descargas**.
> - En Excel, los porcentajes y los montos quedan como números, así que puedes sumarlos y ordenarlos.
> - Si una tabla por origen tiene más de 5000 filas, no se puede descargar y verás un mensaje de error. Elige un período más corto y vuelve a intentarlo.

---

## Preguntas frecuentes

**¿Los números están al día?**
Sí. Se calculan en el momento cada vez que abres la pantalla o cambias el período.

**¿Puedo ver el reporte de una sola campaña?**
No con un filtro, pero en las tablas por origen, en **Por campaña**, ves los resultados de cada campaña.

**¿Dónde veo las donaciones por captador F2F?**
En **Data > F2F por captador**, no en este reporte (ver la [guía de Captadores (F2F)](../configuracion/captadores-f2f-guide.md#cómo-ver-y-exportar-el-reporte-por-captador)).

**¿Por qué el reporte abre en el mes actual?**
Porque muestra el mes en curso, para que veas cómo vas. Si quieres ver el mes pasado completo, usa **Mes anterior**.

**¿Puedo abrir el archivo en Excel?**
Sí. Al pulsar "Descargar", elige **Excel (XLSX)**. Si prefieres CSV, también se abre con Excel o Google Sheets.

**¿Por qué antes veía "Fallidas" y ahora "Rechazadas"?**
La pantalla ahora usa los nombres **Rechazadas**, **Total rechazadas** y **Cargos rechazados** donde antes decía Fallidas, Total fallidas y Cargos fallidos.

---

> **[Volver al índice de la sección](./README.md)** · **[Volver al índice general](../README.md)**

*Última actualización: 2026-12-21*
