# Transactions guide

After reading this guide you will know what the Transactions module is, what it is for, and how to send an AI thank-you, refund, confirm pending payments, mark fraud, download, filter, check why a payment failed and resend a transaction to Salesforce.

*Module: Transacciones (Transactions) · Menu: **Transacciones** · Audience: fundraising, donor care and finance teams*

> **About the labels in this guide:** buttons, fields and menus are written exactly as they appear in the Spanish version of the console, with an English explanation where it helps.

---

## What Transactions is

**Transactions is the list of every payment your organization receives.** Here you see one-time donations and each charge of recurring donations, with their status, amount, payment gateway, payment method, campaign and source widget.

Subscriptions themselves (the commitment to give every month) are not here: you see them in **Suscripciones** (Subscriptions). What appears in Transactions is each payment that subscription generates.

## What it is for

- **Find any payment.** Search by name, ID document, email, phone or transaction ID and open its details, including the gateway's response when a payment fails.
- **Refund donations.** Return successful donations on gateways that allow it.
- **Clean up fraud.** Mark fraudulent payments to remove them from the list and from your database.
- **Export to Excel.** Download a group of transactions: the ones you choose or all those matching your filters.
- **Say thank you with AI.** Send the donor a thank-you email written with AI.
- **Keep Salesforce up to date.** See in the **Salesforce** column which transactions reached Salesforce and which failed, and resend the ones that didn't arrive, if your organization has that integration.

## Before you start

- **By default the list shows the current month** (**MTD**). Change the period in the date bar if you are looking for older payments.
- **The list updates when you open the screen or change a filter.** It does not refresh on its own while open.
- **The table has two horizontal scroll bars**, one at the top and one at the bottom, that move together. Use the top one to reach the columns on the right without scrolling to the end of the page.

---

# Step by step

## How to create an AI thank-you from Transactions

**You need:**
- the transaction to be in **Exitoso** (Successful) status;
- an active **Business profile** (without it, the option does not appear);
- at least one user with a signature set up in **AI > Firmas de usuarios** (User signatures). Only those users appear as senders.

1. **Open the thank-you.** In **Transacciones**, open the three-dot menu at the start of the row and choose **Agradecimiento personalizado IA** (AI personalized thank-you). You can also use the sparkle-icon button next to the **Exitoso** status.
   ![Three-dot menu of a transaction with the Agradecimiento personalizado IA option](img/como-crear-un-agradecimiento-con-ia-desde-transacciones-01.webp)
2. **Choose the sender.** In the step **Seleccionar el remitente con el que enviarás el agradecimiento** (Select the sender), choose a user and click "Continuar" (Continue). The email is sent from that user's signature address.
3. **Wait for the draft.** You will see *AI preparando tu mensaje* (AI preparing your message) while the AI writes the email.
4. **Review and edit.** Adjust **Asunto** (Subject, up to 128 characters) and **Cuerpo del correo** (Email body, up to 1600). "Regenerar" (Regenerate) asks for another version of each field; "Volver" (Back) returns to the previous step.
5. **Send.** Click "Enviar mensaje" (Send message). It becomes active once subject and body have text.

When you finish you will see *Mensaje enviado* / *"El agradecimiento se ha enviado correctamente"* (The thank-you was sent successfully). The email goes to the email address of that transaction's person. If something fails, you will see *"Error al enviar el agradecimiento"*.

> **Important:** don't use the **Merge tags** buttons in this email. For now, variables are sent as literal text, not replaced with the donor's data. Type the name and details directly in the text.

> **Can it be undone?** No. Once sent, the email is in the donor's inbox: review it carefully before clicking "Enviar mensaje".

## How to refund a donation

**You need:**
- the transaction to be in **Exitoso** status;
- its gateway to allow refunds from AFRUS (otherwise the **Reembolsar** (Refund) option does not appear);
- your user to have permission for banking operations on transactions. Without it the refund fails: ask an administrator in your organization to do it.

1. **Open the row menu.** In **Transacciones**, find the donation, open the three-dot menu at the start of the row and choose **Reembolsar**. The same option is in the transaction details ("Reembolsar" button), in the menu of the **Transacciones** tab of the person's profile and in a subscription's **Historico** (History).
   ![Three-dot menu of a successful transaction with the Reembolsar option](img/como-reembolsar-una-donacion-01.webp)
