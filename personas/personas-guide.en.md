# People (Personas) guide

After reading this guide you will know what Personas is, what it does for you, and how to create, filter, download, manage and delete your contacts, plus how to use everything in each person's profile, including the change history of their data.

*Module: Personas (People) · Menu: **Personas** · Audience: fundraising, donor care and communications teams*

> **About the labels in this guide:** buttons, fields and menus are written exactly as they appear in the Spanish version of the console, with an English explanation where it helps.

---

## What Personas is

**Personas is your organization's contact database on AFRUS.** It holds everyone who registered, donated or was created by hand by your team, with their details, tags, communication consents (opt-in), saved payment methods, transactions, subscriptions, notes, reminders, the history of what they have done and the change history of their profile.

When you open it you will see the **Indicadores globales** (Global indicators: **Total de personas**, **Activos**, **Suscriptores** and **Monto total** — total people, active, subscribers and total amount), a search box, a date bar, the "Crear persona" (Create person), "Acciones" (Actions) and "Ver procesos" (View processes) buttons, and the people table. Clicking a person's **ID** opens their profile, with the tabs **Contacto** (Contact), **Transacciones** (Transactions), **Subscripciones** (Subscriptions), **Recordatorios** (Reminders), **Notas** (Notes), **Eventos** (Events) and **Historial** (History).

## What it is for

- **Find your contacts.** Search and filter by tag, type, scoring, campaign, widget, UTM, whether they are contactable, and dates.
- **Know each person.** See their full profile and the history of everything they have done.
- **Know who changed what.** Check in **Historial** (History) every change to the person's data, with the date, who made it, and the old and new value.
- **Record and charge donations.** Record manual donations, charge a saved card or create subscriptions from their profile.
- **Respect their preferences.** Manage communication consent (opt-in) per channel.
- **Contact them directly.** Send them a personalized payment link or an email.
- **Charge with Pix or boleto** (organizations in Brazil only). Create a one-off Pix or boleto even if the person has no saved card.
- **Settle a month of their subscription.** Apply a separate one-off donation to their subscription's pending charge.
- **Work with groups.** Export, tag or delete groups of people.

## Before you start

- **Permissions.** To delete people, your user needs permission to edit people.
- **Donación Segura (Secure Donation) accounts.** If your account has the **Donación Segura** role, in Personas you can view the list and profiles and export, but you can't create, edit or delete people, change tags, notes, reminders or opt-in, send them messages, or create transactions, subscriptions, payment links or refunds. Those options don't appear on screen. The other menu sections show *"Disponible en la versión completa"* (Available in the full version): to use them, click "Escríbenos" (Contact us) or talk to your CSM.

---

# Step by step

## How to create a person

1. **Open the form.** In **Personas**, click "Crear persona" (Create person).
   ![Crear Persona form with Información Básica, Más información, Etiquetas and Opt In](img/como-crear-una-persona-01.webp)

2. **Fill in the details.** **Correo electrónico** (email) is required and must be a valid format; **Nombre** (first name) and **Apellido** (last name) only accept letters. You can also fill in **Número de teléfono** (phone), **Tipo de documento** (ID type), **Documento** (ID number), **Campaña** (campaign), **Widget**, date of birth, country, state, city, postal code, time zone, address, company and **Etiquetas** (tags). The more you fill in, the better you can segment later. **Tratamiento** (Salutation), **Género** (Gender) and **Sitio web** (Website) are not in this form: fill them in afterwards with "Editar" (Edit) in the profile's **Contacto** tab.

3. **Fill in the custom fields.** The **Información Personalizada** (Custom information) section shows your organization's own fields.

4. **Record consent, if given.** Check **Aceptación de términos y condiciones y políticas de privacidad** (acceptance of terms, conditions and privacy policies) only if the person agreed to receive communications. This box accepts **all** communication channels at once.

5. **Save.** Click "Guardar" (Save) to return to the list, or "Guardar y crear otro" (Save and create another) to clear the form and create another person.

When you finish you will see *"Lead creado con éxito"* (Lead created successfully) and the person appears in the list.

> **Important:** you cannot create a person with an email that already exists in your organization. If you try, the error may appear as the technical text `already_exists_email`: it means that email is already registered. Search for it in the list and edit that person instead.

## How to filter a group of people

