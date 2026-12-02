# SECURITY KB TAHAP 5b — 8 VALIDATOR ENTERPRISE

Tanggal: 2026-11-29
Commit: 1dcbba9 (ebe767b..1dcbba9 main->main)
Bukti server: git ls-remote origin refs/heads/main = 1dcbba9e6ff4bad232676c0bbc0deba232a09c38
Status: SELESAI & TERPUSH

## TEMUAN YANG MENGUBAH RENCANA (pola ke-5)

Korpus `4. ENTERPRISE SECURITY VALIDATOR` berisi 21 berkas .md:
5 scanner + 8 validator + 4 policy + 4 report. Semuanya ~14-15 KB.

Setelah diperiksa, SEMUANYA potongan korpus prosa PART 19-24, dan
NAMA BERKAS TIDAK COCOK DENGAN ISINYA:

| Nama berkas | Isi sebenarnya |
|---|---|
| zero_trust_validator.md | CRYPTOGRAPHY PHILOSOPHY |
| federation_validator.md | KERNEL SECURITY |
| replay_validator.md | AI SECURITY |
| observability_validator.md | MOBILE SECURITY |
| runtime_validator.md | AI WORKSPACE |
| orchestration_validator.md | BROWSER SECURITY |
| authentication_validator.md | RUNTIME SECURITY |
| authorization_validator.md | NETWORK SECURITY |

Grep kata spesifikasi (regex|def |class |return |rule_id|threshold):
0-2 hit per berkas. Tidak satu pun dapat dijalankan.

KONSEKUENSI: membangun validator berdasarkan NAMA akan menghasilkan 8 modul
yang memeriksa hal yang SALAH. Yang benar: baca isi, petakan ke kontrol nyata.

Pola kesalahan sama sudah 5x: admission_control (11-14), constitutional_gate
(11-29 pagi), prompt agent (Tahap 4), scanner (Tahap 5), validator (Tahap 5b).

## PERBEDAAN MENDASAR

    scanner   : mencari POLA BERBAHAYA yang ADA       -> Finding
    validator : mencari BUKTI KONTROL yang HILANG     -> ControlStatus

Keduanya diperlukan dan tidak saling menggantikan.

## 8 VALIDATOR, 40 KONTROL

| Validator | Kontrol | Fokus |
|---|---|---|
| authentication | 5 | TTL, hashing, MFA, rate limit, revokasi |
| authorization | 5 | default-tolak, scope, hak minimum, guard, admin |
| federation | 5 | mTLS, pinning, rotasi kunci, node id, node asing |
| observability | 5 | audit, hash chain, request id, masking, retensi |
| orchestration | 5 | batas iterasi, manusia, anggaran, isolasi, timeout |
| replay | 5 | nonce, jendela waktu, idempotensi, TTL, compare_digest |
| runtime | 5 | batas sumber daya, timeout, isolasi, fail-closed, kill switch |
| zero_trust | 5 | verifikasi berkelanjutan, tanpa trust implisit, skor, step-up, audit |

## DESAIN

- any-of multi-pola per kontrol: satu kontrol bisa dibuktikan banyak cara
- check_corpus(): validasi SELURUH pohon, karena satu kontrol bisa tersebar
  di banyak berkas (TTL di auth.py, deny-by-default di zt_config.yaml)
- check_text(): untuk UJI saja, bukan dasar menyimpulkan kepatuhan
- bukti menyertakan path + nomor baris + potongan teks

## FAIL-CLOSED (8 jalur -> ValidationError)

regex rusak | severity tak dikenal | control_id duplikat | kontrol tanpa pola
| validator tanpa kontrol | target bukan direktori | direktori tanpa berkas teks
| teks bukan str

## KEJUJURAN YANG DIWAJIBKAN (tertulis di modul)

Validator statis HANYA membuktikan KEHADIRAN TEKS, bukan kebenaran perilaku.
Hasil "missing" berarti "bukti tidak ditemukan", BUKAN "kontrol tidak ada" —
sebuah kontrol bisa ditulis dengan nama yang tidak dikenal validator.

## UJI DUA ARAH — 37/37 PASS

- ARAH POSITIF (20 uji): kode melanggar -> kontrol dinyatakan HILANG
- ARAH NEGATIF (8 uji): kode patuh -> TIDAK boleh ditandai hilang
- STRUKTUR (4), FAIL-CLOSED (8), HASIL (5), CORPUS NYATA (4)

