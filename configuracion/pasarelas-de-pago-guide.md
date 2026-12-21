# Guía de Pasarelas de pago

Con esta guía vas a entender qué son las pasarelas de pago en AFRUS, para qué las necesitas, cómo leer la pantalla de pasarelas, cómo activar Cover Your Cost para que tus donantes puedan cubrir la comisión y cómo pedir que conecten o cambien una pasarela.

*Módulo: Configuración · Menú: **Configuración > Pagos > Pasarelas de pago** · Audiencia: administración y equipos de recaudación*

---

## Qué son las pasarelas de pago

**Una pasarela de pago es el servicio que cobra las donaciones de tu organización.** Es la que procesa la tarjeta, el Pix, el boleto u otro medio de pago que use el donante.

Las pasarelas se configuran una vez para toda tu organización, en **Configuración > Pagos > Pasarelas de pago**. Para abrir **Configuración**, haz clic en el ícono de tu usuario (arriba a la derecha) y elige **Ajustes de organización**.

La pantalla se titula **Pasarelas de Pago** (*"Configura tus integraciones de pasarelas de pago."*). Cada pasarela aparece en una fila con:
- su nombre y su logo;
- su estado: **Configurada** (ya está conectada para tu organización) o **No configurada**;
- el botón "Configurar", que abre la ventana de esa pasarela;
- en Itaú y PTESA, también el botón "Registros".

Algunas pasarelas nuevas llevan la etiqueta **Beta**.

![Pantalla Pasarelas de pago con la lista de pasarelas, su estado y el botón Configurar](img/que-son-las-pasarelas-de-pago-01.webp)

> **Importante:** la lista solo aparece si tu usuario tiene permiso para administrar las pasarelas de pago de tu organización. Si ves la pantalla vacía, pide acceso a un administrador de tu organización.

## Para qué sirven

- **Cobrar las donaciones de tus formularios.** Un formulario de donación (widget) solo puede ofrecer las pasarelas que tu organización tiene conectadas.
- **Decidir qué medios de pago ve el donante.** Lo que ve el donante depende de las pasarelas que activaste y de lo que elijas en cada formulario.
- **Ofrecer pagos según el país y la moneda.** En cada país del formulario solo aparecen las pasarelas conectadas que aceptan la moneda de ese país.
- **Permitir que el donante cubra la comisión (Cover Your Cost).** Se configura en cada pasarela.

**Para tener en cuenta sobre los medios de pago:**
- Pix, boleto y efectivo son medios de pago de Brasil y solo se ofrecen para donaciones únicas. La excepción es Pix con InfoPago, que también admite donaciones mensuales.
- Algunos medios de pago quedan **pendientes** hasta que la pasarela o el banco confirman el pago. Por eso una donación puede aparecer primero como pendiente y cambiar después.

Después de tener una pasarela conectada, la eliges en cada formulario, en el bloque **Medio de pago** del editor. Te lo explicamos en la guía de Widgets.

## Pasarelas nuevas: CardNet y AvalPay

- **CardNet** (República Dominicana) ya está disponible en la lista de pasarelas.
- **AvalPay** puede funcionar con una sola credencial o, si AFRUS lo prepara así para tu organización, con tres credenciales separadas: una para guardar la tarjeta, otra para el primer cobro y otra para los cobros recurrentes. En ese caso, la ventana de AvalPay muestra los bloques **Credencial de tokenización**, **Credencial de primer cobro (inmediato)** y **Credencial de cobros recurrentes**.

Para conectar cualquiera de las dos, pídelo al equipo de AFRUS (ver "Conectar o cambiar una pasarela").

> **Ten en cuenta:** las tarjetas guardadas con CardNet o AvalPay no se pueden cobrar desde el perfil de la persona (con **Nueva transacción** o **Nueva suscripción**).

---

# Paso a paso

## Cómo activar o desactivar Cover Your Cost

Con Cover Your Cost, el donante puede pagar un poco más para cubrir la comisión de la pasarela. Así tu organización recibe el monto completo de la donación.

**Antes de empezar:** AFRUS tiene que activar Cover Your Cost para tu organización. Si no ves la sección **Cover Your Cost** al abrir una pasarela, escríbenos para activarla.

