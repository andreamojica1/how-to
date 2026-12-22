# Imports guide

With this guide you will be able to upload to AFRUS, all at once, your people, your donations and your monthly donations (subscriptions) from Excel or another system, check the result before anything is saved, and undo an import if you made a mistake.

*Module: Data · Menu: **Data > Importaciones > Avanzado** (Imports > Advanced) · Audience: data, fundraising and admin teams*

> **About the labels in this guide:** buttons and fields are written as they appear in the Spanish version of the console, with the English label of the console in parentheses.

> **Important:** there are two versions of Imports, and the **new version** (5-step wizard, history and undo) is turned on organization by organization. Look at the **Data > Importaciones** (Imports) menu:
>
> - **If it opens into two entries, Clásico (Classic) and Avanzado (Advanced)**, your organization already has the new version. **Avanzado** (Advanced), with the "Nuevo" (New) badge, opens the new version, the one this guide explains. **Clásico** (Classic) opens the previous version: follow it in the **Previous version** part at the end of this guide. You can use both.
> - **If Importaciones (Imports) doesn't open into entries** and takes you straight to the previous screen, with the "Importar" (Import) button, your organization only has the previous version: follow the **Previous version** part. If you want the new version, ask your CSM to turn it on.

---

## What imports are

**Importing means uploading a lot of data to AFRUS at once from a file**, instead of entering it one by one. The screen sums it up like this: *"Trae personas, transacciones y suscripciones a Afrus desde una hoja de cálculo."* (Bring people, transactions and subscriptions into Afrus from a spreadsheet.)

You can import four types of data:

| Type | What it brings |
|---|---|
| **Personas** (People) | Creates or updates donors and contacts |
| **Transacciones únicas** (One-off transactions) | Past donations, with their date, amount and status |
| **Suscripciones** (Subscriptions) | Recurring donations saved **as a record only**: AFRUS never charges them |
| **Cargos de una suscripción** (Charges of a subscription) | Past monthly charges of manual subscriptions that are already in AFRUS |

> If your organization is in Brazil and you want to upload the bank's file of paid boletos, that is done on another screen. See the [Importaciones - itaú guide](../follow-up/importaciones-itau-guide.en.md).

## What imports are for

- **Bringing your contacts from another system** without typing them in.
- **Loading your donation and monthly donation history,** so AFRUS has each donor's full information.
- **Updating people you already have.** If a person in the file already exists in AFRUS, they are updated instead of duplicated.
- **Checking before saving.** AFRUS validates the file and shows you what will be created, updated or skipped before writing anything.
- **Fixing without duplicating.** If you upload a corrected file again, the rows already imported are updated, not repeated.
- **Undoing a mistake.** You can undo an import up to 7 days after it finished.

## Before you start

- **Your role needs permission to import.** If you don't see the "Nueva importación" button, ask your organization's administrator to check your role. To import subscriptions or their charges, your role also needs the subscriptions permission.
- **The Suscripciones and Cargos de una suscripción types** only appear if your organization has them turned on. If you don't see them, ask your CSM to turn them on.
- **Your file in `.xlsx` or `.csv`**, up to 20 MB. The screen tells you the maximum number of rows for the type you choose. `.xls` files are no longer accepted: save it as `.xlsx`.
- **The first row must have the column headers**, with no empty or repeated headers. If it's an Excel file, AFRUS only reads the first sheet.
- **To import donations or subscriptions,** your organization needs a manual gateway in the currency of those donations. If it doesn't have one, contact us.
- **Use the template.** Each type has its "Descargar plantilla" (Download template): an Excel file with the columns, three sample rows and an **Instrucciones** (Instructions) sheet with the valid formats and values.

---

# Step by step

## How to import people or transactions

The wizard has 5 steps: **Tipo** (Type), **Archivo** (File), **Mapeo** (Mapping), **Validación** (Validation) and **Resultado** (Result). You move between them with "Atrás" (Back) and "Siguiente" (Next).

