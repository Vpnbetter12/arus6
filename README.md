# Arus

Panel akun proxy **VLESS / Trojan / Shadowsocks** yang berjalan di Cloudflare Workers.
Deploy sekali ke akun Cloudflare kamu sendiri, lalu buka panelnya di `https://<worker-kamu>.workers.dev/sub`
(atau domain kamu sendiri) untuk mengambil akun dan link subscription.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/HisyamMahfuDz/Arus)

## Fitur panel

- Daftar akun berbentuk kartu: bendera + nama negara, organisasi, badge protokol/TLS, ip:port.
- **Cek ping** per akun dan **Cek semua** di halaman (paralel) — latensi diukur langsung oleh
  worker ke proxy, tampil sebagai pill berwarna + gauge kecepatan.
- Filter negara (chip cepat ID/SG/JP/KR/US), protokol, port 443/80, limit, pencarian
  organisasi/IP, urutan API atau nama A–Z, pagination 10 akun per halaman.
- Salin akun / salin semua di halaman, tema gelap, ramah HP dan desktop.
- Link subscription mengikuti filter yang dipilih dan bisa dibagikan lewat parameter URL
  (`?cc=&vpn=&format=&limit=&port=`).

## Deploy sekali klik

Klik tombol **Deploy to Cloudflare** di atas. Cloudflare akan menyalin repo ini ke akun
GitHub kamu, lalu men-deploy-nya sebagai Worker di akun Cloudflare kamu. Setelah selesai,
panelmu ada di `https://arus.<subdomain-kamu>.workers.dev/sub`.

