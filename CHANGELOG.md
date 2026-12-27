# Changelog

## [v1.0.1] — 2026-12-27

### Added
- **Cylinder Neon Light (`CYLINDER`)**: Lampu tabung neon silinder dengan pendaran linear 360° merata di 3D Viewport (`RectAreaLight`) dan mesh emisif realistis di Blender Cycles.
- **Hidden Light & Bulk Lighting Actions**:
  - Tombol Hide/Unhide per light di panel **Lights** untuk meringankan viewport saat konfigurasi tanpa memengaruhi hasil bake.
  - Multi-select & bar aksi bulk: **Bulk Hide/Unhide**, **Bulk Duplicate**, **Bulk Move** (`ΔX, ΔY, ΔZ`), **Bulk Rotate** (`ΔRX, ΔRY, ΔRZ`), dan **Bulk Delete** (termasuk sinkronisasi drag gizmo untuk banyak light sekaligus).
- **Cycles Denoising Toggle**: Checkbox **Denoising (Cycles)** (`OpenImageDenoise`) di **Bake Settings**, dukungan `use_light_tree`, dan peningkatan default `samples` (`64`).
- **GitHub Releases Updater**: Bagian **App Version** dan tombol **Check Version / Update** di **Settings** untuk mengecek rilis terbaru dari GitHub.
- **Toolbar Dark/Light Toggle**: Tombol switch Dark/Light mode dikembalikan ke toolbar atas.

### Changed
- Batas maksimal slider **Panjang**, **Lebar**, dan **Bentang** pada pengaturan light dinaikkan menjadi `200`.
- **Duplicate Light** kini mempertahankan posisi `x, y, z` yang sama persis dengan light aslinya.
- Optimasi performa viewport: cache `shadowExtentRef`, `shadowMap.autoUpdate = false` (update on-demand), dan penghapusan light cadangan yang tidak aktif dari shader.

### Fixed
- **Shadow & Light Occlusion**: Menetapkan `shadowSide = THREE.DoubleSide` pada seluruh material agar face single-sided memblokir cahaya dan shadow tidak menembus objek; meningkatkan resolusi shadow map (`2048×2048` untuk `SUN`, `1024×1024` untuk light lainnya) serta kuota shadow-casting light (`8`).
- **Neon Strip (`NEON_ARRAY`)**: Perbaikan fitur **Double Side**, jumlah efek cahaya penuh sesuai jumlah segmen, serta kompensasi skala luas pada energi `AREA` light di `bake_textures.py` agar hasil bake tetap terang merata.
- **Invisible Light**: Opsi **Invisible** kini hanya menyembunyikan objek visual/gizmo di viewport dan tidak lagi memengaruhi hasil bake di Blender.

---

## [v1.0.0] — Initial Release

### Added
- Aplikasi desktop offline berbasis **Electron**, **React + TypeScript**, **Three.js**, dan **Blender Python API (Cycles)**.
- **Model Import (FBX & OBJ)** dengan pilihan orientasi **Y-Up / Z-Up**, Model Explorer (tab Meshes & Materials, hide/unhide mesh), serta export model dengan UV ke `.fbx` / `.obj`.
- **3D Viewport** interaktif dengan Orbit Controls, Fit/Reset Camera, Grid, Wireframe, Bounding Box, Material/Texture Preview, UV Checker, dan kustomisasi warna background.
- **UV Mapping & Smart Auto Unwrap** via Blender (`Smart UV Project`, `Angle Based`, `Conformal`, `Existing UV`) lengkap dengan analisis UV & backup UV asli.
- **External Texture & Material Overrides** (auto-apply folder texture & solid color untuk `Base Color`, `Roughness`, `Metallic`).
- **Manual Lighting System** (`Omni`, `Sun`, `Sphere`, `Plane`, `Neon Strip`) dengan Local Axis Gizmo (`W/R/S`, `Shift + Drag` duplikat).
- **Blender Cycles Baking** untuk `2D View (CompleteMap)`, `BaseColor / Diffuse`, `Normal Map` (termasuk generate dari diffuse), `Roughness`, `Metallic`, dan `AO`, dengan live progress, console logs, template nama file, dan Results Gallery.
- Pengaturan aplikasi persisten (`settings.json`), tema & warna aksen, shortcut keyboard yang dapat dikustomisasi, serta validasi lisensi.
