# REKONSILIASI ANGKA EXTRACT v8 vs GIT TRACKED

Tanggal: 2026-12-05 03:08 WIB | Dasar: pengukuran langsung di `/root/MusGo-OS_2in1`

## PERTANYAAN
Extract Engine v8 melaporkan `repo_files = 7989`, sedangkan `git ls-files | wc -l` = **6742**.
Selisih 1.247 file. Apakah ada file hilang, atau alat ukurnya berbeda?

## PENGUKURAN
| Metrik | Nilai | Perintah |
|---|---|---|
| Git tracked | 6.742 | `git ls-files \| wc -l` |
| Semua file di disk (tanpa .git) | **7.989** | `find . -type f -not -path "./.git/*" \| wc -l` |
| .py tracked | 1.190 | `git ls-files "*.py" \| wc -l` |
| .py di disk | **1.190** | `find . -name "*.py" -not -path "./.git/*" \| wc -l` |

## KESIMPULAN
**Bukan data hilang. Bukan bug.** Extract v8 menghitung **file di disk** (termasuk file
untracked / di-ignore `.gitignore`), bukan file yang ter-commit.
Bukti: 7.989 cocok PERSIS dengan hitungan disk, dan .py cocok persis di kedua cara (1.190).

ATURAN PENGUTIPAN KE DEPAN:
- "Ukuran repo resmi" = **6.742 tracked** (yang bisa di-push/di-clone)
- "Isi workspace di disk" = **7.989** (termasuk artefak lokal & ignored)
Jangan menukar keduanya. Selisih 1.247 = file lokal/ignored, bukan modul baru yang belum commit.

**FOUNDER SIGN: DHANI YULIAWAN**
