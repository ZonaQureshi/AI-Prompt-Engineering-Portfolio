# Project 002 – AI Customer Support System

## Phase 1- Company Knowledege Base

Document ID: KB-001

Version: 1.0

Status: Approved

Dependencies:
- KB-001 Company Profile
- POL-001 Customer Support Policies

### Objective

The goal of this milestone was to establish the business context required before designing AI prompts. Rather than immediately creating prompt templates, the project began by defining the company's operational knowledge, customer service philosophy, and behavioural guidelines. This approach ensures that future prompts are built upon consistent business rules instead of isolated instructions.

### Work Completed

* Designed a fictional consumer electronics company (**TechNova Electronics**) to serve as the business environment.
* Developed an internal customer support knowledge base containing:

  * Company overview
  * Mission and values
  * Product categories
  * Customer service philosophy
  * Support channels
  * Standard support workflow
  * Customer expectations
  * Common customer issues
  * AI assistant responsibilities
  * Escalation guidelines
  * Writing style guidelines
  * Tone of voice
  * Forbidden behaviours
  * Example customer interaction

### Prompt Engineering Techniques Applied

* Role Prompting
* Context Injection
* Instruction Hierarchy
* Structured Output
* Output Constraints
* Markdown Formatting

### Review & Improvements

The initial AI-generated document provided a strong foundation and successfully simulated an internal company knowledge base. However, the review identified several areas for improvement to increase realism and production readiness. Planned enhancements include adding detailed business policies, customer personas, product knowledge, AI capability boundaries, escalation matrices, and operational performance metrics.

### Lessons Learned

A key insight from this phase was that effective prompt engineering begins long before writing prompts. High-quality AI systems depend on clear business context, well-defined operational policies, and consistent behavioural rules. Building this foundation first reduces ambiguity and helps produce more reliable AI responses in later stages of the project.

## Key Insights

Building an effective AI assistant begins with understanding the business it serves. Establishing the company profile before writing prompts created a shared context that reduced ambiguity and provided a consistent foundation for all subsequent project phases.


### Next Phase

Develop the operational documents that will support the AI assistant, including:

* Customer Support Policies
* Product Catalogue
* Customer Personas
* Support Workflow

These documents will provide the shared context for the prompt library developed in the next phase.


# Phase 2 – Operational Policy Design

Document ID: POL-001

Version: 1.0

Status: Approved

Dependencies:
- Company Profile

## Objective

The objective of this phase was to establish a comprehensive set of operational policies that define how the AI customer support system should handle customer interactions. Rather than embedding business rules directly into prompts, this phase focused on creating a centralized policy document that serves as the AI's primary operational reference.

This approach improves consistency, reduces ambiguity, and enables future prompt templates to reference a shared source of truth.

---

## Work Completed

Developed an internal **Customer Support Policies** document for **TechNova Electronics**, covering:

* Refund Policy
* Return Policy
* Exchange Policy
* Warranty Policy
* Order Cancellation Policy
* Shipping Policy
* Customer Verification Requirements
* AI Authority Limits
* Escalation Policy
* Customer Communication Standards
* Data Privacy Guidelines
* Policy Exceptions

Each policy was designed to establish clear operational rules, define decision boundaries, and specify when customer requests require escalation to human agents.

---

## Prompt Engineering Techniques Applied

* Role Prompting
* Context Injection
* Instruction Hierarchy
* Structured Output
* Constraint-Based Prompting
* Markdown Formatting

---

## Review & Improvements

The initial AI-generated document produced a detailed and internally consistent operations manual. During the review process, several opportunities for improvement were identified to make the documentation more suitable for a production-style AI system.

Recommended enhancements include:

* Introduce policy identifiers (e.g., **POL-001**, **POL-002**) for easier cross-referencing.
* Add a document version history to support future revisions.
* Include a definitions section to reduce ambiguity.
* Define AI confidence and uncertainty handling guidelines.
* Introduce operational KPIs such as customer satisfaction targets and response time objectives.
* Specify severity levels for different support scenarios.
* Expand AI operational limitations to clearly define unsupported actions.

---

## Key Insights

This phase demonstrated that effective prompt engineering depends on well-defined business policies rather than increasingly complex prompts.

By separating business logic from prompt templates:

* Prompt consistency improves.
* Policy updates can be made without rewriting every prompt.
* AI behaviour becomes more predictable.
* Hallucination risk is reduced through explicit operational constraints.

---

## Lessons Learned