1. **Use the filter bar.** Above the table you have **Tags**, **Tipo** (Type: **Lead**, **Activo** — active — or **Recurrente** — recurring), **Scoring** (a range), **Campaña** (campaign), **Widgets**, **UtmCampaign** and the "Solo contactables" (Only contactable) button.
   ![People filter bar with Tags, Tipo, Scoring, Campaña, Widgets, UtmCampaign and Solo contactables](img/como-filtrar-un-grupo-de-personas-01.webp)

2. **Search for someone specific.** In the search box, choose to search by **Nombre** (name), **Documento de identidad** (ID document), **Correo electrónico** (email), **Teléfono** (phone) or **ID de Lead** (lead ID).

3. **Adjust the dates.** The date bar filters by the date the person was created.

4. **Review or clear filters.** Each active filter appears as a tag you can remove with the X. To clear everything, click "Restablecer" (Reset).

When you finish, the table and the text *"Total de personas que coinciden: N."* (Total matching people: N.) update. Hover over the information icon next to that text to see whether the total includes non-contactable people or not.

> **Important:** when you open the list, the date range is **the current month**. As soon as you apply a filter or a search, the range changes to **ALL** (all dates).

- **Widget de origen** (origin widget) and **UTM Campaign de origen** (origin UTM campaign) show the person's first sign-up. If you filter by another widget or UTM and they appear, it is because they also belong to that one, even though they first signed up through the one shown.
- **Solo contactables** leaves out hard bounces, unsubscribes and disabled emails. That is why totals may be lower than in Segments.

## How to download a group of people

1. **Filter the list.** Apply the filters, search and dates you need.

2. **Choose which rows to export (optional).** Check the rows you want. If you check the whole page, the link **Seleccionar las N personas de la base.** (Select all N people in the database) appears. The green counter next to the pagination shows how many people you have selected: it stays at 0 until you check rows or select the whole database.

3. **Open the export.** Click "Acciones" (Actions) and choose "Exportar" (Export).
   ![Descargas window with Fuente de datos and Tipo de archivo](img/como-descargar-un-grupo-de-personas-03.webp)

4. **Choose the data source.** In **Fuente de datos** (Data source), choose **Base de datos en tiempo real** (real-time database: current data) or **Datos analizados** (analyzed data: *"Estos datos se actualizan cada 24 horas"* — this data is updated every 24 hours).

5. **Choose the format and confirm.** In **Tipo de archivo** (File type) choose xlsx or csv and click "Confirmar" (Confirm).

When you finish you will see *"El proceso de exportacion ha comenzado, ten en cuenta que puede demorar unos minutos en completarse."* (The export has started; it may take a few minutes) with the **Ir a descargas** (Go to downloads) link. The file is saved in **Data > Descargas** and you can download it for up to 7 days after it is generated.

- If you checked rows (without selecting the whole database), only those rows are exported. If you checked nothing or chose the whole database, the people matching the filters, search and dates are exported.
- The real-time export includes one column per custom field.
- People marked as spam are not exported.
- If nobody matches, you will see *"No se encontraron personas que coincidan con los filtros seleccionados. Ajusta los criterios e intenta nuevamente."* (No people match the selected filters. Adjust the criteria and try again.)

> **Important:** the "Solo contactables" filter is not applied to the export: the file may include non-contactable people even when the filter is on. For now there is no alternative on this screen; review the file before using it for a send.

## How to see the events a person has done

1. **Open the profile.** In **Personas**, click the person's **ID**.

2. **Go to the Eventos tab.** At the top you will see the **Estado opt-in / opt-out** (opt-in / opt-out status) per channel (*"Activo desde …"* — active since… — or *"No registrado"* — not registered).
   ![Profile Eventos tab with Estado opt-in / opt-out and Registro de eventos](img/como-ver-los-eventos-de-una-persona-02.webp)

3. **Browse the history.** In **Registro de eventos** (Event log) you will see the **Total de eventos** (total events), grouped by month. 10 events load and more appear as you scroll. You can filter by dates.

4. **Open an event.** Click it to see its detail: **ID del evento** (event ID), **Monto** (amount), **Score** and, for messages, the template, sender and recipient, among other data.

5. **Refresh the list if needed.** The button showing the last-update time reloads the events.

Emails from a workflow appear with the **Sequence** label, the workflow's name and the step; emails from old sequences appear as **Legacy sequence** (see [Where to see a workflow's sends in the person's profile](../interacciones/flujos-de-trabajo-guide.en.md#where-to-see-a-workflows-sends-in-the-persons-profile)).

