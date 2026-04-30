# UIAgent

A structured AI agent pipeline for **end-to-end UI feature implementation** — from design discovery to validated, production-ready code. Built as a set of VS Code Copilot Chat custom agent prompts that orchestrate four sequential phases with human-in-the-loop approval gates.

## Overview

UIAgent provides a deterministic, repeatable workflow for translating Figma designs and Jira tickets into fully implemented, tested Angular components. Instead of ad-hoc AI code generation, it enforces a phased pipeline where each stage produces auditable artifacts before progressing.

```
┌─────────────┐     ┌──────────────┐     ┌────────────────┐     ┌─────────────┐
│  Discovery   │ ──▸ │ Architecture │ ──▸ │ Implementation │ ──▸ │ Validation  │
│  (Phase 1)   │     │  (Phase 2)   │     │   (Phase 3)    │     │  (Phase 4)  │
└─────────────┘     └──────────────┘     └────────────────┘     └─────────────┘
   Figma + Jira        HLD + LLD          Angular Code          Tests + Report
```

**Key Principle:** No code is written until designs are approved. No phase proceeds without explicit user sign-off.

## Features

- **4-Phase Pipeline** — Discovery → Architecture → Implementation → Validation, each with blocking approval gates
- **Design-First Workflow** — Extracts every screen, variant, and interaction from Figma prototypes before writing a single line of code
- **Architecture Enforcement** — Generates High-Level Design (HLD) and Low-Level Design (LLD) documents following Clean Architecture and SOLID principles
- **Pixel-Perfect Implementation** — Translates approved designs into Angular components with strict adherence to design tokens, states, and accessibility
- **Automated Validation** — 7-phase QA covering structural, visual, functional, accessibility, performance, unit tests, and regression checks
- **Resume Support** — Detects existing artifacts and offers to resume from the last completed phase
- **Auditable Artifacts** — Every phase produces markdown documents and PDFs that serve as the source of truth

## Pipeline Phases

### Phase 1: Discovery (`1-discovery-prompt.md`)

Gathers and synthesizes all inputs needed before architecture begins.

| Section | What It Does |
|---------|-------------|
| **Design Extraction** | Opens Figma prototype, captures pixel-perfect PNG screenshots of every screen/variant, generates a screen inventory HTML/PDF with embedded images |
| **Ticket Extraction** | Fetches Jira ticket details — acceptance criteria, linked tickets, epic context, API specs |
| **Codebase Analysis** | Scans existing project for reusable components, services, patterns, and technical constraints |
| **Gap Analysis** | Cross-references designs against acceptance criteria to identify missing screens or scope creep |

**Output:** `ai-productivity/{TICKET_KEY}/discovery.md` + approved screen inventory PDF

**Blocking Gates:**
- PDF Quality Verification — user must confirm all images render correctly
- Final Design Approval — user must explicitly approve the screen inventory before any code is planned

### Phase 2: Architecture (`2-architecture-prompt.md`)

Designs the technical blueprint based on discovery findings.

| Deliverable | Contents |
|-------------|----------|
| **High-Level Design (HLD)** | Feature overview, component architecture diagram (Mermaid), module structure, data flow sequence diagrams, reuse map, layered architecture view |
| **Low-Level Design (LLD)** | Component specifications (inputs/outputs/lifecycle), service design (interfaces/methods/state), interface/model definitions, reactive data flow, folder structure, styling architecture, routing |

**Enforced Rules:** HLD-01 through HLD-05 (Clean Architecture), LLD-01 through LLD-06 (SOLID at class level)

**Output:** `high-level-design.md` + `low-level-design.md`

### Phase 3: Implementation (`3-implementation-prompt.md`)

Writes production-ready Angular code strictly following the approved architecture.

| Step | Description |
|------|-------------|
| Input Reconciliation | Cross-references discovery doc, screen inventory PDF, design images, HLD, and LLD — resolves conflicts before coding |
| Folder Structure | Creates directories per LLD section 2.6 |
| Interfaces / Models | Defines TypeScript types per LLD section 2.3 |
| Services | Implements services with interface-first design, private encapsulated state, reactive observables |
| Presentational Components | Bottom-up leaf components — `standalone: true`, `OnPush`, all visual states (default/hover/active/disabled/loading/error/empty) |
| Container Components | Top-down orchestrators — service injection, reactive subscriptions with `takeUntil` cleanup, loading skeletons |
| Integration & UX | Wires components into the app, implements all design interactions, hover states, animations, responsive breakpoints |

**Enforced Rules:** SOLID principles, OOP design patterns, Angular-specific rules (ANG-01 through ANG-08), BEM styling, WCAG accessibility, zero `any` types

### Phase 4: Validation (`4-validation-prompt.md`)

Systematically verifies the implementation against all requirements.

| Validation Phase | What It Checks |
|-----------------|----------------|
| **Structural** | Folder structure matches LLD, container/presentational split enforced, no circular dependencies, HLD/LLD rule compliance |
| **Visual** | Design-to-implementation comparison table per screen, design token verification, all interactive states exist |
| **Functional** | Acceptance criteria pass/fail table, navigation flow trace, data flow and error handling |
| **Accessibility** | ARIA audit, keyboard navigation (tab order, focus trap, escape), screen reader support |
| **Performance** | Rendering efficiency, bundle impact, memory leak checks (subscription cleanup) |
| **Unit Tests** | Component tests, service tests, integration tests — co-located with source |
| **Regression** | Existing test suite passes, manual smoke test checklist, zero console errors |

