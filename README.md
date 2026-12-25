# Lab Jaringan Kantor Kecil (Cisco Packet Tracer)

Simulasi jaringan dengan router 2911, switch 2960, 3 PC, dan 1 server.

<img width="958" height="488" alt="topologi" src="https://github.com/user-attachments/assets/d2219d08-be9b-4d95-84d0-ea49d8b1060e" />

## Yang dikonfigurasi
- DHCP untuk tiga jaringan
- DNS dan HTTP (kantor.local)
- VLAN 20 (Tamu), trunk, dan router-on-a-stick

## Tabel IP
| Jaringan | Alamat | Gateway |
|---|---|---|
| VLAN 1 | 192.168.1.0/24 | 192.168.1.1 |
| VLAN 20 | 192.168.20.0/24 | 192.168.20.1 |
| Ruang B | 192.168.2.0/24 | 192.168.2.1 |

## ACL (keamanan jaringan tamu)
Tamu (VLAN 20) hanya boleh mengakses DNS di server,
tetapi tidak boleh mengakses perangkat lain di jaringan 192.168.1.x.

Catatan: ping dari kantor ke tamu juga gagal, karena balasan
dari tamu ikut terblokir oleh ACL.

## Hasil uji
<img width="603" height="255" alt="hasil-ping" src="https://github.com/user-attachments/assets/db2bc501-a264-4808-a218-d084da4e5370" />
