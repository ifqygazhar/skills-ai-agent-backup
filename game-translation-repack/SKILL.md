---
name: game-translation-repack
description: Panduan universal dan sistematis untuk proyek patch translasi game (PSP/konsol/PC) dari pemilihan ROM/ISO sumber, ekstraksi, validasi batas byte & layar, hingga audit binary akhir agar 0 teks overflow, 0 korupsi pointer/opcode, dan 0 dialog bahasa sumber yang terlewat. Gunakan saat memulai, mengaudit, atau mendebug proyek translasi game.
---

# Game Translation & Repack Skill (Universal)

Panduan standar berbasis temuan lapangan (terbukti pada *Persona 1*, *Persona 2: Innocent Sin*, dan *Persona 2: Eternal Punishment* PSP) untuk menjamin hasil patch **0 overflow teks**, **0 korupsi offset/pointer**, dan **0 dialog terlewat**.

---

## Fase 0 — Audit Sumber ISO/ROM & Toolchain (WAJIB Sebelum Terjemahkan 1 Baris Pun)

1. **Verifikasi ISO/ROM Bersih (Redump / Unmodified)**:
   - Jangan pernah mem-patch di atas ISO hasil fan-patch lama (`[beta]`, `UNDUB` rusak, atau repack tak resmi) sebelum mengecek apakah teksnya lengkap dan struktur arsipnya cocok dengan repacker.
   - Uji coba **dry-run extract -> repack 1 file** menggunakan repacker target sebelum menerjemahkan seluruh naskah.
2. **Petakan SEMUA Wadah Teks di Dalam Game**:
   - Jangan hanya cek arsip skrip utama (`event.bin`, `E0-E4.BIN`). Scan **seluruh** file di ISO/ROM termasuk:
     - Skrip cerita utama & skenario tambahan
     - NPC kota, peta dunia, klik area peta (*overworld map click*)
     - Dialog toko (*shopkeeper*, kasino, fasilitas penyembuhan/upgrade)
     - Dialog dungeon, cek peti/objek, & prompt konfirmasi
     - Dialog battle, boss, negosiasi/kontak musuh, & kutipan skill/summon
     - Subtitle cutscene (`.srt` / video)
     - **`EBOOT.BIN` / executable utama**: banyak game menyimpan dialog toko, klik area peta, dan dialog battle di executable!
3. **Jika Executable Terenkripsi (mis. PSP `~PSP` PRX)**:
   - Cek ukuran `comp_size` vs `elf_size` dan tag enkripsi (`0xD0`), lalu dekripsi (via KIRK/PRX decryptor / `pspdecrypt`) untuk melihat apakah dialog toko/peta ada di dalamnya.
   - Jika memakai scanner relokasi ELF (untuk menjaga pointer string), **baca `p_vaddr` & `p_offset` secara dinamis dari Program Header ELF** — jangan pernah hardcode offset region lain (mis. EU vs USA berbeda `SEGMENTOS` ratusan byte!). Gunakan pencocokan register MIPS `HI16/LO16` dan filter hanya ke batas awal pesan (`<FF01>`, `<FF02>`, `<FF04>`, `<FFF5>`, `<FF0E>`).

---

## Fase 1 — Aturan Anti-Overflow & Anti-Korupsi (Sejak Tahap JSON)

Terapkan **2 lapisan batas** pada validator otomatis sebelum file JSON dianggap lolos:

### A. Batas Layar (Mencegah Teks Keluar Kotak / Terpotong Visual)
1. **Lebar Baris (`MAX_LINE_WIDTH`)**:
   - Hitung karakter tampil **di luar tag kontrol** (`[...]`, `<XXXX>`, `{...}`).
   - Font fixed-width (mis. P1/P2IS): maks **38–42 karakter/baris**; font VWF (mis. P2EP): maks **46–48 karakter/baris**.
   - Validasi terhadap baseline sumber: `len(id_line) <= max(LIMIT, len(src_line))`.
2. **Jumlah Baris per Kotak (`MAX_BOX_LINES`)**:
   - Pecah teks pada **seluruh** tag pemisah kotak/pembicara (mis. `[clear]`, `[E1][E2]`, `[1107]`, `<FF02><FF04>`, `<FF02><FF01>`).
   - Maksimal **3 baris dialog** per kotak (di luar baris nama pembicara). Pastikan `len(id_box_lines) <= max(3, len(src_box_lines))`.

### B. Batas Biner & Integritas Pointer (Mencegah Crash, Corrupt, & Spasi Kosong)
1. **Urutan Token Kontrol Eksak (Bukan Sekadar `Counter`)**:
   - Wajib cek **list terurut**: `TOKENS(orig) == TOKENS(trad)`!
   - Memakai `Counter(tokens)` bisa meloloskan token yang tertukar urutannya dan membuat parser pointer (`fix_text_pointers` / `_align_anclas`) melewati blok (`saltados > 0`) atau merusak script.
