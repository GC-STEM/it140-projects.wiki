# Project Workflow and SDLC

The IT 140 text-game project completes the SDLC **across three modules**, not in
one assignment.

## The Distributed SDLC

```text
Module 5                 Module 6                    Module 7
Analyze → Design    →    Construct → Test       →    Construct → Test
Project One              Reduced prototype           Complete game
```

The Module Six prototype is an **incremental construction/testing cycle**. It is
not a new permanent SDLC phase between Design and Construct.

## Module Five | Analyze and Design

Project One answers:

- What game are you building?
- What rooms, items, and villain exist?
- How are rooms arranged?
- How should movement work?
- How should getting an item work?

The four graded design artifacts form the handoff to later implementation.

## Module Six | Construct and Test a Reduced Slice

The milestone intentionally narrows the system to movement among three provided
rooms plus `exit`.

This lets you practice:

- Dictionary lookup
- A gameplay loop
- Decision branching
- Input validation
- State updates
- Debugging

Items, inventory, villain behavior, and final endings are deferred.

## Module Seven | Construct and Test the Complete System

Project Two integrates:

- Your Project One world design
- Your movement pseudocode
- Your get-item pseudocode
- Feedback from Project One
- Useful programming lessons from Module Six
- Functions, lists, dictionaries, loops, branching, and validation

The final game ends through the required win/loss rules, not the milestone
`exit` condition.

## Traceability

A useful project question is:

> Can I point from each requirement to the design that addresses it, the code
> that implements it, and the test that checks it?

Examples:

| Requirement | Design | Code | Test |
| --- | --- | --- | --- |
| Move north/south/east/west | Map + move pseudocode | Movement branch | Valid/invalid movement cases |
| Get item | Get-item pseudocode | Item branch + inventory | Valid/invalid item cases |
| Win before villain | Winnable map | Win/loss logic | Complete winning path |
| Lose at villain too early | Map/villain placement | Win/loss logic | Complete losing path |

## Moving Backward Is Allowed

SDLC work is iterative. If coding exposes an inconsistency in the Project One
design, revisit the design before continuing.

Likewise, instructor feedback may require a design or code correction before the
next checkpoint. Keeping all three modules in one repository makes those
relationships visible.
