# Pix and Pagar.me boletos guide

With this guide you will be able to track the Pix, Pagar.me boleto and Pix Automático charges you generate for a segment, download the file with every charge and check who paid.

*Module: Trackers · Menu: **Trackers > Pix**, **Trackers > Boletos Pagar.me** (Trackers > Pagar.me boletos) and **Trackers > Pix Automático** · Audience: fundraising and finance teams at organizations in Brazil*

> **About the labels in this guide:** buttons, fields and menus are written exactly as they appear in the Spanish version of the console, with the label of the English console in parentheses where it helps. A *boleto* is a Brazilian bank payment slip; *Pix* is Brazil's instant payment system.

> **Important:** these three trackers only appear for organizations whose country is Brazil. If your organization is in Brazil and you don't see them in the menu, ask your CSM to turn them on.

---

## What the Pix and Pagar.me boleto trackers are

**They are three screens that show the charge processes you ran on a segment of people, with their progress, each person's result and the file to send the charges.**

When you charge a segment from **Data > Segmentos > Básico** (Data > Segments > Basic) with the "Generar Pix o boleto Pagar.me" (Generate Pix or Pagar.me boleto) action, AFRUS creates one charge per person in the background. Each charge type has its own tracker:

| Tracker | Screen title | What it shows |
|---|---|---|
| **Trackers > Pix** | **Procesos de generación de Pix** (Pix generation processes) | One-off Pix: each person gets a Pix copy-and-paste code, valid for the period you chose |
| **Trackers > Boletos Pagar.me** (Trackers > Pagar.me boletos) | **Procesos de generación de boletos Pagar.me** (Pagar.me boleto generation processes) | One-off boletos issued by Pagar.me, with their digitable line and PDF |
| **Trackers > Pix Automático** | **Procesos de Pix Automático** (Pix Automático processes) | Monthly Pix Automático subscriptions: the donor pays the first month when scanning the QR code and authorizes the monthly debit in their bank |

Itaú bank boletos (remessa file) are not here: they are tracked in **Trackers > Boletos Itaú** (see the [Boleto Itaú guide](../follow-up/boleto-itau-guide.en.md)).

## What they are for

- **Knowing whether the process finished** and how many charges were generated, without reloading: the screen refreshes every 10 seconds.
- **Downloading the file with every charge** (CSV or Excel) to send them to each person with your own tools, such as WhatsApp or email.
- **Seeing who paid and who didn't**, person by person, over the last 30 days.
- **Understanding why someone was left out**: each person without a charge has a reason (for example, *"Sin CPF/CNPJ válido"* (No valid CPF/CNPJ)).

## Before you start

- **Your organization must be in Brazil.**
- **Charges are created from Segments.** The steps to generate them are in the [Basic segments guide](../data/segmentos-basico-guide.en.md), under the "Generar Pix o boleto Pagar.me" (Generate Pix or Pagar.me boleto) action. That action requires the permission for transaction banking operations.
- **Your organization needs an active gateway for each method:** a Pix gateway for Pix, Pagar.me for boletos, and Infopago for Pix Automático. If you don't have one, ask AFRUS support.

---

# Step by step

## How to track a process

1. **Open the tracker.** Go to **Trackers > Pix**, **Trackers > Boletos Pagar.me** (Trackers > Pagar.me boletos) or **Trackers > Pix Automático**, depending on the charge you generated. You can also get there with the "Ver procesos" (View processes) button in the window that appears when you generate the charges.

   <!-- captura pendiente: como-seguir-un-proceso-de-pix-o-boletos-01 — pantalla Procesos de generación de Pix con las cuatro tarjetas y la tabla de procesos (Trackers > Pix) -->

2. **Look at the last 30 days summary.** The four cards at the top add up every process in that tracker over the last 30 days:

   | Tracker | Cards |
   |---|---|
   | Pix | **Pix generados (30 días)** (Pix generated (30 days)), **Pagados** (Paid), **Sin pagar** (Unpaid), **No generados** (Not generated) |
   | Boletos Pagar.me | **Boletos generados (30 días)** (Boletos generated (30 days)), **Pagados**, **Sin pagar**, **No generados** |
   | Pix Automático | **QR generados (30 días)** (QR codes generated (30 days)), **Meses pagados** (Months paid), **Sin pagar**, **No generados** |

