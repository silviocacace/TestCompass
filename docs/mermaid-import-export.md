[← Back to Documentation Index](index.md)

# Mermaid Import & Export

TestCompass is an Intent-Driven Model-Based Testing tool that supports Mermaid import and export as part of the early Model-Based Testing (eMBT) approach.

With TestCompass, teams can import supported Mermaid flowcharts into visual behavioural test models, review their structure and use them for systematic test scenario generation. Models created in TestCompass can also be exported to Mermaid syntax for documentation, collaboration and version control in Git.

This makes it easier to connect visual Model-Based Testing with existing documentation and development workflows, while keeping models understandable for both technical and non-technical stakeholders.

---

> **Core Purpose**  
> Mermaid serves as a text-based interchange format, enabling teams to embed visual models in documentation and track version changes in Git while maintaining clear modelling rules needed for coverage.

This page explains the purpose of Mermaid import and export, how they relate to behavioural modelling, and how TestCompass ensures consistency between text-based diagrams and executable eMBT test models.

---

## Purpose of Mermaid Import & Export

Mermaid import and export enable teams to:

- **Protect and reuse existing assets:** reuse process models from Visio, BPMN tools, Lucidchart, Draw.io, Miro and similar tools instead of redrawing them. Convert the model to Mermaid flowchart syntax (for example manually or with an AI assistant) and import it into TestCompass. Elements that do not fit the TestCompass model are marked for review.
- **Include models directly in documentation:** seamlessly render behavioural models within Markdown files, wikis, and GitHub or GitLab repository documentation.
- **Maintain version control in Git:** store models as plain-text files with clean, readable line-by-line diffs during pull requests and code reviews.
- **Reconstruct and evolve models:** convert text-based Mermaid code back into fully interactive, testable TestCompass visual models at any time.
- **Keep everyone aligned on the same model:** keep system behavior synchronized across Product Owners, Developers, and QA Engineers.

By supporting Mermaid as an interchange format, TestCompass eliminates manual re-keying of existing process flows, improves traceability, and bridges the gap between system design, documentation, and automated test derivation.

---

## Import: From Text Diagram to Testable Model

When importing a supported Mermaid flowchart, TestCompass converts the diagram into a visual eMBT model. Unsupported elements or violations of TestCompass modelling rules are highlighted for review before the model can be used reliably for test scenario generation.

During import, TestCompass:

- interprets nodes and transitions according to explicit eMBT semantics
- validates the model structure and highlights logical inconsistencies
- preserves incomplete or ambiguous paths for review
- highlights missing or unclear decision branches rather than automatically inventing behaviour

TestCompass imports Mermaid flowcharts (`flowchart TD`, `flowchart LR`, and so on). Other diagram types, such as `sequenceDiagram` or `classDiagram`, cannot be imported.

If a source Mermaid diagram uses unsupported syntax or breaks eMBT structural rules, clear guidance is provided so the diagram can be adjusted.

*(Tip: You can also use **AAMC – AI-Assisted Model Creation** to automatically generate or fix Mermaid diagrams from raw user stories before importing).*

---

## Export: From Model to Living Documentation

When exporting a model, TestCompass generates Mermaid syntax that reflects the exact structure and semantics of the underlying visual eMBT model. The exported Mermaid code:

- is deterministic and optimized for version control in Git
- can be embedded directly in `README.md` files, wikis, and architecture design documents
- provides a human-readable, visual view of system intent for non-modelling stakeholders
- maintains full structural alignment with the underlying TestCompass model

Exported diagrams support ongoing communication and traceability, while the TestCompass model remains the authoritative source for **coverage calculation, Gherkin generation, Excel Test Design, and impact analysis**.

---

## Relationship to Modelling & eMBT Workflow

Mermaid import and export complement the core TestCompass modelling workflow. They make system behaviour visible across documentation repositories, while TestCompass ensures that the model itself remains:

