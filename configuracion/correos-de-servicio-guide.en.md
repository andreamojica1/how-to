# Service emails guide

With this guide you will know what Service emails are, what they are for and how to design, with your brand, the emails your donors receive when they update the card of their recurring donation.

*Module: Configuración (Settings) · Menu: **Configuración > Organización > Correos de servicio** (Organization > Service emails) · Audience: organization administrators and communications teams*

> **About the labels in this guide:** buttons, fields and menus are written exactly as they appear in the Spanish version of the console, followed in parentheses by the label you see in the English version.

---

## What Service emails are

**They're the emails AFRUS sends your donors about their recurring donation, and you can design them with your organization's look.** While you haven't designed one, donors receive the AFRUS text.

Today you can design two emails:
- **Enlace para actualizar la tarjeta** (Card update link): the one the donor receives when you send them, from their subscription, the link to register a new card.
- **Confirmación de tarjeta actualizada** (Card updated confirmation): the one they receive when they finish updating the card.

Each email is designed separately in each language: **Portugués** (Portuguese), **Español** (Spanish) and **Inglés** (English).

## What they are for

- **Keeping your brand in every message:** the donor recognizes your organization and trusts the link.
- **Writing in your tone:** adapt the subject and text to the way you talk to your donors.
- **Serving donors in several languages:** each language has its own design.
- **Going back to the AFRUS text whenever you want**, with a single button.

## Before you start

- **You need access to Configuración** (Settings) of your organization. To open it, click your user icon (top right) and choose **Ajustes de organización** (Organization settings).
   ![User menu open with the Ajustes de organización option](img/como-abrir-ajustes-de-organizacion-01.webp)
- **Your role must be allowed to change these emails.** If you see *"Tu rol no puede cambiar estos correos. Pídeselo a un administrador de tu organización."* (Your role can't change these emails. Ask an administrator of your organization.) when saving, ask an administrator to do it.

---

# Step by step

## How to design service emails

1. **Open the screen.** Go to **Configuración > Organización > Correos de servicio** (Organization > Service emails). In the menu it shows the description *"Design the emails donors get about their recurring donation"*.
   <!-- captura pendiente: como-disenar-los-correos-de-servicio-01 — pantalla Correos de servicio con los selectores Correo e Idioma, el estado del correo y el panel Variables -->

2. **Choose the email and the language.** In **Correo** (Email), choose **Enlace para actualizar la tarjeta** (Card update link) or **Confirmación de tarjeta actualizada** (Card updated confirmation). In **Idioma** (Language), choose the language you'll design. Below you'll see whether donors receive *"the Afrus text"* or *"your design"* for that email.

3. **Write the subject.** In **Asunto** (Subject), write the title the donor will see in their inbox (up to 255 characters).

4. **Design the email.** Click "Diseñar correo" (Design email), or "Editar diseño" (Edit design) if you already had one. The email editor opens, where you build the message with your brand.
   - In the **Variables** (Placeholders) panel, click a placeholder to copy it and paste it in the text. AFRUS replaces it with the real data when it sends the email:
     - `{{organization_name}}`: your organization's name.
     - `{{link}}`: the donor's secure link to update the card (only in **Enlace para actualizar la tarjeta**).
     - `{{ttl_hours}}`: the hours the link stays valid.
     - `{{next_charge_day}}`: the day of the month of the next charge (only in **Confirmación de tarjeta actualizada**).
   - In the link email, put `{{link}}` **only once, as the link of a button or text**. It's the only way the donor reaches the secure page.

5. **Check and save.** Look at the **Vista previa** (Preview) and click "Guardar diseño" (Save design). You'll see *"Diseño guardado"* (Design saved) and the status changes to *"Donors receive your design for this email."*
   <!-- captura pendiente: como-disenar-los-correos-de-servicio-02 — Vista previa de un correo diseñado con el botón Guardar diseño -->

6. **Repeat for each email and language you use.** If you have donors in more than one language, design each version; the languages you don't design keep the AFRUS text.

> **Important:** don't include the donation amount or sensitive details about the donor or their donation. Anyone with access to the donor's mailbox can read this email.

> **If AFRUS doesn't let you save the design,** the message tells you what to fix:
> - the design uses a placeholder that email doesn't offer (use only the ones listed);
> - `{{link}}` is missing, appears more than once, is written as visible text instead of being the address of a button or link, or is in the subject.

## How to go back to the AFRUS text

1. **Open the email.** In **Configuración > Organización > Correos de servicio**, choose the **Correo** (Email) and the **Idioma** (Language).

2. **Click "Usar el texto de Afrus"** (Use the Afrus text). Read the message *"Se elimina tu diseño para este correo e idioma y los donantes vuelven a recibir el texto de Afrus."* (Your design for this email and language is removed and donors receive the Afrus text again.) and confirm with "Usar el texto de Afrus".

> **Can it be undone?** Your design for that email and language is deleted. To get it back, you'll have to design it again.

---

## Frequently asked questions

**Which email does the donor get if I don't design one?**
They get the AFRUS text. It only changes when you save your design for that email and language.

**Do I have to design both emails?**
No. You can design only one; the other keeps the AFRUS text.

**Where is the card update link sent from?**
From the subscription detail. We explain it in the [Subscriptions guide](../suscripciones/suscripciones-guide.en.md).

**Can I put the donation amount in the email?**
It's not recommended: anyone with access to the donor's mailbox can read it. That's why the placeholders don't include the amount.

---

> **[Back to section index](./README.md)** · **[Back to main index](../README.md)**

*Last updated: 2026-12-21*
