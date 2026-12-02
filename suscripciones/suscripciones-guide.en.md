# Subscriptions guide

After reading this guide you will know what the Suscripciones (Subscriptions) module is, what it is for, and how to filter, download, modify, retry, pause, cancel or mark as fraud your organization's recurring donations, and how to generate a boleto for a month's charge.

*Module: Suscripciones · Menu: **Suscripciones** · Audience: fundraising, donor care and admin teams*

> **About the labels in this guide:** buttons, fields and menus are written exactly as they appear in the Spanish version of the console, with an English explanation where it helps.

---

## What Subscriptions is

**Suscripciones is the list of your organization's recurring donations.** Each row is one subscription, not each monthly charge: the charges for each month appear in **Transacciones** (Transactions) and in the history of the subscription's detail.

From here you can search and filter subscriptions, export them, mark them as fraud and open their detail to modify them, retry a failed charge, generate a boleto, pause them or cancel them.

## What it is for

- **Knowing how many subscriptions you have and their status.** The **Estado** (Status) column shows, for example, whether they are active, failed or cancelled.
- **Finding a donor's subscription.** Search by name, ID document, email, phone or ID.
- **Downloading a group of subscriptions.** Export the subscriptions you filtered to Excel to analyze or share them.
- **Changing the amount or the charge date.** Handle your donors' requests without them having to donate again.
- **Recovering a failed charge.** Retry the card charge or send a boleto for that month, without creating a new donation.
- **Pausing a donation.** When the donor asks to stop for a few months, instead of cancelling.
- **Cancelling a subscription.** When the donor asks for it.
- **Marking fraudulent subscriptions.** To remove them from your lists and reports.

## Before you start

- **Permissions.** To cancel or modify subscriptions you need permission to view and operate subscriptions. If you don't see the options, ask your organization's administrator for access.
- **The list updates when you open it or change a filter.** It does not refresh on its own while open.

---

# Step by step

## How to filter a group of subscriptions

1. **Open the module.** Go to **Suscripciones**.
   ![Subscription list with the date bar and the filter row](img/como-filtrar-un-grupo-de-suscripciones-01.webp)

2. **Choose the date range.** Use the date bar: **1W**, **4W**, **1Y**, **MTD**, **QTD**, **YTD**, **ALL** or **PERSONALIZADO** (Custom, with **DESDE** (From) and **HASTA** (To)). By default you see the current month (**MTD**).

   > **Important:** the range filters by the subscription's **creation date**, not by the charge date. If you are looking for an older subscription, widen the range (for example, **ALL**).

3. **Search for a donor (optional).** Click **Buscar por** (Search by), choose **Nombre** (Name), **Documento de identidad** (ID document), **Correo electrónico** (Email), **Teléfono** (Phone) or **ID de subscripcion** (Subscription ID), type the value and click "Buscar" (Search). The search runs within the chosen date range.

4. **Apply the table filters.** In the row with the funnel icon, choose a filter, select what you need and click "Aplicar" (Apply), or "Restablecer" (Reset) to clear it:
   - **Valor** (Amount): compares the amount, converted to your organization's currency, with **Mayor que** (Greater than), **Igual que** (Equal to) or **Menor que** (Less than).
   - **Estados** (Statuses)
   - **Pasarela de pago** (Payment gateway)
   - **Metodo de pago** (Payment method)
   - **Campaña** (Campaign)
   - **Widgets**
   - **Lapsed:** a toggle button; shows only subscriptions marked as lapsed.
   - **Reset:** clears all filters at once.

5. **Set how many rows you see.** In the pagination you can show 10, 25, 50 or 100 rows per page.

When you finish you will see the table and counter updated. The filters are saved in the page address, so you can copy it and share it with your team.

> **Important:** the list never shows subscriptions with the status **Fraude** (Fraud), **Reintentando** (Retrying) or **Expirada** (Expired). If you choose **Reintentando** or **Expirada** in the **Estados** filter, the result will be empty.

## How to download a group of subscriptions

1. **Filter the subscriptions.** Set the dates and filters as explained in "How to filter a group of subscriptions".

2. **Choose what to export.** "Exportar" (Export) is disabled until you select at least one row.
   - To export only some, tick their boxes.
   - To export everything filtered, tick the header box (selects the page) and then click **Seleccionar las N subscripciones de la base.** (Select the N subscriptions in the database). You will see *"Las N subscripciones de tu base estan seleccionadas"* (The N subscriptions in your database are selected).
   ![Message to select every subscription in the database](img/como-descargar-un-grupo-de-suscripciones-02.webp)

