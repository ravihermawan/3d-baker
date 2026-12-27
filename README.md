# Wakproject — Professional 3D Texture Baker

Aplikasi desktop offline berbasis **Electron**, **React + TypeScript**, **Three.js**, dan **Blender Python API (Cycles)** untuk mengimpor model 3D, pratinjau material & pencahayaan secara real-time, UV mapping / Smart Auto Unwrap, serta melakukan Texture Baking secara otomatis.

---
## Screenshots
<p align="center">
  <img src="screenshots/main-panel.png" width="48%" alt="Main Panel" />
  <img src="screenshots/light-panel.png" width="48%" alt="Lighting Panel" />
</p>

<p align="center">
  <img src="screenshots/settings.png" width="48%" alt="Settings Panel" />
  <img src="screenshots/lighting-result.png" width="48%" alt="Lighting Result" />
</p>

---
## Fitur Utama

- **Model Import (FBX & OBJ)**
  - Drag & drop atau file picker, pilihan orientasi **Y-Up / Z-Up**, serta tombol Reload Model.
  - Deteksi jumlah object, mesh, vertex, triangle, material, dan texture.
  - Dukungan auto-apply & override texture eksternal per material (`Base Color`, `Roughness`, `Metallic`, atau solid color).
  - Hide/unhide mesh secara individual dari Model Explorer.
  - Export model dengan UV baru ke `.fbx` / `.obj`.
- **Interactive 3D Viewport (Three.js)**
  - Orbit, zoom, pan, fit camera (`Z`), reset camera (`R`), grid, wireframe, bounding box, material/texture preview, UV checker, dan real-time shadows.
  - Kustomisasi warna background viewport (memengaruhi pencahayaan langit/environment saat preview & bake).
- **UV Mapping & Smart Auto Unwrap**
  - Analisis UV (deteksi missing UV, kepadatan, overlap, dan island kecil).
  - Metode unwrap via Blender: **Smart UV Project**, **Angle Based**, **Conformal**, atau **Existing UV** (dengan backup UV asli).
  - Pengaturan Island Margin, Rotation, Pack Islands, Average Island Scale, Correct Aspect, dan Stretch Limit.
- **Manual Lighting System**
  - Tipe light: **Omni (360°)**, **Sun**, **Sphere (Area)**, **Plane**, **Neon Strip**, dan **Cylinder Neon**.
  - Axis gizmo interaktif (`W` Move, `R` Rotate, `S` Scale) di ruang Local, **Shift + Drag** untuk duplikat cepat.
  - Opsi **Invisible** (sembunyikan objek fisik light di viewport tanpa memengaruhi hasil bake), **Double Side**, serta **Hide/Unhide** per light.
  - **Bulk Actions**: multi-select light untuk Bulk Hide/Unhide, Bulk Duplicate, Bulk Move, Bulk Rotate, dan Bulk Delete.
- **Blender Cycles Texture Baking**
  - Output maps: **2D View (CompleteMap)**, **BaseColor / Diffuse**, **Normal Map** (termasuk generate normal dari diffuse), **Roughness**, **Metallic**, dan **Ambient Occlusion (AO)** (dengan AO Samples, Distance, Opacity, Blur, Denoise Shadow).
  - Resolusi `256` hingga `8192`, format **PNG** (opsional background transparan), **JPG**, **BMP**, dan **TGA**, bit depth `8/16/32-bit`, CPU / GPU (`OPTIX`, `CUDA`, `HIP`, `ONEAPI`, `METAL`), serta **Cycles Denoising (OpenImageDenoise)**.
  - Template nama file output kustom (`$material`, `$type`), live progress & console logs, serta gallery hasil bake.
- **Pengaturan & Updater**
  - Auto-detect & validasi lokasi executable Blender, penyimpanan konfigurasi otomatis, tema Dark/Light & warna aksen, kustomisasi shortcut keyboard, serta **Check Version & GitHub Releases Updater**.

---

## Tech Stack

- **Desktop:** Electron 33
- **Frontend:** React 18, TypeScript, Vite 6, Tailwind CSS 4, Zustand, Lucide Icons
- **3D Viewport:** Three.js (`OrbitControls`, `TransformControls`, `RectAreaLightUniformsLib`, `FBXLoader`, `OBJLoader`)
- **Baking Engine:** Blender Python API (`bpy` / Cycles)
- **Package Manager:** `pnpm`

---

## Menjalankan & Build (Development)

Pastikan sudah menginstal **Node.js**, **pnpm**, dan **Blender**.

```bash
# Install dependencies
pnpm install

# Jalankan mode development (Vite + Electron)
pnpm run dev

# Typecheck & build production (renderer + electron)
pnpm run typecheck
pnpm run build

# Build installer Windows (.exe) ke folder release/
pnpm run dist
```

---

## Rilis Update ke GitHub

1. Naikkan `"version"` di `package.json` (contoh: `1.0.1`).
2. Jalankan `pnpm run dist` untuk menghasilkan file installer `.exe` di folder `release/`.
3. Buat **Release** baru di GitHub dengan tag versi (misal `v1.0.1`) dan lampirkan file `.exe` dari folder `release/`.
4. Pengguna dapat mengecek dan mengunduh pembaruan langsung dari menu **Settings → App Version → Check Version**.
