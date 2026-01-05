# Pengenalan MVC (Model-View-Controller)
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Pemrograman Web 2
**Code:** 01160
**SKS:** 2
**Semester:** 2
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** MVC, Model, View, Controller, architecture, routing, separation of concerns

---

## 1. Pendahuluan

```
MENGAPA BUTUH ARSITEKTUR?

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH TANPA ARSITEKTUR:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <!-- products.php - SEMUA CAMPUR ADUK! -->                    │   │
│  │  <?php                                                          │   │
│  │  // Database connection                                        │   │
│  │  $pdo = new PDO(...);                                          │   │
│  │                                                                  │   │
│  │  // Query data (logika bisnis)                                 │   │
│  │  $stmt = $pdo->query("SELECT * FROM products");                │   │
│  │  $products = $stmt->fetchAll();                                 │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  <!-- HTML (tampilan) -->                                      │   │
│  │  <html>                                                         │   │
│  │  <body>                                                         │   │
│  │      <?php foreach ($products as $p): ?>                       │   │
│  │          <div><?= $p['nama'] ?></div>                          │   │
│  │      <?php endforeach; ?>                                      │   │
│  │  </body>                                                        │   │
│  │  </html>                                                        │   │
│  │                                                                  │   │
│  │  ⚠️ MASALAH:                                                   │   │
│  │  • Sulit di-maintain                                           │   │
│  │  • Tidak bisa di-test                                          │   │
│  │  • Duplikasi kode                                              │   │
│  │  • Tidak bisa kolaborasi (designer vs programmer)             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOLUSI: SEPARATION OF CONCERNS                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Pisahkan logika dari tampilan                               │   │
│  │  • Pisahkan data access dari business logic                    │   │
│  │  • Setiap komponen punya tanggung jawab sendiri                │   │
│  │  • Kode lebih terorganisir dan maintainable                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Apa itu MVC?

```
MVC - MODEL VIEW CONTROLLER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DIAGRAM MVC:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         User Request                                            │   │
│  │              │                                                  │   │
│  │              ▼                                                  │   │
│  │      ┌───────────────┐                                         │   │
│  │      │  CONTROLLER   │  ← Menerima request                     │   │
│  │      │               │    Mengambil data dari Model            │   │
│  │      │               │    Memilih View untuk ditampilkan       │   │
│  │      └───────┬───────┘                                         │   │
│  │              │                                                  │   │
│  │       ┌──────┴──────┐                                          │   │
│  │       │             │                                          │   │
│  │       ▼             ▼                                          │   │
│  │  ┌─────────┐   ┌─────────┐                                     │   │
│  │  │  MODEL  │   │  VIEW   │                                     │   │
│  │  │         │   │         │                                     │   │
│  │  │ Data &  │   │ Tampilan│                                     │   │
│  │  │ Logic   │   │  HTML   │                                     │   │
│  │  └─────────┘   └─────────┘                                     │   │
│  │       │              │                                          │   │
│  │       └──────┬───────┘                                          │   │
│  │              ▼                                                  │   │
│  │         Response                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN MVC:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  MODEL                                                          │   │
│  │  • Representasi data dan business logic                        │   │
│  │  • Akses database (CRUD)                                       │   │
│  │  • Validasi data                                               │   │
│  │  • Tidak tahu tentang View                                     │   │
│  │                                                                  │   │
│  │  VIEW                                                           │   │
│  │  • Tampilan/presentasi (HTML, CSS)                             │   │
│  │  • Menerima data dari Controller                               │   │
│  │  • Tidak ada logika bisnis                                     │   │
│  │  • Template untuk menampilkan data                             │   │
│  │                                                                  │   │
│  │  CONTROLLER                                                     │   │
│  │  • Menerima input dari user (request)                          │   │
│  │  • Memanggil Model untuk proses data                           │   │
│  │  • Memilih View untuk response                                 │   │
│  │  • Penghubung Model dan View                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Struktur Folder MVC

