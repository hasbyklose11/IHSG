# BEI Order Flow Dashboard

Dashboard order flow untuk scalping saham Indonesia (BEI): candlestick, VWAP, volume profile (POC/VAH/VAL), bubble transaksi besar, Large Orders, Broker Flow, CVD, dan sinyal BUY / WAIT / SELL.

> **Status data: DEMO.** Semua data (harga, transaksi, broker, IHSG) dibuat acak oleh simulasi di browser. Ini **bukan** data pasar nyata dan bukan saran investasi.

## Fitur
- Chart candlestick dengan zoom (scroll) dan pan (drag), timeframe 1m / 5m / 15m / 1h / D
- Indikator bisa dinyalakan/dimatikan: VWAP, Volume Profile, Support/Resistance, Bubble, Volume
- Klik bubble untuk melihat detail transaksi, termasuk broker pembeli dan penjual
- Klik broker di panel Broker Flow untuk ringkasan broker
- Large Orders dengan threshold lot yang bisa diubah
- Panel CVD dengan histogram delta dan tekanan buyer/seller
- Sinyal berbasis VWAP, volume, delta, price action, dan broker flow (WAIT jika data kurang dari 30 candle)
- Pencarian ticker, watchlist (disimpan di browser), refresh data
- Simulasi live dengan kecepatan 1x / 5x / 20x

## Menjalankan di komputer
Tidak perlu build atau instalasi. Buka `index.html` di browser, atau jalankan server lokal:

```bash
python -m http.server 8000
# buka http://localhost:8000
```

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub, lalu upload semua isi folder ini ke branch `main`.
2. Buka **Settings → Pages**, pada **Source** pilih **GitHub Actions**.
3. Setiap push ke `main` akan men-deploy otomatis. Alamat situs: `https://<username>.github.io/<nama-repo>/`.

Alternatif tanpa Actions: di **Settings → Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`.

## Menyambungkan data asli
Gunakan provider data BEI yang berlisensi. Jangan menaruh API key di `index.html`, karena isinya bisa dilihat siapa saja. Buat server kecil yang menyimpan key dan meneruskan data ke halaman lewat REST atau WebSocket.

Ada dua titik penyambungan di `index.html`:

| Bagian | Fungsi |
| --- | --- |
| `provider.load(sym, tf, nonce)` | Data awal. Mengembalikan `{ candles, trades, brokers, ihsg, ihsgChg }` |
| `simTick()` | Simulasi tick. Ganti dengan penerima stream nyata yang memperbarui candle terakhir, CVD, VWAP, dan transaksi |

Format data:

```js
candle = { o, h, l, c, v, dl, t }          // v = lot, dl = delta lot (buy - sell), t = label waktu
trade  = { i, t, price, lot, side, bb, sb } // i = indeks candle, side = 'BUY' | 'SELL', bb/sb = broker pembeli/penjual
broker = { code, net, val, avg, tot }       // net = net lot, val = net nilai (Rp)
```

Data broker per transaksi (`bb`, `sb`) tidak tersedia di semua provider. Pastikan paket data Anda mencakupnya.

Setelah data benar-benar dari provider, ubah label DEMO di fungsi `head()`.

## Disclaimer
Proyek ini untuk keperluan edukasi dan pengembangan. Sinyal yang ditampilkan bukan rekomendasi investasi. Trading saham berisiko menimbulkan kerugian.
