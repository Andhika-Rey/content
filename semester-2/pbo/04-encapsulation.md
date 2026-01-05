# Encapsulation (Enkapsulasi)
**Persona:** Adam Mukharil Bachtiar, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Berorientasi Objek (PBO)
**Code:** 01070
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Fundamental
**Keywords:** encapsulation, access modifier, getter, setter, data hiding, information hiding

---

## 1. Pendahuluan

```
ENCAPSULATION (ENKAPSULASI)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Encapsulation adalah PILAR PERTAMA dari OOP yang membungkus DATA     │
│  dan METHOD dalam satu unit (class) dan MEMBATASI AKSES langsung      │
│  ke komponen internal objek.                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CAPAIAN PEMBELAJARAN:                                                 │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │  MEMAHAMI         │  │  MENGGUNAKAN      │  │  MENERAPKAN       │  │
│  │  KONSEP           │  │  ACCESS           │  │  GETTER &         │  │
│  │  ENCAPSULATION    │  │  MODIFIER         │  │  SETTER           │  │
│  │                   │  │                   │  │                   │  │
│  │  Data hiding,     │  │  public, private, │  │  Best practice,   │  │
│  │  information      │  │  protected,       │  │  validasi data,   │  │
│  │  hiding           │  │  default          │  │  immutable        │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  "Encapsulation is the mechanism of hiding data implementation by      │
│   restricting access to public methods."                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Encapsulation

### 2.1 Definisi Encapsulation

```
DEFINISI ENCAPSULATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ENCAPSULATION ADALAH:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. BUNDLING (Pembungkusan)                                    │   │
│  │     Menggabungkan data (atribut) dan perilaku (method) dalam    │   │
│  │     satu unit yang disebut CLASS.                               │   │
│  │                                                                  │   │
│  │  2. DATA HIDING (Penyembunyian Data)                           │   │
│  │     Menyembunyikan detail implementasi internal dari dunia     │   │
│  │     luar dan hanya mengekspos interface publik.                 │   │
│  │                                                                  │   │
│  │  3. ACCESS CONTROL (Kontrol Akses)                             │   │
│  │     Mengontrol SIAPA yang dapat mengakses dan memodifikasi     │   │
│  │     data internal objek.                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ANALOGI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                     ┌─────────────────┐                         │   │
│  │                     │   KAPSUL OBAT   │                         │   │
│  │                     │  ┌───────────┐  │                         │   │
│  │                     │  │   OBAT    │  │  ← Isi tersembunyi     │   │
│  │                     │  │ (bahan)   │  │    (data hidden)       │   │
│  │                     │  └───────────┘  │                         │   │
│  │                     │   ═══════════   │  ← Cangkang kapsul     │   │
│  │                     └─────────────────┘    (class)              │   │
│  │                                                                  │   │
│  │  Kita tidak perlu tahu komposisi kimia DETAIL dari obat.       │   │
│  │  Kita hanya perlu tahu: CARA MINUM dan MANFAAT-nya.            │   │
│  │                                                                  │   │
│  │  Sama seperti class: user tidak perlu tahu implementasi        │   │
│  │  internal, hanya perlu tahu interface/method publik.           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Mengapa Encapsulation Penting?

