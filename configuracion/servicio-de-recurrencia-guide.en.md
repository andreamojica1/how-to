# Recurrence service guide

With this guide you will know what the Recurrence service is, what it is for, how to set when your recurring donations are charged, what happens when a charge fails and when a subscription moves to Churn, how to read the example on the screen, how to restore the defaults and how to turn on manual mode.

*Module: Configuración (Settings) · Menu: **Configuración > Pagos > Servicio de recurrencia** (Payments > Recurrence Service) · Audience: organization administrators*

> **About the labels in this guide:** buttons, fields and menus are written exactly as they appear in the Spanish version of the console, followed in parentheses by the label you see in the English version.

---

## What the Recurrence service is

**It's the screen where you set how AFRUS makes the automatic charges of your monthly and recurring donations.** On screen it appears with the title **Configuración del Motor de Recurrencia** (Recurrence Engine Settings) and the text *"Configure the automatic charge behavior for your organization."*

The screen has three blocks:
- **Cuándo se cobra** (When donors are charged): on which days of the month charges are made.
- **Qué pasa si un cobro falla** (When a charge fails): how many times and on which days it's tried again, and how many cycles in a row can fail before the subscription moves to **Churn**.
- **Ejemplo con esta configuración** (Example with these settings): a table that shows how a donor's charges and retries would look with the options you chose, before you save.

At the top right you'll see a label: **Por defecto** (Default) if you use AFRUS's original settings, or **Personalizada** (Custom) if you changed something.

**Default values.** If you never changed the settings, the screen shows:
- **Modo mejorado** (Enhanced mode): **Charities**, with billing days **1, 7, 15 and 21**.
- **Modo de reintento** (Retry mode): **Charities retries**, with **Días consecutivos** (Consecutive days).
- **Reintentos por ciclo** (Retries per cycle): 4.
- **Reintentos entre días de cobro** (Retries between payment days): 2.
- **Ciclos fallidos antes de churn** (Failed cycles before churn): 12.

> **Important:** these settings apply to the recurring donations that AFRUS charges. If your gateway charges subscriptions on its own (for example Stripe, PayU or Pagar.me), the gateway decides when to charge.

**Frequencies:** the periodicity is no longer set here. Each subscription is charged with the frequency the donor chose on the form (monthly, quarterly, semi-annual or annual). The frequencies you offer are chosen in each widget.

## What it is for

- **Choosing when to charge:** with **Standard** mode, on your organization's billing days (**Charities**) or only when your organization creates the charge (**Manual**).
- **Deciding what happens if a charge fails:** how many times it's tried again within the month and on which days.
- **Deciding how many failed cycles in a row you accept** before a subscription moves to **Churn**.
- **Seeing an example of how charges would look** before saving, to avoid surprises.
- **Going back to the original settings** with a single button if something doesn't convince you.

## Before you start

- **You need access to Configuración** (Settings) of your organization. To open it, click your user icon (top right) and choose **Ajustes de organización** (Organization settings).
   ![User menu open with the Ajustes de organización option](img/como-abrir-ajustes-de-organizacion-01.webp)
- **Changes are not immediate:** the screen says *"Los cambios se aplicarán a los próximos ciclos de cobro."* (Changes will apply to the next billing cycles.)

---

# Step by step

## How to set up the Recurrence service

1. **Open the screen.** Go to **Configuración > Pagos > Servicio de recurrencia**. You'll see the title **Configuración del Motor de Recurrencia**, the **Por defecto** or **Personalizada** label and the **Cuándo se cobra**, **Qué pasa si un cobro falla** and **Ejemplo con esta configuración** blocks.
   ![Configuración del Motor de Recurrencia screen with Modo mejorado, Días de cobro (Charities) and Modo de reintento](img/como-configurar-el-servicio-de-recurrencia-01.webp)
   <!-- captura desactualizada: la pantalla ahora tiene tres bloques (incluye Ejemplo con esta configuración) y la etiqueta Por defecto / Personalizada -->

