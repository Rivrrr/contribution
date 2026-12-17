# Contributing Guide

## Branch Convention
Format: `<type>/<short-description>`

| Type | Kegunaan | Contoh |
|---|---|---|
| `feature/` | Fitur baru | `feature/123-user-login` |
| `fix/` | Bug fix | `fix/cart-total` |
| `hotfix/` | Darurat production | `hotfix/payment-down` |
| `refactor/` | Refactor kode | `refactor/order-service` |
| `docs/` | Dokumentasi | `docs/api-reference` |
| `test/` | Test | `test/checkout-flow` |
| `chore/` | Maintenance | `chore/update-deps` |

**Aturan:**
- Huruf kecil semua
- Gunakan hyphen (-), bukan spasi
- Sertakan nomor tiket bila ada
- Maks. 50 karakter

## Commit Convention
Format: `<type>(<scope>): <subject>`

**Type:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`

**Contoh:**