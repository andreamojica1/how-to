# Guía de Compliance

Después de leer esta guía sabrás qué es **Compliance**, para qué sirve y cómo revisar a tus donantes en listas AML, desde una transacción, desde varias a la vez o desde el perfil de la persona, cómo registrar una verificación manual y cómo decidir sobre las posibles coincidencias, una por una o todas a la vez.

*Módulo: Follow up · Menú: **Follow up > Compliance** · Audiencia: equipos de administración, finanzas, cumplimiento y atención a donantes*

> **Importante:** Compliance está disponible solo para las organizaciones que tienen contratado el módulo. Si no lo ves en tu menú, pide la activación a tu CSM. Los usuarios con rol directorio nunca ven Compliance.

---

## Qué es Compliance

**Compliance revisa a tus donantes en listas AML (antilavado de dinero): listas de sanciones internacionales, personas expuestas políticamente (PEP), listas de vigilancia y noticias negativas.**

Para buscar a la persona, AFRUS usa su nombre (o la razón social, si es una empresa), su documento y su país, cuando los tiene. Cada revisión la lanza tu equipo a mano: desde una transacción, desde varias transacciones a la vez, desde el perfil de la persona o como verificación manual, escribiendo los datos de alguien que no está vinculado a un donante. **No es automática**, y **cada revisión tiene su propio costo**.

Todas las revisiones quedan registradas en **Follow up > Compliance**, con su resultado, quién la pidió y el historial de decisiones de tu equipo.

## Para qué sirve

- **Cumplir con tus políticas antilavado y de debida diligencia.** Revisas a los donantes que lo necesitan antes de aceptar o seguir una relación.
- **Ver de un vistazo qué donantes requieren atención.** Cada revisión termina en un resultado claro: **Sin riesgo**, **Por revisar**, **Con riesgo** o **No verificado**.
- **Documentar cada decisión.** Cuando tu equipo marca una coincidencia como falso positivo o la confirma, queda en el historial con quién lo hizo y una nota opcional.
- **Consultar a alguien que todavía no es donante.** Con la verificación manual revisas a una persona escribiendo sus datos, sin vincularla a un donante ni a una transacción.
- **Decidir más rápido.** Si todas las coincidencias pendientes de una revisión llevan a la misma decisión, las marcas de una vez.
- **Encontrar el resultado donde trabajas.** Lo ves en la lista de **Transacciones**, en el detalle de cada transacción y en el perfil de la persona.
- **Exportar el registro** de revisiones para tus auditorías o reportes internos.

## Antes de empezar

