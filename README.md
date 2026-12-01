# DualChat — Perbandingan TCP vs UDP pada Application Layer

Aplikasi perpesanan instan (**DualChat**) untuk Project Based Learning 2 mata kuliah **Jaringan Komputer** (Teknik Informatika, FILKOM Universitas Brawijaya). Proyek ini dirancang agar **satu logika Application Layer yang identik** dapat dijalankan di atas dua protokol *Transport Layer* yang berbeda: **TCP (`SOCK_STREAM`)** dan **UDP (`SOCK_DGRAM`)**, lengkap dengan **End-to-End Encryption (E2EE) AES-256-CBC**.

Dengan beban kerja (*workload*) dan format pesan aplikasi yang sama persis, karakteristik kedua protokol dapat dibandingkan secara *apple-to-apple* menggunakan **Wireshark** dan **log CSV** (3-way handshake vs 0-RTT, header overhead, RTT, throughput, packet loss, serta perbandingan payload plaintext vs terenkripsi).

---

## Struktur Proyek

```text
DualChat/
├── chat_core.py       # Format pesan JSON, encode/decode, StreamFramer, CsvLogger, logika inti server
├── transport.py       # TcpTransport & UdpTransport (lokasi seluruh kode socket TCP/UDP Python)
├── server.py          # Server chat multi-protokol (--proto tcp|udp|both)
├── client.py          # Client interaktif CLI (--proto tcp|udp)
├── benchmark.py       # Client otomatis dengan workload deterministik (--mode ping|msg)
├── web_ui.py          # Dashboard Web Studio (Chat Arena, Benchmark Lab, Wire Visualizer, CSV Explorer)
├── lib/               # Client mobile/desktop Flutter dengan raw TCP/UDP socket & E2EE AES-256-CBC
│   ├── main.dart
│   ├── models/
│   ├── screens/       # chat_screen.dart, profile_screen.dart
│   ├── services/      # dualchat_client.dart, encryption_service.dart, chat_storage_service.dart
│   └── widgets/
├── tests/             # Unit & integration test Python (unittest)
├── test/              # Unit & widget test Flutter (flutter test)
└── README.md
```

---

## Spesifikasi Protokol Aplikasi & Framing

### 1. Format Pesan (JSON UTF-8)
Setiap pesan yang dikirim melalui jaringan adalah objek JSON terenkode UTF-8 dengan 5 *field* wajib:

| Field  | Tipe    | Deskripsi                                                                 |
| :----- | :------ | :------------------------------------------------------------------------ |
| `type` | `str`   | `"JOIN"` \| `"ACK_JOIN"` \| `"MSG"` \| `"PING"` \| `"PONG"` \| `"LEAVE"` \| `"ERR"` |
| `seq`  | `int`   | Nomor urut pesan per pengirim, dimulai dari `0`, naik `1` setiap pesan    |
| `ts`   | `float` | Timestamp `time.time()` saat pesan dibuat oleh pengirim                   |
| `user` | `str`   | Username pengirim                                                         |
| `data` | `str`   | Isi pesan / ciphertext `[ENC:<IV_Base64>:<Cipher_Base64>]` (`""` untuk kontrol) |

### 2. Perbedaan Framing: TCP vs UDP
Implementasi perbedaan batas pesan berada di [transport.py](transport.py), [chat_core.py](chat_core.py), dan [dualchat_client.dart](lib/services/dualchat_client.dart):

1. **TCP (`SOCK_STREAM`, Port `5000`) — Byte Stream dengan Delimiter `\n`**:
   - TCP mengalir sebagai *byte-stream* tanpa batas pesan bawaan.
   - Setiap pesan JSON diakhiri byte newline `\n` (`0x0A`); newline di dalam `data` di-*escape* otomatis oleh `json.dumps()`.
   - Penerima menggunakan [`StreamFramer`](chat_core.py) (Python) dan `_tcpBuffer` (Flutter) untuk merakit potongan chunk menjadi JSON utuh per baris.
2. **UDP (`SOCK_DGRAM`, Port `5001`) — Satu Datagram = Satu Pesan**:
   - Satu pemanggilan `sendto()` mengirim satu pesan JSON utuh (tanpa delimiter `\n`), dan `recvfrom(65535)` membaca satu datagram utuh.
   - Tidak ada retransmisi atau *acknowledgment* di lapisan transport; deteksi selisih urutan (`seq`) dilakukan di Application Layer.

### 3. Keamanan Payload (E2EE AES-256-CBC)
Pada klien Flutter ([encryption_service.dart](lib/services/encryption_service.dart)), isi pesan obrolan (DM & Grup) dienkripsi menggunakan **AES-256-CBC (PKCS7)** dengan kunci turunan per kanal (`channelId`) dan IV acak 16-byte sebelum dikirim melalui socket TCP maupun UDP.

---

## Panduan Lokasi Kode Kunci

