# Polarion Dashboard Widget — AI Prompt Template

> **How to use this:** Copy the section "MASTER PROMPT" below, fill in the parts marked `[IN CAPS]`, and paste it to Claude (or any AI). The structure is based on reverse-engineering the real `multilevel_trace_widget` source code from the ZIP file.

---

## What a Polarion Widget is Made Of

A Polarion Rich Pages widget lives in a folder (e.g., `my_widget/`) with exactly these files:

| File | Purpose |
|---|---|
| `widget.properties` | Widget label and category tags shown in the widget picker |
| `parameters.vm` | Defines all user-configurable UI controls (dropdowns, booleans, text fields, composite groups) |
| `dependencies.vm` | Handles reactive updates when one parameter changes (e.g., scope changes drive field lists) |
| `details.vm` | Short one-line description shown in the widget tooltip |
| `description.vm` | Long HTML description shown in the widget's extended tooltip |
| `render.vm` | The main script — reads parameters, queries work items, renders HTML output |

All files use **Apache Velocity (.vm)** templating language.

---

## MASTER PROMPT — Copy and Customize This

```
You are an expert in Polarion ALM Rich Pages widget development using Apache Velocity scripting.

I need you to create a complete Polarion dashboard widget. Please generate all required files:
widget.properties, parameters.vm, dependencies.vm, details.vm, description.vm, and render.vm.

=== WIDGET OVERVIEW ===
Widget Name (folder name): [e.g., my_coverage_widget]
Widget Label (shown in UI): [e.g., "Requirements Coverage Summary"]
Widget Tags: [e.g., richpages.widget.tag.workitems, Traceability]
Widget Purpose: [Describe in 1–2 sentences what this widget shows.
  Example: "Shows a summary table of how many Requirements are covered by Test Cases,
  grouped by status, with color-coded coverage percentage."]

=== PARAMETERS (User-Configurable UI Controls) ===
List the parameters the user should be able to configure from the widget settings panel.
For each one, specify:
  - Parameter key (internal name, camelCase)
  - Label (shown in UI)
  - Type: one of → bool | string | integer | enumeration | fields | dataSet | composite | multi
  - Default value (if any)
  - Notes (e.g., "drives scope for other fields", "Lucene query string", etc.)

Example list:
  1. workItems (dataSet) — "Work Items" — dependencySource=true (drives scope for fields)
  2. showSuspectOnly (bool) — "Show Suspect Items Only" — default: false
  3. targetType (enumeration, workitem-type) — "Target Work Item Type" — multi-value, nullable
  4. targetLinkRole (enumeration, wi-link-role) — "Link Role to Follow" — multi-value, nullable
  5. maxItems (integer) — "Max Items Per Row" — default: 50
  6. headingColor (string) — "Table Heading Color (hex)" — default: #37aabb
  7. showBorder (bool) — "Show Table Border" — default: true

[REPLACE THE ABOVE LIST WITH YOUR ACTUAL PARAMETERS]

=== DEPENDENCIES ===
Describe which parameters should react when another changes scope.
Example: "When workItems scope changes, update targetType and targetLinkRole to reflect
the available types and link roles in the new scope."

[DESCRIBE YOUR DEPENDENCY LOGIC HERE, OR WRITE "standard scope propagation only"]

=== RENDER LOGIC ===
Describe what the widget should display and how, step by step.

Step 1 — Data retrieval:
  [e.g., "Query work items using the workItems DataSet parameter.
   Sort them by ID ascending. Limit to maxItems."]

Step 2 — For each work item, compute:
  [e.g., "Count how many linked work items of targetType exist via targetLinkRole.
   Calculate coverage % = linked count / total count × 100."]

Step 3 — Render as:
  [e.g., "An HTML table. One row per source work item.
   Columns: ID (linked to Polarion), Title, Linked Count, Coverage %.
   Color-code the Coverage % cell: green if ≥ 80%, yellow if 50–79%, red if < 50%.
   Show table border if showBorder = true.
   Use headingColor for the header row background."]

Step 4 — Edge cases:
  [e.g., "If no work items are returned, show a warning message instead of an empty table.
   If a work item is unresolvable, skip it silently."]

=== POLARION VERSION COMPATIBILITY ===
[Specify minimum supported version, e.g., "Polarion 20+", or "Polarion 17+" for broader support.
 The widget should use $platformService.getPolarionVersion() for version branching if needed.]

=== STYLE PREFERENCES ===
  - Table background color: [e.g., white / #f9f9f9]
  - Heading color: [e.g., #37aabb]
  - Font: [e.g., Arial, 12px]
  - Cell padding: [e.g., 5px]
  - Any special CSS class names to include: [or write "none"]

=== ADDITIONAL REQUIREMENTS ===
[Any other specific requirements. Examples:
  - "Use $transaction.workItems().search().query(...) for all queries — avoid openAPI."
  - "Add a JavaScript toggle button to expand/collapse work item fields."
  - "Support cross-project links via $showCrossProjLinks parameter."
  - "The widget should work inside both Documents and Work Items data source types."
  - Or write "none"]

Please generate each file separately with a clear header like:
--- widget.properties ---
--- parameters.vm ---
--- dependencies.vm ---
--- details.vm ---
--- description.vm ---
--- render.vm ---

Add inline Velocity comments (## ...) throughout render.vm to explain each major section.
```

