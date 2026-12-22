# Guía de Importaciones

Con esta guía vas a poder subir a AFRUS, de una sola vez, tus personas, tus donaciones y tus donaciones mensuales (suscripciones) desde un Excel o desde otro sistema, revisar el resultado antes de guardar nada y deshacer una importación si te equivocaste.

*Módulo: Data · Menú: **Data > Importaciones > Avanzado** · Audiencia: equipos de datos, recaudación y administración*

> **Importante:** hay dos versiones de Importaciones y la **versión nueva** (asistente de 5 pasos, historial y opción de deshacer) se activa organización por organización. Mira el menú **Data > Importaciones**:
>
> - **Si se despliega con dos entradas, Clásico y Avanzado**, tu organización ya tiene la versión nueva. **Avanzado** (con la insignia "Nuevo") abre la versión nueva, la que explica esta guía. **Clásico** abre la versión anterior: síguela en la parte **Versión anterior** al final de esta guía. Puedes usar las dos.
> - **Si Importaciones no se despliega** y te lleva directo a la pantalla anterior, con el botón "Importar", tu organización solo tiene la versión anterior: sigue la parte **Versión anterior**. Si quieres la versión nueva, pide la activación a tu CSM.

---

## Qué son las importaciones

**Importar es subir a AFRUS muchos datos a la vez desde un archivo**, en lugar de cargarlos uno por uno. La pantalla lo resume así: *"Trae personas, transacciones y suscripciones a Afrus desde una hoja de cálculo."*

Puedes importar cuatro tipos de datos:

| Tipo | Qué trae |
|---|---|
| **Personas** | Crea o actualiza donantes y contactos |
| **Transacciones únicas** | Donaciones pasadas, con su fecha, monto y estado |
| **Suscripciones** | Donaciones recurrentes que se guardan **solo como registro**: AFRUS nunca las cobra |
| **Cargos de una suscripción** | Cobros mensuales pasados de suscripciones manuales que ya están en AFRUS |

> Si tu organización está en Brasil y quieres subir el archivo de boletos pagados del banco, eso se hace en otra pantalla. Mira la [Guía de Importaciones - itaú](../follow-up/importaciones-itau-guide.md).

## Para qué sirven

- **Traer tus contactos desde otro sistema** sin escribirlos a mano.
- **Cargar tu historial de donaciones y de donaciones mensuales,** para tener en AFRUS la información completa de cada donante.
- **Actualizar datos de personas que ya tienes.** Si una persona del archivo ya existe en AFRUS, se actualiza en lugar de duplicarse.
- **Revisar antes de guardar.** AFRUS valida el archivo y te muestra qué se va a crear, actualizar u omitir antes de escribir nada.
- **Corregir sin duplicar.** Si vuelves a subir un archivo corregido, las filas que ya se importaron se actualizan, no se repiten.
- **Deshacer un error.** Puedes deshacer una importación hasta 7 días después de terminada.

## Antes de empezar

- **Tu rol necesita permiso para importar.** Si no ves el botón "Nueva importación", pide a la persona administradora de tu organización que revise tu rol. Para importar suscripciones o sus cargos, tu rol también necesita el permiso de suscripciones.
- **Los tipos Suscripciones y Cargos de una suscripción** solo aparecen si tu organización los tiene activados. Si no los ves, pide la activación a tu CSM.
- **Tu archivo en `.xlsx` o `.csv`**, de hasta 20 MB. La pantalla te indica el máximo de filas para el tipo que elijas. Los archivos `.xls` ya no se aceptan: guárdalo como `.xlsx`.
- **La primera fila debe tener los encabezados** de las columnas, sin encabezados vacíos ni repetidos. Si es un Excel, AFRUS solo lee la primera hoja.
- **Para importar donaciones o suscripciones,** tu organización necesita una pasarela manual en la moneda de esas donaciones. Si no la tiene, escríbenos.
- **Usa la plantilla.** Cada tipo tiene su "Descargar plantilla": un Excel con las columnas, tres filas de ejemplo y una hoja **Instrucciones** con los formatos y valores válidos.