**Part 1 — Choose what to import and upload the file**

1. **Open Imports.** Go to **Data > Importaciones > Avanzado** (Imports > Advanced) and click "Nueva importación" (New import).
   ![Data menu with Importaciones opened into Clásico and Avanzado, and the Importaciones screen with the Nueva importación button](img/como-importar-personas-o-transacciones-01.webp)

2. **Choose the type.** In *"¿Qué quieres importar?"* (What do you want to import?), choose **Personas** or **Transacciones únicas**. If you need it, click "Descargar plantilla" on that card and prepare your file with it. Then click "Siguiente".
   ![Tipo step with the four cards and Descargar plantilla](img/como-importar-personas-o-transacciones-02.webp)

   If you change the type later, the file and the mapping you already did are cleared.

3. **Upload the file.** Drag it onto the screen or click "elige un archivo" (choose a file). You will see *"Se leyeron N filas y N columnas."* (N rows and N columns were read.) If it's the wrong file, click "Elegir otro archivo" (Choose another file). Then click "Siguiente".

   Until you validate, the file doesn't leave your computer: *"Afrus lee los encabezados y algunas filas en tu navegador para ayudarte a mapearlos. No se sube nada hasta que valides."* (Afrus reads the headers and some rows in your browser to help you map them. Nothing is uploaded until you validate.)

**Part 2 — Match the columns**

