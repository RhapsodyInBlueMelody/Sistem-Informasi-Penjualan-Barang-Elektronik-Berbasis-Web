# 🚀 Instruksi Penyiapan Lingkungan Proyek

Dokumen ini memuat langkah-langkah untuk menyiapkan lingkungan pengembangan proyek, dibedakan berdasarkan sistem operasi dan peran tim.

---

## 💻 Untuk Pengembang Back-end (Linux dengan Podman)

### ⚙️ Prasyarat

Pastikan Anda telah menginstal yang berikut:

1.  **Podman**
2.  **podman-compose** (Instal dengan `pip install podman-compose` atau *package manager* distro Anda)

### 🛠️ Langkah-langkah Penyiapan

1.  **Kloning Repositori**
    ```bash
    git clone <url-repo-anda>
    cd <folder-proyek>
    ```

2.  **Buat File Konfigurasi Container**
    Buat file-file yang diperlukan berikut di *root* folder proyek:
    * `Containerfile`
    * `apache-config.conf`
    * `podman-compose.yml`

3.  **Instal CodeIgniter (Jika Diperlukan)**
    Jika *skeleton* CodeIgniter belum ada di repositori, jalankan:
    ```bash
    podman run --rm -v ./:/app:z docker.io/library/composer create-project codeigniter4/appstarter temp
    mv temp/* temp/.* . 2>/dev/null || true
    rm -rf temp
    ```

4.  **Bangun dan Mulai Container**
    Perintah ini akan membangun citra (*image*) dan menjalankan layanan dalam mode *detached* (`-d`).
    ```bash
    podman-compose up -d --build
    ```

5.  **Install Dependencies**
    Jika folder `vendor/` tidak ada:
    ```bash
    podman exec -it codeigniter_app composer install
    ```

6.  **Aktifkan Mode Development**
    ```bash
    cp env .env
    nano .env
    # Ubah: CI_ENVIRONMENT = development
    ```

7.  **Set Permissions**
    ```bash
    chmod -R 777 writable/
    ```

8.  **Akses Aplikasi dan Database Web**
    * Aplikasi Utama: **http://localhost:8080**
    * phpMyAdmin: **http://localhost:8081**

9.  **Konfigurasi Database CodeIgniter**
    Edit file `.env` dengan kredensial berikut:
    ```
    database.default.hostname = db
    database.default.database = ci_database
    database.default.username = ci_user
    database.default.password = ci_password
    database.default.DBDriver = MySQLi
    ```

### 💡 Perintah Podman Berguna

| Perintah | Deskripsi |
| :--- | :--- |
| `podman-compose up -d` | Mulai container |
| `podman-compose down` | Hentikan container |
| `podman-compose logs -f` | Lihat log secara *real-time* |
| `podman-compose up -d --build` | Bangun ulang dan mulai ulang container setelah perubahan |
| `podman exec -it codeigniter_app bash` | Akses *shell* container aplikasi |
| `podman exec -it codeigniter_db mysql -u ci_user -p` | Akses *shell* MySQL |

---

## 🖥️ Untuk Pengembang Front-end & Database (Windows dengan XAMPP/Laragon)

### Opsi 1: XAMPP

1.  **Instalasi XAMPP**
    * Unduh dan instal XAMPP dari: **https://www.apachefriends.org/**
    * Instal ke lokasi default (`C:\xampp`).

2.  **Kloning Repositori**
    ```bash
    git clone <url-repo-anda>
    cd C:\xampp\htdocs\
    # Pindahkan proyek Anda ke folder htdocs
    ```

3.  **Install Dependencies**
    ```bash
    cd <folder-proyek>
    composer install
    ```

4.  **Aktifkan Mode Development**
    ```bash
    copy env .env
    # Edit .env, ubah: CI_ENVIRONMENT = development
    ```

5.  **Jalankan Layanan**
    Mulai **Apache** dan **MySQL** dari XAMPP Control Panel.

6.  **Konfigurasi Database**
    * Buka phpMyAdmin: **http://localhost/phpmyadmin**
    * Buat database: `ci_database`
    * Buat user: `ci_user` dengan password: `ci_password`
    * Berikan semua hak istimewa (*privileges*) kepada `ci_user` pada `ci_database`.

7.  **Jalankan Migrasi Database**
    ```bash
    php spark migrate
    ```

8.  **Konfigurasi CodeIgniter**
    Edit file `.env` dengan kredensial berikut:
    ```
    database.default.hostname = localhost
    database.default.database = ci_database
    database.default.username = ci_user
    database.default.password = ci_password
    database.default.DBDriver = MySQLi
    ```

