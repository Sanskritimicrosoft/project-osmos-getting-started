# Get started with the Fabric data engineering agent (Project Osmos)

> **Preview.** Project Osmos is a preview feature: it isn't meant for production workloads, has no SLA and may only be available in some regions. This guide was checked against Microsoft Learn on 30 November 2026.

**Prepared by Sanskriti Vagrecha, Solution Engineer at Microsoft. Follow these steps to run the same demo yourself.**

---

## What it is

![Osmos](image.png)


Project Osmos is the data engineering agent for Microsoft Fabric. In GitHub Copilot CLI, you describe a complete outcome: the sources, the transformations, the outputs and how to prove it worked. Osmos turns that into one task that plans the work, writes and runs Spark notebooks in Fabric, creates Delta tables and checks the results against your success criteria.

The task runs in Fabric, not on your laptop. It keeps going after you close your terminal, and you can follow it in the lakehouse.


**How is it different from GitHub Copilot in VS Code?** Copilot writes code with you, then you run it and bring the errors back. Osmos takes the whole outcome: it inspects the lakehouse itself, runs the code in Fabric and keeps refining it based on the actual results.

It's built for data engineering work such as medallion builds, data preparation and data-quality fixes, not for quick queries or Power BI report changes.

---

## What you need

**In Fabric**

- A workspace on an eligible Fabric capacity. Trial capacities and workspaces with outbound access protection aren't supported.
- Contributor role or higher on that workspace.
- The tenant setting *Users can use Copilot and other features powered by Azure OpenAI* turned on. Ask your Fabric admin if you're not sure.

**On your machine**

- Azure CLI, Git and GitHub Copilot CLI.

---

## Step 1: Install and sign in

Install the Azure CLI and GitHub Copilot CLI if you don't have them yet:

```bash
# Azure CLI on Windows (for macOS and Linux, see "Install the Azure CLI" under Links)
winget install --exact --id Microsoft.AzureCLI

# GitHub Copilot CLI (pick one)
winget install GitHub.Copilot          # Windows
brew install --cask copilot-cli        # macOS and Linux
npm install -g @github/copilot         # any platform, needs Node.js 22 or later
```

Sign in to Azure with the account that can reach your Fabric workspace. If you have access to several tenants, add `--tenant <tenant-id-or-domain>`.

```bash
az login
```

Start Copilot CLI with `copilot` and sign in with `/login` the first time. If your organisation provides Copilot, its Copilot CLI policy must be enabled.

---

## Step 2: Add the Project Osmos skill

Project Osmos comes with the Skills for Fabric plugin. Inside Copilot CLI, run:

```text
/plugin marketplace add microsoft/skills-for-fabric
/plugin install fabric-skills@fabric-collection
/quit
```

Start `copilot` again so the new skills load, then run:

```text
/skills list
```

You should see **project-osmos**. Type `/skills list` in full: `/skills` on its own only shows a menu.

**Don't see it?** Exit with `/quit` and run `copilot plugin list`. If `fabric-skills` isn't there, repeat the install above. If it is, update it and start `copilot` again:

```bash
copilot plugin marketplace update fabric-collection
copilot plugin update fabric-skills@fabric-collection
```

---

## Step 3: Run the demo

The demo builds a small project-hours medallion (bronze, silver, gold) from scratch. Osmos creates the sample data, the tables and the notebooks itself, so all you need is an empty lakehouse.

**1. Create an empty lakehouse** called `OsmosDemo` in your workspace.

**2. Paste this prompt into Copilot CLI.** Replace `<your workspace>` with your workspace name. Names are enough; you don't need any IDs.

