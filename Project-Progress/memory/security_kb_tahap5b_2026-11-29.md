SECURITY KB TAHAP 5b — 8 VALIDATOR ENTERPRISE — SELESAI & TERPUSH (2026-11-29)

COMMIT 1dcbba9 | Push ebe767b..1dcbba9 main->main
BUKTI SERVER: git ls-remote = 1dcbba9e6ff4bad232676c0bbc0deba232a09c38 == HEAD lokal
ahead/behind 0/0 | 3 file di origin | PYC di origin 0 | porcelain 7 (dirty PRA-EKSISTING)

TEMUAN (pola ke-5): 8 validator korpus 4 NAMANYA TIDAK COCOK ISI.
zero_trust->kriptografi, federation->kernel, replay->AI security,
observability->mobile, runtime->AI workspace, orchestration->browser,
authentication->runtime security, authorization->network security.
Grep kata spesifikasi = 0-2 hit. Membangun dari NAMA = 8 modul salah sasaran.

8 VALIDATOR / 40 KONTROL (5 masing-masing):
authentication | authorization | federation | observability |
orchestration | replay | runtime | zero_trust

BEDA DENGAN SCANNER: scanner cari pola berbahaya yang ADA (Finding);
validator cari bukti kontrol yang HILANG (ControlStatus).

UJI DUA ARAH 37/37 PASS: positif 20 (kode buruk->hilang), negatif 8 (kode
patuh->tidak boleh ditandai), struktur 4, fail-closed 8, hasil 5, corpus 4.

3 CACAT DITEMUKAN UJI (semua arah negatif):
1. ZT002 tidak kenali kunci ber-kutip 'deny_by_default': True
2. AUTH001 cacat ENGINE: \b setelah session_ttl gagal pada session_ttl_seconds
   ('_' karakter kata). Fix: hapus \b penutup.
3. 2 sampel uji kurang kontrol -> UJI diperbaiki, ENGINE TIDAK dilonggarkan.

BUKTI MEMBEDAKAN: security_domain 40/40 ratio 1.00 compliant |
template_market 7/40 0.17 | musgo_cli 4/40 0.10 | typescript_sdk 12/40 0.30

REGRESI 1092/1092 PASS (+37 tepat dari 1055), 0 FAIL, 0 IMPORT-ERROR.
"BERKAS TANPA TEST 1" = test_openai_ollama_e2e.py PRA-EKSISTING (8c09eca).

BUG DIPERBAIKI SENDIRI: ValidationResult.compliant KeyError saat worst_missing
= "clean" (bukan kunci SEVERITY_ORDER) — bug SAMA dengan ScanResult.clean.

PELAJARAN: 37/37 PASS pada uji modul hanya membuktikan konsistensi internal.
Hanya pemindaian pada repo NYATA yang membuktikan validator bekerja. Dan uji
pembeda (folder non-keamanan harus GAGAL) membuktikan ia tidak selalu hijau.

SISA: 4 policy + 4 report belum dipetakan | README belum | belum disambung
ke gateway/CI | 3 except:pass Tahap 5 belum diperbaiki.

Founder Sig: DHANI YULIAWAN