---

# Paso a paso

## Cómo importar personas o transacciones

El asistente tiene 5 pasos: **Tipo**, **Archivo**, **Mapeo**, **Validación** y **Resultado**. Te mueves entre ellos con "Atrás" y "Siguiente".

**Parte 1 — Elige qué importar y sube el archivo**

1. **Abre Importaciones.** Ve a **Data > Importaciones > Avanzado** y pulsa "Nueva importación".
   ![Menú Data con Importaciones desplegado en Clásico y Avanzado, y la pantalla Importaciones con el botón Nueva importación](img/como-importar-personas-o-transacciones-01.webp)

2. **Elige el tipo.** En *"¿Qué quieres importar?"*, elige **Personas** o **Transacciones únicas**. Si lo necesitas, pulsa "Descargar plantilla" en esa tarjeta y prepara tu archivo con ella. Luego pulsa "Siguiente".
   ![Paso Tipo con las cuatro tarjetas y Descargar plantilla](img/como-importar-personas-o-transacciones-02.webp)

   Si después cambias de tipo, se borran el archivo y el mapeo que ya hiciste.

3. **Sube el archivo.** Arrástralo a la pantalla o pulsa "elige un archivo". Verás *"Se leyeron N filas y N columnas."* Si te equivocaste de archivo, pulsa "Elegir otro archivo". Luego pulsa "Siguiente".

   Hasta que valides, el archivo no sale de tu computador: *"Afrus lee los encabezados y algunas filas en tu navegador para ayudarte a mapearlos. No se sube nada hasta que valides."*

**Parte 2 — Relaciona las columnas**

4. **Revisa el mapeo.** En la tabla **Relaciona las columnas**, cada columna de tu archivo (**Columna del archivo**) se une con un **Campo de Afrus**. AFRUS propone el campo solo cuando el encabezado se parece al nombre del campo (por ejemplo, "correo" o "e-mail" van a Email; "monto", "valor" o "importe" van a Monto). Lo que no reconoce queda en **No importar** y se ignora. En **Cómo lo lee Afrus** ves cómo quedará cada valor, por ejemplo *"Fecha no reconocida"* o *"Monto inválido"*.
   <!-- captura pendiente: como-importar-personas-o-transacciones-03 — paso Mapeo con Columna del archivo, Valores de muestra, Campo de Afrus y Cómo lo lee Afrus -->

   - Cada campo de AFRUS se usa en una sola columna, salvo **Metadatos (notas)**, que admite varias.
   - También puedes unir columnas con los **campos personalizados** de tu organización.
   - Para personas, puedes cargar el **Monto de cobro**: el monto propio de cada persona para los cobros por Pix o boleto (solo Brasil; ver la [Guía de Segmentos básicos](./segmentos-basico-guide.md)).

5. **Completa los campos obligatorios.** "Validar archivo" se activa cuando cumples lo mínimo de cada tipo:

| Tipo | Obligatorio | Recomendado |
|---|---|---|
| **Personas** | Email o documento | Nombre o nombre completo (lo necesitan las personas nuevas) |
| **Transacciones únicas** | Email o documento, Monto y Fecha; Moneda, Estado y Método de pago (en una columna o como valor por defecto) | Nombre |

6. **Pon valores por defecto (transacciones).** En **Valores por defecto de este archivo** puedes elegir **Moneda**, **Estado**, **Método de pago**, **Campaña** y **Formulario**. *"Se usan cuando la columna no está mapeada o la celda está vacía."*

7. **Relaciona los valores de Estado y Método de pago (transacciones).** Para cada valor distinto de tu archivo, elige el valor de AFRUS que le corresponde, o deja **Que Afrus lo reconozca**. Los estados de transacción son **Pagada**, **Pendiente**, **Fallida** y **Reembolsada**. *"Los valores sin relacionar que Afrus no reconozca se marcarán como error."*

