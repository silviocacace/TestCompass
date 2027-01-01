[← Back to Documentation Index](index.md)

# Behavioural Modelling

Behavioural modelling is the foundation of early Model-Based Testing (eMBT). TestCompass is an Intent-Driven Model-Based Testing tool that helps teams create simple, readable visual models of intended system behaviour.

These models stimulate collaboration and communication between technical and non-technical stakeholders. By making decisions, alternative paths and expected outcomes visible, teams can challenge assumptions, explore risks and build shared understanding before formal test design begins.

---

> **Core Purpose**  
> Behavioural modelling helps teams explore intended system behaviour and make assumptions, decisions and expected outcomes visible. The visual model provides a shared reference for discussion, early risk discovery and systematic test scenario generation.

This page explains the conceptual principles behind modelling in TestCompass and how models support systematic test generation, impact analysis, and collaborative understanding.

---

## Purpose of Modelling

A model makes behaviour explicit. Instead of relying on unwritten assumptions, vague specs, or scattered user stories, the visual model provides a single source of truth for:

- business rules and decision logic
- user flows and process outcomes
- boundary conditions and data variations
- exceptional behaviour and error handling
- other project-specific details

By externalising behaviour, teams can reason more clearly, validate stakeholder intent earlier, and avoid costly rework long before code is written.

---

## Easy to Read & Quick to Master

TestCompass uses simple graphical models based on familiar flowchart principles, making modelling accessible to both technical and non-technical stakeholders.

- **Readable by Everyone:** models provide a common visual language for Product Owners, Business Analysts, Developers and Testers.
- **Easy to Learn:** a small set of recognisable symbols helps users understand and create models without requiring specialised modelling knowledge.
- **Fast and Practical:** models can be created, discussed and refined during collaborative sessions such as refinement and Three Amigos meetings.

---

## AI-Assisted Kickstart (AAMC)

To lower the onboarding barrier even further, TestCompass includes **AI-Assisted Model Creation (AAMC)**:

- **AI-Assisted Model Creation:** AAMC generates an initial visual test model from behavioural input such as user stories, acceptance criteria, decision tables, Mermaid diagrams, JSON or XML.
- **Human Review:** the generated model is a starting point for discussion and refinement. Teams review the proposed behaviour, question assumptions and investigate missing information before using the model for test design.

➡️ **Learn more:** [AAMC – AI-Assisted Model Creation](aamc.md)

---

## Modelling Principles

TestCompass uses a lightweight, expressive modelling style based on flowchart logic. The goal is not to create a complex architectural diagram, but to explore intended behaviour and build a shared understanding of business intent.

Key principles:

- **High-level abstraction:** models remain understandable for both technical and non-technical stakeholders.
- **Explicit decisions:** decisions use clear Yes/No branches, making alternative behaviour and unanswered paths visible.
- **Independent expected results:** Result Nodes represent expected outcomes or independent checks that a tester needs to verify in the System Under Test (SUT).
- **Visible uncertainties:** missing information, unclear logic and assumptions can be captured and discussed rather than silently filled in.
- **Iterative refinement:** models evolve as requirements and shared understanding become clearer.
 
---

## Node Types

TestCompass offers a focused set of node types to keep models simple, expressive, and testable:

- **Start:** the entry point of the behaviour. A model always begins with exactly one Start node.
- **Action / State:** represents an action or a state in the flow. Has exactly one outgoing transition.
- **Decision:** represents a branching point with two explicit outcomes: `Yes` and `No`. Decision branches are classified as test paths and form the basis for mathematical coverage generation.
- **Result:** represents an expected outcome or independent check that a tester must verify in the System Under Test (SUT).
- **End:** represents the termination of a path. A model must contain at least one End node.
- **Sticky Notes (In-Tool Discovery):** dedicated nodes used during collaborative Example Mapping or Feature Mapping sessions directly on the canvas to capture rules, examples, triggers, and open questions.
- **Comment / Balloon Nodes:** used to capture questions, ambiguities, or open risks. Comments serve as review prompts, or are generated during AI reflection loops with AAMR.

<p align="center">
  <img src="Model_1.png" alt="TestCompass Node Types and Canvas" width="650">
</p>

---

## Node Details: Preconditions, Data & Predictions

To transform visual flows into executable test specifications, nodes can be enriched with detailed properties in their details panel:

- **Preconditions:** initial system states required before executing a path.
- **Test Data Variations:** specific data inputs, boundary values, or variables.
- **Predictions (Expected Results):** verifiable system outputs and state changes.

