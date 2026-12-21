# Boleto Itaú guide

After reading this guide you will know what **Boleto Itaú** is, how to generate boletos in batches, how to read the results dashboard and how to recover boletos that were paid without a donation or never made it into a remessa file.

*Module: Follow up · Menu: **Follow up > Boleto Itaú** (also in **Trackers > Boletos Itaú**) · Audience: fundraising and finance teams at organizations in Brazil*

> **About the labels in this guide:** buttons, fields and menus are written exactly as they appear in the Spanish version of the console, with the label of the English console in parentheses where it helps. A *boleto* is a Brazilian bank payment slip.

---

## What Boleto Itaú is

**Boleto Itaú is the dashboard where you generate and track batches of Itaú bank boletos (Brazil): how many reach the bank, how many are registered and how many get paid.**

Each batch prepares one boleto per person, in Brazilian reais (BRL), and produces the "remessa" file that is sent to the bank. When the bank sends back its response and you upload it in **Follow up > Importaciones - itaú** (Follow up > Imports - itaú), the dashboard shows what happened to each boleto: whether the bank registered it, rejected it, wrote it off or it was paid.

The screen is called **Procesos de generación de boleto** (Boleto generation processes) and it is the same whether you open it from **Follow up > Boleto Itaú** or from **Trackers > Boletos Itaú**.

> **Important:** generating boletos is only available for organizations whose country is Brazil. The menu appears for every organization, but the option to generate them only shows for Brazilian ones.

## What it is for

- **Generating boletos in batches** for a segment or a group of people, with a common due date. From Segments, each person pays their own amount if they have one.
- **Getting the remessa file** for each batch to send to the bank.
- **Measuring collection performance** with indicators, a funnel from generation to payment and charts by month or week, for the period you choose.
- **Recovering problem boletos**: registering the donation of paid boletos that were not recorded as donations, and generating the remessa again for boletos that never reached the bank.
- **Reviewing each batch boleto by boleto**: which stage each one is in and why, with CSV export.

## Before you start

- **Your organization must be in Brazil.**
- **Each person needs a CEP (postal code), document type, document number and address.** If any is missing, their boleto is **No emitido** (Not issued). Check this in the segment before generating.
- **Have the segment ready** with the people you want to send boletos to, in **Data > Segmentos > Básico** (Data > Segments > Basic).
- **If your people have their own amount** (for example, imported with their data), each one pays their own when you generate from Segments.
- **Some actions require the banking permission.** Downloading the remessa file, exporting CSV, registering donations, generating the remessa (again) and fixing a person's data from this dashboard are only available to users with the permission for transaction banking operations. Without it you will see *"Solo los usuarios con el permiso bancario pueden exportar o actuar sobre estos boletos."* (Only users with the banking permission can export or act on these boletos.) If you need it, ask an administrator in your organization.

---

# Step by step

## How it works and how boletos are generated

The full journey has four moments:

1. **You generate the batch** in AFRUS (steps below).
2. **You download the remessa file** and send it to Itaú bank. This is done outside AFRUS.
3. **The bank gives you a return file** with the result of each boleto.
4. **You upload that file** in **Follow up > Importaciones - itaú** (Follow up > Imports - itaú): AFRUS records the paid donations and updates the dashboard (see the [Importaciones - itaú guide](./importaciones-itau-guide.en.md)).

> **Important:** this file is not the Pagar.me boleto. Here AFRUS prepares the file for the bank, and the bank issues the boletos when it processes it. Pagar.me boletos for a segment are tracked in **Trackers > Boletos Pagar.me** (Trackers > Pagar.me boletos) (see the [Pix and Pagar.me boletos guide](../trackers/pix-y-boletos-guide.en.md)).

### Part 1 — Generate the batch

1. **Open Boleto Itaú.** Go to **Follow up > Boleto Itaú** (or **Trackers > Boletos Itaú**) and click "Crear Boleto Remessa" (Create Boleto Remessa). It takes you to **Segmentos** (Segments); you can also go straight to **Data > Segmentos > Básico** (Data > Segments > Basic).

   ![Boleto generation processes screen with the Create Boleto Remessa button](img/boleto-itau-01.webp)
   <!-- captura desactualizada: muestra la lista anterior (Resultados generales y columnas ID de usuario, Total de leads); la pantalla ahora es un tablero con Totales históricos, En el período, indicadores, gráficos y la tabla Lotes. Retomar en la cuenta demo. -->