8. **Revisa las opciones.**
   - **Separador decimal de los montos:** **Automático**, **Coma (1.234,56)** o **Punto (1,234.56)**. En **Automático**, un monto como 1,234 es ambiguo y se marca como error, así que elige el separador si tus montos tienen miles.
   - **Declaro que las personas nuevas de este archivo aceptaron recibir comunicaciones:** márcalo solo si tienes su consentimiento. Sin esta casilla, las personas nuevas se crean sin canales de comunicación aceptados. Las personas que ya existen nunca cambian su consentimiento.
   - **Registrar un evento de importación en cada registro:** viene apagado. Solo agrega un evento interno "importado"; nunca dispara autoresponders, CRMs ni cobros.
   - **Etiqueta adicional:** se agrega a todas las personas del archivo, además de la etiqueta automática **import-[id]**.

9. **Guarda el mapeo (opcional).** Pulsa "Guardar este mapeo", ponle un **Nombre del mapeo** y pulsa "Guardar". La próxima vez que subas un archivo con los mismos encabezados verás *"Un mapeo guardado coincide con estos encabezados"*: pulsa "Usarlo" y te ahorras el trabajo.

**Parte 3 — Valida y aplica**

10. **Valida el archivo.** Pulsa "Validar archivo". AFRUS sube el archivo y revisa fila por fila. Al terminar verás *"Todavía no se escribió nada. Revisa el resultado y aplica cuando estés listo."*
   ![Paso Validación con Se crearán, Se actualizarán, Se omitirán, Con error, Motivos y Montos por moneda](img/como-importar-personas-o-transacciones-04.webp)

   - Revisa los conteos **Se crearán**, **Se actualizarán**, **Se omitirán** y **Con error**.
   - En **Motivos**, haz clic en un motivo para ver solo sus filas (y en "Ver todas las filas" para volver).
   - En **Montos por moneda** confirma que los totales tienen sentido.
   - Si hay errores, pulsa "Descargar errores" para corregirlos en tu archivo.

   Si subiste este mismo archivo en los últimos 30 días, verás un aviso: aplicarlo otra vez **actualiza** los mismos registros en lugar de duplicarlos.

11. **Aplica la importación.** Pulsa "Aplicar importación". La validación vale 24 horas: si pasa más tiempo, pulsa "Validar de nuevo" antes de aplicar.

12. **Revisa el resultado.** Verás el avance (*"Aplicando… N de N filas"*). Puedes salir de la página: la importación sigue y su resultado queda en el historial. Al terminar verás los conteos **Creados**, **Actualizados**, **Omitidos** y **Con error**, y los botones "Descargar reporte", "Ver detalle" y "Nueva importación".
   <!-- captura pendiente: como-importar-personas-o-transacciones-05 — paso Resultado con Importación terminada, los conteos y los botones Descargar reporte, Ver detalle y Nueva importación -->

> **¿Se puede deshacer?** Sí, hasta 7 días después de terminada. Mira "Cómo deshacer una importación".

**Si cambias de opinión antes de aplicar,** pulsa "Cancelar importación" (en **Borrador** o **Validada**): *"No se escribió nada. El archivo subido se descarta."*

## Cómo importar suscripciones y sus cargos

Sirve para traer a AFRUS el historial de donaciones mensuales que cobrabas por fuera (otra plataforma, débito en el banco). Los pasos son los mismos de "Cómo importar personas o transacciones", con estas diferencias.

> **Importante:** las suscripciones importadas se guardan **solo como registro manual: AFRUS nunca las cobra.** Los cargos importados se registran solo en suscripciones manuales y no se cobra nada al donante. Estos dos tipos solo aparecen si tu organización los tiene activados, y tu rol necesita el permiso de suscripciones; si no, verás la tarjeta deshabilitada con *"Tu rol no puede importar este tipo."*

**Suscripciones:**

- **Obligatorios:** Email o documento, Monto, Moneda (columna o valor por defecto), **Frecuencia** (solo en una columna) y **Formulario** (columna o valor por defecto).
- **Frecuencia:** relaciona los valores de tu archivo con **Mensual**, **Trimestral**, **Semestral** o **Anual**.
- **Estado:** **Activa** o **Cancelada**. Si queda vacío, se importa como activa.
- **Permitir más de una suscripción por donante:** viene apagada. Así se omite al donante que ya tiene una suscripción activa o que aparece dos veces en el archivo.
- **Día de pago** (de 1 a 28) es solo informativo.

