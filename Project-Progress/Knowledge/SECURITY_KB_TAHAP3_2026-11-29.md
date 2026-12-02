# SECURITY KB — TAHAP 3: 5 DOKTRIN JADI GERBANG HTTP
2026-11-29 ~02:20 WIB | MusGo-OS 2in1

## COMMIT
`8976126` — feat(constitution): sambungkan 5 doktrin Tahap 2 ke gerbang HTTP (fail-closed)
Push: `2da15a8..8976126 main -> main`
BUKTI SERVER: `git ls-remote origin refs/heads/main` = `8976126ed8e85099e7eefd654a232df7c6a43b10` == HEAD lokal
ahead/behind 0/0 | patch terverifikasi di server: `git show origin/main:services/constitutional_gate.py | grep -c doctrine_hits` = 6
porcelain 7 (7 file dirty PRA-EKSISTING milik sesi lain)

## TEMUAN YANG MENGUBAH RENCANA
Tahap 3 ternyata SUDAH ADA sejak commit `73e472e`
("feat(constitutional): jadikan konstitusi GERBANG yang mengikat, bukan pustaka").
- services/constitutional_gate.py — 425 baris
- tests/integration/test_constitutional_gate.py — 429 baris, 27 uji PASS
- gateway.py sudah memanggil self.constitutional.check() di langkah 4a

Saya HAMPIR membangun ulang dari nol. Yang menyelamatkan: `git ls-files` +
`git log --oneline -3 -- <path>` sebelum menulis. Ini pola kesalahan yang sama
dengan kasus admission_control (2026-11-14) — grep kosong disimpulkan "tidak ada".

GAP NYATA YANG TERSISA: gerbang hanya memakai mcl_enforcer. 5 doktrin Tahap 2
tidak dipakai siapa pun. Doktrin adalah berkas, bukan hukum.

## MCL vs DOKTRIN — BEDA KELAS
| | MCL v9.2 | Doktrin Tahap 2 |
|---|---|---|
| Menangkap | pola PERINTAH berbahaya | ISTILAH ARSITEKTUR terlarang |
| Contoh | sudo su, chmod 777 /, setuid(0) | plaintext secret, privileged container, unsigned image, mutable log |
| Jumlah | 8 artikel .mcl | 72 forbidden + 1470 mandatory |
| Sumber | layer_00_governor/mcl_enforcer | constitutional_domain/constitution/doctrines |

Keduanya perlu: satu menangkap perintah, satu menangkap rancangan.

## PERUBAHAN services/constitutional_gate.py
1. Import DoctrineRegistry dari constitutional_domain/constitution/doctrines
2. __init__: muat registry; flag MUSGO_CONSTITUTIONAL_DOCTRINES (default ON)
   TERPISAH dari MUSGO_CONSTITUTIONAL_ENABLED
3. check(): setelah MCL APPROVED -> registry.lint(payload)
   Doktrin hanya MENAMBAH penolakan, tidak pernah membatalkan penolakan MCL
4. verdict jujur: MCL lolos + doktrin menolak -> verdict=DENIED
   (bukan APPROVED), violation=FORBIDDEN_PATTERN, reason menyebut doktrin
5. status(): doctrines {enabled, available, count, fingerprint,
   total_forbidden, total_mandatory}

## 3 JALUR FAIL-CLOSED (semua 503)
1. `constitutional_doctrine_unavailable` — diminta aktif tapi modul absen
2. `constitutional_doctrine_unavailable` — direktori gagal dimuat
3. `constitutional_doctrine_error` — pemindaian melempar exception

Alasan: hukum yang tidak dapat dibaca tidak dapat ditegakkan. Meloloskan
permintaan dalam keadaan itu sama dengan menghapusnya diam-diam.

## TIDAK MENJADI SENSOR
Rute percakapan (/chat, /ai/infer, /v1/chat, /v1/completions, /v1/messages, /menu)
tetap hanya dipindai pola BERAT (self-escalation, impersonation, identity-forge).
Bertanya "apa bedanya sudo su dan su?" TIDAK ditolak — diuji eksplisit (test_09).
Rute tak dikenal default EXECUTABLE -> dipindai penuh (test_10).

## UJI BARU — 15/15 PASS
tests/integration/test_constitutional_doctrines.py
| Kelas | n | Isi |
|---|---|---|
| TestDoktrinDimuat | 3 | 5 doktrin ada, fingerprint cocok, 72/1470 |
| TestDoktrinMengikat | 7 | bersih lolos, plaintext secret ditolak, privileged container ditolak, verdict jujur, public path dilewati, sudo tidak disensor, rute baru dipindai penuh |
| TestKontrasDoktrinOnVsOff | 2 | payload SAMA: ON tolak / OFF lolos; OFF tidak laporkan doktrin |
| TestFailClosedDoktrin | 3 | registry None -> 503, modul absen -> 503, lint exception -> 503 |

Uji kontras adalah bukti terkuat: bila payload sama ditolak saat ON dan
diloloskan saat OFF, yang menolak memang lapisan doktrin, bukan MCL.

## REGRESI
| Suite | Hasil |
|---|---|
| test_constitutional_gate.py | 27/27 PASS (tidak berubah) |
| test_doctrine_validator.py | 32/32 PASS |
| tools/run_tests.py (penuh) | TOTAL 1000 · PASS 1000 · FAIL 0 · IMPORT-ERROR 0 |

985 -> 1000 = +15 tepat (uji baru). NOL regresi.

## CACAT YANG SAYA TEMUKAN & PERBAIKI SENDIRI
1. `List` belum di-import saat menambahkan `doctrine_hits: List[str]`.
   Ditemukan lewat `grep -n "List"` setelah py_compile lolos — py_compile
   TIDAK menangkap NameError yang baru muncul saat runtime.
2. test_12 versi pertama salah asumsi: mengharap `available is None`, padahal
   implementasi mengembalikan False (boolean). Uji diperbaiki, BUKAN kode
   dilonggarkan — `available=False` adalah semantik yang benar untuk "OFF".

## SISA BELUM
- README gerbang belum menyebut lapisan doktrin secara eksplisit
  (docstring modul SUDAH, README belum)
- Tahap 4: 7 prompt konstitusional ke agents
- Tahap 5: 5 scanner + 8 validator korpus 4

## PELAJARAN
1. SEBELUM membangun modul, jalankan `git ls-files | grep <kata>` dan
   `git log --oneline -3 -- <path>`. Tahap 3 sudah ada, hampir saya duplikasi.
2. `python3 -m py_compile` lolos TIDAK berarti kode jalan. NameError pada
   anotasi tipe baru muncul saat fungsi dieksekusi.
3. Uji kontras (ON vs OFF pada payload identik) adalah cara terbaik membuktikan
   lapisan mana yang benar-benar menolak.

Founder Sig: DHANI YULIAWAN
