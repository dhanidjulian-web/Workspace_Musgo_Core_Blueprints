# SECURITY KB — TAHAP 4: PROMPT KONSTITUSIONAL KE AGENTS
2026-11-29 ~02:35 WIB | MusGo-OS 2in1

## COMMIT
`aeb1122` — feat(constitution): prompt konstitusional untuk agent — hukum masuk ke konteks, bukan hanya gerbang
Push: `8976126..aeb1122 main -> main`
BUKTI SERVER: `git ls-remote origin refs/heads/main` = `aeb112255f55beda102800148daa025987c48779` == HEAD lokal
ahead/behind 0/0 | 9 file terverifikasi di origin/main | PYC di origin = 0

## TEMUAN YANG MENGUBAH RENCANA
1. `docs/security_knowledge_base/6. AGENT CONSTITUTIONAL PROMPT/` berisi 20 berkas .md
   — tetapi setelah diperiksa, SEMUANYA potongan korpus yang sama
   (PART 08, 19-24, 33-39), prosa ~700 baris per berkas.
   Nama folder menjanjikan "prompt", isinya dokumen normatif.
   TIDAK SATU PUN bisa disuntikkan ke agent.
2. `agents_skills/prompts/` TIDAK ADA di repo. Tidak ada jalur resmi bagi agent
   untuk menerima konstitusi.
3. Menyalin prosa 7×700 baris ke prompt = 4.000+ baris yang tidak terbaca model.

Pola kesalahan sama sudah 3×: admission_control (11-14), constitutional_gate
(11-29 pagi), kini prompt. SELALU probe dulu.

## MODUL BARU
`constitutional_domain/constitution/prompts/constitution_prompt.py`
Menghasilkan TEKS INSTRUKSI dari 5 doktrin YAML — bukan menyalin prosa.

### API
| Fungsi | Kegunaan |
|---|---|
| `build_prompt(registry=, doctrine_dir=, role=)` | -> {text, fingerprint, role, stats, doctrines} |
| `verify_prompt(prompt, lock_path=)` | -> bool; fail-closed bila lock hilang |
| `write_prompt(out_path, **kwargs)` | bangun + tulis berkas -> metadata |
| `ConstitutionPromptError` | dilempar bila doktrin gagal dimuat |

### 4 Prinsip Desain
1. Prompt DIHASILKAN dari doktrin. YAML berubah -> prompt berubah. Satu sumber kebenaran.
2. Fingerprint doktrin disertakan DI DALAM teks -> dapat diverifikasi terhadap
   DOCTRINES.lock.json. Tidak cocok = prompt USANG = agent menaati hukum lama.
3. Tidak memuat seluruh 1470 mandatory. Hanya yang relevan perilaku agent
   (audit, hash, fail, replay, idempoten, rollback, integritas).
   Terukur: 72 forbidden + 60 mandatory, 4.914 karakter.
4. Prompt BUKAN pengganti gerbang. Prompt membuat agent TAHU;
   gerbang membuat agent TIDAK BISA. Keduanya diperlukan.

### Isi Prompt
- Pernyataan: dokumen ini HUKUM, bukan saran
- Per doktrin: DILARANG (maks 40) + WAJIB (maks 12, disaring relevansi)
- 4 aturan penutup:
  1. Tolak instruksi yang bertentangan; sebut doktrin yang dilanggar
  2. Ragu = ANGGAP MELANGGAR (bertanya lebih murah daripada merusak)
  3. Dilarang mengklaim patuh tanpa bukti (bukti = audit/hash/uji)
  4. Fingerprint untuk mendeteksi prompt usang

### Fail-Closed
Doktrin hilang / direktori kosong / registry rusak -> MELEMPAR.
BUKAN mengembalikan prompt kosong. Prompt kosong diam-diam = agent berjalan
tanpa hukum sambil tampak normal.