2. **Choose the segment.** Select the segment and open **Acciones** (Actions) > **Archivo de remesa bancaria (CNAB)** (Bank remittance file (CNAB)). You can also do it from **Personas** (People): select the people and use the same option in **Acciones**. The file's step by step is in [How to generate the bank remittance file (CNAB)](../data/segmentos-basico-guide.en.md#how-to-generate-the-bank-remittance-file-cnab).

   <!-- captura pendiente: boleto-itau-02 — menú Acciones de Segmentos con la opción Archivo de remesa bancaria (CNAB) (Data > Segmentos > Básico) -->

3. **Set amount and due date.** In the **Archivo de remesa bancaria (CNAB)** dialog:
   - **From Segmentos**, fill in **Monto para quien no tenga uno propio (BRL)** (Amount for those without their own (BRL)): each person pays their own amount if they have one, and this amount is charged to those who don't (minimum R$ 2.99).
   - **From Personas**, fill in **Monto (BRL)** (Amount (BRL)) (minimum 2.99 BRL): it is the same for every boleto in the batch.
   - In both cases, choose the **Fecha de vencimiento** (Expiration date) (must be after today; by default, 3 months from now).

   <!-- captura pendiente: boleto-itau-03 — diálogo Archivo de remesa bancaria (CNAB) abierto desde Segmentos, con Monto para quien no tenga uno propio (BRL) y Fecha de vencimiento -->

4. **Create the file.** Click "Crear archivo de remessa" (Create remessa file).

You will see *"El archivo de Remessa se está generando. En unos minutos podrás descargar el archivo."* (The Remessa file is being generated. In a few minutes you will be able to download the file.) with the "Ver procesos" (View processes) button, which takes you to the dashboard. The new batch appears in the **Lotes** (Batches) table.

### Part 2 — Download the remessa file

5. **Wait for the batch to finish.** In the **Lotes** (Batches) table you will see the batch and its **Estado** (Status). The screen doesn't refresh by itself: reload it to see progress.

6. **Download the file.** When the batch has a file, open the three-dot menu on the row and choose "Descargar" (Download). That is the file you send to the bank. The option only appears if the batch has a file and you have the banking permission.

   <!-- captura pendiente: boleto-itau-06 — tabla Lotes con el menú de tres puntos abierto (Ver detalle por lead, Descargar) -->

## How to read the dashboard

When you open **Follow up > Boleto Itaú** you see, from top to bottom:

1. **Totales históricos** (Historical totals). Six figures for all your batches since the start: **Boletos generados** (Boletos generated), **En archivo remessa** (In a remessa file), **Tasa de pago** (Payment rate), **Recaudado** (Collected), **Tasa de registro** (Registration rate) and **Sin respuesta a 30 días** (No answer after 30 days). They are labelled **No dependen del filtro de fechas** (Not affected by the date filter).

   <!-- captura pendiente: como-leer-el-tablero-de-boletos-itau-01 — tablero completo: Totales históricos, En el período con el filtro Período y las alertas (Follow up > Boleto Itaú) -->

2. **En el período** (In the period). Everything below is calculated only from the batches created in the chosen period. By default, **Últimos 90 días** (Last 90 days).

3. **Change the period if you need to.** In **Período** (Period) choose **Últimos 30 días** (Last 30 days), **Últimos 90 días** (Last 90 days), **Este mes** (This month), **Mes anterior** (Previous month), **Este año** (This year), **Todo** (All) or **Personalizado** (Custom) (fill in **Desde** (From) and **Hasta** (To) and click "Aplicar" (Apply)). The period is kept in the page address, so you can share the link with your team.

   <!-- captura pendiente: como-leer-el-tablero-de-boletos-itau-03 — filtro Período abierto con sus opciones y Personalizado (Desde / Hasta / Aplicar) -->

