📘 PRD — OtakAtikin AI Agent (v1)
1. Latar Belakang & Visi Produk

Banyak creator & UMKM:

bingung mulai bikin konten

gak paham prompt AI

butuh konten cepat tapi tetap strategis

ingin jualan tanpa ribet copywriting & strategi

OtakAtikin AI Agent hadir sebagai:

AI yang sudah “dibreafing”, bekerja bertahap, dan fokus ke hasil nyata (konten & penjualan).

Bukan chatbot, tapi AI Content & Strategy Assistant.

2. Target User
🎯 Primary Target

Content Creator

Instagram / Threads / TikTok

butuh ide, caption, carousel, reels script

UMKM

jual produk/jasa

butuh copywriting & strategi jualan sederhana

🎯 Secondary Target

Solopreneur

Freelancer

Digital product seller

3. Tujuan Produk (Goals)
🎯 User Goals

Generate konten teks cepat & konsisten

Punya arahan (bukan asal nulis)

Gak perlu mikir prompt

Bisa bikin konten pendek & panjang

🎯 Business Goals

Produk AI yang mudah dipakai non-teknis

Bisa dimonetisasi via preset & workflow

Foundation kuat untuk scale (image, PDF, dll)

4. Scope MVP (PENTING)
✅ Included (v1)

Text-only generation

Preset agent

3 mode agent

Workflow bertahap untuk konten panjang

Copywriting & strategi konten/penjualan

❌ Excluded (nanti)

Image generation

PDF export

Video generation

Integrasi Canva / sosial media

Voice

5. Konsep Utama Produk
🧠 Satu Agent, Banyak Mode

Agent OtakAtikin satu otak, tapi bekerja berdasarkan:

Preset (siapa dia)

Mode (cara kerja)

Stage (tahapan kerja)

6. Agent Preset (WAJIB ADA)

Preset = brief permanen ke AI
User cukup pilih “AI ini bertindak sebagai siapa”.

Preset MVP:

Content Creator

Copywriter

Advertiser

UMKM Assistant

Setiap preset memiliki:

persona

tone bahasa

aturan menulis

framework (AIDA, PAS, dll)

hal yang harus dihindari

7. Mode Agent
1️⃣ Brainstorm Mode

Tujuan: cari ide & arah

Digunakan untuk:

ide konten

angle

hook

positioning

Flow:

Input singkat → Output ide

2️⃣ Build Mode (Project-based)

Tujuan: konten panjang & strategis

Digunakan untuk:

Ebook

Strategi konten (mingguan/bulanan)

Strategi penjualan

Campaign

Flow:

Brainstorming
→ Mapping
→ Task Breakdown
→ Execution


Setiap step:

bisa diedit user

bisa lanjut / ulang

output disimpan

3️⃣ Quick / Short Task Mode

Tujuan: output cepat

Digunakan untuk:

caption

copywriting produk/jasa

carousel text

reels script pendek

Flow:

Input → Output langsung


Di balik layar tetap pakai logika agent + preset.

8. Stage Workflow (Build Mode)
Stage 1 — Brainstorming

Output:

ide utama

tujuan

target audience

tone

Stage 2 — Mapping

Output:

outline / struktur

alur konten

funnel (jika penjualan)

Stage 3 — Task Breakdown

Output:

daftar task kecil

status (pending / done)

bisa dieksekusi satu per satu

Stage 4 — Execution

Output:

konten final per task

editable

bisa re-run

9. Output Format

Semua output terstruktur:

JSON (backend)

Markdown / Rich Text (frontend)

Contoh output:

Carousel: slide-by-slide

Copywriting: headline, body, CTA

Strategi: minggu / hari / tujuan

10. UX & User Flow (High Level)
Flow Utama:

Pilih Preset

Pilih Mode

Isi input singkat

Generate & edit output

UI Konsep:

Tabs: Brainstorm | Build

Quick Task via tombol cepat

Editor teks (Markdown/Rich Text)

11. Backend (High Level)
API Core:
POST /ai/brainstorm
POST /ai/build/init
POST /ai/build/next
POST /ai/quick

Karakteristik:

Stateless

Provider agnostic (OpenAI, Anthropic, dll)

Siap pakai queue untuk task panjang

12. Non-Functional Requirements

Output konsisten (preset-driven)

Mudah dipakai non-teknis

Cepat (short task < 10 detik)

Scalable (provider bisa diganti)

13. Monetisasi (Awal)
Free

Limited quick task

Brainstorm terbatas

Pro

Build Mode

Strategi konten

Preset lengkap

Future

Preset premium per niche

Custom brand voice

14. Success Metrics (MVP)

User bisa generate konten tanpa nanya “prompt apa?”

Waktu bikin konten turun signifikan

Output dipakai ulang (edit & save)

Preset dipakai berulang