3. **Export.** Click "Acciones" (Actions) and choose **Exportar**.

4. **Confirm.** In the **Descargas** (Downloads) window, choose the **Tipo de archivo** (File type) and click "Confirmar" (Confirm). You will see *"El proceso de exportacion ha comenzado, ten en cuenta que puede demorar unos minutos en completarse."* (The export has started; it may take a few minutes to complete.)

5. **Download the file.** When it is ready, download it from **Data > Descargas**. Files can be downloaded for up to 7 days after they are generated.

When you finish you will have an Excel (.xlsx) file with one row per subscription. Monthly charges are not included in this file; for those, download from **Transacciones**.

> **Keep in mind:**
> - The file is always Excel (.xlsx), even if you choose CSV.
> - If you selected individual rows, only those rows are exported, without applying dates or filters.
> - If you export the whole database, the dates and the **Valor**, **Estados**, **Pasarela de pago**, **Metodo de pago**, **Campaña** and **Widgets** filters are applied. **Lapsed** and the search box are not; if you used the search box, the export may fail. For a reliable result, clear the search box before exporting the whole database.
> - If you don't choose any status, the file total may not match the table. To make them match, choose the statuses you want to export in **Estados**.

## How to change a subscription's charge date

1. **Open the subscription.** In **Suscripciones**, click the row's **ID**.
   ![Subscription detail with the Enviar Mensaje, Modificar and Cancelar Suscripción buttons](img/como-cambiar-la-fecha-de-cobro-01.webp)

2. **Click "Modificar" (Modify).** Depending on how the subscription's payment gateway is connected, one of these three windows opens:

   **If the window is called "Modificar fecha" (Change date)** — subscriptions charged by the AFRUS engine:
   - Choose an option:
     - **Fecha automática (recomendada)** (Automatic date, recommended): keeps the date AFRUS calculates.
     - **Fecha de creación de la suscripción** (Subscription creation date): charges on the same day of the month it was created (if that day is after the 28th, it uses the 28th).
     - **Fecha manual** (Manual date): in **Fecha de cobro** (Charge date), choose a day from 1 to 28.
   - If the chosen day is after today, the next charge is on that day this month; if it is today or earlier, on that day next month.
   - You can also change the amount.

   **If the window is called "Modificar Suscripción" (Modify subscription) and shows "Fecha actual de cobro:" (Current charge date)**:
   - In **Fecha** (Date), choose the new charge date (it must be after today) and, if you want, change the **Monto** (Amount).

   **If the window is called "Modificar Suscripción" without "Fecha actual de cobro:"**:
   - In **Fecha**, choose the new charge date (from tomorrow on) and, if you want, change the **Monto** (greater than 0).

3. **Save and confirm.** Click "Guardar" (Save) and then confirm ("Confirmar", "Confirmar modificación" or "Actualizar Suscripción", depending on the window).

When you finish you will see *"Suscripción actualizada correctamente."* or *"Suscripción actualizada exitosamente"* (Subscription updated successfully). If the subscription was **Activa** (Active), it stays **Activa**.

> **Keep in mind:**
> - In the **Modificar fecha** window, the confirmation message appears in English (*"Update subscription"*); this is expected.
> - Some gateways don't allow changes from AFRUS. In that case you will see *"Este gateway actualmente no soporta la actualización de suscripciones."* (This gateway does not currently support updating subscriptions.)
> - Subscriptions waiting for the payer's acceptance cannot be modified: you will see *"Acción no disponible"* (Action not available).
> - With the Recurrent Payments gateway there is no date field. The screen says: *"Los pagos recurrentes se realizan el primer día hábil de cada mes. Si el pago falla, se reintenta semanalmente hasta que sea exitoso."* (Recurring payments are made on the first business day of each month. If the payment fails, it is retried weekly until it succeeds.) In practice, the charge day depends on the day the donor paid and moves earlier over time, possibly until it reaches the first day of the month.

> **Can it be undone?** Yes. Click "Modificar" again and set the previous date or amount.

## How to retry a failed card charge

**Before you start:** manual retry is for card subscriptions charged by the AFRUS recurrence engine. The button is on the subscription's detail, not on the person's.

