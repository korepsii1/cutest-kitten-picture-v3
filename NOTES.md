# Cutest Kitten Picture Showdown — v3

## Konsep: Slipper Nap

Anak kucing oranye kecil tertidur meringkuk di dalam sandal rajut tebal,
satu kaki mungil menjuntai di tepi sandal, cahaya pagi hangat. Satu momen
kecil yang hangat dan polos — tekstur rajut lembut lawan bulu lembut,
cahaya keemasan, tanpa keramaian.

## Kenapa konsep ini

- 12 draf konsep dinilai keenam penasihat (Groq, OpenRouter, Nvidia
  glm-5.3-flash, Cloudflare, OVHcloud, Cohere). Slipper Nap ranking #1
  di hampir semua penasihat, termasuk yang memakai model juri.
- Alasan konsensus: langsung menggemaskan dalam 1 detik, hangat, satu
  subjek, komposisi sederhana — "a plain, warm scene can beat a
  crowded one."
- Berbeda total dari v2 (anak kucing abu-abu bermata biru di mug cokelat
  panas, rank #503/2.211). v3 pakai kucing oranye, suasana tidur yang
  damai, dan momen yang lebih segar.

## Teknis

- `main.ts` menulis satu gambar 1024x1024 (JPEG, <= 1 MiB) ke
  `$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output`).
- Gambar di-embed sebagai base64 satu baris di `main.ts`, jadi output
  deterministik: jalankan dua kali, hasilnya byte-identik.
