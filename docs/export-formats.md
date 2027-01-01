[← Back to Documentation Index](index.md)

# Export Formats
TestCompass is a Model-Based Testing tool that supports the early Model-Based Testing (eMBT) approach. It allows teams to export visual behavioural models and generated test scenarios into different formats, including Excel, Gherkin, CSV, Mermaid, PNG and the native TCModel format.

These export options help teams share models, review test scenarios, collaborate with technical and non-technical stakeholders, and connect their model-based test design activities with existing testing tools and workflows.

> **Core Purpose**  
> Choosing the right export format ensures that your modelled behaviour translates smoothly into actionable test artifacts, whether for human review, BDD automation, or test management systems.

This page provides an overview of the available export formats and their intended use.

---

## Test Design and Test Management Exports

<p align="center">
  <img src="Export.png" alt="TestCompass Export Options" width="450">
</p>

### Excel — Test Design
Export generated test scenarios to Excel Test Design for review, refinement, and execution.

Excel provides a familiar, structured format for teams that want to inspect generated scenarios, collaborate on test design, and document test scenarios.

**Typical use cases:**
- reviewing generated test scenarios
- refining test scenarios before execution
- sharing test designs with business analysts, testers, and stakeholders

### Excel — Decision Tables
Export generated test scenarios to an Excel Decision Table to structure conditions, combinations, and expected outcomes.

Decision tables help teams analyse complex business rules and review combinations of inputs and expected results systematically.

**Typical use cases:**
- reviewing business rules
- analysing combinations of conditions
- supporting systematic test design

### Gherkin — `.feature`
Export generated test scenarios as Gherkin feature files using the Given/When/Then structure.

Gherkin is commonly used in Behaviour-Driven Development (BDD) to express expected behaviour in a structured, readable format.

**Typical use cases:**
- BDD workflows
- collaboration between business stakeholders, testers, and developers
- preparing scenarios for compatible BDD automation frameworks, such as Cucumber and Reqnroll

### CSV — `.csv`
Export generated test scenarios as CSV files for data exchange with supported test management systems and other tools.

CSV is a widely supported tabular format. Depending on the target system, the exported data may need to be mapped to required fields or adapted to an import template.

**Typical use cases:**
- preparing test cases for import into test management systems like Jira, Azure DevOps, and Zephyr
- transferring structured test data between tools
- further processing in spreadsheets or scripts

*(Note: Compatibility depends on the target tool's import capabilities and the structure it requires.)*

---

## Model Import and Export

<p align="center">
  <img src="Mermaid_export.png" alt="Mermaid Model Export" width="600">
</p>

### Mermaid
TestCompass supports Mermaid import and export for visualising, sharing, and documenting behavioural models.

Mermaid represents diagrams as text, making models easier to review, version, and share alongside other project documentation.

**Typical use cases:**
- sharing behavioural models with team members
- including diagrams in Markdown documentation
- reviewing model changes in version control

For more details, see [Mermaid Import and Export](mermaid-import-export.md).

### PNG — Model Image
Export a behavioural model as a PNG image for visualisation and sharing.

PNG provides a convenient way to include model diagrams in documentation, presentations, reports, and other communication materials.

**Typical use cases:**
- sharing model diagrams with stakeholders
- including models in documentation and presentations
- providing a visual reference for reviews and discussions

*(Note: A PNG export is a static image. It does not preserve the underlying model structure or allow the model to be edited in TestCompass.)*

### TCModel — Native TestCompass Model
Export a model as a `.tcmodel` file to preserve it in TestCompass's native model format.

This format is intended for working with TestCompass models beyond a visual representation, allowing the model to be saved and transferred as a model file.

**Typical use cases:**
- saving a model for later use
- sharing model files with other TestCompass users
- preserving the model in its native format

For details about compatibility and which model properties are preserved, refer to the TestCompass documentation.

---

## Choosing the Right Format

| Format | Primary Purpose |
| :--- | :--- |
| **Excel — Test Design** | Reviewing and refining test scenarios |
| **Excel — Decision Tables** | Analysing business rules and condition combinations |
| **Gherkin (`.feature`)** | Describing scenarios in BDD format (Cucumber, Reqnroll) |
| **CSV (`.csv`)** | Exchanging structured test data with TMS (Jira, Azure DevOps) |
| **PNG (`.png`)** | Sharing a static visual representation of a model |
| **TCModel (`.tcmodel`)** | Saving and transferring models in TestCompass's native format |
| **Mermaid** | Sharing and documenting behavioural models as text-based diagrams |

---

## Exporting and Traceability

TestCompass derives test scenarios from explicit behavioural models. This provides a structured relationship between modelled behaviour and the test scenarios generated from it.

When choosing an export format, consider the intended audience, the next step in your testing workflow, and the requirements of the target tool.

For more information, see:
- [Test Generation and Coverage](test-generation.md)
- [Impact Analysis](impact-analysis.md)
- [Integrations](integrations.md)

---

> **Key Takeaway**
>
> TestCompass connects visual Model-Based Testing with existing testing workflows. By exporting behavioural models and generated test scenarios in different formats, teams can share their work, support collaboration and continue testing using their preferred tools.****

---

## Navigation

⬅️ **[Back to Documentation Index](index.md)**
