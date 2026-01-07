---
description: Create a detailed feature specification aligned with project constitution and principles.
handoffs:
  - label: Break Down Tasks
    agent: speckit.task
    prompt: Break this specification into actionable tasks...
  - label: Implement Feature
    agent: speckit.build
    prompt: Implement this specification...
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Outline

You are creating or updating a feature specification at `.specify/specs/[FEATURE_NAME]-spec.md` based on the spec template and aligned with the project constitution.

Follow this execution flow:

1. **Understand the Feature Request**
   - Parse user input to extract the core feature request
   - Identify the problem being solved and the user need
   - Clarify ambiguities by asking questions if needed

2. **Load Constitution & Template**
   - Read `.specify/memory/constitution.md` to understand project principles
   - Read `.specify/templates/spec-template.md` for the specification structure
   - Ensure the spec will address all constitutional principles

3. **Research Existing Context**
   - Search codebase for related features or components
   - Identify existing patterns, conventions, and APIs to follow
   - Check for dependencies or integration points

4. **Draft Specification**
   - Fill in the spec template with concrete details
   - Map requirements to constitutional principles explicitly
   - Define success criteria that are measurable and testable
   - Include architecture diagrams, API designs, and data models
   - Specify testing strategy covering unit, integration, and E2E tests
   - Define monitoring, observability, and rollback plans

5. **Constitutional Alignment**
   - Verify each principle is addressed:
     - Code Quality: Documentation, style, maintainability approach
     - Testing: Comprehensive test coverage plan
     - User-Centric: User stories, UX considerations
     - Security: Security considerations and controls
     - Observability: Logging, metrics, alerts
     - Incremental: Phased rollout plan

6. **Write Specification**
   - Save to `.specify/specs/[FEATURE_NAME]-spec.md`
   - Use kebab-case for filename
   - Ensure all template sections are filled with concrete content

7. **Summary Output**
   - Present key sections to user for validation
   - Highlight any risks or open questions
   - Suggest next steps (task breakdown or implementation)

Formatting & Style Requirements:

- Use clear, declarative language
- Requirements MUST use RFC 2119 keywords (MUST, SHOULD, MAY)
- Include diagrams using Mermaid syntax where helpful
- Keep sections concise but comprehensive
- Link to external documentation where appropriate

--- End Command ---