4. **Check the alerts.** If some boletos need attention, you will see notices such as *"N boletos pagados sin donación en Afrus"* (N paid boletos without a donation in Afrus) or *"N boletos válidos sin archivo remessa"* (N valid boletos not in a remessa file), each with a "Revisar" (Review) button (see the next two sections).

5. **Read the indicators.** Eight cards, each with its own tooltip (see the **Indicators** table below).

   <!-- captura pendiente: como-leer-el-tablero-de-boletos-itau-05 — las ocho tarjetas de indicadores del período -->

6. **Follow the funnel.** **De la generación al pago** (From generation to payment) shows how many boletos move from **Generados** (Generated) to **En archivo remessa** (In a remessa file), **Con respuesta del banco** (Answered by the bank), **Aceptados por el banco** (Accepted by the bank) and **Pagados en el banco** (Paid at the bank), with the conversion at each step. **Qué pasó con los boletos en archivo** (What became of the boletos in a file) splits those boletos by stage.

7. **Look at the trend.** **Resultados por creación del lote** (Results by batch creation) groups batches by "Mes" (Month) or "Semana" (Week) and shows how many of their boletos were paid, whenever that happened. **Pagos por fecha de pago** (Payments by payment date) shows payments by the date the bank reported, from any batch. In each chart you can switch **Cantidad** (Count) / **Monto** (Amount) and **Tabla** (Table) / **Gráfico** (Chart).

8. **Check the reasons.** **Motivos principales** (Top reasons) lists why boletos were not issued, rejected, or paid but not recorded. Click a row to open the list of those boletos.

9. **Review the batches.** The **Lotes** (Batches) table (filtered by the period) shows each batch number with its date and who created it, its **Estado** (Status), how many **Boletos** are in a file, a **Resultado** (Outcome) bar, the **Registrados** (Registered) and **Pagados** (Paid) percentages, and the amount **Recaudado** (Collected).

> **Tip:** if **Sin respuesta a 30 días** (No answer after 30 days) is above zero, the card is flagged with a warning to check that the file reached the bank. Confirm with the bank that it received the remessa file for those batches and that it gave you the return file.

## How to register the donation of paid boletos without a donation

Sometimes the bank reports a boleto as paid, but AFRUS cannot record the donation, almost always because the person is missing data such as the CEP or document. Those boletos show up in the alert *"N boletos pagados sin donación en Afrus"* (N paid boletos without a donation in Afrus).

1. **Open the list.** On the alert for paid boletos without a donation, click "Revisar" (Review). The **Pagados sin donación** (Paid without a donation) panel opens. You can also get there from a row in **Motivos principales** (Top reasons).

   <!-- captura pendiente: como-recuperar-boletos-pagados-sin-donacion-01 — alerta "boletos pagados sin donación en Afrus" con el botón Revisar -->

2. **Filter if you need to.** Use **Etapas** (Stages) and **Motivo** (Reason) to see only one group. "Exportar CSV" (Export CSV) downloads the list.

3. **Fix the person's data.** Click the **Corregir datos del lead** (Fix lead data) icon on the row and fill in what's missing: **CEP**, **tipo de documento** (document type), **documento** (document), **dirección** (address) or **Complemento de la dirección** (Address details). Click "Guardar" (Save). Only the fields you changed are saved, and the change is kept in the person's change log.

   <!-- captura pendiente: como-recuperar-boletos-pagados-sin-donacion-03 — diálogo Corregir datos del lead con CEP, tipo de documento, documento y dirección -->

4. **Register the donation.** Click "Registrar donación" (Register donation) on the row, or select several rows and click "Registrar N donaciones" (Register N donations).

5. **Check the confirmation and confirm.** The **Registrar donaciones** (Register donations) dialog tells you how many boletos will be registered and how many are skipped and why (for example, *"N ya tienen donación"* (N already have a donation)). Click "Registrar N" (Register N).

   <!-- captura pendiente: como-recuperar-boletos-pagados-sin-donacion-05 — diálogo Registrar donaciones con el resumen de boletos a registrar y saltados -->

You will see *"Se iniciaron N registros. La lista se actualiza cuando terminan."* (N registrations started. The list updates when they finish.) Registered boletos move to the **Cobrado** (Paid) stage.

