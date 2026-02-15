# Domain-Driven Design Knowledge Base

This directory contains domain models discovered during feature brainstorming sessions using Domain-Driven Design (DDD) practices.

## Directory Structure

```
knowledge/ddd/
├── README.md                 # This file
├── domain-map.md             # Overview of all contexts and relationships
├── ubiquitous-language.md    # Domain terminology and definitions
├── contexts/                 # Bounded context documentation
│   ├── _template.md          # Template for new contexts
│   └── [context-name].md     # Individual context files
└── aggregates/               # Aggregate documentation
    ├── _template.md          # Template for new aggregates
    └── [aggregate-name].md   # Individual aggregate files
```

## What is This?

During feature brainstorming sessions, the **Feature Brainstorm Agent** collaborates with you (the Product Owner) to understand your domain deeply. This directory captures that knowledge in a structured way.

### Key Concepts

**Bounded Context**: A specific responsibility area with its own language and rules. Different teams might use the same word to mean different things - that's a context boundary.

**Aggregate**: A cluster of domain objects treated as a single unit. Think of it as a consistency boundary - things inside change together.

**Ubiquitous Language**: The shared vocabulary between domain experts and developers. Precise definitions prevent misunderstandings.

**Domain Events**: Significant things that happen in the domain that other parts might care about.

## How It's Created

1. **Discovery Session**: The Feature Brainstorm Agent asks questions to understand your domain
2. **Context Identification**: Boundaries between different parts of the business are identified
3. **Aggregate Discovery**: Key business entities and their rules are defined
4. **Documentation**: Everything is captured in these files
5. **Feature Extraction**: Use cases become feature files in `features/`

## How to Use

### For Domain Experts (Product Owners)
- Review the ubiquitous language to ensure terms are correct
- Verify business rules match reality
- Check that aggregates represent real business concepts
- Use this to onboard new team members

### For Developers
- Reference aggregates when implementing features
- Understand context boundaries to avoid coupling
- Use events for integration between contexts
- Maintain consistency within aggregate boundaries

### For Future Sessions
- Pick up where previous sessions left off
- Add new contexts as the business grows
- Refine aggregates as understanding deepens
- Track evolution in the domain-map.md

## File Formats

### Feature Files
Located in `features/`, using readable-code format:

```
Feature: [Name]

Scenario: [Description]
  Given [precondition]
  When [action]
  Then [outcome]
```

### Context Files
Located in `knowledge/ddd/contexts/`, documenting a bounded context.

### Aggregate Files
Located in `knowledge/ddd/aggregates/`, documenting a specific aggregate.

## Maintenance

These files are:
- **Created** by the Feature Brainstorm Agent during sessions
- **Reviewed** by the Product Owner for accuracy
- **Updated** as the domain understanding evolves
- **Version controlled** with the codebase

## Getting Started

Run a feature brainstorming session:

```
@brainstorm/feature-brainstorm
```

Or start with:

```
"Let's brainstorm features for [your domain]"
```

The agent will guide you through the discovery process.

## Templates

Use the `_template.md` files in `contexts/` and `aggregates/` directories to create new documentation.

---

*Maintained by the Feature Brainstorm Agent. Last updated: [Date]*
