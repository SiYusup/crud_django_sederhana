# 👔 Django Employee CRUD System

[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Django Version](https://img.shields.io/badge/django-5.0%2B-green.svg)](https://www.djangoproject.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Aplikasi manajemen karyawan (Employee Management) sederhana yang dibangun menggunakan **Django Framework**. Proyek ini dirancang sebagai contoh implementasi operasional CRUD (Create, Read, Update, Delete) yang bersih dan terstruktur untuk keperluan portofolio atau pembelajaran.

---

## 🌟 Fitur Utama

Aplikasi ini memiliki fitur lengkap untuk mengelola data karyawan:

*   **📊 Dashboard Karyawan**: Menampilkan daftar seluruh karyawan dengan informasi posisi, departemen, dan status.
*   **➕ Tambah Karyawan**: Form input data karyawan baru (Nama, Email, Jabatan, Departemen, Gaji, dll).
*   **🔍 Pencarian Cepat**: Mencari karyawan berdasarkan nama atau departemen secara real-time.
*   **✏️ Edit Data**: Memperbarui informasi karyawan yang sudah ada dengan validasi form yang ketat.
*   **🗑️ Hapus Data**: Menghapus record karyawan dari sistem dengan konfirmasi keamanan.
*   **🛡️ Django Admin Integration**: Kelola data langsung melalui panel admin bawaan Django yang powerfull.
*   **📱 Responsive UI**: Tampilan modern menggunakan **Bootstrap 5** yang adaptif di mobile maupun desktop.

---

## 🛠️ Tech Stack

*   **Backend**: Python 3.10+, Django 5.0
*   **Database**: SQLite (Default) / MySQL / PostgreSQL
*   **Frontend**: HTML5, CSS3, JavaScript, Bootstrap 5
*   **Styling**: Custom CSS for Premium Look

---

## 🚀 Cara Instalasi & Penggunaan

Ikuti langkah-langkah berikut untuk menjalankan proyek di mesin lokal Anda:

### 1. Clone Repository
```bash
git clone https://github.com/username/django-employee-crud.git
cd django-employee-crud
```

### 2. Setup Virtual Environment
```bash
# Membuat venv
python -m venv venv

# Aktivasi (Windows)
venv\Scripts\activate

# Aktivasi (Linux/macOS)
source venv/bin/activate
```

### 3. Instalasi Dependensi
```bash
pip install -r requirements.txt
```
*(Catatan: Jika file requirements.txt belum ada, cukup jalankan `pip install django`)*

### 4. Konfigurasi Database
```bash
python manage.py makemigrations
python manage.py migrate
```

### 5. Jalankan Server
```bash
python manage.py runserver
```
Buka browser dan akses [http://127.0.0.1:8000](http://127.0.0.1:8000)

---

## 📂 Struktur Proyek

```text
django-employee-crud/
├── employee_project/       # Konfigurasi Utama Proyek
├── employees/              # App: Logika CRUD Karyawan
│   ├── migrations/         # Database Migrations
│   ├── templates/          # UI Components & Pages
│   ├── static/             # CSS, JS, Images
│   ├── forms.py            # Form Validation Logic
│   ├── models.py           # Database Schema (Employee Model)
│   ├── views.py            # Logic Handlers
│   └── urls.py             # App Routes
├── manage.py               # Django CLI
├── db.sqlite3              # Database File
└── README.md               # Dokumentasi
```

---

## 📝 Contoh Model (Employee)

```python
class Employee(models.Model):
    first_name = models.CharField(max_length=100)
    last_name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)
    position = models.CharField(max_length=100)
    department = models.CharField(max_length=100)
    salary = models.DecimalField(max_digits=10, decimal_places=2)
    joined_date = models.DateField(auto_now_add=True)

    def __str__(self):
        return f"{self.first_name} {self.last_name}"
```

---

## 🤝 Kontribusi

Kontribusi selalu terbuka! Silakan fork repository ini dan kirimkan Pull Request (PR) jika Anda ingin meningkatkan fitur atau memperbaiki bug.

1. Fork Proyek
2. Buat Feature Branch (`git checkout -b feature/FiturKeren`)
3. Commit Perubahan (`git commit -m 'Menambah fitur keren'`)
4. Push ke Branch (`git push origin feature/FiturKeren`)
5. Buka Pull Request

---

## 📄 Lisensi

Didistribusikan di bawah Lisensi MIT. Lihat `LICENSE` untuk informasi lebih lanjut.

---
⭐ **Jangan lupa berikan bintang jika proyek ini membantu Anda!**
Dibuat dengan ❤️ oleh [SiYusup](https://github.com/SiYusup)