1. **Open the subscription.** In **Suscripciones**, click the row's **ID**. If this month's card charge was declined, you'll see a label such as *"Cobro de diciembre fallido"* (December charge failed) next to the status, and the orange **Reintentar cobro de [mes]** (Retry [month] charge) button.
   ![Detail of an active subscription with the Cobro de diciembre fallido label and the Reintentar cobro de diciembre button](img/como-reintentar-un-cobro-fallido-01.webp)

2. **Click "Reintentar cobro de [mes]".** The **Reintentar el cobro de [mes]** (Retry the [month] charge) window opens with the donor, amount, card, last decline reason and the month's failed attempts. This way you can check that you're retrying the right charge.

3. **Write the reason and confirm.** In **Motivo del reintento (obligatorio)** (Retry reason, required), explain why you're retrying (for example, *"the donor confirmed they now have funds"*). It's recorded with your user. Never type card details. Then click "Reintentar cobro" (Retry charge).
   ![Reintentar el cobro de diciembre window with the Motivo del reintento field and the Reintentar cobro button](img/como-reintentar-un-cobro-fallido-02.webp)

When you finish you'll see one of these results: **charge approved** (the month is paid), **charge declined** (with the gateway's reason; you can try again later), **being verified** or **in progress**. In the last two cases don't retry: check the subscription's **Historico** (History) in a few minutes.

> **Can it be undone?** No. If the charge is approved, the donor is charged. If you need to give the money back, refund it from **Transacciones** (see the Transactions guide).

> **Keep in mind:**
> - A new charge is created and the declined one stays as it was. If the new one is approved, the remaining automatic retries for that month are cancelled.
> - If the button is grey, it can't be retried right now. Hover over it to see why: for example, the month's charge is already paid, this month has no declined charge, the subscription isn't active, the gateway charges on its own, or a retry is already in progress or scheduled for today.
> - If your organization uses **Manual** mode (see "How often recurring donations are charged"), the engine doesn't retry charges.

## How to generate a boleto for a month's charge

Use it when a monthly donor wants to pay a pending or failed month with a boleto (Brazilian bank slip). The boleto becomes that month's charge, so it counts only once.

**Before you start:**
- The subscription must be **Activa** (Active).
- Your organization needs the Pagar.me v5 gateway active, and your user needs permission to operate bank transactions. If you don't see the option, ask your organization's administrator for access.
- The donor needs a registered CPF.
- It's only possible for the current month and the two previous ones, and only if that month isn't paid and doesn't already have a pending boleto.

1. **Open the subscription and find the charge.** In **Suscripciones**, click the row's **ID** and scroll down to the **Historico** (History) table. Find the month's charge, with status **Pendiente** (Pending) or **Rechazado** (Declined).

2. **Open the row menu.** Click the three dots at the start of the row and choose **Generar boleto** (Generate boleto). If you see the option to view the boleto instead, that month already has one: don't create another.
   ![Historico table with the row menu open and the Generar boleto option](img/como-generar-un-boleto-para-un-mes-01.webp)

3. **Check the details and send.** In the **Generar boleto para el cobro** (Generate boleto for the charge) window:
   - **Monto del boleto** (Boleto amount): starts with the subscription amount. If you change it, only this charge changes.
   - **Vencimiento** (Due date): by default, today + 3 days.
   - **Motivo (opcional)** (Reason, optional): for example, *"the donor asked to pay by boleto"*.
   - **Envío al donante** (Sending to the donor): shows the email it will go to and the autoresponder used.

   Click "Generar y enviar" (Generate and send).
   ![Generar boleto para el cobro window with amount, due date, reason, sending to the donor and the Generar y enviar button](img/como-generar-un-boleto-para-un-mes-02.webp)

When you finish, the donor receives the boleto by email through the **Boleto: envío del boleto** (Boleto: boleto delivery) autoresponder. The boleto becomes that month's charge: pending card retries are cancelled and the next monthly charge stays scheduled. No new donation is created.

> **Can it be undone?** Not from AFRUS. If the boleto isn't paid within 3 days after the due date, it's cancelled automatically and the month counts as failed.

> **Keep in mind:**
> - Boletos are generated one at a time; there's no bulk sending.
> - The boleto is only sent by email, not by WhatsApp.
> - You can edit the email text in **Interacciones > Autoresponders**, like any other autoresponder.

## How to pause a donation

