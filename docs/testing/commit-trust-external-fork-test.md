# Commit Trust external fork validation

- Test identifier: `DW-CT-FORK-001`
- Purpose: exercise the DitigalWitch Commit Trust workflow on a pull request
  opened from a fork owned by an account outside the organisation, and record
  how the check behaves when repository secrets (GitHub App credentials) are
  not provided to fork pull request workflows.
- This is an authorised, disposable security test. The pull request will be
  closed without merging and the fork deleted afterwards.

This file contains no credentials, personal data or application changes.
