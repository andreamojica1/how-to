# Recurrence service guide

With this guide you will know what the Recurrence service is, what it is for, how to set when your recurring donations are charged and what happens when a charge fails, and how to turn on manual mode.

*Module: Configuración (Settings) · Menu: **Configuración > Pagos > Servicio de recurrencia** · Audience: organization administrators*

> **About the labels in this guide:** buttons, fields and menus are written exactly as they appear in the Spanish version of the console, with an English explanation where it helps.

---

## What the Recurrence service is

**It's the screen where you set how AFRUS makes the automatic charges of your monthly and recurring donations.** On screen it appears with the title **Configuración del Motor de Recurrencia** (Recurrence engine settings).

The screen has two parts:
- **Cuándo se cobra** (When to charge): on which days of the month charges are made.
- **Qué pasa si un cobro falla** (What happens if a charge fails): how many times and on which days it's tried again.

If you changed something from the original settings, you'll see the **Personalizada** (Custom) label at the top right.

> **Important:** these settings apply to the recurring donations that AFRUS charges. If your gateway charges subscriptions on its own (for example Stripe, PayU or Pagar.me), the gateway decides when to charge.

**Frequencies:** the periodicity is no longer set here. Each subscription is charged with the frequency the donor chose on the form (monthly, quarterly, semi-annual or annual). The frequencies you offer are chosen in each widget.

## What it is for

- **Choosing when to charge:** with **Standard** mode, on your organization's billing days (**Charities**) or only when your organization creates the charge (**Manual**).
- **Deciding what happens if a charge fails:** how many times it's tried again within the month and on which days.
- **Going back to the original settings** with a single button if something doesn't convince you.

## Before you start

- **You need access to Configuración** (Settings) of your organization. To open it, click your user icon (top right) and choose **Ajustes de organización** (Organization settings).
   ![User menu open with the Ajustes de organización option](img/como-abrir-ajustes-de-organizacion-01.webp)
- **Changes are not immediate:** the screen says *"Los cambios se aplicarán a los próximos ciclos de cobro."* (Changes will apply to the next billing cycles.)

---

# Step by step

## How to set up the Recurrence service

1. **Open the screen.** Go to **Configuración > Pagos > Servicio de recurrencia**. You'll see the title **Configuración del Motor de Recurrencia** with the **Cuándo se cobra** and **Qué pasa si un cobro falla** sections.
   ![Configuración del Motor de Recurrencia screen with Modo mejorado, Días de cobro (Charities) and Modo de reintento](img/como-configurar-el-servicio-de-recurrencia-01.webp)

2. **Choose when to charge.** In **Modo mejorado** (Enhanced mode), choose **Standard**, **Charities** or **Manual**. Next to it you'll see an explanation of each option.
   - **Charities** (recommended): charges move to your organization's billing days.
   - **Manual:** AFRUS doesn't create or retry charges (see "How to turn on manual mode").
   ![Modo mejorado list open with Standard, Charities and Manual](img/como-configurar-el-servicio-de-recurrencia-02.webp)

3. **If you chose Charities, select the billing days.** In **Días de cobro (Charities)** (Billing days), select the days of the month when charges will be made (between 1 and 28). Each month, the charge moves to the closest billing day before the previous charge's day, until it reaches the earliest one, where it stays. For example, with days 1, 10 and 15, a donor who joined on the 20th is charged on the 15th, then the 10th and then the 1st of each month.

4. **Decide what happens if a charge fails.** In **Modo de reintento** (Retry mode), choose **Charities retries** (recommended) or **Standard retries**. With **Charities retries**, a failed charge is retried only within the same month; if the month ends without a successful charge, that month isn't charged later.
   ![Modo de reintento list open with Charities retries and Standard retries](img/como-configurar-el-servicio-de-recurrencia-03.webp)

5. **Set the retries.**
   - **Días de reintento** (Retry days): choose **Días consecutivos** (Consecutive days: retried on the days after the failed charge, one per day) or **Fechas específicas** (Specific dates).
   - **Reintentos por ciclo** (Retries per cycle): how many times it's retried, not counting the original charge. For example, 4 retries are up to 5 attempts in the cycle.
   - **Reintentos entre días de cobro** (Retries between billing days; Charities only): how many retries in a row are made after each billing day before the next retry moves to the next billing day.
   ![Días de reintento list open with Días consecutivos and Fechas específicas](img/como-configurar-el-servicio-de-recurrencia-04.webp)

6. **Save the changes.** Click "Guardar" (Save). They'll apply to the next billing cycles.

> **Can it be undone?** Yes. You can change the options whenever you want, or click "Restaurar valores por defecto" (Restore defaults) to go back to the original settings.

> **Keep in mind:** with **Charities retries**, after 12 consecutive months without a successful charge, the subscription is cancelled automatically.

## How to turn on manual mode

Use it if your organization wants to decide itself when each month is charged, instead of AFRUS charging on its calendar.

1. **Open the screen.** Go to **Configuración > Pagos > Servicio de recurrencia**.
   ![Modo mejorado list open with Standard, Charities and Manual](img/como-activar-el-modo-manual-01.webp)

2. **Choose Manual.** In **Modo mejorado**, choose **Manual**. The screen explains: *"El motor no crea ni reintenta cobros. Alguien de tu organización crea el cobro de cada mes. Si nadie lo hace, el mes no se cobra."* (The engine doesn't create or retry charges. Someone in your organization creates each month's charge. If nobody does, the month isn't charged.) The retries section says it doesn't apply in this mode.
   ![Modo mejorado set to Manual with its explanation and the Guardar and Restaurar valores por defecto buttons](img/como-activar-el-modo-manual-02.webp)

3. **Save.** Click "Guardar". A message tells you the new mode is being applied to subscriptions in the background.

> **Can it be undone?** Yes, you can go back to **Standard** or **Charities** whenever you want. The next charge will be on the next billing day, and **the months skipped in manual mode are never charged afterwards**.

> **Keep in mind:**
> - When you switch to manual, the subscriptions' future scheduled charges are cancelled. Charges dated today or earlier and boletos are left as they are.
> - In manual mode, a declined charge only fails that charge: it isn't retried and it doesn't pause or cancel the subscription.
> - **Pix Automático** subscriptions (Brazil only) are charged by their gateway on a fixed date and can't be in manual mode.
> - Only turn on this mode if your organization has already defined how it will create each month's charge. If in doubt, check with the AFRUS team before changing it.

---

## Frequently asked questions

**What time are charges made?**
They start at 5 a.m., but they're processed in queues and the time may vary a little.

**Where do I choose whether a donation is monthly, quarterly, semi-annual or annual?**
Not on this screen anymore. Each subscription is charged with the frequency chosen on its form. The frequencies you offer are set in each widget.

**How many times is a failed charge retried?**
It depends on **Reintentos por ciclo**. The number doesn't count the original charge: 4 retries are up to 5 attempts in the cycle.

**Do the changes affect existing subscriptions?**
Yes, starting with the next billing cycles.

**What happens to the months that weren't charged in manual mode?**
They aren't charged later, not even if you go back to Standard or Charities.

---

> **[Back to section index](./README.md)** · **[Back to main index](../README.md)**

*Last updated: 2026-12-02*
