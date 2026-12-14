# Pengenalan Controller & View pada Laravel — Pemrograman Framework (Modul 04)

**Pengembang:**
- **Nama:** Muhammad Hendri Adi Fardana
- **NIM:** `1204220127`
- **Kelas:** `IS-05-01` — S1 Sistem Informasi, Telkom University Surabaya

---

## Ringkasan & Highlight Proyek

Latihan pengembangan aplikasi web **Laravel** (`modul4`) yang menerapkan **Controller**, **Blade View**, *routing*, aset *frontend* berbasis **Vite** & **Bootstrap**, serta validasi form pada fitur manajemen data karyawan.

- **Controller & Routing:** Mengimplementasikan `HomeController@index`, *invokable* `ProfileController` (`__invoke`), dan *resource controller* `EmployeeController` (`Route::resource('employees', ...)`).
- **Blade View & Aset Vite:** Menyusun *template* Blade (`welcome.blade.php`, `home.blade.php`, `profile.blade.php`, `employee.index`, `employee.create`) dengan *passing data* (`$pageTitle` / `compact`), Bootstrap, Bootstrap Icons, dan `@vite`.
- **Validasi & Keamanan Form:** Menangani pengiriman data lewat `EmployeeController@store` dengan proteksi `@csrf`, validasi input (`required`, `email`, `numeric`), penampilan pesan *error*, serta *repopulating form* saat validasi gagal.

## Tautan & Stack Utama

- **Repository GitHub:** `https://github.com/hendrii1/PF5`
- **Teknologi:** Laravel, PHP, Blade, Vite, Bootstrap, Bootstrap Icons

## Komponen & Route Utama

- **Controller:** `HomeController`, `ProfileController` (*invokable*), `EmployeeController` (*resource*)
- **Route Utama:** `/`, `/home`, `/profile`, serta *resource route* `/employees` (`index`, `create`, `store`, `show`, `edit`, `update`, `destroy`)
- **View:** `welcome.blade.php`, `home`, `profile`, `employee.index`, `employee.create`

## Cara Menjalankan

1. Pasang dependensi PHP dan aset *frontend* pada proyek Laravel:
   ```bash
   composer install
   npm install