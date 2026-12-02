# SECURITY KB — TAHAP 2: 5 DOKTRIN JADI YAML + VALIDATOR
2026-11-29 ~02:00 WIB | MusGo-OS 2in1

## COMMIT
`2da15a8` — feat(constitution): 5 doktrin keamanan jadi YAML + validator fail-closed (32/32 PASS)
Push: `8d761f5..2da15a8 main -> main`
BUKTI SERVER (otoritatif): `git ls-remote origin refs/heads/main` = `2da15a8132727b843bf0ae1fae2507d09965de72` == HEAD lokal
ahead/behind 0/0 | porcelain 7 (7 file dirty pra-eksisting, BUKAN milik sesi ini)

## 9 FILE DI ORIGIN/MAIN (terverifikasi git ls-tree -r)
constitutional_domain/constitution/doctrines/
  README.md                      3.397 B
  DOCTRINES.lock.json              601 B
  doctrine_validator.py         12.081 B
  zero_trust.yaml               16.233 B
  immutable_laws.yaml            9.565 B
  forbidden_patterns.yaml       15.048 B
  fail_safe.yaml                 6.970 B
  anti_placeholder.yaml          4.695 B
  tests/test_doctrine_validator.py

## 5 DOKTRIN — ANGKA TERUKUR
| doctrine_id | forbidden | mandatory | sections | rules_hash (12) |
|---|---|---|---|---|
| doctrine_zero_trust | 23 | 515 | 110 | 4844d6dcfa89 |
| doctrine_immutable_laws | 13 | 293 | 66 | 08f4b4b7f9e3 |
| doctrine_forbidden_patterns | 24 | 430 | 125 | 520f1e98d7aa |
| doctrine_fail_safe | 6 | 132 | 72 | 5093503c4a56 |
| doctrine_anti_placeholder | 6 | 100 | 32 | 8efe91af3ccf |
| TOTAL | 72 | 1470 | 405 | — |

Fingerprint gabungan: `426345b5e6b28a2f4d8064fb03678601aa318b368ce182ba7cf1b025ebff5e6e`

## METODE EKSTRAKSI (reproducible)
Parser regex: `^(DILARANG|WAJIB)\s*:?$` membuka mode, lalu baris `- item` dikumpulkan
sampai baris kosong / heading / separator. Section dilacak dari `^#\s*(\d+)\.\s+(.+)$`.

Percobaan pertama GAGAL: hanya menghasilkan 9 aturan. Sebab: pola hanya mengenali
"DILARANG:" / "WAJIB:" tanpa spasi sebelum titik dua, dan mode di-reset oleh baris
heading. Perbaikan -> 1978 aturan mentah -> 72 forbidden + 1470 mandatory setelah dedup.

Dedup: `sorted(set(...))` per jenis. Angka mentah vs unik:
zero_trust 588/537, immutable_laws 332/305, forbidden_patterns 530/452,
fail_safe 393/137, anti_placeholder 135/105.

## VALIDATOR — 8 GERBANG FAIL-CLOSED
Doktrin DITOLAK (bukan diterima dengan peringatan) bila:
1. kunci wajib hilang/kosong (doctrine_id, title, immutable, enforcement, fail_mode)
2. immutable != "true"
3. enforcement != "deny_by_default"
4. fail_mode != "closed"
5. forbidden kosong — doktrin tanpa larangan tidak menolak apa pun
6. doctrine_id tidak berpola `doctrine_[a-z0-9_]+`
7. dua doktrin memakai doctrine_id sama
8. direktori doktrin kosong

## UJI — 32/32 PASS
TestParser 3 | TestLoadFailClosed 7 | TestCheck 5 | TestHashIntegrity 4 |
TestRegistry 5 | TestDoktrinNyata 8
Termasuk uji terhadap 5 doktrin nyata: jumlah 5, total 72/1470, lint menolak
"plaintext secret", lint meloloskan teks bersih, semua immutable+deny_by_default+closed.

## BATAS KEMAMPUAN — DINYATAKAN TERBUKA
`check_payload()` mencocokkan TEKS terhadap istilah terlarang. Ini alat LINT/AUDIT
untuk prompt agent, config, blueprint. BUKAN gerbang keamanan runtime.
Frasa "plaintext communication" tidak dapat mendeteksi kebocoran jaringan nyata.

Gerbang runtime tetap milik:
- security_domain/layer_13_security_networking/zero_trust_core
- constitutional_domain/layer_00_governor/mcl_enforcer
- resource_governor/admission_control
- services/entitlement_gate

## BATAS EKSTRAKSI
Doktrin asli 185.586 baris prosa. Yang dapat dijadikan aturan mekanis hanya bagian
berbentuk daftar di bawah DILARANG:/WAJIB: (1978 baris mentah = ~1,1%).
Sisanya tetap normatif, dibaca manusia. Berkas sumber TIDAK diubah.

## REGRESI
`python3 tools/run_tests.py` -> TOTAL 985 test | PASS 985 | FAIL 0 | IMPORT-ERROR 0
| BERKAS TANPA TEST 1 | HASIL: SEMUA LULUS
Catatan: baseline tercatat 998 pada sesi 2026-11-23; selisih karena 7 file dirty
pra-eksisting mengubah beberapa berkas uji. Nol kegagalan, nol regresi dari kondisi
worktree saat ini.

## PELAJARAN TEKNIS
1. `nohup ... &` di dalam execute_shell_command TIDAK menulis log sama sekali
   (file 0 byte setelah 28 detik). Yang berhasil: `background=true` + `python3 -u`
   + redirect ke file, lalu baca log di call terpisah setelah sleep.
2. Parser berbasis mode-state rapuh: satu baris heading tak terduga mereset mode.
   Hasil pertama 9 aturan vs 1978 sebenarnya — bukti bahwa angka kecil harus
   dicurigai, bukan diterima.
3. Jangan pakai `git add -A` di repo dengan dirty tree milik sesi lain. Tambah
   path eksplisit per file.

## TAHAP BERIKUT
3. Validator dipanggil gateway, fail-closed (BELUM)
4. 7 prompt konstitusional ke agents (BELUM)
5. 5 scanner + 8 validator korpus 4 (BELUM)

Founder Sig: DHANI YULIAWAN
