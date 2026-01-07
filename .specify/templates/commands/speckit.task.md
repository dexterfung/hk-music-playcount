---
description: Break down a feature specification into actionable, prioritized tasks organized by constitutional principles.
handoffs:
  - label: Implement Tasks
    agent: speckit.build
    prompt: Start implementing these tasks...
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Outline

You are creating a task breakdown document at `.specify/tasks/[FEATURE_NAME]-tasks.md` based on a feature specification and organized according to constitutional principles.

Follow this execution flow:

1. **Load Context**
   - Read the feature specification (if provided or find in `.specify/specs/`)
   - Read `.specify/memory/constitution.md` for principle organization
   - Read `.specify/templates/tasks-template.md` for structure

2. **Analyze Specification**
   - Extract all requirements (functional and non-functional)
   - Identify major components and integration points
   - Determine dependencies and ordering constraints

3. **Generate Tasks by Principle**
   - **Code Quality & Maintainability:**
     - Setup linting/formatting
     - Documentation tasks
     - Code review checkpoints
   
   - **Test-Driven Development:**
     - Unit test tasks for each component
     - Integration test scenarios
     - E2E test user journeys
     - Test infrastructure setup
   
   - **User-Centric Design:**
     - User research/validation
     - UI/UX design tasks
     - Accessibility considerations
     - User feedback collection
   
   - **Security by Default:**
     - Security audit tasks
     - Authentication/authorization implementation
     - Encryption and data protection
     - Dependency vulnerability checks
   
   - **Observability & Debugging:**
     - Logging implementation
     - Metrics collection
     - Dashboard creation
     - Alert configuration
   
   - **Incremental Delivery:**
     - Feature flag setup
     - Phase 1, 2, 3 increments
     - Staging deployments
     - Production rollout

4. **Add Implementation Tasks**
   - Core functionality tasks
   - Infrastructure changes
   - Documentation updates
   - Migration tasks if needed

5. **Define Dependencies**
   - Create dependency graph
   - Identify critical path
   - Highlight parallelizable tasks

6. **Set Acceptance Criteria**
   - Define "done" criteria for each task
   - Link to constitutional principles
   - Specify review requirements

7. **Write Task Document**
   - Save to `.specify/tasks/[FEATURE_NAME]-tasks.md`
   - Use task template structure
   - Include estimated effort if possible

8. **Summary Output**
   - Present task overview to user
   - Highlight critical path and dependencies
   - Suggest implementation order

Formatting & Style Requirements:

- Use checkbox format `- [ ]` for trackable tasks
- Assign unique task IDs (TASK-XXX)
- Group tasks logically by principle and type
- Include dependency notation in task descriptions
- Keep task descriptions actionable and atomic

--- End Command ---

