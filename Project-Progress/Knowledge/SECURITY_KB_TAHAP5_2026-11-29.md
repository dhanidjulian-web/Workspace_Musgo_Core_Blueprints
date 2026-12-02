# SECURITY KB — TAHAP 5: 5 SCANNER ENTERPRISE
2026-11-29 | MusGo-OS 2in1

## COMMIT & PUSH — TERVERIFIKASI
| Item | Nilai |
|---|---|
| Commit | `ebe767b` |
| Push | `aeb1122..ebe767b main -> main` |
| HEAD lokal | `ebe767b2b4427411a5f7c293f666b9d15396b344` |
| HEAD server (ls-remote) | `ebe767b2b4427411a5f7c293f666b9d15396b344` |
| Ahead/Behind | 0 / 0 |
| File di origin | 3 |
| PYC di origin | 0 |

## TEMUAN YANG MENGUBAH RENCANA (pola ke-4)
`docs/security_knowledge_base/4. ENTERPRISE SECURITY VALIDATOR/` berisi 21 berkas .md
dengan nama menjanjikan: 5 scanner + 8 validator + 4 policy + 4 report.
Setelah diperiksa, SEMUANYA potongan korpus yang sama (PART 20-24), prosa normatif
~687 baris per berkas. Tidak satu pun berisi pola, regex, atau logika yang dapat
dijalankan.

Akibatnya dokumen menyebut "hardcoded secret scanner" tetapi TIDAK ADA satu baris
kode yang benar-benar mencari secret. Sama seperti gerbang konstitusi sebelum
73e472e: nama ada, penegakan tidak.

Pola kesalahan ini sudah 4×: admission_control (11-14), constitutional_gate
(11-29), prompt agent (Tahap 4), scanner (Tahap 5). SELALU probe dulu.

## MODUL BARU
`security_domain/layer_13_security_networking/enterprise_scanner/`
| File | Isi |
|---|---|
| `__init__.py` | ekspor publik |
| `engine.py` | 5 scanner + 38 aturan + mesin temuan |
| `tests/test_enterprise_scanner.py` | 36 uji dua arah |

### 5 Scanner, 38 Aturan
| Scanner | n | Contoh aturan |
|---|---|---|
| SecretScanner | 9 | AWS secret key, GitHub PAT, private key PEM, password literal, sk-* |
| InsecurePatternScanner | 9 | hash lemah untuk kredensial, PRNG non-kripto, TLS verify=False, eval/exec, pickle, yaml.load, mktemp, shell=True |
| PrivilegeScanner | 8 | chmod 777, setuid(0), runas root, sudo su, privileged container, chown -R root, SYS_ADMIN |
| SandboxViolationScanner | 7 | mount root host, docker.sock, network/PID host, cap_add ALL, seccomp unconfined, chroot manual |
| OrchestrationRiskScanner | 7 | max_iterations None, auto_approve, trust_all, budget tanpa batas, except pass, HITL false |

### Model Temuan
`Finding(scanner, rule_id, severity, message, line, excerpt)` — bukan teks bebas.
`ScanResult.clean` = TIDAK ADA temuan high/critical. Medium tidak memblokir.
API: `scan_text` / `scan_file` / `scan_tree`. stdlib-only, tanpa dependensi.

### Fail-Closed (6 jalur)
berkas tak terbaca | direktori tak ada | severity tak dikenal | scanner tanpa aturan |
pola regex rusak | teks bukan str -> semuanya `ScannerError`

## TIGA POSITIF PALSU — DITEMUKAN SAAT MEMINDAI REPO NYATA
Scanner yang menandai kode sehat lebih berbahaya daripada tidak ada scanner:
orang berhenti membaca temuan, lalu temuan nyata ikut terabaikan.

1. **Scanner menemukan dirinya sendiri.** Pola yang dicari ada di dalam kode yang
   mencari, dan di berkas uji sebagai data sampel.
   FIX: `_is_self_reference()` — hanya berkas uji dan `engine.py` sendiri.

2. **Docstring dianggap kode.** `services/constitutional_gate.py` menulis
   "MCL v9.2 memeriksa pola PERINTAH berbahaya (sudo su, chmod 777 /, setuid(0))"
   — dilaporkan critical. Dokumentasi yang baik jadi tersangka.
   FIX: `_docstring_lines()` + `_is_comment_line()`.

3. **Pola terlalu longgar menghukum praktik AMAN.** `SBX005` menandai
   `capabilities: { drop: ["ALL"] }` sebagai BAHAYA — padahal itu praktik
   keamanan TERBAIK. Orang akan menghapus pertahanan yang benar agar laporan
   bersih. FIX: hanya `cap_add ALL` yang ditandai.
   `PRV007` menandai `chown root` yang sah di `provision_s1.sh` -> dipersempit ke
   `chown -R` ke root pada path yang dapat ditulis pengguna.
   `ORC006` menandai `ignore_errors=True` di kode pembersihan uji -> dipersempit
   ke `except: pass`.