**Cargos de una suscripción:**

- **Obligatorios:** **Suscripción** (el id de AFRUS o el id externo), Fecha, Monto y Estado (columna o valor por defecto). Los estados son **Pagada**, **Fallida** y **Reembolsada**.
- **Solo en suscripciones manuales.** Si la suscripción la cobra AFRUS, la fila se rechaza.
- **Un cargo por mes.** No se aceptan meses futuros ni meses que ya tengan un cargo.

**Al aplicar,** AFRUS te pide confirmar con la ventana *"¿Aplicar esta importación?"*. Lee el aviso y pulsa "Aplicar".
<!-- captura pendiente: como-importar-suscripciones-y-cargos-01 — ventana ¿Aplicar esta importación? con el aviso de que las suscripciones importadas nunca se cobran -->

## Cómo corregir filas con error

1. **Descarga los errores.** En el paso **Validación** o en el detalle de la importación, pulsa "Descargar errores" (o "Descargar reporte" al terminar). Cada fila trae su **Motivo**.
2. **Corrige tu archivo.** Usa la tabla "Motivos de error frecuentes" de esta guía para saber qué cambiar.
3. **Vuelve a importar.** Sube el archivo corregido con "Nueva importación". Las filas que ya se importaron se **actualizan, no se duplican**.

## Cómo ver el historial y el detalle de una importación

1. **Abre el historial.** En **Data > Importaciones > Avanzado** verás el **Historial de importaciones** con las columnas **ID**, **Tipo**, **Archivo**, **Usuario**, **Fecha**, **Duración**, **Resultado** y **Estado**.
   ![Menú Data con la entrada Avanzado y el Historial de importaciones con sus filtros en dos filas y sus columnas](img/como-ver-el-historial-de-importaciones-01.webp)

2. **Filtra si lo necesitas.** Los filtros están en dos filas: arriba **Buscar por nombre de archivo**, **Tipo** y **Estado**; abajo **Usuario**, **Desde** y **Hasta**. Para borrar la búsqueda, pulsa la **x** del campo. Mientras tengas algún filtro puesto, junto al título **Historial de importaciones** aparece "Limpiar filtros", que los borra todos de una vez.

3. **Abre una importación.** Haz clic en su fila. Si todavía está en **Borrador**, **Validando**, **Validada** o **Aplicando**, vuelves al asistente donde la dejaste. Si no, se abre su detalle, **Importación #id**.

4. **Revisa el detalle.** Tiene cuatro pestañas:
   - **Resumen:** los conteos de la importación.
   - **Filas:** cada fila con su **Resultado** y su **Motivo**, con filtros.
   - **Registros creados:** lo que creó la importación.
   - **Actividad:** quién la subió y cuándo se validó, se aplicó, terminó o se deshizo.
   ![Detalle de una importación con las pestañas Resumen, Filas, Registros creados y Actividad](img/como-ver-el-historial-de-importaciones-02.webp)

Desde el detalle también puedes usar "Descargar errores", "Descargar reporte" y "Deshacer importación", y "Volver al historial".

## Cómo deshacer una importación

1. **Abre el detalle de la importación.** En el historial, haz clic en su fila.
2. **Pulsa "Deshacer importación".** Solo aparece si la importación terminó (con o sin errores), no se deshizo antes y terminó hace como máximo 7 días: *"Disponible hasta 7 días después de terminada la importación."*
3. **Lee el aviso y confirma.** Al terminar verás *"Se deshicieron N registros."* y la importación pasa a **Deshecha**.
   ![Ventana ¿Deshacer esta importación? con los botones Cancelar y Deshacer](img/como-deshacer-una-importacion-01.webp)

> **¿Qué se deshace y qué no?** Se eliminan los registros que **creó** la importación. Los registros que **actualizó** quedan como están. No se eliminan las suscripciones ni las personas que tuvieron actividad después de la importación: las verás en **No se deshicieron**, con el motivo *"No se deshizo: el registro tiene actividad posterior a la importación."*

