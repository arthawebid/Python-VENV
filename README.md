## Apa itu `venv`?

`venv` adalah modul bawaan Python untuk membuat **virtual environment (lingkungan virtual)**.

Virtual environment adalah lingkungan Python terpisah yang memiliki:

* Interpreter Python sendiri
* Folder `site-packages` sendiri
* Paket (library) yang terisolasi dari Python global

Artinya, setiap project bisa punya versi library yang berbeda tanpa bentrok.

---

## Kenapa `venv` Penting?

Misalnya:

* Project A butuh `Django 3.2`
* Project B butuh `Django 4.2`

Kalau install global, bisa konflik.
Dengan `venv`, masing-masing project aman karena terisolasi.

---

## Cara Menggunakan `venv`

### 1️⃣ Membuat Virtual Environment

Buka terminal / CMD:

```bash
python -m venv nama_env
```

Contoh:

```bash
python -m venv venv
```

Maka akan dibuat folder `venv/`

---

### 2️⃣ Mengaktifkan Virtual Environment

📌 Windows:

```bash
venv\Scripts\activate
```

📌 Linux / Mac:

```bash
source venv/bin/activate
```

Jika aktif, biasanya akan muncul seperti ini:

```bash
(venv) C:\project>
```

---

### 3️⃣ Install Package

Setelah aktif:

```bash
pip install flask
```

Package hanya terinstall di environment tersebut.

---

### 4️⃣ Keluar dari Virtual Environment

```bash
deactivate
```

---

## Struktur Folder `venv`

Biasanya berisi:

```
venv/
 ├── Scripts/      (Windows)
 ├── Lib/
 ├── Include/
 └── pyvenv.cfg
```

---

## Kapan Harus Pakai `venv`?

✔ Saat membuat project baru  
✔ Saat deploy ke VPS  
✔ Saat membuat aplikasi Flask/Django  
✔ Saat ingin menghindari konflik library  

---

