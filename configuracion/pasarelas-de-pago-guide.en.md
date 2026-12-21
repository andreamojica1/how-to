# Payment gateways guide

This guide explains what payment gateways are in AFRUS, why you need them, how to read the gateways screen, how to turn on Cover Your Cost so donors can cover the fee, and how to ask for a gateway to be connected or changed.

*Module: Configuración (Settings) · Menu: **Configuración > Pagos > Pasarelas de pago** (Payments > Gateway Payments) · Audience: admin and fundraising teams*

> **About the labels in this guide:** buttons, fields and menus are written exactly as they appear in the Spanish version of the console, followed in parentheses by the label you see in the English version.

---

## What payment gateways are

**A payment gateway is the service that charges your organization's donations.** It processes the card, Pix, boleto or other payment method the donor uses.

Gateways are set up once for your whole organization, in **Configuración > Pagos > Pasarelas de pago**. To open **Configuración** (Settings), click your user icon (top right) and choose **Ajustes de organización** (Organization settings).

The screen is titled **Pasarelas de Pago** (Payment Gateways), with the text *"Configure your payment gateway integrations."* Each gateway shows in a row with:
- its name and logo;
- its status: **Configurada** (Configured: already connected for your organization) or **No configurada** (Not configured);
- the "Configurar" (Set up) button, which opens that gateway's window;
- for Itaú and PTESA, also the "Registros" (Logs) button.

Some new gateways carry the **Beta** label.

![Pasarelas de pago screen with the gateway list, each status and the Configurar button](img/que-son-las-pasarelas-de-pago-01.webp)

> **Important:** the list only shows if your user has permission to manage your organization's payment gateways. If the screen is empty, ask an administrator of your organization for access.

## What they are for

- **Charging the donations from your forms.** A donation form (widget) can only offer the gateways your organization has connected.
- **Deciding which payment methods the donor sees.** What the donor sees depends on the gateways you turned on and what you choose in each form.
- **Offering payments by country and currency.** In each country of the form, only the connected gateways that accept that country's currency appear.
- **Letting the donor cover the fee (Cover Your Cost).** It is set up in each gateway.

**Keep in mind about payment methods:**
- Pix, boleto and cash are Brazilian payment methods and are only offered for one-time donations. The exception is Pix with InfoPago, which also supports monthly donations.
- Some payment methods stay **pending** until the gateway or the bank confirms the payment. That's why a donation can first show as pending and change later.

Once a gateway is connected, you choose it in each form, in the **Medio de pago** (Payment method) block of the editor. The Widgets guide explains how.

## New gateways: CardNet and AvalPay

- **CardNet** (Dominican Republic) is now available in the gateway list.
- **AvalPay** can work with a single credential or, if AFRUS sets it up that way for your organization, with three separate credentials: one to save the card, one for the first charge and one for recurring charges. In that case, the AvalPay window shows the **Credencial de tokenización** (Tokenization credential), **Credencial de primer cobro (inmediato)** (First (immediate) charge credential) and **Credencial de cobros recurrentes** (Recurring charges credential) blocks.

To connect either one, ask the AFRUS team (see "Connecting or changing a gateway").

> **Keep in mind:** cards saved with CardNet or AvalPay can't be charged from the person's profile (with **Nueva transacción** / New transaction or **Nueva suscripción** / New subscription).

---

# Step by step

## How to turn Cover Your Cost on or off

With Cover Your Cost, the donor can pay a little more to cover the gateway fee. That way your organization receives the full donation amount.

**Before you start:** AFRUS has to turn on Cover Your Cost for your organization. If you don't see the **Cover Your Cost** section when you open a gateway, write to us to turn it on.

1. **Open the gateway.** Go to **Configuración > Pagos > Pasarelas de pago** and, on the row of the gateway where you want to offer it, click "Configurar" (Set up).
   ![Gateway window with the Cover Your Cost section and the Activar Cover Your Cost switch](img/como-activar-o-desactivar-cover-your-cost-01.webp)
   - At the top you'll see the gateway's credentials. For security, keys that are already saved can't be viewed: they show empty, with `********` and the message *"Saved. For security it cannot be viewed; leave it empty to keep it or type a new one to replace it."* **Leave them alone:** if you leave them empty, they're kept.

2. **Turn the option on.** In the **Cover Your Cost** section, turn on **Activar Cover Your Cost** (Enable Cover Your Cost).

3. **Enter the gateway fee.** In **Comisión de pasarela (%)** (Gateway fee (%)), enter the percentage that gateway charges you (minimum 0.01). The **Comisión AFRUS (%)** (Afrus fee (%)) is shown for reference only; it can't be changed. Below it, the screen reminds you that the percentage is approximate: to make sure 100% of the donation reaches you, the donor is charged a slightly higher, rounded total.

4. **Choose how the donor sees it.** **Preseleccionar la opción para el donante** (Pre-select the option for the donor) comes turned on. On, the donor sees the switch already enabled and can decline it. Off, they see it disabled and have to turn it on if they want.

5. **Save.** Click "Guardar" (Save). You'll see *"Payment gateway updated successfully"*. Repeat these steps in every gateway where you want to offer it.

When you're done, when the donor pays with that gateway, in the last step of the form they see the *"Cubrir el 100% los costos de donación"* (Cover 100% of the donation costs) card, with their **Donación base** (Base donation), the **Costo aproximado de transacción** (Approximate transaction cost) and the **Total**. The total is calculated so that, after fees, your organization receives at least the donation amount. That's why the donor pays a bit more than the simple sum of the percentages.

**To turn it off:** open the gateway with "Configurar", turn off **Activar Cover Your Cost** and save. The percentage you had is kept: if you turn it back on, it reappears.

> **Can it be undone?** Yes. You can turn it on and off whenever you want.

**Keep in mind:**
- It's set up in each gateway, not in each form.
- The gateway fee plus the AFRUS fee must add up to less than 80%.
- If you see *"The Afrus fee could not be loaded. Please try again."*, the gateway can't be saved at that moment. Try again.
- If you see *"An error occurred. Please try again."* when saving, try again; if it happens again, write to us.

---

## Connecting or changing a gateway

To connect a new gateway (for example CardNet or AvalPay), change its credentials or turn on AvalPay's separate credentials, write to support@afrus.ai. The AFRUS team helps you with the activation and guides you through the setup. Once the gateway is connected, it shows as **Configurada** (Configured) in the list.

## Frequently asked questions

**Why doesn't my gateway show on the form?**
In each country of the form, only the connected gateways that accept that country's currency appear. Check that the gateway is **Configurada** and accepts that currency.

**What does "No configurada" (Not configured) mean?**
That gateway isn't connected for your organization yet. If you want to use it, write to support@afrus.ai.

**Can I see a key that's already saved?**
No. For security, a saved key is never shown again. If you leave it empty when saving, it's kept.

**Can I charge a card saved with CardNet or AvalPay from a person's profile?**
No. Those cards can't be charged with **Nueva transacción** (New transaction) or **Nueva suscripción** (New subscription) from the profile.

**Can I offer Pix for monthly donations?**
Only with InfoPago. With the other gateways, Pix is for one-time donations only.

**Is Cover Your Cost turned on in the form?**
No. It is turned on in each gateway, in **Configuración > Pagos > Pasarelas de pago**.

---

> **[Back to section index](./README.md)** · **[Back to main index](../README.md)**

*Last updated: 2026-12-21*