### Physical Test Scenarios vs. BDD Outlines
The depth of details defined in your nodes determines the generated test artifacts:

1. **Physical Test Scenarios:** when concrete test data, preconditions, and predictions are added to nodes, TestCompass generates detailed physical test matrices, including complete Excel Test Design sheets. 
2. **Data-Driven BDD Outlines:** when modelling for BDD, data variations in nodes automatically generate structured Gherkin `Scenario Outline` specifications complete with populated `Examples:` tables.

---

## Model Validation

TestCompass automatically validates the structural integrity of your model to ensure it is logically sound. Automated checks include:

- missing or broken transitions
- nodes with invalid numbers of incoming or outgoing connections
- unreachable model paths or dead ends
- missing Start or End nodes
- structural inconsistencies in decision logic

These validations act as a guardrail, detecting structural defects before you generate test suites or export artifacts. 
*(Note: Validation supports structural correctness, while team review validates true business intent.)*

---

## Model & Project Management

TestCompass provides flexible options for managing, sharing, and versioning your models and project structures:

- **Project Import & Export:** export entire project environments, including all associated models, settings, and metadata, to easily share setups between teams, create backups, or migrate configurations.
- **Model Import & Export:** import and export individual models in both native `.tcmodel` JSON formats and open Mermaid (`.mmd`) text syntax for seamless documentation sync.
- **Model Versioning (Save as New Version):** save models as distinct new versions as requirements evolve. This creates clear audit trails, allows you to compare structural changes over time, and supports reliable historical tracking.

---

## Modelling Workflow

Modelling follows a continuous, iterative workflow aligned with the eMBT framework:

1. **Exploratory (Discovery):** run Example Mapping using Sticky Note nodes on the canvas, draft visual models manually, or generate initial flows using AAMC from user stories. 
2. **Review (Reflection):** review the visual model with the team and challenge assumptions using AAMR (AI Reflection) to uncover missing edge cases and risks. 
3. **Coverage (Design):** derive mathematical coverage-based test suites (Node, Edge, Path Pair, Path Triple, or Full Path Coverage) as Excel Test Design, Decision Tables, or Gherkin `.feature` files. 
4. **Checking (Execution Alignment):** feed generated test artifacts into your test management tools (Azure DevOps, Jira, Zephyr, Xray) or test automation frameworks like Cucumber, SpecFlow, Playwright, or Cypress. 

---

## Collaborative Discovery & BDD

TestCompass supports collaborative requirements discovery practices such as Feature Mapping and Example Mapping, aligned with BDD principles. Discovery artifacts captured on the canvas seamlessly translate into explicit behavioural models, enabling automated, coverage-based Gherkin feature file generation.

➡️ **Read the full guide:** [BDD Requirements Discovery & Formulation](bdd-discovery.md)

---

## Modelling with Gherkin

To seamlessly translate discovery maps into executable BDD specifications, TestCompass natively supports Gherkin keywords directly on the visual canvas:

- `Feature`
- `Background`
- `Rule`
- `Given` / `When` / `Then`
- `And` / `But`
- `Examples`

This allows teams to generate clean coverage-based Gherkin feature files directly from the visual model, ensuring executable specifications stay fully aligned with the underlying business logic.

---

## Modelling with Mermaid

TestCompass supports open, text-based modelling through Mermaid:

- import Mermaid diagrams or converted Visio/BPMN models and instantly transform them into testable eMBT models.
- export visual models back to Mermaid for documentation, pull requests, or version control repository storage.

---

## Relationship to Test Generation & Impact Analysis

- **Systematic Test Generation:** a well-structured model allows TestCompass to calculate optimal path coverage based on mathematical algorithms, eliminating manual test case writing. 
  ➡️ **Learn more:** [Test Generation and Coverage](test-generation.md)

- **Effortless Impact Analysis:** when requirements change, you update the visual model, not the test cases. TestCompass automatically detects added, removed, updated, and unchanged test scenarios. 
  ➡️ **Learn more:** [Impact Analysis](impact-analysis.md)

---

> **Key Takeaway**  
> TestCompass makes behavioural modelling accessible through simple visual models, collaborative discovery and AI-assisted model creation. As part of Intent-Driven early Model-Based Testing, these models help teams explore intended behaviour, uncover risks and build shared understanding, while supporting systematic test scenario generation, coverage and impact analysis.

---

## Navigation

⬅️ **[Back to Documentation Index](index.md)**
