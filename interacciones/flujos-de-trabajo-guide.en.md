# Workflows guide

With this guide you will be able to build automated sequences of emails, tags and points that AFRUS runs person by person: who enters, what happens at each step, when they leave and how to read the results.

*Module: Flujos de trabajo (Workflows) · Menu: **Interacciones > Flujos de trabajo** (Interactions > Workflows) · Audience: communications, fundraising and donor care teams*

> **About the labels in this guide:** buttons, fields and menus are written exactly as they appear in the Spanish version of the console, with the label of the English console in parentheses where it helps.

---

## What a workflow is

**A workflow is an automated sequence of steps that AFRUS runs for each person, one by one.** Steps can be emails, tags, scoring points or moving the person to another workflow.

Each person enters when they meet an **entry trigger** (for example, they receive a tag or make a donation), moves forward step by step according to the waits you set, and leaves when they finish or when they meet an exit condition. Each person's clock starts when they enter, so two people who enter on different days get the same steps, each at their own pace.

On screen you will see "workflow", "flujo" or "sequence": all three mean the same thing.

## What it is for

- **Welcome, thank or follow up with no manual work.** After a tag, a donation, a birthday or an assigned reward.
- **Space several emails over time.** You set the wait between steps once, without scheduling each send.
- **Organize and score your database.** Add or remove tags and add or subtract scoring points as part of the sequence.
- **Chain sequences.** When one ends, move the person to another workflow.
- **Deliver incentives.** Send digital gifts and cards for someone else (see the [Incentives guide](../incentivos/incentivos-guide.en.md)).
- **Stop writing to people who already reached the goal.** With an exit condition marked as **Meta** (Goal), the person leaves and you measure how many got there.

## Before you start

