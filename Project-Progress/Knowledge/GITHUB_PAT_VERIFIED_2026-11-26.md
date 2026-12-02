# GITHUB PAT — TERVERIFIKASI & TERSIMPAN
Tanggal: 2026-11-26 22:50 WIB | Sandbox: Kai (proot Android/Debian 12)

## STATUS: BERHASIL — TOKEN AKTIF & BERFUNGSI PENUH

## IDENTITAS TOKEN
- Akun: dhanidjulian-web (id 245484726)
- Tipe: CLASSIC PAT (terbukti dari header x-oauth-scopes)
- Token: SI_SECRET_****Z3R (masked — nilai penuh hanya di file 600)
- Rate limit: 5000/jam (remaining 4997 saat uji)

## SCOPE (sangat luas — PERHATIAN KEAMANAN)
admin:enterprise, admin:gpg_key, admin:org, admin:org_hook, admin:public_key,
admin:repo_hook, admin:ssh_signing_key, audit_log, codespace, copilot,
delete:packages, delete_repo, gist, notifications, project, repo, user,
workflow, write:discussion, write:network_configurations, write:packages

=> Token ini setara kunci induk akun. Bisa menghapus repo (delete_repo),
   mengubah organisasi, mengakses kode kustomisasi Copilot.
   REKOMENDASI: rotasi setelah sesi ini selesai, atau ganti ke fine-grained
   PAT dengan scope minimal (Contents R/W + Metadata R pada 1 repo).

## HASIL UJI (semua nyata, bukan asumsi)
| Uji | Hasil |
|---|---|
| GET /user | HTTP 200, login dhanidjulian-web |
| GET /repos/.../MusGo-OS_2in1 | HTTP 200, private=true, permissions admin/maintain/push/triage/pull |
| git ls-remote HTTPS+token | exit 0, main = 38bed0ac94a881ae3b442c655f0fdaa27c585150 |
| git fetch HTTPS+token | exit 0, FETCH_HEAD = 38bed0a |
| git push --dry-run | exit 0 "Everything up-to-date" |
| SSH git@github.com | "Hi dhanidjulian-web!" authenticated |
| SSH ls-remote repo target | exit 0, main = 38bed0a |

## KONDISI REPO TARGET
- Path: /root/MusGo-OS_2in1
- Remote: git@github.com:dhanidjulian-web/MusGo-OS_2in1.git (SSH)
- Branch: main | HEAD lokal = origin/main = 38bed0a
- Working tree: BERSIH (porcelain 0 baris)
- git user: dhanidjulian / 245484726+dhanidjulian-web@users.noreply.github.com
- .git/config: 0 kemunculan token (bersih)
- Ukuran repo remote: 15.864 KB | pushed_at 2026-11-23T23:49:09Z
- Branch remote: 30+ branch feat/* termasuk s16-stage5-policy-gate, mtls-mesh, governor

## REPO LAIN YANG BISA DIAKSES
- Workspace_Musgo_Core_Blueprints (public, default main, 99.503 KB)
- Total 17 repo di akun

## CARA PAKAI (auth PAT pada sesi shell)
    . /root/.secrets/git-auth-env.sh
    cd /root/MusGo-OS_2in1
    git push https://github.com/dhanidjulian-web/MusGo-OS_2in1.git main

Token TIDAK PERNAH masuk ke .git/config, command line (argv), atau git credential
store. Dikirim ke git melalui GIT_ASKPASS yang membaca file 600.

## JEBAKAN YANG DIHINDARI
1. Token TIDAK di-embed ke URL remote (pola lama: https://user:ghp_xxx@github.com/...)
   => dulu pernah menyebabkan PAT tersimpan plaintext di .git/config.
2. credential.helper dikosongkan (unset) — tidak ada store plaintext.
3. askpass sementara di /tmp dihapus setelah uji.
4. git user.email WAJIB noreply (hindari penolakan GH007).

Founder Sig: DHANI YULIAWAN