```
STRUKTUR FOLDER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  project/                                                              │
│  ├── app/                      ← Kode aplikasi                        │
│  │   ├── controllers/          ← Controller classes                   │
│  │   │   ├── HomeController.php                                       │
│  │   │   ├── ProductController.php                                    │
│  │   │   └── UserController.php                                       │
│  │   ├── models/               ← Model classes                        │
│  │   │   ├── Product.php                                              │
│  │   │   └── User.php                                                 │
│  │   └── views/                ← View templates                       │
│  │       ├── layouts/          ← Layout files                         │
│  │       │   └── main.php                                             │
│  │       ├── home/                                                    │
│  │       │   └── index.php                                            │
│  │       ├── products/                                                │
│  │       │   ├── index.php                                            │
│  │       │   ├── show.php                                             │
│  │       │   └── create.php                                           │
│  │       └── users/                                                   │
│  │           ├── login.php                                            │
│  │           └── register.php                                         │
│  ├── config/                   ← Konfigurasi                          │
│  │   └── database.php                                                 │
│  ├── core/                     ← Framework core                       │
│  │   ├── App.php               ← Router                               │
│  │   ├── Controller.php        ← Base controller                      │
│  │   └── Database.php          ← Database connection                  │
│  ├── public/                   ← Document root (Apache)              │
│  │   ├── index.php             ← Entry point                          │
│  │   ├── css/                                                         │
│  │   ├── js/                                                          │
│  │   └── images/                                                      │
│  └── .htaccess                 ← URL rewriting                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Core - Database Connection

```
FILE: core/Database.php

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  <?php                                                                 │
│  namespace Core;                                                       │
│                                                                         │
│  use PDO;                                                              │
│  use PDOException;                                                     │
│                                                                         │
│  class Database                                                        │
│  {                                                                     │
│      private static ?PDO $instance = null;                            │
│                                                                         │
│      public static function getInstance(): PDO                        │
│      {                                                                 │
│          if (self::$instance === null) {                              │
│              $config = require __DIR__ . '/../config/database.php';   │
│                                                                         │
│              try {                                                     │
│                  self::$instance = new PDO(                           │
│                      "mysql:host={$config['host']};dbname={$config['dbname']};charset=utf8mb4",│
│                      $config['username'],                             │
│                      $config['password'],                             │
│                      [                                                │
│                          PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION, │
│                          PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC│
│                      ]                                                │
│                  );                                                    │
│              } catch (PDOException $e) {                              │
│                  die("Database connection failed: " . $e->getMessage());│
│              }                                                         │
│          }                                                             │
│                                                                         │
│          return self::$instance;                                       │
│      }                                                                 │
│  }                                                                     │
│                                                                         │
│  // config/database.php                                               │
│  return [                                                              │
│      'host' => 'localhost',                                           │
│      'dbname' => 'toko_online',                                       │
│      'username' => 'root',                                            │
│      'password' => ''                                                 │
│  ];                                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Core - Base Controller

