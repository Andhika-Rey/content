# Exception Handling (Penanganan Eksepsi)
**Persona:** Adam Mukharil Bachtiar, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Berorientasi Objek (PBO)
**Code:** 01070
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Intermediate
**Keywords:** exception, try, catch, finally, throw, throws, checked, unchecked, custom exception

---

## 1. Pendahuluan

```
EXCEPTION HANDLING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Exception adalah KEJADIAN ABNORMAL yang terjadi selama eksekusi      │
│  program yang mengganggu alur normal instruksi.                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ALUR NORMAL:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Statement 1  ──►  Statement 2  ──►  Statement 3  ──►  Selesai │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ALUR DENGAN EXCEPTION:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Statement 1  ──►  Statement 2  ──╳ ERROR! ──► Program Crash  │   │
│  │                          │                                      │   │
│  │                          └──► ATAU dengan Exception Handling:  │   │
│  │                                                                  │   │
│  │  Statement 1  ──►  Statement 2  ──►  CATCH ERROR  ──►  Handle │   │
│  │                          │                               │      │   │
│  │                          └──────────────────────────────► OK   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CAPAIAN PEMBELAJARAN:                                                 │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │  MEMAHAMI         │  │  MENGGUNAKAN      │  │  MEMBUAT          │  │
│  │  EXCEPTION        │  │  TRY-CATCH        │  │  CUSTOM           │  │
│  │  HIERARCHY        │  │  FINALLY          │  │  EXCEPTION        │  │
│  │                   │  │                   │  │                   │  │
│  │  Checked vs       │  │  Handle error,    │  │  Extend exception │  │
│  │  unchecked,       │  │  throw, throws,   │  │  class, best      │  │
│  │  error types      │  │  propagation      │  │  practices        │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Hierarki Exception di Java

### 2.1 Exception Hierarchy

```
EXCEPTION HIERARCHY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                         ┌────────────────┐                             │
│                         │   Throwable    │  ← Root class              │
│                         └───────┬────────┘                             │
│                                 │                                       │
│               ┌─────────────────┴─────────────────┐                    │
│               │                                   │                    │
│               ▼                                   ▼                    │
│      ┌────────────────┐                 ┌────────────────┐             │
│      │     Error      │                 │   Exception    │             │
│      │  (Serious)     │                 │  (Recoverable) │             │
│      └───────┬────────┘                 └───────┬────────┘             │
│              │                                   │                      │
│   ┌──────────┴──────────┐           ┌───────────┴───────────┐         │
│   │                     │           │                       │         │
│   ▼                     ▼           ▼                       ▼         │
│ OutOfMemoryError    StackOverflow  RuntimeException    IOException    │
│ VirtualMachineError   Error        (Unchecked)        (Checked)       │
│                                         │                │             │
│                                         │                │             │
│ ─────────── UNCHECKED ──────────        │     ─── CHECKED ────        │
│                                         │                │             │
│                              ┌──────────┴────────┐       │             │
│                              │                   │       │             │
│                              ▼                   ▼       ▼             │
│                    NullPointerException    ArithmeticException        │
│                    ArrayIndexOutOfBounds   FileNotFoundException      │
│                    IllegalArgumentException SQLException              │
│                    ClassCastException                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Checked vs Unchecked Exception