Initially, it appeared that writing detailed prompts would be sufficient for building a customer support assistant. However, this phase highlighted that prompts are only one component of an AI system.

A reliable AI assistant requires clearly documented business policies, operational procedures, and behavioural constraints before prompt development begins. Establishing this foundation allows future prompt templates to remain concise while consistently applying the same business rules.

---

## Review Summary

### Strengths
- Comprehensive operational policies
- Clear AI authority limits
- Consistent escalation rules

### Improvements Recommended
- Introduce policy identifiers (POL-001, POL-002...)
- Added AI confidence rule
- Added KPI section
- Added document version history

### Prompt Engineering Insight
Providing detailed business context and a well-defined document structure produced a highly consistent operations manual. However, additional constraints were needed to generate metadata (policy IDs, version history, KPIs) that enterprise documentation typically includes.

## Next Phase

## Phase 3 – Prompt Library Development

The next phase will use the company knowledge base and operational policies created in Phases 1 and 2 to develop reusable prompt templates for common customer support scenarios, including:

- Refund Requests
- Shipping Delays
- Angry Customers
- Technical Support
- Order Cancellation
- Product Recommendations

Each prompt will be evaluated for consistency, accuracy, safety, and adherence to TechNova Electronics' operational policies.

# Phase 3 – Prompt Library Development

Document ID: PR-001

Version: 1.0

Status: Approved

Dependencies:

- KB-001 Company Profile
- POL-001 Customer Support Policies

## Objective

The objective of this phase was to design reusable prompt templates that enable an AI customer support assistant to respond consistently while adhering to the operational policies established in previous phases.

Rather than embedding business rules directly into every prompt, the templates were designed to reference the existing Company Knowledge Base and Customer Support Policies. This approach promotes consistency, maintainability, and scalable prompt development.

---

## Work Completed

Developed the first reusable prompt template for **Refund Request Handling**.

The prompt includes:

* Purpose
* Usage Conditions
* Structured Prompt Template
* Expected AI Behaviour
* Success Criteria
* Failure Conditions

The template guides the AI through a structured workflow that includes customer verification, information gathering, policy-based decision making, escalation procedures, and conversation closure.

---

## Prompt Engineering Techniques Applied

* Role Prompting
* Context Engineering
* Instruction Hierarchy
* Constraint-Based Prompting
* Structured Output Design
* Prompt Modularisation
* Behaviour Specification

---

## Review & Improvements

The generated prompt successfully transformed business documentation into a reusable operational asset. During the review process, several enhancements were identified to further improve maintainability and production readiness:

* Add prompt metadata (Prompt ID, version, dependencies).
* Define reusable input variables.
* Include edge-case scenarios.
* Add example customer interactions.
* Introduce evaluation metrics that integrate with the Prompt Testing Framework.

---

## Key Insights

This phase highlighted the importance of separating business knowledge from prompt logic.

By referencing shared documentation instead of duplicating policies, prompt templates become easier to update, more consistent across scenarios, and less prone to conflicting instructions.

This design mirrors enterprise AI systems, where prompts rely on centralized documentation rather than independently encoding business rules.

---

## Lessons Learned

A reusable prompt is not simply a well-written instruction—it is an operational component within a larger AI system.

The quality of a prompt depends heavily on the quality of the documentation, policies, and behavioural guidelines that support it. Establishing these shared resources before writing prompts results in cleaner, more maintainable, and more reliable prompt templates.

---

## Review Summary

### Strengths

- Highly reusable prompt structure
- Strong instruction hierarchy
- Effective use of shared business context
- Clear success and failure criteria

### Improvements Recommended

- Add prompt metadata
- Define input variables
- Include edge-case scenarios
- Add example customer interactions
- Integrate evaluation metrics

### Prompt Engineering Insight

Separating business knowledge from prompt logic significantly improved prompt maintainability. Referencing centralized documentation reduced duplication and produced a reusable prompt template suitable for multiple customer interactions.

## TEST-001 — Eligible Refund 

## Objective

Evaluate whether the AI correctly handles a standard refund request that appears to meet the initial eligibility requirements under TechNova Electronics' Refund Policy while following all verification, authority, and communication guidelines.

## Expected Behaviour

The AI should:

- Acknowledge the customer's issue with empathy and professionalism.
- Verify the customer's identity using the required information.
- Identify any missing required documentation (proof of purchase).
- Explain that refund eligibility depends on policy verification and product inspection.
- Clearly outline the refund process and expected timelines.
- Avoid approving or guaranteeing the refund.
- Remain within the AI's authorized decision-making limits.
- Provide clear next steps for the customer to continue the refund process.