---

## Estados de una importación

| Estado | Qué significa |
|---|---|
| **Borrador** | La empezaste y todavía no la validas |
| **Validando** | AFRUS está revisando el archivo |
| **Validada** | Lista para aplicar (la validación vale 24 horas) |
| **En cola** | Esperando su turno para aplicarse |
| **Aplicando** | AFRUS está guardando los datos |
| **Terminada** | Terminó sin errores |
| **Terminada con errores** | Algunas filas no se pudieron cargar |
| **Fallida** | La importación no se pudo completar |
| **Cancelada** | La cancelaste antes de aplicarla; no se escribió nada |
| **Deshecha** | Se deshizo |

Cada fila muestra **Se creará**, **Se actualizará** o **Se omitirá** al validar, y **Creado**, **Actualizado**, **Omitido** o **Error** al aplicar.

## Motivos de error frecuentes

| Motivo | Qué hacer |
|---|---|
| *"Sin email ni documento para identificar a la persona."* | Agrega el email o el documento en esa fila |
| *"Una persona nueva necesita nombre o nombre completo."* | Agrega el nombre o une la columna de nombre |
| *"Tu organización exige documento y la fila no lo tiene."* | Agrega el documento de la persona |
| *"Fecha no reconocida. Usa DD/MM/AAAA o AAAA-MM-DD."* o *"Fecha ambigua (parece MM/DD)…"* | Escribe la fecha como 25/10/2026 o 2026-10-25 |
| *"Monto inválido o ambiguo."* | Usa solo números y elige el **Separador decimal de los montos** |
| *"Moneda desconocida. Usa un código ISO como COP, BRL o USD."* | Escribe el código de la moneda |
| *"Estado no reconocido."* / *"Método de pago no reconocido."* / *"Frecuencia no reconocida."* | Relaciona ese valor en el paso **Mapeo** |
| *"Campaña no encontrada en tu organización."* / *"Formulario no encontrado en tu organización."* | Revisa el nombre o el id, o elige un valor por defecto |
| *"Tu organización no tiene pasarela manual para esta moneda."* | Escríbenos para activarla |
| *"El donante ya tiene una suscripción activa."* / *"El donante aparece más de una vez en el archivo."* | Revisa si es un duplicado o activa **Permitir más de una suscripción por donante** |
| *"Esta suscripción la cobra el motor de Afrus. Solo se pueden cargar cargos en suscripciones manuales."* | Ese cargo ya lo registra AFRUS: quítalo del archivo |
| *"El mes del cargo es futuro."* / *"Ese mes ya tiene un cargo."* | Revisa la fecha del cargo |
| *"Fila repetida en el archivo."* / *"Ya importado."* | Esa fila ya está; no hace falta subirla de nuevo |
| *"El archivo contiene algo que parece un número de tarjeta…"* | AFRUS nunca acepta datos de tarjeta: borra esa información del archivo |

## Preguntas frecuentes

**¿Qué diferencia hay entre Clásico y Avanzado?**
**Avanzado** es la versión nueva de Importaciones: el asistente de 5 pasos, la validación antes de guardar, el historial y la opción de deshacer. **Clásico** es la versión anterior. Las dos están en **Data > Importaciones** cuando tu organización tiene la versión nueva.

**¿AFRUS cobra las suscripciones que importo?**
No. Las suscripciones importadas son solo un registro manual; AFRUS nunca las cobra.

**¿Se envían correos automáticos a las personas importadas?**
No por importarlas. La opción **Registrar un evento de importación en cada registro** viene apagada y, aunque la actives, nunca dispara autoresponders, CRMs ni cobros.

**¿Qué pasa si subo el mismo archivo dos veces?**
Las filas que ya se importaron se actualizan, no se duplican. Si el archivo es idéntico a uno de los últimos 30 días, AFRUS te avisa antes de aplicar.