4. **Review the mapping.** In the **Relaciona las columnas** (Match the columns) table, each column of your file (**Columna del archivo**, File column) is matched with a **Campo de Afrus** (Afrus field). AFRUS suggests the field automatically when the header looks like the field's name (for example, "correo" or "e-mail" go to Email; "monto", "valor" or "importe" go to Amount). Anything it doesn't recognize stays in **No importar** (Don't import) and is ignored. In **Cómo lo lee Afrus** (How Afrus reads it) you see how each value will look, for example *"Fecha no reconocida"* (Date not recognized) or *"Monto inválido"* (Invalid amount).
   <!-- captura pendiente: como-importar-personas-o-transacciones-03 — paso Mapeo con Columna del archivo, Valores de muestra, Campo de Afrus y Cómo lo lee Afrus -->

   - Each AFRUS field is used in only one column, except **Metadatos (notas)** (Metadata (notes)), which accepts several.
   - You can also match columns with your organization's **custom fields**.
   - For people, you can load the **Monto de cobro** (Charge amount): each person's own amount for Pix or boleto charges (Brazil only; see the [Basic segments guide](./segmentos-basico-guide.en.md)).

5. **Fill in the required fields.** "Validar archivo" (Validate file) turns on when you meet the minimum for each type:

| Type | Required | Recommended |
|---|---|---|
| **Personas** | Email or document | First name or full name (new people need it) |
| **Transacciones únicas** | Email or document, Amount and Date; Currency, Status and Payment method (in a column or as a default value) | Name |

6. **Set default values (transactions).** In **Valores por defecto de este archivo** (Default values for this file) you can choose **Moneda** (Currency), **Estado** (Status), **Método de pago** (Payment method), **Campaña** (Campaign) and **Formulario** (Form). *"Se usan cuando la columna no está mapeada o la celda está vacía."* (They are used when the column is not mapped or the cell is empty.)

7. **Match the Status and Payment method values (transactions).** For each different value in your file, choose the AFRUS value that matches it, or leave **Que Afrus lo reconozca** (Let Afrus recognize it). The transaction statuses are **Pagada** (Paid), **Pendiente** (Pending), **Fallida** (Failed) and **Reembolsada** (Refunded). *"Los valores sin relacionar que Afrus no reconozca se marcarán como error."* (Unmatched values that Afrus doesn't recognize will be marked as an error.)

8. **Review the options.**
   - **Separador decimal de los montos** (Decimal separator for amounts): **Automático** (Automatic), **Coma (1.234,56)** (Comma) or **Punto (1,234.56)** (Dot). In **Automático**, an amount like 1,234 is ambiguous and is marked as an error, so choose the separator if your amounts have thousands.
   - **Declaro que las personas nuevas de este archivo aceptaron recibir comunicaciones** (I declare that the new people in this file agreed to receive communications): only tick it if you have their consent. Without it, new people are created with no accepted communication channels. People who already exist never change their consent.
   - **Registrar un evento de importación en cada registro** (Record an import event on each record): off by default. It only adds an internal "imported" event; it never triggers autoresponders, CRMs or charges.
   - **Etiqueta adicional** (Additional tag): added to everyone in the file, on top of the automatic **import-[id]** tag.

9. **Save the mapping (optional).** Click "Guardar este mapeo" (Save this mapping), give it a **Nombre del mapeo** (Mapping name) and click "Guardar" (Save). Next time you upload a file with the same headers you will see *"Un mapeo guardado coincide con estos encabezados"* (A saved mapping matches these headers): click "Usarlo" (Use it) and save yourself the work.

**Part 3 — Validate and apply**

10. **Validate the file.** Click "Validar archivo" (Validate file). AFRUS uploads the file and checks it row by row. When it finishes you will see *"Todavía no se escribió nada. Revisa el resultado y aplica cuando estés listo."* (Nothing has been written yet. Review the result and apply when you're ready.)
   ![Validación step with Se crearán, Se actualizarán, Se omitirán, Con error, Motivos and Montos por moneda](img/como-importar-personas-o-transacciones-04.webp)

   - Check the counts **Se crearán** (Will be created), **Se actualizarán** (Will be updated), **Se omitirán** (Will be skipped) and **Con error** (With errors).
   - In **Motivos** (Reasons), click a reason to see only its rows (and "Ver todas las filas", See all rows, to go back).
   - In **Montos por moneda** (Amounts by currency), confirm the totals make sense.
   - If there are errors, click "Descargar errores" (Download errors) to fix them in your file.

   If you uploaded this same file in the last 30 days, you will see a notice: applying it again **updates** the same records instead of duplicating them.

11. **Apply the import.** Click "Aplicar importación" (Apply import). The validation is valid for 24 hours: after that, click "Validar de nuevo" (Validate again) before applying.

12. **Check the result.** You will see the progress (*"Aplicando… N de N filas"*, Applying… N of N rows). You can leave the page: the import keeps going and its result stays in the history. When it finishes you will see the counts **Creados** (Created), **Actualizados** (Updated), **Omitidos** (Skipped) and **Con error** (With errors), and the buttons "Descargar reporte" (Download report), "Ver detalle" (View detail) and "Nueva importación".
   <!-- captura pendiente: como-importar-personas-o-transacciones-05 — paso Resultado con Importación terminada, los conteos y los botones Descargar reporte, Ver detalle y Nueva importación -->

> **Can it be undone?** Yes, up to 7 days after it finished. See "How to undo an import".

**If you change your mind before applying,** click "Cancelar importación" (Cancel import) while it is **Borrador** (Draft) or **Validada** (Validated): *"No se escribió nada. El archivo subido se descarta."* (Nothing was written. The uploaded file is discarded.)

## How to import subscriptions and their charges

Use this to bring into AFRUS the history of monthly donations you collected elsewhere (another platform, a bank debit). The steps are the same as in "How to import people or transactions", with these differences.

> **Important:** imported subscriptions are saved **as a manual record only: AFRUS never charges them.** Imported charges are only recorded on manual subscriptions and nothing is charged to the donor. These two types only appear if your organization has them turned on, and your role needs the subscriptions permission; otherwise you will see the card disabled with *"Tu rol no puede importar este tipo."* (Your role can't import this type.)

**Suscripciones (Subscriptions):**

- **Required:** Email or document, Amount, Currency (column or default value), **Frecuencia** (Frequency; only in a column) and **Formulario** (Form; column or default value).
- **Frequency:** match the values in your file with **Mensual** (Monthly), **Trimestral** (Quarterly), **Semestral** (Semiannual) or **Anual** (Annual).
- **Status:** **Activa** (Active) or **Cancelada** (Canceled). If it's empty, it is imported as active.
- **Permitir más de una suscripción por donante** (Allow more than one subscription per donor): off by default. That way, a donor who already has an active subscription or appears twice in the file is skipped.
- **Día de pago** (Payment day, 1 to 28) is for information only.

**Cargos de una suscripción (Charges of a subscription):**

- **Required:** **Suscripción** (Subscription; the AFRUS id or the external id), Date, Amount and Status (column or default value). The statuses are **Pagada** (Paid), **Fallida** (Failed) and **Reembolsada** (Refunded).
- **Only on manual subscriptions.** If AFRUS charges the subscription, the row is rejected.
- **One charge per month.** Future months and months that already have a charge are not accepted.

**When you apply,** AFRUS asks you to confirm in the *"¿Aplicar esta importación?"* (Apply this import?) window. Read the notice and click "Aplicar" (Apply).
<!-- captura pendiente: como-importar-suscripciones-y-cargos-01 — ventana ¿Aplicar esta importación? con el aviso de que las suscripciones importadas nunca se cobran -->

## How to fix rows with errors

1. **Download the errors.** In the **Validación** step or in the import's detail, click "Descargar errores" (Download errors), or "Descargar reporte" (Download report) when it's finished. Each row has its **Motivo** (Reason).
2. **Fix your file.** Use the "Common error reasons" table in this guide to know what to change.
3. **Import again.** Upload the corrected file with "Nueva importación". Rows already imported are **updated, not duplicated**.

## How to see the history and the detail of an import

1. **Open the history.** In **Data > Importaciones > Avanzado** (Imports > Advanced) you will see the **Historial de importaciones** (Import history) with the columns **ID**, **Tipo** (Type), **Archivo** (File), **Usuario** (User), **Fecha** (Date), **Duración** (Duration), **Resultado** (Result) and **Estado** (Status).
   ![Data menu with the Avanzado entry and the Historial de importaciones with its filters in two rows and its columns](img/como-ver-el-historial-de-importaciones-01.webp)

2. **Filter if you need to.** The filters are in two rows: on top **Buscar por nombre de archivo** (Search file name), **Tipo** (Type) and **Estado** (Status); below **Usuario** (User), **Desde** (From) and **Hasta** (To). To clear the search, click the **x** in the field. While any filter is set, "Limpiar filtros" (Clear filters) appears next to the **Historial de importaciones** (Import history) title and clears them all at once.

3. **Open an import.** Click its row. If it is still **Borrador**, **Validando** (Validating), **Validada** or **Aplicando** (Applying), you go back to the wizard where you left it. Otherwise its detail opens, **Importación #id** (Import #id).

4. **Review the detail.** It has four tabs:
   - **Resumen** (Summary): the import's counts.
   - **Filas** (Rows): each row with its **Resultado** and **Motivo**, with filters.
   - **Registros creados** (Created records): what the import created.
   - **Actividad** (Activity): who uploaded it and when it was validated, applied, finished or undone.
   ![Import detail with the Resumen, Filas, Registros creados and Actividad tabs](img/como-ver-el-historial-de-importaciones-02.webp)

From the detail you can also use "Descargar errores", "Descargar reporte" and "Deshacer importación" (Undo import), and "Volver al historial" (Back to history).

## How to undo an import

1. **Open the import's detail.** In the history, click its row.
2. **Click "Deshacer importación" (Undo import).** It only appears if the import finished (with or without errors), hasn't been undone before and finished at most 7 days ago: *"Disponible hasta 7 días después de terminada la importación."* (Available up to 7 days after the import finished.)
3. **Read the notice and confirm.** When it finishes you will see *"Se deshicieron N registros."* (N records were undone.) and the import changes to **Deshecha** (Undone).
   ![¿Deshacer esta importación? window with the Cancelar and Deshacer buttons](img/como-deshacer-una-importacion-01.webp)

> **What is undone and what isn't?** The records the import **created** are deleted. The records it **updated** stay as they are. Subscriptions and people with activity after the import are not deleted: you will see them in **No se deshicieron** (Not undone), with the reason *"No se deshizo: el registro tiene actividad posterior a la importación."* (Not undone: the record has activity after the import.)

---

## Import statuses

| Status | What it means |
|---|---|
| **Borrador** (Draft) | You started it and haven't validated it yet |
| **Validando** (Validating) | AFRUS is checking the file |
| **Validada** (Validated) | Ready to apply (the validation is valid for 24 hours) |
| **En cola** (Queued) | Waiting its turn to be applied |
| **Aplicando** (Applying) | AFRUS is saving the data |
| **Terminada** (Finished) | It finished with no errors |
| **Terminada con errores** (Finished with errors) | Some rows couldn't be loaded |
| **Fallida** (Failed) | The import couldn't be completed |
| **Cancelada** (Canceled) | You canceled it before applying; nothing was written |
| **Deshecha** (Undone) | It was undone |

Each row shows **Se creará** (Will be created), **Se actualizará** (Will be updated) or **Se omitirá** (Will be skipped) when validating, and **Creado** (Created), **Actualizado** (Updated), **Omitido** (Skipped) or **Error** when applying.

## Common error reasons

| Reason | What to do |
|---|---|
| *"Sin email ni documento para identificar a la persona."* (No email or document to identify the person.) | Add the email or the document on that row |
| *"Una persona nueva necesita nombre o nombre completo."* (A new person needs a first name or full name.) | Add the name or match the name column |
| *"Tu organización exige documento y la fila no lo tiene."* (Your organization requires a document and the row has none.) | Add the person's document |
| *"Fecha no reconocida. Usa DD/MM/AAAA o AAAA-MM-DD."* or *"Fecha ambigua (parece MM/DD)…"* (Date not recognized / Ambiguous date) | Write the date as 25/10/2026 or 2026-10-25 |
| *"Monto inválido o ambiguo."* (Invalid or ambiguous amount.) | Use numbers only and choose the **Separador decimal de los montos** |
| *"Moneda desconocida. Usa un código ISO como COP, BRL o USD."* (Unknown currency.) | Write the currency code |
| *"Estado no reconocido."* / *"Método de pago no reconocido."* / *"Frecuencia no reconocida."* (Status / Payment method / Frequency not recognized.) | Match that value in the **Mapeo** step |
| *"Campaña no encontrada en tu organización."* / *"Formulario no encontrado en tu organización."* (Campaign / Form not found in your organization.) | Check the name or id, or choose a default value |
| *"Tu organización no tiene pasarela manual para esta moneda."* (Your organization has no manual gateway for this currency.) | Contact us to turn it on |
| *"El donante ya tiene una suscripción activa."* / *"El donante aparece más de una vez en el archivo."* (The donor already has an active subscription / appears more than once in the file.) | Check whether it's a duplicate, or turn on **Permitir más de una suscripción por donante** |
| *"Esta suscripción la cobra el motor de Afrus. Solo se pueden cargar cargos en suscripciones manuales."* (AFRUS charges this subscription. Charges can only be loaded on manual subscriptions.) | AFRUS already records that charge: remove it from the file |
| *"El mes del cargo es futuro."* / *"Ese mes ya tiene un cargo."* (The charge month is in the future / That month already has a charge.) | Check the charge date |
| *"Fila repetida en el archivo."* / *"Ya importado."* (Repeated row in the file / Already imported.) | That row is already there; no need to upload it again |
| *"El archivo contiene algo que parece un número de tarjeta…"* (The file contains something that looks like a card number…) | AFRUS never accepts card data: delete that information from the file |

## Frequently asked questions

**What is the difference between Clásico (Classic) and Avanzado (Advanced)?**
**Avanzado** (Advanced) is the new version of Imports: the 5-step wizard, validation before anything is saved, the history and undo. **Clásico** (Classic) is the previous version. Both are under **Data > Importaciones** (Imports) when your organization has the new version.

**Does AFRUS charge the subscriptions I import?**
No. Imported subscriptions are only a manual record; AFRUS never charges them.

**Are automatic emails sent to imported people?**
Not because of the import. The **Registrar un evento de importación en cada registro** option is off by default and, even if you turn it on, it never triggers autoresponders, CRMs or charges.

**What happens if I upload the same file twice?**
Rows already imported are updated, not duplicated. If the file is identical to one from the last 30 days, AFRUS warns you before applying.

**Can I upload an .xls file?**
No. Open it in Excel and save it as `.xlsx`, or as a UTF-8 `.csv`.

**Until when can I undo an import?**
Up to 7 days after it finished.

**Do imported people end up with permission to receive messages?**
Only new people, and only if you tick *"Declaro que las personas nuevas de este archivo aceptaron recibir comunicaciones"*. People who already exist never change their consent.

---

# Previous version

This part is for organizations that still use the previous version of Imports. This screen opens in the previous version of AFRUS, which is why it looks different. In it you can upload two kinds of lists: **Leads** (your contacts) and **Transacciones** (Transactions: donations you received earlier or outside AFRUS).

### Before you start (previous version)

- **Your file in Excel or CSV** (`.xlsx`, `.xls` or `.csv`), up to 20 MB.
- **To import donations:** your organization needs the "Simple AFRUS" gateway active in the currency of those donations. If you don't have it, contact us.
- **Check your file** against the "What to check before importing" list in this guide. It will save you errors.

### How to import a file (previous version)

1. **Open imports.** Go to **Data > Importaciones > Clásico** (Imports > Classic), or to **Data > Importaciones** if your menu doesn't show Clásico and Avanzado, and click "Importar" (Import).
   ![Import list with the Importar button](img/como-importar-un-archivo-01.webp)

2. **Choose what you will import.** Under "¿Qué desea importar?" (What do you want to import?) choose **Leads** (contacts) or **Transacciones** (donations) and click "Continuar" (Continue).
   ![What do you want to import screen with the Leads and Transacciones options](img/como-importar-un-archivo-02.webp)

3. **Upload your file.** Click "Añadir archivos" (Add files) or drag the file in. You can upload several at once.

4. **Confirm your contacts' permission (Leads only).** Check the box *"Certifico que cuento con el consentimiento de las personas incluidas en este archivo para importar sus datos y enviarles comunicaciones multicanal (email, WhatsApp, SMS)."* (I certify that I have the consent of the people in this file to import their data and send them multichannel communications) and click "Importar".

5. **Match each column to its AFRUS field.** For each column in your file ("Datos archivos importados", imported file data), choose which AFRUS data it matches ("Campos de AFRUS", AFRUS fields). For example: your "Mail" column goes with email. This way AFRUS knows where to save each piece of data.
   ![Screen to match file columns with AFRUS fields](img/como-importar-un-archivo-05.webp)

6. **Add a tag (optional).** In **Tag** you can write a tag for everyone in the file, for example the name of the event where you met them.

7. **For donations only, fill in:** the currency (**Selección de moneda**), the donations' status (**Estatus de la transacción**: Exitosa/Successful, Pendiente/Pending, Fallida/Failed or Reembolsado/Refunded) and the **Campaña** (Campaign) they belong to. The **Disparar eventos** (Trigger events) box comes checked; leave it that way if you want those donations shared with the systems you have connected to AFRUS.

8. **Send.** Click "Siguiente" (Next) and then "Enviar" (Send). You will see *"¡Listo!"* (Done!); click "Aceptar" (OK).

When you finish, your import appears in the list. First it says **En cola** (Queued) or **Procesando** (Processing) and, when done, **Finalizado** (Finished) or **Finalizado con errores** (Finished with errors). Inside the console you will see the notice *"Importación finalizada"* (Import finished).

> **Can it be undone?** There is no button to undo an import. If you import donations twice, they are duplicated. Check the file carefully before sending it.

### What to check before importing (previous version)

**About the file:**

- **Use only the first sheet.** If your Excel file has several sheets, AFRUS only reads the first one.
- **The first row must have the column titles** (Name, Email, Amount…).
- **Write dates as day/month/year**, for example 25/10/2026.

**Required data:**

| If you import… | Your file must have |
|---|---|
| **Leads** (contacts) | Email and name |
| **Transacciones** (donations) | Amount (numbers only), email and name |

If the email is missing, the screen lets you continue, but every row fails. Make sure you matched it to its field.

**About names, phones and documents:**

- **First and last name:** you can use one column with the full name or separate columns for first and last name. AFRUS accepts both. For the information to be stored correctly in AFRUS, it is always best to upload first and last name in separate columns.
- **Phones:** they must include the country code and the "+" sign.
- **Document type:** write the number that matches each type:
  - National Identification Document: **4**
  - CPF: **8** (Brazil)
  - CNPJ: **9**
  - NIE: **13** (Spain)
  - NIF: **14** (Spain)
  - Passport: **1**
  - Cédula de ciudadanía: **16**
  - Cédula de extranjería: **17**
  - RUC: **18**

**Repeated people:**

- AFRUS recognizes each person by their **email**. If they already exist, they are **updated** with the file's non-empty data. If not, they are created.

**Repeated donations:**

- Each row creates a new donation. **If you upload the same file twice, the donations are duplicated.**

> **Important, contact permissions:** when importing, AFRUS marks each person in the file as **accepting communications on all channels**, even if they had unsubscribed before. So include only people who gave you their permission, and remove from the file anyone who asked not to receive messages.

**What AFRUS adds automatically:**

- Each imported person gets an automatic tag with the import's date and time (it starts with "import-"). That way you always know which import they came from.
- Imported donations don't send notifications to your team.

### Import results (previous version)

In the **Data > Importaciones > Clásico** (Imports > Classic) list, or **Data > Importaciones** if you don't see Clásico and Avanzado, you see all your imports with their **Status**, **Archivo** (File), **Fecha** (Date) and who did it (**Importación por**, Imported by). By default the current month is shown; you can search and change the dates.
![Import list with the Status, Archivo, Fecha and Importación por columns](img/como-importar-un-archivo-01.webp)

| Status | What it means |
|---|---|
| **En cola** (Queued) | Waiting its turn |
| **Procesando** (Processing) | AFRUS is loading it |
| **Finalizado** (Finished) | Finished without errors |
| **Finalizado con errores** (Finished with errors) | Some rows (or all) couldn't be loaded |

**If it says "Finalizado con errores":**

1. **Open the errors.** Click the pencil on that import. You will see the rows that failed.
2. **Fix the file.** For now, fixing the rows on that screen and resending them doesn't work. The safest way is to fix those rows in your file and import **only those rows** again.

> **Important:** "Finalizado con errores" appears whether a few rows failed or all of them. Always check the detail.

Each user only sees the imports they did. If you can't find one, ask the person on your team who uploaded it.

### Frequently asked questions (previous version)

**How many rows can I upload?**
The file can be up to 20 MB. There is no row limit.

**Do I get an email when the import finishes?**
No. The *"Importación finalizada"* notice appears inside the console.

---

> **[Back to section index](./README.md)** · **[Back to main index](../README.md)**

*Last updated: 2026-12-21*