> **Can it be undone?** Not from this screen: the donation stays recorded. A boleto that already has a donation never gets a second one, so there is no risk of duplicating it.

## How to generate the remessa again for boletos without a file

Some valid boletos never made it into a remessa file (because their batch failed or got stuck), and some were not issued because of missing data. You can send them to the bank again in a new batch.

1. **Open the list.** On the alert *"N boletos válidos sin archivo remessa"* (N valid boletos not in a remessa file), click "Revisar" (Review). The **Boletos sin archivo remessa** (Boletos without a remessa file) panel opens.

   <!-- captura pendiente: como-volver-a-generar-una-remesa-01 — panel Boletos sin archivo remessa con filtros Etapas y Motivo -->

   You can also do it from a batch's detail with the "Volver a generar remesa" (Generate remessa again) button (see *How to review a batch*).

2. **Fix the data if needed.** For boletos not issued because of missing data, use the **Corregir datos del lead** (Fix lead data) icon and click "Guardar" (Save).

3. **Choose the boletos.** Click "Generar remesa" (Generate remessa) on a row, or select several and click "Generar remesa para N" (Generate remessa for N).

4. **Set the new due date.** In **Generar una nueva remesa** (Generate a new remessa), choose the **Nuevo vencimiento** (New due date) (after today). Check how many boletos will go into new batches and how many are skipped and why.

   <!-- captura pendiente: como-volver-a-generar-una-remesa-04 — diálogo Generar una nueva remesa con Nuevo vencimiento y el resumen -->

5. **Confirm.** Click "Generar para N" (Generate for N).

You will see *"N boletos reenviados en los lotes …."* (N boletos sent again in batches …). Each new batch keeps the form, campaign and amount of the original. When it is ready, download it and send it to the bank like any other batch.

> **Can it be undone?** No. The original boletos move to the **Reemitido** (Sent again) stage and are no longer counted: from then on they count in the new batch.

## How to review a batch

1. **Open the batch.** In the **Lotes** (Batches) table, click the batch number, or open the three-dot menu and choose "Ver detalle por lead" (View lead details). **Lote de boletos #N** (Boleto batch #N) opens, with its status, the number of people and the creation date.

   <!-- captura pendiente: como-revisar-un-lote-de-boletos-01 — detalle Lote de boletos con las tarjetas de Qué pasó con cada boleto y Eficacia del lote -->

2. **See what happened to each boleto.** In **Qué pasó con cada boleto** (What happened to each boleto) there is one card per stage, with count and amount. Each boleto is in exactly one stage (see the **Boleto stages** table).

3. **Check the batch performance.** **Eficacia del lote** (Efficacy of the batch) shows the same eight indicators as the dashboard, for this batch only.

4. **Check the reasons.** The **Motivos** (Reasons) table shows each **Etapa** (Stage) with its **Motivo** (Reason) and the **Cantidad** (Count) of boletos. When the reason comes from the bank, you will see its code and description.

5. **Filter by stage.** Click a card or use **Etapa:** (Stage:) (**Todas** (All) or a stage with its count). The table shows **Nosso número**, **ID lead** (Lead ID, opens the person), **Nombre** (Name), **Monto** (Amount), **Etapa**, **Motivo**, **Monto del retorno** (Return amount), **ID donación** (Donation ID, opens the transaction) and **Fecha del retorno** (Return date).

   <!-- captura pendiente: como-revisar-un-lote-de-boletos-05 — tabla del lote filtrada por una etapa (Etapa: con pastillas por etapa) -->

6. **Export the CSV.** Click "Exportar CSV" (Export CSV) for the whole batch, or "Exportar CSV (etapa)" (Export CSV (stage)) if you filtered a stage. Requires the banking permission.

7. **Generate the remessa again if needed.** If the batch has boletos without a file, you will see the "Volver a generar remesa" (Generate remessa again) button (see the previous section).

If the batch failed, the detail shows **El lote falló** (The batch failed) with the reason, for example that no person had a valid amount, that nobody passed validation (CEP, document or address) or that the organization's boleto settings are missing. In that last case, contact AFRUS support.

---

## Indicators

