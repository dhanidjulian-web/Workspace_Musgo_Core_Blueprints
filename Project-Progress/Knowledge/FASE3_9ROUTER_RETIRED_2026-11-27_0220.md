# FASE 3 — PENSIUNKAN 9ROUTER: SELESAI & TERPUSH
Tanggal: 2026-11-27 ~02:20 WIB
Repo: /root/MusGo-OS_2in1

## COMMIT
2222d12 (38bed0a..2222d12 main->main) via SSH ed25519
BUKTI SERVER: git ls-remote origin refs/heads/main = 2222d12d6e7d1e340182202e6d09db63dd793286
HEAD == origin/main == 2222d12 | ahead/behind 0/0 | dirty 0

## ISI COMMIT (20 file: 19 rename + 1 patch)
19 file dipindah 100% similarity (konten UTUH, bukan dihapus):
- ai_provider_9router/ (17 file) -> _artifacts/retired_9router/ai_provider_9router/
- SDK/python_sdk/src/ai/provider_9router_adapter.py -> _artifacts/retired_9router/
- tests/integration/test_9router_integration.py -> _artifacts/retired_9router/
1 patch: tools/run_tests.py SKIP_DIRS += "_artifacts"

## TEMUAN: FASE 3 SUDAH DIJALANKAN SESI SEBELUMNYA
Saat probe, 19 file SUDAH di git mv (status R) tapi BELUM commit.
Pola berulang: sesi sebelumnya kehabisan tool call sebelum tahap commit.
Bukan sampah — pekerjaan tertunda nyata.

## MENGAPA SKIP_DIRS += "_artifacts"
Test di _artifacts/retired_9router/test_9router_integration.py menguji PATH LAMA
yang sudah tidak ada -> 7 FAIL palsu (3/10 PASS).
BUKTI: setelah _artifacts di-skip -> 953/953 PASS, 0 FAIL, 0 IMPORT-ERROR.
Sebelum: 973 test, 966 PASS, 7 FAIL (semua dari 1 file karantina).
Test AKTIF (di luar _artifacts): 66 berkas, 0 FAIL -> NOL regresi.

## VERIFIKASI IMPORT TIDAK RUSAK
Satu-satunya import tersisa: services/ai/model_registry.py:30
  from src.ai.provider_9router_adapter import module_available
  -> DI DALAM try/except -> return False (toleran, tidak crash)

## SISA REFERENSI 9router (Fase 4)
52 file menyebut "9router" di luar _artifacts. Kategori:
- .env.example (MUSGO_9ROUTER_API_KEY, BASE_URL)
- README.md (dokumentasi modul)
- orchestration_config.yaml (default_provider: 9router)
- role_router (komentar L3 BYOK/9router)
- deployment/vps_scalable/systemd/musgo-9router.service
- provision_s1.sh (install dir /var/lib/musgo/9router)
- docs/, tests/, musgo_cli/, services/ai_upstreams.py

## PELAJARAN
1. git mv yang belum commit = DIRTY, bukan selesai. Wajib cek git log -- <path>.
2. Test modul pensiun yang tetap dipindai = alarm palsu yang MENUTUPI regresi nyata.
3. Skip folder karantina, BUKAN hapus test-nya (patuh no_delete_files_rule).
4. 7 FAIL dari 1 file != 7 masalah. Selalu hitung FAIL di luar karantina dulu.
