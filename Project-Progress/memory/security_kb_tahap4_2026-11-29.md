SECURITY KB TAHAP 4 — SELESAI & TERPUSH (2026-11-29 ~02:35 WIB)

COMMIT aeb1122 | Push 8976126..aeb1122 main->main
BUKTI SERVER: git ls-remote = aeb112255f55beda102800148daa025987c48779 == HEAD lokal
ahead/behind 0/0 | 9 file di origin/main | PYC di origin = 0

## TEMUAN
1. Folder docs/security_knowledge_base/6. AGENT CONSTITUTIONAL PROMPT/ berisi 20 file,
   SEMUA potongan korpus sama (PART 08, 19-24, 33-39), prosa ~700 baris.
   Nama menyesatkan — BUKAN prompt siap pakai.
2. agents_skills/prompts/ TIDAK ADA di repo. Gap nyata.
3. Menyalin prosa 7x700 baris = 4000+ baris, tidak terbaca model.

## MODUL BARU
constitutional_domain/constitution/prompts/constitution_prompt.py
- build_prompt(registry=, doctrine_dir=, role=) -> {text, fingerprint, role, stats, doctrines}
- verify_prompt(prompt, lock_path=) -> bool (fail-closed bila lock hilang)
- write_prompt(out_path, **kwargs) -> metadata
- ConstitutionPromptError

4 PRINSIP:
1. Prompt DIHASILKAN dari doktrin YAML (bukan salin prosa) — satu sumber kebenaran
2. Fingerprint disertakan DALAM teks -> deteksi prompt usang otomatis
3. Tidak memuat 1470 mandatory; hanya relevan perilaku agent. Hasil: 72 forbidden + 60 mandatory, 4.914 char
4. Prompt BUKAN pengganti gerbang. Prompt = agent TAHU; gerbang = agent TIDAK BISA

FAIL-CLOSED: doktrin hilang/direktori kosong/registry rusak -> MELEMPAR,
bukan prompt kosong. Prompt kosong diam-diam = agent tanpa hukum tapi tampak normal.

## 7 PROMPT AGENT (agents_skills/prompts/)
constitution_{core_governor,security,runtime,planner,consensus,federation,master}.md
~4.923 B masing-masing, SEMUA verify=True terhadap DOCTRINES.lock.json.
WAJIB dibangun ulang dengan write_prompt() bila doktrin berubah — JANGAN edit tangan.

## UJI 19/19 PASS
constitutional_domain/constitution/prompts/tests/test_constitution_prompt.py
dibangun 6 | dapat diverifikasi 3 | isi bermakna 6 | fail-closed 3 | tulis berkas 1

## REGRESI
tools/run_tests.py TOTAL 1019 PASS 1019 FAIL 0 IMPORT-ERROR 0
1000 -> 1019 = +19 tepat. NOL regresi.
test_constitutional_gate 27/27 | test_constitutional_doctrines 15/15 |
test_doctrine_validator 32/32 | test_constitution_prompt 19/19

## CACAT DIPERBAIKI SENDIRI
1. registry.doctrines tidak ada — API benar: ids() + get()
2. mkdir -p folder tests terlewat -> heredoc gagal
3. ResourceWarning: berkas tanpa context manager
4. __pycache__ ada -> add EKSPLISIT per file. PYC staged 0, PYC origin 0

## SISA
README modul injeksi belum | Tahap 5 (5 scanner + 8 validator korpus 4) |
20 file bernama menyesatkan (rename/README, butuh izin) |
7 prompt BELUM disambungkan ke loader agent — baru berkas + pembangun

## PELAJARAN
1. Nama folder BUKAN bukti isi. head beberapa berkas sebelum percaya nama.
2. API library dari sumber (grep "def "), bukan asumsi.
3. git add <dir> menyeret __pycache__. Add eksplisit per file.
4. Prompt yang dihasilkan harus MEMBAWA fingerprint sendiri -> kebasian terdeteksi
   otomatis, tidak bergantung ingatan manusia.

Founder Sig: DHANI YULIAWAN
