# Katalog Kuliner

Katalog digital untuk mendokumentasikan kuliner khas Samarinda. Prototipe ini mencakup tiga kelas hidangan: nasi kuning Samarinda, ayam cincane, dan amplang. Entri ini merupakan proyek Naka Team, terpisah dari Galeri Kuliner Lokal.

**Tim:** Naka Team (Kelompok 7, TIM 5A)

**Kredit proyek:** Muhammad Zaky Firdaus (AI dan dataset); La Ode Bistio Evandry (layanan AI dan pengujian); Dennis Alfarizki Amrullah (aplikasi web dan blockchain).

## Alur aplikasi

1. Kreator mengunggah foto dan melengkapi keterangan serta sumbernya.
2. AI menyarankan kategori hidangan. Kreator dapat mengoreksi saran sebelum mengirim entri ke kurator.
3. Kurator meninjau foto dan keterangan. Entri yang disetujui dapat diterbitkan sebagai NFT ERC-721 pada jaringan uji Ethereum Sepolia, dengan rujukan metadata IPFS.
4. Pengunjung dapat melihat entri dan metadata pada galeri. Catatan token tidak menetapkan hak cipta atas hidangan atau foto.

## Komponen

- **AI:** MobileNetV2 untuk klasifikasi citra, SVM sebagai pembanding, dan Gemini Vision dalam alur prototipe yang didokumentasikan tim.
- **Aplikasi web:** React dan FastAPI untuk pengajuan, kurasi, dan galeri.
- **Blockchain:** ERC-721 dan metadata IPFS untuk mencatat versi entri yang diterbitkan.

**Dosen pengampu:** M. Farman Andrijasa, S.Kom., M.Kom., Ph.D. · Politeknik Negeri Samarinda

**Repo GitHub:** [Buka kode frontend](https://github.com/dnsalfarizki17/katalog_kuliner_TIM5A/blob/main/frontend/src/App.jsx)

## Tangkapan layar demo

Cuplikan data demo dari repositori tim, ditampilkan atas izin tim.

![Alur kurasi foto dan saran kategori untuk hidangan Samarinda](https://raw.githubusercontent.com/dnsalfarizki17/katalog_kuliner_TIM5A/e180132f4abf187f709f24271c35ca5b5077091d/docs/Gambar3.1_Alur_Kurasi_AI.png)