```text
Use Project Osmos in the Fabric workspace <your workspace> and the lakehouse OsmosDemo. The lakehouse is empty.

Goal: a small project-hours medallion that shows hours, cost and utilisation per project and per team.

Sources: create sample CSV files under Files/landing:
- employees.csv, about 25 rows: employee_id, name, team, hourly_cost
- projects.csv, about 10 rows: project_id, client, project_name, is_billable
- timesheets.csv, about 500 rows: timesheet_id, employee_id, project_id, work_date, hours
Include a few deliberately bad timesheet rows: one exact duplicate, one with negative hours, one with an unknown employee_id and one with no project_id.

Transformations:
- Bronze: load each file as-is into bronze_employees, bronze_projects and bronze_timesheets.
- Silver: standardise data types and text into silver_employees, silver_projects and silver_timesheets. Keep one copy of each duplicate, and move every invalid or duplicate timesheet row to silver_timesheets_rejected with a reject_reason.
- Gold: gold_project_hours_monthly (hours and cost per project per month, where cost is hours times hourly_cost) and gold_team_utilisation (billable hours, total hours and utilisation % per team per month, where utilisation is billable hours divided by total hours).

Outputs: three notebooks named 01_bronze, 02_silver and 03_gold that move the data through the layers. Run them in order.

Validation: bronze_timesheets rows = silver_timesheets rows + silver_timesheets_rejected rows; timesheet_id is unique in silver; no silver timesheet points to an unknown employee or project; total hours in gold_project_hours_monthly equal total hours in silver_timesheets. Report the counts.

Constraints: don't change anything outside the OsmosDemo lakehouse and the three new notebooks.
```

**3. Answer its questions and review the settings.** Osmos may ask you a few questions about the outcome. Before anything runs, it recommends settings for the task, and you can change any of them. For this demo:

- **Permission boundary:** only `OsmosDemo` and the new notebooks are writable.
- **Safety pattern:** direct iteration is fine on an empty sandbox. On real data, use staging or clone-and-promote.
- **Rerun semantics:** Replace, so you can rerun the demo cleanly.
- Keep the other recommendations.

> The permission boundary guides the agent, but **Fabric and OneLake permissions are what actually enforce access**. Run Osmos with an identity that can reach only what it should, and never put credentials or tokens in a prompt.

**4. Watch it work.** After you accept the settings, you get a task ID and a link to the task in Fabric. Open the lakehouse and select the task in the lakehouse explorer to see the spec, the status and the agent activity. You can close your terminal: the task keeps running in Fabric.

**5. Check the result.** When the task finishes, you should have:

- sample CSV files in `Files/landing`
- `bronze_*` and `silver_*` tables, including `silver_timesheets_rejected` with a reason for every rejected row
- `gold_project_hours_monthly` and `gold_team_utilisation`
- the notebooks `01_bronze`, `02_silver` and `03_gold`
- validation results: row counts per layer, unique keys, no orphan rows, and total hours that match from silver to gold

---

## Step 4: Follow up on the task

Talk to Copilot CLI in plain language. To pick up later or from another machine, give it the task ID or the task link.

```text
What's the status of my Project Osmos task?
Tell my Osmos task to also add a gold table with overtime hours per employee per month.
Resume my Osmos task <task ID or Fabric task link>
Cancel my Project Osmos task <task ID>
Delete my Project Osmos task <task ID>
```

---

## Good to know

- **Cost:** every task uses language-model tokens and Spark compute on your capacity, shared with everything else running there. In the Fabric Capacity Metrics app, the tokens show up as a *Project Osmos* operation. Start with one small task and measure.
- **Where to start it:** Copilot CLI, which also runs in the VS Code terminal. Osmos can't be started from Copilot in the Fabric portal at the moment.
- **Your own data:** keep the shape of the demo prompt (goal, sources, transformations, outputs, validation and constraints) and describe the whole outcome in one task, not one task per table.

---

## Links

- [What is the Fabric data engineering agent (Project Osmos)?](https://learn.microsoft.com/en-us/fabric/data-engineering/data-engineering-agent-overview)
- [Get started with Project Osmos](https://learn.microsoft.com/en-us/fabric/data-engineering/data-engineering-agent-get-started)
- [Best practices for Project Osmos](https://learn.microsoft.com/en-us/fabric/data-engineering/data-engineering-agent-best-practices)
- [Project Osmos capacity consumption](https://learn.microsoft.com/en-us/fabric/data-engineering/data-engineering-agent-consumption)
- [Skills for Fabric on GitHub](https://github.com/microsoft/skills-for-fabric)
- [Install GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli)
- [Install the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest)

---

*Questions, or want help shaping a first pilot? Contact Sanskriti Vagrecha, Solution Engineer at Microsoft.*