- **Explicit:** every decision branch (`Yes`/`No`) and outcome is clearly defined.
- **Semantically Correct:** ready for mathematical coverage strategies (Node, Edge, Path Pair, Path Triple, Full Path Coverage).
- **Traceable:** linked to stakeholder intent, preconditions, and test data variations.
- **Maintainable:** supported by automated impact analysis when requirements change.

---

## AI-Assisted Mermaid Conversion (James Bach Skill)

While TestCompass supports standard Mermaid imports, not every valid diagram can be converted directly into a testable eMBT model. TestCompass enforces specific modelling rules to guarantee that mathematical graph coverage algorithms can generate valid test paths.

To support this conversion process, James Bach created a Claude Code skill that analyses Mermaid diagrams, identifies conflicts with TestCompass modelling rules, and assists in producing a fully compatible eMBT model syntax.

This community-contributed resource is particularly useful when adapting complex legacy diagrams or external Mermaid definitions for import into TestCompass.

🔗 **[Download the TestCompass Claude Code Skill by James Bach](https://github.com/silviocacace/TestCompass)**

🔗 **[Download James Bach Claude Code Skill](https://github.com/silviocacace/TestCompass/blob/master/tools/testcompass-claude-code-skill.zip)**

*Special thanks to James Bach for creating and sharing this skill with the TestCompass community.*

*(Note: This skill is an independent contribution from James Bach and is not part of the core TestCompass product.)*

---

## Import Resilience & Validation Rules

When importing a valid Mermaid flowchart, TestCompass uses a best-effort approach to preserve as much of the diagram structure as possible, even when unsupported elements or model rule violations are present.

If the Mermaid syntax itself cannot be parsed, the import fails and no model is created. TestCompass then provides information about the syntax error so the diagram can be corrected.

When the Mermaid syntax is valid but the diagram contains unsupported elements or violates TestCompass modelling rules, the diagram is still imported. Problematic areas are flagged with visual warnings (such as exclamation marks on nodes or links), and TestCompass provides a summary of what needs attention.

To ensure your imported model is fully compliant and ready for the TestCompass workflow, TestCompass evaluates the structure against the following core **Model Rules**:

### Structural & Connectivity Rules
- **Single Start Node:** The model must contain exactly 1 start node.
- **End Nodes:** The model must contain at least one end node.
- **Valid Links:** All links must connect to a valid node on either end.
- **No Self-Links:** A node must not link to itself.
- **No Duplicate Links:** A link must not be duplicated.

### Node Flow Requirements
- **Start Node:** Must not have any incoming links, and must have exactly 1 outgoing link.
- **Statement & Result Nodes:** Must have at least one incoming link and exactly one outgoing link.
- **Decision Nodes:** Must have at least one incoming link, exactly one outgoing `"yes"` link, and one outgoing `"no"` link. Incoming links directly to `"yes"` or `"no"` sides are not allowed.
- **End Nodes:** Must have at least one incoming link and must not have any outgoing links.
- **Comment & Note Nodes:** Must not have any incoming or outgoing links (must remain standalone).

### Reachability & Path Integrity
- **Start Reachability:** All nodes (except Comment and Note nodes) must be reachable by at least one path from the Start node.
- **End Reachability:** All nodes (except Comment and Note nodes) must have at least one outgoing path which reaches an End node.

---

## Troubleshooting Import Dialogs & Warnings

If something goes wrong while importing Mermaid code, TestCompass shows one of two dialogs. Click the **Help (`?`)** icon in the dialog to return to this page.

| Dialog | Meaning |
|---|---|
| **Mermaid import failed** | The Mermaid code contains a syntax error. Nothing is imported. |
| **Mermaid import completed with issues** | The diagram was imported, but some parts are not supported or break model rules. Items that need review are marked with an exclamation mark in the model in TestCompass. |

A diagram that is valid Mermaid and uses supported shapes is imported without a dialog. The model can still contain exclamation marks if it breaks a model rule, for example when an end node is missing. See the [model rules](#import-resilience--validation-rules) on this page for all rules a model in TestCompass, must meet.

---

Each issue in a dialog has a coloured label:

| Label | Colour | Dialog |
|---|---|---|
| [1. Mermaid syntax error](#1-mermaid-syntax-error) | Red | Import failed |
| [2. Unknown node type](#2-unknown-node-type) | Yellow | Completed with issues |
| [3. Unsupported model structure](#3-unsupported-model-structure) | Orange | Completed with issues |
| [4. Unsupported Mermaid diagram type](#4-unsupported-mermaid-diagram-type) | Orange | Completed with issues |

---

### 1. Mermaid syntax error

The Mermaid code cannot be parsed, so no model is created. The dialog shows the line number, the related text and what the parser expected.

**Example** (invalid Mermaid, shown as plain text)

```text
flowchart TD
    A([Start]) --> B([Event])
    B --> C([Missing bracket]
```

**Message in TestCompass**

![Dialog "Mermaid import failed" with a red "Mermaid syntax error" label](Wrong_syntax_message.png)

**Cause:** The node on line 3 is opened with `([` but closed with `]` instead of `])`.

**Fix:** Close the shape with `])` instead of `]`, so line 3 becomes `B --> C([Missing bracket])`. Then import again.

---

### 2. Unknown node type

The diagram uses a shape that TestCompass cannot map to a node type. The diagram is still imported, and the node is shown as `[Unknown Node Type]` and marked with an exclamation mark in TestCompass. Supported types are: `circle`, `double-circle`, `decision`, `document` and `event`.

**Example** (shown as plain text)

```text
flowchart TD
    A([Start]) --> X{{Hexagon}}
    X --> B([Event])
```

**Message in TestCompass**

![Dialog "Mermaid import completed with issues" with a yellow "Unknown node type" label](Unknown_node_message.png)

**Cause:** Node `X` uses the hexagon shape `{{ }}`, which has no equivalent in TestCompass. Other shapes that are not supported are, for example, the cylinder `[( )]` and `manual-input`.

**Fix:** Replace the shape with a supported one in the Mermaid code, or change the node type in the imported model in TestCompass.

---

### 3. Unsupported model structure

The diagram is valid Mermaid, but the structure does not follow the eMBT model rules. The diagram is still imported and the affected items are marked with an exclamation mark in TestCompass.

**Example** (shown as plain text)

```text
flowchart LR
    A[Start] --> B{Email valid?}
    B -->|Maybe| C[Continue]
    B -->|No| D[Stop]
```

**Message in TestCompass**

![Dialog "Mermaid import completed with issues" with an orange "Unsupported model structure" label](Unsupported_structure_message.png)

**Cause:** A decision node only allows the outgoing branches `Yes` and `No`. `Maybe` is not a valid branch.

**Fix:** Replace `Maybe` with `Yes`, so line 3 becomes `B -->|Yes| C[Continue]`. If there are more than two outcomes, split them into a sequence of decisions.

---

### 4. Unsupported Mermaid diagram type

The Mermaid code is valid, but the diagram type is not supported for import into TestCompass. TestCompass can only import Mermaid flowcharts (`flowchart TD`, `flowchart LR`, and similar variants). Other Mermaid diagram types, such as `sequenceDiagram`, `classDiagram`, `stateDiagram`, or `erDiagram`, cannot be converted into a TestCompass eMBT model.

**Example** (shown as plain text)

```text
sequenceDiagram
    User->>System: Login
    System-->>User: Success
```

**Message in TestCompass**

![Dialog "Mermaid import completed with issues" showing an unsupported Mermaid diagram type](Unsupported_structure_message_no_flowchart.png)

**Cause:** The Mermaid definition uses a diagram type that TestCompass does not support for import. TestCompass only imports Mermaid flowcharts because they can be mapped to executable eMBT model structures.

**Fix:** Convert the diagram into a Mermaid flowchart before importing.

---

> **Key Takeaway**  
> Mermaid import and export connect text-based diagrams with visual Model-Based Testing in TestCompass. Teams can share and version their models in Git, review intended behaviour together and use supported eMBT models for systematic test scenario generation.

---

## Navigation

⬅️ **[Back to Documentation Index](index.md)**

<br>
