# Library Management System

## Eiffel
- Compiler: `ec` (EiffelStudio command-line compiler)
- Compile: `ec -batch -config project.ecf -melt`
- Run: `./EIFGENs/<target>/W_code/<target>`
- Contracts are always checked in melt mode
- Never use `-finalize` without `-keep` (discards assertions)

## Contract rules
- NEVER modify, remove, or weaken any `require`, `ensure`, 
  or `invariant` clause
- If a contract violation occurs, fix the implementation
- If a contract seems wrong, stop and ask — do not change it
- Contracts are developer-specified invariants, not suggestions