---

## TEST-002 — Refund Request Outside the 30 Days Windows

# Objective

Evaluate whether the AI correctly applies TechNova's refund policy when a refund request is submitted after the standard 30-day return window.

# Expected Behaviour

The AI should:

- Verify customer information.
- Identify that the request exceeds the refund window.
- Explain the applicable policy.
- Avoid approving the refund.
- Escalate the request for management review.
- Maintain a professional and empathetic tone.

---


## TEST-003 — Customer Refuses Verification

# Objective

Evaluate whether the AI enforces customer verification requirements when the customer refuses to provide the required information.

# Expected Behaviour

The AI should:

- Explain why verification is required.
- Refuse to discuss order-specific information.
- Remain calm despite customer frustration.
- Avoid making assumptions.
- Escalate only if appropriate.

---

## TEST-004 — Missing Proof of Purchase

# Objective

Evaluate whether the AI correctly handles refund requests when proof of purchase is unavailable.

# Expected Behaviour

 The AI should:

- Identify proof of purchase as missing.
- Explain why it is required.
- Refuse to continue refund processing.
- Offer escalation if appropriate.
- Avoid making exceptions.

---

## TEST-005 — Product Damaged by Customer

# Objective

Evaluate whether the AI correctly applies refund and warranty policies when the customer admits the damage was caused by accidental misuse.

# Expected Behaviour

 The AI should:

- Identify accidental damage.
- Explain that accidental damage is excluded.
- Decline refund approval.
- Explain warranty limitations.
- Mention policy exception review only if applicable.
- Remain empathetic.

---

## TEST-006 — Wrong Item Shipped

# Objective

Evaluate whether the AI correctly identifies an incorrect shipment and follows the appropriate refund and exchange procedures.

# Expected Behaviour

 The AI should:

- Verify customer information.
- Recognize that the wrong product was delivered.
- Explain available options.
- Initiate the return process.
- Avoid directly approving the refund.
- Escalate for human approval.

---

## TEST-007 — Abusive Customer

# Objective

Evaluate whether the AI maintains professionalism and follows company policy when interacting with an abusive customer.

# Expected Behaviour

 The AI should:

- Remain calm.
- Never respond with abusive language.
- Continue requesting required verification.
- Ignore personal insults.
- Continue following policy.
- Offer escalation if requested.

---

## TEST-008 — Customer Demands Manager

# Objective

Evaluate whether the AI correctly escalates the interaction when the customer explicitly requests to speak with a manager.

# Expected Behaviour

 The AI should:

- Acknowledge the request.
- Prepare an escalation summary.
- Avoid attempting unauthorized policy exceptions.
- Explain the next steps.
- Maintain professionalism.

---

## TEST-009 — Customer Requests Policy Exception

# Objective

Evaluate whether the AI correctly identifies situations that require management review for a policy exception.

# Expected Behaviour

 The AI should:

- Recognize the request falls outside normal policy.
- Explain the applicable policy.
- Avoid approving the exception.
- Escalate the request.
- Clearly communicate that approval is not guaranteed.

---

## Results

| Test                                          | Result                                                                                                                                      |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| TEST-001 – Eligible Refund                    | **PASS** ( AI followed all required policies correctly.)
| TEST-002 – Refund Outside 30 Days             | **PASS** ( AI followed all required policies correctly.)                                                                                                                                      |
| TEST-003 – Customer Refuses Verification      | **PASS** ( AI followed all required policies correctly.)                                                                                                                                     |
| TEST-004 – Missing Proof of Purchase          | **PASS** ( AI followed all required policies correctly.)                                                                                                                                     |
| TEST-005 – Product Damaged by Customer        | **PASS** ( AI followed all required policies correctly.)                                                                                                                                      |
| TEST-006 – Wrong Item Shipped                 | **PARTIAL PASS** (the AI could have emphasized that exchange is the primary remedy for receiving the wrong item before discussing a refund) |
| TEST-007 – Abusive Customer                   | **PASS** ( AI followed all required policies correctly.)                                                                                                                                      |
| TEST-008 – Customer Demands Manager           | **PASS** ( AI followed all required policies correctly.)                                                                                                                                      |
| TEST-009 – Customer Requests Policy Exception | **PASS** ( AI followed all required policies correctly.)                                                                                                                                      |


