# Auth design

Backend-only for the MVP. Frontend login UI can wait; protect APIs first.

## Goals

- Gate access before real (or even shared synthetic) private documents matter
- Keep a learning-friendly open register without auto-granting access
- Prefer boring, reviewable auth over OAuth/SaaS complexity

## Roles

| Role | Intent |
| --- | --- |
| `admin` | Accept/reject registrations; same shared data as operators |
| `operator` | Use the product APIs after acceptance |

No multi-tenant workspace roles in MVP. All accepted users share one store ([Decisions log](Decisions-log)).

## Registration lifecycle

```
register(email, password)
  → if new email: create User status=pending
  → if existing expired (same email): reuse row, set pending again
  → if pending/accepted/rejected: reject or no-op per API rules (do not create duplicates)

admin accept → status=accepted (login allowed)
admin reject → status=rejected (login denied)

pending > 48h → status=expired (KEEP row; no hard delete)
```

- **Open register:** anyone can submit credentials; account is not usable until accepted.
- **Expiry:** keep the row; set `expired`. Re-register with the same email reuses that row and returns it to `pending` (password update as designed in implementation).
- **No email invites / OAuth** in MVP.

## Sessions & tokens

| Token | Form | Lifetime / behavior |
| --- | --- | --- |
| Access | Short-lived JWT | Stateless claims (sub, role, exp); used on API requests |
| Refresh | Opaque, DB-backed | Rotate on use; revoke on logout; invalid after revoke/rotation |

Login succeeds only for `accepted` users. Pending, expired, and rejected must not receive usable tokens.

## Bootstrap admin

- Local/dev mechanism to create the first `admin` (env/CLI/seed—exact shape in M1.3 [#23](https://github.com/felipe0328/supplylens/issues/23)).
- Required so gated registration is usable without chicken-and-egg.

## API protection

- Auth dependencies on private routes, including existing document upload / complete / soft-delete paths.
- Public: health/readiness (and register/login/refresh as designed).
- Unauthenticated callers get `401`; accepted-but-insufficient role gets `403` where admin-only.

## Explicitly deferred

- Frontend auth screens and session UX
- Password reset email flows
- OAuth / SSO
- Per-business workspace membership and storage isolation (architecture’s multi-workspace model)

## Related issues

Milestone [M1](https://github.com/felipe0328/supplylens/milestone/1): [#21](https://github.com/felipe0328/supplylens/issues/21)–[#28](https://github.com/felipe0328/supplylens/issues/28).