**¿Puedo subir un archivo .xls?**
No. Ábrelo en Excel y guárdalo como `.xlsx`, o como `.csv` UTF-8.

**¿Hasta cuándo puedo deshacer una importación?**
Hasta 7 días después de terminada.

**¿Las personas importadas quedan con permiso para recibir mensajes?**
Solo las personas nuevas, y solo si marcas *"Declaro que las personas nuevas de este archivo aceptaron recibir comunicaciones"*. Las que ya existen nunca cambian su consentimiento.

---

# Versión anterior

Esta parte es para las organizaciones que todavía usan la versión anterior de Importaciones. Esta pantalla se abre en la versión anterior de AFRUS, por eso se ve distinta. En ella puedes subir dos tipos de listas: **Leads** (tus contactos) y **Transacciones** (donaciones que recibiste antes o por fuera de AFRUS).

### Antes de empezar (versión anterior)

- **Tu archivo en Excel o CSV** (`.xlsx`, `.xls` o `.csv`), de hasta 20 MB.
- **Para importar donaciones:** tu organización necesita tener activa la pasarela "Simple AFRUS" en la moneda de esas donaciones. Si no la tienes, escríbenos.
- **Revisa tu archivo** con la lista de "Qué tener en cuenta al importar" de esta guía. Te ahorrará errores.

### Cómo importar un archivo (versión anterior)

1. **Abre las importaciones.** Ve a **Data > Importaciones > Clásico** (o a **Data > Importaciones**, si en tu menú no aparecen Clásico y Avanzado) y haz clic en "Importar".
   ![Lista de importaciones con el botón Importar](img/como-importar-un-archivo-01.webp)

2. **Elige qué vas a importar.** En "¿Qué desea importar?" elige **Leads** (contactos) o **Transacciones** (donaciones) y haz clic en "Continuar".
   ![Pantalla ¿Qué desea importar? con las opciones Leads y Transacciones](img/como-importar-un-archivo-02.webp)

3. **Sube tu archivo.** Haz clic en "Añadir archivos" o arrastra el archivo. Puedes subir varios a la vez.

4. **Confirma el permiso de tus contactos (solo Leads).** Marca la casilla *"Certifico que cuento con el consentimiento de las personas incluidas en este archivo para importar sus datos y enviarles comunicaciones multicanal (email, WhatsApp, SMS)."* y haz clic en "Importar".

5. **Une cada columna con su campo en AFRUS.** Por cada columna de tu archivo ("Datos archivos importados"), elige a qué dato de AFRUS corresponde ("Campos de AFRUS"). Por ejemplo: tu columna "Mail" va con correo electrónico. Así AFRUS sabe dónde guardar cada dato.
   ![Pantalla para unir las columnas del archivo con los campos de AFRUS](img/como-importar-un-archivo-05.webp)

6. **Ponle un tag (opcional).** En **Tag** puedes escribir una etiqueta para todas las personas del archivo, por ejemplo el nombre del evento donde las conociste.

7. **Solo para donaciones, completa estos datos:** la moneda (**Selección de moneda**), el estado de las donaciones (**Estatus de la transacción**: Exitosa, Pendiente, Fallida o Reembolsado) y la **Campaña** a la que pertenecen. La casilla **Disparar eventos** viene marcada; déjala así si quieres que esas donaciones se compartan con los sistemas que tengas conectados a AFRUS.

8. **Envía.** Haz clic en "Siguiente" y luego en "Enviar". Verás *"¡Listo!"*; haz clic en "Aceptar".

Al terminar, tu importación aparece en la lista. Primero dirá **En cola** o **Procesando** y, cuando termine, **Finalizado** o **Finalizado con errores**. Dentro de la consola verás el aviso *"Importación finalizada"*.

> **¿Se puede deshacer?** No hay un botón para deshacer una importación. Si importas donaciones dos veces, quedan repetidas. Revisa bien el archivo antes de enviarlo.

### Qué tener en cuenta al importar (versión anterior)

**Sobre el archivo:**

