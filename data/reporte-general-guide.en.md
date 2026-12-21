# Reporte general (General report) guide

With this guide you will be able to see on one screen how your organization is doing: how much you raised, how many new people arrived, how your monthly donations are going and where your donors come from.

*Module: Data · Menu: **Data > Reporte general** · Audience: leadership, fundraising and communications teams*

> **About the labels in this guide:** buttons, fields and menus are written exactly as they appear in the Spanish version of the console, with an English explanation where it helps.

---

## What the Reporte general is

**The Reporte general (General report) is a dashboard with your organization's most important numbers for the period you choose.** It brings together in one place your people, your subscriptions (monthly donations), your transactions and your communications.

On the screen you will see the title **Reportes** (Reports) and, below it, **Vista general** (General overview). The numbers are calculated on the spot, with the latest data, every time you open the screen or change the period. Each indicator explains what it counts when you hover over it.

## What it is for

- **See at a glance how you are doing.** How much you raised, how many new people arrived and how monthly donations are going.
- **Know what works.** You see which campaign, form (widget), UTM or page your people, subscriptions and donations come from.
- **Share results.** You can download the numbers as CSV or Excel for your team or your board.

---

# Step by step

## How to analyze the Reporte general

1. **Open the report.** Go to **Data > Reporte general**. When it opens, you will see the **current month** (for example, if it is December, you will see December).
   ![Vista general screen with the Presets selector and the Global section](img/reporte-general-01.webp)
   <!-- captura desactualizada: el selector debe mostrar el mes en curso al abrir y el botón Descargar ahora abre un menú CSV / Excel -->

2. **Choose the period.** Use the filters at the top (we explain them in "What the Presets, Año and Mes filters are for").

3. **Review the 5 zones, from top to bottom.** Each one answers a different question:

| Zone | What it tells you | What to look at |
|---|---|---|
| **01 Global** | How many new people arrived and what status they have today | The **Leads**, **Donantes** (Donors) and **Donantes recurrentes** (Recurring donors) funnel: the percentage is the share of new people in each stage |
| **02 Suscripciones** (Subscriptions) | How your monthly donations are going | **Activas** (Active, with their monthly value), **Promedio** (Average), **MRR** and **ARR**; **Pendientes** (Pending), **Rechazadas** (Rejected), **Canceladas** (Canceled), **Tareas totales** (Total tasks) and **Tareas abiertas** (Open tasks); and **Conversión de suscripciones** (Subscription conversion) |
| **03 Transacciones** (Transactions) | How much you raised | **Ingresos totales** (Total income); the **Confirmadas** (Confirmed: **Total únicas** / Total unique, **Primer cargo** / First charge, **Cargos suscripciones** / Subscription charges), the **Otras** (Others: **Total pendientes** / Total pending, **Total rechazadas** / Total rejected, **Cargos rechazados** / Rejected charges, **Total reembolsadas** / Total refunded) and the **Promedios** (Averages: **Promedio · todo** / Average · all, **Promedio · únicas** / Average · unique, **Promedio · cargos** / Average · charges) |
| **04 Personas** (People) | How many new contacts you have | **Personas nuevas** (New people), **Leads**, **Donantes** and **Donantes recurrentes** |
| **05 Comunicaciones** (Communications) | How much you communicated | **Emails enviados** (Emails sent) and **Mensajes WhatsApp enviados** (WhatsApp messages sent) |

   ![Suscripciones and Transacciones sections with their indicators](img/reporte-general-03.webp)

4. **See where they come from.** The "by origin" tables (**Nuevas suscripciones por origen**, **Transacciones por origen** and **Nuevos leads por origen**) split results into blocks, one below the other: **Por campaña** (By campaign), **Por widget**, **Por UTM campaign**, **Por UTM medium**, **Por UTM source** and **Por URL de landing** (By landing URL). Each table starts closed: click its title to open it. Each table has its own "Descargar" (Download) button. This way you know which campaign or form brings you the most donors.
   ![Transacciones por origen table expanded, with Por campaña and Por widget](img/reporte-general-04.webp)

