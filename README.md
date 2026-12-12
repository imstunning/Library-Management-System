# Library Management System

Aplikasi perpustakaan berbasis web untuk mengelola katalog buku, pengajuan peminjaman, dan pengembalian. Proyek ini menggunakan **Java Servlet, JSP, dan PostgreSQL**, dengan akses untuk **admin** dan **mahasiswa (student)**.

## Fitur

### Mahasiswa

- Registrasi akun dan login.
- Melihat katalog, mencari buku, dan memfilter berdasarkan kategori.
- Mengajukan peminjaman dengan tanggal pinjam dan tanggal kembali.
- Melihat riwayat serta status pengajuan.
- Mengedit atau membatalkan pengajuan sendiri selama masih berstatus `pending`.

### Admin

- Menambah, mengedit, dan menghapus buku beserta stok dan informasi penerbitannya.
- Melihat pengajuan peminjaman dan memfilter berdasarkan status.
- Menyetujui atau menolak pengajuan dengan catatan admin.
- Mencatat pengembalian dan memperbarui stok buku.

## Teknologi

| Komponen | Teknologi |
| --- | --- |
| Bahasa | Java, target kompilasi 11 |
| Web | Jakarta Servlet API 5.0, JSP API 3.0, JSTL 2.0 |
| Database | PostgreSQL, JDBC Driver 42.6.0 |
| Build | Apache Maven, paket WAR |
| Server | Apache Tomcat 10.x |
| Pendukung | Gson 2.10.1, SLF4J 2.0.7 |

Daftar dependensi dan plugin lengkap tersedia di [pom.xml](pom.xml).

## Persiapan

Instal perangkat berikut:

- **JDK 11 atau lebih baru**; pastikan `JAVA_HOME` mengarah ke JDK.
- **Apache Maven 3.x**, tersedia melalui perintah `mvn`.
- **PostgreSQL** beserta klien `psql`.
- **Apache Tomcat 10.x** untuk deployment WAR. Tomcat 9 menggunakan namespace `javax.servlet`, sedangkan proyek ini memakai `jakarta.servlet`.
- **Git** untuk mengunduh repository.

Periksa instalasi:

```sh
java -version
mvn -version
psql --version
```

## Instalasi dan Menjalankan Aplikasi

### 1. Clone repository

```sh
git clone https://github.com/imstunning/Library-Management-System.git
cd Library-Management-System
```

Jalankan perintah berikutnya dari direktori utama proyek.

### 2. Siapkan database

> **Penting:** [schema.sql](database/schema.sql) menghapus tabel `borrow_requests`, `books`, dan `users` sebelum membuat ulang tabel. Gunakan database pengembangan baru; jangan menjalankannya pada data yang ingin dipertahankan.

Buat database:

```sh
psql -U postgres -h localhost -p 5432 -d postgres -c "CREATE DATABASE library_db;"
```

Impor struktur tabel, lalu data contoh:

```sh
psql -U postgres -h localhost -p 5432 -d library_db -v ON_ERROR_STOP=1 -f database/schema.sql
psql -U postgres -h localhost -p 5432 -d library_db -v ON_ERROR_STOP=1 -f database/seed.sql
```

Data contoh menyediakan akun demo, katalog buku, dan contoh pengajuan peminjaman. Jika database sudah ada, lewati perintah pembuatannya dan pastikan aman untuk mengimpor skema.

### 3. Atur koneksi database

Edit [config.properties](src/main/resources/config.properties):

```properties
db.url=jdbc:postgresql://localhost:5432/library_db
db.username=postgres
db.password=GANTI_DENGAN_PASSWORD_POSTGRESQL_LOKAL
db.driver=org.postgresql.Driver
```

Ganti placeholder password dengan password PostgreSQL lokalmu.

**Konfigurasi yang benar-benar dibaca aplikasi adalah file ini**, melalui [DBUtil.java](src/main/java/com/library/util/DBUtil.java). Mengubah [context.xml](src/main/webapp/META-INF/context.xml) saja tidak mengubah koneksi yang digunakan DAO. Build ulang dan deploy ulang setelah mengubah konfigurasi.

