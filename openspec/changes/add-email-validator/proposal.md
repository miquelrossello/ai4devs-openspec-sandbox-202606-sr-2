## Why

There is no shared utility for email validation in this codebase, leading to inconsistent or ad-hoc validation logic scattered across features. A single, well-tested function ensures consistent email validation everywhere it is needed.

## What Changes

- Add a new `validateEmail(input: string): boolean` TypeScript function
- Export it from a shared utilities module

## Capabilities

### New Capabilities

- `email-validator`: Validates whether a given string is a valid email address using a standard regex pattern

### Modified Capabilities

## Impact

- New file added to the shared utilities layer
- No existing code modified
- No external dependencies introduced
