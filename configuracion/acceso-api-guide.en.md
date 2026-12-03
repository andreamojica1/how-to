# API access guide

With this guide you will know what API keys are, how to create them and how to replace, deactivate or revoke them safely.

*Module: Configuración (Settings) · Menu: in **Configuración**, **Acceso API** · Audience: organization administrators (Owner or Admin role)*

> **About the labels in this guide:** buttons, fields and menus are written exactly as they appear in the Spanish version of the console, with an English explanation where it helps.

---

## What API access is

**It's the screen where your organization creates and manages its own API keys.** A key lets a system of your organization (for example, your CRM or your accounting system) connect to AFRUS.

Each key has a **public identifier** and a **secret** that's shown only once, when you create it. Each key has only the permissions you give it.

> **Important:** only organization administrators (**Owner** or **Admin** role) see **Acceso API**. Other users don't see it.

## What it is for

- **Connecting your systems to AFRUS** without depending on the AFRUS team to issue keys.
- **Giving each system only the permissions it needs.**
- **Changing keys without interrupting the service.**
- **Knowing who did what:** the **Actividad** (Activity) table shows who created, deactivated, reactivated or revoked each key, and when.

## Before you start

- **You need the Owner or Admin role** in your organization. To open Configuración, click your user icon (top right) and choose **Ajustes de organización** (Organization settings).
   ![User menu open with the Ajustes de organización option](img/como-abrir-ajustes-de-organizacion-01.webp)
- **At most 2 keys per organization**, active or inactive. With 2 keys in use, the button to create a new one is disabled.
- **Have a safe place ready** to store the secret (for example, your team's password manager).

---

# Step by step

## How to create an API key

1. **Open the screen.** In **Configuración**, in the side menu, click **Acceso API**. You'll see how many keys you have in use, the notice about the maximum of 2 keys and the **Actividad** table.
   ![Acceso API screen with the Crear llave button, the keys-in-use counter and the Actividad table](img/como-crear-una-llave-de-api-01.webp)

2. **Give it a name.** Click "Crear llave" (Create key) and type a **Nombre** (Name), for example the system that will use it. It helps you recognize it in the list and in the activity.

3. **Tick only the permissions the system needs.** Permissions are grouped into **Leer datos** (Read data), **Gestionar suscripciones** (Manage subscriptions), **Notificaciones** (Notifications) and **Mover dinero** (Move money).
   ![Crear llave de API window with Nombre, the grouped permissions and IPs permitidas](img/como-crear-una-llave-de-api-02.webp)

4. **If you want, limit where it's used from.** In **IPs permitidas** (Allowed IPs) you can set which addresses the key can be used from. If you leave it empty, it can be used from any.

5. **Create the key and store the secret.** Click "Crear llave". The window shows the identifier and the secret. Copy them into your system, confirm you stored the secret in a safe place and close the window.

> **The secret is shown only once.** AFRUS can't show it again. If it's lost, create a new key and revoke the old one. **Never send a secret by email or chat.**

> **Keep in mind:** with the **Mover dinero** permissions, whoever holds the key can charge donors' cards and return money without going through the console. Give them only to a trusted system and set limits.

## How to replace, deactivate or revoke a key

To change keys without interrupting the service:

1. **Create the new key** (see "How to create an API key") and set it up in your system.
2. **Deactivate the old key** and check that everything still works.
3. **Revoke the old key.** To confirm, type the key's identifier; a reason is optional.

What each action does:
- **Deactivate:** the key stops working, but it still takes one of the 2 places and you can reactivate it.
- **Reactivate:** the key works again, with the same secret.
- **Revoke:** the key stops working right away and for good. It frees a place for a new key and stays in the history.

> **Can it be undone?** Deactivating, yes: you can reactivate the key. **Revoking, no:** a revoked key can't be used again.

---

## Frequently asked questions

**Why don't I see Acceso API?**
Only organization administrators (Owner or Admin role) see it.

**Why can't I create another key?**
You already have 2 keys in use, counting inactive ones. Revoke one to free a place.

**I lost the secret, can you send it to me?**
No. Nobody can see it again. Create a new key, set it up in your system and revoke the old one.

**Does the Actividad table show secrets?**
No. It never shows secrets.

---

> **[Back to section index](./README.md)** · **[Back to main index](../README.md)**

*Last updated: 2026-12-02*
