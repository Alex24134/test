# Authentication review workspace

This repository package is a starter workspace for reviewing an application's authentication and authorization implementation.

## Current status

**Application source code has not been provided yet.** This package does not contain a working application, login system, API, or authentication implementation. It contains documentation and safe configuration templates only.

## What to add for a real review

Add the relevant source files from your application, for example:
- Login, registration, logout, and password-reset handlers
- API route definitions and authentication middleware
- Session or JWT creation, validation, refresh, and revocation logic
- User and role/permission models
- Dependency manifests such as `package.json`, `requirements.txt`, or `composer.json`
- Authentication and authorization tests

Do not upload real credentials, production environment files, private keys, access tokens, database dumps, or personal user data.

## Review checklist

Once source code is added, review:
1. Password hashing and verification
2. Login and registration validation
3. Session cookie settings or JWT lifecycle
4. Refresh-token rotation and revocation, if applicable
5. Authorization checks on every protected route
6. Role and permission enforcement
7. Rate limiting and brute-force protection
8. Secret management, logging, and error handling
9. Security tests and dependency risks

See `AUTH_REVIEW.md` for the review template.
