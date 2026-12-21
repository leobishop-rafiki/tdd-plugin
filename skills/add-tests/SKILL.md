---
name: add-tests
description: Adds a set of agreed tests for a secified callable.
---

# Add TDD Tests

## Definitions

- Callable: Any invocable code unit—such as a function, method, procedure, closure, lambda, or constructor—that may accept arguments, perform behavior or side effects, and may produce a result.
  - Use language specific terminology when communicating with a user.

## Purpose

Generate a set of already agreed tests for a secified callable. 
This skill doesn't determine what tests are required, it only implements the agreed set of tests.
Implements the test scafolds, test cases, helper functions, etc...
Always follows all availble local guidance on testing standards in `AGENTS.MD`, `CLAUDE.MD`, existing rules, etc...

## Workflow
1. **Locate/create the test file**: if it doesn't exist, create it.
2. **Read the callable signature** parameter names/types, return types, and any errors it can return.
3. **Derive input fields**, one per parameter.
4. If the callable is a method **inspect the receiver's fields** to identify additional setup fields that may be required.
  1. If the reciever has dependencies **ask the user** to clarify if these should be mocked, integrated, etc...
    - Only include mocks/setup for dependencies actually excercised by the callable, otherwise dependencies can be left unspecified, reducing bloat.
  2. If the receiver has any initialised or stateful values ask the user to clarify what values the test should seed.
    - If the value is unused by the callable it should be left unspecified.
5. **Derive expected-output fields** from the return signature. For each return value, choose exact-match or a flexible assertion based on the type:
  - Deterministic value, e.g. no timestamps, generated IDs, pointers, etc..., should be exact-matched.
  - Non-deterministic value may require a flexible assertion, following existing guidance, language or codebase standards.
6. **Confirm the test cases are implementable** against the callable's signature, any receiver fields, etc... If there is any ambiguity ask the user to clarity.
7. **Implement the requested test cases** following all local guidance on test structure, aproach, formatting, etc...
  - Add one case per distinct behaviour the user requested.
  - Do not expand scope, only implement the requested test cases.
  - Reuse existing fixtures/mocks/helpers; only add new shared fixture data if the requested cases need it.
  - Prefer extending existing helpers over inlining literals.
8. **Run the tests** and report the result.
  - If the tests have failed identify **stop** and report this to the user.