Use it when the donor asks to stop donating for a few months without cancelling. The donation resumes on its own on the date shown.

1. **Open the subscription.** In **Suscripciones**, click the row's **ID**. On an active subscription you'll see the **Pausa de la donación** (Donation pause) section.

2. **Click "Pausar donación"** (Pause donation).
   ![Pausa de la donación section with the Pausar donación button](img/como-pausar-una-donacion-01.webp)

3. **Choose the months and confirm.** In the **Pausar donación** window, choose the **Meses de pausa** (Months to pause, 1 to 12). The window shows the date it will resume: *"Se reanudará automáticamente el …"* (It will resume automatically on …). Optionally write a **Motivo (opcional)** (Reason) and click "Pausar" (Pause).
   ![Pausar donación window with Meses de pausa, the resume date, the optional reason and the Pausar button](img/como-pausar-una-donacion-02.webp)

When you finish, the subscription is paused until the date shown. You can end the pause early from the same section.

> **Can it be undone?** Yes. You can end the pause early from the **Pausa de la donación** section.

> **Keep in mind:** paused months aren't charged, neither now nor later. When it resumes, the next charge follows the donation's frequency (monthly, quarterly, semi-annual or annual).

## How to cancel a subscription

**Before you start:** only subscriptions with the status **Activa** or **Fallido** (Failed) can be cancelled (with some gateways, also **Pendiente** (Pending) and **Revisión pendiente** (Pending review)). The button appears in any status, but in the others the cancellation gives an error.

1. **Open the subscription.** In **Suscripciones**, click the row's **ID**.

2. **Click "Cancelar Suscripción" (Cancel subscription).** It is the red text in the detail.
   ![Cancelar Suscripción button in the subscription detail](img/como-cancelar-una-suscripcion-02.webp)

3. **Confirm.** In the window *"¿Estás seguro de que deseas cancelar tu suscripción?"* (Are you sure you want to cancel your subscription?), click "Confirmar" (or "Cerrar" (Close) to leave without cancelling).

When you finish you will see *"La suscripción se ha cancelado correctamente"* (The subscription was cancelled successfully). The subscription changes to **Cancelada** (Cancelled) and the pending charges AFRUS had scheduled are deleted. Cancellation is immediate; there is no option to cancel at the end of the period.

> **Can it be undone?** No. There is no button to reactivate the subscription: as the window warns, it *"no podrá ser reactivada automáticamente"* (cannot be reactivated automatically). If the donor wants to come back, they will need to create a new recurring donation.

> **If something goes wrong:**
> - If you see *"Error al cancelar la suscripción"* (Error cancelling the subscription), check the status. Depending on how your organization is connected, some gateways also don't allow cancelling from AFRUS.
> - If nothing happens when you click "Confirmar" and no message appears, the subscription was not cancelled.
>
> In both cases, contact AFRUS support with the subscription ID.

> **Keep in mind:** although the window says the donor will be notified, the notice depends on the donor's issuing bank, which is the one that can inform them of the reversal. That's why it's best for your organization to let the donor know.

## How to mark a subscription as fraud

> **Important:** marking as fraud does three things at once: the subscription changes to **Fraude**, disappears from the **Suscripciones** list and **the associated donor is deleted from your Personas (People) database**. It cannot be undone.

**Before you start:** marking as fraud only changes the status inside AFRUS; it cancels nothing at the payment gateway. If the gateway charges on its own (for example Stripe), **cancel the subscription first** (see "How to cancel a subscription") so charges stop.

1. **Select the subscriptions.** In **Suscripciones**, tick the box of each one. With none selected, the "Acciones" options are disabled.

2. **Choose the action.** Click "Acciones" and choose **Marcar como Fraude** (Mark as fraud).
   ![Acciones menu with the Marcar como Fraude option](img/como-marcar-como-fraude-una-suscripcion-02.webp)

3. **Confirm.** In the **Marcar como fraude** window, click "Confirmar". The window mentions "transacción(es)" (transactions): this is expected, it applies to the subscriptions you selected.

When you finish you will see *"Transacciones marcadas como fraude"* (Transactions marked as fraud) and the table reloads without those subscriptions.

> **Can it be undone?** No. The screen warns about it and there is no button to revert it.

> **Keep in mind:** if you used **Seleccionar las N subscripciones de la base**, only the rows on the current page are marked, even if the message mentions more. Mark subscriptions page by page.

