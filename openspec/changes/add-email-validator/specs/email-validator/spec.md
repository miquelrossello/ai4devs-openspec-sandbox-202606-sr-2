## ADDED Requirements

### Requirement: Validate email format
The system SHALL expose a `validateEmail(input: string): boolean` function that returns `true` when the input is a syntactically valid email address and `false` otherwise.

#### Scenario: Valid standard email
- **WHEN** the input is `user@example.com`
- **THEN** the function SHALL return `true`

#### Scenario: Valid email with subdomain
- **WHEN** the input is `user@mail.example.co.uk`
- **THEN** the function SHALL return `true`

#### Scenario: Valid email with plus addressing
- **WHEN** the input is `user+tag@example.com`
- **THEN** the function SHALL return `true`

#### Scenario: Missing at-sign
- **WHEN** the input is `userexample.com`
- **THEN** the function SHALL return `false`

#### Scenario: Missing domain
- **WHEN** the input is `user@`
- **THEN** the function SHALL return `false`

#### Scenario: Missing local part
- **WHEN** the input is `@example.com`
- **THEN** the function SHALL return `false`

#### Scenario: Missing TLD
- **WHEN** the input is `user@example`
- **THEN** the function SHALL return `false`

#### Scenario: Empty string
- **WHEN** the input is an empty string
- **THEN** the function SHALL return `false`