2. **Confirm.** In the **Reembolsar Cargo** (Refund charge) dialog (*"Estas seguro que deseas reembolsar este cargo?"* — Are you sure you want to refund this charge?), click "Confirmar" (Confirm). To cancel, click "Cerrar" (Close). From the details of a one-time donation the dialog is called **Reembolsar transacción** (Refund transaction).

When you finish you will see *"Reembolsado con éxito."* (Refunded successfully) and the transaction changes to **Reembolsado** (Refunded). If the donation had a valid donation certificate, it is voided.

**Pix refunds.** A Pix charged through **Pagar.me v5** can also be refunded from AFRUS. In that case the gateway needs some time to return the money, and you will see *"Reembolso solicitado. La pasarela lo está procesando; la transacción se marcará como reembolsada cuando lo confirme."* (Refund requested. The gateway is processing it; the transaction will be marked as refunded once it confirms.) The transaction changes to **Reembolsado** when the gateway confirms it.

> **Important:** refund Pix payments from the **transaction details** (click the **ID**). If you do it from the list menu, for now the message says *"Reembolsado con éxito."* even though the gateway is still processing the refund. The refund is processed anyway; only the message differs.
<!-- captura pendiente: como-reembolsar-una-donacion-02 — aviso "Reembolso solicitado…" en el detalle de una transacción Pix de Pagar.me v5 -->

**If the refund doesn't go through**, the message tells you why:

