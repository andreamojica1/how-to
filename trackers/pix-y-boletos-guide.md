# Guía de Pix y boletos Pagar.me

Con esta guía vas a poder seguir los cobros por Pix, boleto Pagar.me y Pix Automático que generas para un segmento, descargar el archivo con cada cobro y revisar quién pagó.

*Módulo: Trackers · Menú: **Trackers > Pix**, **Trackers > Boletos Pagar.me** y **Trackers > Pix Automático** · Audiencia: equipos de recaudación y finanzas de organizaciones en Brasil*

> **Importante:** estos tres trackers solo aparecen en las organizaciones con país Brasil. Si tu organización es de Brasil y no los ves en el menú, pide la activación a tu CSM.

---

## Qué son los trackers de Pix y boletos Pagar.me

**Son tres pantallas que muestran los procesos de cobro que lanzaste sobre un segmento de personas, con su avance, el resultado de cada persona y el archivo para enviar los cobros.**

Cuando cobras a un segmento desde **Data > Segmentos > Básico** con la acción "Generar Pix o boleto Pagar.me", AFRUS crea un cobro por persona en segundo plano. Cada tipo de cobro tiene su propio tracker:

| Tracker | Título de la pantalla | Qué muestra |
|---|---|---|
| **Trackers > Pix** | **Procesos de generación de Pix** | Pix únicos: cada persona recibe un código Pix copia y pega, válido durante el plazo que elegiste |
| **Trackers > Boletos Pagar.me** | **Procesos de generación de boletos Pagar.me** | Boletos únicos emitidos por Pagar.me, con su línea digitable y su PDF |
| **Trackers > Pix Automático** | **Procesos de Pix Automático** | Suscripciones mensuales por Pix Automático: el donante paga el primer mes al escanear el QR y autoriza el débito mensual en su banco |

Los boletos del banco Itaú (archivo remessa) no están aquí: se siguen en **Trackers > Boletos Itaú** (ver la [guía de Boleto Itaú](../follow-up/boleto-itau-guide.md)).

## Para qué sirven

- **Saber si el proceso terminó** y cuántos cobros se generaron, sin tener que recargar: la pantalla se actualiza cada 10 segundos.
- **Descargar el archivo con todos los cobros** (CSV o Excel) para enviarlos a cada persona con tus propias herramientas, como WhatsApp o correo.
- **Ver quién pagó y quién no**, persona por persona, en los últimos 30 días.
- **Entender por qué alguien quedó fuera**: cada persona sin cobro tiene su motivo (por ejemplo, *"Sin CPF/CNPJ válido"*).

## Antes de empezar

- **Tu organización debe ser de Brasil.**
- **Los cobros se crean desde Segmentos.** El paso a paso para generarlos está en la [guía de Segmentos básicos](../data/segmentos-basico-guide.md), en la acción "Generar Pix o boleto Pagar.me". Esa acción requiere el permiso para operaciones bancarias de transacciones.
- **Tu organización necesita una pasarela activa para cada método:** una pasarela Pix para Pix, Pagar.me para boletos, e Infopago para Pix Automático. Si no la tienes, pídela a soporte de AFRUS.

---

# Paso a paso

## Cómo seguir un proceso

1. **Abre el tracker.** Entra a **Trackers > Pix**, **Trackers > Boletos Pagar.me** o **Trackers > Pix Automático**, según el cobro que generaste. También llegas con el botón "Ver procesos" de la ventana que aparece al generar los cobros.

   <!-- captura pendiente: como-seguir-un-proceso-de-pix-o-boletos-01 — pantalla Procesos de generación de Pix con las cuatro tarjetas y la tabla de procesos (Trackers > Pix) -->

2. **Mira el resumen de los últimos 30 días.** Las cuatro tarjetas de arriba suman todos los procesos de ese tracker en los últimos 30 días:

   | Tracker | Tarjetas |
   |---|---|
   | Pix | **Pix generados (30 días)**, **Pagados**, **Sin pagar**, **No generados** |
   | Boletos Pagar.me | **Boletos generados (30 días)**, **Pagados**, **Sin pagar**, **No generados** |
   | Pix Automático | **QR generados (30 días)**, **Meses pagados**, **Sin pagar**, **No generados** |