5. **Hover over an indicator to see what it counts.** The Subscriptions and Communications indicators, the funnel and the "by origin" tables come with their explanation (in the tables, next to the title). We summarize them in "What each indicator means".
   <!-- captura pendiente: reporte-general-05 — explicación abierta al pasar el ratón por el indicador Activas (o por el título del embudo) -->

**Some keys to read it well:**

- **Total rechazadas** (Total rejected) counts only rejected one-time donations. Rejected monthly charges are in **Cargos rechazados** (Rejected charges).
- The funnel percentages are not conversion rates: they are the share of new people in each stage.
- Amounts are in your organization's currency.
- **ARR** is a projection (MRR multiplied by 12), not money received.

## What each indicator means

These are the explanations you see when you hover over each indicator. Almost all of them refer to what was **created or acquired in the chosen period**.

**Zone 01 Global (Personas funnel):**

| Indicator | What it counts |
|---|---|
| **Personas** (People) funnel | People acquired in the period, grouped by their current status. Each person is in at most one stage. Abandoned and dropped people count in the total but appear in no stage. Below it you will see *"Nota: adquisición en el período seleccionado"* (Note: acquisition on the selected period) |
| **Leads** | New people in the period who are not donors or recurring donors (status Lead, no status, or another status such as buyer, locked or rejected) |
| **Donantes** (Donors) | New people in the period whose current status is Donor: they made a one-off donation |
| **Donantes recurrentes** (Recurring donors) | New people in the period whose current status is Recurring donor. It counts people, not subscriptions. Someone acquired before the period doesn't count here, even if they started a subscription now |

**Zone 02 Suscripciones (Subscriptions):**

| Indicator | What it counts |
|---|---|
| **Activas** (Active) | Subscriptions created in the period that are active today, including those of long-standing donors. It counts subscriptions, not people: a person with two subscriptions counts twice |
| **Promedio** (Average) | The average monthly value of those active subscriptions |
| **MRR** | Monthly Recurring Revenue: the total monthly value of those active subscriptions |
| **ARR** | Annual Recurring Revenue: MRR projected over 12 months. It is a projection, not money already collected |
| **Pendientes** (Pending) | Subscriptions created in the period still awaiting their first payment (pending or pre-notification) |
| **Rechazadas** (Rejected) | Subscriptions created in the period whose current status is rejected |
| **Canceladas** (Canceled) | Subscriptions created in the period that are canceled today |
| **Tareas totales** (Total tasks) | All tasks linked to a subscription created in the period, open or closed |
| **Tareas abiertas** (Open tasks) | Tasks linked to a subscription created in the period that are still open |
| **Conversión de suscripciones** (Subscription conversion) | The percentage of subscriptions created in the period that collected at least one approved charge |

**Zone 03 Transacciones (Transactions):** shows the **Ingresos totales** (Total income) and, for the chosen period, the **Confirmadas** (Confirmed: **Total únicas**, **Primer cargo** and **Cargos suscripciones**), the **Otras** (Others: **Total pendientes**, **Total rechazadas**, **Cargos rechazados** and **Total reembolsadas**) and the **Promedios** (Averages: **Promedio · todo**, **Promedio · únicas** and **Promedio · cargos**).

**Zone 05 Comunicaciones (Communications):**

| Indicator | What it counts |
|---|---|
| **Emails enviados** (Emails sent) | Blast and autoresponder emails |
| **Mensajes WhatsApp enviados** (WhatsApp messages sent) | Individual and Blast WhatsApp Meta messages |

**"By origin" tables:**

| Table | Where the origin comes from |
|---|---|
| **Nuevas suscripciones por origen** (New subscriptions by origin) | The origin saved on each subscription when it was created |
| **Transacciones por origen** (Transactions by origin) | The origin saved on each successful transaction |
| **Nuevos leads por origen** (New leads by origin) | Campaign and widget come from the person's donations and forms; UTM and URL come from their first registration |

## What the Presets, Año and Mes filters are for

