# Subscriptions guide

After reading this guide you will know what the Suscripciones (Subscriptions) module is, what it is for, and how to filter, download, modify, retry, pause, cancel or mark as fraud your organization's recurring donations. You will also know how to send or copy the link for the donor to update their card, change the payment method, generate a boleto or send a payment link for a month's charge, set special amounts, charge the month in manual mode, see a subscription's history, and read the module's indicators and reports.

*Module: Suscripciones · Menu: **Suscripciones** · Audience: fundraising, donor care and admin teams*

> **About the labels in this guide:** buttons, fields and menus are written exactly as they appear in the Spanish version of the console, with the label of the English console in parentheses where it helps.

---

## What Subscriptions is

**Suscripciones is the list of your organization's recurring donations.** Each row is one subscription, not each monthly charge: the charges for each month appear in **Transacciones** (Transactions) and in the **Historico** table of the subscription's detail.

From here you can search and filter subscriptions, export them, mark them as fraud and open their detail to modify them, retry a failed charge, ask the donor for a new card, change the payment method, generate a boleto, pause them or cancel them. Above the list you have the period's indicators and the **Informe de suscripciones** (Subscription report), **Recuperación** (Recovery) and **KPIs de donantes mensuales** (Sustainer KPIs) buttons, to follow how your recurring donor program is doing.

## What it is for

- **Knowing how many subscriptions you have and their status.** The indicators and the **Estado** (Status) column show, for example, whether they are active, rejected, cancelled or in churn.
- **Finding a donor's subscription.** Search by name, ID document, email, phone or ID.
- **Downloading a group of subscriptions.** Export the subscriptions you filtered to Excel to analyze or share them.
- **Changing the amount or the charge date.** Handle your donors' requests without them having to donate again, also for a single charge with a special amount.
- **Recovering a failed charge.** Retry the card charge, or send a boleto or a payment link for that month, without creating a new donation.
- **Updating the donor's card without asking for their details.** Send them a secure link, or copy it and send it yourself by WhatsApp.
- **Changing the payment method.** Move a subscription to card, boleto or Pix Automático without cancelling it.
- **Seeing everything that happened to a subscription.** The **Historial** (History) gathers charges, retries, changes and sends.
- **Measuring and anticipating.** Measure how much you recover from failed charges, spot subscriptions at risk of churn and compare your monthly donors' retention.
- **Pausing a donation.** When the donor asks to stop for a few months, instead of cancelling.
- **Cancelling a subscription.** When the donor asks for it.
- **Marking fraudulent subscriptions.** To remove them from your lists and reports.

## Before you start

- **Permissions.** To cancel or modify subscriptions you need permission to view and operate subscriptions. Some options, such as **Copiar enlace de tarjeta** (Copy card link), **Cambiar forma de pago** (Change payment method) and **Montos especiales** (Special amounts), only appear for roles with permission to operate subscriptions. If you don't see the options, ask your organization's administrator for access.
- **Subscriptions charged by the AFRUS engine.** Several options in the detail (retry, special amount, payment link, recurring mode) only work on subscriptions charged by the AFRUS recurrence engine, not on those of gateways that charge on their own.
- **The list updates when you open it or change a filter.** It does not refresh on its own while open.

---

# Step by step

## How to filter a group of subscriptions

