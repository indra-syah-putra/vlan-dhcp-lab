# VLAN Trunk & DHCP Lab

Praktikum konfigurasi **VLAN Trunking (802.1Q)** dan **DHCP Server** menggunakan Cisco Packet Tracer.

## 📁 Isi Repo

| File | Deskripsi |
|------|-----------|
| `VLAN Trunk & DHCP 1.1.pkt` | File topologi Cisco Packet Tracer |
| `Makalah Jaringan Komputer.pdf` | Laporan / makalah jaringan komputer |

## 🧱 Topologi

Topologi terdiri dari:

- **Switch** — dikonfigurasi dengan VLAN Trunking (802.1Q)
- **Beberapa VLAN** — memisahkan segmen jaringan secara logis
- **DHCP Server** — memberikan alamat IP secara otomatis ke client

## ⚙️ Konfigurasi

### VLAN

- Membuat VLAN ID untuk setiap segmen
- Mengatur port access dan port trunk antar switch
- Mengaktifkan trunking menggunakan protokol 802.1Q

### DHCP

- Konfigurasi DHCP server/pool
- DHCP Relay (jika diperlukan untuk antar VLAN)

> Detail lengkap ada di [Makalah Jaringan Komputer.pdf](Makalah%20Jaringan%20Komputer.pdf)

## 🛠️ Requirements

- **Cisco Packet Tracer** 8.x atau lebih baru
- Basic knowledge of VLAN & DHCP concepts

## 🚀 Cara Menggunakan

1. Clone repo ini
2. Buka file `.pkt` dengan Cisco Packet Tracer
3. Klik **Simulation Mode** atau **Realtime Mode** untuk melihat jalannya jaringan
4. Cek DHCP client mendapatkan IP dari server

## 📜 Lisensi

Distribusi di bawah lisensi **MIT License**. Lihat [LICENSE](LICENSE) untuk detail lengkap.