3. **Find your process in the table.** Each row is a process: **ID**, **Segmento** (Segment) (or *"Segmento sin guardar"* (Unsaved segment) if you charged without saving the segment), **Estado** (Status), **Generados / personas** (Generated / people), **Fallidos** (Failed), **Monto** (Amount), **Vigencia** (Validity) (Pix) or **Vencimiento** (Due) (boletos), **Pasarela** (Gateway), **Creado por** (Created by) with the date, and **Archivo** (File).

4. **Check the status.** While it works, the process shows **Generando** (Generating) with its progress percentage. When it finishes it moves to **Completado** (Completed) or **Completado con errores** (Completed with errors) (see the **Process statuses** table). No need to reload: the screen refreshes every 10 seconds.

5. **Check the amount.** The **Monto** column says *"Por donante · por defecto R$ …"* (Per donor · default R$ …): each person pays their own amount if they have one, and the default amount is charged to those without one.

When it finishes you will see the file buttons in the **Archivo** column.

## How to download the file and send the charges

1. **Wait for the process to finish.** Until then, the **Archivo** (File) column says *"Disponible al terminar"* (Available when done).

2. **Download the file.** On the process row, click "CSV" or "Excel". You can also open the detail with "Ver detalle" (View detail) and click "Descargar CSV" (Download CSV) or "Descargar Excel" (Download Excel).

   <!-- captura pendiente: como-descargar-los-pix-de-un-segmento-02 — fila de un proceso Completado con los botones CSV y Excel en la columna Archivo (Trackers > Pix) -->

3. **Send each charge to its person.** The file has one row per person with their charge: the Pix copy-and-paste code (Pix), the digitable line and PDF (boletos) or the QR code (Pix Automático). Use it with your own sending tools, for example a WhatsApp list or an email.

> **Important:** the downloaded file carries each person's full CPF, because the sending tools need it. On screen the CPF is masked. Keep the file somewhere safe and share it only with whoever needs it.

> **Important:** in Pix Automático the QR code is valid for 72 hours. Send it as soon as possible so the person pays the first month and authorizes the monthly debit.

> **Pending confirmation:** whether Pagar.me also emails the boleto to the donor. In the meantime, send it yourself with the digitable line or PDF from the file.

## How to see the detail per person

1. **Open the detail.** On the process row, click "Ver detalle" (View detail). **Proceso #número** (Process #number) opens.

   <!-- captura pendiente: como-ver-el-detalle-de-un-proceso-de-pix-01 — detalle Proceso # de Pix con el filtro Todos / Generados / Pagados / No generados y la columna Pix copia e cola -->

2. **Filter.** Choose **Todos** (All), **Generados** (Generated), **Pagados** (Paid) or **No generados** (Not generated).

3. **Check each person.** The table shows **Persona** (Person), **CPF** (masked), **Estado** (Status) and, depending on the tracker:
   - **Pix:** **Pix copia e cola** (Pix copy and paste) (with the "Copiar" (Copy) button) and **Vence** (Expires).
   - **Boletos Pagar.me** (Pagar.me boletos): **Línea digitable** (Digitable line), **PDF** (with "Abrir PDF" (Open PDF)) and **Vence**.

     <!-- captura pendiente: como-ver-el-detalle-de-un-proceso-de-pix-03 — detalle de un proceso de Boletos Pagar.me con Línea digitable y Abrir PDF (Trackers > Boletos Pagar.me) -->

   - **Pix Automático:** the **Suscripción** (Subscription) created for each person.

     <!-- captura pendiente: como-ver-el-detalle-de-un-proceso-de-pix-04 — detalle de un proceso de Pix Automático con los estados Autorizado y Pagó el primer mes, sin autorizar (Trackers > Pix Automático) -->

   In Pix and boletos, the **Donación** (Donation) column links to the transaction.

4. **Copy a charge if you need to resend it to one person.** In Pix, click "Copiar" next to the code; in boletos, click "Abrir PDF".

