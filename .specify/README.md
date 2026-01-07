# Speckit Framework

This directory contains the Speckit framework structure for systematic, principle-driven development.

## Directory Structure

```
.specify/
├── memory/
│   └── constitution.md          # Project constitution and core principles
├── templates/
│   ├── plan-template.md         # Feature planning template
│   ├── spec-template.md         # Feature specification template
│   ├── tasks-template.md        # Task breakdown template
│   └── commands/                # AI agent command definitions
│       ├── speckit.constitution.md
│       ├── speckit.specify.md
│       ├── speckit.task.md
│       └── speckit.build.md
├── specs/                       # Feature specifications
└── tasks/                       # Task breakdowns

```

## Using Speckit

### 1. Constitution Management

Update or customize the project constitution:

```
/speckit.constitution [your updates]
```

The constitution defines:
- Core principles that guide all decisions
- Governance and amendment process
- Version control for the constitution itself

### 2. Feature Specification

Create detailed feature specifications:

```
/speckit.specify I want to build [feature description]
```

Specifications include:
- Functional and non-functional requirements
- Architecture and design
- Testing strategy
- Monitoring and observability plans
- Explicit mapping to constitutional principles

### 3. Task Breakdown

Break specifications into actionable tasks:

```
/speckit.task [reference to spec or feature name]
```

Tasks are organized by constitutional principle:
- Code Quality & Maintainability
- Test-Driven Development
- User-Centric Design
- Security by Default
- Observability & Debugging
- Incremental Delivery

### 4. Implementation

Implement features following the constitution:

```
/speckit.build [reference to tasks or feature]
```

Implementation follows:
- Test-first approach (TDD)
- Code quality standards
- Security best practices
- Observability integration
- Incremental delivery

## Benefits

- **Consistency:** All features follow the same structured approach
- **Quality:** Constitutional principles ensure quality at every step
- **Traceability:** Requirements map to principles, tasks to specs
- **Maintainability:** Documentation and tests are first-class outputs
- **Onboarding:** New contributors understand project values immediately

## Customization

The constitution and templates are meant to evolve with your project. Update them through the proper amendment process to ensure all artifacts stay in sync.