Tanpa arah negatif, validator yang selalu bilang "hilang" tampak bekerja.
Tanpa arah positif, validator yang selalu bilang "ada" juga tampak bekerja.

## TIGA CACAT DITEMUKAN UJI (semua arah negatif)

1. ZT002 tidak mengenali kunci ber-kutip: 'deny_by_default': True
   YAML dan Python sama-sama memakai kutip -> pola harus toleran kutip.
2. AUTH001 — CACAT ENGINE NYATA: \b setelah session_ttl gagal cocok pada
   session_ttl_seconds karena '_' adalah karakter kata (tidak ada word
   boundary). Diperbaiki dengan menghapus \b penutup.
3. Dua sampel uji memang kurang kontrol (test_22 tanpa MFA, test_23 tanpa
   least_privilege/admin_only). UJI diperbaiki, ENGINE tidak dilonggarkan.

Membedakan cacat UJI dari cacat ENGINE adalah inti pekerjaan ini.
Melonggarkan engine agar uji hijau = melemahkan validator yang dibangun.

## BUKTI VALIDATOR MEMBEDAKAN (bukan selalu hijau)

| Target | ok/40 | ratio | compliant |
|---|---|---|---|
| security_domain | 40 | 1.00 | YA |
| apps/ecosystem/template_market | 7 | 0.17 | TIDAK |
| musgo_cli | 4 | 0.10 | TIDAK |
| SDK/typescript_sdk | 12 | 0.30 | TIDAK |

Contoh bukti nyata di security_domain:
- ZT002 deny_by_default -> egress_control (L6)
- ZT001 continuous_verification -> zero_trust (L17)
- AZ003 least_privilege -> enterprise_scanner/engine.py (L203)

## REGRESI

TOTAL 1092 | PASS 1092 | FAIL 0 | IMPORT-ERROR 0 | BERKAS TANPA TEST 1
Naik 1055 -> 1092 = +37 tepat (uji baru), NOL regresi.
"BERKAS TANPA TEST 1" = tests/integration/test_openai_ollama_e2e.py,
PRA-EKSISTING dari commit 8c09eca — BUKAN dari commit ini (diverifikasi
via git log + git ls-tree HEAD).

## BUG YANG DIPERBAIKI SENDIRI SAAT PENULISAN

ValidationResult.compliant mengindeks SEVERITY_ORDER[worst_missing] padahal
worst_missing mengembalikan "clean" saat tidak ada yang hilang — "clean"
BUKAN kunci SEVERITY_ORDER -> KeyError pada hasil yang justru paling sehat.
Bug yang SAMA dengan ScanResult.clean di Tahap 5. Ditangani eksplisit.

## SISA BELUM

- 4 policy + 4 report korpus 4 BELUM dipetakan
- README modul validator BELUM ada
- Validator BELUM disambungkan ke gateway / CI (masih alat manual)
- 3 temuan except: pass dari Tahap 5 BELUM diperbaiki

Founder Sig: DHANI YULIAWAN

---

## KOREKSI 2026-11-29 — "Anomali .state" ADALAH KESALAHAN SAYA

**Klaim sebelumnya (SALAH):** berkas `.state/state_security_kb_tahap5b_2026-11-29.json`
memuat field `pass` yang "kemungkinan ditulis tanpa kutip sehingga JSON tidak valid".

**Fakta terverifikasi:** JSON 100% VALID. `json.load()` sukses, 24 kunci (kini 25).
`regresi.pass == regresi.total` → True (1092 == 1092). Nol kerusakan.

**Akar:** lapisan tampilan tool menyamarkan nilai pada kunci bernama sensitif.
Kunci `pass` dianggap password → nilainya diganti `SI_SECRET_*` di layar.
Nilai sebenarnya int 1092. Saya membaca MASKING sebagai kerusakan berkas.

**Tindakan:** kunci `regresi.pass` di-rename menjadi `regresi.passed`
(nilai TIDAK berubah) + tambah kunci `catatan_masking`. Tujuan: audit visual
berikutnya tidak salah baca lagi.

**Aturan baru:** JANGAN simpulkan JSON rusak dari tampilan output tool.
Satu-satunya bukti adalah `python3 -c "import json; json.load(open(f))"`.
Bila nilai tampak `SI_SECRET_*`, itu masking — verifikasi dengan aritmetika.

Ini pola ke-7 "menarasikan status dari potongan output, bukan verifikasi".
Kali ini objeknya output tool, bukan git. Saya hampir menulis ulang berkas
yang sudah benar — dan itu akan MERUSAK artefak yang sah.
