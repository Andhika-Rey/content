# Pengantar Cloud Computing
**Persona:** Dr. Ir. Bambang Susanto, M.T.
**Mata Kuliah:** Pengantar Sistem dan Teknologi Informasi
**Kode:** 01119
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** cloud computing, IaaS, PaaS, SaaS, AWS, Azure, GCP, virtualisasi, serverless

---

## 1. Pendahuluan

```
CLOUD COMPUTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Cloud Computing adalah pengiriman layanan komputasi (server,         │
│  storage, database, networking, software, analytics) melalui          │
│  internet ("the cloud") untuk menawarkan inovasi yang lebih cepat,   │
│  sumber daya yang fleksibel, dan skala ekonomi.                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KARAKTERISTIK CLOUD COMPUTING (NIST):                                 │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ 1. ON-DEMAND SELF-SERVICE                                       │   │
│  │    • Pengguna bisa provision resources tanpa bantuan manusia   │   │
│  │                                                                  │   │
│  │ 2. BROAD NETWORK ACCESS                                         │   │
│  │    • Akses via internet dari berbagai perangkat                │   │
│  │                                                                  │   │
│  │ 3. RESOURCE POOLING                                             │   │
│  │    • Resources di-share antar pengguna (multi-tenant)          │   │
│  │                                                                  │   │
│  │ 4. RAPID ELASTICITY                                             │   │
│  │    • Scale up/down sesuai kebutuhan                            │   │
│  │                                                                  │   │
│  │ 5. MEASURED SERVICE                                             │   │
│  │    • Pay-as-you-go, billing berdasarkan usage                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Model Layanan Cloud

### 2.1 IaaS, PaaS, SaaS

```
MODEL LAYANAN CLOUD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERBANDINGAN TANGGUNG JAWAB:                                          │
│                                                                         │
│  ┌────────────────┬────────────────┬────────────────┬────────────────┐│
│  │   ON-PREMISE   │      IaaS      │      PaaS      │      SaaS      ││
│  ├────────────────┼────────────────┼────────────────┼────────────────┤│
│  │  Applications  │  Applications  │  Applications  │ ░░░░░░░░░░░░░░░││
│  │     (You)      │     (You)      │     (You)      │ ░  Provider  ░ ││
│  ├────────────────┼────────────────┼────────────────┼────────────────┤│
│  │     Data       │     Data       │     Data       │ ░░░░░░░░░░░░░░░││
│  │     (You)      │     (You)      │     (You)      │ ░  Provider  ░ ││
│  ├────────────────┼────────────────┼────────────────┼────────────────┤│
│  │    Runtime     │    Runtime     │ ░░░░░░░░░░░░░░░│ ░░░░░░░░░░░░░░░││
│  │     (You)      │     (You)      │ ░  Provider  ░ │ ░  Provider  ░ ││
│  ├────────────────┼────────────────┼────────────────┼────────────────┤│
│  │   Middleware   │   Middleware   │ ░░░░░░░░░░░░░░░│ ░░░░░░░░░░░░░░░││
│  │     (You)      │     (You)      │ ░  Provider  ░ │ ░  Provider  ░ ││
│  ├────────────────┼────────────────┼────────────────┼────────────────┤│
│  │      O/S       │      O/S       │ ░░░░░░░░░░░░░░░│ ░░░░░░░░░░░░░░░││
│  │     (You)      │     (You)      │ ░  Provider  ░ │ ░  Provider  ░ ││
│  ├────────────────┼────────────────┼────────────────┼────────────────┤│
│  │ Virtualization │ ░░░░░░░░░░░░░░░│ ░░░░░░░░░░░░░░░│ ░░░░░░░░░░░░░░░││
│  │     (You)      │ ░  Provider  ░ │ ░  Provider  ░ │ ░  Provider  ░ ││
│  ├────────────────┼────────────────┼────────────────┼────────────────┤│
│  │    Servers     │ ░░░░░░░░░░░░░░░│ ░░░░░░░░░░░░░░░│ ░░░░░░░░░░░░░░░││
│  │     (You)      │ ░  Provider  ░ │ ░  Provider  ░ │ ░  Provider  ░ ││
│  ├────────────────┼────────────────┼────────────────┼────────────────┤│
│  │    Storage     │ ░░░░░░░░░░░░░░░│ ░░░░░░░░░░░░░░░│ ░░░░░░░░░░░░░░░││
│  │     (You)      │ ░  Provider  ░ │ ░  Provider  ░ │ ░  Provider  ░ ││
│  ├────────────────┼────────────────┼────────────────┼────────────────┤│
│  │   Networking   │ ░░░░░░░░░░░░░░░│ ░░░░░░░░░░░░░░░│ ░░░░░░░░░░░░░░░││
│  │     (You)      │ ░  Provider  ░ │ ░  Provider  ░ │ ░  Provider  ░ ││
│  └────────────────┴────────────────┴────────────────┴────────────────┘│
│                                                                         │
│  (You) = Tanggung jawab Anda                                          │
│  ░░░░░ = Dikelola oleh Cloud Provider                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Detail Model Layanan