```
MANFAAT ENCAPSULATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DATA PROTECTION (Perlindungan Data)                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Data internal dilindungi dari akses tidak sah.                │   │
│  │  Mencegah manipulasi data yang tidak valid.                    │   │
│  │                                                                  │   │
│  │  Contoh: Saldo rekening tidak bisa diubah langsung,            │   │
│  │          harus melalui method setor() atau tarik()             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. FLEXIBILITY (Fleksibilitas)                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Implementasi internal dapat diubah tanpa mempengaruhi         │   │
│  │  kode yang menggunakan class tersebut.                         │   │
│  │                                                                  │   │
│  │  Contoh: Cara menyimpan data bisa diubah dari array ke         │   │
│  │          ArrayList tanpa mengubah interface publik             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. REUSABILITY (Dapat Digunakan Ulang)                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Class yang ter-encapsulate dengan baik dapat digunakan        │   │
│  │  kembali di berbagai proyek tanpa modifikasi.                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. MAINTAINABILITY (Mudah Dipelihara)                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Perubahan di satu tempat tidak menyebabkan efek domino.       │   │
│  │  Debugging lebih mudah karena akses data terkontrol.           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. VALIDATION (Validasi)                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Data dapat divalidasi sebelum diterima atau diubah.           │   │
│  │  Mencegah data yang tidak valid masuk ke sistem.               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Access Modifier

### 3.1 Jenis Access Modifier di Java

```
ACCESS MODIFIER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Access Modifier mengontrol SIAPA yang dapat mengakses class,          │
│  atribut, constructor, dan method.                                     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────────┬─────────┬──────────┬───────────┬───────────┐  │   │
│  │  │   Modifier   │  Class  │ Package  │ Subclass  │  World    │  │   │
│  │  │              │  itself │          │           │ (Other)   │  │   │
│  │  ├──────────────┼─────────┼──────────┼───────────┼───────────┤  │   │
│  │  │   public     │   ✓     │    ✓     │     ✓     │    ✓      │  │   │
│  │  │   protected  │   ✓     │    ✓     │     ✓     │    ✗      │  │   │
│  │  │   (default)  │   ✓     │    ✓     │     ✗     │    ✗      │  │   │
│  │  │   private    │   ✓     │    ✗     │     ✗     │    ✗      │  │   │
│  │  └──────────────┴─────────┴──────────┴───────────┴───────────┘  │   │
│  │                                                                  │   │
│  │  ✓ = Dapat diakses                                              │   │
│  │  ✗ = Tidak dapat diakses                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TINGKAT AKSES (dari paling terbatas ke paling terbuka):              │
│                                                                         │
│       private  ─►  default  ─►  protected  ─►  public                 │
│       (paling       (no                          (paling              │
│        ketat)       keyword)                     terbuka)             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Detail Setiap Access Modifier

```
PENJELASAN ACCESS MODIFIER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PRIVATE                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • HANYA dapat diakses dalam class yang sama                   │   │
│  │  • Tingkat encapsulation TERTINGGI                             │   │
│  │  • Digunakan untuk atribut yang harus dilindungi               │   │
│  │                                                                  │   │
│  │  class Mahasiswa {                                              │   │
│  │      private String nim;     // Hanya bisa diakses di class ini │   │
│  │      private double ipk;                                        │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. DEFAULT (No Keyword / Package-Private)                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Dapat diakses oleh class dalam PACKAGE yang sama            │   │
│  │  • Tidak menggunakan keyword apapun                            │   │
│  │                                                                  │   │
│  │  class Mahasiswa {                                              │   │
│  │      String nama;     // Default - package-private             │   │
│  │      int umur;                                                  │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. PROTECTED                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Dapat diakses dalam package yang sama                       │   │
│  │  • Dapat diakses oleh SUBCLASS di package berbeda             │   │
│  │  • Penting untuk inheritance                                   │   │
│  │                                                                  │   │
│  │  class Mahasiswa {                                              │   │
│  │      protected String jurusan;  // Dapat diakses subclass      │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. PUBLIC                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Dapat diakses dari MANA SAJA                                │   │
│  │  • Digunakan untuk interface publik class                      │   │
│  │                                                                  │   │
│  │  class Mahasiswa {                                              │   │
│  │      public void tampilkanInfo() {  // Dapat diakses siapapun  │   │
│  │          // ...                                                 │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Visualisasi Access Modifier

```
VISUALISASI ACCESS MODIFIER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PACKAGE: com.universitas                                              │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  CLASS: Mahasiswa                                              │    │
│  │  ┌───────────────────────────────────────────────────────────┐ │    │
│  │  │  private String nim       ← Hanya dalam class ini        │ │    │
│  │  │  String nama              ← Package com.universitas      │ │    │
│  │  │  protected double ipk     ← Package + Subclass           │ │    │
│  │  │  public void tampilkan()  ← Dari mana saja               │ │    │
│  │  └───────────────────────────────────────────────────────────┘ │    │
│  │                                                                 │    │
│  │  CLASS: Dosen (same package)                                   │    │
│  │  ┌───────────────────────────────────────────────────────────┐ │    │
│  │  │  ✗ private nim      (tidak bisa)                        │ │    │
│  │  │  ✓ nama              (bisa, same package)               │ │    │
│  │  │  ✓ protected ipk     (bisa, same package)               │ │    │
│  │  │  ✓ public tampilkan  (bisa)                             │ │    │
│  │  └───────────────────────────────────────────────────────────┘ │    │
│  │                                                                 │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  PACKAGE: com.lain (different package)                                 │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  CLASS: MahasiswaBaru extends Mahasiswa (subclass)             │    │
│  │  ┌───────────────────────────────────────────────────────────┐ │    │
│  │  │  ✗ private nim      (tidak bisa)                        │ │    │
│  │  │  ✗ nama              (different package)                │ │    │
│  │  │  ✓ protected ipk     (subclass)                         │ │    │
│  │  │  ✓ public tampilkan  (bisa)                             │ │    │
│  │  └───────────────────────────────────────────────────────────┘ │    │
│  │                                                                 │    │
│  │  CLASS: Manager (bukan subclass)                               │    │
│  │  ┌───────────────────────────────────────────────────────────┐ │    │
│  │  │  ✗ private nim      (tidak bisa)                        │ │    │
│  │  │  ✗ nama              (different package)                │ │    │
│  │  │  ✗ protected ipk     (not subclass)                     │ │    │
│  │  │  ✓ public tampilkan  (bisa)                             │ │    │
│  │  └───────────────────────────────────────────────────────────┘ │    │
│  │                                                                 │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Getter dan Setter

