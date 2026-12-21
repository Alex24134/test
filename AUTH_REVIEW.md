# Authentication and authorization review template

This is a checklist, not a description of implemented behavior. No application source has been reviewed yet.

## 1. Application overview
- Framework/runtime:
- Backend entry point:
- Frontend entry point:
- API base path:

## 2. Authentication flow
Document the actual sequence after source code is supplied:
1. User submits credentials.
2. Server validates the request.
3. Server verifies the password hash or external identity.
4. Server creates a session or issues tokens.
5. Client stores credentials using the observed mechanism.
6. Protected requests are authenticated.
7. Logout, expiry, refresh, and revocation are handled.

## 3. Components to locate
- Registration and login handlers
- Password hashing library and parameters
- Session/JWT middleware
- Cookie configuration
- Refresh-token endpoint and storage
- User model and role/permission checks
- Password reset and email verification
- Rate limiting and abuse protection

## 4. Security findings
For each finding record:
- File and line
- Severity
- Evidence
- Impact
- Recommended fix
- Verification/test

## 5. Important
Do not infer implementation details from this template. Confirm every conclusion against the real source code.