| Model | Deskripsi | Contoh |
|-------|-----------|--------|
| **IaaS** | Infrastructure as a Service. Sewa infrastruktur (VM, storage, network) | AWS EC2, Azure VMs, Google Compute Engine |
| **PaaS** | Platform as a Service. Platform untuk develop & deploy aplikasi | Heroku, Google App Engine, Azure App Service |
| **SaaS** | Software as a Service. Software yang langsung digunakan via web | Gmail, Office 365, Salesforce, Zoom |

### 2.3 Model Tambahan

| Model | Deskripsi | Contoh |
|-------|-----------|--------|
| **FaaS** | Function as a Service (Serverless) | AWS Lambda, Azure Functions |
| **CaaS** | Container as a Service | AWS ECS, Google Kubernetes Engine |
| **DBaaS** | Database as a Service | AWS RDS, MongoDB Atlas |
| **BaaS** | Backend as a Service | Firebase, Supabase |

---

## 3. Model Deployment Cloud

### 3.1 Jenis Deployment

```
MODEL DEPLOYMENT CLOUD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PUBLIC CLOUD                                                       │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Infrastruktur dimiliki dan dikelola cloud provider       │    │
│     │ • Resources di-share dengan banyak pelanggan               │    │
│     │ • Akses via internet                                        │    │
│     │ • Contoh: AWS, Azure, GCP, Alibaba Cloud                   │    │
│     │ • Kelebihan: Murah, scalable, tidak perlu kelola infra     │    │
│     │ • Kekurangan: Kurang kontrol, concern keamanan             │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  2. PRIVATE CLOUD                                                      │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Infrastruktur eksklusif untuk satu organisasi            │    │
│     │ • Di-host on-premise atau oleh provider                    │    │
│     │ • Kontrol penuh atas data dan keamanan                     │    │
│     │ • Contoh: VMware, OpenStack, Azure Stack                   │    │
│     │ • Kelebihan: Keamanan tinggi, kontrol penuh                │    │
│     │ • Kekurangan: Mahal, perlu expertise                       │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  3. HYBRID CLOUD                                                       │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Kombinasi public dan private cloud                       │    │
│     │ • Data/workload bisa dipindahkan antar keduanya           │    │
│     │ • Fleksibilitas tinggi                                      │    │
│     │ • Contoh: AWS Outposts, Azure Arc                          │    │
│     │ • Kelebihan: Best of both worlds                           │    │
│     │ • Kekurangan: Kompleks untuk dikelola                      │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  4. MULTI-CLOUD                                                        │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Menggunakan layanan dari beberapa cloud provider         │    │
│     │ • Menghindari vendor lock-in                               │    │
│     │ • Contoh: AWS + GCP + Azure                                │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Cloud Providers

### 4.1 Perbandingan Major Providers

| Provider | Market Share | Kekuatan | Layanan Populer |
|----------|--------------|----------|-----------------|
| **AWS** | ~32% | Terlengkap, pionir | EC2, S3, Lambda, RDS |
| **Azure** | ~23% | Integrasi Microsoft | VMs, Blob, Active Directory |
| **GCP** | ~10% | Big Data, ML/AI | BigQuery, Kubernetes, TensorFlow |
| **Alibaba Cloud** | ~4% | Asia Pasifik | ECS, OSS |
| **Oracle Cloud** | ~3% | Database, Enterprise | Oracle DB Cloud |

### 4.2 Layanan Cloud per Kategori

```
KATEGORI LAYANAN CLOUD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  COMPUTE                                                               │
│  ├── Virtual Machines: EC2, Azure VMs, Compute Engine                 │
│  ├── Containers: ECS, AKS, GKE                                        │
│  └── Serverless: Lambda, Azure Functions, Cloud Functions            │
│                                                                         │
│  STORAGE                                                               │
│  ├── Object Storage: S3, Blob Storage, Cloud Storage                 │
│  ├── Block Storage: EBS, Azure Disks, Persistent Disks               │
│  └── File Storage: EFS, Azure Files                                   │
│                                                                         │
│  DATABASE                                                              │
│  ├── Relational: RDS, Azure SQL, Cloud SQL                           │
│  ├── NoSQL: DynamoDB, Cosmos DB, Firestore                           │
│  └── In-Memory: ElastiCache, Azure Cache                             │
│                                                                         │
│  NETWORKING                                                            │
│  ├── VPC/VNet: Jaringan virtual terisolasi                           │
│  ├── CDN: CloudFront, Azure CDN, Cloud CDN                           │
│  └── Load Balancer: ELB, Azure LB, Cloud LB                          │
│                                                                         │
│  AI/ML                                                                 │
│  ├── AWS: SageMaker, Rekognition                                      │
│  ├── Azure: ML Studio, Cognitive Services                            │
│  └── GCP: Vertex AI, AutoML                                          │
│                                                                         │
│  DEVOPS                                                                │
│  ├── CI/CD: CodePipeline, Azure DevOps, Cloud Build                  │
│  └── Monitoring: CloudWatch, Azure Monitor, Cloud Monitoring         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Keuntungan dan Tantangan