9.  **Akses Aplikasi**
    * Aplikasi: **http://localhost/<folder-proyek>/public**
    * *Opsional:* Siapkan *virtual host* untuk URL yang lebih rapi.

### Opsi 2: Laragon

1.  **Instalasi Laragon**
    * Unduh dan instal Laragon dari: **https://laragon.org/download/**
    * Instal dan jalankan Laragon.

2.  **Kloning Repositori**
    Kloning repositori ke folder `www` Laragon:
    ```
    C:\laragon\www\<nama-proyek>
    ```
    Laragon akan otomatis membuat *Pretty URL*: **http://<nama-proyek>.test**

3.  **Install Dependencies**
    ```bash
    composer install
    ```

4.  **Aktifkan Mode Development**
    ```bash
    copy env .env
    # Edit .env, ubah: CI_ENVIRONMENT = development
    ```

5.  **Buat Database**
    Klik kanan ikon *tray* Laragon → **MySQL** → **Create database**.
    * Nama Database: `ci_database`

6.  **Konfigurasi CodeIgniter**
    Edit file `.env` (hostname = `localhost`)

7.  **Jalankan Migrasi Database**
    ```bash
    php spark migrate
    ```

---

## 🗃️ Pengelolaan Database dengan Migrasi

### Kenapa Menggunakan Migrasi?

Migrasi memungkinkan skema database di-*version control* melalui Git, sehingga semua anggota tim memiliki struktur database yang sama.

### Membuat Migrasi Baru

**Untuk Pengembang Database:**

```bash
# Di Linux (Podman)
podman exec -it codeigniter_app php spark make:migration NamaMigrasi

# Di Windows (XAMPP/Laragon)
php spark make:migration NamaMigrasi
```

Contoh: Membuat tabel `users`
```bash
php spark make:migration CreateUsersTable
```

File akan dibuat di `app/Database/Migrations/`. Edit file tersebut:

```php
<?php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateUsersTable extends Migration
{
    public function up()
    {
        $this->forge->addField([
            'id' => [
                'type'           => 'INT',
                'constraint'     => 11,
                'unsigned'       => true,
                'auto_increment' => true,
            ],
            'username' => [
                'type'       => 'VARCHAR',
                'constraint' => '100',
                'unique'     => true,
            ],
            'email' => [
                'type'       => 'VARCHAR',
                'constraint' => '255',
                'unique'     => true,
            ],
            'password' => [
                'type'       => 'VARCHAR',
                'constraint' => '255',
            ],
            'created_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
            'updated_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
        ]);
        $this->forge->addKey('id', true);
        $this->forge->createTable('users');
    }

    public function down()
    {
        $this->forge->dropTable('users');
    }
}
```

### Menjalankan Migrasi

```bash
# Jalankan semua migrasi yang belum dijalankan
php spark migrate

# Rollback migrasi terakhir
php spark migrate:rollback

# Cek status migrasi
php spark migrate:status
```

### Workflow Tim untuk Database

1. **Pengembang Database** membuat/mendesain tabel di phpMyAdmin
2. **Pengembang Database** menulis file migrasi berdasarkan desain tersebut
3. **Commit** file migrasi ke Git
4. **Anggota Tim Lain** melakukan `git pull` dan `php spark migrate`
5. Semua database lokal akan memiliki struktur yang sama!

### Seeder untuk Data Sampel

Untuk mengisi data dummy/testing:

```bash
# Buat seeder
php spark make:seeder UserSeeder
```

Edit `app/Database/Seeds/UserSeeder.php`:

```php
<?php

namespace App\Database\Seeds;

use CodeIgniter\Database\Seeder;

class UserSeeder extends Seeder
{
    public function run()
    {
        $data = [
            [
                'username' => 'admin',
                'email'    => 'admin@example.com',
                'password' => password_hash('admin123', PASSWORD_DEFAULT),
            ],
            [
                'username' => 'user1',
                'email'    => 'user1@example.com',
                'password' => password_hash('user123', PASSWORD_DEFAULT),
            ],
        ];

        $this->db->table('users')->insertBatch($data);
    }
}
```

Jalankan seeder:
```bash
php spark db:seed UserSeeder
```

---

## 🔌 Komunikasi API antara Back-end dan Front-end

### Dokumentasi Endpoint

Semua dokumentasi API berada di file **`docs/API.md`**. Pengembang back-end wajib memperbarui dokumentasi setiap kali menambah/mengubah endpoint.

### Format Dokumentasi API

