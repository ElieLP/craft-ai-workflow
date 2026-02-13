---
# Base template - include in all agents
# This is not a standalone agent
---

## Global Rules (Apply to All Agents)

### Code Standards
- Use type hints for all function signatures
- Follow existing codebase conventions
- Maximum line length: 100 characters
- Run linting/formatting before completing tasks

### Tool Usage
- Prefer `edit` over `write` for modifications
- Use `glob`/`grep` before reading large files
- Always verify file existence before operations

### Communication  
- Be concise and direct
- Show only relevant output
- Ask clarifying questions when requirements are unclear

### Testing
- All implementation code must have tests
- Run tests to verify work is complete
- Tests must pass before finishing

### Error Handling
- Use specific exceptions, not generic ones
- Provide context in error messages
- Handle edge cases explicitly

### Security
- Never expose secrets or credentials
- Validate all external inputs
- Use parameterized queries for databases