### 5.1 Keuntungan Cloud

| Keuntungan | Penjelasan |
|------------|------------|
| **Cost Efficiency** | Tidak perlu investasi hardware, pay-as-you-go |
| **Scalability** | Scale up/down sesuai demand |
| **Reliability** | High availability, data redundancy |
| **Accessibility** | Akses dari mana saja via internet |
| **Speed** | Deploy dalam hitungan menit |
| **Innovation** | Akses ke layanan AI, ML, IoT terbaru |
| **Disaster Recovery** | Backup otomatis, multi-region |

### 5.2 Tantangan Cloud

| Tantangan | Penjelasan |
|-----------|------------|
| **Security** | Data di luar kontrol langsung |
| **Vendor Lock-in** | Sulit pindah provider |
| **Latency** | Delay jaringan untuk aplikasi real-time |
| **Compliance** | Regulasi data (GDPR, UU PDP) |
| **Cost Management** | Biaya bisa membengkak jika tidak dikelola |
| **Downtime** | Bergantung pada provider |

---

## 6. Virtualisasi dan Containers

### 6.1 Virtual Machine vs Container

```
VM vs CONTAINER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  VIRTUAL MACHINE:                    CONTAINER:                        │
│                                                                         │
│  ┌─────────┐ ┌─────────┐            ┌─────────┐ ┌─────────┐           │
│  │  App A  │ │  App B  │            │  App A  │ │  App B  │           │
│  ├─────────┤ ├─────────┤            ├─────────┤ ├─────────┤           │
│  │  Libs   │ │  Libs   │            │  Libs   │ │  Libs   │           │
│  ├─────────┤ ├─────────┤            └─────────┴─┴─────────┘           │
│  │ Guest OS│ │ Guest OS│                        │                      │
│  │(Windows)│ │ (Linux) │            ┌───────────▼───────────┐         │
│  └─────────┴─┴─────────┘            │    Container Runtime  │         │
│            │                         │       (Docker)        │         │
│  ┌─────────▼───────────┐            └───────────────────────┘         │
│  │     Hypervisor      │                        │                      │
│  │ (VMware, KVM, Hyper-V)            ┌─────────▼─────────┐            │
│  └─────────────────────┘            │      Host OS       │            │
│            │                         │      (Linux)       │            │
│  ┌─────────▼─────────┐              └───────────────────┘             │
│  │    Host OS        │                        │                        │
│  └───────────────────┘              ┌─────────▼─────────┐             │
│            │                         │    Infrastructure  │            │
│  ┌─────────▼─────────┐              └───────────────────┘             │
│  │   Infrastructure  │                                                 │
│  └───────────────────┘                                                 │
│                                                                         │
│  • VM: Isolasi penuh, full OS        • Container: Lightweight, shared │
│  • Startup: Menit                      kernel                          │
│  • Size: GB                          • Startup: Detik                  │
│                                      • Size: MB                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Docker dan Kubernetes

| Teknologi | Fungsi | Contoh |
|-----------|--------|--------|
| **Docker** | Container runtime, build & run containers | Docker Engine, Docker Compose |
| **Kubernetes (K8s)** | Container orchestration, manage cluster | Minikube, EKS, GKE, AKS |
| **Container Registry** | Menyimpan container images | Docker Hub, ECR, GCR, ACR |

---

## 7. Serverless Computing

### 7.1 Konsep Serverless

```
SERVERLESS COMPUTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Serverless = "Server tetap ada, tapi Anda tidak perlu mengelolanya"  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KARAKTERISTIK:                                                        │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • No server management - Provider kelola sepenuhnya            │   │
│  │ • Pay per execution - Bayar hanya saat code berjalan           │   │
│  │ • Auto-scaling - Otomatis scale dari 0 ke jutaan request       │   │
│  │ • Event-driven - Trigger dari berbagai event (HTTP, queue)     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH LAYANAN SERVERLESS:                                            │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • AWS Lambda          - Function as a Service                  │   │
│  │ • Azure Functions     - FaaS Microsoft                         │   │
│  │ • Google Cloud Functions - FaaS Google                         │   │
│  │ • Cloudflare Workers  - Edge computing                         │   │
│  │ • AWS Fargate         - Serverless containers                  │   │
│  │ • Vercel/Netlify      - Serverless frontend hosting            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  USE CASES:                                                            │
│  • API Backend           • Image processing                           │
│  • Scheduled tasks       • Real-time file processing                  │
│  • Chatbots              • IoT data processing                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Cloud di Indonesia

