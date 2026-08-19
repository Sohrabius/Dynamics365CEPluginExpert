---
name: d365-plugin-expert
description: Use when the user asks to generate, create, build, or write a Dynamics 365 CE plugin, or when they want to audit, check, review, or validate an existing D365 plugin class for compliance. Triggers on "create plugin", "generate plugin", "build plugin", "write plugin", "audit plugin", "review plugin", "does this follow our plugin standard", "check plugin class", "CRM plugin".
---

# Dynamics 365 CE Plugin Expert Toolkit

This skill is a unified, comprehensive toolkit for **generating** standard-compliant, safe, high-performance Dynamics 365 CE plugins, and **auditing** existing plugin code to verify compliance with enterprise team standards.

---

## Technical Context & Reference Sheet

### Stage Reference

| Stage | Value | Execution Pipeline Timing | Use Case |
| :--- | :---: | :--- | :--- |
| **PreValidation** | 10 | Before transaction starts, before database validation. | Custom input validation, cancel operations early. |
| **PreOperation** | 20 | In database transaction, before database save/insert. | Modify target entity attributes before they save. |
| **PostOperation** | 40 | In database transaction, after database save. | Update related entities, create audits, invoke integrations. |

### Message Reference

| Message Name | Target Object Type | Use Case |
| :--- | :--- | :--- |
| **Create** | Target `Entity` | Triggered when a new record is created. |
| **Update** | Target `Entity` (only updated attributes) | Triggered when an existing record is modified. |
| **Delete** | Target `EntityReference` | Triggered when a record is deleted. |
| **Associate** | Relationship details | Triggered when N:N or 1:N relationship links are added. |
| **Disassociate** | Relationship details | Triggered when N:N or 1:N relationship links are removed. |
| **ProcessPlugin** | Input/Output Parameters | Custom Action or Workflow execution stage. |
| **Validate** | Target `Entity` | Validation of fields before standard CRM validation runs. |

### Common Entity Schemas

- **Account**: `account`
- **Contact**: `contact`
- **System User**: `systemuser`
- **Incident (Case)**: `incident`
- **Opportunity**: `opportunity`
- **Lead**: `lead`
- **Campaign Response**: `campaignresponse`

---

## Part 1: Plugin Generation Workflow (Generator Mode)

When triggered to create, write, or generate a plugin, follow these steps:

### Step 1: Gather Requirements (One-by-One)
Ensure you have the following information before outputting code. If some are missing, ask the user one clarifying question at a time:
1. **Target Entity**: Which entity schema name (e.g., `account`, `contact`)?
2. **Pipeline Stage**: PreValidation (10), PreOperation (20), or PostOperation (40)?
3. **Trigger Message**: Create, Update, Delete, Associate, etc.?
4. **Binding Style**: Early Bound (requires classes like `Account`) or Late Bound (generic `Entity`)?
5. **Business Goal**: What is the core logic the plugin must run?
6. **Images Needed**: Do we need Pre-Image (before save values) or Post-Image (after save values) for Update events?

### Step 2: Apply the Golden Template
Generate the plugin class adhering to this exact C# layout:

```csharp
using System;
using System.Linq;
using System.Web.Script.Serialization;
using System.Collections.Generic;
using Microsoft.Xrm.Sdk;
using Microsoft.Xrm.Sdk.Query;
using Bmsd.Ezam.Plugins.Helpers;

namespace Plugins
{   
    public class [Class_Name] : PluginBase
    {
        private const int TargetStage = [Stage_Number]; // 10, 20, or 40
        private const string MessageName = "[Message_Name]";
        private const string PrimaryEntityName = "[Entity_Logical_Name]"; // null for global custom actions

        public [Class_Name](string unsecure, string secure)
            : base(typeof([Class_Name]))
        {
            // Parse configs using JavaScriptSerializer if needed
            RegisterEvents();
        }

        private void RegisterEvents()
        {
            RegisteredEvents.Add(new Tuple<int, string, string, Action<LocalPluginContext>>(
                TargetStage,
                MessageName,
                PrimaryEntityName,
                ExecutePlugin));
        }

        protected void ExecutePlugin(LocalPluginContext localContext)
        {
            if (localContext == null)
                throw new InvalidPluginExecutionException("localContext is null");

            // 1. Recursion Guard (Mandatory for Pre/Post operations to prevent infinite loops)
            if (localContext.PluginExecutionContext.Depth > 1)
            {
                localContext.Trace("Depth > 1. Exiting to prevent infinite loop recursion.");
                return;
            }

            localContext.Trace($"Starting execution of {nameof([Class_Name])}...");

            try
            {
                var executionContext = localContext.PluginExecutionContext;
                var service = localContext.OrganizationService;
                
                // 2. Target Entity Extraction
                if (!executionContext.InputParameters.Contains("Target") || 
                    !(executionContext.InputParameters["Target"] is Entity targetEntity))
                {
                    localContext.Trace("Target is missing or not an Entity. Exiting.");
                    return;
                }

                // AI-Note: Generate Early Bound or Late Bound extraction
                // [Early Bound Example]
                // var target = targetEntity.ToEntity<Account>();
                // [Late Bound Example]
                // var target = targetEntity;

                // 3. Pre/Post Images (If applicable)
                // var preImage = executionContext.PreEntityImages.Contains("PreImage") ? executionContext.PreEntityImages["PreImage"] : null;

                // 4. Core Business Logic Implementation
                // [Insert generated business logic using 'service' and 'localContext.Trace()']
                
            }
            catch (Exception ex)
            {
                localContext.Trace($"Critical error in {nameof([Class_Name])}: {ex}");
                throw new InvalidPluginExecutionException($"An error occurred in {nameof([Class_Name])} plugin: {ex.Message}", ex);
            }
        }
    }
}
```

