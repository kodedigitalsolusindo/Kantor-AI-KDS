# Kantor AI KDS — PT Kode Digital Solusindo

Kantor virtual 3D untuk tim agen AI PT Kode Digital Solusindo (software house, Medan).
Dibangun di atas [Claw3D](https://github.com/iamlukethedev/Claw3D) (lisensi MIT) dan terhubung ke
[OpenClaw](https://docs.openclaw.ai) sebagai runtime agen.

Lantai 1 dimodelkan dari ruko kantor KDS di Jl. Gatot Subroto, Medan: **fasad 6 m menghadap jalan, panjang 30 m**,
diapit ruko tetangga selebar 4 m. Lantai 2 berisi kamar staf, ruang makan, dan ruang istirahat (lihat [lantai-2.md](lantai-2.md)).

## Screenshot

Diambil 2026-11-20 dari office.profgsc.id (build `main` 490b374), HUD disembunyikan agar desain 3D terlihat penuh.

### Lantai 1

| | |
|---|---|
| ![Overview](screenshots/01-overview.png) | ![Lobi, resepsionis & ruang meeting](screenshots/02-lobi-resepsionis-meeting.png) |
| Overview ruko, jalan & tetangga | Lobi, resepsionis, ruang tunggu, ruang meeting |
| ![Ruang meeting & Tata](screenshots/03-ruang-meeting-tata.png) | ![Area kerja agen](screenshots/04-area-kerja-agen.png) |
| Ruang meeting (10 kursi + proyektor) & Tata | Area kerja 21 meja dengan iMac per tim |
| ![Jalan & halte](screenshots/05-jalan-halte.png) | ![Belakang: pantry & tangga](screenshots/06-belakang-pantry-tangga.png) |
| Fasad, teras, jalan & halte BUS MEBIDANG | Belakang: pantry, meja bundar, ruang server, tangga ke lantai 2 |
| ![Fasad & papan nama](screenshots/07-fasad-papan-nama.png) | ![Deretan ruko & tetangga](screenshots/08-deretan-ruko-tetangga.png) |
| Papan nama KodeSolusindo + ikon AiniChat & kencang.in | KDS di antara Secret Beauty Salon, CV. Dua Bersaudara & RM Sudi Mampir |

### Lantai 2

| | |
|---|---|
| ![Lantai 2 ikhtisar](lantai-2/02-lantai2-ikhtisar.jpg) | ![Kamar 1-4](lantai-2/03-lantai2-kamar.png) |
| Ikhtisar Lantai 2 (tombol LT.2) | Kamar 1-4: bunk bed, lemari, meja, AC, pintu |
| ![Ruang makan & pantry](lantai-2/04-lantai2-makan-lounge.png) | ![Kamar mandi & toilet](lantai-2/05-lantai2-kamar-mandi-toilet.png) |
| Ruang makan 10 kursi, pantry, dispenser AQUA | Kamar mandi, toilet, wastafel, tangga ke LT.1 |
| ![Lounge](lantai-2/06-lantai2-lounge-home-theater.png) | ![Fasad dua lantai](lantai-2/07-fasad-dua-lantai.png) |
| Ruang istirahat: home theater, sofa L, staf istirahat | Fasad dua lantai dengan kaca depan Lantai 2 |

## Isi lantai 1

- **Fasad**: kaca + mullion teal, pintu lipat, fascia ACP navy "KodeSolusindo" (tulisan timbul) dengan ikon AiniChat & kencang.in,
  blade sign logo dua sisi, teras terakota, motor, jalan, halte "BUS MEBIDANG" dengan rambu STOP/HALTE, pohon.
  Tanpa tiang & kabel listrik.
- **Tetangga** (mengikuti Street View): kiri Secret Beauty Salon lalu ruko pink, kanan CV. Dua Bersaudara lalu RM Sudi Mampir.
- **Ruang tunggu**: sofa, meja, dispenser AQUA + galon, tanaman, lampu (susunan diatur sendiri oleh pemilik — jangan diubah).
- **Resepsionis**: front desk gaya hotel (blok putih glossy + kayu oak) mengisi penuh bukaan sekat, backdrop logo & nama PT,
  dan **Tata** — resepsionis penerima tamu (NPC) yang selalu standby dan menyapa.
- **Ruang meeting**: meja persegi panjang 1,1 × 2,8 m, 10 kursi, layar proyektor di dinding belakang, proyektor plafon,
  papan nama "RUANG MEETING" di luar ruangan.
- **Area kerja**: 7 baris × 3 meja, iMac berwarna per tim (Mobile, Web, QA & UI/UX, SEO & Marketing), karpet & papan tim.
- **Belakang**: pantry, toilet, ruang server, tangga ke lantai 2.
- 2 kucing (British Shorthair abu-abu & Persia hitam) berkeliaran dari lobi sampai kantor.

## Isi lantai 2

Tombol **LT.1 / LT.2** di kiri atas berpindah lantai (tinggi lantai nyata 3,0 m). Detail denah & zona: [lantai-2.md](lantai-2.md).

- **Kamar 1-4**: bunk bed, lemari, meja, AC dinding, pintu kayu terbuka ke koridor.
- **Kamar mandi & toilet**: shower kaca, bak mandi + gayung, kloset duduk, wastafel + cermin di hall, dinding kaca buram.
- **Ruang makan & pantry**: meja 10 kursi, kitchen set, kulkas, dispenser AQUA + galon.
- **Ruang istirahat (lounge)**: home theater (TV 95 inci, tower & surround), sofa L, meja kopi, bean bag, AC.
- **Fasad kaca** penuh dengan tiang sudut teal; tangga terhubung ke Lantai 1.
- 8 staf NPC sedang istirahat (tidur, masak, cuci piring, makan, nonton TV, main HP); kucing bisa naik ke Lantai 2.

## Agen (OpenClaw)

| Nama di kantor | Peran | Model |
|---|---|---|
| PM | Project Manager | DeepSeek |
| TechLead | Tech Lead (agen senior) | Claude Sonnet |
| Mobile | Mobile Developer | DeepSeek |
| Web | Web Developer | DeepSeek |
| QA | QA Engineer | DeepSeek |
| SEO | SEO Specialist | DeepSeek |
| main | agen bawaan | DeepSeek |

## Perubahan dari Claw3D upstream

| File | Perubahan |
|---|---|
| `src/features/retro-office/core/furnitureDefaults.ts` | Preset layout `kds_ruko` (skala 1 m = 58 satuan) |
| `src/features/retro-office/scene/kdsRuko.tsx` | Scene ruko: interior, fasad, jalan, tetangga, signage |
| `src/features/retro-office/scene/kdsReceptionist.tsx` | NPC resepsionis Tata |
| `src/features/retro-office/scene/kdsCats.tsx` | 2 kucing berkeliaran |
| `src/features/retro-office/objects/imac.tsx` | Model iMac berwarna + badge `</>` |
| `src/features/retro-office/objects/reception.tsx` | Front desk resepsionis |
| `src/features/retro-office/objects/meetingTable.tsx` | Meja meeting persegi panjang |
| `src/features/retro-office/objects/aquaDispenser.tsx` | Dispenser + galon AQUA (LT.1 & LT.2) |
| `src/features/retro-office/scene/kdsLantai2.tsx` | Scene Lantai 2: pelat, dinding, kamar, kamar mandi/toilet, ruang makan, lounge, fasad kaca |
| `src/features/retro-office/scene/kdsKamarLayout.ts`, `kdsMakanLayout.ts`, `kdsLoungeLayout.ts` | Data tata letak Lantai 2 (diuji di `tests/unit/kds*Layout.test.ts`) |
| `src/features/retro-office/scene/kdsOffDuty.tsx` | 8 staf NPC istirahat di Lantai 2 |
| `src/features/retro-office/RetroOffice3D.tsx`, `core/geometry.ts`, `core/navigation.ts` | Registrasi model & navigasi preset KDS |
| `src/lib/office/floors.ts` | Hanya lantai OpenClaw yang aktif |
| `server/gateway-proxy.js` | Proxy studio menandatangani koneksi dengan device identity sendiri + token server, sehingga token tidak pernah dikirim ke browser |
| `server/index.js` | `CLAW3D_LOCK_GATEWAY=1` mengunci upstream ke gateway dari env |

## Deploy (ringkas)

Contoh konfigurasi ada di [`deploy/kds/`](../../deploy/kds) — **tanpa kredensial**, semua rahasia berupa placeholder.

1. Node.js 24, user sistem `openclaw` & `claw3d`.
2. `npm i -g openclaw`, jalankan onboarding, lalu pasang `openclaw-gateway.service` (bind loopback).
3. Clone repo ini ke `/opt/claw3d/app`, `npm ci && npm run build`.
4. Salin `deploy/kds/studio.env.example` ke `/etc/claw3d/studio.env`, isi token, `chmod 600`.
5. Pasang `claw3d-studio.service` dan `cloudflared-kds-office.service` (token tunnel di file terpisah, `chmod 600`).
6. Lindungi domain publik dengan Cloudflare Access.

Build butuh ±1,5 GB RAM; di VM 4 GB hentikan `openclaw-gateway` sementara saat `npm run build`.

> Rahasia (API key DeepSeek/Anthropic/OpenRouter, token gateway, token tunnel, `settings.json` studio,
> device identity) hanya ada di server dan **tidak pernah** di-commit.
