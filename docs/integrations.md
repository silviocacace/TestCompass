[← Back to Documentation Index](index.md)

# Integrations
TestCompass is an Intent-Driven Model-Based Testing tool built around the early Model-Based Testing (eMBT) approach. It supports integration with existing test management and development workflows through structured exports, including Excel, CSV and Gherkin feature files.

Teams can use generated test scenarios and test designs with tools such as Azure DevOps, Jira, Zephyr and Xray, without having to replace their existing test management or execution tools.

This allows TestCompass to focus on what it was designed for: exploring intended behaviour, supporting critical thinking, uncovering risks and building shared understanding through visual modelling, while connecting systematic test design with existing testing workflows.

---

> **Core Purpose**  
> TestCompass focuses on behavioural modelling, AI-assisted exploration, test scenario generation, coverage and impact analysis. Through structured export formats, teams can transfer generated test artefacts into compatible test management and automation tools, while keeping their existing workflows.

This page explains the role of integrations and how TestCompass fits into modern development ecosystems.

---

## Purpose of Integrations

Integrations allow teams to:

- connect early Model-Based Testing to existing test management workflows
- maintain traceability between requirements, models, and test execution
- export structured test artefacts into external systems
- support both manual and automated testing pipelines
- collaborate across tools without losing structure or intent

TestCompass focuses on producing clean, structured, open artefacts that external tools can consume reliably.

---

## Supported Platforms

TestCompass supports export-based integration with test management tools such as Azure DevOps, Jira, Zephyr and Xray. Generated test scenarios can be exported in structured formats and imported into compatible tools, depending on their import capabilities and requirements.

### Azure DevOps
- import generated test scenarios into Azure Test Plans
- use CSV exports for bulk upload
- link scenarios to work items for traceability

### Jira (including Zephyr & Xray)
- export scenarios as CSV for import into Jira-based test management plugins
- use Gherkin feature files for BDD workflows
- maintain traceability between user stories and generated tests

### Zephyr
- import structured test cases via CSV
- map generated scenarios to Zephyr test cycles

### Xray
- import Gherkin feature files directly
- use CSV for manual test case creation
- align model-based scenarios with Xray's BDD and manual testing workflows

### Other Test Management Tools
Any tool that supports:

- CSV import
- Gherkin feature files
- Excel-based test design
- decision tables

can be used with TestCompass.

---

### Export Formats
TestCompass supports widely used export formats such as:

### 1. Standard Export Formats
TestCompass supports widely used export formats such as:
- CSV
- Excel
- Gherkin
- Mermaid

This ensures long-term compatibility and avoids vendor lock-in.

### 2. Traceability Through Structure
Because models are explicit and structured, exported artefacts retain:
- decision logic
- expected outcomes
- test paths
- boundary conditions

These structured exports help teams maintain a connection between generated test scenarios and the underlying behavioural model. Traceability within external tools depends on their import capabilities and configuration.

### 3. Separation of Concerns
TestCompass focuses on:
- modelling
- reasoning
- test generation
- impact analysis

Execution and reporting are delegated to the tools teams already use.

---

## Relationship to Export Formats

Integrations rely on the export formats provided by TestCompass. Each export format is designed to map cleanly to one or more external tools.

➡️ **Learn more:** [Export Formats](export-formats.md)

---

> **Key Takeaway**  
> TestCompass connects early Model-Based Testing with existing test management and development tools. By using structured export formats, teams can bring model-based test scenarios into their preferred workflows without replacing the tools they already use.

---

## Navigation

⬅️ **[Back to Documentation Index](index.md)**