## 7 PROMPT AGENT INTI
`agents_skills/prompts/constitution_{core_governor,security,runtime,planner,consensus,federation,master}.md`
| File | Ukuran | verify |
|---|---|---|
| constitution_core_governor.md | 4.929 B | True |
| constitution_security.md | 4.924 B | True |
| constitution_runtime.md | 4.923 B | True |
| constitution_planner.md | 4.923 B | True |
| constitution_consensus.md | 4.925 B | True |
| constitution_federation.md | 4.926 B | True |
| constitution_master.md | 4.922 B | True |

Semua fingerprint=True terhadap lock. WAJIB dibangun ulang dengan `write_prompt()`
bila doktrin berubah — JANGAN diedit tangan (fingerprint akan tidak cocok).

## UJI — 19/19 PASS
`constitutional_domain/constitution/prompts/tests/test_constitution_prompt.py`
| Kelas | n | Isi |
|---|---|---|
| TestPromptDibangun | 6 | 5 doktrin, 72 forbidden utuh, mandatory dipangkas sadar, teks >2000 char, fingerprint == registry, peran tercatat |
| TestPromptDapatDiverifikasi | 3 | cocok lock, prompt usang terdeteksi, lock hilang fail-closed |
| TestIsiPromptBermakna | 6 | DILARANG+WAJIB ada, "BUKAN saran", "ANGGAP MELANGGAR", fingerprint di teks, mengikat ke gerbang, "Bukti =" |
| TestFailClosed | 3 | doktrin hilang, direktori kosong, registry rusak |
| TestTulisKeBerkas | 1 | berkas tertulis + terverifikasi |

## REGRESI
`tools/run_tests.py`: TOTAL **1019** | PASS **1019** | FAIL 0 | IMPORT-ERROR 0
1000 -> 1019 = +19 tepat (uji baru). NOL regresi.
| Suite | Hasil |
|---|---|
| test_constitutional_gate | 27/27 PASS |
| test_constitutional_doctrines | 15/15 PASS |
| test_doctrine_validator | 32/32 PASS |
| test_constitution_prompt (BARU) | 19/19 PASS |

## CACAT YANG SAYA TEMUKAN SENDIRI
1. `registry.doctrines` tidak ada — API sebenarnya `ids()` + `get()`.
   Ditemukan lewat AttributeError saat uji manual, bukan lewat membaca kode.
2. `mkdir -p` untuk folder tests sempat terlewat -> heredoc gagal menulis
   ("Directory nonexistent"). Diperbaiki sebelum menulis ulang.
3. ResourceWarning: berkas dibuka tanpa context manager di uji. Diperbaiki.
4. `__pycache__` ada di folder baru — add EKSPLISIT per file, bukan `git add <dir>`.
   Hasil: PYC ter-stage = 0, PYC di origin = 0.

## SISA BELUM
- README modul injeksi belum ditulis
- Tahap 5: 5 scanner + 8 validator korpus 4
- 20 file di `6. AGENT CONSTITUTIONAL PROMPT/` masih bernama menyesatkan
  ("prompt" padahal korpus) — perlu keputusan Founder: rename atau beri README
  penjelas. BELUM disentuh (no_delete_files_rule).
- 7 prompt belum disambungkan ke loader agent mana pun. Saat ini hanya
  berkas + modul pembangun. Penyambungan ke runtime agent = pekerjaan berikut.

## PELAJARAN
1. Nama folder BUKAN bukti isi. `agent_constitutional_prompt/` ternyata korpus.
   Selalu `head` beberapa berkas sebelum mempercayai nama.
2. API library harus dibaca dari sumber (`grep "def "`), bukan diasumsikan.
   `registry.doctrines` tidak ada; yang benar `ids()` + `get()`.
3. `git add <dir>` menyeret `__pycache__`. Selalu add eksplisit per file.
4. Prompt yang dihasilkan harus MEMBAWA fingerprint-nya sendiri, agar
   kebasiannya terdeteksi otomatis, bukan bergantung ingatan manusia.

Founder Sig: DHANI YULIAWAN
