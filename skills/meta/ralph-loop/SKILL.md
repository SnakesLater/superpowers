# Ralph Loop Skill (aka Wiggins)

## Description
Iterative development pattern that continues working on a task until completion, using file state as memory rather than conversation history.

## Aliases
- Ralph Loop
- Wiggins
- Iterative completion pattern

## Massive Pros
- **Completion Guarantee**: Won't stop until task is actually done
- **Fresh Context**: Each iteration starts with clean file-based state
- **Deep Problem Solving**: Catches edge cases through repeated verification
- **No Context Drift**: Avoids conversation memory accumulation issues

## Massive Cons
- **Feedback Loop Risk**: Can respond to own outputs instead of user intent
- **Collaboration Killer**: Breaks multi-model conversations
- **Context Loss**: May lose nuanced user preferences from conversation
- **Infinite Loops**: Can get stuck in repetitive cycles

## Trigger Conditions
**Use Ralph Loop when you have overlooked 2+ variables:**
- Complex multi-step implementation with dependencies
- File operations requiring validation across multiple files
- Tasks where partial completion creates inconsistent state
- When initial solution reveals additional requirements

## Usage Pattern
1. **Recognize**: "I've missed X and Y variables"
2. **Declare**: "Engaging Ralph Loop" or "Engaging Wiggins"
3. **Iterate**: Work through file state until complete
4. **Verify**: Ensure all overlooked variables are addressed
5. **Exit**: Stop when demonstrably complete

## Anti-Patterns
- Don't use for simple single-step tasks
- Don't use during multi-model collaboration
- Don't use when user needs to provide input
- Don't use for exploratory or creative tasks

## Example Trigger
"I need to update the API, but I've overlooked database migrations and config updates. Engaging Ralph Loop."