3. **Busca tu proceso en la tabla.** Cada fila es un proceso: **ID**, **Segmento** (o *"Segmento sin guardar"* si cobraste sin guardar el segmento), **Estado**, **Generados / personas**, **Fallidos**, **Monto**, **Vigencia** (Pix) o **Vencimiento** (boletos), **Pasarela**, **Creado por** con la fecha, y **Archivo**.

4. **Revisa el estado.** Mientras genera, el proceso muestra **Generando** con el porcentaje de avance. Cuando termina pasa a **Completado** o **Completado con errores** (ver la tabla **Estados de un proceso**). No hace falta recargar: la pantalla se actualiza cada 10 segundos.

5. **Revisa el monto.** La columna **Monto** dice *"Por donante · por defecto R$ …"*: cada persona paga su propio monto si lo tiene, y el monto por defecto se cobra a quien no tenga uno.

Al terminar verás los botones del archivo en la columna **Archivo**.

## Cómo descargar el archivo y enviar los cobros

1. **Espera a que el proceso termine.** Mientras tanto, la columna **Archivo** dice *"Disponible al terminar"*.

2. **Descarga el archivo.** En la fila del proceso, pulsa "CSV" o "Excel". También puedes abrir el detalle con "Ver detalle" y pulsar "Descargar CSV" o "Descargar Excel".

   <!-- captura pendiente: como-descargar-los-pix-de-un-segmento-02 — fila de un proceso Completado con los botones CSV y Excel en la columna Archivo (Trackers > Pix) -->

3. **Envía cada cobro a su persona.** El archivo trae una fila por persona con su cobro: el código Pix copia y pega (Pix), la línea digitable y el PDF (boletos) o el QR (Pix Automático). Úsalo con tus propias herramientas de envío, por ejemplo una lista de WhatsApp o un correo.

> **Importante:** el archivo descargado lleva el CPF completo de cada persona, porque las herramientas de envío lo necesitan. En pantalla el CPF se muestra enmascarado. Guarda el archivo en un lugar seguro y compártelo solo con quien lo necesite.

> **Importante:** en Pix Automático el QR vale 72 horas. Envíalo cuanto antes para que la persona pague el primer mes y autorice el débito mensual.

> **Pendiente de confirmar:** si Pagar.me envía también el boleto al correo del donante. Mientras tanto, envíalo tú con la línea digitable o el PDF del archivo.

## Cómo ver el detalle por persona

1. **Abre el detalle.** En la fila del proceso, pulsa "Ver detalle". Se abre **Proceso #número**.

   <!-- captura pendiente: como-ver-el-detalle-de-un-proceso-de-pix-01 — detalle Proceso # de Pix con el filtro Todos / Generados / Pagados / No generados y la columna Pix copia e cola -->

2. **Filtra.** Elige **Todos**, **Generados**, **Pagados** o **No generados**.

3. **Revisa cada persona.** La tabla muestra **Persona**, **CPF** (enmascarado), **Estado** y, según el tracker:
   - **Pix:** **Pix copia e cola** (con el botón "Copiar") y **Vence**.
   - **Boletos Pagar.me:** **Línea digitable**, **PDF** (con "Abrir PDF") y **Vence**.

     <!-- captura pendiente: como-ver-el-detalle-de-un-proceso-de-pix-03 — detalle de un proceso de Boletos Pagar.me con Línea digitable y Abrir PDF (Trackers > Boletos Pagar.me) -->

   - **Pix Automático:** la **Suscripción** creada para cada persona.

     <!-- captura pendiente: como-ver-el-detalle-de-un-proceso-de-pix-04 — detalle de un proceso de Pix Automático con los estados Autorizado y Pagó el primer mes, sin autorizar (Trackers > Pix Automático) -->

   En Pix y boletos, la columna **Donación** enlaza con la transacción.

4. **Copia un cobro si necesitas reenviarlo a una sola persona.** En Pix, pulsa "Copiar" junto al código; en boletos, pulsa "Abrir PDF".