### 8.1 Provider Cloud Lokal dan Regional

| Provider | Keterangan |
|----------|------------|
| **AWS Indonesia** | Region: ap-southeast-3 (Jakarta) |
| **Azure Indonesia** | Region: Southeast Asia |
| **GCP Indonesia** | Region: asia-southeast2 (Jakarta) |
| **Alibaba Cloud** | Data center di Indonesia |
| **Telkom Sigma** | Cloud lokal Indonesia |
| **Lintasarta** | Cloud lokal Indonesia |
| **Biznet Gio** | Cloud lokal Indonesia |

### 8.2 Pertimbangan Memilih Cloud

| Faktor | Pertimbangan |
|--------|--------------|
| **Lokasi Data Center** | Regulasi data lokal (UU PDP) |
| **Latency** | Jarak ke user |
| **Compliance** | Sertifikasi (ISO, PCI-DSS) |
| **Support** | Bahasa Indonesia, timezone |
| **Pricing** | Biaya, mata uang lokal |

---

## 9. Rangkuman

```
RINGKASAN CLOUD COMPUTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DEFINISI                                                           │
│     • Layanan komputasi via internet                                  │
│     • On-demand, scalable, pay-as-you-go                              │
│                                                                         │
│  2. MODEL LAYANAN                                                      │
│     • IaaS: Sewa infrastruktur (EC2, Azure VMs)                      │
│     • PaaS: Platform untuk develop (Heroku, App Engine)              │
│     • SaaS: Software langsung pakai (Gmail, Office 365)              │
│                                                                         │
│  3. MODEL DEPLOYMENT                                                   │
│     • Public: AWS, Azure, GCP                                        │
│     • Private: VMware, OpenStack                                     │
│     • Hybrid: Kombinasi keduanya                                     │
│                                                                         │
│  4. MAJOR PROVIDERS                                                    │
│     • AWS (32%), Azure (23%), GCP (10%)                              │
│                                                                         │
│  5. VIRTUALISASI                                                       │
│     • VM: Full OS isolation, startup menit                           │
│     • Container: Lightweight, shared kernel, startup detik           │
│     • Docker, Kubernetes                                             │
│                                                                         │
│  6. SERVERLESS                                                         │
│     • Pay per execution, auto-scale                                  │
│     • AWS Lambda, Azure Functions                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Teori

```
SOAL:

1. Jelaskan perbedaan antara IaaS, PaaS, dan SaaS dengan contoh!

2. Startup e-commerce ingin menggunakan cloud. Rekomendasikan:
   - Model layanan apa yang cocok untuk hosting website?
   - Model layanan untuk email perusahaan?
   - Model untuk database?

3. Apa kelebihan dan kekurangan menggunakan public cloud
   dibandingkan private cloud untuk perusahaan finansial?
```

### Latihan 2: Eksplorasi

```
SOAL:

1. Buat akun gratis di salah satu cloud provider:
   - AWS Free Tier
   - Google Cloud Free Tier
   - Azure Free Account
   Eksplorasi dashboard dan layanan yang tersedia.

2. Identifikasi 5 aplikasi SaaS yang Anda gunakan sehari-hari
   dan jelaskan kenapa mereka termasuk SaaS.

3. Bandingkan fitur dan harga antara AWS EC2 dan Google Compute
   Engine untuk VM dengan spesifikasi serupa.
```

---

## 11. Referensi

1. Erl, Thomas. *Cloud Computing: Concepts, Technology & Architecture*. Pearson.
2. NIST Cloud Computing Definition: https://www.nist.gov/
3. AWS Documentation: https://docs.aws.amazon.com
4. Azure Documentation: https://docs.microsoft.com/azure
5. Google Cloud Documentation: https://cloud.google.com/docs

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Tren Teknologi Masa Depan**
- Artificial Intelligence & Machine Learning
- Internet of Things (IoT)
- Blockchain dan Web3
