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
```
 
## 📝 Commit Convention
 
Format: `<type>(<scope>): <subject>`
 
**Type:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`
 
**Aturan:**
- Subject diawali huruf kecil, imperative mood (`add`, bukan `added`), tanpa titik di akhir
- Maksimal 50 karakter untuk subject
- Body (jika ada) dipisah satu baris kosong, maksimal 72 karakter per baris
- Referensikan isu di footer: `Closes #123` atau `Refs: #456`
- Satu commit satu tujuan (commit atomik)
 
**Contoh:**
 
```text
❌ fix bug login
❌ Update README
❌ wip
✅ feat(auth): add JWT refresh token
✅ fix(cart): correct total when discount applied
✅ docs(readme): update installation steps
```
 
## 🔀 Pull Request
 
- Judul PR mengikuti format commit message, mis. `feat(auth): implement two-factor authentication`
- Ukuran PR idealnya kurang dari 400 baris perubahan; PR besar dipecah
- Satu PR = satu tujuan logis
- Wajib minimal 1 reviewer approval
- Wajib lolos CI
- Gunakan **Squash and merge**
- Hapus branch setelah merge
 
**Template PR:**
 
```markdown
## Deskripsi
(Apa yang diubah dan kenapa)
 
## Perubahan
- [ ] ...
 
## Tipe Perubahan
- [ ] Bug fix
- [ ] Fitur baru
- [ ] Breaking change
 
## Checklist
- [ ] Test lulus
- [ ] Sudah self-review
- [ ] Tidak ada konflik dengan main
 
## Referensi
Closes #123
```
 
## 👀 Code Review
 
Label komentar:
- `blocking:` harus diperbaiki sebelum merge
- `nit:` saran kecil, tidak wajib
- `question:` butuh klarifikasi
- `praise:` apresiasi untuk kode yang bagus
 
**Reviewer:** periksa logika dan kebenaran (gaya kode diurus linter), beri komentar yang konstruktif dan spesifik, respons dalam 24 jam kerja.
**Author:** lakukan self-review sebelum meminta review, tanggapi semua komentar, jangan merge tanpa approval.
 
## ⚙️ Workflow
 
1. `git checkout main && git pull origin main`
2. `git checkout -b feature/xxx`
3. Kerjakan, commit kecil dan atomik
4. `git push -u origin feature/xxx`
5. Buat Pull Request di GitHub
6. Tunggu review dan CI
7. Squash and merge
8. Hapus branch (`git branch -D feature/xxx` secara lokal setelah squash merge)
 
## 🤖 Otomasi
 
- **commitlint + Husky** menolak commit message yang tidak sesuai format
- **`main` dilindungi**: tidak bisa push langsung, wajib PR + approval + status check lulus
 
## 🚫 Yang Dilarang
 
- Push langsung ke `main`
- Commit message tidak jelas (`wip`, `test`, `asdf`)
- Commit file `.env`, `node_modules/`, atau kredensial
- Rebase branch yang sudah di-push dan dipakai orang lain
- Merge PR tanpa approval
