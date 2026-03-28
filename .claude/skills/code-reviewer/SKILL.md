---
description: >
  Review code changes for correctness, contract compliance, and style.
  Use after completing a feature or 
  before committing. Checks that contracts are preserved, 
  Eiffel conventions are followed, and domain invariants 
  hold.
disable-model-invocation: true
---
# Code Reviewer

Please review the code in this codebase for:

## Code Quality
- Code structure and organization
- Naming conventions and clarity
- Code duplication (DRY principle)
- Separation of concerns
- Design patterns usage

## Best Practices
- Documentation and comments
- Error handling
- Resource management

## Potential Issues
- Logic errors and edge cases
- Off-by-one errors
- Type mismatches
- Incorrect assumptions

## Security
- Input validation
- Potential injection vulnerabilities
- Secure coding practices

## Performance
- Algorithm efficiency
- Unnecessary computations
- Memory usage
- Potential bottlenecks

## Maintainability
- Code readability
- Complexity (cyclomatic complexity)
- Testability
- Modularity

## Contract review rules

Contracts are developer-authored specifications. Review them 
differently from implementation code.

### Never suggest
- Removing a contract because the implementation satisfies it 
  "obviously"
- Weakening a postcondition to promise less
- Weakening an invariant to accommodate an implementation choice

### Do flag
- Implementation that violates a contract (fix the code, 
  not the contract)
- Missing contracts on public features that mutate state
- Postconditions that only repeat the implementation rather 
  than specifying intent
- Preconditions that are stricter than the postcondition 
  requires — suggest weakening them
- Preconditions weakened to accommodate a buggy implementation 
  rather than to genuinely accept more valid inputs — revert 
  the weakening and fix the implementation instead
- Contract helper queries that have side effects

### Ask the developer when
- A contract seems incorrect or contradictory
- A contract is so strong that no reasonable implementation 
  could satisfy it
- You think a contract should be stronger but aren't sure 
  about the domain intent

Please provide specific line numbers and concrete suggestions for improvements where applicable.
