# Guía de Boleto Itaú

Después de leer esta guía sabrás qué es **Boleto Itaú**, cómo generar boletos en lote, cómo leer el tablero de resultados y cómo recuperar los boletos que quedaron pagados sin donación o sin archivo remessa.

*Módulo: Follow up · Menú: **Follow up > Boleto Itaú** (también en **Trackers > Boletos Itaú**) · Audiencia: equipos de recaudación y finanzas de organizaciones en Brasil*

---

## Qué es Boleto Itaú

**Boleto Itaú es el tablero donde generas y sigues los lotes de boletos bancarios del banco Itaú (Brasil): cuántos llegan al banco, cuántos se registran y cuántos se pagan.**

Cada lote prepara un boleto por persona, en reales (BRL), y produce el archivo "remessa" que se envía al banco. Cuando el banco devuelve su respuesta y la cargas en **Follow up > Importaciones - itaú**, el tablero muestra qué pasó con cada boleto: si el banco lo registró, lo rechazó, lo dio de baja o se pagó.

La pantalla se llama **Procesos de generación de boleto** y es la misma desde **Follow up > Boleto Itaú** y desde **Trackers > Boletos Itaú**.

> **Importante:** generar boletos solo está disponible para organizaciones con país Brasil. El menú aparece en todas las organizaciones, pero la opción para generarlos solo se muestra en las de Brasil.

## Para qué sirve

- **Generar boletos en lote** para un segmento o un grupo de personas, con un vencimiento común. Desde Segmentos, cada persona paga su propio monto si lo tiene.
- **Obtener el archivo remessa** de cada lote para enviarlo al banco.
- **Medir la eficacia del cobro** con indicadores, un embudo de la generación al pago y gráficos por mes o semana, para el período que elijas.
- **Recuperar boletos con problemas**: registrar la donación de boletos pagados que no quedaron como donación y volver a generar la remesa de boletos que no llegaron al banco.
- **Revisar cada lote boleto por boleto**: en qué etapa está cada uno y por qué, con exportación a CSV.

## Antes de empezar

- **Tu organización debe ser de Brasil.**
- **Cada persona necesita CEP, tipo de documento, número de documento y dirección.** Si falta alguno, su boleto queda como **No emitido**. Revísalo en el segmento antes de generar.
- **Ten listo el segmento** de personas a las que quieres enviar boletos, en **Data > Segmentos > Básico**.
- **Si tus personas tienen un monto propio** (por ejemplo, importado con sus datos), al generar desde Segmentos cada una paga el suyo.
- **Algunas acciones requieren el permiso bancario.** Descargar el archivo remessa, exportar CSV, registrar donaciones, generar o volver a generar la remesa y corregir los datos de una persona desde este tablero solo están disponibles para los usuarios con el permiso para operaciones bancarias de transacciones. Sin él verás *"Solo los usuarios con el permiso bancario pueden exportar o actuar sobre estos boletos."* Si lo necesitas, pídeselo a un administrador de tu organización.

---

# Paso a paso

## Cómo funciona y cómo se generan los boletos

El recorrido completo tiene cuatro momentos:

1. **Generas el lote** en AFRUS (pasos de abajo).
2. **Descargas el archivo remessa** y lo envías al banco Itaú. Este envío se hace fuera de AFRUS.
3. **El banco te entrega un archivo de retorno** con el resultado de cada boleto.
4. **Cargas ese archivo** en **Follow up > Importaciones - itaú**: AFRUS registra las donaciones pagadas y actualiza el tablero (ver la [guía de Importaciones - itaú](./importaciones-itau-guide.md)).

> **Importante:** este archivo no es el boleto Pagar.me. Aquí AFRUS prepara el archivo para el banco y es el banco quien emite los boletos al procesarlo. Los boletos Pagar.me de un segmento se siguen en **Trackers > Boletos Pagar.me** (ver la [guía de Pix y boletos Pagar.me](../trackers/pix-y-boletos-guide.md)).

### Parte 1 — Generar el lote

