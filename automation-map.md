# Automation Map

This document links manual test cases in this repository to their corresponding
automated Playwright specs in the `qa-playwright-tests` project.  Use it to
track which scenarios are automated and to identify gaps in coverage.

| Manual Test Case | Automated Spec | Notes |
|------------------|---------------|------|
| `auth_login.md` / `auth_login.xlsx` – login with valid and invalid credentials | `tests/auth/login.spec.ts` | Contains both a smoke test for valid login and a negative test for invalid password. |
| `catalog_search.md` / `catalog_search.xlsx` – search and no-results scenarios | `tests/catalog/search.spec.ts` | Tests relevant keyword search and empty result handling. |
| `cart_checkout.md` / `cart_checkout.xlsx` – add to cart and checkout happy path | `tests/cart-checkout/add-to-cart.spec.ts`, `tests/cart-checkout/checkout-happy-path.spec.ts` | Covers adding an item to cart and completing checkout end‑to‑end. |
| `profile_settings.md` / `profile_settings.xlsx` – avatar upload validation | `tests/profile/avatar-upload.spec.ts` | Verifies successful upload of a valid image and validation message for invalid file type. |

Additional manual tests not yet automated are tracked in this repository.  As more
Playwright specs are written, update this table accordingly.