### 4. Build aplikasi

```sh
mvn clean package
```

Hasil build adalah `target/library-system.war`.

### 5. Deploy ke Tomcat

1. Salin `target/library-system.war` ke direktori `webapps` pada instalasi Tomcat.
2. Jalankan Tomcat melalui `bin/startup.bat` di Windows atau `bin/startup.sh` di Linux/macOS.
3. Buka **http://localhost:8080/library-system/**.

Alamat di atas menggunakan port default `8080`. Sesuaikan jika konfigurasi Tomcat berbeda.

### Skrip bantuan Windows

| Skrip | Fungsi |
| --- | --- |
| [setup_database.bat](setup_database.bat) | Membuat database, menjalankan skema, dan mengisi data contoh |
| [setup_server.bat](setup_server.bat) | Build WAR serta menawarkan deployment dan menjalankan Tomcat |
| [run.bat](run.bat) | Menjalankan konfigurasi Cargo melalui `mvn cargo:run` |

Untuk deployment melalui skrip, sesuaikan `TOMCAT_HOME` di [setup_server.bat](setup_server.bat) dengan lokasi instalasi Tomcat milikmu.

**Catatan:** skrip database tetap menjalankan skema yang menghapus tabel meskipun kamu memilih tidak membuat ulang database. Petunjuk kredensial di skrip juga menyebut konfigurasi JNDI; ikuti langkah konfigurasi aplikasi di atas.

Konfigurasi Cargo tersedia di [pom.xml](pom.xml). Jika `mvn cargo:run` gagal karena dukungan container embedded, gunakan deployment WAR ke Tomcat seperti langkah utama di atas.

## Akun Demo

Akun berikut tersedia setelah mengimpor [seed.sql](database/seed.sql):

| Peran | Username | Password |
| --- | --- | --- |
| Admin | `admin` | `admin123` |
| Mahasiswa | `john_doe` | `student123` |
| Mahasiswa | `jane_smith` | `student123` |
| Mahasiswa | `bob_wilson` | `student123` |
| Mahasiswa | `alice_brown` | `student123` |

Akun dan password ini hanya untuk demo lokal. Implementasi autentikasi saat ini membandingkan password sebagai teks biasa di [UserDAO.java](src/main/java/com/library/dao/UserDAO.java); keberadaan utilitas BCrypt belum berarti alur login sudah menggunakan hashing.

## Alur Peminjaman

1. Mahasiswa memilih buku yang tersedia dan mengajukan peminjaman.
2. Pengajuan baru mendapat status `pending`.
3. Admin menyetujui pengajuan menjadi `approved` atau menolaknya menjadi `rejected`.
4. Persetujuan mengurangi stok buku.
5. Saat buku dikembalikan, admin mengubah status `approved` menjadi `returned`, sehingga stok bertambah kembali.

## Struktur Proyek

```text
Library-Management-System/
├── database/
│   ├── schema.sql              # Tabel, indeks, dan trigger PostgreSQL
│   └── seed.sql                # Data contoh
├── src/main/
│   ├── java/com/library/
│   │   ├── dao/                # Akses database
│   │   ├── model/              # Model buku, pengguna, dan peminjaman
│   │   ├── servlet/            # Penanganan request HTTP
│   │   └── util/               # Utilitas database, tanggal, dan password
│   ├── resources/
│   │   └── config.properties   # Konfigurasi aplikasi dan database
│   └── webapp/
│       ├── META-INF/           # Konfigurasi context
│       ├── WEB-INF/            # web.xml dan pemetaan servlet
│       └── *.jsp               # Halaman antarmuka
├── pom.xml
├── run.bat
├── setup_database.bat
└── setup_server.bat
```

Aplikasi memisahkan tampilan JSP, penanganan request pada servlet, model data, dan akses PostgreSQL melalui DAO.
