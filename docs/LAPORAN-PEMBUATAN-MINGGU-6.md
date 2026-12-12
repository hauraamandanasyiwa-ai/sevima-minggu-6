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

## 6. Lampiran Cuplikan Kode Utama (Minggu 6)

### `app/models/krs.py` ([Lihat kode lengkap di GitHub (315 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-6/blob/main/app/models/krs.py))

````python
import enum
from datetime import datetime, time, timezone
from decimal import Decimal
from typing import Optional

from sqlalchemy import (
    Boolean,
    CheckConstraint,
    Column,
    DateTime,
    Enum,
    ForeignKey,
    Integer,
    Numeric,
    String,
    Table,
    Text,
    Time,
    UniqueConstraint,
)
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.database import Base
from app.exceptions import TransitionError

# Tabel perantara self-referencing many-to-many untuk prasyarat mata kuliah.
prerequisites = Table(
    "prerequisites",
    Base.metadata,
    Column(
        "kode_mk",
        String(16),
        ForeignKey("mata_kuliah.kode_mk", ondelete="CASCADE"),
        primary_key=True,
    ),
    Column(
        "kode_prasyarat",
        String(16),
        ForeignKey("mata_kuliah.kode_mk", ondelete="CASCADE"),
        primary_key=True,
    ),
    CheckConstraint("kode_mk <> kode_prasyarat", name="ck_prereq_not_self"),
)


class KRSStatus(str, enum.Enum):
    """Empat state resmi Kartu Rencana Studi (State Machine).

    Satu kolom Enum mencegah kombinasi mustahil (seperti is_approved=True namun
    is_submitted=False) yang sering muncul pada desain banyak kolom boolean.
    """

    DRAFT = "draft"
    SUBMITTED = "submitted"
    APPROVED = "approved"
    REVISION = "revision"


class KRSAktor(str, enum.Enum):
    """Peran aktor pemicu transisi state KRS."""
# ... (dipotong untuk ringkasan laporan; total 315 baris — lihat lengkap di GitHub)
````
### `app/services/krs_recommender.py` ([Lihat kode lengkap di GitHub (172 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-6/blob/main/app/services/krs_recommender.py))

````python
from dataclasses import dataclass

from sqlalchemy import select
from sqlalchemy.orm import Session

from app.models.krs import MataKuliah
from app.validators import (
    ConflictValidator,
    DuplicateValidator,
    KRSContext,
    MAX_SKS,
    PrerequisiteValidator,
    SKSValidator,
    build_validation_chain,
)


@dataclass(frozen=True)
class RecommendationResult:
    """Hasil rekomendasi kombinasi jadwal KRS bebas bentrok dan lolos seluruh validator."""

    selected_courses: list[MataKuliah]
    skipped_reasons: dict[str, str]
    total_sks: int


class KRSRecommender:
    """Challenge Opsional (+10% Bonus): Rekomendasi KRS berbasis Constraint
    Satisfaction Problem (CSP) dengan algoritma Backtracking.

    Aturan guardrail (tidak bisa ditawar):
    - Mata kuliah WAJIB (`is_wajib=True`) selalu diprioritaskan di atas PILIHAN.
    - Total SKS maksimal `target_sks` (<= `MAX_SKS` = 24).
    - Tidak ada jadwal yang saling bentrok dan seluruh prasyarat wajib terpenuhi.
    - Setiap kandidat yang dipertimbangkan & hasil akhir WAJIB diverifikasi oleh
      rantai validator KRS yang sama — algoritma hanya menyarankan, validator
      yang memutuskan.
    """

    def __init__(self, session: Session, max_sks: int = MAX_SKS) -> None:
        self._session = session
        self._max_sks = min(max_sks, MAX_SKS)
        self._prereq_validator = PrerequisiteValidator()
        self._full_chain = build_validation_chain(
            [
                DuplicateValidator(),
                SKSValidator(max_sks=self._max_sks),
                ConflictValidator(),
                PrerequisiteValidator(),
            ]
        )

    def recommend(
        self,
        nim: str,
# ... (dipotong untuk ringkasan laporan; total 172 baris — lihat lengkap di GitHub)
````
### `tests/test_property_based.py` ([Lihat kode lengkap di GitHub (107 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-6/blob/main/tests/test_property_based.py))

````python
from datetime import time

from hypothesis import given, settings
from hypothesis import strategies as st

from app.models.krs import MataKuliah
from app.validators import ConflictValidator, KRSContext, MAX_SKS, SKSValidator


def _dummy_mk(idx: int, sks: int, hari: int = 1, mulai: time = time(8, 0), selesai: time = time(10, 0)) -> MataKuliah:
    return MataKuliah(
        kode_mk=f"MK{idx:03d}",
        nama=f"Mata Kuliah {idx}",
        sks=sks,
        hari=hari,
        jam_mulai=mulai,
        jam_selesai=selesai,
    )


@settings(max_examples=1000)
@given(sks_list=st.lists(st.integers(min_value=1, max_value=4), max_size=40))
def test_property_total_sks_never_exceeds_24(sks_list: list[int]) -> None:
    """Properti 1 (1.000 kombinasi acak tanpa DB):
    Berapapun urutan dan jumlah mata kuliah (1..4 SKS, hingga 40 MK) yang dicoba
    dimasukkan lewat SKSValidator:
    1. Total SKS yang diterima TIDAK PERNAH melebihi MAX_SKS (24).
    2. Setiap penolakan WAJIB beralasan: total + sks_baru memang > 24
       (mencegah validator yang asal menolak semua MK lulus tes).
    """
    validator = SKSValidator(max_sks=MAX_SKS)
    accepted: list[MataKuliah] = []

    for idx, sks in enumerate(sks_list):
        candidate = _dummy_mk(idx=idx, sks=sks)
        ctx = KRSContext(
            nim="20240001",
            semester="20251",
            existing_courses=accepted,
            new_course=candidate,
            session=None,  # type: ignore[arg-type]  # SKSValidator murni in-memory
        )
        res = validator.check(ctx)

        if res.ok:
# ... (dipotong untuk ringkasan laporan; total 107 baris — lihat lengkap di GitHub)
````