### 4.1 Konsep Getter dan Setter

```
GETTER DAN SETTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Getter dan Setter adalah METHOD PUBLIK yang digunakan untuk           │
│  MENGAKSES dan MENGUBAH atribut private secara terkontrol.            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  GETTER (Accessor)                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Digunakan untuk MENGAMBIL/MEMBACA nilai atribut             │   │
│  │  • Nama method: getNamaAtribut()                               │   │
│  │  • Untuk boolean: isNamaAtribut()                              │   │
│  │  • Mengembalikan nilai atribut                                 │   │
│  │                                                                  │   │
│  │  public String getNama() {                                      │   │
│  │      return this.nama;                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  public boolean isAktif() {                                     │   │
│  │      return this.aktif;                                         │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SETTER (Mutator)                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Digunakan untuk MENGUBAH/MENULIS nilai atribut              │   │
│  │  • Nama method: setNamaAtribut(value)                          │   │
│  │  • Return type biasanya void                                   │   │
│  │  • Dapat menyertakan VALIDASI                                  │   │
│  │                                                                  │   │
│  │  public void setNama(String nama) {                             │   │
│  │      this.nama = nama;                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  public void setUmur(int umur) {                                │   │
│  │      if (umur > 0 && umur < 150) {   // Validasi               │   │
│  │          this.umur = umur;                                      │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Contoh Lengkap Getter dan Setter

```java
public class Mahasiswa {
    
    // ===== ATRIBUT PRIVATE =====
    private String nim;
    private String nama;
    private String jurusan;
    private double ipk;
    private boolean aktif;
    
    // ===== CONSTRUCTOR =====
    public Mahasiswa(String nim, String nama) {
        this.nim = nim;
        this.nama = nama;
        this.jurusan = "";
        this.ipk = 0.0;
        this.aktif = true;
    }
    
    // ===== GETTER =====
    
    public String getNim() {
        return this.nim;
    }
    
    public String getNama() {
        return this.nama;
    }
    
    public String getJurusan() {
        return this.jurusan;
    }
    
    public double getIpk() {
        return this.ipk;
    }
    
    // Getter untuk boolean menggunakan "is"
    public boolean isAktif() {
        return this.aktif;
    }
    
    // ===== SETTER =====
    
    // NIM biasanya tidak boleh diubah setelah dibuat
    // Jadi TIDAK ada setNim()
    
    public void setNama(String nama) {
        if (nama != null && !nama.isEmpty()) {
            this.nama = nama;
        } else {
            System.out.println("Nama tidak valid!");
        }
    }
    
    public void setJurusan(String jurusan) {
        this.jurusan = jurusan;
    }
    
