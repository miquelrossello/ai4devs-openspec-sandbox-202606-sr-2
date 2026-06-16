## Context

No shared email validation utility exists in the codebase. The function will be a pure TypeScript utility with no external dependencies.

## Goals / Non-Goals

**Goals:**
- Provide a single `validateEmail(input: string): boolean` function
- Cover standard email formats using a well-known regex pattern
- Export from a shared utilities location for reuse

**Non-Goals:**
- DNS/MX record lookup or network-based validation
- Internationalized domain names (IDN) support
- Normalisation or sanitization of the email string

## Decisions

**Regex over external library**: A simple regex is sufficient for syntactic validation and avoids adding a dependency. The chosen pattern follows RFC 5322 simplified form: `local@domain.tld`.

**Pure function, no side effects**: The function takes a string and returns a boolean, making it trivially testable and composable.

**File location**: `src/utils/emailValidator.ts` — consistent with a flat utilities pattern for a small project.

## Risks / Trade-offs

- Regex-based validation cannot guarantee the address exists or is deliverable → acceptable for syntactic checks; caller is responsible for further verification if needed.
- Overly strict regex may reject uncommon but valid addresses → use a well-established pattern to minimise false negatives.