- **Tu organización debe tener contratado el módulo Compliance.** Si no ves **Follow up > Compliance**, pide la activación a tu CSM.
- **El donante necesita nombre y apellido, o razón social.** Si faltan, AFRUS no hace la consulta y la revisión no tiene costo. El documento y el país mejoran la búsqueda: complétalos en la persona si los tienes.
- **Cada revisión tiene costo.** Revisa solo los donantes que valga la pena analizar. Para conocer el precio, consulta a tu CSM. Puedes ver cuántas revisiones lleva tu organización este mes en el menú de perfil (ver [Cuántas revisiones llevas este mes](#cuántas-revisiones-llevas-este-mes)).

---

# Paso a paso

## Cómo verificar al donante de una transacción

1. **Abre la transacción.** Entra a **Transacciones** y haz clic en la transacción que quieres revisar.
2. **Busca la tarjeta Verificación del donante.** Está en el detalle de la transacción. Si nunca se verificó, explica qué se revisa y muestra el botón "Verificar donante".
3. **Pulsa "Verificar donante".** AFRUS empieza la búsqueda en las listas.
   ![Tarjeta Verificación del donante sin verificar con el botón Verificar donante](img/como-verificar-al-donante-de-una-transaccion-03.webp)
4. **Espera el resultado.** Verás *"Verificando… puede tardar ~30 segundos (incluye noticias negativas)."* Si después de unos dos minutos sigue en curso, verás *"La verificación sigue en curso. Revisa el resultado en Compliance en unos minutos."*: puedes cerrar la transacción y mirarlo después en **Follow up > Compliance**.

Al terminar, la tarjeta muestra el resultado (**Sin riesgo**, **Por revisar**, **Con riesgo** o **No verificado**), cuántas posibles coincidencias hubo, el recuadro **Riesgo** con el puntaje, las listas en las que aparece (**Aparece en**), la fecha y quién la ejecutó. Desde ahí pulsa "Ver detalle" para revisar las coincidencias, o "Ver todas las verificaciones" para ir a la lista de Compliance.

![Tarjeta Verificación del donante con el resultado, las coincidencias, Riesgo y Aparece en](img/como-verificar-al-donante-de-una-transaccion-04.webp)

> **¿Y si falla?** Si la revisión no se pudo completar o faltaban datos, la tarjeta lo avisa y muestra "Volver a intentar". Si faltaban el nombre y el apellido (o la razón social), complétalos en la persona antes de reintentar: esa consulta no tuvo costo.

## Cómo verificar varias transacciones a la vez

1. **Selecciona las transacciones.** En **Transacciones**, marca las casillas de las transacciones de la página que quieres revisar.
2. **Abre la acción.** Pulsa "Acciones transacciones" y elige **Revisar en listas**. La opción está desactivada si no hay nada seleccionado.
   ![Transacciones seleccionadas y el menú Acciones transacciones con Revisar en listas](img/como-verificar-varias-transacciones-a-la-vez-02.webp)
3. **Confirma.** En el diálogo **Revisar donantes en listas AML** verás cuántas transacciones se van a verificar y el aviso de que cada una es una verificación con su propio costo. Pulsa "Confirmar".
   ![Diálogo Revisar donantes en listas AML con el botón Confirmar](img/como-verificar-varias-transacciones-a-la-vez-03.webp)
4. **Sigue el avance.** Verás *"Verificando {n} transacciones. Puedes seguir el avance en Procesos."* Pulsa "Ver procesos": se abre **Trackers > Procesos en ejecucion**, donde la revisión aparece con el tipo **Verificación de donantes** (ver la [guía de Procesos en ejecucion](../trackers/procesos-en-ejecucion-guide.md)).

Al terminar, cada transacción muestra su resultado en la columna **Verificación** de la lista.

Ten en cuenta:

- **Puedes verificar hasta 1.000 transacciones a la vez.**
- **Solo una verificación masiva a la vez.** Si ya hay una en curso, espera a que termine para iniciar otra.
- **Solo funciona con las transacciones seleccionadas en la página**, no con "toda la base".

> **¿Se puede deshacer?** No. Al confirmar, cada transacción se verifica y se cobra por separado. Revisa bien la selección antes de pulsar "Confirmar".

## Cómo verificar a una persona desde su perfil

Así revisas a un donante aunque no tenga una transacción.

1. **Abre la persona.** Entra a **Personas** y abre su perfil.
2. **Mira la tarjeta Compliance de la cabecera.** Muestra el último resultado de la persona o **Sin verificar**. Si ya tiene resultado, haz clic en ella para abrir la lista de Compliance filtrada por esa persona.
3. **Ve a la pestaña Contacto.** Allí está la misma tarjeta **Verificación del donante**.
4. **Pulsa "Verificar donante".** El resultado aparece en la tarjeta en unos segundos, igual que desde una transacción. El detalle de esta revisión se titula *"Verificación AML · persona"*.
   ![Perfil de la persona con la tarjeta Compliance en la cabecera y la pestaña Contacto](img/como-verificar-a-una-persona-desde-su-perfil-04.webp)

## Cómo registrar una verificación manual

Sirve para consultar a una persona en las listas escribiendo tú sus datos, sin vincularla a un donante ni a una transacción de AFRUS. Por ejemplo, para revisar a alguien antes de recibir su donación.

> **Importante:** por ahora la verificación manual es solo para personas, no para empresas. Como toda revisión, tiene su propio costo.

1. **Abre la ventana.** Entra a **Follow up > Compliance** y pulsa "Nueva verificación", junto a "Exportar".
   ![Lista Compliance con el botón Nueva verificación](img/como-registrar-una-verificacion-manual-01.webp)
2. **Escribe el nombre.** En **Nueva verificación manual**, completa **Nombre completo**. Es el único dato obligatorio y debe tener al menos 2 caracteres.
3. **Agrega los datos que tengas.** **Fecha de nacimiento**, **Nacionalidad** y **Número de documento** son opcionales, pero mejoran la búsqueda: *"Con fecha, país y documento aparecen menos homónimos."* La fecha no puede ser posterior a hoy.
   ![Ventana Nueva verificación manual con Nombre completo, Fecha de nacimiento, Nacionalidad, Número de documento y el botón Verificar](img/como-registrar-una-verificacion-manual-02.webp)
4. **Pulsa "Verificar".** AFRUS lanza la consulta y te lleva al detalle de la nueva verificación, titulado *"Verificación AML · manual"*. Si cambias de opinión antes, pulsa "Cancelar": no se consulta nada.
5. **Espera el resultado.** El detalle se actualiza solo mientras la verificación está en curso. Si tarda, verás *"La verificación sigue en curso. Revisa el resultado en Compliance en unos minutos."*
6. **Revisa las coincidencias.** Si el resultado es **Por revisar**, decide cada coincidencia igual que en cualquier otra revisión (ver [Cómo revisar una coincidencia](#cómo-revisar-una-coincidencia)).

En el detalle, **Donante** muestra el nombre que escribiste con la etiqueta **Manual**, y no hay transacción. En la lista de **Follow up > Compliance**, la fila muestra ese nombre con un ícono: pasa el cursor sobre él para ver *"Verificación manual"*.

**Si la verificación manual no se completa,** la fila queda en **No verificado** y, al pasar el cursor sobre el resultado, verás *"La verificación no se completó. Crea una nueva verificación manual con los mismos datos."* En este caso no hay botón para reintentar: vuelve a pulsar "Nueva verificación". Si al pulsar "Verificar" ves *"Revisa los datos marcados e inténtalo de nuevo."*, corrige los campos marcados.

> **¿Se puede deshacer?** No. Al pulsar "Verificar" la consulta se hace y queda registrada en Compliance. Revisa los datos antes.

## Cómo revisar la lista de Compliance

1. **Abre Compliance.** Entra a **Follow up > Compliance**. Es el registro de cada verificación de donantes, lanzada desde una transacción o desde el perfil de la persona.
   ![Lista Compliance con los botones Nueva verificación y Exportar, la barra de fechas, el buscador, el filtro Resultado y la tabla](img/como-revisar-la-lista-de-compliance-01.webp)
2. **Elige las fechas.** Por defecto ves las revisiones del mes en curso. Cambia el rango en la barra de fechas.
3. **Busca a una persona.** Escribe su nombre, documento, correo, teléfono o ID de lead. Una búsqueda mira todas las fechas.
4. **Filtra por resultado.** Usa el filtro **Resultado** (por ejemplo, **Por revisar** para ver lo pendiente). Cada filtro activo aparece como una etiqueta que puedes quitar; "Restablecer" los quita todos.
5. **Actúa sobre cada fila.** En **Acciones**, "Ver detalle" abre la revisión. Si no se pudo verificar, verás "Reintentar" (abre la transacción para volver a lanzarla) o "Abrir persona" (si la revisión era de una persona). Una verificación manual que no se completó no tiene botón: crea una nueva con "Nueva verificación".
6. **Exporta si lo necesitas.** Pulsa "Exportar": se exporta la lista con los filtros que tengas aplicados. Verás *"La exportación ha comenzado. Puede tardar unos minutos; encontrarás el archivo en Descargas."*

**Las columnas de la lista:**

| Columna | Qué te dice |
|---|---|
| **Fecha** | Cuándo se pidió la revisión |
| **Nombre** | El donante (con enlace a su perfil) y su documento. En una verificación manual, el nombre y el documento que escribiste, con el ícono de *Verificación manual* |
| **Transacción** | La transacción desde la que se lanzó, con enlace (vacía si se lanzó desde la persona o es una verificación manual) |
| **Tipo** | El tipo de revisión: **AML** |
| **Resultado** | **Sin riesgo**, **Por revisar**, **Con riesgo**, **No verificado** o **Verificando…** |
| **Puntaje** | El puntaje de riesgo de la coincidencia más grave |
| **Listas** | Las listas donde hubo coincidencias, o "Sin coincidencias" |
| **Ejecutada por** | Quién de tu equipo pidió la revisión |
| **Acciones** | "Ver detalle", "Reintentar" o "Abrir persona" |

## Cómo revisar una coincidencia

Cuando el resultado es **Por revisar**, tu equipo debe mirar cada posible coincidencia y decidir si es la misma persona.

1. **Abre el detalle.** Pulsa "Ver detalle" en la tarjeta de la transacción o de la persona, o en la fila de **Follow up > Compliance**. Verás el resultado, el número de coincidencias, el **Riesgo**, cuántas llevas revisadas (*"Revisadas 1 de 3"*), el donante, la transacción y quién la ejecutó.
   ![Detalle de una verificación con el resultado, Datos enviados al proveedor y Posibles coincidencias](img/como-revisar-una-coincidencia-en-compliance-01.webp)
2. **Comprueba los datos usados.** En **Datos enviados al proveedor** ves **Nombre completo**, **Documento**, **Nacionalidad**, **Fecha de nacimiento** (o **Fecha de constitución**, si es una empresa) y **Tipo** (**Persona** o **Empresa**). "No enviado" indica un dato que faltaba.
3. **Filtra las pendientes.** En **Posibles coincidencias**, elige **Pendientes** para ver solo las que nadie revisó.
4. **Compara cada coincidencia.** Cada una muestra **Coincidencia** (cuánto se parece al donante), **Riesgo**, las etiquetas **PEP**, **Sanción** o **Noticias negativas**, las **Listas**, el **Cargo** (en PEP) y los titulares de noticias. Pulsa "Ver fuente" para ver el origen.
5. **Decide.** Pulsa "Marcar falso positivo" si no es la misma persona, o "Confirmar coincidencia" si lo es.
   ![Coincidencia abierta con los botones Marcar falso positivo y Confirmar coincidencia](img/como-revisar-una-coincidencia-en-compliance-05.webp)
6. **Agrega una nota y guarda.** Escribe en **Nota (opcional)** por qué decidiste así y pulsa "Guardar".

Al terminar, la coincidencia queda como **Falso positivo** o **Coincidencia confirmada**, y el resultado cambia:

- si confirmas al menos una coincidencia, el resultado pasa a **Con riesgo**;
- si marcas todas como falso positivo, pasa a **Sin riesgo**.

Si ves *"La revisión se aplica a todas las transacciones de este donante verificadas con este resultado."*, tu decisión vale para todas esas transacciones a la vez.

> **¿Se puede deshacer?** No desde la pantalla. Una coincidencia ya decidida no vuelve a mostrar los botones, y la decisión queda en el **Historial**. Antes de guardar, revisa la fuente y deja una nota que explique tu decisión.

**El Historial** de la revisión muestra, en orden: la **Solicitud** (*"Verificación solicitada"*, o *"Verificación manual solicitada"* en una verificación manual) con quién la pidió, la respuesta del **Proveedor**, cada **Revisión** de tu equipo (decisión, coincidencia y quién la hizo) y, si corresponde, **Persona eliminada** (la persona se eliminó o se fusionó con otra; la revisión conserva sus datos guardados).

Si abres el detalle de una verificación que todavía está en curso, la página se actualiza sola hasta que llega el resultado, aunque se corte la conexión un momento. Si tarda más de lo normal, verás *"La verificación sigue en curso. Revisa el resultado en Compliance en unos minutos."*

## Cómo marcar todas las coincidencias de una vez

Cuando ya comparaste las coincidencias de una revisión y todas llevan a la misma decisión, puedes aplicarla a todas las que siguen sin revisar en un solo paso.

1. **Abre el detalle.** Pulsa "Ver detalle" en la tarjeta de la transacción o de la persona, o en la fila de **Follow up > Compliance**.
2. **Compara las coincidencias.** Revisa cada una antes de decidir, como en los pasos 3 y 4 de [Cómo revisar una coincidencia](#cómo-revisar-una-coincidencia). Decidir todas a la vez es más rápido, pero no reemplaza esa revisión.
3. **Elige la decisión para todas.** Junto al título **Posibles coincidencias**, pulsa "Marcar todas como falso positivo" si ninguna es la misma persona, o "Confirmar todas" si lo son. Estos botones solo aparecen mientras quede al menos una coincidencia sin revisar.
   ![Detalle de una verificación con los botones Marcar todas como falso positivo y Confirmar todas](img/como-marcar-todas-las-coincidencias-de-una-vez-01.webp)
4. **Revisa a cuántas se aplica y agrega una nota.** Se abre un recuadro con la decisión elegida y su alcance, por ejemplo *"Se aplicará a 10 coincidencias sin revisar."* Escribe en **Nota (opcional)** por qué decidiste así.
   ![Recuadro Falso positivo con el aviso de a cuántas coincidencias se aplica, Nota (opcional) y los botones Cancelar y Guardar](img/como-marcar-todas-las-coincidencias-de-una-vez-02.webp)
5. **Guarda.** Pulsa "Guardar". Si te arrepientes, pulsa "Cancelar" y no cambia nada.

Al terminar, las coincidencias que seguían sin revisar quedan como **Falso positivo** o **Coincidencia confirmada**; las que ya habías decidido una por una no cambian. El resultado se actualiza como al revisar una por una: pasa a **Sin riesgo** si todas quedan como falso positivo, y a **Con riesgo** si hay al menos una confirmada. La decisión queda en el **Historial**, con quién la tomó y tu nota.

> **¿Se puede deshacer?** No desde la pantalla. Antes de guardar, confirma que la decisión vale para todas las coincidencias pendientes.

---

## Resultados y qué hacer en cada uno

| Resultado | Qué significa | Qué puedes hacer |
|---|---|---|
| **Sin riesgo** | No hubo coincidencias relevantes, o tu equipo marcó todas como falso positivo | Nada |
| **Por revisar** | Hay posibles coincidencias con puntaje alto | Revisar cada coincidencia (ver [Cómo revisar una coincidencia](#cómo-revisar-una-coincidencia)) |
| **Con riesgo** | Tu equipo confirmó al menos una coincidencia | Seguir tu política interna con ese donante |
| **No verificado** | No se pudo consultar, o nunca se verificó | Ver el motivo abajo y reintentar |
| **Verificando…** | La revisión está en curso | Esperar unos segundos o minutos |

Un puntaje alto no confirma que el donante sea la persona de la lista: mide qué tan riesgosa es la persona de la lista a la que se parece. Por eso tu equipo revisa cada coincidencia.

**Por qué una revisión queda en No verificado** (pasa el cursor sobre el resultado en la lista para ver el motivo):

- **El proveedor tardó demasiado** o **el servicio no estuvo disponible**, o hubo **un error inesperado**: abre la transacción (o la persona) y vuelve a verificar.
- **Faltan datos del donante** (nombre y apellido, o razón social): complétalos y vuelve a verificar. Esa consulta no tuvo costo.
- **El servicio no está configurado o no tiene saldo**: escribe a soporte de AFRUS.

## Dónde ves el resultado en Transacciones

- **Columna y filtro Verificación.** La lista de **Transacciones** muestra el resultado de cada transacción y permite filtrar por **Sin riesgo**, **Por revisar**, **Con riesgo** o **No verificado**. "No verificado" incluye las que nunca se verificaron y las que están en curso.
- **Un clic abre el detalle.** El resultado de cada fila (*"Ver la verificación"*) abre la transacción.
- **Para exportar por resultado, usa Compliance.** Si filtras por **Verificación** y eliges exportar toda la base, la exportación se desactiva con el aviso *"Para exportar transacciones por resultado de verificación, usa la exportación de Compliance."*

## Cuántas revisiones llevas este mes

Abre el menú de perfil (esquina superior). En el bloque **Uso de servicios**, la fila **Revisar en listas** muestra cuántas verificaciones lleva tu organización este mes.

![Menú de perfil con el bloque Uso de servicios y la fila Revisar en listas](img/compliance-uso-de-servicios-01.webp)

---

## Limitaciones conocidas

- **No es automática.** Cada revisión la lanza tu equipo, desde una transacción, desde varias a la vez, desde el perfil de la persona o como verificación manual.
- **La verificación manual es solo para personas**, no para empresas. Si no se completa, no se reintenta: crea una nueva con los mismos datos.
- **Cuando ya hay un resultado final, la tarjeta no ofrece repetir la revisión.** Solo muestra "Volver a intentar" cuando la revisión falló o faltaban datos.
  > **Pendiente de confirmar:** cómo volver a verificar a un donante que ya tiene un resultado final.
- **La verificación masiva solo usa las transacciones seleccionadas en la página**, hasta 1.000 a la vez y una sola en curso.
- **El botón "Acciones transacciones" aparece en español** aunque la consola esté en inglés o portugués.

## Preguntas frecuentes

**¿Cuánto cuesta cada revisión?**
Depende de tu contrato. Consulta a tu CSM. Las consultas que no se hacen por falta de nombre no tienen costo.

**¿Un puntaje alto significa que el donante es la persona de la lista?**
No. El puntaje indica qué tan riesgosa es la persona de la lista a la que se parece, no que sea la misma. Un puntaje alto deja el resultado en **Por revisar** para que tu equipo decida.

**¿Puedo verificar a alguien que no es donante en AFRUS?**
Sí. Usa "Nueva verificación" en **Follow up > Compliance** (ver [Cómo registrar una verificación manual](#cómo-registrar-una-verificación-manual)). La revisión no queda vinculada a ninguna persona ni transacción.

**¿Puedo decidir todas las coincidencias a la vez?**
Sí, las que siguen sin revisar: usa "Marcar todas como falso positivo" o "Confirmar todas" (ver [Cómo marcar todas las coincidencias de una vez](#cómo-marcar-todas-las-coincidencias-de-una-vez)).

**¿Compliance es lo mismo que el Radar - monitor de fraude?**
No. El [Radar](./radar-monitor-de-fraude-guide.md) muestra las transacciones marcadas como fraude. Compliance revisa a los donantes en listas AML.

**¿Qué pasa si elimino o fusiono a la persona?**
La revisión se conserva con los datos guardados de la persona, y el historial muestra **Persona eliminada**.

**¿Quién ve Compliance?**
Todos los usuarios de las organizaciones que lo tienen contratado, salvo los usuarios con rol directorio.

---

> **[Volver al índice de la sección](./README.md)** · **[Volver al índice general](../README.md)**

*Última actualización: 2026-12-21*