---

## How often recurring donations are charged

It depends on each subscription's payment gateway:

| Case | Who decides the date | What we know |
|---|---|---|
| Gateways that charge on their own (Stripe, PayU, Pagar.me) | The gateway | The gateway decides when to charge, not AFRUS |
| Recurrent Payments | The gateway | The charge day depends on the day the donor paid and moves earlier over time, possibly until it reaches the first day of the month |
| Subscriptions charged by the AFRUS engine | AFRUS | You can choose the charge day with "Modificar" (see "How to change a subscription's charge date") |

In addition, in **Configuración > Pagos > Servicio de recurrencia** (Settings > Payments > Recurrence service; screen **Configuración del Motor de Recurrencia**) your organization chooses the **Modo mejorado** (Enhanced mode: Standard, Charities or Manual) and the **Modo de reintento** (Retry mode). The screen says: *"Los cambios se aplicarán a los próximos ciclos de cobro."* (Changes will apply to the next billing cycles.) In **Manual** mode the engine doesn't create or retry charges: someone in your organization creates each month's charge. More details in the Recurrence service guide.

**Frequencies.** The frequency is no longer set in the Recurrence service: each subscription is charged with the frequency the donor chose on the form (monthly, quarterly, semi-annual or annual). Quarterly, semi-annual and annual donations are charged on the same day every 3, 6 or 12 months; if that day doesn't exist in the month, the last day of the month is used. If a charge fails, the retries stay within that cycle.

> **Retries and cancellation:**
> - **Recurrent Payments:** 7 to 10 charge attempts are made each month, and the donation is charged monthly, with no limit, until your organization cancels the subscription.
> - **Credit cards:** by default, 3 retries are made over 12 consecutive months before the subscription is cancelled. You can adjust the retries in **Configuración > Pagos > Servicio de recurrencia** (Settings > Payments > Recurrence service).

## Subscription statuses

| Status (**Estado** column) | Note | Shown in the list? |
|---|---|---|
| **Activa** (Active) | | Yes |
| **Pendiente** (Pending) | Any status the screen doesn't recognize is also shown this way | Yes |
| **Fallido** (Failed) | | Yes |
| **Cancelada** (Cancelled) | | Yes |
| **PRENOTIFICATION_OK** (in the filter, **Prenotificada**) | Waiting for the payer's acceptance; cannot be modified | Yes |
| **Pendiente de confirmación** (Pending confirmation) | | Yes |
| **Rechazada** (Rejected) | | Yes |
| **Revisión pendiente** (Pending review) | Payer details need correcting (see below) | Yes |
| **TRIALING** (in the filter, **Reintentando**) | | No |
| **LAPSED** (in the filter, **Expirada**) | Expired or lapsed | No |
| **Fraude** (Fraud) | Marked as fraud | No |

**Revisión pendiente:** a pencil appears next to the status. Click it, fill in **Número de documento** (Document number), **Tipo de documento** (Document type), **Número de cuenta** (Account number), **Banco** (Bank), **Tipo de cuenta** (Account type) and **Monto** (Amount) in **Editar datos del pagador** (Edit payer details), and click "Guardar y reenviar" (Save and resend). You will see *"Datos del pagador actualizados y reenvío iniciado"* (Payer details updated and resend started).

## Frequently asked questions

**Why can't I find a subscription I know exists?**
Check the date range: it filters by the subscription's creation date. Try **ALL**. Also remember that subscriptions in **Fraude**, **Reintentando** or **Expirada** don't appear in the list.

**Where do I see each month's charges?**
In **Transacciones**, or in the history of the subscription's detail.

**Can I cancel at the end of the period?**
No. Cancelling from AFRUS is always immediate.

**Can I reactivate a cancelled subscription?**
No. The donor will need to create a new recurring donation. If the donor only wants to stop for a few months, pause the donation instead (see "How to pause a donation").

**Why don't I see the button to retry a charge?**
It's on the subscription's detail, not on the person's. If it's grey, hover over it to see why.

**Can I send boletos to several donors at once?**
No. Each boleto is generated from its own subscription.

**How do I know if a month already has a boleto?**
In the **Historico** row menu, instead of **Generar boleto** you'll see the option to view the boleto. Don't create another.

---

> **[Back to section index](./README.md)** · **[Back to main index](../README.md)**

*Last updated: 2026-12-02*
