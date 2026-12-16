# Contributing Guide

> **Proyek:** Sistem Informasi Praktikum / Proyek Tim
> **Teknologi:** HTML, CSS, JavaScript, Git & GitHub

Dokumen ini adalah standar Git untuk seluruh anggota tim. Tujuannya agar riwayat kode mudah dibaca, mudah dilacak, dan kolaborasi berjalan tanpa konflik yang tidak perlu.

## 📌 Branch Convention

Format: `<type>/<short-description>`

| Type | Kegunaan | Contoh |
|------|----------|--------|
| `feature/` | Fitur baru | `feature/123-user-login` |
| `fix/` | Perbaikan bug | `fix/cart-total` |
| `hotfix/` | Perbaikan darurat di production | `hotfix/payment-down` |
| `refactor/` | Perbaikan struktur kode | `refactor/order-service` |
| `docs/` | Dokumentasi | `docs/api-reference` |
| `test/` | Penambahan test | `test/checkout-flow` |
| `chore/` | Maintenance | `chore/update-deps` |

**Aturan:**
- Huruf kecil semua
- Gunakan hyphen (`-`) sebagai pemisah, bukan spasi atau underscore
- Sertakan nomor tiket bila ada
- Maksimal 50 karakter
- Selalu buat dari `main` yang terbaru

**Contoh:**

```text
❌ Budi_TambahFitur
❌ fix bug
❌ newbranch
✅ feature/123-user-login
✅ fix/cart-total-calculation