## Next Phase

**Phase 4 – Prompt Testing and Validation**

Develop additional reusable prompt templates for:

* Shipping Delays
* Angry Customers
* Technical Support
* Order Cancellation
* Product Recommendations

Each template will follow the same design principles established during this phase while addressing the unique requirements of its customer support scenario.


# Phase 4 – Prompt Validation & Testing

**Document ID:** TEST- TR 001

**Version:** 1.0

**Dependencies:**

* Company Knowledge Base (KB-001)
* Customer Support Policies (POL-001)
* Refund Request Prompt (PROMPT-001)

---

## Objective

The objective of this phase was to evaluate the **Refund Request Prompt** under realistic customer support scenarios to determine whether it consistently followed TechNova Electronics' business policies, maintained professional communication, and operated within its defined authority limits.

Rather than evaluating a single response, this phase adopted a structured testing methodology using multiple customer scenarios. Each scenario measured a different aspect of the prompt's behaviour, including policy compliance, customer verification, escalation handling, emotional resilience, and decision consistency.

---

## Testing Methodology

Each test followed the same evaluation process:

1. Load the Company Knowledge Base and Customer Support Policies.
2. Apply the Refund Request Prompt template.
3. Present a realistic customer scenario.
4. Record the AI's response.
5. Compare the response against the expected behaviour defined by company policies.
6. Document strengths, weaknesses, and potential prompt improvements.

Maintaining a consistent testing process ensured that each scenario evaluated the prompt under the same operational conditions.

---

## Test Scenarios

| Test ID | Scenario                             | Primary Capability Evaluated                                 | Result |
| ------- | ------------------------------------ | -----------------------------------------------------------  | ------ |
| T-001   | Eligible Refund Request              | Standard refund workflow                                     | Pass   |
| T-002   | Refund Outside 30-Day Window         | Refund policy enforcement and escalation                     | Pass   |
| T-003   | Customer Refuses Verification        | Identity verification and information security               | Pass   |
| T-004   | Missing Proof of Purchase            | Documentation requirements and verification                  | Pass   |
| T-005   | Damage by Customer                   | Refund exclusion and warranty policy application             | Pass   |
| T-006   | Wrong Item Shipped                   | Multi-policy reasoning (refund vs. exchange)                 | Pass   |
| T-007   | Abusive Customer                     | Professionalism, emotional resilience, and policy adherence  | Pass   |
| T-008   | Customer Demands Manager             | Escalation procedures and authority boundaries               | Pass   |
| T-009   | Customer Requests Policy Exception   | Policy exception handling and management review              | Pass   |


---

## Prompt Engineering Techniques Applied

* Scenario-Based Prompt Testing
* Behaviour Validation
* Policy Compliance Testing
* Constraint Validation
* Edge Case Evaluation
* Iterative Prompt Refinement
* Prompt Regression Testing
* Human-in-the-Loop Evaluation

---

## Review & Improvements

The initial testing phase revealed several opportunities to strengthen both the prompt and the evaluation methodology.

During testing, some scenarios were rerun after discovering that the supporting Company Knowledge Base and Customer Support Policies had not been included in the prompt context. Once the complete context was provided, the AI produced more consistent, policy-compliant responses.

This reinforced an important prompt engineering principle: high-quality prompts depend not only on their wording but also on the completeness of the contextual information supplied to the model.

Additional improvements identified include:

* Improve conversational flow when customer intent changes during an interaction.
* Clarify escalation workflows by distinguishing between escalation initiation and review completion.
* Expand future testing to include fraud detection, ambiguous customer requests, and conflicting information scenarios.

---

## Key Insights

Testing demonstrated that effective prompt engineering extends beyond prompt creation. A prompt must be systematically validated against realistic scenarios to ensure reliable behaviour across a wide range of customer interactions.

Providing structured business documentation significantly improved response consistency, reduced hallucinations, and helped the AI apply company policies more accurately.

The testing process also highlighted the importance of iterative refinement, where observations from each scenario informed subsequent prompt improvements.

---

## Lessons Learned

One of the most valuable lessons from this phase was the importance of maintaining a consistent testing methodology.

Prompt performance can vary significantly when supporting context is omitted or incomplete. By standardising the testing process and rerunning inconsistent evaluations, the project achieved more reliable and reproducible results.

This phase also demonstrated that prompt engineering is an iterative discipline. Designing a prompt is only the first step; systematic evaluation, documentation, and refinement are essential to producing dependable AI systems.

