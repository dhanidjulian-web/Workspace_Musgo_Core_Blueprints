# FASE 3 9ROUTER RETIRED — 2026-11-27 02:20 WIB

COMMIT 2222d12 (38bed0a..2222d12 main->main), push SSH.
BUKTI SERVER: git ls-remote = 2222d12d6e7d1e340182202e6d09db63dd793286
HEAD==origin==2222d12 | ahead/behind 0/0 | dirty 0 | 0 file 9router di path aktif

20 file: 19 rename (100% similarity, konten utuh) + tools/run_tests.py patch.
_artifacts/retired_9router/ = karantina, TIDAK dihapus (no_delete_files_rule).

TEMUAN: Fase 3 SUDAH dijalankan sesi sebelumnya (19 file status R) tapi belum
commit — sesi kehabisan tool call tepat sebelum commit. Pola berulang.

PATCH tools/run_tests.py: SKIP_DIRS += "_artifacts"
Alasan: test karantina menguji path lama -> 7 FAIL palsu menutupi regresi nyata.
Hasil: 953/953 PASS, 0 FAIL, 0 IMPORT-ERROR. Test aktif (66 berkas) 0 FAIL.

Import tersisa (aman): model_registry.py:30 dalam try/except -> False.

FASE 4 BELUM: 52 file masih menyebut 9router.
Kategori: .env.example, README.md, orchestration_config.yaml (default_provider),
role_router, musgo-9router.service, provision_s1.sh, docs, tests, ai_upstreams.py.

PELAJARAN: git mv tanpa commit = DIRTY bukan selesai. Hitung FAIL di luar
karantina SEBELUM menyimpulkan regresi.