2. **Choose when to charge.** In **Modo mejorado** (Enhanced mode), choose **Standard**, **Charities** or **Manual**. Below it you'll see an explanation of the chosen option.
   - **Standard:** each charge stays on the same day of the month as the previous one (or on the subscription's fixed payment day, if it has one). It doesn't use your organization's billing days.
   - **Charities** (recommended): charges move to your organization's billing days.
   - **Manual:** AFRUS doesn't create or retry charges (see "How to turn on manual mode").
   - In **Standard** and **Charities**, if a day doesn't exist in the month (for example the 31st), the charge is made on the last day of the month.
   ![Modo mejorado list open with Standard, Charities and Manual](img/como-configurar-el-servicio-de-recurrencia-02.webp)

3. **If you chose Charities, select the billing days.** In **Días de cobro (Charities)** (Payment days (Charities)), select the days of the month when charges will be made (between 1 and 28). Each month, the charge moves to the closest billing day before the previous charge's day, until it reaches the earliest one, where it stays. For example, with days 1, 10 and 15, a donor who joined on the 20th is charged on the 15th, then the 10th and then the 1st of each month.
   - If you had saved a 29th, 30th or 31st, it shows in red with the message *"Los días de cobro deben estar entre 1 y 28."* (Payment days must be between 1 and 28.) Remove it and choose another day.
   - You must keep at least one day selected.

4. **Decide what happens if a charge fails.** In **Modo de reintento** (Retry mode), choose **Charities retries** (recommended) or **Standard retries**. In both cases, a failed charge is retried only within the same month; if the month ends without a successful charge, that month isn't charged later.
   - **Charities retries:** with consecutive days, after the retries between payment days, the next retry waits for the next billing day.
   - **Standard retries:** retries on the following days or on the dates you choose, without waiting for the billing days.
   - **If you chose Standard in step 2,** **Modo de reintento** is locked to **Standard retries** and greyed out, with the message *"En modo Standard solo se puede usar Standard retries. Para elegir otro modo de reintento, cambia el modo mejorado a Charities."* (Standard mode only allows Standard retries. To choose another retry mode, switch the enhanced mode to Charities.)
   ![Modo de reintento list open with Charities retries and Standard retries](img/como-configurar-el-servicio-de-recurrencia-03.webp)
   <!-- captura pendiente: como-configurar-el-servicio-de-recurrencia-05 — Modo mejorado en Standard con Modo de reintento fijo en Standard retries (gris) y su aviso -->

5. **Set the retries.** In **Días de reintento** (Retry days), choose how they're spread:
   - **Días consecutivos** (Consecutive days): retried on the days after the failed charge, one per day. Also set **Reintentos por ciclo** (Retries per cycle): how many times it's retried, not counting the original charge (for example, 4 retries are up to 5 attempts in the cycle).
   - **Fechas específicas** (Specific dates): in **Fechas específicas de reintento** (Specific retry dates), select the days of the month when a retry will be made (choose at least one). With this option, the retries per cycle don't apply.
   - **Reintentos entre días de cobro** (Retries between payment days) appears only with **Charities**, **Charities retries** and **Días consecutivos**: how many retries in a row are made after each billing day before the next retry moves to the next billing day. The retries per cycle still cap the whole cycle.
   ![Días de reintento list open with Días consecutivos and Fechas específicas](img/como-configurar-el-servicio-de-recurrencia-04.webp)

6. **Set the failed cycles before churn.** In **Ciclos fallidos antes de churn** (Failed cycles before churn), type how many billing cycles in a row can fail before the subscription moves to **Churn** (a whole number from 1 to 36; 12 by default). A successful charge resets the count. This way you decide how long AFRUS keeps trying to charge a donor whose card isn't working.
   <!-- captura pendiente: como-configurar-el-servicio-de-recurrencia-06 — bloque Qué pasa si un cobro falla con el campo Ciclos fallidos antes de churn y su texto de ayuda -->

7. **Check the example.** In **Ejemplo con esta configuración** (Example with these settings) you'll see a table with a donor whose card is declined on every attempt of the month: each row shows the **Día** (Day), the **Intento** (Attempt: **Cobro mensual** / Monthly charge, **Reintento 1** / Retry 1, **Reintento 2** / Retry 2…) and the **Motivo** (Why: for example *"Día de cobro"* / Payment day or *"Día siguiente al intento anterior"* / Day after the previous attempt). The last row shows the **Siguiente cobro mensual** (Next monthly charge) and why that month's retries end. The table changes as soon as you change an option, so you can check the result before saving.
   <!-- captura pendiente: como-configurar-el-servicio-de-recurrencia-07 — tarjeta Ejemplo con esta configuración con las columnas Día, Intento y Motivo -->

8. **Save the changes.** Click "Guardar" (Save). They'll apply to the next billing cycles. If a field is in red (for example a number out of range, with the message *"Ingresa un número entero entre…"* / Enter a whole number from…), the "Guardar" button stays grey until you fix it.

> **Can it be undone?** Yes. You can change the options whenever you want, or go back to the original settings (see "How to restore the defaults").

> **Keep in mind:**
> - When a subscription reaches the **Ciclos fallidos antes de churn**, it moves to the **Churn** status: it can no longer be charged and only comes back if the donor changes their payment method. From the subscription you can send them a link to register a new card (see the [Subscriptions guide](../suscripciones/suscripciones-guide.en.md)).
> - The on-screen explanation of **Charities retries** still says the subscription is cancelled after 12 months without a charge. What counts is the number you set in **Ciclos fallidos antes de churn**, and the subscription moves to **Churn**.
> - If AFRUS can't save the settings (for example, because one of your gateways doesn't support the chosen mode), you'll see a message with the reason and the previous settings are kept.
> - You can put a single subscription in a mode different from your organization's from its detail, in the **Modo de recurrencia** (Recurrence mode) section. We explain it in the [Subscriptions guide](../suscripciones/suscripciones-guide.en.md).

## How to restore the defaults

