# Contoh Landing Page Lovable: Workshop Kayu

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Ini contoh edukasi, bukan bisnis sungguhan.** Repo ini menunjukkan seperti apa landing page satu halaman yang dibuat dengan AI builder [Lovable](https://lovable.dev), dengan contoh iklan workshop kayu yang dijual di Purworejo. Cocok untuk pemula yang mau belajar struktur landing page lalu mengubahnya untuk bisnisnya sendiri. Tidak ada penjualan, pemesanan, atau layanan di sini.

**Lihat contoh langsung: https://jualworkshopkayu-purworejo.lovable.app**

Catatan: tombol WhatsApp di contoh memakai nomor placeholder (`YOUR_WHATSAPP_NUMBER`), jadi tidak mengarah ke siapa pun.

## Privasi dan pelacakan

Halaman contoh ini memasang pelacak: Google Analytics (`gtag`), Meta Pixel, dan endpoint server `/api/public/capi` untuk mengirim event ke Meta (butuh variabel `META_CAPI_ACCESS_TOKEN`, tanpa itu endpoint membalas error). Situs langsung di atas juga di-hosting di Lovable, yang memasang skrip analitik pengunjungnya sendiri. Kalau kamu memakai template ini, ganti semua ID pelacak dengan milikmu sendiri atau hapus kodenya, dan beri tahu pengunjungmu.

## Isi halaman

Satu halaman di `src/routes/index.tsx` dengan bagian: hero, poin kepercayaan, keunggulan, spesifikasi, persona pembeli, FAQ, lokasi (peta), dan kontak. Ada meta tag SEO, data terstruktur JSON-LD, dan `sitemap.xml`.

## Cara pakai sebagai template

1. Fork atau clone repo ini.
2. Ganti placeholder di `src/routes/index.tsx`: nama usaha, nomor WhatsApp (cari `wa.me/YOUR_WHATSAPP_NUMBER`, format `628xx`), alamat, harga, dan tautan peta.
3. Ganti ID pelacak (lihat bagian Privasi) dan URL situs di meta tag.
4. Deploy ke Cloudflare (repo sudah punya `wrangler.jsonc`), atau hosting lain yang mendukung TanStack Start.

## Menjalankan di komputer sendiri

Butuh Node.js dan Bun atau npm (lockfile yang ada: `bun.lock`).

```bash
git clone https://github.com/alfindigital/lovable-lp-ex-jual-workshop-kayu-pwj.git
cd lovable-lp-ex-jual-workshop-kayu-pwj
bun install      # atau: npm install
bun run dev      # server dev
bun run build    # build produksi
bun run lint     # cek kode
```

## Teknologi

TanStack Start, React 19, TypeScript, Vite, Tailwind CSS, shadcn/ui.

## Lisensi

[MIT](LICENSE)
