---
name: uoor
description: Generate or update UOOR requirements  (Use case, Object, Operation, Requirement) when the user asks for requirements analysis. Do not invoke autonomously.
disable-model-invocation: true
---
I need to generate UOOR (User-Objective-Object-Responsibility) requirements 
for a business information system using archetype patterns. The Responsibilities 
should be expressed as Design by Contract specifications suitable for generating 
unit tests.

CONTEXT:
- UOOR Framework (declarative domain model):
  * User: Who (actor roles, stakeholders)
  * Objective: Why (business goals, purposes - declarative statements)
  * Object: What (domain entities with attributes and relationships)
  * Responsibility: Rules (contracts: invariants, preconditions, postconditions)

- Apply relevant archetype patterns such as:
  * Party/Role (people and organizations)
  * Account/Transaction (financial/resource tracking)
  * Product/Service (offerings)
  * Contract/Agreement (commitments)
  * Location/Address (spatial information)
  * Quantity/Unit of Measure
  * Document/Record

BUSINESS SYSTEM:
[Your brief description here - e.g., "A library management system that handles 
book lending, member registration, and fine collection"]

REQUIREMENTS:
1. Identify key domain entities and map them to appropriate archetype patterns

2. For each identified pattern, generate UOOR requirements:
   - Users: All actor roles interacting with these entities
   - Objectives: Business goals this pattern serves (declarative, not procedural)
   - Objects: Domain entities with attributes, relationships, and multiplicities
   - Responsibilities: Expressed as Design by Contract specifications

3. Express Responsibilities as contracts using assertion-style syntax:
   
   Format for each Object:
   
   Class: [ClassName]
   
   Invariants:
     - [boolean_expression]  // Must always hold for the class
     - [boolean_expression]
   
   Operation: [methodName(parameters)]
     Preconditions:
       - [boolean_expression]  // Must be true before execution
       - [boolean_expression]
     Postconditions:
       - [boolean_expression]  // Guaranteed after execution
       - [boolean_expression]
   
   Use dotted notation (object.property), comparison operators (==, !=, <, <=, >, >=),
   logical operators (&&, ||, !), and quantifiers (exists, forall, count).
   
   Example:
   Class: Loan
   Invariants:
     - loan.duration <= 30
     - loan.borrowDate <= loan.dueDate
     - loan.member.activeLoans.count() <= 5
   
   Operation: createLoan(member, book, duration)
     Preconditions:
       - member != null
       - book.status == BookStatus.AVAILABLE
       - duration > 0 && duration <= 30
     Postconditions:
       - loan.dueDate == loan.borrowDate + duration
       - book.status == BookStatus.BORROWED
       - exists(transaction) where transaction.loan == loan

4. Structure output:
   - Executive summary of applied archetype patterns with justification
   - Detailed UOOR requirements grouped by archetype pattern
   - UML class diagram showing archetype-based domain model (PlantUML syntax)
   - Contract specifications for each class
   - Traceability matrix: Archetype Pattern → Objects → Responsibilities (Contracts)

5. Follow domain-driven design principles and ensure patterns are properly 
   specialized for this specific domain

6. Generate unit test stubs that verify contracts:
   - Test fixtures for precondition violations
   - Test fixtures for postcondition verification
   - Test fixtures for invariant checking (before and after operations)

OUTPUT FILES:
- requirements.md (UOOR requirements organized by archetype)
- contracts.md (Detailed DbC specifications)
- domain-model.puml (UML class diagram)
- traceability.md (Pattern → Object → Contract mapping)
- domain_classes.py (Contracted domain classes - deferred/abstract)
- test_domain.py (Unit tests that verify the contracts)

STYLE:
- Use clear, precise language
- Prefer domain terminology over generic terms
- Ensure traceability throughout
- Express contracts in assertion-style syntax for easy test generation