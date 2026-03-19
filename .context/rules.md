# Rules

Non-negotiable standards for this project. These override the AI's general knowledge.

## Code

- Write self-explanatory code; comments explain the "why", never the "what"
- Apply DRY rigorously — extract shared logic into reusable functions
- Prefer pure/native solutions before external dependencies
- Every function must handle errors explicitly — no silent failures

## Architecture

<!-- Define your project's architectural patterns -->
<!-- Examples: MVC, Clean Architecture, Microservices, Monolith -->

-

## Naming

<!-- Define naming rules for the project -->
<!-- Examples: camelCase for JS, snake_case for Python, BEM for CSS -->

-

## Error Handling

- Never expose internal details in user-facing error messages
- Log errors with context: timestamp, origin, input that caused it
- Validate all external inputs at system boundaries

## Security

- Never hardcode secrets, tokens, or credentials
- Sanitize all user inputs before processing
- Use parameterized queries for database operations
- Apply the principle of least privilege for all access controls

## Tests

<!-- Define the project's testing strategy -->
<!-- Examples: mandatory unit tests, e2e per feature, minimum coverage -->

-

## Directory Structure

<!-- Define the project's folder organization -->
<!-- Examples: src/components, src/services, src/utils -->

-

## Documentation

- Self-explanatory code minimizes the need for comments
- Document the "why", not the "how"
- Keep README up to date with setup instructions

## Versioning

- Follow Semantic Versioning: MAJOR.MINOR.PATCH
- Descriptive commits: `type(scope): description`
- Types: feat, fix, refactor, docs, test, chore