2. **Dilarang Menggabungkan Teks Melintasi Opcode/Token Struktural**:
   - Pada arsip fixed-slot (mis. `E0-E4.BIN`, `talk/*.BIN`, `EBOOT.BIN`), setiap sub-run teks di antara token kontrol harus dijaga **per-run**:
     `len(encode(id_run[i])) <= len(encode(orig_run[i]))`.
   - Jika 1 sub-run melebihi slotnya, repacker bisa mundur ke fallback *pad-at-the-end* yang menggeser seluruh opcode internal (`slotmoved > 0`) dan memunculkan **spasi kosong panjang di tengah kalimat (`_huecos`)**.
3. **Jaga Karakter & Escape Sesuai Tabel Font Game**:
   - Validasi setiap karakter tampil terhadap tabel glyph aktual game (`event.json`, `persona_codec`, atau ASCII murni).
   - Hindari karakter yang tidak ada di font (`“”`, `—`, `–`, `_`, `` ` `` bila tidak dipetakan).
   - Simbol khusus (`"`, `(`, `)`, `:`, `>`, `[`) hanya boleh dinormalisasi **di luar tag kontrol** (`<XXXX>` / `[...]`).
   - Pertahankan spasi awal/akhir dan placeholder angka/nama (`000000000`, `x00`, `[var(...)]`, `<FF07>`).
4. **Deduplikasi Aman Saat Ekstraksi**:
   - Untuk game besar dengan banyak baris identik (mis. negosiasi iblis), deduplikasi teks sumber yang 100% identik ke 1 ID unik + file index pemetaan agar konsisten, cepat, dan 100% lossless saat rebuild.

---

## Fase 2 — Protokol Anti-Teks-Terlewat (Zero Missed Dialogues)

**Jangan pernah percaya `exit code 0` dari repacker.** Setelah build ISO/ROM selesai, wajib jalankan 4 audit berikut:

1. **Audit Log Repacker & Kompilasi**:
   - Pastikan nilai error/skip **0** untuk indikator kritis:
     - `Excede límite / toolong / trunc`: **0**
     - `Tokens alterados / tokbad`: **0**
     - `slotmoved / skipped jump tables / sin_puntero`: **0**
     - `ANCLA / SEG_OVERFLOW / mismatch`: **0**
     - `huecos` (spasi kosong >= 6 spasi di tengah kalimat yang terlihat): **0**
   - Jika arsip terkompresi (mis. `gzip` pada `event.bin`) diam-diam melewati skrip karena melebihi slot asli, gunakan kompresor maksimal (`7z a -tgzip -mx=9 -mpass=15 -mfb=258`) atau toolchain yang memperbarui TOC executable.
   - Cek **case-sensitivity Linux**: selalu cocokkan nama file arsip (`MMAP01.BNP` vs `mmap01.bnp`) secara case-insensitive.
2. **Audit Langsung Isi Biner ISO/ROM Hasil Build**:
   - Ekstrak & decode ulang file target **langsung dari ISO/ROM final** (bukan hanya dari JSON `translated/`!).
   - Jalankan pemindaian bahasa sumber (`>= 2` kata umum bahasa sumber) pada seluruh file target: cerita, NPC, toko, dungeon, battle, negosiasi, serta executable yang dipatch.
   - Bandingkan juga dengan ground-truth terjemahan bahasa lain (jika tersedia sebagai referensi struktur) untuk menangkap:
     - Record kosong (`estado=original` / `id_text == ""`) yang diam-diam dilewati repacker.
     - Sub-run pendek di sekitar tanda kutip/token kontrol yang di-revert ke bahasa sumber.
     - Fragmen di luar blok parser utama (patch secara **byte-exact in-place** `len(new_b) == len(old_b)` agar 0 pergeseran offset).
3. **Siklus Perbaikan Gap Terarah**:
   - Jika masih ada sisa teks sumber atau baris kepanjangan: ekstrak semua gap ke file JSON khusus lengkap dengan `max_bytes` / `max_chars` / konteks sekitar -> terjemahkan/padatkan -> jalankan validator ketat (`0 error`) -> apply -> rebuild -> **ulangi scan biner langsung**.
4. **Verifikasi Integritas Arsip/ISO Final**:
   - Pastikan `file_size == PVD_sectors * 2048` (untuk ISO9660/PSP).
   - Buka ISO dengan parser independen (`pycdlib`) dan pastikan seluruh file utama (`PARAM.SFO`, `EBOOT.BIN`, `P2PT_ALL.cpk`, audio/movie) terbaca bersih dan memiliki magic header valid (`\x7fELF`, `CPK `, dll.).

---

## Fase 3 — Reproduksibilitas & Kebersihan Git

- Simpan semua overlay/override terjemahan dan skrip patch ke folder yang terlacak Git (`translated/`, `scripts/`) agar ISO final 100% bisa dibangun ulang dari sumber bersih.
- Pastikan `.gitignore` selalu mengecualikan `*.iso`, `*.cso`, `*.bin`, `*.bnp`, `*.cpk`, `*.xdelta`, `iso/`, `extracted/`, `mod/`, `tools/`, `.venv/`, `node_modules/`.