1. **Abre Boleto Itaú.** Entra a **Follow up > Boleto Itaú** (o **Trackers > Boletos Itaú**) y pulsa "Crear Boleto Remessa". Te lleva a **Segmentos** (también puedes ir directo a **Data > Segmentos > Básico**).

   ![Pantalla Procesos de generación de boleto con el botón Crear Boleto Remessa](img/boleto-itau-01.webp)
   <!-- captura desactualizada: muestra la lista anterior (Resultados generales y columnas ID de usuario, Total de leads); la pantalla ahora es un tablero con Totales históricos, En el período, indicadores, gráficos y la tabla Lotes. Retomar en la cuenta demo. -->

2. **Elige el segmento.** Selecciona el segmento de personas y abre **Acciones** > **Archivo de remesa bancaria (CNAB)**. También puedes hacerlo desde **Personas**: selecciona las personas y usa la misma opción en **Acciones**. El paso a paso del archivo está en [Cómo generar el archivo de remesa bancaria (CNAB)](../data/segmentos-basico-guide.md#cómo-generar-el-archivo-de-remesa-bancaria-cnab).

   <!-- captura pendiente: boleto-itau-02 — menú Acciones de Segmentos con la opción Archivo de remesa bancaria (CNAB) (Data > Segmentos > Básico) -->

3. **Define monto y vencimiento.** En el diálogo **Archivo de remesa bancaria (CNAB)**:
   - **Desde Segmentos**, completa **Monto para quien no tenga uno propio (BRL)**: cada persona paga su propio monto si lo tiene, y este monto se cobra a quien no tenga (mínimo R$ 2,99).
   - **Desde Personas**, completa **Monto (BRL)** (mínimo 2.99 BRL): es el mismo para todos los boletos del lote.
   - En ambos casos, elige la **Fecha de vencimiento** (debe ser posterior a hoy; por defecto, dentro de 3 meses).

   <!-- captura pendiente: boleto-itau-03 — diálogo Archivo de remesa bancaria (CNAB) abierto desde Segmentos, con Monto para quien no tenga uno propio (BRL) y Fecha de vencimiento -->

4. **Crea el archivo.** Pulsa "Crear archivo de remessa".

Verás *"El archivo de Remessa se está generando. En unos minutos podrás descargar el archivo."* con el botón "Ver procesos", que te lleva al tablero. El lote nuevo aparece en la tabla **Lotes**.

### Parte 2 — Descargar el archivo remessa

5. **Espera a que el lote termine.** En la tabla **Lotes** verás el lote con su **Estado**. La pantalla no se refresca sola: vuelve a cargarla para ver el avance.

6. **Descarga el archivo.** Cuando el lote tenga archivo, abre el menú de tres puntos de la fila y elige "Descargar". Ese es el archivo que envías al banco. La opción solo aparece si el lote tiene archivo y tienes el permiso bancario.

   <!-- captura pendiente: boleto-itau-06 — tabla Lotes con el menú de tres puntos abierto (Ver detalle por lead, Descargar) -->

## Cómo leer el tablero

Al abrir **Follow up > Boleto Itaú** ves, de arriba abajo:

1. **Totales históricos.** Seis cifras de todos tus lotes desde el inicio: **Boletos generados**, **En archivo remessa**, **Tasa de pago**, **Recaudado**, **Tasa de registro** y **Sin respuesta a 30 días**. Llevan la etiqueta **No dependen del filtro de fechas**.

   <!-- captura pendiente: como-leer-el-tablero-de-boletos-itau-01 — tablero completo: Totales históricos, En el período con el filtro Período y las alertas (Follow up > Boleto Itaú) -->

2. **En el período.** Todo lo que sigue se calcula solo con los lotes creados en el período elegido. Por defecto, **Últimos 90 días**.

3. **Cambia el período si lo necesitas.** En **Período** elige **Últimos 30 días**, **Últimos 90 días**, **Este mes**, **Mes anterior**, **Este año**, **Todo** o **Personalizado** (completa **Desde** y **Hasta** y pulsa "Aplicar"). El período queda guardado en la dirección de la página, así que puedes compartir el enlace con tu equipo.

   <!-- captura pendiente: como-leer-el-tablero-de-boletos-itau-03 — filtro Período abierto con sus opciones y Personalizado (Desde / Hasta / Aplicar) -->

4. **Revisa las alertas.** Si hay boletos que necesitan atención, verás avisos como *"N boletos pagados sin donación en Afrus"* o *"N boletos válidos sin archivo remessa"*, cada uno con el botón "Revisar" (ver las dos secciones siguientes).

5. **Lee los indicadores.** Ocho tarjetas, cada una con su ayuda emergente (ver la tabla **Indicadores** más abajo).

   <!-- captura pendiente: como-leer-el-tablero-de-boletos-itau-05 — las ocho tarjetas de indicadores del período -->

6. **Sigue el embudo.** **De la generación al pago** muestra cuántos boletos pasan de **Generados** a **En archivo remessa**, **Con respuesta del banco**, **Aceptados por el banco** y **Pagados en el banco**, con el porcentaje que avanza en cada paso. **Qué pasó con los boletos en archivo** reparte esos boletos por etapa.

7. **Mira la evolución.** **Resultados por creación del lote** agrupa los lotes por "Mes" o "Semana" y muestra cuántos de sus boletos se pagaron, cuando sea que se pagaron. **Pagos por fecha de pago** muestra los pagos según la fecha que informó el banco, de cualquier lote. En cada gráfico puedes alternar **Cantidad** / **Monto** y **Tabla** / **Gráfico**.

8. **Revisa los motivos.** **Motivos principales** lista por qué hay boletos no emitidos, rechazados o pagados sin registrar. Haz clic en una fila para abrir la lista de esos boletos.

9. **Revisa los lotes.** La tabla **Lotes** (filtrada por el período) muestra el número de cada lote con su fecha y quién lo creó, su **Estado**, cuántos **Boletos** hay en archivo, una barra de **Resultado**, el porcentaje de **Registrados** y **Pagados**, y lo **Recaudado**.

> **Consejo:** si **Sin respuesta a 30 días** es mayor que cero, la tarjeta se marca con un aviso. Confirma con el banco que recibió el archivo remessa de esos lotes y que te entregó el retorno.

## Cómo registrar la donación de boletos pagados sin donación

A veces el banco informa un boleto como pagado, pero AFRUS no puede registrar la donación, casi siempre porque a la persona le faltan datos como el CEP o el documento. Esos boletos aparecen en la alerta *"N boletos pagados sin donación en Afrus"*.

1. **Abre la lista.** En la alerta de boletos pagados sin donación, pulsa "Revisar". Se abre el panel **Pagados sin donación**. También llegas desde una fila de **Motivos principales**.

   <!-- captura pendiente: como-recuperar-boletos-pagados-sin-donacion-01 — alerta "boletos pagados sin donación en Afrus" con el botón Revisar -->

2. **Filtra si lo necesitas.** Usa **Etapas** y **Motivo** para ver solo un grupo. Con "Exportar CSV" te llevas la lista.

3. **Corrige los datos de la persona.** Pulsa el icono **Corregir datos del lead** en la fila y completa lo que falte: **CEP**, **tipo de documento**, **documento**, **dirección** o **Complemento de la dirección**. Pulsa "Guardar". Solo se guardan los campos que cambiaste, y el cambio queda en el historial de la persona.

   <!-- captura pendiente: como-recuperar-boletos-pagados-sin-donacion-03 — diálogo Corregir datos del lead con CEP, tipo de documento, documento y dirección -->

4. **Registra la donación.** Pulsa "Registrar donación" en la fila, o selecciona varias filas y pulsa "Registrar N donaciones".

5. **Revisa la confirmación y confirma.** El diálogo **Registrar donaciones** te dice cuántos boletos se van a registrar y cuántos se saltan y por qué (por ejemplo, *"N ya tienen donación"*). Pulsa "Registrar N".

   <!-- captura pendiente: como-recuperar-boletos-pagados-sin-donacion-05 — diálogo Registrar donaciones con el resumen de boletos a registrar y saltados -->

Verás *"Se iniciaron N registros. La lista se actualiza cuando terminan."* Los boletos registrados pasan a la etapa **Cobrado**.

> **¿Se puede deshacer?** No desde esta pantalla: la donación queda registrada. Un boleto que ya tiene donación nunca recibe una segunda, así que no hay riesgo de duplicarla.

## Cómo volver a generar la remesa de boletos sin archivo

Hay boletos válidos que no llegaron a un archivo remessa (porque su lote falló o quedó trabado) y boletos que no se emitieron por falta de datos. Puedes enviarlos de nuevo al banco en un lote nuevo.

1. **Abre la lista.** En la alerta *"N boletos válidos sin archivo remessa"*, pulsa "Revisar". Se abre el panel **Boletos sin archivo remessa**.

   <!-- captura pendiente: como-volver-a-generar-una-remesa-01 — panel Boletos sin archivo remessa con filtros Etapas y Motivo -->

   También puedes hacerlo desde el detalle de un lote con el botón "Volver a generar remesa" (ver *Cómo revisar un lote*).

2. **Corrige los datos si hace falta.** Para los boletos no emitidos por falta de datos, usa el icono **Corregir datos del lead** y pulsa "Guardar".

3. **Elige los boletos.** Pulsa "Generar remesa" en una fila, o selecciona varias y pulsa "Generar remesa para N".

4. **Define el nuevo vencimiento.** En **Generar una nueva remesa**, elige el **Nuevo vencimiento** (posterior a hoy). Revisa cuántos boletos irán en lotes nuevos y cuántos se saltan y por qué.

   <!-- captura pendiente: como-volver-a-generar-una-remesa-04 — diálogo Generar una nueva remesa con Nuevo vencimiento y el resumen -->

5. **Confirma.** Pulsa "Generar para N".

Verás *"N boletos reenviados en los lotes …."* Cada lote nuevo conserva el formulario, la campaña y el monto del original. Cuando esté listo, descárgalo y envíalo al banco como cualquier otro lote.

> **¿Se puede deshacer?** No. Los boletos originales quedan en la etapa **Reemitido** y ya no se cuentan: a partir de ahí se cuentan en el lote nuevo.

## Cómo revisar un lote

1. **Abre el lote.** En la tabla **Lotes**, haz clic en el número del lote, o abre el menú de tres puntos y elige "Ver detalle por lead". Se abre **Lote de boletos #N**, con su estado, la cantidad de personas y la fecha de creación.

   <!-- captura pendiente: como-revisar-un-lote-de-boletos-01 — detalle Lote de boletos con las tarjetas de Qué pasó con cada boleto y Eficacia del lote -->

2. **Mira qué pasó con cada boleto.** En **Qué pasó con cada boleto** hay una tarjeta por etapa con la cantidad y el monto. Cada boleto está en una sola etapa (ver la tabla **Etapas de un boleto**).

3. **Revisa la eficacia del lote.** **Eficacia del lote** muestra los mismos ocho indicadores del tablero, solo para este lote.

4. **Revisa los motivos.** La tabla **Motivos** muestra cada **Etapa** con su **Motivo** y la **Cantidad** de boletos. Cuando el motivo viene del banco, verás su código y la descripción.

5. **Filtra por etapa.** Haz clic en una tarjeta o usa **Etapa:** (**Todas** o una etapa con su conteo). La tabla muestra **Nosso número**, **ID lead** (abre la persona), **Nombre**, **Monto**, **Etapa**, **Motivo**, **Monto del retorno**, **ID donación** (abre la transacción) y **Fecha del retorno**.

   <!-- captura pendiente: como-revisar-un-lote-de-boletos-05 — tabla del lote filtrada por una etapa (Etapa: con pastillas por etapa) -->

6. **Exporta el CSV.** Pulsa "Exportar CSV" para todo el lote, o "Exportar CSV (etapa)" si filtraste una etapa. Requiere el permiso bancario.

7. **Vuelve a generar la remesa si hace falta.** Si el lote tiene boletos sin archivo, verás el botón "Volver a generar remesa" (ver la sección anterior).

Si el lote falló, el detalle muestra **El lote falló** con el motivo, por ejemplo que ninguna persona tenía un monto válido, que ninguna pasó la validación (CEP, documento o dirección) o que falta la configuración de boleto de la organización. En este último caso, escribe a soporte de AFRUS.

---

## Indicadores

Aparecen en **En el período** (solo los lotes del período) y en **Eficacia del lote** (solo ese lote). Cada tarjeta tiene su ayuda emergente en la pantalla.

| Indicador | Qué significa |
|---|---|
| **Boletos generados** | Todos los boletos que los lotes intentaron generar, válidos o no. Un boleto reenviado en un lote más nuevo se cuenta solo allí |
| **En archivo remessa** | Boletos que entraron en un archivo remessa para el banco, tengan o no respuesta todavía |
| **Tasa de registro** | Boletos que el banco aceptó (registrados, dados de baja o pagados) sobre los boletos en archivo |
| **Tasa de pago** | Boletos pagados en el banco (con o sin donación en AFRUS) sobre los boletos en archivo |
| **Recaudado** | Valor de los boletos pagados, según el banco, frente al monto de los boletos en archivo |
| **Tasa de rechazo** | Boletos que el banco rechazó sobre los boletos en archivo |
| **Días hasta el pago** | Promedio de días desde la creación del lote hasta la fecha de pago que informó el banco |
| **Sin respuesta a 30 días** | Boletos en archivo de lotes con más de 30 días que todavía no tienen respuesta del banco |

## Etapas de un boleto

| Etapa | Qué significa | Qué puedes hacer |
|---|---|---|
| **No emitido** | No entró al archivo remessa: falta el monto o a la persona le falta CEP, documento o dirección | Corregir los datos y volver a generar la remesa |
| **En proceso** | El lote todavía está generando su archivo | Esperar y recargar la pantalla |
| **Lote fallido** | El boleto era válido, pero el lote falló antes de generar el archivo | Volver a generar la remesa |
| **Sin retorno** | Está en el archivo remessa, pero todavía no se cargó la respuesta del banco | Cargar el archivo de retorno en **Follow up > Importaciones - itaú** cuando el banco lo entregue |
| **Registrado por el banco** | El banco lo registró y todavía no se pagó, rechazó ni dio de baja | Esperar el pago |
| **Rechazado** | El banco rechazó el boleto | Revisar el motivo y el caso con la persona |
| **Dado de baja** | El banco lo dio de baja sin pago | Revisar el caso con la persona |
| **Cobrado** | Pagado en el banco y registrado como donación en AFRUS | Nada |
| **Pagado, no registrado** | Pagado en el banco, pero la donación no se pudo registrar en AFRUS | Corregir los datos y registrar la donación |
| **Reemitido** | Se reenvió en un lote más nuevo y se cuenta allí | Seguirlo en el lote nuevo |

## Estados de un lote

En la tabla **Lotes** y en el detalle, el estado del lote se muestra en inglés tal cual: `created` (creado), `queued` (en cola), `pending` (en proceso), `succeeded` (terminado con éxito) y `failed` (falló). Si el lote falló, un icono junto al estado explica por qué.

## Cada cuánto se actualiza

- **La generación es en segundo plano** y tarda unos minutos, según el mensaje de la pantalla.
- **La pantalla no se refresca sola.** Carga al abrirla y al cambiar el período o de página.
- **Las etapas y los indicadores de cobro** cambian cuando se carga el archivo de retorno del banco en **Follow up > Importaciones - itaú**.
- **El período se cuenta por la fecha de creación del lote, en días UTC.** Un lote creado tarde en la noche, hora de Brasil, puede contar en el día siguiente.

## Preguntas frecuentes

**¿AFRUS envía el archivo al banco?**
No. Descargas el archivo remessa y lo envías al banco por fuera de AFRUS.

**¿Por qué no puedo descargar, exportar ni registrar donaciones?**
Esas acciones requieren el permiso para operaciones bancarias de transacciones. Pídeselo a un administrador de tu organización.

**¿Qué significa "Sin respuesta a 30 días"?**
Son boletos que están en un archivo remessa de un lote con más de 30 días y que todavía no tienen respuesta del banco. Lo habitual es que el archivo no haya llegado al banco o que no se haya cargado el retorno.

**¿Por qué las cifras de "Totales históricos" no cambian al elegir otro período?**
Porque los totales históricos suman todos tus lotes desde el inicio. El período solo afecta a lo que está en **En el período**.

**¿Qué diferencia hay con los boletos Pagar.me?**
Con Boleto Itaú, AFRUS prepara el archivo remessa y es el banco Itaú quien emite los boletos. Con un boleto Pagar.me, la pasarela emite cada boleto y te entrega su línea digitable y su PDF. Esos se siguen en **Trackers > Boletos Pagar.me**.

---

> **[Volver al índice de la sección](./README.md)** · **[Volver al índice general](../README.md)**

*Última actualización: 2026-12-21*
