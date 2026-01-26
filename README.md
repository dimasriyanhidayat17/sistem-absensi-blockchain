# 🚀 BlockAttend — Absensi Mahasiswa Berbasis Blockchain

BlockAttend adalah sistem absensi mahasiswa berbasis **Blockchain Ethereum (Sepolia Testnet)**.  
Absensi dicatat langsung ke smart contract sehingga data lebih aman, transparan, dan tidak bisa dimanipulasi.

---

## 📌 Fitur Utama

✅ Connect Wallet menggunakan MetaMask  
✅ Absensi mahasiswa tercatat di blockchain  
✅ Multi-user (setiap mahasiswa pakai wallet sendiri)  
✅ Admin dapat melihat semua data absensi  
✅ Mapping Wallet → Nama Mahasiswa  
✅ Riwayat absensi tersimpan permanen

---

## 🛠 Teknologi yang Digunakan

- **Solidity** (Smart Contract)
- **Ethereum Sepolia Testnet**
- **MetaMask Wallet**
- **Remix IDE**
- **HTML + CSS + JavaScript**
- **Ethers.js v5**

---

## 👥 Role Pengguna

### 👨‍🎓 Mahasiswa
- Connect MetaMask
- Daftar nama
- Melakukan absensi (Hadir/Telat)

### 👨‍🏫 Admin
- Wallet yang melakukan deploy contract
- Bisa melihat seluruh data absensi mahasiswa

---

## ⚙️ Cara Menjalankan Project

### 1. Install MetaMask
- Tambahkan extension MetaMask di browser
- Buat akun wallet baru

### 2. Aktifkan Sepolia Testnet
- Buka MetaMask
- Aktifkan test network
- Pilih **Sepolia Test Network**

### 3. Isi Saldo ETH Sepolia
Gunakan faucet Sepolia untuk mendapatkan ETH testnet.

### 4. Deploy Smart Contract
- Buka Remix IDE
- Compile contract `BlockAttend.sol`
- Deploy menggunakan Injected Provider (MetaMask)
- Copy contract address hasil deploy

### 5. Jalankan Frontend
- Buka file `index.html`
- Pastikan contract address sudah benar
- Klik **Connect Wallet** lalu gunakan sistem

---

## 📄 Struktur File

blockattend/
│── BlockAttend.sol # Smart Contract
│── index.html # Frontend utama
│── README.md # Dokumentasi project


---

## 🔐 Keamanan Sistem

- Absensi hanya bisa dilakukan jika mahasiswa sudah daftar nama
- Admin memiliki akses khusus untuk melihat semua absensi
- Data tersimpan permanen di blockchain

---

## 📌 Catatan

Project ini dibuat untuk memenuhi tugas UAS dengan implementasi teknologi blockchain dalam sistem absensi mahasiswa.

---

## 👨‍💻 Author

Nama: **(Isi Nama Kamu)**  
Universitas: **(Isi Kampus Kamu)**  
Tahun: 2026
