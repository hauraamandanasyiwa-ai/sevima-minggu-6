# Laporan Pembuatan Sistem — Minggu 6

## Modul KRS Lengkap — State Machine, ACID Approval, Optimistic Locking, Hypothesis PBT & CSP Recommender

> **Proyek:** SEVIMA-Mini (Sistem Informasi Akademik) — Modul Kartu Rencana Studi (KRS) Lanjutan — Minggu 6  
> **Mata Kuliah:** Pemrograman Berorientasi Objek (OOP) — AI-First Development  
> **Repository Minggu 6:** https://github.com/hauraamandanasyiwa-ai/sevima-minggu-6  
> **Arsip Branch Utama:** https://github.com/hauraamandanasyiwa-ai/sevima-mini-uml/tree/minggu-6  
> **Versi PDF (Download Langsung):** [Laporan-Pembuatan-SEVIMA-Minggu-6.pdf](https://raw.githubusercontent.com/hauraamandanasyiwa-ai/sevima-minggu-6/main/docs/Laporan-Pembuatan-SEVIMA-Minggu-6.pdf)

---

## 1. Ringkasan & Tujuan Pembuatan

Penyempurnaan Modul KRS dengan State Machine terenkapsulasi, transaksi ACID tunggal pada persetujuan/revisi Dosen PA, proteksi konkurensi Pessimistic & Optimistic Locking, pengujian Property-Based Testing (Hypothesis), serta fitur bonus Rekomendasi KRS berbasis CSP Backtracking.

## 2. Komponen & Fitur Utama yang Dibangun

- State Machine KRS terenkapsulasi di KRS.check_transition() & KRS.transition() untuk matriks 4 state x 2 aktor (DRAFT, SUBMITTED, REVISION, APPROVED).
- Otorisasi 2 lapis: validasi peran (409 TransitionError) dan kepemilikan Dosen PA (403 ForbiddenError).
- Transaksi ACID tunggal pada approve_krs & revise_krs (update status + timestamp + krs_approval_log + notifikasi DB) disertai Optimistic Locking kolom version.
- Pengujian komprehensif: 32 kombinasi exhaustive state machine, Hypothesis PBT (1.000 kombinasi SKS & 500 jadwal bentrok), rollback ACID test, dan API TestClient.
- Bonus Challenge: Rekomendasi KRS otomatis berbasis CSP Backtracking (krs_recommender.py) yang memprioritaskan MK wajib, bebas bentrok, <= 24 SKS, dan lolos seluruh validator.

## 3. Struktur File & Artefak Utama

| File / Modul | Deskripsi & Peran |
| :--- | :--- |
| [`app/services/krs_manager.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-6/blob/main/app/services/krs_manager.py) | State machine, ACID approval, optimistic & pessimistic lock |
| [`app/services/krs_recommender.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-6/blob/main/app/services/krs_recommender.py) | Engine rekomendasi KRS berbasis CSP Backtracking |
| [`tests/test_property_based.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-6/blob/main/tests/test_property_based.py) | Property-Based Testing menggunakan Hypothesis |
| [`tests/test_krs_transactions.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-6/blob/main/tests/test_krs_transactions.py) | Pengujian transaksi ACID, otorisasi 2 lapis & optimistic lock |
| [`tests/test_api.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-6/blob/main/tests/test_api.py) | Pengujian HTTP API polimorfik (201, 200, 400, 403, 409) |
| [`docs/ADR-002-state-machine.md`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-6/blob/main/docs/ADR-002-state-machine.md) | ADR keputusan desain State Machine & Locking |

## 4. Pengujian, Validasi & Cara Menjalankan

Lulus seluruh exhaustive state machine test (32 kombinasi), 1.500 skenario acak Hypothesis PBT, uji rollback transaksi ACID, dan uji endpoint rekomendasi CSP.

```bash
python -m pytest -v && python -m uvicorn app.main:app --reload --port 8002
```

## 5. Riwayat Commit GitHub (Minggu 6)

| Commit | Tanggal | Pesan Commit |
| :--- | :--- | :--- |
| [`097c2b7`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-6/commit/097c2b7) | 2026-11-20 | feat(krs): implementasi modul KRS Minggu 6 (state machine, ACID approval, optimistic locking, hypothesis PBT, CSP recommender, docs) |
