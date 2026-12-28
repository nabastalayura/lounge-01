# AI Avatar 3D (Grok/Ani-style) — demo

Satu file `index.html`, tanpa build step. Buka di browser (atau host di GitHub Pages), langsung jalan.

## Isi
- `index.html` — viewer + chat UI + lipsync
- `motions/waiting.vrma` — animasi idle (dari VRoid Hub motion pack; harus di-host sendiri karena Hub nggak kirim CORS)
- `preview.png` — screenshot hasil tes di VPS

## Fitur yang sudah jalan (diverifikasi)
- Load VRM 1.0 via `@pixiv/three-vrm` 3.3.0 + three 0.160 (CDN, importmap)
- Auto-fit pakai posisi tulang (bukan Box3 — Box3 di skinned mesh suka ngaco), sadar tinggi HUD: karakter selalu utuh dari kepala sampai kaki, nggak ketutup kotak chat
- Animasi idle dari file `.vrma` (`createVRMAnimationClip`) → badan bergerak natural, bukan T-pose
- Kedip otomatis (ekspresi `blink`), napas (scale.y halus), kepala goyang halus
- Lipsync: ekspresi `aa` digerakkan selama TTS bicara
- TTS pakai Web Speech API (otomatis pilih voice `id-ID` kalau ada)
- Chat: isi `CHAT_ENDPOINT` → POST `{messages:[{role:'user',content:...}]}`, terima `{reply:"..."}` atau bentuk OpenAI `choices[0].message.content`

## Ganti model
1 baris di bagian CONFIG:
```js
const MODEL_URL = 'model.vrm';        // taruh .vrm di folder yang sama
const IDLE_MOTION_URL = 'motions/waiting.vrma';
const CHAT_ENDPOINT = '';             // kosong = balasan dummy
```

## Hosting (dari HP juga bisa)
1. Bikin repo GitHub → upload `index.html`, `model.vrm`, `motions/waiting.vrma` (struktur folder harus sama).
2. Settings → Pages → branch `main` / root.
3. Buka `https://<user>.github.io/<repo>/`.

Catatan: model `.vrm` besar (10–60 MB) — GitHub limit file 100 MB, jadi aman.

## Catatan penting untuk model game (MLBB dsb.)
- Mesh MLBB punya skeleton (bisa idle/attack) tapi **tidak punya blendshape wajah** → lipsync `aa` nggak jalan sebelum ditambah morph target sendiri.
- Kalau mau ekspresi + mulut, konversi FBX → Blender → VRM (VRM Add-on for Blender), tambah shape key mulut minimal `aa`, `ih`, `ou`, `ee`, `oh`.
- Tanpa VRM: bisa pakai GLB apa adanya + animasi bawaan, tapi mulut harus digerakkan lewat jaw bone (kalau ada) atau tukar tekstur mulut.