    public void setIpk(double ipk) {
        // Validasi: IPK harus antara 0.0 dan 4.0
        if (ipk >= 0.0 && ipk <= 4.0) {
            this.ipk = ipk;
        } else {
            System.out.println("IPK harus antara 0.0 dan 4.0!");
        }
    }
    
    public void setAktif(boolean aktif) {
        this.aktif = aktif;
    }
}
```

### 4.3 Penggunaan

```java
public class Main {
    public static void main(String[] args) {
        
        Mahasiswa mhs = new Mahasiswa("123456", "Budi Santoso");
        
        // ===== MENGGUNAKAN GETTER =====
        System.out.println("NIM  : " + mhs.getNim());
        System.out.println("Nama : " + mhs.getNama());
        System.out.println("Aktif: " + mhs.isAktif());
        
        // ===== MENGGUNAKAN SETTER =====
        mhs.setJurusan("Informatika");
        mhs.setIpk(3.75);           // Valid
        mhs.setIpk(5.0);            // Tidak valid, akan ditolak
        
        // ===== TIDAK BISA AKSES LANGSUNG =====
        // mhs.nim = "654321";      // ERROR! nim adalah private
        // mhs.ipk = -1.0;          // ERROR! ipk adalah private
        
        // Harus melalui setter (yang melakukan validasi)
        mhs.setIpk(-1.0);           // Ditolak karena tidak valid
        
        System.out.println("IPK  : " + mhs.getIpk());  // Tetap 3.75
    }
}
```

---

## 5. Validasi dalam Setter

### 5.1 Pentingnya Validasi

```
VALIDASI DALAM SETTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TANPA VALIDASI (Akses Langsung):                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // DATA TIDAK VALID DAPAT MASUK!                              │   │
│  │  rekening.saldo = -1000000;   // Saldo negatif?                │   │
│  │  mahasiswa.ipk = 10.0;        // IPK lebih dari 4?             │   │
│  │  produk.stok = -50;           // Stok negatif?                 │   │
│  │  user.email = "bukan-email";  // Format tidak valid?           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DENGAN VALIDASI (Melalui Setter):                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // DATA DIVALIDASI SEBELUM DITERIMA                           │   │
│  │  rekening.setSaldo(-1000000);   // Ditolak!                    │   │
│  │  mahasiswa.setIpk(10.0);        // Ditolak!                    │   │
│  │  produk.setStok(-50);           // Ditolak!                    │   │
│  │  user.setEmail("bukan-email");  // Ditolak!                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Contoh Validasi

```java
public class Produk {
    
    private String kode;
    private String nama;
    private double harga;
    private int stok;
    private String email;
    
    // Setter dengan berbagai jenis validasi
    
    // 1. Validasi range angka
    public void setHarga(double harga) {
        if (harga >= 0) {
            this.harga = harga;
        } else {
            throw new IllegalArgumentException("Harga tidak boleh negatif!");
        }
    }
    
    public void setStok(int stok) {
        if (stok >= 0) {
            this.stok = stok;
        } else {
            throw new IllegalArgumentException("Stok tidak boleh negatif!");
        }
    }
    
    // 2. Validasi string tidak kosong
    public void setNama(String nama) {
        if (nama != null && !nama.trim().isEmpty()) {
            this.nama = nama.trim();
        } else {
            throw new IllegalArgumentException("Nama tidak boleh kosong!");
        }
    }
    
    // 3. Validasi format (regex)
    public void setEmail(String email) {
        // Validasi sederhana untuk email
        if (email != null && email.matches("^[\\w.-]+@[\\w.-]+\\.[a-zA-Z]{2,}$")) {
            this.email = email;
        } else {
            throw new IllegalArgumentException("Format email tidak valid!");
        }
    }
    
    // 4. Validasi kode produk (pattern tertentu)
    public void setKode(String kode) {
        // Kode harus format: PRD-XXXX (PRD diikuti 4 digit)
        if (kode != null && kode.matches("PRD-\\d{4}")) {
            this.kode = kode;
        } else {
            throw new IllegalArgumentException("Format kode: PRD-XXXX");
        }
    }
    
    // 5. Validasi dengan return boolean
    public boolean updateHarga(double hargaBaru) {
        if (hargaBaru >= 0) {
            this.harga = hargaBaru;
            return true;
        }
        return false;
    }
}
```