---

## Key Velocity Patterns Used in Polarion Widgets

Reference these when describing your render logic in the prompt above.

### Version Detection
```velocity
#set($versionSameOrNewer = $math.toInteger("999999"))
#if((!$platformService.getPolarionVersion().equals("19")) && ...)
  #set($versionSameOrNewer = $math.toInteger("20"))
#end
```

### Reading a Parameter Value
```velocity
#set($myFlag = $parameters.myBoolParam.value())
#set($myColor = $parameters.headingColor.value())
```

### Reading a DataSet (Work Items source)
```velocity
#set($wItems = $parameters.workItems.workItems())
#set($projectId = $parameters.workItems.projectId())
```

### Querying Work Items (Rendering API — preferred)
```velocity
#set($query = "type:requirement AND project.id:$projectId")
#set($results = $transaction.workItems().search().query($query).sort("id"))
```

### Looping and Rendering
```velocity
#foreach($wi in $results)
  #if(!$wi.isUnresolvable())
    ## render the work item
    $wi.getReference().id()   ## e.g., REQ-123
    $wi.fields().title().render()
  #end
#end
```

### Composite / Multi Parameters
```velocity
## Reading a composite parameter group
#set($col = $parameters.columns.get())
#foreach($column in $col)
  #set($title = $column.title.value())
  #set($linkRoles = $column.linkroles.get())
#end
```

### Defining a Parameter (in parameters.vm)
```velocity
## Boolean
$parameters.put("showBorder", $factory.bool("Show Table Border").value(true).build())

## String
$parameters.put("headingColor", $factory.string("Heading Color").value("#37aabb").build())

## Integer
$parameters.put("maxItems", $factory.integer("Max Items").value(50).build())

## Enumeration (from Polarion enum type)
$parameters.put("wiType", $factory.enumeration("Work Item Type", "workitem-type")
  .allowMultipleValues(true).allowNoValue(true).build())

## DataSet (the main work item source)
$parameters.put("workItems", $factory.dataSet("Work Items").dependencySource(true).build())
```

### Dependency (in dependencies.vm)
```velocity
#set($scope = $parameters.workItems.scope())
$parameters.wiType.set().scope($scope)
$parameters.linkRole.set().scope($scope)
```

---

## Example: Minimal Filled-In Prompt

Here is an example of the prompt filled in for a simple "Requirement → Test Coverage" widget:

```
Widget Name: req_test_coverage
Widget Label: "Requirement → Test Case Coverage"
Widget Tags: richpages.widget.tag.workitems, Traceability

Purpose: Shows each Requirement from a dataset and how many Test Cases are linked to it,
with a simple coverage percentage column.

Parameters:
  1. workItems (dataSet) — "Requirements" — dependencySource=true
  2. linkRole (enumeration, wi-link-role) — "Link Role" — single value, nullable
  3. headingColor (string) — "Header Color" — default: #37aabb
  4. showBorder (bool) — "Show Border" — default: true

Dependencies: When workItems scope changes, update linkRole scope.

Render Logic:
  Step 1: Query work items from the workItems DataSet.
  Step 2: For each requirement, use a Lucene query to find linked test cases:
          linkedWorkItems:<linkRole>=<req-id> AND type:testcase AND project.id:<projectId>
  Step 3: Render an HTML table with columns: Req ID, Title, Linked Tests, Coverage %.
          Color-code Coverage %: green ≥ 80%, yellow 50–79%, red < 50%.
  Step 4: If no requirements returned, show warning message.

Polarion Version: 20+
Style: Arial font, #37aabb heading, white background, 5px padding.
Additional: Use $transaction.workItems().search() only (no openAPI).
```

---

*Template derived by analyzing the `multilevel_trace_widget` source code — render.vm, parameters.vm, dependencies.vm, details.vm, description.vm, widget.properties.*