Use it if you changed the settings and want to go back to AFRUS's original ones.

1. **Open the screen.** Go to **Configuración > Pagos > Servicio de recurrencia**.

2. **Click "Restaurar valores por defecto"** (Restore defaults). It's at the bottom left, in red.

3. **Confirm.** Read the message *"¿Estás seguro de que deseas restaurar la configuración por defecto? Se eliminará tu configuración personalizada."* (Are you sure you want to restore the default configuration? Your custom configuration will be deleted.) and click "Confirmar" (Confirm). If you change your mind, click "Cancelar" (Cancel).
   <!-- captura pendiente: como-restaurar-los-valores-por-defecto-01 — diálogo de confirmación de Restaurar valores por defecto con los botones Cancelar y Confirmar -->

When you're done, the label at the top changes to **Por defecto** (Default) and the screen shows the default values.

> **Can it be undone?** Your custom settings are deleted. To get them back, you'll have to choose the options again and save.

## How to turn on manual mode

Use it if your organization wants to decide itself when each month is charged, instead of AFRUS charging on its calendar.

1. **Open the screen.** Go to **Configuración > Pagos > Servicio de recurrencia**.
   ![Modo mejorado list open with Standard, Charities and Manual](img/como-activar-el-modo-manual-01.webp)

2. **Choose Manual.** In **Modo mejorado**, choose **Manual**. The screen explains: *"El motor no crea ni reintenta cobros. Alguien de tu organización crea el cobro de cada mes. Si nadie lo hace, el mes no se cobra."* (The engine doesn't create or retry charges. Someone in your organization creates each month's charge. If nobody does, the month isn't charged.) Instead of the retries you'll see that those settings don't apply in manual mode, and **Ciclos fallidos antes de churn** and the example disappear (in manual mode a subscription doesn't move to Churn for lack of charges). The value you had saved is kept for when you go back to another mode.
   ![Modo mejorado set to Manual with its explanation and the Guardar and Restaurar valores por defecto buttons](img/como-activar-el-modo-manual-02.webp)

3. **Save.** Click "Guardar". A message tells you the new mode is being applied to your subscriptions in the background (sometimes it says how many).

> **Can it be undone?** Yes, you can go back to **Standard** or **Charities** whenever you want. The next charge will be on the next billing day, and **the months skipped in manual mode are never charged afterwards**.

> **Keep in mind:**
> - When you switch to manual, the subscriptions' future scheduled charges are cancelled. Charges dated today or earlier and boletos are left as they are.
> - In manual mode, a declined charge only fails that charge: it isn't retried and it doesn't pause or cancel the subscription.
> - **Pix Automático** subscriptions (Brazil only) are charged by their gateway on a fixed date and can't be in manual mode. Some gateways with a fixed charge date don't support it either: if that's your case, the screen tells you when you save.
> - Only turn on this mode if your organization has already defined how it will create each month's charge. If in doubt, check with the AFRUS team before changing it.

---

## Emails your donors receive

When you send a donor the link to update their card, AFRUS sends them an email, and another one to confirm when they update it. You can design those emails with your brand in **Correos de servicio** (Service emails). We explain it in the [Service emails guide](./correos-de-servicio-guide.en.md).

---

## Frequently asked questions

**What time are charges made?**
They start at 5 a.m., but they're processed in queues and the time may vary a little.

**Where do I choose whether a donation is monthly, quarterly, semi-annual or annual?**
Not on this screen anymore. Each subscription is charged with the frequency chosen on its form. The frequencies you offer are set in each widget.

**How many times is a failed charge retried?**
With **Días consecutivos**, it depends on **Reintentos por ciclo**: the number doesn't count the original charge, so 4 retries are up to 5 attempts in the cycle. With **Fechas específicas**, one retry is made on each date you selected.

**What happens when a subscription reaches the failed cycles before churn?**
It moves to the **Churn** status: it can no longer be charged and only comes back if the donor changes their payment method. A successful charge before reaching that number resets the count.

**Why can't I change the retry mode?**
Because you chose **Standard** in **Modo mejorado**. In that mode only **Standard retries** can be used. To choose another one, switch the enhanced mode to **Charities**.

**Why does a billing day show in red?**
Billing days must be between the 1st and the 28th. If you had saved a 29th, 30th or 31st, remove it and choose another day; until then, you can't save.

**Why doesn't the example match a specific donor?**
The example uses an imaginary donor in a 31-day month. It shows the logic of your settings; each donor's real dates depend on their billing day and the month.

**Do the changes affect existing subscriptions?**
Yes, starting with the next billing cycles.

**What happens to the months that weren't charged in manual mode?**
They aren't charged later, not even if you go back to Standard or Charities.

**Which email does the donor get if I don't design one?**
They get the AFRUS text. You can design your own in **Correos de servicio** (see the [Service emails guide](./correos-de-servicio-guide.en.md)).

---

> **[Back to section index](./README.md)** · **[Back to main index](../README.md)**

*Last updated: 2026-12-21*