| Konsep Jaringan Komputer | Lokasi File & Simbol |
| :--- | :--- |
| **Inisialisasi Socket Server TCP (`SO_REUSEADDR`, `bind`, `listen`, `accept`)** | `TcpTransport.server_listen` & `TcpTransport._accept_loop` di [transport.py](transport.py) |
| **3-Way Handshake Client TCP (`connect`)** | `TcpTransport.client_connect` di [transport.py](transport.py) |
| **Framing Byte-Stream TCP (`\n` buffer)** | `StreamFramer` di [chat_core.py](chat_core.py) & `TcpTransport._client_reader_loop` di [transport.py](transport.py) |
| **Inisialisasi Socket Server UDP (tanpa `listen`/`accept`)** | `UdpTransport.server_listen` di [transport.py](transport.py) |
| **Inisialisasi Client UDP (tanpa handshake)** | `UdpTransport.client_connect` di [transport.py](transport.py) |
| **Logika Server Identik (bebas percabangan protokol)** | `ChatServerEngine` ([chat_core.py](chat_core.py)) & `ProtocolServerWorker` ([server.py](server.py)) |
| **Klien Flutter Raw Socket TCP/UDP & E2EE** | [dualchat_client.dart](lib/services/dualchat_client.dart) & [encryption_service.dart](lib/services/encryption_service.dart) |

---

## Cara Menjalankan

### 1. Menjalankan Server Backend (TCP Port 5000 & UDP Port 5001)
```bash
python3 server.py --proto both --host 0.0.0.0 --tcp-port 5000 --udp-port 5001
```
Server mencatat log trafik ke `results/server_tcp.csv` dan `results/server_udp.csv`. Tekan `Ctrl+C` untuk menghentikan server dengan rapi.

### 2. Menjalankan Aplikasi Klien Mobile / Desktop (Flutter)
Pastikan server berjalan terlebih dahulu (`--host 0.0.0.0` agar bisa diakses emulator maupun HP di Wi-Fi yang sama):
```bash
# Jalankan langsung dari source code:
flutter pub get
flutter run

# Atau build / install file APK siap pakai:
flutter build apk --release
adb install build/app/outputs/flutter-apk/app-release.apk
```
> **Catatan Koneksi:**
> - **Android Emulator:** Alamat `127.0.0.1` / `localhost` otomatis dipetakan ke host gateway emulator `10.0.2.2` oleh [dualchat_client.dart](lib/services/dualchat_client.dart) sehingga trafik langsung melewati interface `lo` laptop untuk direkam di Wireshark (`tcp.port == 5000 || udp.port == 5001`).
> - **HP Fisik (LAN / Wi-Fi):** Isi field Host/IP pada halaman Profil di aplikasi dengan alamat IP laptop tempat `server.py` berjalan.

### 3. Menjalankan Web UI Studio (Browser Dashboard)
Pastikan port `5000`/`5001` tidak sedang dipakai proses lain, lalu jalankan:
```bash
python3 web_ui.py --ui-port 8080 --tcp-port 5000 --udp-port 5001
```
Buka **`http://127.0.0.1:8080`** di browser untuk mengakses Chat Studio, Benchmark Lab (TCP vs UDP), Wire Framing Visualizer, dan CSV Explorer.

### 4. Menjalankan Client Interaktif CLI (Terminal)
```bash
# Terminal 1 (Alice - TCP)
python3 client.py --proto tcp --host 127.0.0.1 --port 5000 --user alice

# Terminal 2 (Bob - UDP)
python3 client.py --proto udp --host 127.0.0.1 --port 5001 --user bob
```
Perintah di CLI: ketik pesan lalu `Enter` untuk mengirim, `/ping` untuk mengukur RTT, atau `/quit` untuk keluar (`LEAVE`).

---

## Menjalankan Benchmark Otomatis

Pastikan `server.py --proto both` sudah berjalan (atau gunakan tab **Benchmark Lab** di `web_ui.py`).

### A. Benchmark RTT (`--mode ping`)
```bash
python3 benchmark.py --proto tcp --mode ping --count 200 --interval 0.01 --scenario S1 --run 1
python3 benchmark.py --proto udp --mode ping --count 200 --interval 0.01 --scenario S1 --run 1
```

### B. Benchmark Throughput & Loss (`--mode msg`)
Jalankan **receiver** lebih dulu di Terminal 1, lalu **sender** di Terminal 2:
```bash
# TCP
python3 benchmark.py --proto tcp --mode msg --role receiver --count 200 --size 64 --scenario S2 --run 1
python3 benchmark.py --proto tcp --mode msg --role sender --count 200 --size 64 --interval 0.005 --scenario S2 --run 1

# UDP
python3 benchmark.py --proto udp --mode msg --role receiver --count 200 --size 64 --scenario S2 --run 1
python3 benchmark.py --proto udp --mode msg --role sender --count 200 --size 64 --interval 0.005 --scenario S2 --run 1
```
Output CSV tersimpan otomatis di folder `results/`.

---

## Menjalankan Pengujian Otomatis

```bash
# Pengujian protokol & server-client Python (23 tests)
python3 -m unittest discover tests -v

# Pengujian unit, enkripsi E2EE, dan widget Flutter (26 tests)
flutter test
```