```
FILE: core/Controller.php

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  <?php                                                                 │
│  namespace Core;                                                       │
│                                                                         │
│  class Controller                                                      │
│  {                                                                     │
│      /**                                                               │
│       * Render view dengan data                                       │
│       */                                                               │
│      protected function view(string $view, array $data = []): void   │
│      {                                                                 │
│          // Extract data menjadi variabel                             │
│          extract($data);                                              │
│                                                                         │
│          // Path ke view file                                         │
│          $viewPath = __DIR__ . "/../app/views/{$view}.php";           │
│                                                                         │
│          if (file_exists($viewPath)) {                                │
│              require $viewPath;                                       │
│          } else {                                                      │
│              die("View not found: {$view}");                          │
│          }                                                             │
│      }                                                                 │
│                                                                         │
│      /**                                                               │
│       * Redirect ke URL lain                                          │
│       */                                                               │
│      protected function redirect(string $url): void                   │
│      {                                                                 │
│          header("Location: {$url}");                                  │
│          exit;                                                         │
│      }                                                                 │
│                                                                         │
│      /**                                                               │
│       * Get POST data                                                 │
│       */                                                               │
│      protected function input(string $key, $default = null): mixed   │
│      {                                                                 │
│          return $_POST[$key] ?? $_GET[$key] ?? $default;              │
│      }                                                                 │
│                                                                         │
│      /**                                                               │
│       * Response JSON                                                 │
│       */                                                               │
│      protected function json(array $data, int $code = 200): void     │
│      {                                                                 │
│          http_response_code($code);                                   │
│          header('Content-Type: application/json');                    │
│          echo json_encode($data);                                     │
│          exit;                                                         │
│      }                                                                 │
│  }                                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Core - Simple Router

```
FILE: core/App.php

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  <?php                                                                 │
│  namespace Core;                                                       │
│                                                                         │
│  class App                                                             │
│  {                                                                     │
│      protected string $controller = 'HomeController';                 │
│      protected string $method = 'index';                              │
│      protected array $params = [];                                    │
│                                                                         │
│      public function __construct()                                    │
│      {                                                                 │
│          $url = $this->parseUrl();                                    │
│                                                                         │
│          // Tentukan Controller                                       │
│          if (!empty($url[0])) {                                       │
│              $controllerName = ucfirst($url[0]) . 'Controller';       │
│              $controllerPath = __DIR__ . "/../app/controllers/{$controllerName}.php";│
│                                                                         │
│              if (file_exists($controllerPath)) {                      │
│                  $this->controller = $controllerName;                 │
│              }                                                         │
│              unset($url[0]);                                          │
│          }                                                             │
│                                                                         │
│          // Load controller                                           │
│          require_once __DIR__ . "/../app/controllers/{$this->controller}.php";│
│          $controllerClass = "App\\Controllers\\{$this->controller}";  │
│          $this->controller = new $controllerClass();                  │
│                                                                         │
│          // Tentukan Method                                           │
│          if (!empty($url[1])) {                                       │
│              if (method_exists($this->controller, $url[1])) {         │
│                  $this->method = $url[1];                             │
│              }                                                         │
│              unset($url[1]);                                          │
│          }                                                             │
│                                                                         │
│          // Sisa URL jadi parameters                                  │
│          $this->params = array_values($url);                          │
│                                                                         │
│          // Panggil controller->method(params)                        │
│          call_user_func_array(                                        │
│              [$this->controller, $this->method],                      │
│              $this->params                                            │
│          );                                                            │
│      }                                                                 │
│                                                                         │
│      protected function parseUrl(): array                             │
│      {                                                                 │
│          $url = $_GET['url'] ?? '';                                   │
│          $url = rtrim($url, '/');                                     │
│          $url = filter_var($url, FILTER_SANITIZE_URL);                │
│          return explode('/', $url);                                   │
│      }                                                                 │
│  }                                                                     │
│                                                                         │
│  // URL ROUTING:                                                       │
│  // /              → HomeController::index()                          │
│  // /products      → ProductController::index()                       │
│  // /products/show/5 → ProductController::show(5)                     │
│  // /products/create → ProductController::create()                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Entry Point & .htaccess

