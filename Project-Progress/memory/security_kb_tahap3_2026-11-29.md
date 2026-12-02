SECURITY KB TAHAP 3 — SELESAI & TERPUSH (2026-11-29 ~02:20 WIB)

COMMIT 8976126 | Push 2da15a8..8976126 main->main
BUKTI SERVER: git ls-remote = 8976126ed8e85099e7eefd654a232df7c6a43b10 == HEAD lokal
ahead/behind 0/0 | patch di server terverifikasi: git show origin/main:services/constitutional_gate.py | grep -c doctrine_hits = 6

## TEMUAN: TAHAP 3 SUDAH ADA SEJAK 73e472e
Gerbang konstitusi + 27 uji SUDAH ADA. Saya hampir membangun ulang.
Yang menyelamatkan: git ls-files + git log --oneline -3 -- <path>.
GAP NYATA: gate hanya pakai mcl_enforcer; 5 doktrin Tahap 2 tidak dipakai.

## PERUBAHAN
services/constitutional_gate.py:
- import DoctrineRegistry
- flag MUSGO_CONSTITUTIONAL_DOCTRINES (default ON), terpisah dari _ENABLED
- check(): setelah MCL APPROVED -> registry.lint(payload)
- doktrin hanya MENAMBAH penolakan, tidak membatalkan penolakan MCL
- verdict jujur: MCL lolos + doktrin tolak -> DENIED (bukan APPROVED)
- status(): doctrines {enabled, available, count, fingerprint, totals}

## 3 JALUR FAIL-CLOSED (503)
doctrine_unavailable (modul absen) | doctrine_unavailable (gagal muat) |
doctrine_error (lint melempar)

## BUKAN SENSOR
Rute percakapan tetap hanya pola berat. "apa bedanya sudo su dan su?" LOLOS.
Rute tak dikenal default EXECUTABLE.

## UJI
test_constitutional_doctrines.py 15/15 PASS
dimuat 3 | mengikat 7 | kontras ON-vs-OFF 2 | fail-closed 3
Kontras: payload identik ditolak ON, diloloskan OFF -> bukti lapisan doktrin.

## REGRESI
test_constitutional_gate 27/27 | test_doctrine_validator 32/32 |
tools/run_tests.py TOTAL 1000 PASS 1000 FAIL 0 IMPORT-ERROR 0
985 -> 1000 = +15 tepat. NOL regresi.

## CACAT DIPERBAIKI SENDIRI
1. `List` belum di-import. py_compile lolos tapi NameError saat runtime.
2. test_12 salah asumsi (available is None vs False). Uji diperbaiki, kode TIDAK.

## SISA
README gate belum sebut lapisan doktrin | Tahap 4 (7 prompt agents) |
Tahap 5 (5 scanner korpus 4)

Founder Sig: DHANI YULIAWAN
