# Guía de Identificación de personas

Con esta guía sabrás cómo AFRUS reconoce a una misma persona entre donaciones y formularios, y cómo identificar a las personas por CPF en lugar de por email.

*Módulo: Configuración · Menú: en **Configuración**, **Identificación de personas** · Audiencia: administradores de la organización*

---

## Qué es la identificación de personas

**Es la regla con la que AFRUS decide si dos registros son la misma persona.** Por defecto, una persona se identifica por su **email**: si llega una donación con un email que ya existe, se suma a esa persona.

Si tu organización trabaja en Brasil, puedes identificar a las personas por **CPF**. Así, un donante que usa varios emails sigue siendo una sola persona.

## Para qué sirve

- **Evitar duplicados:** un donante que dona con dos emails distintos queda como una sola persona si usa el mismo CPF.
- **Evitar mezclas:** si alguien registra las donaciones de su familia con su propio email, cada familiar con su CPF queda como una persona distinta.
- **Asegurar que tus formularios pidan el CPF.**

## Antes de empezar

- **Necesitas acceso a Configuración** de tu organización. Para abrirla, haz clic en el ícono de tu usuario (arriba a la derecha) y elige **Ajustes de organización**.
   ![Menú de usuario abierto con la opción Ajustes de organización](img/como-abrir-ajustes-de-organizacion-01.webp)
- **Activar la identificación por CPF une a las personas que ya comparten un CPF** (ver "Ten en cuenta"). Revísalo con tu equipo antes de activarla.

---

# Paso a paso

## Cómo identificar personas por CPF

1. **Abre la pantalla.** En **Configuración**, en el menú lateral, haz clic en **Identificación de personas**. Verás dos interruptores independientes.
   ![Pantalla Identificación de personas con los interruptores Identificar personas por CPF en lugar de email y Exigir CPF en los formularios](img/como-identificar-personas-por-cpf-01.webp)

2. **Activa la identificación por CPF.** Activa **Identificar personas por CPF en lugar de email**. Desde ese momento:
   - El mismo CPF con otro email es la misma persona, que conserva todos sus emails.
   - Un email nuevo con un CPF distinto es una persona nueva.

3. **Si quieres, exige el CPF en los formularios.** Activa **Exigir CPF en los formularios**: los formularios de tus widgets piden un CPF y no aceptan envíos sin él.

> **¿Se puede deshacer?** Puedes desactivar los interruptores cuando quieras y las personas vuelven a identificarse por email. Si necesitas separar personas que se unieron al activar la identificación por CPF, consulta con el equipo de AFRUS.

> **Ten en cuenta:**
> - Al activar la identificación por CPF, AFRUS une a las personas que ya comparten un CPF. Las donaciones y suscripciones de la persona unida pasan a la persona que queda, y cada unión queda registrada.
> - **Exigir CPF en los formularios** todavía no cubre todas las formas de registrar donaciones: algunas pueden seguir llegando sin CPF.

---

## Preguntas frecuentes

**¿Qué pasa con los emails de una persona identificada por CPF?**
Los conserva todos. Una donación con otro email y el mismo CPF se suma a la misma persona.

**¿Tengo que activar los dos interruptores?**
No, son independientes. Puedes identificar por CPF sin exigirlo en los formularios, o al revés.

**¿Qué pasa si una persona dona sin CPF?**
Se identifica por su email, como siempre.

---

> **[Volver al índice de la sección](./README.md)** · **[Volver al índice general](../README.md)**

*Última actualización: 2026-12-02*
