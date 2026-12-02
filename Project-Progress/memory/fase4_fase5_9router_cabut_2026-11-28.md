FASE 4 + FASE 5 SELESAI & TERPUSH (2026-11-28) — MusGo-OS 2in1

COMMIT: 55ffafb (Fase 4, 13 berkas) → 5fb3197 (Fase 5, server.py __main__)
BUKTI PUSH: git ls-remote origin refs/heads/main = 5fb3197 = HEAD lokal. Tree bersih.

TEMUAN TERPENTING: server.py TIDAK punya __main__ → `python3 -m services.musgo_router.server`
keluar exit=0 TANPA listen → unit systemd musgo-router.service (yang SAYA buat di Fase 4)
akan mati senyap. Vaporware buatan sendiri. Ditemukan lewat uji langsung, bukan baca kode.
DIPERBAIKI: main() + __main__ guard + guard bind/port (return 2 fail-closed).

UJI LIVE 20128: health {"ok":true,"service":"musgo_router"} · /v1/models 200 data=[] failures=1
(fail-closed) · chat tanpa provider 502 · JSON rusak 400 · rute asing 404 · /v1/status
sandbox_gate=terpasang providers=[].

SUITE: 953/953 PASS, musgo_router 44/44 PASS.

PELAJARAN BARU (PENTING):
1. MODUL DENGAN FUNGSI build_server()/serve_forever() BELUM TENTU BISA DIJALANKAN.
   WAJIB cek: grep -c "__main__" <file>. 0 = tidak bisa `python3 -m`.
   Uji langsung: `timeout 5 python3 -m <modul>` → exit 0 tanpa listener = vaporware.
2. Saat MEMBUAT unit systemd, WAJIB uji ExecStart-nya lebih dulu:
   `timeout 5 <ExecStart>` lalu probe port. Jangan tulis unit untuk entrypoint
   yang belum terbukti listen.

SISA: provider BYOK belum di-set (chat end-to-end belum pernah sukses),
streaming SSE belum, autostart permanen butuh VPS S1 menuju S16.