```
ENTRY POINT DAN URL REWRITING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE: public/index.php                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  /**                                                            │   │
│  │   * Single entry point untuk semua request                     │   │
│  │   */                                                            │   │
│  │                                                                  │   │
│  │  // Autoload                                                   │   │
│  │  spl_autoload_register(function ($class) {                    │   │
│  │      $path = str_replace('\\', DIRECTORY_SEPARATOR, $class);  │   │
│  │      $file = dirname(__DIR__) . "/{$path}.php";                │   │
│  │      if (file_exists($file)) {                                 │   │
│  │          require $file;                                        │   │
│  │      }                                                          │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  // Session                                                     │   │
│  │  session_start();                                               │   │
│  │                                                                  │   │
│  │  // Run application                                            │   │
│  │  new Core\App();                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FILE: .htaccess (di root folder)                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  RewriteEngine On                                               │   │
│  │                                                                  │   │
│  │  # Redirect semua request ke public/index.php                  │   │
│  │  RewriteCond %{REQUEST_FILENAME} !-f                           │   │
│  │  RewriteCond %{REQUEST_FILENAME} !-d                           │   │
│  │  RewriteRule ^(.*)$ public/index.php?url=$1 [QSA,L]           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENJELASAN:                                                            │
│  • RewriteCond: Jika bukan file atau direktori yang ada               │
│  • RewriteRule: Redirect ke public/index.php dengan URL sebagai param │
│  • [QSA,L]: Query String Append, Last rule                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Model

```
MODEL - DATA DAN BUSINESS LOGIC

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE: app/models/Product.php                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  namespace App\Models;                                          │   │
│  │                                                                  │   │
│  │  use Core\Database;                                            │   │
│  │  use PDO;                                                       │   │
│  │                                                                  │   │
│  │  class Product                                                  │   │
│  │  {                                                              │   │
│  │      private PDO $db;                                          │   │
│  │      private string $table = 'products';                       │   │
│  │                                                                  │   │
│  │      public function __construct()                             │   │
│  │      {                                                          │   │
│  │          $this->db = Database::getInstance();                  │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      /**                                                        │   │
│  │       * Ambil semua produk                                     │   │
│  │       */                                                        │   │
│  │      public function all(): array                              │   │
│  │      {                                                          │   │
│  │          $stmt = $this->db->query(                             │   │
│  │              "SELECT * FROM {$this->table} ORDER BY created_at DESC"│ │
│  │          );                                                     │   │
│  │          return $stmt->fetchAll();                             │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      /**                                                        │   │
│  │       * Ambil produk berdasarkan ID                            │   │
│  │       */                                                        │   │
│  │      public function find(int $id): ?array                     │   │
│  │      {                                                          │   │
│  │          $stmt = $this->db->prepare(                           │   │
│  │              "SELECT * FROM {$this->table} WHERE id = ?"       │   │
│  │          );                                                     │   │
│  │          $stmt->execute([$id]);                                │   │
│  │          return $stmt->fetch() ?: null;                        │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      /**                                                        │   │
│  │       * Tambah produk baru                                     │   │
│  │       */                                                        │   │
│  │      public function create(array $data): int                  │   │
│  │      {                                                          │   │
│  │          $stmt = $this->db->prepare(                           │   │
│  │              "INSERT INTO {$this->table}                       │   │
│  │               (nama, harga, stok, deskripsi)                   │   │
│  │               VALUES (:nama, :harga, :stok, :deskripsi)"       │   │
│  │          );                                                     │   │
│  │          $stmt->execute($data);                                │   │
│  │          return (int) $this->db->lastInsertId();               │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      /**                                                        │   │
│  │       * Update produk                                          │   │
│  │       */                                                        │   │
│  │      public function update(int $id, array $data): bool       │   │
│  │      {                                                          │   │
│  │          $data['id'] = $id;                                    │   │
│  │          $stmt = $this->db->prepare(                           │   │
│  │              "UPDATE {$this->table}                            │   │
│  │               SET nama = :nama, harga = :harga,                │   │
│  │                   stok = :stok, deskripsi = :deskripsi         │   │
│  │               WHERE id = :id"                                  │   │
│  │          );                                                     │   │
│  │          return $stmt->execute($data);                         │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      /**                                                        │   │
│  │       * Hapus produk                                           │   │
│  │       */                                                        │   │
│  │      public function delete(int $id): bool                     │   │
│  │      {                                                          │   │
│  │          $stmt = $this->db->prepare(                           │   │
│  │              "DELETE FROM {$this->table} WHERE id = ?"         │   │
│  │          );                                                     │   │
│  │          return $stmt->execute([$id]);                         │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Controller

```
CONTROLLER - MENGATUR ALUR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE: app/controllers/ProductController.php                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  namespace App\Controllers;                                     │   │
│  │                                                                  │   │
│  │  use Core\Controller;                                          │   │
│  │  use App\Models\Product;                                       │   │
│  │                                                                  │   │
│  │  class ProductController extends Controller                    │   │
│  │  {                                                              │   │
│  │      private Product $product;                                 │   │
│  │                                                                  │   │
│  │      public function __construct()                             │   │
│  │      {                                                          │   │
│  │          $this->product = new Product();                       │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      /**                                                        │   │
│  │       * GET /products - List semua produk                      │   │
│  │       */                                                        │   │
│  │      public function index(): void                             │   │
│  │      {                                                          │   │
│  │          $products = $this->product->all();                    │   │
│  │                                                                  │   │
│  │          $this->view('products/index', [                       │   │
│  │              'title' => 'Daftar Produk',                       │   │
│  │              'products' => $products                           │   │
│  │          ]);                                                    │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      /**                                                        │   │
│  │       * GET /products/show/{id} - Detail produk                │   │
│  │       */                                                        │   │
│  │      public function show(int $id): void                       │   │
│  │      {                                                          │   │
│  │          $product = $this->product->find($id);                 │   │
│  │                                                                  │   │
│  │          if (!$product) {                                       │   │
│  │              $this->redirect('/products');                     │   │
│  │              return;                                            │   │
│  │          }                                                      │   │
│  │                                                                  │   │
│  │          $this->view('products/show', [                        │   │
│  │              'title' => $product['nama'],                      │   │
│  │              'product' => $product                             │   │
│  │          ]);                                                    │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      /**                                                        │   │
│  │       * GET/POST /products/create - Form tambah produk         │   │
│  │       */                                                        │   │
│  │      public function create(): void                            │   │
│  │      {                                                          │   │
│  │          $errors = [];                                          │   │
│  │                                                                  │   │
│  │          if ($_SERVER['REQUEST_METHOD'] === 'POST') {          │   │
│  │              $data = [                                          │   │
│  │                  'nama' => $this->input('nama'),               │   │
│  │                  'harga' => (float) $this->input('harga'),     │   │
│  │                  'stok' => (int) $this->input('stok'),         │   │
│  │                  'deskripsi' => $this->input('deskripsi')      │   │
│  │              ];                                                 │   │
│  │                                                                  │   │
│  │              // Validasi                                        │   │
│  │              if (empty($data['nama'])) {                       │   │
│  │                  $errors[] = "Nama wajib diisi";               │   │
│  │              }                                                  │   │
│  │              if ($data['harga'] <= 0) {                        │   │
│  │                  $errors[] = "Harga harus lebih dari 0";       │   │
│  │              }                                                  │   │
│  │                                                                  │   │
│  │              if (empty($errors)) {                              │   │
│  │                  $id = $this->product->create($data);          │   │
│  │                  $this->redirect("/products/show/{$id}");      │   │
│  │              }                                                  │   │
│  │          }                                                      │   │
│  │                                                                  │   │
│  │          $this->view('products/create', [                      │   │
│  │              'title' => 'Tambah Produk',                       │   │
│  │              'errors' => $errors                               │   │
│  │          ]);                                                    │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      /**                                                        │   │
│  │       * GET /products/delete/{id}                              │   │
│  │       */                                                        │   │
│  │      public function delete(int $id): void                     │   │
│  │      {                                                          │   │
│  │          $this->product->delete($id);                          │   │
│  │          $this->redirect('/products');                         │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. View

```
VIEW - TAMPILAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE: app/views/products/index.php                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <!DOCTYPE html>                                                │   │
│  │  <html>                                                         │   │
│  │  <head>                                                         │   │
│  │      <title><?= htmlspecialchars($title) ?></title>            │   │
│  │      <link rel="stylesheet" href="/css/style.css">            │   │
│  │  </head>                                                        │   │
│  │  <body>                                                         │   │
│  │      <h1><?= htmlspecialchars($title) ?></h1>                  │   │
│  │                                                                  │   │
│  │      <a href="/products/create">+ Tambah Produk</a>            │   │
│  │                                                                  │   │
│  │      <table>                                                    │   │
│  │          <tr>                                                   │   │
│  │              <th>ID</th>                                        │   │
│  │              <th>Nama</th>                                      │   │
│  │              <th>Harga</th>                                     │   │
│  │              <th>Stok</th>                                      │   │
│  │              <th>Aksi</th>                                      │   │
│  │          </tr>                                                  │   │
│  │          <?php foreach ($products as $p): ?>                   │   │
│  │          <tr>                                                   │   │
│  │              <td><?= $p['id'] ?></td>                          │   │
│  │              <td><?= htmlspecialchars($p['nama']) ?></td>      │   │
│  │              <td>Rp <?= number_format($p['harga']) ?></td>     │   │
│  │              <td><?= $p['stok'] ?></td>                        │   │
│  │              <td>                                               │   │
│  │                  <a href="/products/show/<?= $p['id'] ?>">View</a>│ │
│  │                  <a href="/products/edit/<?= $p['id'] ?>">Edit</a>│ │
│  │                  <a href="/products/delete/<?= $p['id'] ?>"    │   │
│  │                     onclick="return confirm('Yakin?')">Delete</a>│ │
│  │              </td>                                              │   │
│  │          </tr>                                                  │   │
│  │          <?php endforeach; ?>                                  │   │
│  │      </table>                                                   │   │
│  │  </body>                                                        │   │
│  │  </html>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FILE: app/views/products/show.php                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <!DOCTYPE html>                                                │   │
│  │  <html>                                                         │   │
│  │  <head>                                                         │   │
│  │      <title><?= htmlspecialchars($title) ?></title>            │   │
│  │  </head>                                                        │   │
│  │  <body>                                                         │   │
│  │      <h1><?= htmlspecialchars($product['nama']) ?></h1>        │   │
│  │                                                                  │   │
│  │      <p><strong>Harga:</strong>                                │   │
│  │         Rp <?= number_format($product['harga']) ?></p>         │   │
│  │      <p><strong>Stok:</strong> <?= $product['stok'] ?></p>     │   │
│  │      <p><strong>Deskripsi:</strong>                            │   │
│  │         <?= nl2br(htmlspecialchars($product['deskripsi'])) ?>  │   │
│  │      </p>                                                       │   │
│  │                                                                  │   │
│  │      <a href="/products">← Kembali</a>                         │   │
│  │  </body>                                                        │   │
│  │  </html>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Layout Template

```
LAYOUT - TEMPLATE REUSABLE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE: app/views/layouts/main.php                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <!DOCTYPE html>                                                │   │
│  │  <html>                                                         │   │
│  │  <head>                                                         │   │
│  │      <meta charset="UTF-8">                                    │   │
│  │      <meta name="viewport" content="width=device-width, initial-scale=1.0">│
│  │      <title><?= $title ?? 'My App' ?></title>                  │   │
│  │      <link rel="stylesheet" href="/css/style.css">            │   │
│  │  </head>                                                        │   │
│  │  <body>                                                         │   │
│  │      <nav>                                                      │   │
│  │          <a href="/">Home</a>                                  │   │
│  │          <a href="/products">Products</a>                      │   │
│  │          <?php if (isset($_SESSION['user_id'])): ?>            │   │
│  │              <a href="/logout">Logout</a>                      │   │
│  │          <?php else: ?>                                        │   │
│  │              <a href="/login">Login</a>                        │   │
│  │          <?php endif; ?>                                        │   │
│  │      </nav>                                                     │   │
│  │                                                                  │   │
│  │      <main>                                                     │   │
│  │          <?= $content ?>                                       │   │
│  │      </main>                                                    │   │
│  │                                                                  │   │
│  │      <footer>                                                   │   │
│  │          <p>&copy; <?= date('Y') ?> MyApp</p>                  │   │
│  │      </footer>                                                  │   │
│  │  </body>                                                        │   │
│  │  </html>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGGUNAKAN LAYOUT DI CONTROLLER:                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Di core/Controller.php                                     │   │
│  │  protected function viewWithLayout(                            │   │
│  │      string $view,                                             │   │
│  │      array $data = [],                                         │   │
│  │      string $layout = 'layouts/main'                           │   │
│  │  ): void {                                                     │   │
│  │      extract($data);                                           │   │
│  │                                                                  │   │
│  │      // Render view ke $content                                │   │
│  │      ob_start();                                               │   │
│  │      require __DIR__ . "/../app/views/{$view}.php";            │   │
│  │      $content = ob_get_clean();                                │   │
│  │                                                                  │   │
│  │      // Render layout dengan $content                          │   │
│  │      require __DIR__ . "/../app/views/{$layout}.php";          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Home Controller

```
HOME CONTROLLER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE: app/controllers/HomeController.php                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  namespace App\Controllers;                                     │   │
│  │                                                                  │   │
│  │  use Core\Controller;                                          │   │
│  │                                                                  │   │
│  │  class HomeController extends Controller                       │   │
│  │  {                                                              │   │
│  │      public function index(): void                             │   │
│  │      {                                                          │   │
│  │          $this->view('home/index', [                           │   │
│  │              'title' => 'Welcome to My App'                    │   │
│  │          ]);                                                    │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      public function about(): void                             │   │
│  │      {                                                          │   │
│  │          $this->view('home/about', [                           │   │
│  │              'title' => 'About Us'                             │   │
│  │          ]);                                                    │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FILE: app/views/home/index.php                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <!DOCTYPE html>                                                │   │
│  │  <html>                                                         │   │
│  │  <head><title><?= $title ?></title></head>                     │   │
│  │  <body>                                                         │   │
│  │      <h1>Welcome!</h1>                                         │   │
│  │      <p>This is a simple MVC application.</p>                  │   │
│  │                                                                  │   │
│  │      <nav>                                                      │   │
│  │          <a href="/products">View Products</a>                 │   │
│  │          <a href="/home/about">About Us</a>                    │   │
│  │      </nav>                                                     │   │
│  │  </body>                                                        │   │
│  │  </html>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 13. Framework PHP Populer

```
FRAMEWORK MVC POPULER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LARAVEL (Paling Populer):                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Framework PHP terpopuler                                    │   │
│  │  • Eloquent ORM (Model)                                        │   │
│  │  • Blade templating (View)                                     │   │
│  │  • Artisan CLI                                                 │   │
│  │  • Ecosystem lengkap (Socialite, Passport, Sanctum, dll)       │   │
│  │  • Website: https://laravel.com                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CODEIGNITER:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Ringan dan cepat                                            │   │
│  │  • Mudah dipelajari                                            │   │
│  │  • Dokumentasi bagus                                           │   │
│  │  • Cocok untuk project kecil-menengah                         │   │
│  │  • Website: https://codeigniter.com                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SYMFONY:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Enterprise-level                                            │   │
│  │  • Komponen reusable                                           │   │
│  │  • Digunakan oleh Laravel (beberapa komponen)                  │   │
│  │  • Cocok untuk project besar                                   │   │
│  │  • Website: https://symfony.com                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBANDINGAN:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Framework    │ Belajar │ Size   │ Performa │ Fitur            │   │
│  │  ────────────────────────────────────────────────────────────  │   │
│  │  Laravel      │ Medium  │ Large  │ Medium   │ Sangat Lengkap   │   │
│  │  CodeIgniter  │ Mudah   │ Kecil  │ Cepat    │ Cukup            │   │
│  │  Symfony      │ Sulit   │ Besar  │ Medium   │ Enterprise       │   │
│  │  Yii          │ Medium  │ Medium │ Cepat    │ Lengkap          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 14. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. MVC = Model + View + Controller                                     │
│     • Model: Data dan business logic                                   │
│     • View: Tampilan (HTML)                                            │
│     • Controller: Penghubung, handle request                           │
│                                                                         │
│  2. MANFAAT MVC                                                         │
│     • Separation of Concerns                                           │
│     • Kode lebih terorganisir                                          │
│     • Mudah di-maintain                                                │
│     • Kolaborasi lebih baik                                            │
│     • Testable                                                         │
│                                                                         │
│  3. STRUKTUR FOLDER                                                     │
│     • app/controllers - Controller classes                             │
│     • app/models - Model classes                                       │
│     • app/views - Template files                                       │
│     • core/ - Framework core (Router, Base Controller)                │
│     • public/ - Document root                                          │
│                                                                         │
│  4. ROUTING                                                             │
│     • URL → Controller → Method → View                                │
│     • Single entry point (index.php)                                   │
│     • .htaccess untuk URL rewriting                                    │
│                                                                         │
│  5. FRAMEWORK POPULER                                                   │
│     • Laravel: Paling populer, fitur lengkap                          │
│     • CodeIgniter: Ringan, mudah dipelajari                           │
│     • Symfony: Enterprise-level                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 15. Latihan

```
LATIHAN

1. Buat struktur folder MVC sederhana:
   - app/controllers, app/models, app/views
   - core/App.php, core/Controller.php, core/Database.php
   - public/index.php

2. Implementasi CRUD Products dengan MVC:
   - ProductController dengan method: index, show, create, store, edit, update, delete
   - Product model dengan method: all, find, create, update, delete
   - Views: products/index, products/show, products/form

3. Tambahkan UserController untuk autentikasi:
   - login, logout, register
   - User model
   - Middleware (requireLogin)

4. Implementasi layout template:
   - layouts/main.php dengan header, nav, footer
   - Semua view menggunakan layout

5. Pelajari framework seperti:
   - Install CodeIgniter 4
   - Atau install Laravel
   - Bandingkan dengan MVC yang dibuat sendiri
```

---

## 16. Referensi

1. PHP The Right Way - https://www.phptherightway.com/
2. Laravel Documentation - https://laravel.com/docs
3. CodeIgniter 4 Documentation - https://codeigniter.com/docs
4. MVC Pattern - https://en.wikipedia.org/wiki/Model-view-controller

---

## 17. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Project: Mini E-Commerce**
- Kombinasi semua materi
- Fitur lengkap: auth, CRUD, upload, cart
- Best practices dan deployment
