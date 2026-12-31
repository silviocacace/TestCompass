[← Back to Documentation Index](index.md)

# early Model-Based Testing (eMBT)

Model-Based Testing (MBT) uses models to support testing activities, including the systematic derivation of test scenarios.

Early Model-Based Testing (eMBT) builds on this approach by using simple, readable visual models to explore intended behaviour, challenge assumptions, uncover risks and build shared understanding early in development.

These models are understandable to both technical and non-technical stakeholders, stimulating collaboration, communication and critical thinking.

---

> **Why Intent-Driven eMBT Matters**
>
> Written requirements often leave important details unclear or missing. With eMBT, teams use visual models to explore intended behaviour, question assumptions and uncover risks while requirements are still being discussed.
>
> These models stimulate communication and collaboration between business and technical stakeholders, helping them develop a shared understanding of what the system is supposed to do before development begins.
   
> *This is how you shift from a late quality stamp of approval to building correct specifications from day one.*

---

## The Philosophy of early Model-Based Testing (eMBT)

When people hear model-based testing, they often think of technical test generation at the end of a sprint. eMBT takes a practical, collaborative approach. 

Instead of treating models purely as technical inputs for automated scripts, eMBT positions explicit models as shared thinking tools for the entire team:

- **Collaboration First:** The model acts as a bridge during refinement and Three Amigos sessions, helping business analysts, developers, and testers speak the same language.
- **Clarity Before Code:** By visualizing workflows and intent before development starts, teams uncover misunderstandings when they are still fast and cheap to fix.
- **Intent Over Output:** Test generation is a natural outcome of a validated model, but the true value lies in revealing stakeholder intent and capturing shared insights while building the model.

> **Key Takeaway**
>
> eMBT is more than a test design technique. It is a collaborative approach that helps teams make their thinking visible, challenge assumptions, explore risks and develop shared understanding of intended behaviour early in development.

---

## The Four Iterative Phases of eMBT

eMBT structures the testing workflow into four iterative phases:

<p align="center">
  <img src="eMBT_phases.jpg" alt="The 4 Iterative Phases of eMBT" width="550">
</p>

---

### 1. Exploratory Phase
In this phase, the team explores and visualizes the requirements and underlying intent. The goal is to make behaviour explicit and identify:

- ambiguities and missing specifications
- inconsistencies in business rules
- open ends and unhandled scenarios
- hidden assumptions between business and IT
- potential risks and test ideas

A graphical test model is created directly in TestCompass as a shared thinking tool. Teams can also conduct collaborative discovery directly on the canvas using interactive Sticky Note nodes for Feature and Example Mapping, or use AI-Assisted Model Creation (AAMC) to draft test models in seconds.

*(See: [BDD Requirements Discovery](bdd-discovery.md))*

---

### 2. Review Phase
All questions, open ends, and uncertainties raised during the exploratory phase are reviewed with the full team. Business and IT validate:

- the true meaning and intent of requirements
- business rules and decision logic
- boundary conditions and edge cases
- exception paths and risk scenarios

TestCompass enhances this phase with AAMR (AI-Assisted Model Reflection), acting as an interactive reflection partner to challenge assumptions and surface hidden gaps. Every requirement change or newly discovered risk leads to an updated model and a brief review cycle.

---

### 3. Coverage Phase
Once the model has been reviewed and refined, test scenarios can be automatically generated based on the selected model coverage criterion.

The following coverage levels are available:

- **Node coverage (NC):** covers all actions, decisions, and results at least once.
- **Edge coverage (EC):** covers all transitions and yes/no branches.
- **Path Pair coverage (PPC):** covers combinations of two consecutive decision branches.
- **Path Triple coverage (PTC):** covers combinations of three consecutive decision branches.
- **Full Path coverage (FPC):** covers all possible end-to-end paths.

By defining test data and preconditions within node details, TestCompass automatically derives Data-Driven Gherkin Scenario Outlines for BDD and physical test scenarios complete with data matrices for Excel test design.

---

### 4. Checking Phase
The generated coverage-based test scenarios provide a structured starting point for testing. They help testers investigate system behaviour and evaluate the results, while leaving room for further exploration, observation and critical thinking.

While TestCompass focuses entirely on modelling, coverage, and systematic test design, it feeds your execution workflow by exporting ready-to-use artifacts:
- **Test Management:** export detailed test cases and decision matrices directly into Excel, CSV, Azure DevOps, Jira, Zephyr, or Xray.
- **Test Automation:** export coverage-derived Gherkin `.feature` files directly into automation frameworks like Cucumber, Reqnroll, SpecFlow, Playwright, or Cypress.

The goal is to investigate whether the actual system behaviour is consistent with the intended behaviour, identify problems and provide useful information about product risks.

---

## Impact Analysis

Because requirements change continuously, eMBT includes a structured way to manage change without manual scenario upkeep. When the model is updated, an automated impact analysis shows which test scenarios are:

- **Added:** new behaviour introduced.
- **Removed:** obsolete behaviour.
- **Updated:** existing paths modified.
- **Unchanged:** remains fully valid.

This eliminates manual scenario maintenance, prevents drift between specifications and test suites, and keeps quality artifacts synchronized.

---

## Key Benefits of eMBT

eMBT helps teams:

- explore intended behaviour and clarify business intent early
- stimulate collaboration and communication between technical and non-technical stakeholders
- build shared understanding through simple, readable visual models
- challenge assumptions and uncover potential risks and missing behaviour
- generate systematic test scenarios based on selected model coverage criteria
- understand the impact of changes and maintain test scenarios more effectively
- reduce misunderstandings and the risk of costly rework later in development

---

## Relation to TestCompass

TestCompass supports the complete eMBT lifecycle:

- In-Tool Discovery & Modelling (Exploratory Phase)
- Collaborative Reviewing & AI Reflection (Review Phase)
- Automated coverage-based Test Scenario & Gherkin Generation (Coverage Phase)
- Impact Analysis & Test Management Export (Checking Phase)

In addition, TestCompass provides built-in AI capabilities to enhance reasoning:

- **AAMC (AI-Assisted Model Creation):** jumpstart modelling from natural language requirements (text-based formats).  
  ➡️ **Learn more:** [AAMC Documentation](aamc.md)

- **AAMR (AI-Assisted Model Reflection):** encourages critical thinking by asking questions about the model and helping users reflect on their answers.  
  ➡️ **Learn more:** [AAMR Documentation](aamr.md)

---

## Navigation

⬅️ **[Back to Documentation Index](index.md)**