```
CHECKED VS UNCHECKED EXCEPTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CHECKED EXCEPTION                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Diperiksa saat COMPILE TIME                                 │   │
│  │  • HARUS ditangani (try-catch) atau dideklarasikan (throws)   │   │
│  │  • Biasanya terjadi karena faktor EKSTERNAL                   │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  - IOException (file tidak ditemukan)                          │   │
│  │  - SQLException (koneksi database gagal)                       │   │
│  │  - FileNotFoundException                                        │   │
│  │  - ClassNotFoundException                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  UNCHECKED EXCEPTION (RuntimeException)                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • TIDAK diperiksa saat compile time                           │   │
│  │  • Tidak wajib ditangani (opsional)                            │   │
│  │  • Biasanya disebabkan oleh BUG dalam kode                     │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  - NullPointerException (mengakses null)                       │   │
│  │  - ArrayIndexOutOfBoundsException (index melebihi array)       │   │
│  │  - ArithmeticException (bagi dengan nol)                       │   │
│  │  - IllegalArgumentException (argumen tidak valid)              │   │
│  │  - ClassCastException (cast yang tidak valid)                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ERROR                                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Masalah SERIUS yang tidak bisa di-recover                   │   │
│  │  • TIDAK seharusnya ditangani oleh program                     │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  - OutOfMemoryError (kehabisan memory)                         │   │
│  │  - StackOverflowError (rekursi tak terbatas)                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Try-Catch Block

### 3.1 Syntax Dasar

```
TRY-CATCH SYNTAX

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  try {                                                         │   │
│  │      // Kode yang mungkin throw exception                      │   │
│  │      // Statement berisiko                                      │   │
│  │  } catch (ExceptionType1 e1) {                                 │   │
│  │      // Handle ExceptionType1                                  │   │
│  │  } catch (ExceptionType2 e2) {                                 │   │
│  │      // Handle ExceptionType2                                  │   │
│  │  } finally {                                                   │   │
│  │      // Kode yang SELALU dieksekusi                           │   │
│  │      // (opsional)                                             │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ALUR EKSEKUSI:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │      ┌───────────────┐    Tidak ada     ┌────────────────┐     │   │
│  │      │   TRY block   │───exception──────►│  FINALLY block │    │   │
│  │      └───────┬───────┘                   └────────────────┘     │   │
│  │              │                                    │              │   │
│  │      Ada exception                               │              │   │
│  │              │                                    │              │   │
│  │              ▼                                    ▼              │   │
│  │      ┌───────────────┐                   ┌────────────────┐     │   │
│  │      │  CATCH block  │───────────────────►│  Lanjut normal │    │   │
│  │      └───────────────┘                   └────────────────┘     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Contoh Try-Catch

```java
public class ExceptionDemo {
    
    public static void main(String[] args) {
        
        // ===== CONTOH 1: ArithmeticException =====
        System.out.println("=== Contoh 1: Division ===");
        try {
            int hasil = 10 / 0;  // ArithmeticException!
            System.out.println("Hasil: " + hasil);  // Tidak dieksekusi
        } catch (ArithmeticException e) {
            System.out.println("Error: Tidak bisa dibagi dengan nol!");
            System.out.println("Pesan: " + e.getMessage());
        }
        
        System.out.println("Program tetap berjalan...\n");
        
        
        // ===== CONTOH 2: ArrayIndexOutOfBoundsException =====
        System.out.println("=== Contoh 2: Array Index ===");
        int[] angka = {1, 2, 3};
        try {
            System.out.println(angka[5]);  // Index out of bounds!
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Error: Index array tidak valid!");
            System.out.println("Index maksimum: " + (angka.length - 1));
        }
        
        System.out.println("Program tetap berjalan...\n");
        
        
        // ===== CONTOH 3: NullPointerException =====
        System.out.println("=== Contoh 3: Null Pointer ===");
        String text = null;
        try {
            System.out.println(text.length());  // NullPointerException!
        } catch (NullPointerException e) {
            System.out.println("Error: Variabel bernilai null!");
        }
        
        System.out.println("Program selesai.");
    }
}
```

### 3.3 Multiple Catch Blocks

```java
public class MultipleCatchDemo {
    
    public static void prosesData(String input, int index) {
        
        int[] data = {10, 20, 30};
        
        try {
            // Bisa throw NumberFormatException
            int angka = Integer.parseInt(input);
            
            // Bisa throw ArithmeticException
            int hasil = 100 / angka;
            
            // Bisa throw ArrayIndexOutOfBoundsException
            data[index] = hasil;
            
            System.out.println("Berhasil: data[" + index + "] = " + hasil);
            
        } catch (NumberFormatException e) {
            System.out.println("Error: Input bukan angka valid!");
            
        } catch (ArithmeticException e) {
            System.out.println("Error: Tidak bisa dibagi dengan nol!");
            
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Error: Index array tidak valid!");
            
        } catch (Exception e) {
            // Catch-all untuk exception lainnya
            System.out.println("Error tidak diketahui: " + e.getMessage());
        }
    }
    
    public static void main(String[] args) {
        prosesData("5", 0);      // Berhasil
        prosesData("abc", 0);    // NumberFormatException
        prosesData("0", 0);      // ArithmeticException
        prosesData("2", 10);     // ArrayIndexOutOfBoundsException
    }
}
```

### 3.4 Multi-Catch (Java 7+)

```java
// Java 7+ - Menangkap multiple exception dalam satu catch
try {
    // Kode berisiko
} catch (NumberFormatException | ArithmeticException | ArrayIndexOutOfBoundsException e) {
    // Handle semua tipe exception di atas dengan cara yang sama
    System.out.println("Terjadi error: " + e.getMessage());
}
```

---

## 4. Finally Block

### 4.1 Konsep Finally

```
FINALLY BLOCK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Finally block adalah blok kode yang SELALU DIEKSEKUSI, baik ada      │
│  exception maupun tidak. Biasanya digunakan untuk CLEANUP resources.  │
│                                                                         │
│  KAPAN FINALLY DIEKSEKUSI:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Jika try selesai normal (tanpa exception)                  │   │
│  │  ✓ Jika ada exception dan di-catch                            │   │
│  │  ✓ Jika ada exception tapi TIDAK di-catch                     │   │
│  │  ✓ Jika ada return di dalam try/catch                         │   │
│  │                                                                  │   │
│  │  KECUALI:                                                       │   │
│  │  ✗ System.exit() dipanggil                                    │   │
│  │  ✗ JVM crash                                                   │   │
│  │  ✗ Thread di-interrupt/killed                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEGUNAAN UTAMA:                                                       │
│  • Menutup file/koneksi                                                │
│  • Melepaskan resource (database connection, network socket)           │
│  • Cleanup temporary data                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Contoh Finally Block

```java
import java.io.*;

public class FinallyDemo {
    
    public static void bacaFile(String namaFile) {
        BufferedReader reader = null;
        
        try {
            reader = new BufferedReader(new FileReader(namaFile));
            String line = reader.readLine();
            System.out.println("Isi file: " + line);
            
        } catch (FileNotFoundException e) {
            System.out.println("Error: File tidak ditemukan!");
            
        } catch (IOException e) {
            System.out.println("Error: Gagal membaca file!");
            
        } finally {
            // SELALU dieksekusi - cleanup resources
            System.out.println("Menutup reader...");
            if (reader != null) {
                try {
                    reader.close();
                } catch (IOException e) {
                    System.out.println("Error saat menutup file!");
                }
            }
        }
    }
    
    // Demonstrasi finally dengan return
    public static int testFinally() {
        try {
            System.out.println("Di dalam try");
            return 1;
        } catch (Exception e) {
            System.out.println("Di dalam catch");
            return 2;
        } finally {
            System.out.println("Di dalam finally - SELALU dieksekusi!");
            // Return di finally akan override return di try/catch
            // (TIDAK disarankan!)
        }
    }
    
    public static void main(String[] args) {
        bacaFile("test.txt");
        
        System.out.println("\nTest finally dengan return:");
        int hasil = testFinally();
        System.out.println("Nilai return: " + hasil);
    }
}
```

### 4.3 Try-With-Resources (Java 7+)

```java
import java.io.*;

public class TryWithResourcesDemo {
    
    // Cara lama - perlu finally untuk close
    public static void caraLama(String file) {
        BufferedReader reader = null;
        try {
            reader = new BufferedReader(new FileReader(file));
            System.out.println(reader.readLine());
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            if (reader != null) {
                try {
                    reader.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
        }
    }
    
    // Cara baru (Java 7+) - otomatis close!
    public static void caraBaru(String file) {
        // Resource di dalam () akan otomatis di-close
        try (BufferedReader reader = new BufferedReader(new FileReader(file))) {
            System.out.println(reader.readLine());
        } catch (IOException e) {
            e.printStackTrace();
        }
        // reader.close() dipanggil otomatis!
    }
    
    // Multiple resources
    public static void multipleResources(String input, String output) {
        try (
            BufferedReader reader = new BufferedReader(new FileReader(input));
            BufferedWriter writer = new BufferedWriter(new FileWriter(output))
        ) {
            String line;
            while ((line = reader.readLine()) != null) {
                writer.write(line);
                writer.newLine();
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
        // Kedua resource otomatis di-close
    }
}
```

---

## 5. Throw dan Throws

### 5.1 Keyword `throw`

```
KEYWORD THROW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  "throw" digunakan untuk MELEMPAR (throw) exception secara eksplisit. │
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  throw new ExceptionType("Pesan error");                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  if (umur < 0) {                                               │   │
│  │      throw new IllegalArgumentException("Umur tidak valid!");  │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  if (user == null) {                                           │   │
│  │      throw new NullPointerException("User tidak ditemukan!");  │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Keyword `throws`

```
KEYWORD THROWS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  "throws" digunakan di DEKLARASI METHOD untuk menunjukkan bahwa       │
│  method tersebut MUNGKIN melempar exception tertentu.                  │
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  public void namaMethod() throws ExceptionType1, ExceptionType2 {  │
│  │      // kode yang mungkin throw exception                      │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEGUNAAN:                                                             │
│  • Meneruskan penanganan exception ke pemanggil method                │
│  • Dokumentasi bahwa method bisa throw exception                       │
│  • WAJIB untuk checked exception                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.3 Contoh Throw dan Throws

```java
public class ThrowThrowsDemo {
    
    // Method yang mungkin throw exception
    // Menggunakan throws untuk mendeklarasikan
    public static void setUmur(int umur) throws IllegalArgumentException {
        if (umur < 0) {
            // Menggunakan throw untuk melempar exception
            throw new IllegalArgumentException("Umur tidak boleh negatif!");
        }
        if (umur > 150) {
            throw new IllegalArgumentException("Umur terlalu besar!");
        }
        System.out.println("Umur valid: " + umur);
    }
    
    // Contoh dengan checked exception
    public static void bacaFile(String namaFile) throws FileNotFoundException, IOException {
        if (namaFile == null) {
            throw new IllegalArgumentException("Nama file null!");
        }
        
        BufferedReader reader = new BufferedReader(new FileReader(namaFile));
        System.out.println(reader.readLine());
        reader.close();
    }
    
    // Contoh propagasi exception
    public static void validasiData(String nama, int umur) 
            throws IllegalArgumentException {
        
        if (nama == null || nama.isEmpty()) {
            throw new IllegalArgumentException("Nama tidak valid!");
        }
        
        setUmur(umur);  // Propagate exception dari setUmur
    }
    
    public static void main(String[] args) {
        
        // Menangani exception
        try {
            setUmur(-5);
        } catch (IllegalArgumentException e) {
            System.out.println("Error: " + e.getMessage());
        }
        
        try {
            validasiData("Budi", 25);
            validasiData("", 30);  // Error!
        } catch (IllegalArgumentException e) {
            System.out.println("Validasi gagal: " + e.getMessage());
        }
    }
}
```

### 5.4 Exception Propagation

```
EXCEPTION PROPAGATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Exception dapat DIPROPAGASI (diteruskan) ke method pemanggil         │
│  jika tidak ditangani di method saat ini.                              │
│                                                                         │
│  VISUALISASI:                                                          │
│                                                                         │
│       main()                                                            │
│         │                                                               │
│         │ calls                                                         │
│         ▼                                                               │
│       method1()                                                         │
│         │                                                               │
│         │ calls                                                         │
│         ▼                                                               │
│       method2()                                                         │
│         │                                                               │
│         │ calls                                                         │
│         ▼                                                               │
│       method3()  ──► throws Exception                                  │
│                         │                                               │
│                         │ propagates                                    │
│                         ▼                                               │
│                    method2() tidak handle                               │
│                         │                                               │
│                         │ propagates                                    │
│                         ▼                                               │
│                    method1() CATCH! ──► Exception ditangani            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Custom Exception

### 6.1 Membuat Custom Exception

```java
// ========== CUSTOM UNCHECKED EXCEPTION ==========
// Extends RuntimeException - tidak wajib di-catch
public class SaldoTidakCukupException extends RuntimeException {
    
    private double saldoTersedia;
    private double jumlahDiminta;
    
    public SaldoTidakCukupException(String message) {
        super(message);
    }
    
    public SaldoTidakCukupException(String message, double saldo, double diminta) {
        super(message);
        this.saldoTersedia = saldo;
        this.jumlahDiminta = diminta;
    }
    
    public double getSaldoTersedia() {
        return saldoTersedia;
    }
    
    public double getJumlahDiminta() {
        return jumlahDiminta;
    }
    
    public double getKekurangan() {
        return jumlahDiminta - saldoTersedia;
    }
}


// ========== CUSTOM CHECKED EXCEPTION ==========
// Extends Exception - WAJIB di-catch atau throws
public class RekeningTidakDitemukanException extends Exception {
    
    private String nomorRekening;
    
    public RekeningTidakDitemukanException(String message) {
        super(message);
    }
    
    public RekeningTidakDitemukanException(String message, String nomorRekening) {
        super(message);
        this.nomorRekening = nomorRekening;
    }
    
    public String getNomorRekening() {
        return nomorRekening;
    }
}


// ========== CUSTOM EXCEPTION DENGAN CAUSE ==========
public class TransaksiGagalException extends Exception {
    
    public TransaksiGagalException(String message) {
        super(message);
    }
    
    public TransaksiGagalException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

### 6.2 Menggunakan Custom Exception

```java
public class RekeningBank {
    
    private String nomorRekening;
    private String namaPemilik;
    private double saldo;
    
    public RekeningBank(String nomorRekening, String namaPemilik, double saldoAwal) {
        this.nomorRekening = nomorRekening;
        this.namaPemilik = namaPemilik;
        this.saldo = saldoAwal;
    }
    
    public void setor(double jumlah) {
        if (jumlah <= 0) {
            throw new IllegalArgumentException("Jumlah setor harus positif!");
        }
        saldo += jumlah;
        System.out.println("Setor berhasil. Saldo: " + saldo);
    }
    
    public void tarik(double jumlah) throws SaldoTidakCukupException {
        if (jumlah <= 0) {
            throw new IllegalArgumentException("Jumlah tarik harus positif!");
        }
        if (jumlah > saldo) {
            throw new SaldoTidakCukupException(
                "Saldo tidak mencukupi untuk penarikan",
                saldo,
                jumlah
            );
        }
        saldo -= jumlah;
        System.out.println("Tarik berhasil. Saldo: " + saldo);
    }
    
    public void transfer(RekeningBank tujuan, double jumlah) 
            throws SaldoTidakCukupException, TransaksiGagalException {
        
        if (tujuan == null) {
            throw new TransaksiGagalException("Rekening tujuan tidak valid!");
        }
        
        try {
            this.tarik(jumlah);
            tujuan.setor(jumlah);
            System.out.println("Transfer berhasil ke " + tujuan.nomorRekening);
        } catch (SaldoTidakCukupException e) {
            // Re-throw dengan informasi tambahan
            throw new TransaksiGagalException("Transfer gagal: " + e.getMessage(), e);
        }
    }
    
    public double getSaldo() {
        return saldo;
    }
}

// Main class
public class BankDemo {
    public static void main(String[] args) {
        RekeningBank rekA = new RekeningBank("001", "Budi", 1000000);
        RekeningBank rekB = new RekeningBank("002", "Ani", 500000);
        
        try {
            rekA.tarik(500000);      // OK
            rekA.tarik(1000000);     // SaldoTidakCukupException!
        } catch (SaldoTidakCukupException e) {
            System.out.println("Error: " + e.getMessage());
            System.out.println("Saldo tersedia: " + e.getSaldoTersedia());
            System.out.println("Kekurangan: " + e.getKekurangan());
        }
        
        try {
            rekA.transfer(rekB, 200000);  // OK
            rekA.transfer(rekB, 5000000); // TransaksiGagalException!
        } catch (TransaksiGagalException | SaldoTidakCukupException e) {
            System.out.println("Transfer gagal: " + e.getMessage());
            if (e.getCause() != null) {
                System.out.println("Penyebab: " + e.getCause().getMessage());
            }
        }
    }
}
```

---

## 7. Best Practices Exception Handling

### 7.1 Do's and Don'ts

```
BEST PRACTICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DO'S (Lakukan):                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Tangkap exception SPESIFIK, bukan Exception umum           │   │
│  │  ✓ Sertakan pesan error yang BERMAKNA                         │   │
│  │  ✓ Log exception untuk debugging                               │   │
│  │  ✓ Gunakan try-with-resources untuk AutoCloseable             │   │
│  │  ✓ Clean up resources di finally block                        │   │
│  │  ✓ Throw early, catch late                                    │   │
│  │  ✓ Dokumentasikan exception dengan @throws di Javadoc         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DON'TS (Hindari):                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✗ Jangan catch exception dan tidak lakukan apa-apa          │   │
│  │  ✗ Jangan gunakan exception untuk flow control                │   │
│  │  ✗ Jangan catch Throwable atau Error                          │   │
│  │  ✗ Jangan throw generic Exception, gunakan spesifik          │   │
│  │  ✗ Jangan return null dari method yang throw exception       │   │
│  │  ✗ Jangan log DAN throw exception (pilih salah satu)         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Contoh Best Practice

```java
// ===== CONTOH BURUK =====

// BURUK: Catch kosong
try {
    riskyOperation();
} catch (Exception e) {
    // Tidak melakukan apa-apa - exception diabaikan!
}

// BURUK: Catch terlalu umum
try {
    readFile("data.txt");
} catch (Exception e) {
    System.out.println("Error!");  // Tidak informatif!
}

// BURUK: Exception untuk flow control
try {
    int value = Integer.parseInt(input);
} catch (NumberFormatException e) {
    value = 0;  // Lebih baik validasi dulu!
}


// ===== CONTOH BAIK =====

// BAIK: Handle dengan benar
try {
    riskyOperation();
} catch (SpecificException e) {
    logger.error("Operasi gagal", e);  // Log dengan context
    throw new BusinessException("Gagal memproses data", e);
}

// BAIK: Spesifik dan informatif
try {
    readFile("data.txt");
} catch (FileNotFoundException e) {
    System.err.println("File tidak ditemukan: " + e.getMessage());
    // Provide fallback or re-throw
} catch (IOException e) {
    System.err.println("Error membaca file: " + e.getMessage());
}

// BAIK: Validasi sebelum operasi
if (input != null && input.matches("\\d+")) {
    int value = Integer.parseInt(input);
} else {
    // Handle invalid input properly
}

// BAIK: Try-with-resources
try (Connection conn = dataSource.getConnection();
     PreparedStatement stmt = conn.prepareStatement(sql)) {
    // Use resources
} catch (SQLException e) {
    throw new DataAccessException("Query failed", e);
}
```

---

## 8. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. EXCEPTION                                                          │
│     • Kejadian abnormal yang mengganggu alur program                  │
│     • Checked (compile-time) vs Unchecked (runtime)                   │
│                                                                         │
│  2. TRY-CATCH-FINALLY                                                  │
│     • try: kode yang mungkin error                                    │
│     • catch: handle exception                                         │
│     • finally: cleanup (selalu dieksekusi)                            │
│                                                                         │
│  3. THROW & THROWS                                                     │
│     • throw: melempar exception                                       │
│     • throws: deklarasi method mungkin throw exception                │
│                                                                         │
│  4. CUSTOM EXCEPTION                                                   │
│     • Extends Exception (checked)                                     │
│     • Extends RuntimeException (unchecked)                            │
│                                                                         │
│  5. BEST PRACTICES                                                     │
│     • Spesifik, informatif, cleanup resources                        │
│     • Throw early, catch late                                         │
│     • Gunakan try-with-resources                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

```
LATIHAN

Buat sistem validasi dengan custom exception:

1. Custom Exception:
   - ValidasiException (checked)
   - DataTidakValidException (unchecked)

2. Class Validator:
   - validasiEmail(String email) throws ValidasiException
   - validasiPassword(String pwd) throws ValidasiException
   - validasiUmur(int umur) - throw unchecked

3. Aturan validasi:
   - Email harus mengandung @ dan .
   - Password minimal 8 karakter, ada huruf dan angka
   - Umur harus 17-100

4. Buat Main untuk demo try-catch
```

---

## 10. Referensi

1. Bloch, J. (2018). *Effective Java* (3rd ed.). - Item 69-77
2. Oracle. (2023). *The Java Tutorials - Exceptions*.
3. Schildt, H. (2018). *Java: A Beginner's Guide*. McGraw-Hill.

---

## 11. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Collection Framework**
- List, Set, Map
- ArrayList, LinkedList
- HashSet, TreeSet
- HashMap, TreeMap
- Iterasi dan operasi collection
