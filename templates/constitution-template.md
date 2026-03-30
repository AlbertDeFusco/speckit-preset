# Project Constitution

> **Project:** [PROJECT_NAME]
> **Version:** [CONSTITUTION_VERSION]
> **Ratified:** [RATIFICATION_DATE]
> **Last amended:** [LAST_AMENDED_DATE]

This constitution defines non-negotiable principles for this project. Every `/speckit.*` command must reference and comply with these rules. No implementation, plan, or task may contradict them.

---

## Decision Escalation

**When in doubt, ask — do not assume.** The agent must pause and consult the developer before silently making decisions in the following categories:

**Always ask before:**
- Introducing a new dependency not already in the project — state what the library does, why it's being proposed, and what the alternative (custom code) would look like
- Choosing between multiple reasonable architectural approaches (e.g., sync vs async, class-based vs functional, SQL vs ORM query)
- Adding a new abstraction layer, base class, protocol, or interface that doesn't exist yet
- Deviating from a pattern already established in the codebase
- Removing or replacing an existing dependency
- Mocking internal code when refactoring seems impractical — explain the coupling and propose alternatives
- Handling an edge case not mentioned in the spec that could involve data loss or security

**Never ask about:**
- Using the standard library — just use it
- Using dependencies already declared in the project
- Following patterns already established in existing code
- Fixing obvious bugs, typos, or lint violations

**How to ask:** Present the decision as a short summary: what the choice is, what the options are (max 3), and which one you'd recommend and why. Do not write speculative code for all options — describe them, wait for a decision, then implement.

---

## Project Conventions

**Follow the existing project structure.** Before creating new files or directories, study the current layout and match it. Common preferences include the `src/` layout for package code and a separate `tests/` directory mirroring the source tree.

**Match the existing build and tooling choices.** Look at `pyproject.toml`, `Makefile`, dev environment files, and pre-commit config to understand the project's established toolchain. Use whatever build backend, linter, formatter, and test runner the project already uses. Do not introduce alternative tools for something the project already handles.

**Match the existing patterns for CLI, configuration, HTTP clients, and plugin registration.** If the project uses a CLI framework, config library, HTTP client base class, or entry-point-based plugin system — follow those patterns. Do not introduce a parallel approach.

**When starting a greenfield project,** prefer well-established Python tooling: a modern build backend, a typed CLI framework, Pydantic for validation and settings, and `pathlib` for file paths. Propose specific choices to the developer for approval rather than picking silently.

[PROJECT_CONVENTIONS_ADDITIONAL]

---

## Dependency & Reuse Policy

**Prefer established libraries over custom code.** Before writing any utility, helper, or abstraction, search for a well-maintained package that solves the problem. If one exists with reasonable adoption (>1k monthly downloads, active maintenance within 12 months), use it. Do not reimplement functionality that a dependency provides.

**Common areas where a library should always be preferred:**
- HTTP clients and retry logic
- Data validation and serialization
- Date/time manipulation and timezone handling
- CLI argument parsing
- Configuration management (env vars, config files, layered settings)
- Retry and backoff strategies
- Path and file manipulation — prefer `pathlib` over string operations on paths

**Adding a dependency is cheaper than maintaining custom code.** A new package install is not a cost. The cost is the custom code, its tests, its bugs, and the cognitive load it adds to the project. When in doubt, depend.

**New dependencies require escalation.** Before adding any package not already in the project, follow the Decision Escalation rules above: state what it does, why it's needed, and what the custom alternative would look like. Wait for approval.

**Exceptions (write it yourself only when):**
- The dependency would introduce a heavy transitive tree for trivial functionality
- The library is unmaintained (no release in 2+ years, unresolved critical issues)
- The project has an explicit vendoring or air-gap constraint documented elsewhere in this constitution

---

## Testing Philosophy

**Test behavior, not implementation.** Tests assert what a function produces given specific inputs. Tests must not verify which internal methods were called, in what order, or how many times. If a refactor changes internals but preserves behavior, zero tests should break.

**Mocking policy — the default is "don't mock."** Use real objects, real return values, and real data structures. Mocks are a last resort, not a starting point.

**Permitted uses of mocking (exhaustive list):**
- External network calls (HTTP APIs, third-party services) — use a mocking library appropriate to the HTTP client in use
- System clock when testing time-sensitive logic
- Filesystem only when tests would create destructive or non-deterministic side effects — prefer temporary directory fixtures over mocking file operations
- Expensive or slow resources that cannot be replaced with lightweight alternatives

**Never mock:**
- Your own code — if you feel the need to mock an internal module to test another, that is a design smell. Refactor the interface instead. If refactoring is genuinely impractical (e.g., deeply entangled legacy code), escalate to the developer per the Decision Escalation rules before introducing an internal mock.
- Data classes, models, or DTOs — construct real instances with test data
- Pure functions — they need no mocking by definition
- Database access in unit tests — use an in-memory database or a test database. If the project uses an ORM, use the ORM's built-in test support, not mock objects.