## How to see what changed in a person's profile

Use it when you want to know who changed a person's data (for example, their email or phone), when, and what the previous value was.

1. **Open the profile.** In **Personas**, click the person's **ID**.
2. **Go to the Historial tab.** **Historial** (History) is the last tab, after **Eventos**. You'll see the *Historial de cambios* (Change history) table.
<!-- captura pendiente: como-ver-el-historial-de-cambios-de-una-persona-01 — pestaña Historial del perfil con la tabla Historial de cambios y varias filas (datos difuminados) -->
3. **Read each row.** Each change shows:
   - **Fecha** (Date): the day and time of the change.
   - **Modificado por** (Changed by): the user who made the change, or **Sistema** (System) if it wasn't made by someone on your team.
   - **Campo** (Field): the data that changed (for example, **Correo electrónico** — email, **Teléfono** — phone, **Tratamiento** — salutation, **Empresa** — company, **Campos personalizados** — custom fields, **Estado del correo** — email status, or **Etiquetas** — tags).
   - **Antes** (Before) and **Después** (After): the old and the new value. An empty value shows as **(vacío)** (empty), and yes/no data as **Sí** or **No**. For tags you'll see **Etiqueta añadida** (Tag added) or **Etiqueta eliminada** (Tag removed).
4. **Change page or number of rows.** With the controls below the table you can see 10, 25, 50 or 100 changes per page (25 by default).

If there are no changes yet, you'll see *"Aún no hay cambios registrados"* (No changes recorded yet). This way your team can check a changed detail without having to ask who touched it.

## How to turn opt-in on or off

1. **Open the opt-in window.** In the person's profile, click "Editar Opt In" (Edit opt-in).
   ![Editar Opt In window with the universal acceptance and the communication channels](img/como-activar-o-desactivar-el-opt-in-01.webp)

2. **Check or uncheck the consents.**
   - **Aceptación de terminos y Condiciones Universal** (universal terms acceptance): checks everything and locks the other options.
   - **Aceptación de terminos condiciones** (terms acceptance).
   - **Aceptación de comunicaciones de marketing** (marketing communications acceptance): checks or unchecks all channels at once.
   - **Recibir comunicaciones por** (receive communications by), channel by channel: email, sms, whatsapp, voice and direct_mail (postal mail).

3. **Save.** Click "Guardar" (Save). This way your sends respect what the person agreed to.

When you finish you will see *"El Opt In se ha cambiado correctamente"* (Opt-in changed successfully). The profile's **Opt in** card shows **Sí** (Yes) if there is consent on at least one channel (hover to see which), and the **Contacto** tab shows **Opt In WhatsApp**, **Opt In Email** and **Opt In SMS**.

> **Important:** while **Aceptación de terminos y Condiciones Universal** is checked, the other options are locked. To remove a channel, uncheck it first.

> **Can it be undone?** Yes. Open "Editar Opt In" again and change the boxes.

## How to delete a person

**One person, from their profile:**

1. **Open the profile and click "Borrar" (Delete).**
2. **Confirm.** In the *"Eliminar persona"* / *"¿Estás seguro que deseas eliminar esta persona?"* (Delete person / Are you sure you want to delete this person?) window, confirm.

You will see *"La persona se ha eliminado correctamente"* (Person deleted successfully) and return to **Personas**. If the person had subscriptions with Débito Recurrente Bancario or Recurrent Payments, they are cancelled immediately in that payment gateway.

**Several people, from the list:**

1. **Check the rows.** Check at least one row, or select the whole database.
2. **Choose Delete.** Click "Acciones" (Actions) and choose "Eliminar" (Delete). Confirm *"¿Estás seguro de que deseas eliminar a las personas seleccionadas?"* (Are you sure you want to delete the selected people?).
3. **If you chose the whole database, confirm in writing.** *"[CUIDADO] Zona de peligro"* ([CAUTION] Danger zone) appears and you must type `borrar_toda_la_base` to confirm.

You will see *"El proceso de borrado de leads ha comenzado, ten en cuenta que puede demorar unos minutos en completarse."* (Deletion has started; it may take a few minutes.)

> **Can it be undone?** No. *"Esta acción es irreversible. Eliminará permanentemente a la persona, junto con todas sus acciones, eventos, transacciones y suscripciones asociadas."* (This action is irreversible. It will permanently delete the person, with all their actions, events, transactions and subscriptions.) If you only want to stop contacting them, turn off their opt-in instead.