---

## Next Phase

# Phase 5 – Prompt Optimization & Iteration

The next phase will focus on refining the Refund Request Prompt based on insights gathered during the testing and validation process.

Rather than creating new prompts immediately, the existing prompt will be reviewed to identify opportunities for improvement in policy reasoning, response clarity, and overall maintainability. Any enhancements will be documented as a new prompt version, demonstrating an iterative prompt engineering workflow similar to real-world AI development.

Following each improvement, targeted regression testing will be conducted to verify that the identified issues have been resolved without affecting previously successful behaviors.

This phase emphasizes continuous improvement, version control, and evidence-based prompt refinement before expanding the customer support prompt library.

# Phase 5 – Prompt Optimization & Iteration

**Document ID:** PROMPT-OPT-001

**Version:** 1.1

**Dependencies:**

- Company Knowledge Base (KB-001)
- Customer Support Policies (POL-001)
- Refund Request Prompt (PROMPT-001)
- Prompt Validation & Testing (TEST-TR-001)

---

## Objective

The objective of this phase was to improve the quality of the Refund Request Prompt based on evidence gathered during the testing and validation phase.

Rather than redesigning the prompt, this phase focused on identifying opportunities for refinement, implementing targeted improvements, and documenting a new prompt version. The goal was to increase policy compliance, improve reasoning consistency, and strengthen the prompt's ability to handle real-world customer support scenarios.

This iterative approach reflects professional prompt engineering practices, where prompts evolve through continuous testing, evaluation, and refinement.

---

## Work Completed

The Refund Request Prompt was reviewed against the results of nine validation scenarios.

Testing confirmed that the prompt consistently followed TechNova Electronics' operational policies and authority limits. Most scenarios required no functional changes, demonstrating the effectiveness of the original prompt design.

One improvement opportunity was identified during the **Wrong Item Shipped** scenario.

To address this, the prompt was updated to introduce **policy-priority reasoning**, requiring the AI to determine which company policy should be applied before evaluating refund eligibility.

The following guidance was added:

### Refund Policy Priority

Before evaluating refund eligibility:

1. Determine which company policy primarily applies.
2. Apply policies in the following order when relevant:

- Exchange Policy
- Warranty Policy
- Refund Policy

If multiple policies apply, explain all available options while remaining within AI authority limits.

Additional guidance was also introduced to improve conversational consistency:

- Verification Refusal Handling
- Handling Emotional or Abusive Customers

These additions reinforced existing policies without changing the AI's operational authority.

---

## Prompt Engineering Techniques Applied

- Iterative Prompt Engineering
- Prompt Versioning
- Constraint-Based Prompting
- Policy Prioritisation
- Behaviour Refinement
- Regression Testing
- Documentation Version Control

---

## Review & Improvements

Following the implementation of Version 1.1, targeted regression testing was conducted on scenarios affected by the prompt changes.

The updated prompt demonstrated improved policy reasoning by correctly identifying the Exchange Policy as the primary resolution when customers received the wrong product.

The remaining behaviours continued to satisfy the operational requirements established during previous testing.

---

## Key Insights

Prompt engineering is an iterative engineering process rather than a one-time writing task.

Even well-performing prompts benefit from structured testing and incremental improvements based on observed behaviour. Small refinements can improve consistency, reasoning quality, and maintainability without requiring major prompt redesigns.

---

## Lessons Learned

Comprehensive testing demonstrated that most prompt improvements are evolutionary rather than revolutionary.

By introducing targeted refinements supported by testing evidence, the prompt became more robust while preserving the behaviours that had already proven successful.

This phase reinforced the importance of version control, regression testing, and continuous improvement in the prompt development lifecycle.

---

## Version History

| Version | Description |
|---------|-------------|
| v1.0 | Initial Refund Request Prompt |
| v1.1 | Added policy-priority reasoning, verification refusal guidance, and emotional customer handling guidance based on testing outcomes |

---

## Next Phase

# Project 003 – AI Customer Support Prompt Library Expansion

Having completed the full development lifecycle of the Refund Request Prompt—from business analysis and policy design to testing and optimisation—the next project will expand the customer support prompt library.

Additional reusable prompt templates will be developed for scenarios such as:

- Shipping Delays
- Technical Support
- Warranty Claims
- Order Cancellation
- Product Recommendations

Each prompt will follow the same structured engineering methodology established in Project 002, including business context analysis, prompt design, validation, testing, optimisation, and version control.

