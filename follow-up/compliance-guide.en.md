# Compliance guide

After reading this guide you will know what **Compliance** is, what it is for, and how to screen your donors against AML lists, from a transaction, from several at once or from the person's profile, how to run a manual check, and how to decide on the possible matches, one by one or all at once.

*Module: Follow up · Menu: **Follow up > Compliance** · Audience: administration, finance, compliance and donor care teams*

> **Important:** Compliance is only available to organizations that have the module in their contract. If you don't see it in your menu, ask your CSM to turn it on. Users with the directorio role never see Compliance.

> **About the labels in this guide:** buttons, fields and menus are written exactly as they appear in the Spanish version of the console, with the label of the English console in parentheses where it helps.

---

## What Compliance is

**Compliance screens your donors against AML (anti-money laundering) lists: international sanctions lists, politically exposed persons (PEP), watch lists and adverse media.**

To search for the person, AFRUS uses their name (or company name, for a company), their document and their country, when it has them. Your team runs each check by hand: from a transaction, from several transactions at once, from the person's profile or as a manual check, typing in the data of someone who is not linked to a donor. **It is not automatic**, and **each check has its own cost**.

Every check is recorded in **Follow up > Compliance**, with its result, who requested it and the history of your team's decisions.

## What it is for

- **Meeting your anti-money laundering and due diligence policies.** You check the donors who need it before accepting or continuing a relationship.
- **Seeing at a glance which donors need attention.** Each check ends in a clear result: **Sin riesgo** (Safe), **Por revisar** (To review), **Con riesgo** (At risk) or **No verificado** (Not verified).
- **Documenting every decision.** When your team marks a match as a false positive or confirms it, it stays in the history with who did it and an optional note.
- **Checking someone who is not a donor yet.** With a manual check you screen a person by typing in their data, without linking them to a donor or a transaction.
- **Deciding faster.** If all the pending matches of a check lead to the same decision, you mark them all at once.
- **Finding the result where you work.** You see it in the **Transacciones** (Transactions) list, in each transaction's detail and in the person's profile.
- **Exporting the record** of checks for your audits or internal reports.

## Before you start