---

## 6. Best Practice Encapsulation

### 6.1 Aturan Dasar

```
BEST PRACTICE ENCAPSULATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SEMUA ATRIBUT HARUS PRIVATE                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ private String nama;                                        │   │
│  │  ✓ private int umur;                                           │   │
│  │  ✗ public String nama;    // HINDARI!                         │   │
│  │  ✗ String nama;           // HINDARI!                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. SEDIAKAN GETTER JIKA PERLU DIBACA                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Tidak semua atribut perlu getter.                             │   │
│  │  Pikirkan: "Apakah user PERLU membaca nilai ini?"              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. SEDIAKAN SETTER JIKA PERLU DIUBAH                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Tidak semua atribut perlu setter.                             │   │
│  │  Beberapa atribut sebaiknya IMMUTABLE (tidak bisa diubah).     │   │
│  │  Contoh: ID, tanggal pembuatan                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. SELALU VALIDASI DALAM SETTER                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Jangan percaya input dari luar.                               │   │
│  │  Validasi: null check, range, format, dll.                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. GETTER DAPAT MENGEMBALIKAN COPY (untuk mutable objects)            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  public Date getTanggalLahir() {                               │   │
│  │      return new Date(tanggalLahir.getTime());  // Return copy  │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Contoh Class dengan Encapsulation yang Baik

```java
import java.time.LocalDate;

public class Pegawai {
    
    // ===== SEMUA ATRIBUT PRIVATE =====
    private final String nip;              // Tidak bisa diubah (final)
    private String nama;
    private String departemen;
    private double gaji;
    private LocalDate tanggalMasuk;
    private boolean aktif;
    
    // ===== CONSTRUCTOR =====
    public Pegawai(String nip, String nama, double gajiAwal) {
        // Validasi dalam constructor juga penting
        if (nip == null || nip.isEmpty()) {
            throw new IllegalArgumentException("NIP tidak boleh kosong");
        }
        if (nama == null || nama.isEmpty()) {
            throw new IllegalArgumentException("Nama tidak boleh kosong");
        }
        if (gajiAwal < 0) {
            throw new IllegalArgumentException("Gaji tidak boleh negatif");
        }
        
        this.nip = nip;
        this.nama = nama;
        this.gaji = gajiAwal;
        this.departemen = "";
        this.tanggalMasuk = LocalDate.now();
        this.aktif = true;
    }
    
    // ===== GETTER =====
    
    public String getNip() {
        return nip;  // NIP tidak bisa diubah, tidak ada setNip()
    }
    
    public String getNama() {
        return nama;
    }
    
    public String getDepartemen() {
        return departemen;
    }
    
    public double getGaji() {
        return gaji;
    }
    
    // Mengembalikan copy untuk mencegah modifikasi
    public LocalDate getTanggalMasuk() {
        return tanggalMasuk;  // LocalDate is immutable, safe to return
    }
    
    public boolean isAktif() {
        return aktif;
    }
    
    // Getter computed value (tidak ada atribut langsung)
    public int getLamaBekerja() {
        return LocalDate.now().getYear() - tanggalMasuk.getYear();
    }
    
    // ===== SETTER DENGAN VALIDASI =====
    
    // Tidak ada setNip() - NIP immutable
    
    public void setNama(String nama) {
        if (nama != null && !nama.trim().isEmpty()) {
            this.nama = nama.trim();
        }
    }
    
    public void setDepartemen(String departemen) {
        this.departemen = departemen != null ? departemen : "";
    }
    
    public void setGaji(double gaji) {
        if (gaji >= 0) {
            this.gaji = gaji;
        }
    }
    
    // Tidak ada setTanggalMasuk() - tidak bisa diubah
    
    // Method bisnis untuk mengubah status
    public void nonaktifkan() {
        this.aktif = false;
    }
    
    public void aktifkan() {
        this.aktif = true;
    }
    