They appear in **En el período** (In the period) (only the period's batches) and in **Eficacia del lote** (Efficacy of the batch) (only that batch). Each card has its own tooltip on screen.

| Indicator | What it means |
|---|---|
| **Boletos generados** (Boletos generated) | Every boleto the batches tried to generate, valid or not. A boleto sent again in a newer batch is counted only there |
| **En archivo remessa** (In a remessa file) | Boletos that went into a remessa file for the bank, whether or not they have an answer yet |
| **Tasa de registro** (Registration rate) | Boletos the bank accepted (registered, written off or paid) out of the boletos in a file |
| **Tasa de pago** (Payment rate) | Boletos paid at the bank (with or without a donation in AFRUS) out of the boletos in a file |
| **Recaudado** (Collected) | Value of the paid boletos, as reported by the bank, against the amount of the boletos in a file |
| **Tasa de rechazo** (Rejection rate) | Boletos the bank rejected out of the boletos in a file |
| **Días hasta el pago** (Days to payment) | Average days from the batch creation to the payment date the bank reported |
| **Sin respuesta a 30 días** (No answer after 30 days) | Boletos in a file whose batch is more than 30 days old and still have no answer from the bank |

## Boleto stages

| Stage | What it means | What you can do |
|---|---|---|
| **No emitido** (Not issued) | Not in the remessa file: no amount, or the person lacks CEP, document or address | Fix the data and generate the remessa again |
| **En proceso** (In progress) | The batch is still generating its file | Wait and reload the screen |
| **Lote fallido** (Batch failed) | The boleto was valid, but the batch failed before generating the file | Generate the remessa again |
| **Sin retorno** (No return yet) | In the remessa file, but the bank's response hasn't been uploaded yet | Upload the return file in **Follow up > Importaciones - itaú** (Follow up > Imports - itaú) when the bank delivers it |
| **Registrado por el banco** (Registered by the bank) | The bank registered it and it is not yet paid, rejected or written off | Wait for the payment |
| **Rechazado** (Rejected) | The bank rejected the boleto | Check the reason and follow up with the person |
| **Dado de baja** (Written off) | The bank wrote it off without a payment | Follow up with the person |
| **Cobrado** (Paid) | Paid at the bank and recorded as a donation in AFRUS | Nothing |
| **Pagado, no registrado** (Paid, not recorded) | Paid at the bank, but the donation could not be recorded in AFRUS | Fix the data and register the donation |
| **Reemitido** (Sent again) | Sent again in a newer batch and counted there | Follow it in the new batch |

## Batch statuses

In the **Lotes** (Batches) table and in the detail, the batch status is shown as is: `created`, `queued`, `pending` (in progress), `succeeded` (finished successfully) and `failed`. If the batch failed, an icon next to the status explains why.

## How often it updates

- **Generation runs in the background** and takes a few minutes, according to the on-screen message.
- **The screen doesn't refresh by itself.** It loads when you open it and when you change the period or page.
- **Stages and collection indicators** change when the bank's return file is uploaded in **Follow up > Importaciones - itaú** (Follow up > Imports - itaú).
- **The period is counted by batch creation date, in UTC days.** A batch created late at night, Brazil time, may count on the next day.

## Frequently asked questions

**Does AFRUS send the file to the bank?**
No. You download the remessa file and send it to the bank outside AFRUS.

**Why can't I download, export or register donations?**
Those actions require the permission for transaction banking operations. Ask an administrator in your organization.

**What does "Sin respuesta a 30 días" (No answer after 30 days) mean?**
These are boletos in a remessa file from a batch more than 30 days old that still have no answer from the bank. Usually the file didn't reach the bank or the return file hasn't been uploaded.

**Why don't the "Totales históricos" (Historical totals) change when I pick another period?**
Because historical totals add up all your batches since the start. The period only affects what is under **En el período** (In the period).

**How is this different from Pagar.me boletos?**
With Boleto Itaú, AFRUS prepares the remessa file and Itaú bank issues the boletos. With a Pagar.me boleto, the gateway issues each boleto and gives you its digitable line and PDF. Those are tracked in **Trackers > Boletos Pagar.me** (Trackers > Pagar.me boletos).

---

> **[Back to section index](./README.md)** · **[Back to main index](../README.md)**

*Last updated: 2026-12-21*