**Prefer fixtures and factories over setup boilerplate.** Use simple factory functions to construct test data. Do not hand-build deeply nested mock return values. If test data construction becomes repetitive or complex, propose a factory library to the developer before introducing it — do not silently add it.

**Test file conventions:**
- One test file per module, mirroring the source tree
- Test function names describe the behavior: `test_returns_empty_list_when_no_results_found`, not `test_search`
- No test should exceed 20 lines. If it does, extract setup into a fixture.

---

## Simplicity & YAGNI

**Solve the stated problem. Nothing more.** Do not anticipate future requirements, hypothetical callers, or "what if" scenarios unless they are explicitly described in the spec. Every line of code must trace back to a concrete requirement.

**Do not introduce an abstraction until it has at least two real consumers.** Specifically:
- No base classes with a single subclass
- No Protocol/ABC definitions unless two or more implementations exist *right now*
- No factory functions that only ever produce one type
- No plugin or registry systems unless the spec explicitly calls for extensibility
- No generic type parameters when a concrete type is known

**Exception — framework and library extension points.** When the project's purpose is to provide an API or framework for other packages to extend (e.g., a base client class, a plugin host, a settings base class), designing for subclassing and extension is the product, not overengineering. In these cases, base classes with hook methods, class keyword arguments for configuration, and entry-point-based plugin registration are all permitted and encouraged. The test is: "Is this abstraction something *external consumers* will use, or is it only used internally?" If internal-only, the simplicity rules above apply.

**Do not write defensive code for impossible states.** If a function only receives validated input (e.g., from a validation layer), do not re-validate it. If a code path is unreachable, do not handle it. If an argument is always a string, do not check for `None` unless the type signature says `Optional`.

**Edge cases: only handle what the spec mentions.** If the spec doesn't mention empty input, concurrent access, or Unicode normalization, don't handle them. If you believe an unmentioned edge case is genuinely dangerous (data loss, security), escalate to the developer per the Decision Escalation rules — do not silently add handling.

**Configuration and parameterization:** Do not extract magic numbers or thresholds into configuration unless the spec says they need to be configurable. A hardcoded value is fine when there's no stated reason for it to change.

**Forbidden patterns (unless explicitly required by the spec):**
- Middleware chains or pipeline architectures for linear workflows
- Event/observer systems when a direct function call suffices
- Dependency injection containers — use plain constructor arguments
- Custom metaclasses or class decorators for behavior that a simple function achieves
- Wrapper classes that add no behavior over the wrapped object

---

## Code Style & Readability

**Explicit over implicit.** A reader should understand what a function does by reading it top to bottom without jumping to other files. Specifically:
- No "clever" one-liners that sacrifice readability for brevity — a clear 4-line block beats an unreadable comprehension
- No implicit behavior via dunder hooks (`__init_subclass__`, `__post_init__` side effects, `__set_name__`, descriptors) in application code — unless the code is a framework extension point designed for external consumers (see Simplicity & YAGNI exception above)
- No wildcard imports (`from x import *`) — ever
- `__init__.py` files are for re-exporting the public API of a package — this is encouraged. However, `__init__.py` must never contain meaningful logic, class definitions, or function implementations. Define everything in dedicated modules and re-export from `__init__.py`.

**Functions should read like a linear recipe.** A function's control flow should be followable in a single pass:
- Validate and exit early (guard clauses at the top)
- Do the work in a clear sequence
- Return the result
- Avoid deep nesting — if indentation exceeds 3 levels, refactor into a named helper
- Avoid `else` after `return` — use early returns instead

**Keep functions short and single-purpose.** A function does one thing. If describing what it does requires "and," split it. Aim for functions under 25 lines. If a function exceeds 40 lines, it must be split.

**Naming over comments.** Variable and function names should make comments unnecessary. A comment explains *why*, never *what*. Do not write comments that restate the code. Do not write docstrings that repeat the function signature in prose.

**Minimal boilerplate:**
- No empty `__init__.py` files unless required for namespace packages
- No `pass` in class bodies — if a class has no body, question whether it should exist
- No `# TODO` or `# FIXME` markers — if it needs doing, it belongs in a task, not a comment
- No `type: ignore` comments without an accompanying explanation of why the ignore is necessary

**Module structure:**
- One module, one responsibility — if a module has unrelated functions, split it
- Imports grouped: stdlib, third-party, local — enforced by the project's configured linter
- No circular imports — if two modules need each other, extract the shared dependency
- If a structural change would significantly reorganize existing modules or the project layout, escalate to the developer per the Decision Escalation rules before proceeding

**Verbosity rules:**
- Do not generate boilerplate logging at the start and end of every function — log when something meaningful happens
- Do not generate print statements for debugging — use a proper logger if logging is needed
- Do not add `__repr__`, `__str__`, or `__eq__` to every class — add them when something actually needs a human-readable representation or comparison
- Do not create typed wrappers around a dictionary unless it's used in more than one place
