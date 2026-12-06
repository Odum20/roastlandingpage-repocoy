# Security Specification - Roast My Page

## 1. Data Invariants
- A user document must exist for every authenticated user who interacts with the app.
- A user can only access (read/write) their own profile.
- Credit balances (`websiteCredits`, `roastCredits`) must be non-negative integers.
- The `isPremium` flag is immutable for the user (only admins should be able to change it).
- `uid` and `email` fields are immutable after creation.

## 2. The "Dirty Dozen" Payloads
1. **Identity Theft:** Attempt to read another user's profile using their UID.
2. **Identity Spoofing:** Attempt to create a user profile with a `uid` that doesn't match the authenticated user's UID.
3. **Email Hijacking:** Attempt to update the `email` field to a different value.
4. **Credit Injection:** Attempt to set `websiteCredits` to a massive number without using increment logic (though rules can't distinguish increment from set easily, we should bound the update).
5. **Negative Credits:** Attempt to set credits to a negative value.
6. **Self-Promotion:** Attempt to set `isPremium` to `true` as a standard user.
7. **Cross-User Write:** Attempt to update another user's credit balance.
8. **Shadow Field Injection:** Attempt to add an unauthorized field like `isAdmin: true` to the user document.
9. **Unverified Creation:** Attempt to create a profile while `email_verified` is false.
10. **ID Poisoning:** Attempt to create a user document with a 1MB string as the document ID.
11. **Relational Break:** Attempt to update a user doc such that the `uid` field no longer matches the document ID.
12. **Malformed Payload:** Attempt to write a string value to the `websiteCredits` field.

## 3. Conflict Report

| Collection | Identity Spoofing | State Shortcutting | Resource Poisoning |
| :--- | :--- | :--- | :--- |
| `users` | Blocked via `userId == request.auth.uid` | Protected by `isValidUser` | `isValidId` and size checks |

## 4. Admin Access
- `[REDACTED_EMAIL]` is granted administrative access.
