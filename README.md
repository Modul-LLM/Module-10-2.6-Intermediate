# Module-10-2.6-Intermediate
Continued Pretraining

# Hands-on Komdigi: Modul 2.6 - Ekstraksi Data Terstruktur & Validasi

Selamat datang di *repository hands-on* untuk **Modul 2.6: Ekstraksi Data Terstruktur**!

**Tujuan:**
Di modul ini, kita belajar mengubah LLM dari "Chatbot" menjadi "Mesin Pemroses Data". Notebook ini (`Modul_2_6_Structured_Extraction.ipynb`) dirancang untuk mempraktikkan *stack* modern ekstraksi data:
1.  **Pydantic:** Mendefinisikan skema data yang kaku dan melakukan validasi tipe.
2.  **Instructor:** Menggunakan *library* patching untuk melakukan ekstraksi, validasi, dan *auto-retry* dalam satu baris kode.

**Materi Praktik:**
* Membuat *Data Model* dengan Pydantic (`BaseModel`).
* Menggunakan OpenAI API dengan *JSON Mode* via Instructor.
* Simulasi kasus data "kotor" dan melihat bagaimana *Type Coercion* memperbaikinya.
* Implementasi *Self-Correction Loop* saat validasi gagal.

**Prasyarat:**
* Akun Google Colab.
* **API Key OpenAI** (Wajib, karena Instructor bekerja terbaik dengan model GPT-3.5/4 yang mendukung *Function Calling* kuat).
    * *Catatan: Jika tidak memiliki API Key, notebook menyediakan mode Mock/Simulasi agar Anda tetap bisa belajar logikanya.*

---

## Cara Menjalankan Notebook

Klik *badge* di bawah untuk membuka *notebook* langsung di Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1N7FOe0p3LJkv42pPtW5GC7yb-NS4tAVv?usp=sharing)

**Hasil yang Diharapkan:**
Anda akan melihat bagaimana teks ulasan produk yang tidak terstruktur ("Barangnya bagus tapi pengiriman lama...") diubah secara ajaib menjadi objek Python rapi `ProductReview(rating=4.0, delivery_issue=True)` yang siap masuk database.

Selamat mencoba menjinakkan output LLM!