5. **Check why someone has no charge.** Under **No generados**, the **Motivo** (Reason) column says why the person was skipped (see the **Common reasons** table).

---

## Process statuses

| Status | What it means | What you can do |
|---|---|---|
| **En cola** (Queued) | The process is waiting its turn | Wait |
| **Generando** (Generating) | AFRUS is creating the charges; you will see the percentage | Wait |
| **Completado** (Completed) | It finished and every possible charge was generated | Download the file |
| **Completado con errores** (Completed with errors) | It finished, but some charges failed | Download the file and check **No generados** in the detail |
| **Fallido** (Failed) | The process couldn't finish | Check the segment and generate it again; if it happens again, contact AFRUS support with the **ID** |

## Statuses per person

| Status | What it means |
|---|---|
| **Pendiente** (Pending) | The charge was generated and hasn't been paid yet |
| **Pagado** (Paid) | The person paid |
| **Vencido** (Expired) | The Pix or boleto expired without payment |
| **Fallido** (Failed) | The gateway couldn't generate the charge |
| **No generado** (Not generated) | The person was skipped (see the **Motivo**) |
| **Autorizado** (Authorized) | Pix Automático: the person authorized the monthly debit |
| **Pagó el primer mes, sin autorizar** (Month 1 paid, not authorized) | Pix Automático: they paid the first month but didn't authorize the monthly debit |

## Common reasons

| Reason | What to do |
|---|---|
| *"Sin CPF/CNPJ válido"* (No valid CPF/CNPJ), *"Sin email"* (No email), *"Sin dirección completa (CEP y calle)"* (No complete address (ZIP and street)), *"Sin nombre"* (No name) | Complete the person's data and charge again |
| *"Ya tiene un Pix vigente"* (Already has a valid Pix) / *"Ya tiene un boleto vigente"* (Already has a valid boleto) | Wait for it to expire or send them the charge they already have |
| *"Ya tiene una suscripción activa"* (Already has an active subscription) / *"Ya pagó un Pix este mes"* (Already paid a Pix this month) | Nothing: AFRUS avoids charging them twice |
| *"Sin monto propio ni monto por defecto"* (No amount of their own and no default) / *"Monto propio inválido o menor al mínimo"* (Their own amount is invalid or below the minimum) | Check the person's amount or the default amount |
| *"Donante eliminado o en cuarentena"* (Donor deleted or quarantined) | Check the person in **Personas** (People) |
| *"La pasarela no respondió"* (The gateway did not answer) / *"Rechazado por la pasarela"* (Refused by the gateway) | Try again later; if it happens again, contact AFRUS support |

## How often it updates

- **The screen refreshes by itself every 10 seconds.** You don't need to reload it.
- **The cards at the top** add up the last 30 days.
- **Generation runs in the background** and can take a few minutes. You can close the generation window: the process keeps running.

## Known limitations

- **AFRUS doesn't send the Pix or the Pix Automático QR codes to the donor.** You download the file and send them yourself.
- **Only charges generated from a segment appear.** A Pix or boleto created for a single person doesn't appear in these trackers.
- **Monthly boleto subscriptions created from a segment don't appear in these trackers.**
- **There is a maximum number of people per process.** If the segment is bigger, the generation window asks you to split it.

## Frequently asked questions

**Why don't I see these trackers in the menu?**
Because they only appear for organizations whose country is Brazil. If your organization is in Brazil and you don't see them, ask your CSM to turn them on.

**Why don't I see my Pix in Procesos en ejecucion (Running processes)?**
Because segment charges have their own tracker. **Trackers > Procesos en ejecucion** (Trackers > Running processes) only shows bulk actions such as tags or deletions.

**How is this different from Boleto Itaú?**
With Boleto Itaú, AFRUS prepares a remessa file and Itaú bank issues the boletos. With Boletos Pagar.me, the gateway issues each boleto and gives you its digitable line and PDF.

**Does the file contain personal data?**
Yes. It has each person's full CPF and charge. Handle it with care.

---

> **[Back to section index](./README.md)** · **[Back to main index](../README.md)**

*Last updated: 2026-12-21*