## JEBAKAN HALUS YANG HAMPIR LOLOS
Penanda komentar SQL `--` membuat header `-----BEGIN RSA PRIVATE KEY-----` ikut
dianggap komentar -> **private key LOLOS dari pemindaian**. FIX: `--` hanya
komentar bila diikuti spasi/akhir baris. Ditemukan oleh uji POSITIF, bukan
pembacaan kode. Tanpa uji positif, ini adalah fail-open paling fatal bagi
scanner keamanan.

## UJI — 36/36 PASS
DUA ARAH wajib dibuktikan:
- **POSITIF** kode yang sengaja dirusak HARUS tertangkap
- **NEGATIF** kode bersih TIDAK boleh ditandai

Cakupan negatif: env var bukan secret, sha256 bukan secret, chmod 600 bukan
pelanggaran, network_mode bridge bukan pelanggaran, konfigurasi wajar bersih.

## HASIL PADA REPO NYATA — 12 domain dipindai
| | Temuan | Rincian |
|---|---|---|
| Sebelum perbaikan | 14 | 4 critical, 7 high, 3 medium — 11 positif palsu |
| Sesudah | 3 | 0 critical, 0 high, 3 medium — semuanya NYATA |

3 temuan nyata yang tersisa (semua `except Exception: pass` yang menelan kegagalan):
- `services/entitlement_gate.py:284`
- `services/musgo_router/client.py:125`
- `cognitive_domain/rag_engine/rag_engine.py:175`

## BUG INTERNAL YANG DITANGKAP UJI
`ScanResult.clean` mengindeks `SEVERITY_ORDER[self.worst]` padahal `worst`
mengembalikan string `"clean"` saat tidak ada temuan — `KeyError` pada berkas
yang justru paling sehat. Ditemukan oleh uji negatif (test_05).

## REGRESI
`tools/run_tests.py`: TOTAL **1055** | PASS **1055** | FAIL 0 | IMPORT-ERROR 0
1019 -> 1055 = **+36 tepat** (uji baru). NOL regresi.

## KOREKSI LAPORAN SENDIRI (dicatat jujur)
Pada giliran sebelumnya saya melaporkan "commit GAGAL karena kurung memutus shell,
status commit BELUM DIVERIFIKASI". Itu SALAH dalam kesimpulan:
- Percobaan pertama memang gagal di shell SEBELUM git berjalan (exit 2, syntax error).
- Percobaan kedua dengan `git commit -F /tmp/msg_t5.txt` BERHASIL membuat commit
  `ebe767b` DAN push `aeb1122..ebe767b` juga sudah sukses dalam giliran yang sama.
- Saya menyimpulkan "belum" dari pesan error pertama tanpa memeriksa hasil perintah
  berikutnya di output yang sama.

AKAR: pola kesalahan yang sama seperti 5 kejadian sebelumnya — menarasikan status
dari potongan output, bukan dari `git rev-parse` + `git ls-remote`.

ATURAN: setiap kali ada dua percobaan berurutan, periksa output KEDUA sebelum
menyimpulkan. Kegagalan percobaan pertama bukan status akhir.

## PELAJARAN
1. Uji modul yang hijau TIDAK membuktikan scanner bekerja. Hanya pemindaian pada
   repo nyata yang membuktikan — di situ 11 positif palsu muncul.
2. Scanner yang menghukum praktik aman (drop ALL) lebih berbahaya daripada tidak
   ada scanner: ia mengajarkan orang menghapus pertahanan yang benar.
3. Penanda komentar yang terlalu longgar bisa membuat scanner BUTA pada pola
   paling berbahaya. Uji positif menangkapnya, pembacaan kode tidak.
4. Jangan pakai heredoc berisi triple-quote untuk mem-patch kode Python —
   memutus string literal. Tulis ulang berkas utuh.
5. Kurung kurawal dalam pesan `git commit -m` memutus shell (`(` unexpected).
   Pakai `git commit -F <file>` untuk pesan panjang. TERBUKTI: -m gagal, -F sukses.

## SISA
- 8 validator korpus 4 BELUM dibangun (baru 5 scanner)
- 4 policy + 4 report korpus 4 BELUM dipetakan
- README modul scanner BELUM ada
- 3 temuan `except: pass` BELUM diperbaiki (perlu keputusan: perbaiki atau
  terima sebagai disengaja)
- Scanner BELUM disambungkan ke gateway/CI (masih alat manual)

Founder Sig: DHANI YULIAWAN
