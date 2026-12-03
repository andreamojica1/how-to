# Guía de Acceso API

Con esta guía sabrás qué son las llaves de API, cómo crearlas y cómo reemplazarlas, desactivarlas o revocarlas de forma segura.

*Módulo: Configuración · Menú: en **Configuración**, **Acceso API** · Audiencia: administradores de la organización (rol Owner o Admin)*

---

## Qué es el Acceso API

**Es la pantalla donde tu organización crea y administra sus propias llaves de API.** Una llave permite que un sistema de tu organización (por ejemplo, tu CRM o tu sistema contable) se conecte con AFRUS.

Cada llave tiene un **identificador público** y un **secreto** que se muestra una sola vez, al crearla. Cada llave tiene solo los permisos que le das.

> **Importante:** solo los administradores de la organización (rol **Owner** o **Admin**) ven **Acceso API**. Los demás usuarios no la ven.

## Para qué sirve

- **Conectar tus sistemas con AFRUS** sin depender del equipo de AFRUS para emitir las llaves.
- **Dar a cada sistema solo los permisos que necesita.**
- **Cambiar de llave sin cortar el servicio.**
- **Saber quién hizo qué:** la tabla **Actividad** muestra quién creó, desactivó, reactivó o revocó cada llave, y cuándo.

## Antes de empezar

- **Necesitas el rol Owner o Admin** en tu organización. Para abrir Configuración, haz clic en el ícono de tu usuario (arriba a la derecha) y elige **Ajustes de organización**.
   ![Menú de usuario abierto con la opción Ajustes de organización](img/como-abrir-ajustes-de-organizacion-01.webp)
- **Máximo 2 llaves por organización**, activas o inactivas. Con 2 llaves en uso, el botón para crear una nueva queda desactivado.
- **Ten a mano un lugar seguro** para guardar el secreto (por ejemplo, el gestor de contraseñas de tu equipo).

---

# Paso a paso

## Cómo crear una llave de API

1. **Abre la pantalla.** En **Configuración**, en el menú lateral, haz clic en **Acceso API**. Verás cuántas llaves tienes en uso, el aviso del máximo de 2 llaves y la tabla **Actividad**.
   ![Pantalla Acceso API con el botón Crear llave, el contador de llaves en uso y la tabla Actividad](img/como-crear-una-llave-de-api-01.webp)

2. **Ponle un nombre.** Haz clic en "Crear llave" y escribe un **Nombre**, por ejemplo el sistema que la va a usar. Te servirá para reconocerla en la lista y en la actividad.

3. **Marca solo los permisos que el sistema necesita.** Los permisos están agrupados en **Leer datos**, **Gestionar suscripciones**, **Notificaciones** y **Mover dinero**.
   ![Ventana Crear llave de API con Nombre, los permisos agrupados e IPs permitidas](img/como-crear-una-llave-de-api-02.webp)

4. **Si quieres, limita desde dónde se usa.** En **IPs permitidas** puedes indicar desde qué direcciones se puede usar la llave. Si lo dejas vacío, se puede usar desde cualquiera.

5. **Crea la llave y guarda el secreto.** Haz clic en "Crear llave". La ventana muestra el identificador y el secreto. Cópialos en tu sistema, confirma que guardaste el secreto en un lugar seguro y cierra la ventana.

> **El secreto se muestra una sola vez.** AFRUS no lo puede volver a mostrar. Si se pierde, crea una llave nueva y revoca la anterior. **Nunca envíes un secreto por correo o chat.**

> **Ten en cuenta:** con los permisos de **Mover dinero**, quien tenga la llave puede cobrar tarjetas de donantes y devolver dinero sin pasar por la consola. Dalos solo a un sistema de confianza y ponles límites.

## Cómo reemplazar, desactivar o revocar una llave

Para cambiar de llave sin cortar el servicio:

1. **Crea la llave nueva** (ver "Cómo crear una llave de API") y configúrala en tu sistema.
2. **Desactiva la llave anterior** y comprueba que todo sigue funcionando.
3. **Revoca la llave anterior.** Para confirmar, escribe el identificador de la llave; el motivo es opcional.

Qué hace cada acción:
- **Desactivar:** la llave deja de funcionar, pero sigue ocupando uno de los 2 lugares y puedes reactivarla.
- **Reactivar:** la llave vuelve a funcionar, con el mismo secreto.
- **Revocar:** la llave deja de funcionar de inmediato y para siempre. Libera un lugar para una llave nueva y queda en el historial.

> **¿Se puede deshacer?** Desactivar, sí: puedes reactivar la llave. **Revocar, no:** una llave revocada no se puede volver a usar.

---

## Preguntas frecuentes

**¿Por qué no veo Acceso API?**
Solo la ven los administradores de la organización (rol Owner o Admin).

**¿Por qué no puedo crear otra llave?**
Ya tienes 2 llaves en uso, contando las inactivas. Revoca una para liberar un lugar.

**Perdí el secreto, ¿me lo pueden enviar?**
No. Nadie puede volver a verlo. Crea una llave nueva, configúrala en tu sistema y revoca la anterior.

**¿La tabla Actividad muestra los secretos?**
No. Nunca muestra secretos.

---

> **[Volver al índice de la sección](./README.md)** · **[Volver al índice general](../README.md)**

*Última actualización: 2026-12-02*