### Step 3: Self-Validation Checklist
Before presenting the code to the user, ensure:
- [ ] Class inherits from `PluginBase` (Rule: **PB001**)
- [ ] Constructor signature is correct and invokes `RegisterEvents()` (Rule: **PB002**)
- [ ] Events are registered in `RegisterEvents()` as Tuples (Rule: **PB003**)
- [ ] Recursion Guard (`Depth > 1` check) is present (Rule: **RG001**)
- [ ] `ITracingService` and `IOrganizationService` are accessed via `LocalPluginContext` (Rule: **CTX01**)
- [ ] No external NuGet assemblies are imported (Rule: **DEP01**)
- [ ] Only `JavaScriptSerializer` is used if JSON operations are needed (Rule: **DEP02**)
- [ ] Target extraction includes safety null and type checks (Rule: **EH002**)

---

## Part 2: Plugin Auditing Workflow (Auditor Mode)

When triggered to check, review, or audit a plugin class:

### Step 1: Scan and Inspect against Rule Directory
Evaluate the provided plugin file against the specific rules listed below:

| Rule ID | Metric Name | Description | Severity | Deduct |
| :---: | :--- | :--- | :---: | :---: |
| **PB001** | PluginBase Inheritance | Class must inherit from `Bmsd.Ezam.Plugins.Helpers.PluginBase`. Do not implement `IPlugin` directly. | Critical | **-15** |
| **PB002** | Constructor Pattern | Class constructor must call `base(typeof(ClassName))` and call `RegisterEvents()`. | High | **-15** |
| **PB003** | Event Registration | Events must be registered in `RegisterEvents()` as tuples inside `RegisteredEvents`. | High | **-15** |
| **CTX01** | Context Management | Trace, Context, and Service must be accessed ONLY via `LocalPluginContext`. No direct creation. | Critical | **-15** |
| **RG001** | Recursion Guard | Execution must start with a `Depth > 1` check to prevent infinite loop pipeline runs. | Critical | **-15** |
| **DEP01** | Zero External NuGet | No Newtonsoft.Json, System.Text.Json, or other third-party NuGet namespaces. | Critical | **-15** |
| **DEP02** | JSON Serialization | JSON operations must exclusively use `System.Web.Script.Serialization.JavaScriptSerializer`. | Medium | **-10** |
| **ST001** | Statelessness | Class must not have static fields or instance fields that store request/state data. | Critical | **-15** |
| **OPT01** | Loop Queries | No CRM organization service queries (Retrieve, Create, Update, etc.) inside a loop. | High | **-10** |
| **OPT02** | ColumnSet Selection | Avoid `new ColumnSet(true)`. Always request only the required column attributes. | Medium | **-10** |
| **EH001** | Exception Wrapping | Catch-all block must trace error with `localContext.Trace` and throw `InvalidPluginExecutionException`. | High | **-10** |
| **EH002** | Parameter Safety | Verify that execution context and Target extraction are checked for null/correct types. | High | **-10** |
| **CD001** | Standard Naming | Use PascalCase for methods/classes and `_camelCase` for private fields. No typos. | Low | **-5** |
| **CD002** | Clean Comments | Remove AI comments. Keep minimal, human-written comments explaining "why", not "what". | Low | **-5** |
| **CD003** | DRY & KISS | Methods must be small, single-responsibility, with no over-engineering or duplicated code blocks. | Low | **-5** |

### Step 2: Score the Compliance
1. Start at **100** points.
2. For each violated rule, deduct the point value listed in the "Deduct" column.
3. The floor score is **0**.

### Step 3: Write the Report
Construct and return a detailed report conforming strictly to the layout of `agent/reporter.md`.
Include:
- Summary counts of files, plugins, errors, warnings, suggestions, and the final Compliance Score.
- A filled-out Compliance Scorecard checking all 15 Rule IDs.
- A detailed issues table explaining what was wrong and how to fix it for every violation.
- A fully refactored, production-ready implementation of the audited class.
