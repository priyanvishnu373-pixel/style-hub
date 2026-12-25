# Style Hub Security Specification

## 1. Data Invariants
- Every document ID across `/admins`, `/products`, `/policies`, and `/enquiries` must match `^[a-zA-Z0-9_\-]+$` and be at most 128 characters.
- `/products` and `/policies/store` are publicly readable (no customer PII), but only verified Style Hub admins (`email_verified == true` and either bootstrapped admin email `vishnusiesta@gmail.com` or doc present in `/admins/{uid}`) may create, update, or delete them.
- `/enquiries` accepts customer submissions (`create`) only with `status == 'open'`, strict field keys (`hasAll` + `hasOnly`), bounded string lengths, valid `referenceId`, and server timestamps (`request.time`).
- `/enquiries` contains customer PII (`customerName`, `contact`, `orderReference`), so `get`, `list`, `update`, and `delete` are strictly restricted to verified admins only.
- On `/enquiries` updates, admins may only modify `status` and `updatedAt`; all customer-submitted fields and `createdAt` remain immutable.
- `/admins` documents cannot be written from client SDKs.

## 2. The "Dirty Dozen" Adversarial Payloads
1. Anonymous `GET /enquiries` or `LIST /enquiries` -> DENIED (PII isolation).
2. Non-admin signed-in user `LIST /enquiries` -> DENIED.
3. Unverified email spoofing admin email (`email_verified: false`) -> DENIED.
4. Customer creating an enquiry with `status: "resolved"` -> DENIED.
5. Customer creating an enquiry with shadow field `isVerified: true` -> DENIED.
6. Customer creating an enquiry with client-supplied fake `createdAt` timestamp -> DENIED.
7. Customer creating an enquiry with 5 KB `summary` string -> DENIED.
8. Customer creating an enquiry with invalid doc ID `../../evil` -> DENIED.
9. Non-admin creating or updating `/products/sh-101` with `price: 1` -> DENIED.
10. Non-admin updating `/policies/store` -> DENIED.
11. Admin updating an enquiry with invalid `status: "hacked"` or changing `contact` -> DENIED.
12. Creating `/products/sh-999` with `sizes` array of 25 elements or `sizes[0]: 123` -> DENIED.
