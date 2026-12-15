# Readability review

Run before you report code done. A separate reviewer gets the diff and this list, nothing else. Leave your own decisions and "already decided" notes out of the brief: they anchor the reviewer on your view, and the user then finds the misses one round at a time.

Done means: every changed function and type checked against every item, and each finding reported as `file:line`, the item, and the fix.

## Names

- A constructor is named after the type it builds, in the language's constructor convention, and returns that type. A function named like a constructor always builds a fresh value.
- A name says what the value is, including its type role: `primaryPlacement` for a placement, not `primary`.
- One name per concept across production code, tests, and config. The same thing keeps the same word everywhere.

## Shape

- An optional setting is a plain value with a meaningful empty state (an empty replica URL means off). Callers read it without a null check.
- A condition reads as a name: a boolean field or a method (`placement.onReplica`). Comparing two fields by identity (`a.connection != b.connection`) hides the meaning.
- A constructor builds each value once. A selector picks between stored values and builds nothing.
- A repeated predicate calls the existing helper in the same module (`isDeactivated(account)`).
- A function that sets something up reads top to bottom: early return for the default case, then the special case without nesting.

## Order

- Declarations follow [File structure](../SKILL.md#file-structure): types, constructors, methods. Within methods: caller above callee, then public before private, then newer toward the bottom.

## Tests and config

- Tests turn a feature on with the same switch production uses (the same environment variable or setting). A test-only flag is a second switch that can drift.
- A test-wide option change touches every test. Scope it to the case or fixture the change needs.
- Before adding config, copy the convention of sibling projects that already use the same thing.

## Tools

- Output of tools the user named (formatter, linter autofix, modernizer, import sorter) is present in every changed file, and absent from files the diff does not otherwise touch.