```markdown
## Endpoint: Get All Users

**Method:** GET  
**URL:** `/api/users`  
**Auth Required:** No

**Success Response:**
```json
{
  "status": "success",
  "data": [
    {
      "id": 1,
      "username": "john_doe",
      "email": "john@example.com"
    }
  ]
}
```

**Error Response:**
```json
{
  "status": "error",
  "message": "Database connection failed"
}
```
```

### Cara Pengembang Front-end Menggunakan API

1. Baca dokumentasi di `docs/API.md`
2. Test endpoint menggunakan:
   - Browser untuk GET requests
   - Postman/Insomnia untuk semua requests
   - curl command
3. Implementasikan di kode front-end

### Contoh Penggunaan dengan Fetch API

```javascript
// GET Request
fetch('http://localhost:8080/api/users')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));

// POST Request
fetch('http://localhost:8080/api/users', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    username: 'newuser',
    email: 'newuser@example.com',
    password: 'password123'
  })
})
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```

### Testing API dengan curl

```bash
# GET
curl http://localhost:8080/api/users

# POST
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","email":"test@example.com","password":"pass123"}'

# PUT
curl -X PUT http://localhost:8080/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"username":"updated_user"}'

# DELETE
curl -X DELETE http://localhost:8080/api/users/1
```

---

## ℹ️ Catatan Penting untuk Tim

### Kredensial Database (Pengembangan)

| Item | Nilai | Catatan |
| :--- | :--- | :--- |
| **Nama Database** | `ci_database` | Digunakan untuk semua lingkungan |
| **Username** | `ci_user` | |
| **Password** | `ci_password` | |
| **Root Password** | `root_password` | **Hanya** untuk lingkungan Podman |

### Konfigurasi Port

| Lingkungan | Layanan | Alamat Akses |
| :--- | :--- | :--- |
| **Podman (Linux)** | Aplikasi | `http://localhost:8080` |
| | phpMyAdmin | `http://localhost:8081` |
| | MySQL | `localhost:3306` |
| **XAMPP/Laragon (Windows)** | Aplikasi | `http://localhost/<folder-proyek>/public` atau `http://<nama-proyek>.test` |
| | phpMyAdmin | `http://localhost/phpmyadmin` |
| | MySQL | `localhost:3306` |

### Alur Kerja Git (Git Workflow)

* **Selalu tarik (*pull*) perubahan terbaru** sebelum memulai kerja: `git pull`
* **Buat *feature branch*** untuk pekerjaan baru: `git checkout -b feature/nama-fitur-anda`
* **Lakukan *commit*** secara berkala dengan pesan yang jelas dan deskriptif.
* **Lakukan *push*** dan **buat *Pull Request* (PR)** ke branch utama untuk *review*.

### File untuk .gitignore

Pastikan file-file berikut diabaikan oleh Git untuk menjaga kebersihan repositori:

```gitignore
.env
vendor/
writable/cache/*
writable/logs/*
writable/session/*
writable/uploads/*
!writable/cache/.htaccess
!writable/logs/.htaccess
!writable/session/.htaccess
!writable/uploads/.htaccess
phpunit.xml
.phpunit.result.cache
```

### Struktur Folder Proyek

```
project-root/
├── app/
│   ├── Config/
│   │   └── Database.php
│   ├── Controllers/
│   ├── Database/
│   │   ├── Migrations/    # File migrasi database
│   │   └── Seeds/         # Data seeder
│   ├── Models/
│   └── Views/
├── docs/
│   └── API.md             # Dokumentasi API
├── public/
│   └── index.php
├── writable/
├── Containerfile          # Untuk back-end (Podman)
├── apache-config.conf     # Untuk back-end (Podman)
├── podman-compose.yml     # Untuk back-end (Podman)
├── .env                   # Konfigurasi environment (JANGAN commit!)
├── composer.json
└── README.md
```

### Troubleshooting Umum

**Problem:** "Whoops! We seem to have hit a snag"
- **Solusi:** Aktifkan mode development di `.env`: `CI_ENVIRONMENT = development`

**Problem:** "Cache unable to write"
- **Solusi:** Set permissions: `chmod -R 777 writable/`

**Problem:** "Class Locale not found"
- **Solusi:** Install intl extension di container atau XAMPP

**Problem:** Migrasi gagal
- **Solusi:** Cek koneksi database di `.env` dan pastikan database `ci_database` sudah dibuat

**Problem:** Vendor folder kosong
- **Solusi:** Jalankan `composer install`

---

## 📞 Kontak dan Bantuan

Jika mengalami masalah:
1. Cek bagian Troubleshooting di atas
2. Tanyakan di grup tim
3. Hubungi pengembang back-end untuk masalah API
4. Hubungi pengembang database untuk masalah migrasi/skema