> [!WARNING]
> **Kena "Error 1101" setelah deploy pertama?** Itu kekhasan state worker baru di sisi
> Cloudflare, bukan cacat kode. Hapus worker-nya lalu deploy ulang dari nol — biasanya
> langsung normal. Detailnya di [Troubleshooting](#troubleshooting).

## Install manual

### Cara 1 — Wrangler (CLI)

Butuh Node.js dan akun Cloudflare (gratis cukup).

```bash
git clone https://github.com/HisyamMahfuDz/Arus.git
cd Arus
npx wrangler login
npx wrangler deploy
```

Wrangler akan mencetak URL worker kamu. Buka `<url>/sub` untuk panelnya.

### Cara 2 — Dashboard Cloudflare (paste kode)

1. Buka [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages** → **Create** → **Worker**.
2. Beri nama, misalnya `arus`, lalu **Deploy** (kode contoh tidak masalah).
3. Klik **Edit code**, hapus isi editor, lalu paste seluruh isi file
   [`_worker.js`](_worker.js) dari repo ini.
4. Klik **Deploy**. Panel ada di `https://arus.<subdomain-kamu>.workers.dev/sub`.

## Pakai domain sendiri

Domain harus sudah terdaftar di akun Cloudflare yang sama.

- **Lewat dashboard:** Workers & Pages → worker `arus` → **Settings** → **Domains & Routes**
  → **Add** → **Custom domain** → masukkan `arus.domainkamu.com`.
- **Lewat `wrangler.toml`:** aktifkan blok `routes` yang sudah disiapkan sebagai contoh
  di file tersebut, ganti dengan domain kamu, lalu `npx wrangler deploy` lagi.

Akun yang dihasilkan panel otomatis memakai domain yang sedang kamu buka, jadi tidak ada
yang perlu diubah di kode.

## Konfigurasi

Semua opsional; tanpa konfigurasi apa pun Arus langsung jalan memakai daftar proxy bawaan
repo ini (`proxyList.txt` + `kvProxyList.json`).

| Variabel | Default | Keterangan |
| --- | --- | --- |
| `PRX_BANK_URL` | `proxyList.txt` repo ini | URL daftar proxy kamu sendiri. Lihat bagian "Mengganti daftar proxy". |
| `KV_PRX_URL` | `kvProxyList.json` repo ini | URL daftar proxy per negara kamu sendiri (untuk path `/ID`, `/SG`, dst). |
| `REVERSE_PRX_TARGET` | `example.com` | Target reverse proxy untuk request biasa ke root worker. |

Atur variabel di `wrangler.toml` bagian `[vars]` (contohnya sudah disiapkan di file
tersebut) atau lewat dashboard → worker `arus` → Settings → Variables, lalu deploy ulang.

Parameter query API `/api/v1/sub` juga menerima `prx-list=<url>` untuk daftar proxy
sementara dan `domain=<host>` untuk memaksa host akun.

## Mengganti daftar proxy

Ada dua cara memakai daftar proxy milikmu sendiri:

**Cara 1 — env var (tanpa mengubah kode).** Taruh file daftar proxy kamu di tempat yang
bisa diakses publik lewat URL mentah (raw), misalnya repo GitHub publik kamu, lalu arahkan
variabelnya:

```toml
[vars]
PRX_BANK_URL = "https://raw.githubusercontent.com/USERNAME/REPO/main/proxyList.txt"
KV_PRX_URL = "https://raw.githubusercontent.com/USERNAME/REPO/main/kvProxyList.json"
```

Worker mengambil daftar itu lewat `fetch` setiap kali dibutuhkan, jadi URL-nya **wajib
bisa dibuka publik tanpa login** (GitHub raw, GitLab raw, dsb). Repo privat tidak akan
terbaca. Setelah mengubah variabel, deploy ulang (`npx wrangler deploy`) atau simpan
lewat dashboard.

**Cara 2 — edit file di fork kamu.** Tombol Deploy to Cloudflare otomatis membuat salinan
repo ini di akun GitHub kamu. Edit `proxyList.txt` dan `kvProxyList.json` di salinan itu,
lalu arahkan `PRX_BANK_URL`/`KV_PRX_URL` (Cara 1) ke raw URL salinanmu, misalnya
`https://raw.githubusercontent.com/USERNAME/Arus/main/proxyList.txt`. Setelah itu setiap
kamu push perubahan daftar, worker langsung membaca versi terbarunya tanpa deploy ulang.
Alternatifnya, ubah dua konstanta `PRX_BANK_URL` dan `KV_PRX_URL` di bagian atas
`_worker.js` pada fork kamu ke URL daftarmu.

### Format `proxyList.txt`

Satu proxy per baris: `IP,port,CC,Org` — kode negara 2 huruf, nama organisasi sebaiknya
tanpa koma.

```text
176.97.66.175,443,AE,3NT Solutions LLP
94.177.8.10,443,AT,Alwyzon
36.95.152.58,12137,ID,PT Telekomunikasi Indonesia
```

### Format `kvProxyList.json`

Objek JSON: kunci = kode negara, nilai = array string `"IP:port"`. Dipakai untuk path
negara seperti `/ID` atau `/SG` (worker memilih satu proxy acak dari negara itu).

```json
{
  "ID": ["36.95.152.58:12137"],
  "SG": ["138.2.74.219:28616", "168.138.165.174:443"]
}
```

## Catatan pemakaian

- **Mux harus MATI.** Worker ini tidak mendukung mux; di XrayNG/v2rayNG matikan
  "Enable Mux" (atau set concurrency 0), kalau tidak koneksi putus dengan status EOF.
- Impor `vless://` / `trojan://` / `ss://` dari panel bisa langsung ditempel ke aplikasi klien.
- **Format subscription** — isinya sama, beda kemasan:
  - **Raw**: daftar URI polos, satu baris satu akun. Cocok salin-tempel manual.
  - **V2Ray**: daftar yang sama dibungkus base64. Ini format subscription standar —
    tempel link-nya sekali di aplikasi sebagai subscription, semua akun masuk sekaligus
    dan bisa di-refresh berkala.
- Angka ms di panel adalah latensi dari server Cloudflare ke proxy, bukan dari HP kamu —
  pakai sebagai patokan memilih akun saja.
- Daftar proxy publik berubah seiring waktu; proxy yang mati bisa dibersihkan dengan
  mengetes endpoint `/check?target=IP:PORT` lalu menghapus barisnya dari `proxyList.txt`.
  Repo ini juga punya workflow **Bersihkan daftar proxy**
  (`.github/workflows/clean-proxy-list.yml`) yang tiap Senin mengetes semua proxy dari
  GitHub Actions dan membuang yang mati dua kali tes — fork kamu ikut bersih otomatis.
  Bisa juga dijalankan manual lewat tab Actions → *Bersihkan daftar proxy* → *Run workflow*.
- Badge **ISP** di kartu panel berarti organisasi proxy terdeteksi ISP/telekomunikasi
  dari namanya (heuristik nama organisasi, bukan verifikasi jenis IP). Filter
  **ISP saja** di panel menyaring kartu berbadge itu. Urutan **Tercepat** mengurutkan
  kartu dari hasil cek ping terkecil — tekan *Cek semua* dulu.

## Panduan setting klien

Berlaku umum untuk XrayNG/v2rayNG, DarkTunnel, Kentang Clash (Clash), dan klien
VLESS/Trojan/Shadowsocks lain. Nama menu tiap aplikasi beda-beda; cari istilah yang mirip.

1. **Mux MATI** (wajib). Worker tidak mendukung mux. Di pengaturan klien matikan
   "Enable Mux" / set mux concurrency 0. Kalau nyala, koneksi putus dengan status EOF.
2. **Split routing** — situs Indonesia & jaringan lokal langsung (direct), luar negeri
   lewat proxy. Bila klien mendukung aturan routing:
   - `geoip:private` → direct (LAN tidak masuk tunnel),
   - kategori Indonesia (mis. `geosite:category-id` / aturan negara ID di klien kamu) → direct,
   - sisanya → proxy.
   Hasilnya: aplikasi lokal tetap cepat, yang diblokir/dibatasi wilayah tetap lewat proxy.
3. **DNS anti-bocor.** Pakai DNS-over-HTTPS di dalam klien, misalnya
   `https://1.1.1.1/dns-query`, dan aktifkan opsi pencegahan bocor DNS/IPv6 bila ada
   (istilahnya beda-beda: *DNS leak protection*, *block IPv6*, *fake DNS*). Tanpa ini,
   query DNS bisa lolos di luar tunnel walau trafiknya lewat proxy.
4. **TLS fingerprint (uTLS).** Bila klien menyediakan pilihan fingerprint, pilih
   **Chrome** supaya handshake TLS menyerupai browser biasa.
5. **Fragment / ECH.** Bila jaringanmu menyaring SNI (koneksi TLS ke worker sering
   gagal/reset padahal akun lain jalan), coba aktifkan **fragment** atau **ECH** bila
   klien mendukungnya. Ini opsional — matikan lagi kalau malah bikin lambat.
6. **IP diblokir layanan?** Proxy publik dipakai banyak orang; sebagian layanan
   menolak IP datacenter/proxy. Ganti akun atau negara lain dari panel (SG/ID/JP
   biasanya paling enak dari Indonesia), atau saring badge **ISP** untuk peluang
   lolos yang lebih besar. Akun yang kemarin jalan bisa saja hari ini ditolak —
   itu normal untuk proxy publik.

## Troubleshooting

- **Error 1101 setelah deploy pertama.** Kadang worker yang baru pertama kali dibuat
  menampilkan "Error 1101 — Worker threw exception" di semua rute, padahal kodenya
  benar. Ini kekhasan state worker di sisi Cloudflare, bukan cacat kode. Perbaikannya:
  hapus worker-nya (`npx wrangler delete <nama-worker>` atau lewat dashboard), lalu
  deploy ulang dari nol — biasanya langsung normal.

## Kredit

Arus berbasis **[Nautica](https://github.com/FoolVPN-ID/Nautica)** oleh **FoolVPN-ID**
(kode tunnel VLESS/Trojan/Shadowsocks di Cloudflare Workers). Panel web Arus, cek ping
worker-side, perbaikan label `vless://`, dan daftar proxy bersih dibuat oleh
[HisyamMahfuDz](https://github.com/HisyamMahfuDz). Repo asal tidak menyertakan lisensi;
kredit ini dicantumkan apa adanya — hormati karya pembuat aslinya.