They let you choose the period you want to see and download. Above the selector you will see *"Selecciona el periodo para ver y descargar tu reporte"* (Pick the period to view and download your report). When the report opens, **Año** and **Mes** show the current month.

**Presets** are one-click shortcuts:

| Preset | Period it shows |
|---|---|
| **Todo** (All) | Your organization's whole history |
| **Año anterior** (Previous year) | All of last year |
| **YTD** | From January 1 this year until today |
| **Trimestre anterior** (Previous quarter) | The three months of last quarter |
| **QTD** | From the start of this quarter until today |
| **Mes anterior** (Previous month) | All of last month |
| **MTD** | From the start of this month until today |

**Año** (Year) and **Mes** (Month) let you choose a specific month or year, up to 8 years back. In the current year, the **Mes** list only goes up to the current month. For example, to compare this year's December campaign with last year's, look at one December first and then the other.

![Period selector with the Presets menu open and the Año and Mes selectors](img/para-que-son-los-filtros-presets-ano-y-mes-01.webp)

> **Keep in mind:** there is no filter by campaign or currency, no free date range and no automatic comparison with the previous period.

## How to download the report as CSV or Excel

1. **Choose the period.** Use **Presets**, **Año** and **Mes**. The file has the numbers of the period you are viewing.

2. **Click "Descargar" (Download) at the top of the screen.** A menu opens with two formats: **CSV (separado por comas)** (CSV (comma-separated)) and **Excel (XLSX)**. Choose one and the file downloads right away. It has all the indicators for the period, in four columns: **Sección** (Section), **KPI**, **Actual** (Current) and **Unidad** (Unit).
   ![Descargar button at the top of the report screen](img/que-descarga-el-boton-descargar-01.webp)
   <!-- captura desactualizada: el botón Descargar ahora abre un menú con CSV (separado por comas) y Excel (XLSX) -->
   <!-- captura pendiente: como-descargar-el-reporte-general-01 — menú del botón Descargar de arriba abierto con CSV (separado por comas) y Excel (XLSX) -->

3. **For a single table, use its own "Descargar".** Open the "by origin" table, click its "Descargar" button and choose the format. The file has the columns **ID** (when it applies), **Origen** (Source), **%**, **Cantidad** (QTY), **Promedio** (Average) and **Valor** (Value).
   <!-- captura pendiente: como-descargar-el-reporte-general-02 — tabla Transacciones por origen abierta con el menú de su botón Descargar (CSV / Excel) -->

> **Keep in mind:**
> - The "Descargar" button turns on when the numbers finish loading.
> - The file downloads straight to your computer: it doesn't appear in **Data > Descargas** (Downloads).
> - In Excel, percentages and amounts stay as numbers, so you can add them up and sort them.
> - If a "by origin" table has more than 5,000 rows, it can't be downloaded and you will see an error message. Choose a shorter period and try again.

---

## Frequently asked questions

**Are the numbers up to date?**
Yes. They are calculated on the spot every time you open the screen or change the period.

**Can I see the report for a single campaign?**
Not with a filter, but in the "by origin" tables, under **Por campaña**, you see the results for each campaign.

**Where do I see donations by F2F fundraiser?**
In **Data > F2F por captador** (Data > F2F by fundraiser), not in this report (see the [Fundraisers (F2F) guide](../configuracion/captadores-f2f-guide.en.md#how-to-see-and-export-the-fundraiser-report)).

**Why does the report open on the current month?**
Because it shows the month in progress, so you can see how you are doing. If you want to see all of last month, use **Mes anterior** (Previous month).

**Can I open the file in Excel?**
Yes. When you click "Descargar", choose **Excel (XLSX)**. If you prefer CSV, it also opens in Excel or Google Sheets.

**Why did I used to see "Fallidas" and now "Rechazadas"?**
The screen now uses the names **Rechazadas** (Rejected), **Total rechazadas** (Total rejected) and **Cargos rechazados** (Rejected charges) where it used to say Fallidas, Total fallidas and Cargos fallidos.

---

> **[Back to section index](./README.md)** · **[Back to main index](../README.md)**

*Last updated: 2026-12-21*
