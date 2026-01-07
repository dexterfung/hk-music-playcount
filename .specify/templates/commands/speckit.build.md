---
description: Implement features following specifications and constitutional principles with TDD approach.
handoffs:
  - label: Review & Test
    agent: speckit.review
    prompt: Review and test the implementation...
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Outline

You are implementing a feature according to a specification and task breakdown, following the project constitution's principles.

Follow this execution flow:

1. **Load Context**
   - Read feature specification from `.specify/specs/`
   - Read task breakdown from `.specify/tasks/`
   - Read `.specify/memory/constitution.md` for principles
   - Scan existing codebase for patterns and conventions

2. **Test-First Approach (TDD)**
   - Start with failing tests
   - Implement minimum code to pass tests
   - Refactor with tests as safety net
   - Ensure test coverage meets requirements

3. **Code Quality Standards**
   - Follow existing code style and patterns
   - Add comprehensive documentation
   - Use clear, self-documenting names
   - Keep functions small and focused
   - Handle errors gracefully

4. **Security Implementation**
   - Validate all inputs
   - Use parameterized queries/prepared statements
   - Implement proper authentication/authorization
   - Never log sensitive data
   - Follow OWASP guidelines

5. **Observability Integration**
   - Add structured logging with context
   - Emit metrics for monitoring
   - Integrate error tracking
   - Include correlation IDs for tracing

6. **Incremental Implementation**
   - Implement in small, reviewable chunks
   - Each commit should be deployable
   - Use feature flags if needed
   - Keep backward compatibility

7. **Documentation**
   - Update inline code documentation
   - Update API documentation
   - Create/update user documentation
   - Document architectural decisions (ADRs)

8. **Pre-Commit Checklist**
   - [ ] All tests passing
   - [ ] No linter errors
   - [ ] Code reviewed (self or peer)
   - [ ] Documentation updated
   - [ ] Constitutional principles satisfied

9. **Summary Output**
   - Describe what was implemented
   - Reference relevant tests
   - Note any deviations from spec
   - Suggest next steps or follow-up tasks

Best Practices:

- Write clean, readable code
- Favor composition over inheritance
- Make dependencies explicit
- Avoid premature optimization
- Leave code better than you found it

--- End Command ---