- **Your organization must have the Compliance module.** If you don't see **Follow up > Compliance**, ask your CSM to turn it on.
- **The donor needs a first and last name, or a company name.** If they are missing, AFRUS doesn't run the search and the check has no cost. The document and country improve the search: fill them in on the person if you have them.
- **Each check has a cost.** Only check the donors worth analyzing. Ask your CSM for the price. You can see how many checks your organization has run this month in the profile menu (see [How many checks you have run this month](#how-many-checks-you-have-run-this-month)).

---

# Step by step

## How to verify the donor of a transaction

1. **Open the transaction.** Go to **Transacciones** (Transactions) and click the transaction you want to check.
2. **Find the Verificación del donante (Donor verification) card.** It is in the transaction's detail. If the donor was never checked, it explains what is screened and shows the "Verificar donante" (Verify donor) button.
3. **Click "Verificar donante".** AFRUS starts searching the lists.
   ![Verificación del donante card, not yet verified, with the Verificar donante button](img/como-verificar-al-donante-de-una-transaccion-03.webp)
4. **Wait for the result.** You will see *"Verificando… puede tardar ~30 segundos (incluye noticias negativas)."* (Checking… this can take ~30 seconds (includes adverse media).) If it is still running after about two minutes, you will see *"La verificación sigue en curso. Revisa el resultado en Compliance en unos minutos."* (The check is still running. See the result in Compliance in a few minutes.): you can close the transaction and look later in **Follow up > Compliance**.

When it finishes, the card shows the result (**Sin riesgo** (Safe), **Por revisar** (To review), **Con riesgo** (At risk) or **No verificado** (Not verified)), how many possible matches there were, the **Riesgo** (Risk) box with the score, the lists the donor appears in (**Aparece en** (Found in)), the date and who ran it. From there, click "Ver detalle" (View details) to review the matches, or "Ver todas las verificaciones" (View all checks) to go to the Compliance list.

![Verificación del donante card with the result, matches, Riesgo and Aparece en](img/como-verificar-al-donante-de-una-transaccion-04.webp)

> **What if it fails?** If the check could not be completed or data was missing, the card says so and shows "Volver a intentar" (Try again). If the first and last name (or company name) were missing, fill them in on the person before trying again: that search had no cost.

## How to verify several transactions at once

1. **Select the transactions.** In **Transacciones** (Transactions), tick the boxes of the transactions on the page you want to check.
2. **Open the action.** Click "Acciones transacciones" (Transaction actions) and choose **Revisar en listas** (Screen against lists). It is disabled if nothing is selected.
   ![Selected transactions and the Acciones transacciones menu with Revisar en listas](img/como-verificar-varias-transacciones-a-la-vez-02.webp)
3. **Confirm.** The **Revisar donantes en listas AML** (Screen donors against AML lists) dialog shows how many transactions will be checked and warns that each one is a separate paid check. Click "Confirmar" (Confirm).
   ![Revisar donantes en listas AML dialog with the Confirmar button](img/como-verificar-varias-transacciones-a-la-vez-03.webp)
4. **Follow the progress.** You will see *"Verificando {n} transacciones. Puedes seguir el avance en Procesos."* (Checking {n} transactions. Follow the progress in Processes.) Click "Ver procesos" (View processes): **Trackers > Procesos en ejecucion** (Running processes) opens, where the check appears with the type **Verificación de donantes** (Donor verification) (see the [Procesos en ejecucion guide](../trackers/procesos-en-ejecucion-guide.en.md)).

When it finishes, each transaction shows its result in the **Verificación** (Verification) column of the list.

Keep in mind:

- **You can check up to 1,000 transactions at a time.**
- **Only one bulk check at a time.** If one is already running, wait for it to finish before starting another.
- **It only works with the transactions selected on the page**, not with "the whole base".

> **Can it be undone?** No. When you confirm, each transaction is checked and charged separately. Review your selection before clicking "Confirmar".

## How to verify a person from their profile

This lets you check a donor even if they have no transaction.

1. **Open the person.** Go to **Personas** (People) and open their profile.
2. **Look at the Compliance card in the header.** It shows the person's latest result or **Sin verificar** (Not checked). If there is a result, click it to open the Compliance list filtered by that person.
3. **Go to the Contacto (Contact) tab.** The same **Verificación del donante** (Donor verification) card is there.
4. **Click "Verificar donante" (Verify donor).** The result appears on the card within seconds, just like from a transaction. The detail of this check is titled *"Verificación AML · persona"* (AML check · person).
   ![Person profile with the Compliance card in the header and the Contacto tab](img/como-verificar-a-una-persona-desde-su-perfil-04.webp)

## How to run a manual check

It lets you screen a person against the lists by typing in their data yourself, without linking them to a donor or a transaction in AFRUS. For example, to check someone before you receive their donation.

> **Important:** for now, manual checks are only for people, not companies. Like every check, it has its own cost.

1. **Open the window.** Go to **Follow up > Compliance** and click "Nueva verificación" (New check), next to "Exportar" (Export).
   ![Compliance list with the Nueva verificación button](img/como-registrar-una-verificacion-manual-01.webp)
2. **Type the name.** In **Nueva verificación manual** (New manual check), fill in **Nombre completo** (Full name). It is the only required field and needs at least 2 characters.
3. **Add whatever data you have.** **Fecha de nacimiento** (Date of birth), **Nacionalidad** (Nationality) and **Número de documento** (Document number) are optional, but they improve the search: *"Con fecha, país y documento aparecen menos homónimos."* (A date, country and document bring fewer namesakes.) The date cannot be later than today.
   ![Nueva verificación manual window with Nombre completo, Fecha de nacimiento, Nacionalidad, Número de documento and the Verificar button](img/como-registrar-una-verificacion-manual-02.webp)
4. **Click "Verificar" (Check).** AFRUS runs the search and takes you to the detail of the new check, titled *"Verificación AML · manual"* (AML check · manual). If you change your mind before that, click "Cancelar" (Cancel): nothing is searched.
5. **Wait for the result.** The detail updates by itself while the check is running. If it takes a while, you will see *"La verificación sigue en curso. Revisa el resultado en Compliance en unos minutos."* (The check is still running. See the result in Compliance in a few minutes.)
6. **Review the matches.** If the result is **Por revisar** (To review), decide on each match as in any other check (see [How to review a match](#how-to-review-a-match)).

In the detail, **Donante** (Donor) shows the name you typed with the **Manual** label, and there is no transaction. In the **Follow up > Compliance** list, the row shows that name with an icon: hover over it to see *"Verificación manual"* (Manual check).

**If the manual check doesn't finish,** the row stays as **No verificado** (Not verified) and, when you hover over the result, you will see *"La verificación no se completó. Crea una nueva verificación manual con los mismos datos."* (The check did not finish. Start a new manual check with the same data.) There is no retry button in this case: click "Nueva verificación" (New check) again. If you see *"Revisa los datos marcados e inténtalo de nuevo."* (Check the highlighted data and try again.) after clicking "Verificar", fix the highlighted fields.

> **Can it be undone?** No. When you click "Verificar" (Check) the search runs and is recorded in Compliance. Check the data first.

## How to review the Compliance list

1. **Open Compliance.** Go to **Follow up > Compliance**. It is the record of every donor check, run from a transaction or from the person's profile.
   ![Compliance list with the Nueva verificación and Exportar buttons, the date bar, search, the Resultado filter and the table](img/como-revisar-la-lista-de-compliance-01.webp)
2. **Choose the dates.** By default you see the checks of the current month. Change the range in the date bar.
3. **Search for a person.** Type their name, document, email, phone or lead ID. A search looks across all dates.
4. **Filter by result.** Use the **Resultado** (Result) filter (for example, **Por revisar** (To review) to see what is pending). Each active filter appears as a chip you can remove; "Restablecer" (Reset) removes them all.
5. **Act on each row.** In **Acciones** (Actions), "Ver detalle" (View details) opens the check. If it could not be checked, you will see "Reintentar" (Try again; opens the transaction to run it again) or "Abrir persona" (Open person; if the check was for a person). A manual check that didn't finish has no button: start a new one with "Nueva verificación" (New check).
6. **Export if you need to.** Click "Exportar" (Export): the list is exported with the filters you have applied. You will see *"La exportación ha comenzado. Puede tardar unos minutos; encontrarás el archivo en Descargas."* (The export has started. It may take a few minutes; you'll find the file in Downloads.)

**The list columns:**

| Column | What it tells you |
|---|---|
| **Fecha** (Date) | When the check was requested |
| **Nombre** (Name) | The donor (linked to their profile) and their document. For a manual check, the name and document you typed, with the *Verificación manual* (Manual check) icon |
| **Transacción** (Transaction) | The transaction it was run from, linked (empty if it was run from the person or is a manual check) |
| **Tipo** (Type) | The type of check: **AML** |
| **Resultado** (Result) | **Sin riesgo** (Safe), **Por revisar** (To review), **Con riesgo** (At risk), **No verificado** (Not verified) or **Verificando…** (Verifying…) |
| **Puntaje** (Score) | The risk score of the most serious match |
| **Listas** (Lists) | The lists with matches, or "Sin coincidencias" (No matches) |
| **Ejecutada por** (Run by) | Who on your team requested the check |
| **Acciones** (Actions) | "Ver detalle" (View details), "Reintentar" (Try again) or "Abrir persona" (Open person) |

## How to review a match

When the result is **Por revisar** (To review), your team must look at each possible match and decide whether it is the same person.

1. **Open the detail.** Click "Ver detalle" (View details) on the transaction's or person's card, or on the row in **Follow up > Compliance**. You will see the result, the number of matches, the **Riesgo** (Risk), how many you have reviewed (*"Revisadas 1 de 3"* (1 of 3 reviewed)), the donor, the transaction and who ran it.
   ![Verification detail with the result, Datos enviados al proveedor and Posibles coincidencias](img/como-revisar-una-coincidencia-en-compliance-01.webp)
2. **Check the data used.** **Datos enviados al proveedor** (Data sent to the provider) shows **Nombre completo** (Full name), **Documento** (Document), **Nacionalidad** (Nationality), **Fecha de nacimiento** (Date of birth; **Fecha de constitución** (Incorporation date) for a company) and **Tipo** (Type): **Persona** (Person) or **Empresa** (Company). "No enviado" (Not sent) means that piece of data was missing.
3. **Filter the pending ones.** In **Posibles coincidencias** (Possible matches), choose **Pendientes** (To review) to see only the ones nobody has reviewed.
4. **Compare each match.** Each one shows **Coincidencia** (Match; how closely it resembles the donor), **Riesgo** (Risk), the **PEP**, **Sanción** (Sanction) or **Noticias negativas** (Adverse media) labels, the **Listas** (Lists), the **Cargo** (Position; for PEP) and news headlines. Click "Ver fuente" (View source) to see where it comes from.
5. **Decide.** Click "Marcar falso positivo" (Mark false positive) if it is not the same person, or "Confirmar coincidencia" (Confirm match) if it is.
   ![Open match with the Marcar falso positivo and Confirmar coincidencia buttons](img/como-revisar-una-coincidencia-en-compliance-05.webp)
6. **Add a note and save.** Write in **Nota (opcional)** (Note (optional)) why you decided this way and click "Guardar" (Save).

When you finish, the match shows as **Falso positivo** (False positive) or **Coincidencia confirmada** (Confirmed match), and the result changes:

- if you confirm at least one match, the result becomes **Con riesgo** (At risk);
- if you mark all of them as false positives, it becomes **Sin riesgo** (Safe).

If you see *"La revisión se aplica a todas las transacciones de este donante verificadas con este resultado."* (The review applies to every transaction of this donor checked with this result.), your decision applies to all of those transactions at once.

> **Can it be undone?** Not from the screen. A match that has been decided no longer shows the buttons, and the decision stays in the **Historial** (History). Before saving, check the source and leave a note explaining your decision.

**The Historial (History)** of the check shows, in order: the **Solicitud** (Request), with *"Verificación solicitada"* (Check requested), or *"Verificación manual solicitada"* (Manual check requested) for a manual check, and who requested it, the **Proveedor** (Provider) answer, each **Revisión** (Review) by your team (decision, match and who made it) and, if it applies, **Persona eliminada** (Person deleted): the person was deleted or merged into another; the check keeps their saved data.

If you open the detail of a check that is still running, the page updates by itself until the result arrives, even if the connection drops for a moment. If it takes longer than usual, you will see *"La verificación sigue en curso. Revisa el resultado en Compliance en unos minutos."* (The check is still running. See the result in Compliance in a few minutes.)

## How to mark all matches at once

When you have already compared the matches of a check and they all lead to the same decision, you can apply it to every match still not reviewed in one step.

1. **Open the detail.** Click "Ver detalle" (View details) on the transaction's or person's card, or on the row in **Follow up > Compliance**.
2. **Compare the matches.** Look at each one before deciding, as in steps 3 and 4 of [How to review a match](#how-to-review-a-match). Deciding them all at once is faster, but it doesn't replace that review.
3. **Choose the decision for all.** Next to the **Posibles coincidencias** (Possible matches) title, click "Marcar todas como falso positivo" (Mark all false positive) if none is the same person, or "Confirmar todas" (Confirm all) if they are. These buttons only appear while at least one match is still not reviewed.
   ![Check detail with the Marcar todas como falso positivo and Confirmar todas buttons](img/como-marcar-todas-las-coincidencias-de-una-vez-01.webp)
4. **Check how many it applies to and add a note.** A box opens with the decision you chose and its scope, for example *"Se aplicará a 10 coincidencias sin revisar."* (Applies to 10 hits not reviewed yet.) Write in **Nota (opcional)** (Note (optional)) why you decided this way.
   ![Falso positivo box with how many matches it applies to, Nota (opcional) and the Cancelar and Guardar buttons](img/como-marcar-todas-las-coincidencias-de-una-vez-02.webp)
5. **Save.** Click "Guardar" (Save). If you change your mind, click "Cancelar" (Cancel) and nothing changes.

When you finish, the matches that were still not reviewed show as **Falso positivo** (False positive) or **Coincidencia confirmada** (Confirmed match); the ones you had already decided one by one don't change. The result updates as when you review one by one: it becomes **Sin riesgo** (Safe) if all end up as false positives, and **Con riesgo** (At risk) if at least one is confirmed. The decision stays in the **Historial** (History), with who made it and your note.

> **Can it be undone?** Not from the screen. Before saving, make sure the decision is right for every pending match.

---

## Results and what to do with each

| Result | What it means | What you can do |
|---|---|---|
| **Sin riesgo** (Safe) | There were no relevant matches, or your team marked all of them as false positives | Nothing |
| **Por revisar** (To review) | There are possible matches with a high score | Review each match (see [How to review a match](#how-to-review-a-match)) |
| **Con riesgo** (At risk) | Your team confirmed at least one match | Follow your internal policy with that donor |
| **No verificado** (Not verified) | It could not be checked, or it was never checked | See the reason below and try again |
| **Verificando…** (Verifying…) | The check is running | Wait a few seconds or minutes |

A high score does not confirm that the donor is the person on the list: it measures how risky the listed person they resemble is. That is why your team reviews each match.

**Why a check stays No verificado (Not verified)** (hover over the result in the list to see the reason):

- **The provider took too long**, **the service was unavailable**, or there was **an unexpected error**: open the transaction (or the person) and check again.
- **Donor data is missing** (first and last name, or company name): fill it in and check again. That search had no cost.
- **The screening service is not set up or has no balance**: contact AFRUS support.

## Where you see the result in Transactions

- **Verificación (Verification) column and filter.** The **Transacciones** (Transactions) list shows each transaction's result and lets you filter by **Sin riesgo** (Safe), **Por revisar** (To review), **Con riesgo** (At risk) or **No verificado** (Not verified). "No verificado" includes the ones never checked and the ones still running.
- **One click opens the detail.** Each row's result (*"Ver la verificación"* (View the check)) opens the transaction.
- **To export by result, use Compliance.** If you filter by **Verificación** and choose to export the whole base, the export is disabled with the notice *"Para exportar transacciones por resultado de verificación, usa la exportación de Compliance."* (To export transactions by verification result, use the export in Compliance.)

## How many checks you have run this month

Open the profile menu (top corner). In the **Uso de servicios** (Service usage) block, the **Revisar en listas** (Screen against lists) row shows how many checks your organization has run this month.

![Profile menu with the Uso de servicios block and the Revisar en listas row](img/compliance-uso-de-servicios-01.webp)

---

## Known limitations

- **It is not automatic.** Your team runs each check, from a transaction, from several at once, from the person's profile or as a manual check.
- **Manual checks are only for people**, not companies. If one doesn't finish, it can't be retried: start a new one with the same data.
- **Once there is a final result, the card does not offer to repeat the check.** It only shows "Volver a intentar" (Try again) when the check failed or data was missing.
  > **Pending confirmation:** how to check again a donor who already has a final result.
- **The bulk check only uses the transactions selected on the page**, up to 1,000 at a time and only one running.
- **The "Acciones transacciones" (Transaction actions) button appears in Spanish** even when the console is in English or Portuguese.

## Frequently asked questions

**How much does each check cost?**
It depends on your contract. Ask your CSM. Searches that are not run because the name is missing have no cost.

**Does a high score mean the donor is the person on the list?**
No. The score shows how risky the listed person they resemble is, not that they are the same person. A high score leaves the result as **Por revisar** (To review) so your team can decide.

**Can I check someone who is not a donor in AFRUS?**
Yes. Use "Nueva verificación" (New check) in **Follow up > Compliance** (see [How to run a manual check](#how-to-run-a-manual-check)). The check is not linked to any person or transaction.

**Can I decide all matches at once?**
Yes, the ones still not reviewed: use "Marcar todas como falso positivo" (Mark all false positive) or "Confirmar todas" (Confirm all) (see [How to mark all matches at once](#how-to-mark-all-matches-at-once)).

**Is Compliance the same as the fraud Radar?**
No. The [Radar](./radar-monitor-de-fraude-guide.en.md) shows the transactions marked as fraud. Compliance screens donors against AML lists.

**What happens if I delete or merge the person?**
The check is kept with the person's saved data, and the history shows **Persona eliminada** (Person deleted).

**Who sees Compliance?**
Every user in the organizations that have it, except users with the directorio role.

---

> **[Back to section index](./README.md)** · **[Back to main index](../README.md)**

*Last updated: 2026-12-21*