**Output:** `validation-report.md` with sign-off recommendation (Pass / Pass with conditions / Fail)

## Repository Structure

```
UIAgent/
├── 0-feature-orchestrator.md    # Main pipeline coordinator — runs all 4 phases sequentially
├── 1-discovery-prompt.md        # Phase 1: Design + ticket + codebase analysis
├── 2-architecture-prompt.md     # Phase 2: HLD and LLD generation
├── 3-implementation-prompt.md   # Phase 3: Angular code generation
├── 4-validation-prompt.md       # Phase 4: QA validation and testing
└── README.md
```

## Setup

### Prerequisites

- [VS Code](https://code.visualstudio.com/) with [GitHub Copilot Chat](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat) extension
- An Angular project as the target workspace
- (Optional) [Figma MCP](https://github.com/nicepkg/figma-mcp) configured for design extraction
- (Optional) [Atlassian MCP](https://github.com/nicepkg/atlassian-mcp) configured for Jira ticket fetching

### Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/ManojJadhav0702/UIAgent.git
   ```

2. Copy the prompt files into your Angular project's prompts directory:
   ```bash
   cp UIAgent/*.md <your-project>/ai-productivity/prompts/
   ```

   Or place them in your VS Code workspace's `.github/prompts/` folder for automatic agent registration.

3. Ensure the prompt files are recognized by Copilot Chat as custom agents (files with YAML frontmatter containing `name`, `description`, and `model` fields).

## Usage

### Starting the Pipeline

1. Open your Angular project in VS Code
2. Open Copilot Chat and invoke the orchestrator agent:
   ```
   @feature-orchestrator Implement feature PROJ-1234 with design: https://figma.com/design/...
   ```
3. The orchestrator will:
   - Confirm the execution plan
   - Run Phase 1 (Discovery) and wait for your approval
   - Run Phase 2 (Architecture) and wait for your approval
   - Run Phase 3 (Implementation) and wait for your approval
   - Run Phase 4 (Validation) and present the final report

### Running Individual Phases

You can also invoke each agent independently:

```
@feature-discovery-agent      # Run only Phase 1
@feature-architecture-agent   # Run only Phase 2
@feature-implementation-agent # Run only Phase 3
@feature-validation-agent     # Run only Phase 4
```

### Resuming an Interrupted Pipeline

If a pipeline is interrupted, re-invoke the orchestrator with the same ticket key. It will detect existing artifacts and offer to resume from the last completed phase.

## Generated Artifacts

All outputs are saved under `ai-productivity/{TICKET_KEY}/`:

```
ai-productivity/PROJ-1234/
├── screenshots/              # Pixel-perfect PNGs from Figma
│   ├── S01-default-view.png
│   ├── S02-menu-open.png
│   └── ...
├── screen-inventory.html     # Interactive screen inventory with embedded images
├── screen-inventory.pdf      # Approved design reference (PDF)
├── discovery.md              # Phase 1 output — requirements, tokens, gap analysis
├── high-level-design.md      # Phase 2 output — component tree, data flow, reuse map
├── low-level-design.md       # Phase 2 output — specs, interfaces, folder structure
└── validation-report.md      # Phase 4 output — QA results, sign-off recommendation
```

## AI Models

| Agent | Model | Rationale |
|-------|-------|-----------|
| Feature Orchestrator | Sonnet | Coordination logic, lightweight |
| Discovery Agent | Claude Opus 4.6 | Complex design analysis and cross-referencing |
| Architecture Agent | Claude Opus 4.6 | Architectural decision-making, Mermaid diagrams |
| Implementation Agent | Claude Opus 4.6 | Production-grade Angular code generation |
| Validation Agent | Sonnet | Systematic checklist-based verification |

## Quality Standards Enforced

### Clean Architecture (HLD Rules)
- Strict layer dependency order (Entities → Use Cases → Interface Adapters → Frameworks)
- Framework-agnostic domain layer
- Dependency inversion at every boundary

### SOLID Principles (LLD Rules)
- Single Responsibility per class/component
- Open/Closed via DI tokens and strategy patterns
- Liskov Substitution for component/service inheritance
- Interface Segregation — no client depends on unused methods
- Dependency Inversion — abstractions over concrete implementations

### Angular-Specific Rules
- Container/Presentational component split (non-negotiable)
- Standalone components with explicit imports
- `OnPush` change detection for presentational components
- `takeUntil` subscription cleanup pattern
- Interface-first service design with private `BehaviorSubject` state

### Code Quality
- Zero `any` types in public APIs
- BEM naming for SCSS, design token references only (no hardcoded hex)
- WCAG accessibility (ARIA labels, keyboard navigation, focus management)
- All interactive states implemented (hover, active, disabled, loading, error, empty)

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b improve-discovery-prompt`)
3. Commit your changes (`git commit -m 'Enhance design token extraction in discovery phase'`)
4. Push to the branch (`git push origin improve-discovery-prompt`)
5. Open a Pull Request

## License

This project is open source. See the repository for license details.

## Author

**Manoj Jadhav** — [@ManojJadhav0702](https://github.com/ManojJadhav0702)