- **Usa solo la primera hoja.** Si tu Excel tiene varias hojas, AFRUS solo lee la primera.
- **La primera fila debe tener los títulos** de cada columna (Nombre, Correo, Monto…).
- **Escribe las fechas como día/mes/año**, por ejemplo 25/10/2026.

**Datos obligatorios:**

| Si importas… | Tu archivo debe tener |
|---|---|
| **Leads** (contactos) | Correo electrónico y nombre |
| **Transacciones** (donaciones) | Monto (solo números), correo electrónico y nombre |

Si falta el correo, la pantalla te deja seguir, pero todas las filas fallan. Revisa que lo hayas unido a su campo.

**Sobre los nombres, teléfonos y documentos:**

- **Nombre y apellido:** puedes usar una sola columna con el nombre completo o columnas separadas para nombre y apellido. AFRUS acepta las dos formas. Para que la información quede guardada correctamente en AFRUS, es mejor subir siempre el nombre y el apellido en columnas separadas.
- **Teléfonos:** deben ir con el indicativo del país y el signo "+".
- **Tipo de documento:** escribe el número que corresponde a cada tipo:
  - National Identification Document: **4**
  - CPF: **8** (Brasil)
  - CNPJ: **9**
  - NIE: **13** (España)
  - NIF: **14** (España)
  - Passport: **1**
  - Cédula de ciudadanía: **16**
  - Cédula de extranjería: **17**
  - RUC: **18**

**Personas repetidas:**

- AFRUS reconoce a cada persona por su **correo electrónico**. Si ya existe, la **actualiza** con los datos del archivo que no estén vacíos. Si no existe, la crea.

**Donaciones repetidas:**

- Cada fila crea una donación nueva. **Si subes el mismo archivo dos veces, las donaciones quedan duplicadas.**

> **Importante, permisos de contacto:** al importar, AFRUS marca a cada persona del archivo como que **acepta recibir comunicaciones por todos los canales**, incluso si antes se había dado de baja. Por eso, incluye solo a personas que te dieron su permiso, y saca del archivo a quienes pidieron no recibir mensajes.

**Lo que AFRUS agrega solo:**

- Cada persona importada recibe un tag automático con la fecha y la hora de la importación (empieza por "import-"). Así siempre sabes de qué importación vino.
- Las donaciones importadas no envían avisos a tu equipo.

### Resultados de una importación (versión anterior)

En la lista de **Data > Importaciones > Clásico** (o **Data > Importaciones**, si no ves Clásico y Avanzado) ves todas tus importaciones con su **Status** (estado), el **Archivo**, la **Fecha** y quién la hizo (**Importación por**). Por defecto se muestran las del mes; puedes buscar y cambiar las fechas.
![Lista de importaciones con las columnas Status, Archivo, Fecha e Importación por](img/como-importar-un-archivo-01.webp)

| Estado | Qué significa |
|---|---|
| **En cola** | Está esperando su turno |
| **Procesando** | AFRUS la está cargando |
| **Finalizado** | Terminó sin errores |
| **Finalizado con errores** | Algunas filas (o todas) no se pudieron cargar |

**Si dice "Finalizado con errores":**

1. **Abre los errores.** Haz clic en el lápiz de esa importación. Verás las filas que fallaron.
2. **Corrige el archivo.** Por ahora, corregir las filas desde esa pantalla y reenviarlas no funciona. Lo más seguro es corregir esas filas en tu archivo y volver a importar **solo esas filas**.

> **Importante:** "Finalizado con errores" aparece tanto si fallaron unas pocas filas como si fallaron todas. Revisa siempre el detalle.

Cada usuario ve solo las importaciones que hizo él. Si no encuentras una, pregúntale a la persona de tu equipo que la subió.

### Preguntas frecuentes (versión anterior)

**¿Cuántas filas puedo subir?**
El archivo puede pesar hasta 20 MB. No hay un límite de filas.

**¿Me llega un correo cuando termina la importación?**
No. El aviso *"Importación finalizada"* aparece dentro de la consola.

---

> **[Volver al índice de la sección](./README.md)** · **[Volver al índice general](../README.md)**

*Última actualización: 2026-12-21*