| Message | What to do |
|---|---|
| *"Este método de pago no se puede reembolsar desde Afrus con esta pasarela."* (This payment method cannot be refunded from Afrus with this gateway.) | Make the refund directly at the gateway. |
| *"Esta pasarela todavía no permite reembolsos desde Afrus."* (This gateway does not support refunds from Afrus yet.) | Make the refund directly at the gateway. |
| *"Esta transacción ya fue reembolsada."* (already refunded) / *"No queda importe por reembolsar…"* (Nothing left to refund: a refund is already in progress or completed.) | Nothing to do: the refund already exists or is in progress. |
| *"Ya hay un reembolso en curso para esta transacción…"* (A refund is already in progress. Try again in a few minutes.) | Wait a few minutes and check the status before trying again. |
| *"No pudimos confirmar el reembolso…"* (We could not confirm the refund. Check the status in a few minutes.) | Wait a few minutes and check whether the transaction is already **Reembolsado**. |
| *"La pasarela rechazó el reembolso…"* (The gateway refused the refund. Check the reason at the gateway, for example insufficient balance, and try again.) | Check your gateway account, solve the reason and try again. |
| *"No tienes permiso para reembolsar transacciones."* (You do not have permission to refund transactions.) | Ask an administrator in your organization to make the refund. |
| *"AvalPay solo permite reembolsos dentro de las 24 horas posteriores al cobro."* (AvalPay only allows refunds within 24 hours of the charge.) | The AvalPay window has passed: handle the refund directly with AvalPay. |
| *"AvalPay solo permite reembolsar desde Afrus los cobros con tarjeta."* (card charges only) / *"Los pagos PSE no se pueden reembolsar desde Afrus…"* (PSE payments can't be refunded from Afrus) | Handle the refund with the bank or with AvalPay. |

> **Important:** the full amount is always refunded. Partial refunds are not possible from this screen.

> **Can it be undone?** No. The money is returned through the gateway and there is no option to reverse the refund.

> **Keep in mind:**
> - **How long the money takes to reach the donor:** it depends on the bank. Some return it in 3 days and others can take up to 30 business days.
> - **Refund window:** from AFRUS you can refund up to 24 hours after the charge. After that, write to your payment gateway provider. If you use the AFRUS payment gateway, write to soportepagos@afrus.ai and the AFRUS team will make the refund.
>
> **Pending confirmation:** whether the 24-hour window applies to every gateway. The console only shows that limit for AvalPay.
> - **If it fails:** wait a few minutes and check the transaction's status before trying again. Trying again on the same charge never refunds it twice.
> - **Subscriptions:** refunding a **Cargo** (charge) doesn't cancel the subscription. If you want to stop future charges, cancel the subscription directly in **Suscripciones**.

## How to confirm or reject a transaction awaiting confirmation

Some transactions stay in **Pendiente de confirmación** (Awaiting confirmation): your team decides whether they are charged or not.

1. **Find the transaction.** In **Transacciones**, look for the ones with **Pendiente de confirmación** status. You can use the **Estados** (Statuses) filter.
2. **Choose the action.** Open the three-dot menu at the start of the row and choose **Confirmar transacción** (Confirm transaction) or **Rechazar transacción** (Reject transaction). The same options are in the transaction details.
![Three-dot menu of a Pending confirmation transaction with Confirm transaction and Reject transaction](img/como-confirmar-o-rechazar-una-transaccion-pendiente-01.webp)
3. **Confirm.** The dialog shows the transaction ID (*"Estás a punto de confirmar la transacción con ID…"* — You are about to confirm the transaction with ID…). Check it's the right one and accept.

When you finish you will see *"Transacción confirmada con éxito."* (Transaction confirmed successfully) or *"Transacción rechazada con éxito."* (Transaction rejected successfully).

**If it can't be confirmed**, the message tells you why:

| Message | What to do |
|---|---|
| *"Esta transacción no tiene una tarjeta guardada y no se puede cobrar. Recházala."* (No saved card; it cannot be charged. Reject it.) | Reject it with **Rechazar transacción**. |
| *"Esta transacción no tiene datos de pago y no se puede cobrar. Recházala."* (No payment data; it cannot be charged. Reject it.) | Reject it with **Rechazar transacción**. |
| *"La pasarela rechazó el cobro y la transacción quedó como fallida."* (The gateway declined the charge and the transaction was marked as failed.) | It is no longer pending: check the reason in the details (see "How to find out why a transaction failed"). |
| *"Esta transacción ya no está pendiente de confirmación."* (It is no longer awaiting confirmation.) | Someone on your team already confirmed or rejected it. Refresh the page to see its status. |
| *"No se encontró la transacción."* (The transaction was not found.) | Refresh the page and look for it again. |

If you are in the details and the status changed, the page reloads on its own after a few seconds to show the new status.
<!-- captura pendiente: como-confirmar-o-rechazar-una-transaccion-pendiente-02 — aviso con el motivo por el que no se pudo confirmar una transacción -->

> **Can it be undone?** Confirming charges the donor. If you make a mistake, you can refund it afterwards (see "How to refund a donation").

## How to resend the Pix key of a pending donation

> **Only for organizations in Brazil:** Pix is a Brazilian payment method, so this option only applies to organizations operating in that country.

Use it when a donor with a pending Pix lost the QR code or key and still wants to pay.

1. **Find the donation.** In **Transacciones**, filter by **Metodo de pago** (Payment method) Pix and **Estados** (Statuses) pending, and set the date range to **ALL** to also see older donations.

2. **Open the transaction.** Click the **ID**. In the detail you'll see the Pix key panel.
   ![Detail of a pending Pix transaction with the Clave Pix panel and the Copiar clave and Enviar al donante buttons (donor data blurred)](img/como-reenviar-una-clave-pix-01.webp)

3. **Check the key's status.** The panel can show:
   - **The copy-and-paste key with its expiry date** (*"Válido hasta…"* — Valid until…): you can copy it with "Copiar clave" (Copy key) or send it with "Enviar al donante" (Send to donor). The date is always shown in São Paulo time, with the time zone (for example, GMT-3), not in your computer's time.
   - **Vencida** (Expired): it can no longer be paid; copy and send are disabled. Create a new Pix for the donor with "Nueva transacción" (New transaction) in their profile (see "How to create a one-off Pix or boleto" in the People guide) or send them your donation page.
   - **No key stored:** there's nothing to resend. Create a new Pix from the person's profile (see the People guide) or send them the link to your donation page.

4. **Send the key to the donor.** Click "Enviar al donante". The **Enviar un mensaje al donante** (Send a message to the donor) window opens with the subject and the key already written: you can send it by email or, if your organization has WhatsApp connected and an approved template, by WhatsApp.
   ![Enviar un mensaje al donante window with the subject and the Pix key already written in the message (data blurred)](img/como-reenviar-una-clave-pix-02.webp)

When you finish, the send is recorded in the person's **Eventos** (Events) tab. When the donor pays, the gateway confirms it and the donation is marked as paid on its own.

> **Keep in mind:**
> - The key is never generated again: the stored one is resent.
> - By WhatsApp you can only send a Pix that is still pending and hasn't expired. If it was paid, cancelled or expired, the window tells you and you can send it by email.
> - If the donor is a monthly donor, it's better to generate a boleto for the month from the subscription (see the Subscriptions guide), so the month doesn't count twice.

## How to mark a transaction as fraud

> **Important:** when you mark a transaction as fraud, **the people (donors) linked to it are deleted from your database**, even if they have other legitimate donations. Check carefully before confirming.

1. **Select the transactions.** In the **Transacciones** table, tick the box of one or more rows on the page.
   ![Two selected transactions and the Acciones transacciones menu open with Marcar como Fraude](img/como-marcar-como-fraude-una-transaccion-01.webp)
2. **Choose the action.** Click "Acciones transacciones" (Transaction actions) and choose **Marcar como Fraude** (Mark as fraud). It is disabled if nothing is selected.
3. **Confirm.** In the **Marcar como fraude** dialog, read the warning (*"…Esta acción no se puede deshacer."* — This action cannot be undone) and click "Confirmar".

When you finish you will see *Transacciones marcadas como fraude* (Transactions marked as fraud). Each transaction changes to **Fraude** status, disappears from **Transacciones** and appears in **Follow up > Radar - monitor de fraude** (fraud monitor), where you see its **Estado anterior** (Previous status) and the date under **Marcada como fraude el** (Marked as fraud on).

> **Important:** marking as fraud only changes the status in AFRUS. It does not refund the payment or cancel any subscription at the gateway.

> **Important:** only the rows selected on the current page are marked. Even if you use "Seleccionar las N transacciones de la base." (Select all N transactions), this action does not apply to the whole database. If there are many, mark them page by page.

> **Can it be undone?** No. The dialog itself warns you, and the Radar has no option to reverse it.

## How to download a group of transactions

1. **Filter what you need.** Set the dates, search and filters (see "How to filter a group of transactions").
2. **Select the transactions.** Tick the rows you want. To export everything filtered, tick the header box and click "Seleccionar las N transacciones de la base."
   ![Header checkbox checked and the link to select every transaction in the database](img/como-descargar-un-grupo-de-transacciones-02.webp)
3. **Export.** Click "Acciones transacciones" and choose **Exportar** (Export). It is disabled if nothing is selected.
4. **Confirm the file.** In the **Descargas** (Downloads) dialog, choose **Tipo de archivo** (File type) and click "Confirmar". You will see *Exportar archivo* (*"El proceso de exportacion ha comenzado…"* — the export has started and may take a few minutes).
5. **Download the file.** Go to **Data > Descargas** and download it when it is ready.

You will get an Excel file. If you selected individual rows, it contains exactly those, regardless of the date range; if you chose the whole database, it contains everything matching dates, search and filters.

> **Important:** the file is always generated as Excel (.xlsx), even if you choose CSV. Also, the **CYC** filter is not applied when exporting with "whole database": if you need it, filter by **CYC** on screen and tick the rows one by one, because that way exactly the rows you choose are exported.

> **Important:** with the **Salesforce** filter active you can't export the whole database: if you click "Seleccionar las N transacciones de la base.", **Exportar** (Export) is disabled and you will see *"Exportar toda la base no aplica el filtro de Salesforce. Selecciona las transacciones en la página para exportarlas."* (exporting the whole database does not apply the Salesforce filter; select the transactions on the page to export them). Tick the rows you want on the page and export those.

> **Important:** files can be downloaded for up to 7 days after they are generated.

## How to filter a group of transactions

1. **Choose the period.** In the date bar, click **1W**, **4W**, **1Y**, **MTD**, **QTD**, **YTD**, **ALL** or **PERSONALIZADO** (custom). The default is **MTD** (from the start of the month to today). The period applies to the transaction's **Fecha inicial** (Start date), in your time zone.
   ![Date bar with the periods and the Transacciones filter row](img/como-filtrar-un-grupo-de-transacciones-01.webp)
2. **Search (optional).** Use **Buscar por** (Search by) with **Nombre** (Name), **Documento de identidad** (ID document), **Correo electrónico** (Email), **Teléfono** (Phone) or **ID de transaccion** (Transaction ID).
3. **Apply filters.** In the row with the funnel icon choose:
   - **Tipo** (Type): **Unicas** (One-time) / **Cargos** (Charges)
   - **Tipo de origen** (Source type): Estándar, Incentivo, Peer to peer, Producto
   - **Estados** (Statuses), **Pasarela de pago** (Gateway), **Metodo de pago** (Payment method)
   - **Valor** (Amount): Mayor que / Igual que / Menor que (greater / equal / less than), compared on the amount converted to your organization's currency
   - **Campaña** (Campaign), **Widgets**
   - **CYC**: Con CYC / Sin CYC, to see donations where the donor covered the cost
   - **Captador** (Fundraiser), to see the donations of an F2F fundraiser or those without one (**Sin captador** — No fundraiser). This filter only appears if your organization has fundraisers on its list. Inactive fundraisers are shown with "(Inactivo)".
   - **Salesforce**: **Éxito** (Success) / **Error**, to see the transactions that reached Salesforce or the ones that failed to be sent. This filter and the **Salesforce** column only appear if your organization sends its donations to Salesforce (see "What the Salesforce column means").
   - **Verification** (**Safe**, **To review**, **At risk**, **Not verified**), if your organization has Compliance. The list also shows the **Verification** column (see [Where you see the result in Transactions](../follow-up/compliance-guide.en.md#where-you-see-the-result-in-transactions)).
4. **Clear whenever you want.** "Reset" removes all filters. To remove just one, open it and click "Restablecer" (Reset).

The table and totals are recalculated, and some active filters are shown as a chip (for example, *Captador: …*). Filters are kept in the page address, so you can copy the link and share the same view with your team: when it is opened, the list is already filtered, including the **Salesforce** filter.
![Transacciones list with the Salesforce column next to Estado and the Salesforce filter open with the Éxito and Error options](img/como-filtrar-un-grupo-de-transacciones-02.webp)

### What the Salesforce column means

If your organization sends its donations to Salesforce, the list shows the **Salesforce** column next to **Estado** (Status). It tells you what happened the last time AFRUS sent that transaction to Salesforce:

| In the column | What it means |
|---|---|
| **Éxito** (Success, in green) | The transaction reached Salesforce |
| **Error** (in red) | The last send to Salesforce failed. You can resend it (see "How to resend a transaction to Salesforce") |
| **-** | The transaction hasn't been sent to Salesforce yet |

> **Important:** the **Salesforce** column and filter only appear if your organization has the Salesforce integration for donations. If you don't see them, ask your CSM.

> **Important:** if you tick both **Unicas** and **Cargos** in **Tipo**, only one-time donations are shown. To see both, leave **Tipo** empty.

## How to find out why a transaction failed

The list has no reason column: the reason is in the transaction details.

1. **Open the details.** In the row of a **Fallido** (Failed) or **Rechazada** (Rejected) transaction, open the three-dot menu and choose **Detalles** (Details), or click the **ID**. It opens in a new tab.
   ![Details of a failed transaction with the Resultado de suscripción card and the AI analysis](img/como-saber-la-razon-del-fallo-de-una-transaccion-01.webp)
2. **Read the AI explanation.** The **Resultado de suscripción** card (**Analisis de la respuesta con IA** — AI analysis of the response) explains in plain language what the gateway answered. It requires an active **Business profile**; otherwise you will see *Activación necesaria para ver la respuesta con IA* (Activation required) and the "Ir a business profile" button.
3. **Check the original response.** Under **Respuesta** > **Respuesta Gateway** (Gateway response) is the gateway's response, with the decline code or message it sent.

The analysis is generated the first time you open the details and is then shown with the **Cacheado** (Cached) label. If the payment has no gateway response, there is no analysis.

## How to resend a transaction to Salesforce

Use it when a donation didn't reach Salesforce, for example because the integration had a credentials problem that you've already fixed. To find the ones that failed, filter the list with **Salesforce** > **Error**: the **Salesforce** column shows **Error** on each of them (see "What the Salesforce column means").

> **Important:** the "Reenviar a Salesforce" (Resend to Salesforce) button only appears if your organization has the Salesforce integration configured for donations and your user has permission for banking operations on transactions. If you don't see it, ask an administrator in your organization or your CSM.

1. **Open the details.** In **Transacciones**, click the transaction's **ID** or choose **Detalles** (Details) in the three-dot menu.
2. **Click "Reenviar a Salesforce".** It's in the row of action buttons in the details, next to "Reembolsar".
![Transaction detail with the Resend to Salesforce button in the action row](img/como-reenviar-una-transaccion-a-salesforce-01.webp)
3. **Read the warning and confirm.** In **¿Reenviar a Salesforce?** (Resend to Salesforce?) you will see *"La transacción se enviará de nuevo a Salesforce. Si ya había llegado, se creará un segundo registro. ¿Deseas continuar?"* (The transaction will be sent to Salesforce again. If it already reached Salesforce, a second record will be created. Do you want to continue?). Click "Confirmar", or "Cancelar" (Cancel) if you're not sure.
![Resend to Salesforce? confirmation dialog with the Cancel and Confirm buttons](img/como-reenviar-una-transaccion-a-salesforce-02.webp)
4. **Check the result.** If it went well you will see **Enviada a Salesforce** (Sent to Salesforce) — *"Salesforce aceptó la transacción."* (Salesforce accepted the transaction.) — and the number of the record created (*"Registro en Salesforce: …"* — Salesforce record). If not, you will see **No se pudo reenviar a Salesforce** (Could not resend to Salesforce) with the reason and, when Salesforce answers, its error code and the fields that failed (*"Campos: …"* — Fields).
<!-- captura pendiente: como-reenviar-una-transaccion-a-salesforce-03 — resultado No se pudo reenviar a Salesforce con el código de error y los campos -->

> **Can it be undone?** No. If the transaction was already in Salesforce, resending creates a second record and you'll have to delete it in Salesforce. Before resending, look for it in Salesforce.

**Most common reasons it isn't resent:**

| Message | What to do |
|---|---|
| *"Salesforce tardó demasiado en responder…"* (Salesforce took too long to answer. Check in Salesforce whether the record was created before resending.) | Look for the transaction in Salesforce. Resend it only if it isn't there. |
| *"A la integración con Salesforce le falta el usuario, la contraseña o el token de seguridad."* (missing username, password or security token) / *"Salesforce rechazó las credenciales de la integración…"* (credentials rejected) / *"No se puede leer la contraseña guardada de Salesforce…"* (stored password can't be read) | Update the Salesforce integration credentials and try again. |
| *"Salesforce no aceptó la transacción."* (Salesforce did not accept the transaction.) | Check the error code and fields shown in the result: they usually point to missing data or a value Salesforce doesn't accept. |
| *"El servicio que envía a Salesforce no está disponible…"* (The service is not available. Try again in a few minutes.) | Wait a few minutes and try again. |
| *"Tu rol no permite reenviar transacciones."* (Your role does not allow resending transactions.) | Ask an administrator in your organization to do it. |
| *"Esta organización no tiene la integración con Salesforce configurada para donaciones."* (No Salesforce integration configured for donations.) | Ask your CSM to check the integration. |
| *"Esta transacción es de una pasarela retirada y no se puede reenviar."* (It belongs to a retired gateway.) | This transaction can't be resent. |

## What you see in a transaction's details

When you open a transaction (click the **ID** or **Detalles**) you see its data and, depending on the case:

- **CYC card:** if the donor covered the transaction cost, a **CYC** card shows **Donación** (Donation), **Costo cubierto** (Cost covered) and **Total cobrado** (Total charged), in the transaction's currency.
- **Clave Pix panel** (Pix key): on Pix transactions, the copy-and-paste key and its validity (see "How to resend the Pix key of a pending donation").
- **Resultado de suscripción** and **Respuesta**: the AI explanation and the gateway's response (see "How to find out why a transaction failed").
- **Donor verification card:** if your organization has Compliance, it shows the result of the donor's AML list check or the "Verify donor" button (see [How to verify the donor of a transaction](../follow-up/compliance-guide.en.md#how-to-verify-the-donor-of-a-transaction)).
- **Action buttons:** depending on the status and your permissions, "Reembolsar", **Confirmar transacción** / **Rechazar transacción** and "Reenviar a Salesforce".
<!-- captura pendiente: que-ves-en-el-detalle-de-una-transaccion-01 — detalle de una transacción con la tarjeta CYC (Donación, Costo cubierto, Total cobrado) -->

---

## One-time vs Charge: what's the difference

The **Tipo de frecuencia** (Frequency type) column and the **Tipo** filter distinguish two kinds of payment:

| In the column | In the **Tipo** filter | What it is |
|---|---|---|
| **Única** (One-time) | **Unicas** | A single-payment donation. It does not come from a subscription. |
| **Cargo** (Charge) | **Cargos** | A charge of a recurring donation. Each month or cycle of the subscription creates a new charge. |

The subscription itself (the "parent" record, **Recurrente**) does not appear in this list: you see it in **Suscripciones**.

## Transaction statuses

| Status | What it means |
|---|---|
| **Exitoso** (Successful) | The payment went through. You can send an AI thank-you or refund it |
| **Pendiente** (Pending) | The payment is not confirmed yet (some methods take time) |
| **Pendiente de confirmación** (Awaiting confirmation) | Your team must confirm or reject it with **Confirmar transacción** / **Rechazar transacción** |
| **Fallido** / **Rechazada** (Failed / Rejected) | The payment did not go through. Check the reason in the details |
| **Reembolsado** (Refunded) | The payment was returned to the donor |
| "PRENOTIFICATION_OK" | Shown like this, as technical text, for pre-notified transactions |

Transactions in **Fraude**, **Cancelada** or **Contracargo** (Fraud, Cancelled, Chargeback) do not appear in **Transacciones**. Fraud ones are in **Follow up > Radar - monitor de fraude**. **Contracargo** (Chargeback) ones are shown with that status, in orange, in the **Transacciones** tab of the person's profile and in the search results.

## Frequently asked questions

**Can I make a partial refund?**
No. From AFRUS the full transaction amount is always refunded.

**Why don't I see the Reembolsar option?**
It only appears on **Exitoso** transactions whose gateway allows refunds from AFRUS.

**Where can I see which fundraiser made an F2F donation?**
In the **Captador** (Fundraiser) column of the Transacciones table. Use the scroll bar at the top of the table to reach it without scrolling down. The **Captador** column and filter only appear if your organization has fundraisers on its list. More details in the Fundraisers (F2F) guide.

**How do I see which transactions didn't reach Salesforce?**
In the **Salesforce** column of the list: the ones that failed show **Error**. Use the **Salesforce** > **Error** filter to see only those and resend them from their details. The column and filter only appear if your organization has the Salesforce integration for donations.

**Why can't I export the whole database with the Salesforce filter?**
Because exporting the whole database doesn't apply that filter. Select the rows you need on the page and export those.

**Can I refund a Pix or a boleto?**
A Pix charged through **Pagar.me v5**, yes: the refund is first recorded as requested and the transaction changes to **Reembolsado** when the gateway confirms it. If a payment's gateway doesn't allow refunding it from AFRUS, you will see *"Este método de pago no se puede reembolsar desde Afrus con esta pasarela."* and you'll have to do it directly at the gateway.

**Why can't I confirm a pending transaction?**
The message tells you the reason. If the transaction has no saved card or payment data, it can't be charged: reject it. See "How to confirm or reject a transaction awaiting confirmation".

**Where do I see chargebacks?**
In the **Transacciones** tab of the person's profile and in the search, with **Contracargo** (Chargeback) status. They don't appear in the **Transacciones** list.

**Where do I export transactions marked as fraud?**
In **Follow up > Radar - monitor de fraude**. See the Radar guide.

**Does marking as fraud return the money?**
No. It only changes the status in AFRUS. If you also need to return the payment, refund it before marking it as fraud.

**Where do I see subscriptions?**
In **Suscripciones**. In Transactions you see each charge (**Cargo**) they generate.

---

> **[Back to section index](./README.md)** · **[Back to main index](../README.md)**

*Last updated: 2026-12-21*
