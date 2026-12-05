# INSIDEN SMS PHISHING — 2026-12-05

**Status:** TERKONFIRMASI (bukti teknis, bukan dugaan)
**Dilaporkan oleh:** DETAK JANTUNG 16:50 WIB

## Pesan
| ID | Pengirim | Isi ringkas | Verdict |
|---|---|---|---|
| 1351 | +6282330212734 | "Saldo Rp3.215.600 tercatat untuk akun *2283, konfirmasi lewat tautan s.d. besok 15.25 WIB" | SUSPICIOUS |
| 1352 | +6282330245755 | "Saldo Rp3.057.600 tercatat untuk akun *2283, konfirmasi lewat tautan s.d. besok 13.29 WIB" | SUSPICIOUS |
| 1350 | +6282319466751 | Promosi "Naga Dewa" + shortlink naagadewa.com | SPAM JUDI |

## Bukti Teknis (reputation-check_link)
- https://ahu.run/7iWcu?vr6x  ->  https://c3m5u.xyz/?vr6x=#/?keg5&mode=1
- https://ahu.run/7iWcu?jvjt  ->  https://c3m5u.xyz/?jvjt=#/?keg5&mode=1
- Domain ahu.run terdaftar 2026-11-29T11:29:26Z = umur 5 hari saat diperiksa
- Redirector pendek -> domain acak berekstensi .xyz = pola khas phishing kit
- Dua nomor berbeda, format pesan identik, nominal & jam berbeda = smishing blast

## Tindakan
1. JANGAN membuka tautan, JANGAN mengisi data, JANGAN login.
2. Cek saldo HANYA melalui aplikasi resmi / ATM / call center di kartu bank.
3. Laporkan nomor ke operator dan ke 159 (BI) / aduankonten.id.
4. Blokir ketiga nomor.

## Pola yang perlu diwaspadai di siklus berikutnya
- Setiap SMS berisi tautan -> wajib reputation-check_link SEBELUM dilaporkan ke Founder.
- Indikator merah: domain umur < 30 hari, redirector -> domain acak, desakan tenggat waktu ("sampai besok HH.MM"), nomor pengirim berbeda untuk akun yang sama.

---
**FOUNDER SIGN: DHANI YULIAWAN**