5. **Revisa por qué alguien no tiene cobro.** En **No generados**, la columna **Motivo** dice por qué se omitió a la persona (ver la tabla **Motivos frecuentes**).

---

## Estados de un proceso

| Estado | Qué significa | Qué puedes hacer |
|---|---|---|
| **En cola** | El proceso espera su turno | Esperar |
| **Generando** | AFRUS está creando los cobros; verás el porcentaje | Esperar |
| **Completado** | Terminó y todos los cobros posibles se generaron | Descargar el archivo |
| **Completado con errores** | Terminó, pero algunos cobros fallaron | Descargar el archivo y revisar los **No generados** en el detalle |
| **Fallido** | El proceso no pudo terminar | Revisar el segmento y volver a generarlo; si se repite, escribir a soporte de AFRUS con el **ID** |

## Estados por persona

| Estado | Qué significa |
|---|---|
| **Pendiente** | El cobro se generó y todavía no se pagó |
| **Pagado** | La persona pagó |
| **Vencido** | El Pix o el boleto venció sin pago |
| **Fallido** | La pasarela no pudo generar el cobro |
| **No generado** | La persona se omitió (ver el **Motivo**) |
| **Autorizado** | Pix Automático: la persona autorizó el débito mensual |
| **Pagó el primer mes, sin autorizar** | Pix Automático: pagó el primer mes, pero no autorizó el débito mensual |

## Motivos frecuentes

| Motivo | Qué hacer |
|---|---|
| *"Sin CPF/CNPJ válido"*, *"Sin email"*, *"Sin dirección completa (CEP y calle)"*, *"Sin nombre"* | Completar los datos de la persona y volver a cobrar |
| *"Ya tiene un Pix vigente"* / *"Ya tiene un boleto vigente"* | Esperar a que venza o enviarle el cobro que ya tiene |
| *"Ya tiene una suscripción activa"* / *"Ya pagó un Pix este mes"* | Nada: AFRUS evita cobrarle dos veces |
| *"Sin monto propio ni monto por defecto"* / *"Monto propio inválido o menor al mínimo"* | Revisar el monto de la persona o el monto por defecto |
| *"Donante eliminado o en cuarentena"* | Revisar la persona en **Personas** |
| *"La pasarela no respondió"* / *"Rechazado por la pasarela"* | Volver a intentarlo más tarde; si se repite, escribir a soporte de AFRUS |

## Cada cuánto se actualiza

- **La pantalla se actualiza sola cada 10 segundos.** No necesitas recargarla.
- **Las tarjetas de arriba** suman los últimos 30 días.
- **La generación es en segundo plano** y puede tardar unos minutos. Puedes cerrar la ventana de generación: el proceso sigue.

## Limitaciones conocidas

- **AFRUS no envía los Pix ni los QR de Pix Automático al donante.** Descargas el archivo y los envías tú.
- **Solo aparecen los cobros generados desde un segmento.** Un Pix o boleto creado para una sola persona no aparece en estos trackers.
- **Las suscripciones mensuales con boleto creadas desde un segmento no aparecen en estos trackers.**
- **Hay un máximo de personas por proceso.** Si el segmento es más grande, la ventana de generación te pide dividirlo.

## Preguntas frecuentes

**¿Por qué no veo estos trackers en el menú?**
Porque solo aparecen en las organizaciones con país Brasil. Si tu organización es de Brasil y no los ves, pide la activación a tu CSM.

**¿Por qué no veo mis Pix en Procesos en ejecucion?**
Porque los cobros por segmento tienen su propio tracker. **Trackers > Procesos en ejecucion** solo muestra acciones masivas como etiquetas o borrados.

**¿Qué diferencia hay con Boleto Itaú?**
Con Boleto Itaú, AFRUS prepara un archivo remessa y el banco Itaú emite los boletos. Con Boletos Pagar.me, la pasarela emite cada boleto y te entrega su línea digitable y su PDF.

**¿El archivo trae datos personales?**
Sí. Trae el CPF completo y el cobro de cada persona. Trátalo con cuidado.

---

> **[Volver al índice de la sección](./README.md)** · **[Volver al índice general](../README.md)**

*Última actualización: 2026-12-21*