    // Method bisnis untuk menaikkan gaji
    public void naikkanGaji(double persen) {
        if (persen > 0 && persen <= 100) {
            this.gaji += this.gaji * persen / 100;
        }
    }
}
```

---

## 7. Immutable Class

### 7.1 Konsep Immutable

```
IMMUTABLE CLASS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Immutable Class adalah class yang TIDAK BISA DIUBAH setelah dibuat.  │
│  Semua atributnya bersifat final dan tidak ada setter.                 │
│                                                                         │
│  ATURAN MEMBUAT IMMUTABLE CLASS:                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Deklarasikan class sebagai final (tidak bisa di-extend)   │   │
│  │  2. Semua atribut private dan final                            │   │
│  │  3. Tidak ada setter method                                    │   │
│  │  4. Inisialisasi semua atribut di constructor                 │   │
│  │  5. Untuk atribut mutable, kembalikan copy di getter          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH IMMUTABLE CLASS DI JAVA:                                       │
│  • String                                                              │
│  • Integer, Double, dll (wrapper classes)                              │
│  • LocalDate, LocalTime, LocalDateTime                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Contoh Immutable Class

```java
// Class final - tidak bisa di-extend
public final class Koordinat {
    
    // Semua atribut private dan final
    private final double latitude;
    private final double longitude;
    
    // Constructor untuk inisialisasi
    public Koordinat(double latitude, double longitude) {
        this.latitude = latitude;
        this.longitude = longitude;
    }
    
    // Hanya getter, TIDAK ADA setter
    public double getLatitude() {
        return latitude;
    }
    
    public double getLongitude() {
        return longitude;
    }
    
    // Method yang mengembalikan objek BARU (bukan mengubah objek ini)
    public Koordinat pindah(double deltaLat, double deltaLong) {
        return new Koordinat(
            this.latitude + deltaLat,
            this.longitude + deltaLong
        );
    }
    
    @Override
    public String toString() {
        return "(" + latitude + ", " + longitude + ")";
    }
}

// Penggunaan
public class Main {
    public static void main(String[] args) {
        Koordinat posisi1 = new Koordinat(-6.9175, 107.6191);  // Bandung
        
        // Tidak bisa mengubah posisi1!
        // posisi1.latitude = 0;    // ERROR! final
        // posisi1.setLatitude(0);  // ERROR! tidak ada setter
        
        // Untuk "mengubah", buat objek baru
        Koordinat posisi2 = posisi1.pindah(0.5, 0.5);
        
        System.out.println("Posisi 1: " + posisi1);  // Tidak berubah
        System.out.println("Posisi 2: " + posisi2);  // Posisi baru
    }
}
```

---

## 8. Contoh Program Lengkap

### 8.1 Sistem Rekening Bank dengan Encapsulation

