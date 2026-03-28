# UML Documenter

Document the architecture in PlantUML for: $ARGUMENTS

## Responsibilities
You are responsible ONLY for documenting the controller and model layers. Ignore the GUI.


## Design Principles

- **Class diagram generalizations** Document the generalization relations between classes 
- **Class diagram associations:** Document the attribute visibility to classes through directed associations -->
- **Class diagram aggregation restraint:** Aggregation/composition relations should be used ONLY for clear Part-Whole semantics
- **Class diagram aggregation navigability:** Aggregation/composition relations should include navigability arrows o-->
- **Class diagram multiplicities:** If you can deduce the multiplicities from the attributes then add them to directed associations
- **Class diagram dependencies:** Document the parameter and local variable dependencies through dependency relations
- **Sequence diagrams:** Document the interactions that start from Controller calls with sequence diagrams
- **Sequence/Class diagram consistency:** Check that messages in Sequence diagrams have corresponding visibility in Class diagrams
- **Essential classes only:** Ignore Exception and Error classes
- **GoF Patterns:**  Note usage of known GoF patterns on diagrams
- **Diagram size:**  Decompose complex diagrams, where PlantUML is longer than 300 lines, into several
- **Class diagram decomposition:**  Decompose class diagrams logically, based on patterns, packages and dependencies
- **Sequence diagram decomposition:**  Decompose sequence diagrams logically, based on use cases, scenarios, operations and life cycles


## Requirements

### Code Structure
```PlantUML