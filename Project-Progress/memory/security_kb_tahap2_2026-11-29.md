SECURITY KB TAHAP 2 — SELESAI & TERPUSH (2026-11-29 ~02:00 WIB)

COMMIT 2da15a8 | Push 8d761f5..2da15a8 main->main
BUKTI SERVER: git ls-remote origin refs/heads/main = 2da15a8132727b843bf0ae1fae2507d09965de72 == HEAD lokal
ahead/behind 0/0 | porcelain 7 (7 file dirty PRA-EKSISTING milik sesi lain, BUKAN milik commit ini)

## 9 FILE — constitutional_domain/constitution/doctrines/
README.md (3397B), DOCTRINES.lock.json (601B), doctrine_validator.py (12081B),
zero_trust.yaml (16233B), immutable_laws.yaml (9565B), forbidden_patterns.yaml (15048B),
fail_safe.yaml (6970B), anti_placeholder.yaml (4695B), tests/test_doctrine_validator.py

## 5 DOKTRIN
doctrine_zero_trust 23F/515M | doctrine_immutable_laws 13F/293M |
doctrine_forbidden_patterns 24F/430M | doctrine_fail_safe 6F/132M |
doctrine_anti_placeholder 6F/100M
TOTAL 72 forbidden + 1470 mandatory
Fingerprint: 426345b5e6b28a2f4d8064fb03678601aa318b368ce182ba7cf1b025ebff5e6e

## UJI
test_doctrine_validator.py: 32/32 PASS
tools/run_tests.py: TOTAL 985 | PASS 985 | FAIL 0 | IMPORT-ERROR 0 | SEMUA LULUS

## 8 GERBANG FAIL-CLOSED
kunci wajib hilang | immutable!=true | enforcement!=deny_by_default |
fail_mode!=closed | forbidden kosong | doctrine_id pola salah |
doctrine_id duplikat | direktori kosong

## BATAS JUJUR (tertulis di README)
check_payload = LINT/AUDIT teks (prompt, config, blueprint), BUKAN gerbang runtime.
Ekstraksi 1978 baris dari 185.586 baris prosa = ~1,1%. Sisanya normatif.

## PELAJARAN
1. nohup & TIDAK menulis log di execute_shell_command (0 byte). Yang berhasil:
   background=true + python3 -u + redirect, lalu baca log di call TERPISAH.
2. Parser mode-state: percobaan pertama hanya 9 aturan vs 1978 sebenarnya.
   Angka kecil harus dicurigai, bukan diterima.
3. Jangan git add -A di repo dengan dirty tree milik sesi lain.

## SISA
Tahap 3 (validator dipanggil gateway fail-closed), 4 (7 prompt konstitusional),
5 (5 scanner + 8 validator korpus 4) — SEMUA BELUM.

Founder Sig: DHANI YULIAWAN