1. **Open the module.** Go to **Suscripciones**.
   ![Subscription list with the date bar and the filter row](img/como-filtrar-un-grupo-de-suscripciones-01.webp)
   <!-- captura desactualizada: la lista ahora muestra los botones Informe de suscripciones, Recuperación y KPIs de donantes mensuales, los bloques de indicadores y la columna Riesgo -->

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
   - **Nivel de riesgo** (Risk level): **Alto** (High), **Medio** (Medium) or **Bajo** (Low) (see "How to use churn risk").
   - **Motivo de riesgo** (Risk reason): for example, **Cobros fallidos** (Failed charges) or **Tarjeta por vencer** (Card expiring).
   - **Lapsed:** a toggle button; shows only active subscriptions with at least one unpaid instalment (a month's charge failed and its retries ran out). They still count as active.
   - **Reset:** clears all filters at once.

5. **Set how many rows you see.** In the pagination you can show 10, 25, 50 or 100 rows per page.

When you finish you will see the table and counter updated. The filters are saved in the page address, so you can copy it and share it with your team.

> **Keep in mind:**
> - The **Nivel de riesgo** and **Motivo de riesgo** filters only appear once your organization has risk scores calculated.
> - The list doesn't show subscriptions marked as **Fraude** (Fraud).

> **Pending confirmation:** whether the list shows subscriptions with the status **Suspendida** (Suspended), **Expirada** (Lapsed) and **Churn**. If you can't find one, look for it in the **Informe de suscripciones** (cards **Suspendidas** and **En churn**).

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
   - If the subscription is charged by the AFRUS engine, below **Fecha** you will see: *"El donante será cobrado este día todos los meses. Si el mes no tiene ese día, se cobra el último día del mes."* (The donor will be charged on this day every month. If a month does not have that day, the charge is made on its last day.) The day you choose becomes the charge day for every month, not just the next charge.
   - If you only change the amount, the charge date does not change.
   <!-- captura pendiente: como-cambiar-la-fecha-de-cobro-de-una-suscripcion-02 — ventana Modificar Suscripción de una suscripción del motor con el texto "El donante será cobrado este día todos los meses…" bajo Fecha -->

3. **Save and confirm.** Click "Guardar" (Save) and then confirm ("Confirmar", "Confirmar modificación" or "Actualizar Suscripción", depending on the window).

When you finish you will see *"Suscripción actualizada correctamente."* or *"Suscripción actualizada exitosamente"* (Subscription updated successfully). If the subscription was **Activa** (Active), it stays **Activa**.

> **Keep in mind:**
> - In the **Modificar fecha** window, the confirmation message appears in English (*"Update subscription"*); this is expected.
> - Some gateways don't allow changes from AFRUS. In that case you will see *"Este gateway actualmente no soporta la actualización de suscripciones."* (This gateway does not currently support updating subscriptions.) or *"Esta pasarela no permite cambiar el día de cobro."* (This gateway does not allow changing the charge day.)
> - Subscriptions waiting for the payer's acceptance cannot be modified: you will see *"Acción no disponible"* (Action not available).
> - On subscriptions charged by the AFRUS engine you may see these messages: the chosen date is not valid (pick a date from tomorrow on), the subscription is not active, the subscription is in manual mode and has no automatic charges, there is already an approved charge that month (pick a date next month), or the charge is being processed (try later). If the message says the subscription has more than one pending charge, contact AFRUS support with the subscription ID.
> - With the Recurrent Payments gateway there is no date field. The screen says: *"Los pagos recurrentes se realizan el primer día hábil de cada mes. Si el pago falla, se reintenta semanalmente hasta que sea exitoso."* (Recurring payments are made on the first business day of each month. If the payment fails, it is retried weekly until it succeeds.) In practice, the charge day depends on the day the donor paid and moves earlier over time, possibly until it reaches the first day of the month.
> - To change the amount of **one single** charge without touching the usual amount, use "Monto del próximo cobro" (Next charge amount) — see the next section.

> **Can it be undone?** Yes. Click "Modificar" again and set the previous date or amount.

## How to set a special amount for one charge

Use it when a donor asks to pay a different amount for just one month (for example, double in December). After that charge, the usual amount returns.

**Before you start:** only for subscriptions charged by the AFRUS engine that are not in manual mode.

1. **Open the subscription.** In **Suscripciones**, click the row's **ID**.

2. **Click "Monto del próximo cobro" (Next charge amount).** The **Monto especial para un cobro** (Special amount for one charge) window opens. It explains that it changes the amount of a single charge; after that charge and its retries, the usual amount returns, and if that cycle ends unpaid, the special amount is dropped.
   <!-- captura pendiente: como-fijar-un-monto-especial-para-un-cobro-01 — ventana Monto especial para un cobro con Monto y ¿Qué cobro? -->

3. **Type the amount and choose the charge.** In **Monto** (Amount), type the special amount. In **¿Qué cobro?** (Which charge?), choose:
   - **El cobro de este mes** (This month's charge): only if this month's charge has not started yet.
   - **El cobro del próximo mes** (Next month's charge): if this month's charge is still pending or being retried, it is not touched and the amount applies to the charge after it.

4. **Save.** Click "Guardar" (Save).

When you finish you will see a message confirming the date and amount of the charge, and the detail shows the **Monto especial:** (Special amount) label with the amount.

> **Can it be undone?** Yes, as long as it hasn't been charged. Click "Monto del próximo cobro" again and, in **Monto especial vigente** (Special amount set), click "Quitar" (Remove). You will see *"Monto especial quitado."* (Special amount removed.)

> **Keep in mind:** to change the amount of every following charge, use "Modificar" (see "How to change a subscription's charge date").

## How to upload special amounts from a file

Use it to set the amount of one charge on many subscriptions at once, for example after an upgrade campaign.

**Before you start:**
- You need permission to operate subscriptions. If you don't see the button, ask your organization's administrator for access.
- Prepare a CSV or Excel (.xlsx) file of up to 5,000 rows and 5 MB, with one column holding the subscription ID and another holding the amount. Other columns don't matter.

1. **Open the upload.** In **Suscripciones**, click "Montos especiales" (Special amounts), next to "Acciones" and "Ver Procesos". The **Montos especiales para el próximo cobro** (Special amounts for the next charge) screen opens.
   <!-- captura pendiente: como-cargar-montos-especiales-desde-un-archivo-01 — pantalla Montos especiales para el próximo cobro con el campo del archivo y la elección de columnas -->

2. **Upload the file.** In **Archivo CSV o Excel (.xlsx)** (CSV or Excel (.xlsx) file), choose your file and click "Leer archivo" (Read file). You will see the first rows of the file.

3. **Choose the columns.** In **Columna del ID de suscripción** (Subscription ID column) and **Columna del monto** (Amount column), choose the right columns of your file.

4. **Validate.** Click "Validar" (Validate). AFRUS tells you how many rows are valid and how many have errors; the rows under **Filas con errores (no se aplican)** (Rows with errors, they are not applied) show the reason.

5. **Apply.** Click "Aplicar N filas válidas" (Apply N valid rows). When it finishes you will see how many amounts were applied to an already scheduled charge and how many are waiting for the next charge.

6. **Download the report (optional).** Click "Descargar reporte" (Download report) to keep the row-by-row result.

When you finish, **Montos especiales vigentes** (Special amounts in force) lists the amounts waiting for their charge.

> **Can it be undone?** Yes, as long as they haven't been charged: in **Montos especiales vigentes**, click "Quitar" (Remove) on the row you want to cancel.

## How to retry a failed card charge

**Before you start:** manual retry is for card subscriptions charged by the AFRUS recurrence engine. The button is on the subscription's detail, not on the person's.

1. **Open the subscription.** In **Suscripciones**, click the row's **ID**. If this month's card charge was declined, you'll see a label such as *"Cobro de diciembre fallido"* (December charge failed) next to the status, and the orange **Reintentar cobro de [mes]** (Retry [month] charge) button.
   ![Detail of an active subscription with the Cobro de diciembre fallido label and the Reintentar cobro de diciembre button](img/como-reintentar-un-cobro-fallido-01.webp)

2. **Click "Reintentar cobro de [mes]".** The **Reintentar el cobro de [mes]** (Retry the [month] charge) window opens with the donor, amount, card, last decline reason and the month's failed attempts. This way you can check that you're retrying the right charge.

3. **Write the reason and confirm.** In **Motivo del reintento (obligatorio)** (Retry reason, required), explain why you're retrying (for example, *"the donor confirmed they now have funds"*). It's recorded with your user. Never type card details. Then click "Reintentar cobro" (Retry charge).
   ![Reintentar el cobro de diciembre window with the Motivo del reintento field and the Reintentar cobro button](img/como-reintentar-un-cobro-fallido-02.webp)

When you finish you'll see one of these results: **charge approved** (the month is paid), **charge declined** (with the gateway's reason; you can try again later), **being verified** or **in progress**. In the last two cases don't retry: check the subscription's **Historico** or **Historial** in a few minutes.

> **Can it be undone?** No. If the charge is approved, the donor is charged. If you need to give the money back, refund it from **Transacciones** (see the Transactions guide).

> **Keep in mind:**
> - A new charge is created and the declined one stays as it was. If the new one is approved, the remaining automatic retries for that month are cancelled.
> - If the button is grey, it can't be retried right now. Hover over it to see why, for example: the month's charge is already paid, this month has no declined charge, the subscription isn't active, AFRUS doesn't charge this subscription, a manual retry is already in progress this month, an automatic retry is already scheduled for today, or AFRUS is still confirming with the gateway whether the previous retry went through (don't retry).
> - If the card no longer works (expired, blocked or replaced), ask the donor for a new card with "Enviar enlace de tarjeta" (Send card link) — see the next section.
> - If your organization uses **Manual** mode (see "How often recurring donations are charged"), the engine doesn't retry charges.

## How to send the donor the link to update their card

Use it when the donor's card was declined, expired, or the donor wants to use another one. The donor registers the new card on a secure link: your team never sees or types their details.

**Before you start:**
- The subscription must be **Activa** (Active) or in **Churn**, and paid by card.
- The link is sent only by email, so the donor needs a valid email address.

1. **Open the subscription.** In **Suscripciones**, click the row's **ID**.

2. **Click "Enviar enlace de tarjeta" (Send card link).** It's among the detail's buttons.
   <!-- captura pendiente: como-enviar-el-enlace-para-actualizar-la-tarjeta-01 — detalle de una suscripción activa con tarjeta y el botón Enviar enlace de tarjeta -->

3. **Choose the sender.** In the **¿Enviar enlace de tarjeta?** (Send card link?) window, in **Enviar desde** (Send from), choose the email address it will be sent from. These are the same authorized senders your organization uses for blasts.
   <!-- captura pendiente: como-enviar-el-enlace-para-actualizar-la-tarjeta-02 — ventana ¿Enviar enlace de tarjeta? con el mensaje y el campo Enviar desde -->

4. **Read the message and confirm.** The window reminds you that the link is good for one card update, expires in 72 hours, lets the donor retry up to 5 times if the card is declined, and cancels any earlier link. Click "Confirmar" (Confirm).

5. **Check the result.** You will see **Enlace de tarjeta enviado** (Card link sent) with one line per channel (for example, *"Correo electrónico: enviado"* — Email: sent). If the email couldn't go out, you will see **No se pudo enviar el enlace por ningún canal** (The link could not be sent on any channel) and the reason (for example, the donor has no email or unsubscribed from emails).
   <!-- captura pendiente: como-enviar-el-enlace-para-actualizar-la-tarjeta-03 — resultado Enlace de tarjeta enviado con la línea Correo electrónico: enviado -->

When you finish, the donor receives the email with the link. Once they register the card, the subscription keeps being charged on the new one. You can follow each step in the subscription's **Historial**: *"Enlace de tarjeta enviado al donante"* (Card link sent to the donor), *"El donante actualizó la tarjeta"* (Donor updated the card) or *"Intento de tarjeta fallido (rechazada o error)"* (Card attempt failed).

> **Keep in mind:**
> - If the subscription is in **Churn**, the donor registering a new card is the way to recover it: subscriptions in churn only come back if the donor changes their payment method.
> - You can design the text of this email (and of the card confirmation) in each language in **Configuración > Organización > Correos de servicio** (Settings > Organization > Service emails). See the [Service emails guide](../configuracion/correos-de-servicio-guide.en.md).
> - If you see *"El enlace se envió, pero no se pudo registrar el envío. No envíes otro…"* (The link was sent, but its delivery could not be recorded. Do not send another one), don't resend it: the donor already has the link.
> - If you see that card update is not available yet for this payment gateway, or that card update links are not configured yet, contact AFRUS support.
> - The message *"Solo las suscripciones activas con tarjeta pueden recibir un enlace de tarjeta"* (Only active card subscriptions can receive a card link) also applies to subscriptions in **Churn**, even though it doesn't mention them.

## How to copy the card link and send it yourself (for example, by WhatsApp)

Use it when you'd rather send the link through another channel, such as WhatsApp, instead of AFRUS sending it by email.

**Before you start:** you need permission to operate subscriptions. If you don't see the **Copiar enlace de tarjeta** (Copy card link) button, ask your organization's administrator for access.

1. **Open the subscription.** In **Suscripciones**, click the row's **ID**.

2. **Click "Copiar enlace de tarjeta" (Copy card link).**

3. **Read the notice and confirm.** In the **¿Crear un enlace de tarjeta para copiar?** (Create a card link to copy?) window, AFRUS explains that it will create the link and not send it: you copy it and share it. It expires in 72 hours. Click "Confirmar" (Confirm).
   <!-- captura pendiente: como-copiar-el-enlace-de-tarjeta-01 — ventana ¿Crear un enlace de tarjeta para copiar? con el aviso y Confirmar -->

4. **Copy it or open WhatsApp.** In the **Enlace de tarjeta listo** (Card link ready) window, click "Copiar enlace" (Copy link) or "Abrir en WhatsApp" (Open in WhatsApp). "Abrir en WhatsApp" opens WhatsApp with a ready-made message for the donor; you choose the chat.
   <!-- captura pendiente: como-copiar-el-enlace-de-tarjeta-02 — ventana Enlace de tarjeta listo con Copiar enlace y Abrir en WhatsApp -->

5. **Close only after you've sent it.** The window warns: *"Este enlace se muestra una sola vez. Cópialo ahora: al cerrar esta ventana tendrás que crear uno nuevo."* (This link is shown only once. Copy it now: once you close this window you will have to create a new one.)

When you finish, the **Historial** shows *"Enlace de tarjeta creado para copiar (no enviado)"* (Card link created to copy, not sent).

> **Important:** creating a new link cancels the previous one, even one you already sent by email. If the donor already has a valid link, don't create another.

## How to change a subscription's payment method

Use it when the donor wants to pay their recurring donation another way: by credit card, boleto or Pix Automático. The subscription stays the same: it isn't cancelled or turned into another donation, and the charge day doesn't change.

> **Important:** this feature may not be active for your organization. If you don't see the "Cambiar forma de pago" (Change payment method) button, ask your CSM to activate it.

**Before you start:**
- You need permission to operate subscriptions.
- **Boleto** and **Pix Automático** are Brazilian payment methods: they require the gateway configured for that payment method and a registered CPF for the donor.
- To change to card or Pix, the donor needs an email or phone to receive the link.

1. **Open the subscription.** In **Suscripciones**, click the row's **ID**.

2. **Click "Cambiar forma de pago" (Change payment method).** If the button is grey, hover over it to see why: for example, *"Por ahora no hay otra forma de pago disponible para esta suscripción."* (There is no other payment method available for this subscription yet.) or that a charge is being processed today.

3. **Choose the new payment method.** In **Nueva forma de pago** (New payment method), choose **Tarjeta de crédito** (Credit card), **Boleto** or **Pix Automático**. The current method is marked **· actual** (· current). Options that can't be used show the reason (for example, the donor has no registered CPF, or Pix Automático is not available for subscriptions billed on the 29th, 30th or 31st). Click "Continuar" (Continue).
   <!-- captura pendiente: como-cambiar-la-forma-de-pago-de-una-suscripcion-01 — ventana Cambiar forma de pago con Nueva forma de pago (Tarjeta de crédito, Boleto, Pix Automático) y la actual marcada -->

4. **Read the confirmation and confirm.** Depending on what you chose:
   - **Tarjeta de crédito:** for safety, your team never types card data. AFRUS sends the donor a secure link by email to register it; it is valid for 72 hours and can be used only once. Click "Enviar enlace al donante" (Send link to donor).
   - **Boleto:** the change applies right away; the card stops being charged and each month your team generates the boleto for each open charge (see "How to generate a boleto for a month's charge"). Click "Cambiar a boleto" (Change to boleto). You will see *"Forma de pago cambiada a Boleto."* (Payment method changed to Boleto.)
   - **Pix Automático:** AFRUS sends the donor the authorization request, valid for 72 hours; the donor authorizes it in their bank's app. Click "Enviar solicitud de autorización" (Send authorization request).

   To pick another option, click "Volver" (Back).
   <!-- captura pendiente: como-cambiar-la-forma-de-pago-de-una-suscripcion-02 — confirmación del cambio a Tarjeta de crédito con el botón Enviar enlace al donante -->

5. **Follow the change.** For card and Pix, the change only happens when the donor finishes. Until then, charges continue on the current method. In the **Método de pago** (Payment method) section of the detail you will see *"Cambio a [forma de pago] pendiente · enviado … · expira …"* (Change to [method] pending · sent … · expires …) with the "Reenviar" (Resend) and "Cancelar cambio" (Cancel change) buttons.
   <!-- captura pendiente: como-cambiar-la-forma-de-pago-de-una-suscripcion-03 — sección Método de pago con el aviso de cambio pendiente y los botones Reenviar y Cancelar cambio -->

When you finish, the subscription's **Historial** records each step: *"Cambio de forma de pago solicitado"* (Payment method change requested), *"Forma de pago cambiada"* (Payment method changed), or if the donor doesn't finish, *"Cambio de forma de pago expirado"* (Payment method change expired).

> **Can it be undone?**
> - **Card and Pix:** yes, while the change is pending: click "Cancelar cambio". Once the notice says *"Cambio a … en curso · se está aplicando y ya no se puede cancelar"* (Change to … in progress · being applied, it can no longer be cancelled), it can't be cancelled: wait for it to finish.
> - **Boleto:** it applies instantly. To go back, make a new payment method change.

> **Keep in mind:**
> - "Reenviar" has a limit: if you resend too often you'll be asked to wait a few minutes, and if you reach the maximum, you'll have to cancel the change and start another.
> - With Pix Automático the charge day doesn't change. If the donor later wants another day, they have to cancel and authorize again on the new date (Central Bank rule).

## How to generate a boleto for a month's charge

Use it when a monthly donor wants to pay a pending or failed month with a boleto (Brazilian bank slip). The boleto becomes that month's charge, so it counts only once.

**Before you start:**
- The subscription must be **Activa** (Active).
- Your organization needs the Pagar.me v5 gateway active, and your user needs permission to operate bank transactions. If you don't see the option, ask your organization's administrator for access.
- The donor needs a registered CPF.
- It's only possible for the current month and the two previous ones, and only if that month isn't paid and doesn't already have a pending boleto.

1. **Open the subscription and find the charge.** In **Suscripciones**, click the row's **ID** and scroll down to the **Historico** (History) table. Find the month's charge, with status **Pendiente** (Pending) or **Rechazado** (Rejected).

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

## How to send a payment link for the month's charge

Use it when a donor wants to pay the month another way (for example, another card or Pix) without changing their subscription's payment method. The donor gets an email with a single-use link to pay this month's charge with any method the form accepts.

> **Important:** this feature may not be active for your organization. If you don't see the "Enviar link de pago" (Send payment link) button, ask your CSM to activate it.

**Before you start:**
- Only for **Activa** (Active) subscriptions charged by the AFRUS recurrence engine.
- You need at least one active widget with the **Objetivo** (Goal) **Pago de cuota de suscripción** (Subscription installment payment), in **Fundraising > Widgets**. Without it, the button is grey with a notice that no active form has that goal.

1. **Open the subscription.** In **Suscripciones**, click the row's **ID**.

2. **Click "Enviar link de pago" (Send payment link).** If it's grey, hover over it to see why: for example, the month is already paid or already has a pending boleto.

3. **Check the amount and the form.** In the **Enviar un link de pago para [mes]** (Send a payment link for [month]) window:
   - **Monto** (Amount): by default, the subscription's amount. If you change it, the donor pays that amount for this month only.
   - **Formulario** (Form): choose the form with the **Pago de cuota de suscripción** goal.
   <!-- captura pendiente: como-enviar-un-link-de-pago-del-mes-01 — ventana Enviar un link de pago para [mes] con Monto, Formulario y Enviar por email -->

4. **Send.** Click "Enviar por email" (Send by email).

When you finish you will see **Link de pago enviado** (Payment link sent) with the amount, the month and the expiry date. The link expires when the month ends and doesn't change the subscription's payment method. The **Historial** shows *"Link de pago enviado"* (Payment link sent).

> **Keep in mind:**
> - If an earlier link of this subscription was not used, it stops working.
> - If you see **No se pudo enviar el link** (The link could not be sent), the email didn't go out on any channel and the link was cancelled. Check the donor's email and send it again.

## How to charge a subscription's month in manual mode

In **Manual** mode the AFRUS engine doesn't create or retry charges: someone in your organization makes each month's charge. If nobody does, the month isn't charged. You can use manual mode for the whole organization (in **Configuración > Pagos > Servicio de recurrencia**) or for a single subscription.

**Part 1 — See or change a subscription's mode**

1. **Open the subscription.** In **Suscripciones**, click the row's **ID**.

2. **Go to "Modo de recurrencia" (Recurring mode).** In the detail's side menu, choose **Modo de recurrencia**. You will see the **Modo en uso** (Mode in use), with where it comes from (*Definido en esta suscripción* — Set on this subscription, *Definido por la pasarela de pago* — Set by the payment gateway, *De la organización* — From the organization, or *Modo por defecto* — Default mode), and the **Modo de la organización** (Organization's mode).
   <!-- captura pendiente: como-cobrar-el-mes-en-modo-manual-01 — sección Modo de recurrencia con Modo en uso, Modo de la organización y Modo de esta suscripción -->

3. **Change the mode (optional).** In **Modo de esta suscripción** (Mode for this subscription), choose **Manual**, **Standard** or **Charities** so this subscription uses a different mode from the organization's, or **Modo de la organización** to return it to the general mode. Click "Guardar modo" (Save mode). You will see *"Modo de recurrencia guardado."* (Recurring mode saved.)

**Part 2 — Charge the month**

4. **Click "Cobrar este mes" (Charge this month).** If the mode in use is **Manual**, the same section shows the mode's explanation and the "Cobrar este mes" button.

5. **Check the amount and charge.** The **Cobrar este mes** window says: *"El cobro de este mes se hará ahora con el método de pago guardado en la suscripción."* (This month's charge will be made now with the payment method stored on the subscription.) **Monto** (Amount) shows the subscription's amount by default. Click "Cobrar" (Charge).
   <!-- captura pendiente: como-cobrar-el-mes-en-modo-manual-02 — ventana Cobrar este mes con el campo Monto y el botón Cobrar -->

6. **Wait for the result without closing the window.** You will see *"Cobrando… Puede tardar hasta un minuto. No cierres esta ventana."* (Charging… This can take up to a minute. Do not close this window.)

When you finish you will see whether the charge was **approved**, **declined** (with the reason and code) or **is being processed**. If you see that the gateway did not confirm the charge, don't charge again until the subscription's **Historial** shows its result.

> **Can it be undone?** No. If the charge is approved, the donor is charged. If you need to give the money back, refund it from **Transacciones**.

> **Keep in mind:**
> - If you see *"Este cobro ya se había solicitado: no se cobró nada nuevo."* (This charge had already been requested: nothing new was charged.), AFRUS prevented a double charge.
> - This section is for subscriptions charged by the AFRUS engine.
> - More details on manual mode in the [Recurrence service guide](../configuracion/servicio-de-recurrencia-guide.en.md).

## How to pause a donation

Use it when the donor asks to stop donating for a few months without cancelling. The donation resumes on its own on the date shown.

1. **Open the subscription.** In **Suscripciones**, click the row's **ID**. On an active subscription you'll see the **Pausa de la donación** (Donation pause) section.

2. **Click "Pausar donación"** (Pause donation).
   ![Pausa de la donación section with the Pausar donación button](img/como-pausar-una-donacion-01.webp)

3. **Choose the months and confirm.** In the **Pausar donación** window, choose the **Meses de pausa** (Months to pause, 1 to 12). The window shows the date it will resume: *"Se reanudará automáticamente el …"* (It will resume automatically on …). Optionally write a **Motivo (opcional)** (Reason) and click "Pausar" (Pause).
   ![Pausar donación window with Meses de pausa, the resume date, the optional reason and the Pausar button](img/como-pausar-una-donacion-02.webp)

When you finish, the subscription is paused until the date shown and its status shows as **Suspendida** (Suspended). You can end the pause early from the same section.

> **Can it be undone?** Yes. You can end the pause early from the **Pausa de la donación** section.

> **Keep in mind:** paused months aren't charged, neither now nor later. When it resumes, the next charge follows the donation's frequency (monthly, quarterly, semi-annual or annual).

## How to cancel a subscription

**Before you start:** only subscriptions with the status **Activa** or **Rechazado** (Rejected) can be cancelled (with some gateways, also **Pendiente** (Pending) and **Revisión pendiente** (Pending review)). The button appears in any status, but in the others the cancellation gives an error.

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

## How to see a subscription's history

The **Historial** (History) gathers everything that happened to a subscription: charges, retries, date or amount changes, pauses, link sends and payment method changes. Use it to answer a donor or to check whether a charge already went through before repeating it.

1. **Open the subscription.** In **Suscripciones**, click the row's **ID**.

2. **Go to "Historial".** In the detail's side menu, choose **Historial**.
   <!-- captura pendiente: como-ver-el-historial-de-una-suscripcion-01 — sección Historial con las columnas Fecha, Evento, Gateway, Código, Decisión y Por -->

3. **Read the events.** Each row shows the **Fecha** (Date), the **Evento** (Event), the **Gateway**, the **Código** (Code) and the gateway's **Decisión** (Decision) when there are any, and **Por** (By) whom it was done: *Usuario de la organización* (Organization user), *Equipo Afrus* (Afrus team), *API* or *Sistema* (System).

Some events you'll see often:

| Event | What it means |
|---|---|
| *Intento de cobro* / *Cobro exitoso* / *Cobro rechazado* (Charge attempted / succeeded / rejected) | A charge attempt and its result |
| *Reintento programado* (Retry scheduled) | The engine will try the charge again |
| *Próximo cobro programado* (Next charge scheduled) | The next charge date is set |
| *Fecha de cobro modificada* / *Monto modificado* (Charge date / Amount changed) | Someone changed the date or the amount |
| *Suscripción suspendida* / *Suscripción reanudada* (Subscription suspended / resumed) | A pause started or ended |
| *Pasó a Churn* (Moved to Churn) | The subscription can no longer be charged |
| *Enlace de tarjeta enviado al donante* / *El donante actualizó la tarjeta* (Card link sent / Donor updated the card) | The card link was sent and its result |
| *Boleto emitido* / *Boleto vencido* (Boleto issued / expired) | Boleto generated for a charge |
| *Link de pago enviado* (Payment link sent) | A payment link for the month was sent |
| *Monto especial definido* / *Monto especial cobrado* (Special amount set / charged) | Special amount for one charge |
| *Mes saldado manualmente* (Month settled manually) | The month was marked as paid another way |

If the subscription has no events, you'll see *"No hay eventos registrados"* (No events recorded).

> **Keep in mind:** the **Historial** (events) is not the same as the **Historico** table (charges). In the **Historico** you see each charge and generate a boleto from there.

---

# Indicators and reports

## How to read the subscription indicators

Above the **Suscripciones** list there are two blocks:

- **Indicadores globales** (Global indicators): your organization's total **Suscripciones Activas** (Active subscriptions), the **MRR** (monthly recurring revenue, with 2 decimals) and the **ARR** (MRR × 12). They don't depend on the chosen dates.
- **Indicadores** (Indicators) *durante el periodo seleccionado* (during the selected period): the **Total de suscripciones** (Total subscriptions) created in the period, in any status, and six cards that add up to that total. Each card shows how many there are and the sum of their amounts in your organization's currency.

| Card | What it counts |
|---|---|
| **Activas** (Active) | Charged normally. Lapsed ones (with an unpaid instalment) still count here |
| **Pendientes** (Pending) | Waiting for their first charge, the donor's confirmation (for example, Pix) or a review |
| **Rechazadas** (Rejected) | Their charge was declined or failed |
| **Canceladas** (Cancelled) | Cancelled by the donor or the organization |
| **Churn** | Can no longer be charged; they only come back if the donor changes their payment method |
| **Otros** (Other) | Suspended (paused), refunded, flagged as fraud and other rare statuses |

Hover over each card to see its explanation.
<!-- captura pendiente: indicadores-de-suscripciones-01 — bloques Indicadores globales e Indicadores con Total de suscripciones y las seis tarjetas -->

> **Keep in mind:** **Total de suscripciones** is the same number as **Creadas** (Created) in the **Informe de suscripciones** for the same period.

## How to use the Subscription report

The report shows the subscriptions created, lost and rejected in the period, and today's picture, with a chart of the last 12 months.

1. **Open the report.** In **Suscripciones**, click "Informe de suscripciones" (Subscription report), top right.

2. **Choose the period.** Use the date bar, as in the list.

3. **Read the cards.** The report has two kinds of cards:
   - **En el período** (In the period; they change with the dates): **Creadas** (Created: all created in the period, whatever their status today), **Perdidas** (Lost: cancelled or moved to churn in the period, even if created earlier) and **Rechazadas** (Rejected: created in the period, whose first charge failed and was never recovered).
   - **Hoy** (Today; the current picture, it doesn't change with the period): **Lapsed**, **En churn** (In churn) and **Suspendidas** (Suspended).

   Hover over each card to see its explanation. Below, **Creadas en el período: cómo están hoy** (Created in the period: where they are today) uses the same groups as the list's cards.

4. **Open a card's list.** Click a card to see its subscriptions (email, name, amount, status, gateway and creation date).

5. **Look at the trend.** In **Evolución mensual — últimos 12 meses** (Monthly trend — last 12 months), click a point to see that month in the cards.
   <!-- captura pendiente: como-usar-el-informe-de-suscripciones-01 — Informe de suscripciones con las tarjetas En el período y Hoy y el gráfico Evolución mensual — últimos 12 meses -->

> **Keep in mind:**
> - **Lapsed**, **En churn** and **Suspendidas** are only available as of today: the chart has no monthly history of those statuses.
> - If a lost subscription has no cancellation record, it's dated by its last change, so that date is approximate. The report tells you how many are in that situation.

## How to see how much you recover from failed charges

The **Recuperación de cobros fallidos** (Failed charge recovery) screen follows each billing cycle with at least one failed attempt and tells you how it ended: recovered, cancelled, lost or in progress. It helps you see whether your retries and card updates are working.

**Before you start:** it only includes subscriptions charged by the AFRUS engine. If your organization doesn't charge with it, you'll see that there is no recovery data.

1. **Open the view.** In **Suscripciones**, click "Recuperación" (Recovery).

2. **Choose the period.** In **Primer fallo en** (First failure in), choose **Últimos 3 meses**, **Últimos 6 meses** or **Últimos 12 meses** (Last 3, 6 or 12 months).

3. **Read the indicators.** You'll see **Ciclos con fallo** (Failed cycles), **Tasa de recuperación** (Recovery rate), **Monto recuperado** (Amount recovered) and **En curso** (In progress). Hover over them to see how each is calculated. If it's your first time, open **¿Qué es esta vista?** (What is this view?) to read the explanation and where to act.
   <!-- captura pendiente: como-ver-la-recuperacion-de-cobros-fallidos-01 — vista Recuperación de cobros fallidos con Primer fallo en, los cuatro indicadores y el gráfico Resultado por mes del primer fallo -->

4. **Check the detail.** The **Resultado por mes del primer fallo** (Outcome by month of first failure) chart — you can click "Ver como tabla" (View as table) or "Ver como gráfico" (View as chart) — and the **Por pasarela de pago** (By payment gateway) and **Por motivo de rechazo** (By decline reason) tables show each cycle by its outcome: *Recuperado por reintento* (Recovered by retry), *Recuperado por cambio de medio de pago* (Recovered by payment method change), *Recuperado por otro medio* (Recovered by other means), *Cancelado* (Cancelled), *Perdido* (Lost) or *En curso* (In progress).

5. **Act on the subscriptions.** Click a row, a figure or a bar. The **Ciclos con fallo** (Failed cycles) window opens with the subscription, donor, first decline, reason, gateway, outcome and failed amount. Click a subscription to open it in a new tab and manage it: retry the charge, send the card link, change the payment method or cancel it.
   <!-- captura pendiente: como-ver-la-recuperacion-de-cobros-fallidos-02 — ventana Ciclos con fallo con las columnas Suscripción, Donante, Primer rechazo, Motivo de rechazo, Pasarela, Resultado y Monto fallido -->

> **Keep in mind:** recent months can still change: a cycle is reclassified if it's later charged or cancelled.

## How to use churn risk

Every week AFRUS calculates a churn risk level for your subscriptions, so you can act before losing the donor. It's calculated every Monday from rules: failed charges, lowered amount, suspensions, recent face-to-face sign-up, unopened emails and an expiring card.

1. **Look at the "Riesgo" (Risk) column.** In the **Suscripciones** list, the **Riesgo** column shows **Alto** (High), **Medio** (Medium) or **Bajo** (Low), or **Sin puntaje** (Not scored) if it has no score yet. You can sort the list by that column.

2. **Filter the subscriptions at risk.** Use the **Nivel de riesgo** (Risk level) and **Motivo de riesgo** (Risk reason) filters (for example, **Cobros fallidos** (Failed charges), **Monto rebajado** (Amount lowered), **Suspendida o reanudada** (Suspended or resumed), **Captación cara a cara reciente** (Recent face-to-face sign-up), **No abre emails** (Does not open emails) or **Tarjeta por vencer** (Card expiring)).

3. **Check the reason in the detail.** Open the subscription: the **Riesgo de abandono** (Churn risk) card shows the week's points, the signals detected (for example, when the card expires) and the **Semanas anteriores** (Previous weeks).
   <!-- captura pendiente: como-usar-el-riesgo-de-churn-01 — tarjeta Riesgo de abandono en el detalle de una suscripción con puntos, señales y Semanas anteriores -->

4. **Act.** Depending on the reason, for example: send the card link if the card is about to expire, or contact the donor if they stopped opening your emails.

> **Keep in mind:** the column and filters appear once your organization has scores calculated. A new subscription may show *"Todavía no tiene puntaje."* (No score yet.)

## What the Sustainer KPIs show

The **KPIs de donantes mensuales** (Sustainer KPIs) screen shows the churn, retention and lifetime value of your monthly donors, next to a market benchmark where a comparable one exists. Open it from **Suscripciones** with the "KPIs de donantes mensuales" button and choose the **Período** (Period): **Últimos 12 meses**, **Últimos 24 meses** or **Últimos 36 meses** (Last 12, 24 or 36 months).

- **Main indicators:** **Churn mensual, primer año** (Monthly churn, first year), **Churn mensual, todos los donantes** (Monthly churn, all donors), **Perdidos por problemas de pago** (Lost to payment problems) and **Vida media (meses)** (Average lifetime, months).
- **Retención por meses desde el alta** (Retention by months since sign-up) and **Retención por mes de alta** (Retention by sign-up month): what share of your donors are still giving N months after they started.
- **Churn mensual** (Monthly churn): active at the start of each month, lost, and the resulting rate.
- **Por qué se perdieron donantes** (Why donors were lost): cancelled by the donor or the organization, payment problems, or unclassified.
- **Valor de vida de los donantes perdidos** (Lifetime value of lost donors), **Retención por canal (fuente UTM)** (Retention by channel, UTM source) and **Retención por medio de pago** (Retention by payment method).

Open **¿Qué es esta vista?** (What is this view?) to read how each figure is calculated and where to act. Each table and chart has an explanation on hover.
<!-- captura pendiente: kpis-de-donantes-mensuales-01 — pantalla KPIs de donantes mensuales con Período, los cuatro indicadores y la curva de retención con la referencia -->

> **Keep in mind:**
> - The only external benchmark is the M+R retention curve, from US programs. There is no published benchmark for Latin America; the other figures are compared with your own history.
> - The "churn" on this screen is a rate of lost donors (subscriptions cancelled or in churn). It's not the same as a subscription's **Churn** status.

---

## How often recurring donations are charged

It depends on each subscription's payment gateway:

| Case | Who decides the date | What we know |
|---|---|---|
| Gateways that charge on their own (Stripe, PayU, Pagar.me) | The gateway | The gateway decides when to charge, not AFRUS |
| Recurrent Payments | The gateway | The charge day depends on the day the donor paid and moves earlier over time, possibly until it reaches the first day of the month |
| Subscriptions charged by the AFRUS engine | AFRUS | You can choose the charge day with "Modificar" (see "How to change a subscription's charge date") |

In addition, in **Configuración > Pagos > Servicio de recurrencia** (Settings > Payments > Recurrence service; screen **Configuración del Motor de Recurrencia**) your organization chooses the **Modo mejorado** (Enhanced mode: Standard, Charities or Manual), the **Modo de reintento** (Retry mode) and how many cycles in a row may fail before a subscription moves to **Churn**. The screen says: *"Los cambios se aplicarán a los próximos ciclos de cobro."* (Changes will apply to the next billing cycles.) In **Manual** mode the engine doesn't create or retry charges: someone in your organization creates each month's charge (see "How to charge a subscription's month in manual mode"). More details in the [Recurrence service guide](../configuracion/servicio-de-recurrencia-guide.en.md).

**Frequencies.** The frequency is no longer set in the Recurrence service: each subscription is charged with the frequency the donor chose on the form (monthly, quarterly, semi-annual or annual). Quarterly, semi-annual and annual donations are charged on the same day every 3, 6 or 12 months; if that day doesn't exist in the month, the last day of the month is used. If a charge fails, the retries stay within that cycle.

> **Retries and churn:**
> - **Recurrent Payments:** 7 to 10 charge attempts are made each month, and the donation is charged monthly, with no limit, until your organization cancels the subscription.
> - **Subscriptions charged by the AFRUS engine:** by default up to 4 retries are made in each billing cycle (not counting the original charge). If the cycle ends without a successful charge, the month stays unpaid (the subscription shows as **Lapsed**) and the engine moves on to the next cycle. If 12 cycles in a row fail (the default; your organization can choose from 1 to 36), the subscription moves to **Churn**: it's no longer charged and only comes back if the donor changes their payment method. A successful charge resets the count. You can adjust the retries and cycles in **Configuración > Pagos > Servicio de recurrencia**.
> - The automatic move to **Churn** depends on it being activated for your organization; until it is, AFRUS doesn't change the subscription's status. If in doubt, ask your CSM.

## Subscription statuses

| Status (**Estado** column) | What it means |
|---|---|
| **Activa** (Active) | Charged normally. If it has an unpaid instalment, you'll also see the **Lapsed** mark |
| **Pendiente** (Pending) | Waiting for its first charge, the donor's confirmation (for example, Pix) or a review. Any status the screen doesn't recognize is also shown this way |
| **Rechazado** (Rejected) | Its charge was declined or failed |
| **Bloqueado** (Blocked) | On hover: *"Detenido por las reglas de seguridad o rechazado manualmente; no se intentó el cobro."* (Stopped by security rules or rejected manually; no charge was attempted.) |
| **Cancelada** (Canceled) | Cancelled by the donor or the organization |
| **Prenotificada** (Prenotification) | Waiting for the payer's acceptance; cannot be modified |
| **Pendiente de confirmación** (Pending Confirmation) | Waiting for a confirmation before the charge |
| **Revisión pendiente** (Pending review) | Payer details need correcting (see below) |
| **Suspendida** (Suspended) | Paused (see "How to pause a donation") |
| **Expirada** (Lapsed) | Expired or lapsed |
| **Churn** | Can no longer be charged; only comes back if the donor changes their payment method (see "How to send the donor the link to update their card") |
| **Fraude** (Fraud) | Marked as fraud; not shown in the list |

**Lapsed** is not a status but a mark: you'll see it in the **Lapsed** filter and in the **Status & stats** section of the detail of active subscriptions with at least one unpaid instalment. It leaves lapsed with the next successful charge.

**Revisión pendiente:** a pencil appears next to the status. Click it, fill in **Número de documento** (Document number), **Tipo de documento** (Document type), **Número de cuenta** (Account number), **Banco** (Bank), **Tipo de cuenta** (Account type) and **Monto** (Amount) in **Editar datos del pagador** (Edit payer details), and click "Guardar y reenviar" (Save and resend). You will see *"Datos del pagador actualizados y reenvío iniciado"* (Payer details updated and resend started).

## Frequently asked questions

**Why can't I find a subscription I know exists?**
Check the date range: it filters by the subscription's creation date. Try **ALL**. Also remember that subscriptions in **Fraude** don't appear in the list.

**Where do I see each month's charges?**
In **Transacciones**, or in the **Historico** table of the subscription's detail.

**What's the difference between Historial and Historico?**
The **Historico** is the subscription's table of charges (and where you generate a boleto). The **Historial** is the list of everything that happened: charges, retries, changes, pauses and link sends.

**Why is my subscription in Churn, and how do I recover it?**
It moved to **Churn** because it can no longer be charged, for example after many cycles in a row without a charge. It only comes back if the donor changes their payment method: send them the card link (see "How to send the donor the link to update their card") or change their payment method.

**Does the card link expire?**
Yes. It expires after 72 hours and is good for a single update. Each new link, sent or copied, cancels the previous one.

**Can I send the card link by WhatsApp?**
Yes. Use "Copiar enlace de tarjeta" (Copy card link) and then "Abrir en WhatsApp" (Open in WhatsApp), or paste the link into the chat. AFRUS only sends it directly by email.

**Can I change the amount for just one month?**
Yes. Use "Monto del próximo cobro" (Next charge amount) in the detail, or "Montos especiales" (Special amounts) for many subscriptions at once. After that charge the usual amount returns.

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

*Last updated: 2026-12-21*