- **Available to every organization.** Find it in **Interacciones > Flujos de trabajo** (Interactions > Workflows).
- **Verified email domain.** It is the only requirement to create a workflow. Above the list you will see a card with your domain status: **Dominio verificado** (Verified Domain), **No tienes un dominio verificado para Email** (You don't have a verified domain for Email) or **Error en registros DNS** (Error in DNS Records). If it is not verified, the "Nuevo workflow" (New workflow) button is disabled with the notice *"Verifica el dominio de envío de correo antes de crear un workflow."* (Verify your email sending domain before creating a workflow.)

> **Recommended:** the card's "Configurar DNS" (Configure DNS) button opens the previous version of AFRUS, which is why it looks different. That is where you set up your domain; if you need help, write to your CSM.

---

# Step by step

## How to create a workflow

1. **Open the section.** Go to **Interacciones > Flujos de trabajo** (Interactions > Workflows). You will see your domain card, the "Importar de Afrus Classic" (Import from Afrus Classic) and "Nuevo workflow" (New workflow) buttons, the **Todos** (All) and **Archivado** (Archived) tabs and the workflows table.
   <!-- captura pendiente: como-crear-un-flujo-de-trabajo-01 — Workflows list with the Verified Domain card, the Import from Afrus Classic and New workflow buttons, the All and Archived tabs and the table -->

2. **Start a new one.** Click "Nuevo workflow".
   <!-- captura pendiente: como-crear-un-flujo-de-trabajo-02 — New workflow dialog with the Name and Description fields -->

3. **Name it.** In **Nuevo flujo de trabajo** (New workflow), type the **Nombre** (Name, required) and, if you like, a **Descripción** (Description). Use a name your team will recognize, for example "Welcome new donors".

4. **Create the workflow.** Click "Crear" (Create).

When you finish, the workflow is in **Borrador** (Draft) and the builder opens. Nobody enters while it is a Draft, so you can build it calmly.

### Other ways to start

- **Duplicate a workflow.** In the list, open the workflow's three-dot menu and choose "Duplicar" (Duplicate). A copy is created in **Borrador** (Draft) with its triggers, steps, emails, goal, re-enrollment and send window. You will see *"Flujo duplicado como borrador"* (Workflow duplicated as a draft). Enrolling people who already matched is not copied: it stays off.
- **Import from Afrus Classic.** Click "Importar de Afrus Classic" (Import from Afrus Classic), choose a sequence from the previous version and click "Importar" (Import). A new workflow is created in **Borrador** and AFRUS shows *"Revisa antes de abrir el constructor"* (Review before opening the builder) with what you need to complete (for example, *"Debes elegir el remitente antes de activar"* (Choose a sender before activating)).

> **Important:** if the sequence is still active in Afrus Classic, you will see *"La secuencia de Afrus Classic sigue activa: pausala en Afrus Classic antes de activar esta copia, o los leads recibirán ambas."* (The Afrus Classic sequence is still active: pause it in Afrus Classic before activating this copy, or leads will receive both.) Pause the Classic one before activating the new one so nobody gets the emails twice.

> **Can it be undone?** A workflow cannot be deleted from the screen, not even a copy made by mistake. If you won't use it, leave it in **Borrador** or archive it after activating it.

## How to define who enters a workflow

1. **Open enrollment.** In the builder, click the **Inscripción** (Enrollment) block. On the right you will see **Disparadores de entrada** (Entry triggers).
   <!-- captura pendiente: como-definir-quien-entra-en-un-flujo-01 — builder with the Enrollment block selected and the Entry triggers panel with the Type field open -->

2. **Choose the trigger type.** In **Tipo** (Type), choose one of these options and complete it:

   | Type | Who enters | What you fill in |
   |---|---|---|
   | **Etiqueta agregada** (Tag added) | Whoever receives that tag | The **Etiqueta** (Tag) (the search box shows your tags as you type) |
   | **Evento** (Event) | Whoever generates that event, for example a donation | The **Tipo de evento** (Event type) and, optionally, **Campaña (opcional)** (Campaign, optional) and **Formulario (opcional)** (Form, optional) |
   | **Cumpleaños** (Birthday) | Each person, on their date of birth | Nothing else: you will see the **Zona horaria** (Timezone) that will be used |
   | **Recompensa asignada** (Reward assigned) | Whoever receives a paid reward: when the donation is confirmed or, for scheduled gifts, on the chosen date | Optionally, **Campaña (opcional)**, **Incentivo (opcional)** (Incentive, optional) and **Para terceros** (For third parties) |

3. **Add the trigger.** Click "Agregar disparador" (Add trigger). The button becomes active once you choose the tag or the event type.

When you finish you will see the trigger in the list with its full description. You can edit it with the pencil (except **Cumpleaños**) or delete it with the trash can. If you add several triggers, the person only needs to meet one.

**What to keep in mind for each type:**

- **Evento**: if you choose a campaign or a form, only events in that campaign or coming through that widget count. Event types are shown with their technical English names: `donation`, `subscription`, `recurrent_charge` (recurring charge), `failed_donation`, `failed_subscription`, `cancelled_subscription`, `donation_pending`, `lead` (new lead), `registration` and `abandoned_lead`.
- **Cumpleaños**: only people with a date of birth on file enter, at most once a year in each workflow. For them to enter again the next year, turn on **Permitir reinscripción** (Allow re-enrollment). The timezone is taken from your profile when the trigger is created and cannot be changed later: if you need another one, delete the trigger and create it again.
- **Recompensa asignada**: in **Para terceros** choose **Todas las recompensas** (All rewards), **Solo obsequios para terceros** (Third-party gifts only) or **Solo recompensas del propio donante** (Donor's own rewards only). This trigger requires **Permitir reinscripción** to be on (*"Requiere la reinscripción activada: cada recompensa es una nueva inscripción."* (Requires re-enrollment on: every reward is a new enrollment.)). It works best with a single step: if the workflow has more, you will see a notice. In the emails of these workflows you also get the merge tags for the transaction and for the person receiving the gift.

## How to build the steps of a workflow

1. **Add a step.** Click "Agregar paso" (Add step) (top right of the canvas) or the **+** that appears on a connection to insert it right there.
   <!-- captura pendiente: como-armar-los-pasos-de-un-flujo-01 — builder canvas with Enrollment, two steps joined by "wait 2 days", Exit / Goal and the step type menu open -->

2. **Choose the step type.**

   | Step | What it does |
   |---|---|
   | **Enviar correo** (Send email) | Sends the person an email (see the next section) |
   | **Agregar etiqueta** (Add tag) / **Eliminar etiqueta** (Remove tag) | Adds or removes a **Etiqueta** (Tag) on the person |
   | **Agregar puntos** (Add points) / **Restar puntos** (Subtract points) | Adds or subtracts scoring **Puntos** (Points) (a whole number greater than zero) |
   | **Iniciar otro flujo** (Start another workflow) | Moves the person to the **Flujo destino** (Target workflow) you choose |

3. **Set up the step.** Click the step and fill in its details in the right-hand panel. A step missing something required shows *"Incompleto — falta:"* (Incomplete — missing:) with what it lacks.

4. **Set the wait.** In **Demora** (Delay) and **Unidad** (Unit) (**minutos** (minutes), **horas** (hours), **días** (days) or **semanas** (weeks)) set how long to wait before running the step. For the first step it counts from when the person enters; for the others, from the previous step. The connection between steps shows it, for example "esperar 2 días" (wait 2 days).

5. **Reorder if needed.** Drag the step by its handle. The new order is saved when you drop it.

**Keep in mind:**

- A new step starts with a 0-minute wait, that is, as soon as possible. 0 is only allowed in minutes: with hours, days or weeks you will see *"Usa 1 o más, o cambia la unidad a minutos."* (Use 1 or more, or switch the unit to minutes.)
- A step's type cannot be changed: delete it and create another.
- The step's trash can deletes it without asking for confirmation. If people were waiting for that step, they move on to the next one (or finish the workflow if none is left).
- In **Iniciar otro flujo**, if the target workflow is not active you will see *"Este flujo no está activo. El paso se omitirá hasta que se active."* (This workflow is not active. The step will be skipped until it is activated.) Activate the target workflow so people move into it.

## How to set up an email in a workflow

Click a **Enviar correo** (Send email) step. **Email del paso** (Step email) opens on the right. Each field is saved when you leave it.

1. **Write the subject.** In **Asunto** (Subject), type what the person will see in their inbox. With "Mapa de merge tags" (Merge Tags Map) you insert the person's details (for example, their name) where the cursor is.
   <!-- captura pendiente: como-configurar-un-correo-en-un-flujo-01 — Step email panel with Subject, Merge Tags Map, From name, From email, Reply-to, Attachments and the Edit email and Preview email buttons -->

2. **Choose the sender.** Fill in **Nombre del remitente** (From name) and choose the **Email del remitente** (From email) from the list: you will see your organization's authorized addresses and the AFRUS one.

3. **Add a reply address (optional).** In **Responder a** (Reply-to), type the email that will receive replies.

4. **Attach a PDF (optional).** In **Adjuntos** (Attachments), click "Agregar adjunto" (Add attachment), choose the **Plantilla** (Template) and, if you like, type the **Nombre del archivo (opcional)** (File name, optional). AFRUS generates the PDF for each person with the same merge tags as the email, for example a certificate. *"Máximo 5 adjuntos por email."* (Up to 5 attachments per email.)

5. **Design the email.** Click "Editar correo" (Edit email). The full-screen editor opens, where you can start from:
   - **Diseño actual** (Current design): the design the step already has, if you made it earlier in the visual editor.
   - **Galería** (Gallery): your email-type [Plantillas AFRUS](./plantillas-afrus-guide.en.md).
   - **Correos enviados** (Sent emails): emails you already sent from AFRUS.
   - **Editor HTML** (HTML editor): paste your own HTML.
   - "Empezar en blanco" (Start blank): design from scratch.
   <!-- captura pendiente: como-configurar-un-correo-en-un-flujo-05 — full-screen step email editor with the Current design, Gallery, Sent emails and HTML editor tabs and the Start blank button -->

6. **Check how it looks.** Once the email has content, click "Vista previa" (Preview email).

When it is sent, AFRUS adds an unsubscribe link if your email doesn't have one.

> **Can it be undone?** No. If the step already had a design and you choose another, AFRUS asks *"¿Reemplazar el diseño actual?"* (Replace current design?) and warns *"El diseño actual se perderá."* (The current design will be lost.) Only confirm if you no longer need it.

> **Important:** an email without a **Nombre del remitente** or without a design shows as "Incompleto" (Incomplete), but it does not stop you from activating the workflow. An email without a design goes out empty, with just the unsubscribe link. Check every email step before activating.

## How to define the exit and goal of a workflow

1. **Open the exit.** Click the **Salida / Meta** (Exit / Goal) block. On the right you will see **Disparadores de salida** (Exit triggers) and the notice *"Los leads dados de baja o suprimidos siempre salen (siempre activo)"* (Unsubscribed / suppressed leads always exit (always on)).
   <!-- captura pendiente: como-definir-la-salida-y-la-meta-de-un-flujo-01 — Exit triggers panel with a Tag added trigger marked as Goal and the unsubscribed notice -->

2. **Add an exit condition.** Choose **Etiqueta agregada** (Tag added) or **Evento** (Event) (with the same fields as for entry, including **Campaña (opcional)** (Campaign, optional) and **Formulario (opcional)** (Form, optional)) and click "Agregar disparador" (Add trigger).

3. **Mark the goal.** Mark with the circle the trigger that counts as the **Meta** (Goal) (*"Elige qué disparador de salida cuenta como meta"* (Pick which exit trigger counts as the goal)). There can only be one.

When you finish, anyone who meets an exit condition leaves the workflow even if they have steps left. If it is the one marked as goal, their exit counts as **Meta** in the report. For example: in a workflow to turn sign-ups into donors, use the donation event as the goal and the person stops getting emails as soon as they donate.

> **Important:** if you delete the trigger marked as goal, the workflow has no goal and its **Tasa de meta** (Goal rate) will be 0%.

## How to adjust a workflow's settings

In the builder, click "Configuración" (Settings). There you can change the **Nombre** (Name) and **Descripción** (Description), and these options:

1. **Decide whether a person can enter again.** Turn on **Permitir reinscripción** (Allow re-enrollment) if you want the same person to go through the workflow several times (for example, on every birthday or with every reward). It is off by default.
   <!-- captura pendiente: como-ajustar-la-configuracion-de-un-flujo-01 — Settings panel with Allow re-enrollment, Enroll leads who already match the entry trigger and Send window -->

2. **Decide whether people who already match today enter.** With **Inscribir leads que ya coinciden con el disparador de entrada** (Enroll leads who already match the entry trigger) on, besides those who meet the trigger from now on, those who already meet it also enter. It is off by default. Read "Enrolling people who already match" below before using it.

3. **Limit the hours (optional).** Turn on **Ventana de envío** (Send window) so steps only run between an **Inicio** (Start) and a **Fin** (End). When you turn it on it is set from 09:00 to 18:00, with **Omitir fines de semana** (Skip weekends) on and your profile's **Zona horaria** (Timezone) (it is shown, but cannot be changed here). If a step becomes due outside the window, AFRUS moves it to the next allowed time; it doesn't cancel it.

4. **Save.** Click "Guardar" (Save).

> **Important:** always use a window within the same day (for example, 08:00 to 20:00). A window that crosses midnight, such as 22:00 to 06:00, is accepted but delays steps by several days. The **Fin** is not included: a step due at exactly 18:00 moves to the next day.

### Enrolling people who already match

- **It only counts two groups:** people who have the tag of a **Etiqueta agregada** (Tag added) trigger today, and people with any donation (from any date) matching an **Evento** (Event) trigger for a donation, subscription, recurring charge, failed donation or subscription, cancelled subscription or pending donation (respecting the campaign and form if you chose them). **Cumpleaños** (Birthday), **Recompensa asignada** (Reward assigned) and the `lead`, `registration` and `abandoned_lead` events don't add anyone.
- **It runs only once per workflow.** If it already ran, you will see *"Configuración guardada. Ya se ejecutó una inscripción retroactiva para este workflow, así que no se inició una nueva."* (Settings saved. A retroactive backfill already ran for this workflow, so no new one was started.) Duplicating the workflow doesn't copy it.
- **It has a limit of 10,000 people.** If more people match, AFRUS enrolls nobody and the workflow is not activated.
- **It follows the same rules** as "Who doesn't enter even if they meet the trigger".
- While it runs, the builder shows the progress. When it finishes, open the report to see how many people entered.

## How to activate, pause and archive a workflow

### Activate

1. **Activate the workflow.** In the builder, click "Activar" (Activate). You can also find it in the list's three-dot menu, for workflows in **Borrador** (Draft).

2. **Confirm.** In *"¿Activar esta secuencia?"* (Activate this workflow?) decide whether to turn on **Inscribir leads que ya coinciden con el disparador de entrada** (Enroll leads who already match the entry trigger) and click "Activar".
   <!-- captura pendiente: como-activar-pausar-y-archivar-un-flujo-02 — Activate this workflow? dialog with the Enroll leads who already match the entry trigger switch and the Cancel and Activate buttons -->

When you finish you will see *"Secuencia activada"* (Sequence activated) with the "Seguir editando" (Keep editing) and "Ver reporte" (View report) buttons. From then on, people who meet the trigger enter.

If something is missing, you will see *"No se puede activar"* (Cannot activate) and *"Corrige esto antes de activar:"* (Fix these before activating:) with the list. AFRUS won't activate the workflow if:

- it has no entry trigger or no steps;
- an email step has no **Asunto** (Subject) or **Email del remitente** (From email);
- a tag step has no tag, or a points step doesn't have a whole number greater than zero;
- a **Iniciar otro flujo** (Start another workflow) step has no **Flujo destino** (Target workflow);
- it uses **Recompensa asignada** (Reward assigned) and **Permitir reinscripción** (Allow re-enrollment) is off.

> **Important:** in an active workflow, every change you make applies immediately to the people inside.

### Pause and resume

- **Pausar** (Pause): click "Pausar" (Pause) in the builder or in the list menu. While paused nobody enters and pending steps don't run.
- **Reanudar** (Resume): click "Reanudar" (Resume). Each person's next step date is pushed back by as long as the pause lasted, so pending steps don't all go out at once.

### Archive

In the list, open the three-dot menu of an **Activo** (Active) or **Pausado** (Paused) workflow and choose "Archivar" (Archive). People who were inside leave with the reason **Archivado** (Archived). The workflow moves to the **Archivado** tab, where you can see its report, edit it or duplicate it.

> **Can it be undone?** No. "Archivar" doesn't ask for confirmation and an archived workflow cannot be activated again. If you need it again, duplicate it and activate the copy.

## How to read a workflow's report

1. **Open the report.** In the list, click the workflow's row or choose "Ver reporte" (View report) in its menu. A workflow in **Borrador** (Draft) has no report: the builder opens.
   <!-- captura pendiente: como-leer-el-reporte-de-un-flujo-01 — workflow report with the Enrolled, Active, Completed and Goal rate indicators, Exited by reason and Per-step delivery -->

2. **Look at the indicators.**
   - **Inscriptos** (Enrolled): all enrollments since it was activated.
   - **Activos** (Active): the people inside right now.
   - **Completados** (Completed): those who finished all the steps.
   - **Tasa de meta** (Goal rate): exits by **Meta** (Goal) divided by all **Inscriptos** (including those still inside). With no goal marked, it is always 0%.

3. **See why they left.** **Salidas por motivo** (Exited by reason) shows how many people left for each reason (see the reasons table below).

4. **Check each step.** In **Entrega por paso** (Per-step delivery) you will see, for each step, **Enviados** (Sent), **Fallidos** (Failed) and **Omitidos** (Skipped). Click a number to see the list of people with **Enviado el** (Sent at) and **Detalle** (Detail).
   - **Enviados**: the step ran. For an email it means AFRUS handed it over for sending, not that the person opened it.
   - **Fallidos**: the step couldn't run. The person moves on to the next step.
   - **Omitidos**: it didn't run for an expected reason, for example because the target workflow of **Iniciar otro flujo** (Start another workflow) is not active.

5. **Find a person.** In **Inscripciones** (Enrollments) use "Buscar leads" (Search leads) (first name, last name, email or ID) and the **Estado** (Status) and **Motivo de salida** (Exit reason) filters. The **Próximo vencimiento** (Next due) column shows the date of their next step (blank if they already finished or left).

6. **See their history.** Click a row to open the **Historial** (History): each step that ran with its result and date and, for sent emails, whether it was **Abierto** (Opened), **Clicado** (Clicked) or *Sin datos de interacción* (No engagement data).

> **Important:** the report is calculated when you open it; to see new data, reload the page. People who couldn't enter (for example, because their email is suppressed) don't appear in the report.

## How to remove or reactivate a person in a workflow

1. **Open the workflow's report** and find the person in **Inscripciones** (Enrollments).
   <!-- captura pendiente: como-sacar-o-reactivar-a-una-persona-en-un-flujo-01 — report Enrollments table with the search box, the Status and Exit reason filters and the Remove from workflow and Reactivate icons -->

2. **Remove them from the workflow.** On an **Activo** (Active) row, click the "Quitar del flujo" (Remove from workflow) icon. You will see *"{nombre} se quitó del flujo."* ({name} was removed from the workflow.) and the person shows as **Excluido** (Exited) with the reason **Manual**.

3. **Bring them back if you made a mistake.** On an **Excluido** row with reason **Manual**, click "Reactivar" (Reactivate). You will see *"{nombre} se reactivó y continuará el flujo."* ({name} was reactivated and will continue the workflow.) The person continues from the step they had pending and the wait is counted from their last step that ran.

> **Can it be undone?** Only a **Manual** exit, with "Reactivar", and not in an **Archivado** (Archived) workflow. Exits by goal, tag, event, unsubscribe or archive cannot be undone. "Quitar del flujo" doesn't ask for confirmation. If they had no steps left, you will see that the enrollment was marked as completed.

## Where to see a workflow's sends in the person's profile

1. **Open the person.** In **Personas** (People), click the person's **ID** to open their profile.

2. **Go to the Eventos (Events) tab.** In **Registro de eventos** (Event log) you will see everything that happened to that person, grouped by month.
   <!-- captura pendiente: como-ver-los-envios-de-un-flujo-en-la-persona-02 — Eventos tab of a person's profile with an email marked Sequence and the line "<workflow> · Step 2", and the Sequence started and Sequence completed events -->

3. **Recognize the workflow's sends.**
   - Emails from a workflow carry the **Secuencia** (Sequence) label and the line "<nombre del flujo> · Paso <número>" (<workflow name> · Step <number>), so you know which workflow and step they come from.
   - **Secuencia iniciada** (Sequence started), **Secuencia completada** (Sequence completed) and **Secuencia finalizada** (Sequence exited) show when the person entered, finished all the steps or left early, with the workflow's name.
   - **Secuencia heredada** (Legacy sequence) marks emails from sequences in the previous version of AFRUS (Afrus Classic).

That way you can answer a donor who asks why they received an email without leaving their profile.

---

## Workflow statuses

| Status | Who enters | Pending steps | What you can do |
|---|---|---|---|
| **Borrador** (Draft) | Nobody | — | Edit everything, "Activar" (Activate), "Duplicar" (Duplicate). No report. |
| **Activo** (Active) | Whoever meets an entry trigger | They run | Edit (applies immediately), "Pausar" (Pause), "Archivar" (Archive), enroll people who already match. |
| **Pausado** (Paused) | Nobody | They don't run | Edit, "Reanudar" (Resume), "Archivar". |
| **Archivado** (Archived) | Nobody | They close: people leave with reason **Archivado** | View report, "Editar" (Edit), "Duplicar". Cannot be activated again. |

The **Todos** (All) tab shows every workflow except archived ones; archived workflows only appear under **Archivado**.

Each enrollment can be **Activo** (Active, still inside), **Completado** (Completed, finished all the steps) or **Excluido** (Exited, left early, for one of the reasons below).

## Exit reasons

| Reason | When |
|---|---|
| **Meta** (Goal) | Met the exit condition marked as goal. |
| **Etiqueta** (Tag) | Met a tag exit condition that is not the goal. |
| **Evento** (Event) | Met an event exit condition that is not the goal. |
| **Dado de baja** (Unsubscribed) | Before a step, their email was suppressed (hard bounce, opt-out or disabled) or the person was marked as spam. |
| **Manual** | Someone on your team removed them with "Quitar del flujo" (Remove from workflow). |
| **Archivado** (Archived) | The workflow was archived with the person inside. |
| **Entrega fallida (se reintentará)** (Delivery failed, will retry) | Only in **Recompensa asignada** (Reward assigned) workflows: the delivery email failed and AFRUS retries it. |

## Who doesn't enter even if they meet the trigger

AFRUS doesn't enroll a person if:

1. They are marked as spam.
2. Their email is suppressed: **Hard Bounce**, **Opt Out** or **Deshabilitado** (Disabled). A **Soft Bounce** doesn't prevent entry. This applies even if the workflow has no emails.
3. They were in the workflow before and **Permitir reinscripción** (Allow re-enrollment) is off. With re-enrollment on, they don't enter if they are already inside at that moment: they are never in it twice at once.
4. They already have the tag of a tag exit condition.

These people don't appear in the report.

## How often it runs

- **Steps:** AFRUS checks for due steps every minute, so a step can go out up to a minute after its time.
- **Cumpleaños** (Birthday): checked every hour. The person enters on the first check after midnight on their birthday, in the trigger's timezone. People born on February 29 enter on February 28 in non-leap years.
- **Exits:** tag exit conditions are checked just before each step; event ones, when the event arrives.
- **Report:** calculated when you open it and doesn't refresh on its own.

## Known limitations

- **The sequence is linear.** There are no branches like "if they opened, send A; if not, B". To stop early, use an exit condition.
- **Exits can only be by Tag added or Event.** There is no exit by removed tag or by segment.
- **People cannot be enrolled by hand.** To get them in, use a trigger (for example, add a tag to them) or the option to enroll people who already match.
- **A workflow cannot be deleted.** Archive it so it stops working.
- **An incomplete email doesn't block activation.** Check each email's sender and design before activating.
- **During a pause, event exits don't act.** If someone donates while the workflow is paused, they are still inside when you resume. If it matters, remove them with "Quitar del flujo" (Remove from workflow).
- **Some text shows technical codes:** event types and the **Detalle** (Detail) of failed or skipped steps (for example `target_inactive`, target workflow not active).
- **Notices when enrolling people who already match:** the *"no se inscribió a nadie"* (nothing was enrolled) notice only mentions tags, even if the workflow uses donations. If you go over 10,000 people, the error suggests enrolling in batches, which the screen doesn't offer: in that case, use more precise filters (campaign or form) or a tag. The notices invite you to see in the report why someone was skipped, but the report doesn't show those people.
- **Remove from workflow, deleting a step and Archive don't ask for confirmation.** Check before you click.

## Frequently asked questions

**Why can't I create a workflow?**
Because your email domain is not verified. Look at the domain card above the list and set it up with "Configurar DNS" (Configure DNS), or ask your CSM for help.

**Can I delete a workflow?**
No. Archive it so it stops enrolling people and closes its pending steps. A workflow in **Borrador** (Draft) does nothing until you activate it.

**Can a person be in the same workflow twice?**
Not at the same time. With **Permitir reinscripción** (Allow re-enrollment) on they can enter again when they finish or leave; with it off, they only enter once in the life of the workflow.

**What happens if I edit an active workflow?**
The change applies immediately to everyone inside. If it is a big change, pause the workflow, edit it and resume it.

**How do I use a workflow to deliver incentives?**
With the **Recompensa asignada** (Reward assigned) trigger, **Permitir reinscripción** on and a single email step. We explain it in the [Incentives guide](../incentivos/incentivos-guide.en.md).

**Does "Sent" mean the person read the email?**
No. It means AFRUS handed the email over for sending. To know whether they opened it or clicked, check the person's **Historial** (History) in the report.

**Can I bring over my Afrus Classic sequences?**
Yes, with "Importar de Afrus Classic" (Import from Afrus Classic). The copy stays in **Borrador**: review the notices, choose the sender and pause the sequence in Classic before activating it.

---

> **[Back to section index](./README.md)** · **[Back to main index](../README.md)**

*Last updated: 2026-12-21*
