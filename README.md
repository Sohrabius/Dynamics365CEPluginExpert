# Dynamics 365 CE Plugin Expert — Usage Guide

Welcome to the **Dynamics 365 CE Plugin Expert** repository. This toolkit consists of a consolidated, enterprise-grade AI **Agent** and an advanced **Skill** designed to automate and enforce standards on Dynamics 365 Customer Engagement (CE) plugin development.

This guide details how to install, trigger, and get the most out of both the Agent and the Skill.

---

## 🚀 Quick Overview

- **The Agent (`agent/AGENT.md`)**: Configures the LLM's system identity and constraints, transforming it into a strict CRM Architect, Auditor, and Developer.
- **The Skill (`skills/d365-plugin-expert/SKILL.md`)**: Provides structured execution steps, Golden Code templates, checklists, scoring rubrics, and reference tables that the agent executes on command.

---

## ⚙️ Installation & Setup in Zed

### 1. Registering the Agent
To use the custom Agent definition:
- Copy the instructions from `agent/AGENT.md` into your custom system instructions or your LLM configuration profile in Zed.
- Alternatively, if you are utilizing a workspace-specific agent configuration, reference `agent/AGENT.md` as your project prompt.

### 2. Registering the Skill
To make the **D365 Plugin Expert** skill available to your Zed coding environment:
- Ensure the folder `skills/d365-plugin-expert` is present in your workspace.
- The skill is configured with metadata in its header block to automatically trigger on relevant natural language instructions.

---

## 🛠️ Usage Mode 1: Plugin Generation (Generator Mode)

Use this mode when you need to write a new, standard-compliant plugin from scratch.

### 💡 Triggers
Start your message to the agent with phrases like:
- *"Create a plugin for account on pre-operation update"*
- *"Write a post-operation contact create plugin"*
- *"Generate boilerplate for a custom action"*
- *"D365 plugin to update related cases"*

### 📋 Generation Workflow
1. **Requirements Checklist**: The agent will inspect your prompt. If details are missing, it will ask you for them **one-by-one**:
   - **Target Entity** (e.g., `account`, `contact`)
   - **Timing Stage** (PreValidation `10`, PreOperation `20`, PostOperation `40`)
   - **Trigger Message** (Create, Update, Delete, Associate, custom action)
   - **Binding Preference** (Early Bound or Late Bound)
   - **Business Logic** (What the plugin should do)
2. **Boilerplate Production**: The agent generates code conforming exactly to the **Golden Template** (inheriting from `PluginBase`, setting up event registration, and placing standard try-catch blocks).
3. **Guardrails Injected**: The agent automatically inserts a **Recursion Depth Guard** (`Depth > 1`) and appropriate null-safety checks.

---

## 🔍 Usage Mode 2: Plugin Compliance Auditing (Auditor Mode)

Use this mode to review existing C# plugin classes to ensure they follow security, architecture, performance, and style guidelines.

### 💡 Triggers
Start your message with phrases like:
- *"Audit this plugin code: [paste code]*"
- *"Does this plugin follow our standards? [paste code]*"
- *"Review my D365 plugin for compliance"*
- *"Check if this plugin class is safe and optimized"*

### 📊 Auditing Workflow
1. **Static Analysis**: The agent reads the provided code and matches it against the **15 Compliance Rule IDs**.
2. **Score Calculation**: The agent starts with a compliance score of **100/100** and deducts points for any violations found:
   - **Iron Rule Violations** (`PB001` - `ST001`): **-15 points** each.
   - **Performance / Error Handling Violations** (`OPT01` - `EH002`): **-10 points** each.
   - **Code Quality / Naming Violations** (`CD001` - `CD003`): **-5 points** each.
3. **Compliance Report**: The agent outputs a structured markdown report based on `agent/reporter.md` containing:
   - A summarized compliance score.
   - An interactive checklist status for all 15 Rule IDs.
   - A detailed findings table outlining lines, issues, and specific fix suggestions.
   - A **fully refactored, compliant version** of your code ready to be deployed.

---

## 📋 Rule Reference Directory

| Rule ID | Standard Checked | Severity | Deduct | Description |
| :---: | :--- | :---: | :---: | :--- |
| **PB001** | PluginBase Inheritance | Critical | -15 | Must inherit from `Bmsd.Ezam.Plugins.Helpers.PluginBase`. No direct `IPlugin`. |
| **PB002** | Constructor Pattern | High | -15 | Constructor must call `base(typeof(ClassName))` and invoke `RegisterEvents()`. |
| **PB003** | Event Registration | High | -15 | Events must be registered as tuples in `RegisterEvents()` inside `RegisteredEvents`. |
| **CTX01** | Context Management | Critical | -15 | Trace, Context, and Services must be accessed via `LocalPluginContext` only. |
| **RG001** | Recursion Guard | Critical | -15 | Execution entry must check `Depth > 1` (or custom limit) to prevent loops. |
| **DEP01** | Zero External NuGet | Critical | -15 | Standard .NET 4.6.2 and `Microsoft.Xrm.Sdk` only. No external NuGet references. |
| **DEP02** | JSON Serialization | Medium | -10 | Must use standard `JavaScriptSerializer` for JSON operations. No Newtonsoft. |
| **ST001** | Statelessness | Critical | -15 | Absolutely no static fields or instance fields storing execution-specific data. |
| **OPT01** | Loop Queries | High | -10 | No Organization Service calls (Retrieves, Updates, etc.) inside loops. |
| **OPT02** | ColumnSet Selection | Medium | -10 | Avoid `new ColumnSet(true)`. Explicitly state only required column fields. |
| **EH001** | Exception Wrapping | High | -10 | Exceptions must be traced and wrapped in `InvalidPluginExecutionException`. |
| **EH002** | Parameter Safety | High | -10 | Context and Target extraction must be safely null-checked before use. |
| **CD001** | Standard Naming | Low | -5 | PascalCase for public members/methods/classes, `_camelCase` for private fields. |
| **CD002** | Clean Comments | Low | -5 | No AI fluff comments. Keep comments minimal and human-written explaining "why". |
| **CD003** | DRY & KISS | Low | -5 | Code must follow single-responsibility, remain small, and avoid duplication. |

---

## 💡 Example Prompt Exchanges

### Example 1: Creating a Plugin
**User**:
> "Hey, can you generate a plugin for the Account entity on PreOperation Update? It should set the description to 'Modified by Plugin' if the address1_city is updated."

**Agent**:
> *(The Agent triggers the `d365-plugin-expert` skill, verifies all requirements are met, and produces a standard-compliant C# file with a depth guard, target entity checks, and clean business logic wrapped in a try-catch block).*

### Example 2: Auditing a Plugin
**User**:
> "Could you please audit this plugin class?
> ```csharp
> public class UpdateContact : IPlugin {
>     public void Execute(IServiceProvider serviceProvider) {
>         var context = (IPluginExecutionContext)serviceProvider.GetService(typeof(IPluginExecutionContext));
>         // logic here ...
>     }
> }
> ```"

**Agent**:
> *(The Agent triggers the auditor workflow, scores the code, flags violations like `PB001` (missing PluginBase), `CTX01` (manual context creation), and `RG001` (missing recursion guard), outputs the structured scorecard, and provides the fully refactored, standard-compliant class).*
