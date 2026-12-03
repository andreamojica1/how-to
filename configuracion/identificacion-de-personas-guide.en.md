# People identification guide

With this guide you will know how AFRUS recognizes the same person across donations and forms, and how to identify people by CPF instead of email.

*Module: Configuración (Settings) · Menu: in **Configuración**, **Identificación de personas** · Audience: organization administrators*

> **About the labels in this guide:** buttons, fields and menus are written exactly as they appear in the Spanish version of the console, with an English explanation where it helps.

---

## What people identification is

**It's the rule AFRUS uses to decide whether two records are the same person.** By default, a person is identified by their **email**: if a donation arrives with an email that already exists, it's added to that person.

If your organization works in Brazil, you can identify people by **CPF**. That way, a donor who uses several emails stays one person.

## What it is for

- **Avoiding duplicates:** a donor who donates with two different emails stays one person if they use the same CPF.
- **Avoiding mix-ups:** if someone registers their family's donations with their own email, each family member with their own CPF stays a separate person.
- **Making sure your forms ask for the CPF.**

## Before you start

- **You need access to Configuración** (Settings) of your organization. To open it, click your user icon (top right) and choose **Ajustes de organización** (Organization settings).
   ![User menu open with the Ajustes de organización option](img/como-abrir-ajustes-de-organizacion-01.webp)
- **Turning on identification by CPF merges people who already share a CPF** (see "Keep in mind"). Review it with your team before turning it on.

---

# Step by step

## How to identify people by CPF

1. **Open the screen.** In **Configuración**, in the side menu, click **Identificación de personas** (People identification). You'll see two independent switches.
   ![Identificación de personas screen with the Identificar personas por CPF en lugar de email and Exigir CPF en los formularios switches](img/como-identificar-personas-por-cpf-01.webp)

2. **Turn on identification by CPF.** Turn on **Identificar personas por CPF en lugar de email** (Identify people by CPF instead of email). From then on:
   - The same CPF with a different email is the same person, who keeps all their emails.
   - A new email with a different CPF is a new person.

3. **If you want, require the CPF on forms.** Turn on **Exigir CPF en los formularios** (Require CPF on forms): your widgets' forms ask for a CPF and don't accept submissions without it.

> **Can it be undone?** You can turn the switches off whenever you want, and people are identified by email again. If you need to separate people who were merged when you turned on identification by CPF, check with the AFRUS team.

> **Keep in mind:**
> - When you turn on identification by CPF, AFRUS merges people who already share a CPF. The merged person's donations and subscriptions move to the person who remains, and each merge is recorded.
> - **Exigir CPF en los formularios** doesn't yet cover every way donations are registered: some may still arrive without a CPF.

---

## Frequently asked questions

**What happens to the emails of a person identified by CPF?**
They keep all of them. A donation with another email and the same CPF is added to the same person.

**Do I have to turn on both switches?**
No, they're independent. You can identify by CPF without requiring it on forms, or the other way round.

**What happens if a person donates without a CPF?**
They're identified by their email, as always.

---

> **[Back to section index](./README.md)** · **[Back to main index](../README.md)**

*Last updated: 2026-12-02*