1. **Abre la pasarela.** Ve a **Configuración > Pagos > Pasarelas de pago** y, en la fila de la pasarela donde quieres ofrecerlo, pulsa "Configurar".
   ![Ventana de la pasarela con la sección Cover Your Cost y el interruptor Activar Cover Your Cost](img/como-activar-o-desactivar-cover-your-cost-01.webp)
   - Arriba verás las credenciales de la pasarela. Por seguridad, las claves que ya están guardadas no se pueden ver: aparecen vacías, con `********` y el aviso *"Guardada. Por seguridad no se puede ver; déjala vacía para conservarla o escribe una nueva para reemplazarla."* **No las toques:** si las dejas vacías, se conservan.

2. **Enciende la opción.** En la sección **Cover Your Cost**, activa **Activar Cover Your Cost**.

3. **Escribe la comisión de la pasarela.** En **Comisión de pasarela (%)** pon el porcentaje que te cobra esa pasarela (mínimo 0.01). La **Comisión AFRUS (%)** aparece solo para que la veas; no se cambia. Debajo, la pantalla te recuerda que el porcentaje es aproximado: para que llegue el 100 % de la donación, al donante se le cobra un total redondeado ligeramente mayor.

4. **Elige cómo la ve el donante.** **Preseleccionar la opción para el donante** viene encendido. Encendido, el donante ve el interruptor ya activado y puede rechazarlo. Apagado, lo ve desactivado y debe activarlo si quiere.

5. **Guarda.** Pulsa "Guardar". Verás *"Pasarela de pago actualizada correctamente"*. Repite estos pasos en cada pasarela donde quieras ofrecerlo.

Al terminar, cuando el donante paga con esa pasarela, en el último paso del formulario ve la tarjeta *"Cubrir el 100% los costos de donación"*, con su **Donación base**, el **Costo aproximado de transacción** y el **Total**. El total está calculado para que, después de las comisiones, tu organización reciba al menos el monto de la donación. Por eso el donante paga un poco más que la suma simple de los porcentajes.

**Para desactivarlo:** abre la pasarela con "Configurar", apaga **Activar Cover Your Cost** y guarda. El porcentaje que tenías se conserva: si lo vuelves a encender, reaparece.

> **¿Se puede deshacer?** Sí. Puedes encenderlo y apagarlo cuando quieras.

**Ten en cuenta:**
- Se configura en cada pasarela, no en cada formulario.
- La comisión de la pasarela más la comisión de AFRUS tienen que sumar menos de 80 %.
- Si ves *"No se pudo cargar la comisión de AFRUS. Inténtalo de nuevo."*, la pasarela no se puede guardar en ese momento. Vuelve a intentarlo.
- Si al guardar ves *"Ocurrió un error. Por favor intenta de nuevo."*, vuelve a intentarlo; si se repite, escríbenos.

---

## Conectar o cambiar una pasarela

Para conectar una pasarela nueva (por ejemplo CardNet o AvalPay), cambiar sus credenciales o activar las credenciales separadas de AvalPay, escribe a support@afrus.ai. El equipo de AFRUS te ayuda con la activación y te guía en la configuración. Cuando la pasarela queda conectada, en la lista aparece como **Configurada**.

## Preguntas frecuentes

**¿Por qué no aparece mi pasarela en el formulario?**
En cada país del formulario solo aparecen las pasarelas conectadas que aceptan la moneda de ese país. Revisa que la pasarela esté **Configurada** y que acepte esa moneda.

**¿Qué significa "No configurada"?**
Que esa pasarela todavía no está conectada para tu organización. Si quieres usarla, escribe a support@afrus.ai.

**¿Puedo ver una clave que ya está guardada?**
No. Por seguridad, una clave guardada nunca se vuelve a mostrar. Si la dejas vacía al guardar, se conserva.

**¿Puedo cobrar desde el perfil de una persona con una tarjeta guardada en CardNet o AvalPay?**
No. Esas tarjetas no se pueden cobrar con **Nueva transacción** o **Nueva suscripción** desde el perfil.

**¿Puedo ofrecer Pix en donaciones mensuales?**
Solo con InfoPago. Con las demás pasarelas, Pix es solo para donaciones únicas.

**¿Cover Your Cost se activa en el formulario?**
No. Se activa en cada pasarela, en **Configuración > Pagos > Pasarelas de pago**.

---

> **[Volver al índice de la sección](./README.md)** · **[Volver al índice general](../README.md)**

*Última actualización: 2026-12-21*
