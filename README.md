# Panduan Pemilihan Alert/Toast untuk Laravel + Livewire

Dokumen ini berisi panduan singkat untuk memilih library **alert/toast** yang aman, stabil, dan sudah terbukti battle-proven ketika digunakan dengan **Laravel + Livewire**.

---

## ✅ Rekomendasi Terbaik (Aman & Stabil)

### 1. **SweetAlert2**

* Fungsi: Modal + toast (komplit).
* Kelebihan:

  * Reactive dengan Livewire.
  * Bisa dipakai untuk konfirmasi (misal: delete data).
  * Tampilan modern, customizable.
* Cocok untuk: Notifikasi kecil (toast) atau interaksi konfirmasi.

#### Contoh penggunaan:

```php
// Livewire Component
$this->dispatch('swal:confirm', [
    'title' => 'Yakin mau hapus?',
    'text' => 'Data tidak bisa dikembalikan!',
]);
```

```js
// resources/js/app.js
window.addEventListener('swal:confirm', event => {
    Swal.fire({
        title: event.detail.title,
        text: event.detail.text,
        icon: 'warning',
        showCancelButton: true,
        confirmButtonText: 'Ya, hapus!',
    });
});
```

---

### 2. **WireUI notify()**

* Fungsi: Built-in notification untuk Livewire.
* Kelebihan:

  * Native integrasi Livewire.
  * Reactive secara otomatis.
  * Ringan dan minimal setup.
* Cocok untuk: Project yang full berbasis Livewire.

#### Contoh penggunaan:

```php
// Livewire Component
$this->notification()->success(
    $title = 'Data berhasil disimpan',
    $description = 'Semua perubahan sudah masuk ke database.'
);
```

---

### 3. **Toastr.js**

* Fungsi: Toast ringan.
* Kelebihan:

  * Lama dipakai (battle proven).
  * Ringan & stabil.
  * Aman dipakai bareng Livewire.
* Cocok untuk: Notifikasi cepat tanpa modal.

#### Contoh penggunaan:

```php
// Livewire Component
$this->dispatch('toastr:success', [
    'message' => 'Data berhasil diperbarui!'
]);
```

```js
// resources/js/app.js
window.addEventListener('toastr:success', event => {
    toastr.success(event.detail.message);
});
```

---

## ⚠️ Yang Sebaiknya Dihindari (Kurang Stabil di Livewire)

### 1. **Notyf.js**

* Masalah: Tidak reactive → notif sering tidak muncul setelah Livewire re-render.

### 2. **iziToast**

* Masalah: Terkadang konflik dengan DOM Livewire → notif hilang/re-render.

### 3. **PNotify**

* Masalah: Terlalu berat, fitur kepanjangan untuk sekadar notif.

### 4. **Bootstrap Native Alert** (dismissible alert HTML)

* Masalah: Harus render manual → notif hilang setelah Livewire update DOM.

---

## 🔑 Tips Penggunaan dengan Livewire

* Gunakan **event Livewire** untuk trigger alert/toast (misal: `$dispatch('swal:confirm')`).
* Untuk **toast ringan**, pilih **Toastr.js** atau **WireUI notify()**.
* Untuk **modal konfirmasi/aksi besar**, pilih **SweetAlert2**.
* Jangan campur terlalu banyak library → pilih 1–2 saja biar clean.

---

## 📌 Kesimpulan

* **Pilihan paling aman & fleksibel:** SweetAlert2.
* **Pilihan native Livewire:** WireUI notify().
* **Pilihan ringan klasik:** Toastr.js.

Kalau butuh modal + konfirmasi → pakai **SweetAlert2**. Kalau cuma butuh toast → pakai **WireUI notify()** atau **Toastr.js**.
