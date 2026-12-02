SECURITY KB TAHAP 5 — 5 SCANNER ENTERPRISE (2026-11-29)

COMMIT ebe767b | Push aeb1122..ebe767b main->main
BUKTI SERVER: git ls-remote = ebe767b2b4427411a5f7c293f666b9d15396b344 == HEAD lokal
ahead/behind 0/0 | 3 file di origin | PYC origin 0

## KOREKSI LAPORAN SENDIRI
Giliran sebelumnya saya klaim "commit GAGAL, belum diverifikasi". SALAH.
Percobaan 1 (-m) gagal di shell SEBELUM git jalan (exit 2).
Percobaan 2 (-F /tmp/msg_t5.txt) BERHASIL: commit ebe767b + push sukses.
Saya menyimpulkan "belum" dari error percobaan pertama tanpa cek output kedua.
AKAR: pola ke-6 yang sama — narasi dari potongan output, bukan git rev-parse.

## TEMUAN (pola ke-4)
Korpus 4 berisi 21 file .md: 5 scanner + 8 validator + 4 policy + 4 report.
SEMUA potongan korpus sama (PART 20-24), prosa ~687 baris. BUKAN spesifikasi
yang bisa dijalankan. Dokumen menyebut "secret scanner" tapi TIDAK ADA kode
yang mencari secret.
Pola sama: admission_control, constitutional_gate, prompt agent, kini scanner.

## MODUL
security_domain/layer_13_security_networking/enterprise_scanner/
__init__.py, engine.py, tests/test_enterprise_scanner.py

5 SCANNER 38 ATURAN:
SecretScanner 9 | InsecurePatternScanner 9 | PrivilegeScanner 8 |
SandboxViolationScanner 7 | OrchestrationRiskScanner 7

Finding(scanner, rule_id, severity, message, line, excerpt)
ScanResult.clean = tidak ada high/critical (medium tidak memblokir)
API: scan_text / scan_file / scan_tree. stdlib-only.

FAIL-CLOSED 6 jalur -> ScannerError: berkas tak terbaca, dir tak ada,
severity palsu, scanner tanpa aturan, regex rusak, teks bukan str.

## 3 POSITIF PALSU DITEMUKAN SAAT MINDAI REPO NYATA
1. Scanner menemukan DIRINYA SENDIRI + berkas uji (pola ada di kode pencari)
   FIX: _is_self_reference() — hanya tests/ dan engine.py
2. Docstring dianggap kode (constitutional_gate.py menjelaskan sudo su/setuid(0))
   FIX: _docstring_lines() + _is_comment_line()
3. Pola terlalu longgar menghukum praktik AMAN:
   - SBX005 menandai `capabilities: drop: ["ALL"]` (praktik TERBAIK) sebagai bahaya
     FIX: hanya cap_add ALL
   - PRV007 menandai chown root sah di provision_s1.sh
     FIX: chown -R ke root pada path writable pengguna
   - ORC006 menandai ignore_errors di kode pembersihan uji
     FIX: except: pass

## JEBAKAN HALUS
`--` penanda komentar SQL membuat header `-----BEGIN RSA PRIVATE KEY-----`
dianggap komentar -> PRIVATE KEY LOLOS (fail-open fatal).
FIX: `--` hanya komentar bila diikuti spasi/akhir baris.
Ditemukan uji POSITIF, bukan pembacaan kode.

## UJI 36/36 PASS (dua arah)
POSITIF: kode dirusak HARUS tertangkap
NEGATIF: kode bersih TIDAK boleh ditandai
(env var bukan secret, sha256 bukan secret, chmod 600 aman,
 network bridge aman, konfigurasi wajar bersih)

## HASIL REPO NYATA (12 domain)
Sebelum: 14 temuan (4 critical, 7 high, 3 medium) = 11 positif palsu
Sesudah: 3 temuan (0 critical, 0 high, 3 medium) = SEMUA NYATA
  services/entitlement_gate.py:284
  services/musgo_router/client.py:125
  cognitive_domain/rag_engine/rag_engine.py:175
  (ketiganya except Exception: pass yang menelan kegagalan)

## BUG INTERNAL DITANGKAP UJI
ScanResult.clean -> SEVERITY_ORDER["clean"] KeyError saat tidak ada temuan
(pada berkas paling sehat). Ditemukan uji negatif.

## REGRESI
tools/run_tests.py TOTAL 1055 PASS 1055 FAIL 0 IMPORT-ERROR 0
1019 -> 1055 = +36 tepat. NOL regresi.

## PELAJARAN
1. Uji modul hijau TIDAK membuktikan scanner bekerja. Pemindaian repo nyata
   memunculkan 11 positif palsu.
2. Scanner yang menghukum praktik aman lebih berbahaya daripada tidak ada:
   mengajarkan orang menghapus pertahanan yang benar.
3. Penanda komentar longgar bisa membuat scanner BUTA pada pola paling
   berbahaya. Uji positif menangkapnya.
4. JANGAN heredoc berisi triple-quote untuk patch kode Python — memutus string.
   Tulis ulang berkas utuh.
5. Kurung kurawal di `git commit -m` memutus shell. Pakai `git commit -F <file>`.
   TERBUKTI: -m gagal exit 2, -F sukses.
6. Dua percobaan berurutan: periksa output KEDUA sebelum menyimpulkan status.

## SISA
8 validator korpus 4 BELUM | 4 policy + 4 report BELUM dipetakan |
README scanner BELUM | 3 temuan except:pass BELUM diperbaiki |
scanner BELUM disambung ke gateway/CI

Founder Sig: DHANI YULIAWAN