> **Important:** avoid deleting people who have or have had transactions or subscriptions: deleting them also deletes all their transactions and subscriptions, and you lose their history.

## How to see a person's transactions and subscriptions

1. **Open the profile.** In **Personas**, click the person's **ID**.

2. **Check the summary.** The **Contacto** tab shows the cards **Total transacciones** (total transactions), **Valor de transacciones** (transaction value), **Valor Medio** (average value), **Ingresos por suscripciones** (subscription revenue) and **Scoring**.

3. **Open the Transacciones tab.** You will see each payment with **ID**, **Fecha** (date), **Tipo de frecuencia** (frequency type), **Estado** (status), **Valor** (value), **Pasarela de pago** (payment gateway), **Metodo de pago** (payment method), **Email**, **Widget**, **Campaña**, **URL**, **Campaign Code** and **UTM campaign**. In each row's menu, **Detalles** (Details) opens the transaction in a new tab, and **Reembolsar** (Refund) appears only on successful transactions in gateways that allow refunds.
   ![Profile Transacciones tab with the person's payment list](img/como-ver-las-transacciones-y-suscripciones-de-una-persona-03.webp)

4. **Open the Subscripciones tab.** In *"Lista de Subscripciones"* (Subscription list) you will see **ID de subscripción** (subscription ID), **Monto** (amount), **Estado** (status) and **Fecha de creación** (creation date).

## What reminders and notes are for and how to use them

**Reminders: so you don't forget a follow-up.** You schedule an alert about the person and, on the date, AFRUS sends an email to you (the user who created it) with the person's name, email and phone and your message.

1. **Create the reminder.** In the profile, **Recordatorios** tab, click "Crear recordatorio" (Create reminder).
2. **Fill it in.** Write **Nombre** (name) and **Mensaje** (message), choose the date in **Seleccionar Fecha** (Select date) and the time, and save.

You will see *"El recordatorio se ha creado correctamente"* (Reminder created successfully). *"Lista de recordatorios"* (Reminder list) shows **ID**, **Nombre**, creation date and **Estado** (status), with filters by **Estado** (**Creado** — created, **Completado** — completed, **Programado** — scheduled, **Todos** — all) and by dates. Each row can be edited or deleted. AFRUS checks reminders every 10 minutes, so the email may arrive up to about 10 minutes after the chosen time; once sent, the status changes to **Completado**.

**Notes: to record what already happened.** They let you log an interaction that already took place with the person, so your whole team has the context.

1. **Create the note.** In the profile, **Notas** tab, click "Crear nota" (Create note).
2. **Fill it in.** Choose the **Categoría** (category: **General**, **Correo** — email, **Teléfono** — phone, or **Reunión** — meeting) and **Fecha** (date), and write the **Descripción** (description, up to 500 characters).
3. **Save.** Click "Crear nota".

You will see *"La nota se ha creado correctamente"* (Note created successfully). *"Lista de notas"* (Note list) shows **Responsable** (who created it), **Fecha**, **Categoría** and **Nota**; you can filter by category, update and delete notes.

## What you see in the Contacto tab

The **Contacto** (Contact) tab gathers the person's data. Besides the usual details, you'll see:

- **In Información Básica** (Basic Information): **Tratamiento** (Salutation: **Sr.**, **Sra.** or **Sres.** — Mr, Mrs, Sirs) and **Género** (Gender: **Masculino** or **Femenino** — Male, Female). You choose them with "Editar" (Edit).
- **In Más información** (Additional Information): **Empresa** (Company) and **Sitio web** (Website), with "-" if empty, and **Estado del lead** (Lead Status), which shows the person's status in color. Hover over it to see what it means (see "Data and statuses").
- **Métodos de pago** (Payment Methods): each saved card of the person appears as a panel with the brand's logo and name and the last 4 digits. Open it to see **Número de tarjeta** (Card Number), **Fecha de vencimiento** (Expiration Date) and **Pasarela de pago** (Payment Gateway). If the brand isn't recognized, you'll see **No especificado** (Not specified). Only cards the gateway has stored and that can be reused appear; if there are none, you'll see *"No hay métodos de pago registrados"* (No registered payment methods).
<!-- captura pendiente: que-datos-ves-en-la-pestana-contacto-01 — pestaña Contacto con Información Básica (Tratamiento, Género) y Más información (Empresa, Sitio web, Estado del lead con su explicación al pasar el ratón) -->
<!-- captura pendiente: que-datos-ves-en-la-pestana-contacto-02 — tarjeta Métodos de pago con un panel abierto (Número de tarjeta, Fecha de vencimiento, Pasarela de pago) -->

If your organization has Compliance, you'll see the **Compliance** card in the profile header and, in this tab, the **Donor verification** card with the "Verify donor" button (see [How to verify a person from their profile](../follow-up/compliance-guide.en.md#how-to-verify-a-person-from-their-profile)).

If, when saving changes in "Editar", you see *"Este correo ya está en uso por otro contacto"* (This email is already used by another contact), that email already belongs to another person in your database: look for them in the list before continuing.

## Where to see custom field information

- **In the profile:** **Contacto** tab, **Más información** (More information) card, **Información Personalizada** (Custom information) section. Each field appears with its value, or "-" if empty. The section only appears if the person has any custom field.
- **When creating or editing:** they are filled in the **Información Personalizada** section of "Crear persona" or "Editar" (Edit, in the **Contacto** tab).
- **In the export:** they come out as columns when downloading with **Base de datos en tiempo real**.
- **Where they are defined:** in **Ajustes de Organización > Campos personalizados**.

## How to send personalized links to a person

**Before you start:** your organization needs a Business profile with a URL and a default donation widget.

1. **Open the payment link box.** In the person's profile, **Contacto** tab, find the **Link de pago** (payment link) box. The person's name and email are already filled in.
   ![Link de pago box in the profile Contacto tab](img/como-enviar-links-personalizados-01.webp)

2. **Choose the frequency.** In **Seleccionar la frecuencia** (Select frequency), choose **Único** (one-time) or **Mensual** (monthly).

3. **Set the amount.** Type the **Monto** (amount, greater than 0) or turn on **Valor abierto** (open amount) so the person chooses how much to give.

4. **Personalize the message.** Write the **Mensaje personalizado** (personalized message). A warm message makes a donation more likely.

5. **Set an expiry date (optional).** Check **Caducar enalce** (expire link) and choose the date and time.

6. **Send.** Click "Enviar" (Send) and confirm *"Desea enviar el link de pago?"* (Do you want to send the payment link?).

When you finish you will see *"¡Link de pago creado con éxito!"* (Payment link created successfully!) and *"Link de pago enviado exitosamente al siguiente correo: …"* (Payment link sent to the following email: …). The link leads to your Business profile page.

- From the profile, the link is sent only by email, to the person's email address.
- Sending the link registers the person in the default widget.
- **Another option:** to send a free-form email to the person, use the "Mensaje por email" (Email message) button (see "How to send an email to a person").

## How to create a new transaction and a new subscription from a person's profile

### New transaction

1. **Open the window.** In the profile, click "Nueva transacción" (New transaction).

2. **Choose the type and click "Continuar" (Continue).**
   - **Electrónica** (Electronic — *"Pagos con tarjeta, Paypal u otros medios digitales"*: card, PayPal or other digital payments): charges a saved card of the person or another configured method.
   - **Manual** (*"Pagos en efectivo, consignación, billetera o cheque"*: cash, deposit, wallet or check): records a payment you already received outside AFRUS.

3. **Fill in the details.**
   - For **Electrónica**: **Método de pago** (payment method — the most recently used card appears first, marked **Usado recientemente**, recently used), **Monto** (amount), **Moneda** (currency), **Campaña** and **Widget**. Cards saved in AvalPay or CardNet appear in the profile's **Métodos de pago**, but they are not offered here for charging.
   - For **Manual**: **Método de pago** (**Efectivo** — cash, **Cheque** — check, **Transferencia** — transfer, or **Billetera digital** — digital wallet), **Monto**, **Moneda**, **Referencia (Opcional)** (reference, optional), **Fecha de transacción** (transaction date), **Fecha de registro en afrus** (date recorded in AFRUS), **Campaña** and **Widget**. If the widget is a product widget, you choose products and quantities and the amount is calculated automatically.
   - The **Widget** is chosen after the **Campaña**.

4. **Create the transaction.** Click "Crear transacción" (Create transaction).

You will see *"La transacción se ha creado correctamente"* (Transaction created successfully).

> **Important:** the **Electrónica** option is available if the person has a saved card in a gateway that allows manual charges, or if your organization can issue Pix or boleto (Brazil only; see "How to create a one-off Pix or boleto from a person's profile"). If neither applies, **Electrónica** is disabled with a notice that no payment gateways are configured; in that case you can record a payment already received with **Manual**.

### New subscription

1. **Open the window.** In the profile, click "Nueva suscripción" (New subscription); the *"Nueva subscripcion"* window opens.

2. **Choose the payment method and amount.** In **Metodo de pago** choose a saved card of the person or another configured method, and type the **Monto** (required, greater than 0). Cards saved in AvalPay or CardNet are not offered here.

3. **Choose the charge day, if shown.** If the card uses AFRUS's recurring engine, choose **Fecha automática (recomendada)** (automatic date, recommended), **Fecha de creación de la suscripción** (subscription creation date) or **Fecha de cobro** (charge date: a day from 1 to 28).

4. **Link the campaign and widget.** Choose **Campaña** and then **Widget**, so the subscription counts in their results.

5. **Create the subscription.** Click "Crear subscripcion" (Create subscription).

You will see *"La subscripción se ha creado correctamente"* (Subscription created successfully) and it appears in the **Subscripciones** tab.

> **Important:** in this window, the **Modo enhanced** (enhanced mode) and **Modo de reintentos** (retry mode) options are not saved: the subscription is created without them. For now there is no alternative in this window.

## How to create a one-off Pix or boleto from a person's profile

> **Only for organizations in Brazil:** Pix and boleto are Brazilian payment methods, so this option only applies to organizations operating in that country.

Use it when a person wants to make a one-off donation with Pix or boleto (Brazilian bank slip) and asks you directly, even if they have no saved card.

**Before you start:**
- For Pix, your organization needs an active Pix gateway (Infopago or Pagar.me v5). For boleto, Pagar.me v5 must be active.
- Your user needs permission to operate bank transactions. If you don't see Pix or boleto, ask your organization's administrator for access.
- The person needs a CPF or CNPJ registered in their profile.

1. **Open the window.** In the person's profile, click "Nueva transacción" (New transaction).
   ![Person's profile with the Nueva transacción button](img/como-crear-un-pix-o-boleto-puntual-01.webp)

2. **Choose "Electrónica" (Electronic) and click "Continuar" (Continue).** The card says *"Pix o boleto disponibles, aunque no haya tarjeta guardada."* (Pix or boleto available, even with no saved card.)
   ![Nueva transacción window with the Electrónica option selected and the Continuar button](img/como-crear-un-pix-o-boleto-puntual-02.webp)

3. **Open the payment method.** In the **Transacción electrónica** (Electronic transaction) window, open **Método de pago** (Payment method).
   ![Transacción electrónica window with Método de pago, Monto, Moneda, Campaña and Widget](img/como-crear-un-pix-o-boleto-puntual-03.webp)

4. **Choose Pix or Boleto bancario.** You'll see the person's saved cards (if any), **Pix** and **Boleto Bancario**, each with its gateway name.
   ![Método de pago list with a saved card, Pix and Boleto Bancario](img/como-crear-un-pix-o-boleto-puntual-04.webp)

5. **Fill in the details.** **Monto** (Amount), **Campaña** (Campaign) and **Widget** are required; the currency is BRL.
   - **If you chose Pix:** if your organization has two Pix gateways, choose one in **Pasarela de Pix** (Pix gateway); with only one, it's used directly. In **Expira en** (Expires in) you can leave **Predeterminado de la organización** (Organization default) or choose **1 hora**, **6 horas**, **24 horas**, **3 días** or **7 días** (1 hour, 6 hours, 24 hours, 3 days, 7 days); the expiry is shown in São Paulo time. Click "Generar Pix" (Generate Pix).
   ![Pix form with Pasarela de Pix, Expira en and the Generar Pix button](img/como-crear-un-pix-o-boleto-puntual-05.webp)
   - **If you chose boleto:** check the **Vencimiento** (Due date; by default, today + 3 days) and click "Generar boleto y enviar" (Generate boleto and send).
   ![Boleto bancario form with Vencimiento and the Generar boleto y enviar button](img/como-crear-un-pix-o-boleto-puntual-06.webp)

When you finish:
- **Pix:** you'll see the copy-and-paste Pix key with its expiry date, and you can copy it with "Copiar clave" (Copy key) or send it with "Enviar al donante" (Send to donor). When sending, you choose the **Canal** (Channel): **Email** (AFRUS writes the email in the donor's language and adds the key) or **WhatsApp**, if your organization has WhatsApp Business connected and at least one template approved by Meta without an image, video or document header. With WhatsApp you choose the **Plantilla** (Template), fill in each variable (the "Usar código Pix" — Use Pix code — button inserts the key), check the **Vista previa** (Preview) and send. The donation appears as a pending Pix in the person's **Transacciones** and is marked as paid on its own when the gateway confirms the payment.
- **Boleto:** the person receives the boleto by email through the **Boleto: envío del boleto** autoresponder. You'll see the digitable line, the PDF and the option to resend the email.

> **Can it be undone?** Not from AFRUS. If it isn't paid, the Pix expires at the end of its period and the boleto is cancelled 3 days after the due date.

> **Keep in mind:**
> - A new one-off donation is created. Don't use it for a monthly donor's overdue month: for that, generate a boleto from the subscription (see the Subscriptions guide) or apply the donation to the subscription (see "How to apply a one-off donation to a subscription").
> - If the charge can't be created, the reason appears in red and nothing is created. The most common one: the person has no CPF or CNPJ registered. Register it in their profile and try again.
> - If the gateway doesn't respond, you can click the button again: the same window never creates a second charge. If the gateway doesn't confirm the boleto, don't issue another one: it's checked automatically.

## How to send an email to a person

1. **Open the window.** In the person's profile, click "Mensaje por email" (Email message).
   ![Person's profile with the Mensaje por email button](img/como-enviar-un-correo-al-donante-01.webp)

2. **Write the subject and the message.** In the **Enviar un mensaje al donante** (Send a message to the donor) window, fill in **Asunto del email** (Email subject) and **Mensaje** (Message). The text is sent exactly as written, as plain text; if you paste a link, it will be clickable.
   ![Enviar un mensaje al donante window with Asunto del email, Mensaje and the Enviar button](img/como-enviar-un-correo-al-donante-02.webp)

3. **Send.** Click "Enviar" (Send). The window tells you whether the email was queued, not sent (with the reason) or failed.

When you finish, each send is recorded in the person's **Eventos** (Events) tab.

> **Keep in mind:** from the profile, this message is sent by email only. WhatsApp is only available to send the key of a pending Pix with "Enviar al donante", using a template approved by Meta (see "How to create a one-off Pix or boleto from a person's profile" and, in the Transactions guide, "How to resend the Pix key of a pending donation").

> **Keep in mind:** the message is only sent if the person accepted the channel and can be contacted. Common reasons it isn't sent: no email, their email bounced, or they asked not to receive emails. If the window says the send couldn't be confirmed, check **Eventos** before sending it again.

## How to apply a one-off donation to a subscription

Use it when a monthly donor paid the month with a separate one-off donation (for example, in Brazil, a Pix on your donation page). This way the month is paid and the donation counts only once.

**Before you start:** it only works with an approved, non-refunded one-off donation from the same person and in the same currency as the subscription, and only for the current month and the two previous ones.

1. **Open the donation's menu.** In the person's profile, **Transacciones** (Transactions) tab, click the three dots on the **Única** (One-off) donation and choose **Aplicar a una suscripción** (Apply to a subscription).
   ![Transacciones tab with a one-off donation's menu open and the Aplicar a una suscripción option](img/como-aplicar-una-donacion-a-una-suscripcion-01.webp)

2. **Choose the charge and confirm.** In the **Aplicar donación a una suscripción** (Apply donation to a subscription) window, choose the subscription charge you want to settle (only unpaid charges from the same month as the donation appear), write a reason and confirm.
   ![Aplicar donación a una suscripción window](img/como-aplicar-una-donacion-a-una-suscripcion-02.webp)

When you finish, the one-off donation becomes that month's charge. That month's pending card charge and its retries are cancelled, and no new donation is created. If the amounts differ, the donation keeps its own amount.

> **Keep in mind:** if the person has no unpaid subscription charges in that donation's month, the window says so (*"Este donante no tiene cobros de suscripción impagos en el mes de esta donación"* — this donor has no unpaid subscription charges in this donation's month) and there's nothing to apply.

---

## Data and statuses

| Data | Values |
|---|---|
| **Tipo** (Type) | **Lead**, **Activo** (Active), **Recurrente** (Recurring) |
| **Estado del lead** (Lead Status) | **Lead**, **Donante** (Donor), **Recurrente** (Recurring), **Abandonado** (Abandoned), **Comprador** (Buyer), **Inactivo** (Dropped), **Permanente** (Permanent), **Bloqueado** (Locked), **Anónimo** (Anonymous), **Fraude** (Fraud), **Rechazado** (Rejected) |
| Email status | **No verificado** (Not verified), **Verificado** (Verified), **Soft Bounce**, **Hard Bounce**, **Opt Out**, **Deshabilitado** (Disabled) |
| List columns | **ID**, **Nombre**, **Correo electrónico**, **Fecha**, **Tipo**, **Scoring**, **Total de transacciones ($)**, **Campaña**, **Widget de origen**, **UTM Campaign de origen**, **Tags** |

> **What each type means:** **Lead** is a person with no transactions; **Activo** (Active) is a person with at least one transaction; and **Recurrente** (Recurring) is a person with a subscription.

**Tipo** and **Estado del lead** are different data: **Tipo** is the label in the profile header and the list filter; **Estado del lead** is shown under **Más información** in the **Contacto** tab. When you hover over the status, AFRUS explains what it means:

| Estado del lead | What it means |
|---|---|
| **Lead** | Registered but hasn't made any donation yet |
| **Donante** (Donor) | Made at least one donation |
| **Recurrente** (Recurring) | Has an active recurring donation subscription |
| **Abandonado** (Abandoned) | Started a donation but didn't complete it |
| **Comprador** (Buyer) | Completed a purchase |
| **Inactivo** (Dropped) | Is no longer active or interacting |
| **Permanente** (Permanent) | Long-standing donor with sustained activity |
| **Bloqueado** (Locked) | The account was locked |
| **Anónimo** (Anonymous) | Donated anonymously without identifying data |
| **Fraude** (Fraud) | Flagged for fraudulent activity |
| **Rechazado** (Rejected) | The registration or donation was rejected |

If the email bounced, the profile shows *"Tiene Hard Bounce"* or *"Tiene Soft Bounce"*. If the person was marked as spam, the profile shows *"Esta persona fue marcada como spam y está oculta de listas, segmentos, exportaciones y envíos."* (This person was marked as spam and is hidden from lists, segments, exports and sends.) with the "No es spam" (Not spam) button.

## Frequencies and timing

| What | When |
|---|---|
| People list | Updates when you open it or change a filter; the initial range is the current month |
| Download with **Datos analizados** | Every 24 hours |
| Files in **Data > Descargas** | Available for 7 days |
| Export and bulk delete | In the background; may take a few minutes |
| Reminders | AFRUS checks them every 10 minutes |

## Frequently asked questions

**Why does the list show fewer people than I expected?**
When you open it, the date range is the current month. Apply any filter or search (the range changes to **ALL**) or adjust the date bar.

**Why don't totals match with and without "Solo contactables"?**
Because that filter leaves out hard bounces, unsubscribes and disabled emails.

**Can I send the payment link by WhatsApp from the profile?**
No. From the profile, the link is sent only by email, to the person's email address.

**Why don't I see Pix or boleto in "Nueva transacción"?**
Pix and boleto only apply to organizations in Brazil. Also, your user needs permission to operate bank transactions, and your organization needs an active Pix or boleto gateway. Ask your organization's administrator for help.

**Where can I see what was sent to a person?**
In the **Eventos** (Events) tab of their profile.

**Can I see who changed a person's email?**
Yes. In the profile's **Historial** (History) tab you'll see the date, who made the change, and the old and new email.

**Can I send a WhatsApp to a person from their profile?**
Only to send them the key of a pending Pix, with "Enviar al donante" and a template approved by Meta. "Mensaje por email" only sends emails.

**Why can't I create or edit people?**
If your account has the **Donación Segura** (Secure Donation) role, in Personas you can only view and export. If you need more, talk to your CSM. Otherwise, ask your organization's administrator to check your user's permissions.

**Why don't I see one of the person's cards when charging from "Nueva transacción"?**
Cards saved in AvalPay or CardNet are shown in **Métodos de pago**, but they can't be used to charge from the profile.

**Can I recover a person I deleted?**
No. Deleting is permanent and includes their events, transactions and subscriptions.

---

> **[Back to section index](./README.md)** · **[Back to main index](../README.md)**

*Last updated: 2026-12-21*