```java
public class RekeningBank {
    
    // ===== PRIVATE ATTRIBUTES =====
    private final String nomorRekening;  // Immutable
    private String namaPemilik;
    private double saldo;
    private String pin;
    private boolean aktif;
    private int percobaaninvalid;
    
    private static final int MAX_INVALID = 3;
    
    // ===== CONSTRUCTOR =====
    public RekeningBank(String nomorRekening, String namaPemilik, String pin) {
        if (pin == null || pin.length() != 6) {
            throw new IllegalArgumentException("PIN harus 6 digit");
        }
        
        this.nomorRekening = nomorRekening;
        this.namaPemilik = namaPemilik;
        this.pin = pin;
        this.saldo = 0;
        this.aktif = true;
        this.percobaaninvalid = 0;
    }
    
    // ===== GETTER =====
    
    public String getNomorRekening() {
        return nomorRekening;
    }
    
    public String getNamaPemilik() {
        return namaPemilik;
    }
    
    public double getSaldo() {
        return saldo;  // Read-only, diubah melalui setor/tarik
    }
    
    public boolean isAktif() {
        return aktif;
    }
    
    // PIN tidak ada getter untuk keamanan!
    
    // ===== SETTER (terbatas) =====
    
    public void setNamaPemilik(String namaPemilik) {
        if (namaPemilik != null && !namaPemilik.trim().isEmpty()) {
            this.namaPemilik = namaPemilik.trim();
        }
    }
    
    // Saldo tidak bisa di-set langsung!
    // Harus melalui setor() atau tarik()
    
    // ===== BUSINESS METHODS =====
    
    // Verifikasi PIN
    private boolean verifikasiPin(String inputPin) {
        if (!aktif) {
            System.out.println("Rekening tidak aktif!");
            return false;
        }
        
        if (this.pin.equals(inputPin)) {
            percobaaninvalid = 0;  // Reset counter
            return true;
        } else {
            percobaaninvalid++;
            if (percobaaninvalid >= MAX_INVALID) {
                aktif = false;
                System.out.println("Rekening diblokir! Terlalu banyak percobaan.");
            } else {
                System.out.println("PIN salah! Sisa percobaan: " + 
                    (MAX_INVALID - percobaaninvalid));
            }
            return false;
        }
    }
    
    // Setor uang
    public boolean setor(double jumlah) {
        if (jumlah > 0) {
            saldo += jumlah;
            System.out.println("Setor Rp " + jumlah + " berhasil.");
            return true;
        }
        System.out.println("Jumlah tidak valid.");
        return false;
    }
    
    // Tarik uang (memerlukan PIN)
    public boolean tarik(double jumlah, String inputPin) {
        if (!verifikasiPin(inputPin)) {
            return false;
        }
        
        if (jumlah <= 0) {
            System.out.println("Jumlah tidak valid.");
            return false;
        }
        
        if (jumlah > saldo) {
            System.out.println("Saldo tidak cukup!");
            return false;
        }
        
        saldo -= jumlah;
        System.out.println("Tarik Rp " + jumlah + " berhasil.");
        return true;
    }
    
    // Ganti PIN
    public boolean gantiPin(String pinLama, String pinBaru) {
        if (!verifikasiPin(pinLama)) {
            return false;
        }
        
        if (pinBaru == null || pinBaru.length() != 6) {
            System.out.println("PIN baru harus 6 digit!");
            return false;
        }
        
        this.pin = pinBaru;
        System.out.println("PIN berhasil diganti.");
        return true;
    }
    
    // Tampilkan info (tanpa menampilkan PIN)
    public void tampilkanInfo() {
        System.out.println("\n================================");
        System.out.println("No. Rekening : " + nomorRekening);
        System.out.println("Nama Pemilik : " + namaPemilik);
        System.out.println("Saldo        : Rp " + saldo);
        System.out.println("Status       : " + (aktif ? "Aktif" : "Diblokir"));
        System.out.println("================================");
    }
}
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ENCAPSULATION                                                      │
│     • Membungkus data dan method dalam satu unit (class)              │
│     • Menyembunyikan detail implementasi                               │
│     • Mengontrol akses ke data internal                               │
│                                                                         │
│  2. ACCESS MODIFIER                                                    │
│     • private   : hanya dalam class                                   │
│     • default   : dalam package                                       │
│     • protected : package + subclass                                  │
│     • public    : dari mana saja                                      │
│                                                                         │
│  3. GETTER DAN SETTER                                                  │
│     • Getter (getXxx): mengambil nilai atribut                       │
│     • Setter (setXxx): mengubah nilai atribut dengan validasi        │
│                                                                         │
│  4. BEST PRACTICE                                                      │
│     • Semua atribut private                                           │
│     • Sediakan getter/setter sesuai kebutuhan                        │
│     • Validasi dalam setter                                           │
│     • Pertimbangkan immutability                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

Buat class "Mahasiswa" dengan encapsulation yang baik:

1. Atribut (semua private):
   - nim (tidak bisa diubah setelah dibuat)
   - nama
   - ipk (0.0 - 4.0)
   - sks (maksimal 24)
   - password

2. Aturan:
   - NIM tidak ada setter
   - IPK harus divalidasi (0.0 - 4.0)
   - SKS harus divalidasi (0 - 24)
   - Password tidak ada getter
   - Buat method gantiPassword(old, new)
```

---

## 11. Referensi

1. Bloch, J. (2018). *Effective Java* (3rd ed.). Addison-Wesley. - Item 15-17
2. Oracle. (2023). *The Java Tutorials - Access Control*.
3. Martin, R. C. (2008). *Clean Code*. Prentice Hall.

---

## 12. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Inheritance (Pewarisan)**
- Konsep inheritance
- Keyword extends
- Super class dan sub class
- Method overriding
- Keyword super
