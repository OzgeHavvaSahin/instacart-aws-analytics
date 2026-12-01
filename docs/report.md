# Instacart E-Commerce Analytics Platform

## 1. Proje Özeti

Bu projede, Instacart e-ticaret veri seti kullanılarak **AWS üzerinde sunucusuz (serverless) bir veri işleme ve analitik platformu** geliştirilmiştir.

Sistem, sipariş verilerini Amazon S3 üzerinde depolar, AWS Lambda ile doğrular ve Parquet formatına dönüştürür. İşlenen veriler Amazon Athena üzerinden sorgulanır ve React tabanlı web arayüzünde grafikler, KPI kartları ve filtrelenebilir tablolarla sunulur.

## 2. Projenin Amacı

Projenin amacı, büyük hacimli e-ticaret verilerini **güvenilir, ölçeklenebilir ve maliyet odaklı** bir mimariyle işlemek ve analiz edilebilir hâle getirmektir.

Temel yetenekler:

- Artımlı veri yükleme (**incremental batch ingestion**)
- SHA-256 ile dosya ve veri bütünlüğü doğrulaması
- DynamoDB ile tekrarlı işlemeyi önleme (**idempotency**)
- Parquet tabanlı analitik depolama
- Parametrik SQL sorguları ve REST API
- Filtrelenebilir, grafik destekli e-ticaret dashboard'u
- CloudWatch, DynamoDB ve SNS üzerinden olay izleme ve bildirim

## 3. Veri Seti ve Hazırlık

Kaynak olarak **Instacart Market Basket Analysis** veri seti kullanılmıştır. Siparişler, müşteriler, ürünler ve ürün kategorileri arasındaki ilişkiler analizin temelini oluşturur.

| Özellik | Açıklama |
|---|---|
| Kaynak formatı | CSV |
| Kaynak dosya sayısı | 6 |
| Başlangıç veri boyutu | Yaklaşık 713 MB |
| Yükleme modeli | Batch tabanlı |
| İşlenmiş veri formatı | Parquet |
| Eklenen alanlar | Sentetik ürün fiyatları ve sipariş tarihleri |

**Veri sınırlaması:** Kaynak veri gerçek ürün fiyatlarını ve kesin sipariş tarihlerini içermediği için bu alanlar proje kapsamında sentetik olarak oluşturulmuştur. Gelir metrikleri gerçek Instacart cirosunu temsil etmez.

## 4. Sistem Mimarisi

![](./mermaid-diagram.png)

### 4.1. Veri akışı

1. **Veri yükleme:** Sipariş CSV dosyaları S3'e yüklenir; `_READY.json` işleme sinyali olarak kullanılır.
2. **Doğrulama ve dönüşüm:** Ingestion Lambda dosya bütünlüğünü ve kayıtları doğrular, ardından CSV'leri Parquet'e dönüştürür.
3. **Güvenli yayımlama:** İki Parquet dosyası hazırlanıp kontrol edildikten sonra commit manifesti yazılır.
4. **Analitik sorgular:** Athena, commit edilmiş batch'leri `orders_safe` ve `order_items_safe` görünümleri üzerinden sorgular.
5. **Sunum:** Analytics Lambda REST API yanıtlarını üretir; React dashboard KPI ve grafiklerle verileri gösterir.

### 4.2. Kullanılan teknolojiler

| Katman | Teknolojiler |
|---|---|
| Veri depolama | Amazon S3, Parquet |
| Veri işleme | AWS Lambda, Python |
| Veri kataloğu ve SQL | AWS Glue Data Catalog, Amazon Athena |
| Durum ve olay kaydı | Amazon DynamoDB, Amazon CloudWatch |
| Bildirim | Amazon SNS |
| API dağıtımı | Docker, Amazon ECR, AWS CodeBuild, Lambda Function URL |
| Web arayüzü | React, TypeScript, Vite, S3 Static Website Hosting |

---

## 5. S3 Data Lake ve Batch Yapısı

### 5.1. S3 Veri Gölü Organizasyonu

Projede Amazon S3, ham verilerin ve işlenmiş analitik verilerin saklandığı merkezi veri gölü (Data Lake) olarak kullanılmaktadır.

Veriler, işleme aşamalarına göre farklı dizinlerde tutulmaktadır. Böylece kaynak dosyalar korunurken işlenmiş veriler ve batch kontrol kayıtları birbirinden ayrılmaktadır.

```text
instacart-ecom-data-raw/
│
├── raw/
│   ├── reference/              # Referans veriler
│   └── batches/                # CSV batch dosyaları
│       └── batch_0015/
│           ├── orders.csv
│           ├── order_items.csv
│           └── _READY.json
│
├── processed/                   # İlk 14 batch (eski yapı)
│   ├── orders/
│   └── order_items/
│
├── staging/                     # Geçici Parquet çıktıları
│
├── processed_v2/                # Yeni Parquet yapısı
│   ├── orders/
│   │   └── batch_0015.parquet
│   └── order_items/
│       └── batch_0015.parquet
│
└── control/
    └── commits/
        └── batch_0015.json
```

### 5.2. Batch Tabanlı Veri Yükleme

Veri seti, günlük veri akışını simüle etmek amacıyla batch dosyalarına ayrılmıştır.

Her batch iki CSV dosyası ve bir kontrol dosyası içerir:

| Dosya | Görevi |
|---|---|
| `orders.csv` | Sipariş ve müşteri bilgileri |
| `order_items.csv` | Siparişlerdeki ürün bilgileri |
| `_READY.json` | Batch doğrulama bilgilerini ve işleme sinyalini içerir |

Normal yükleme sürecinde önce CSV dosyaları, ardından `_READY.json` yüklenir.

S3 üzerinde `_READY.json` oluşturulduğunda AWS Lambda otomatik olarak tetiklenir.

### 5.3. Veri Bütünlüğü ve Commit Mekanizması

İlk tasarımda Lambda, Parquet dosyalarını doğrudan `processed/` dizinine yazmaktaydı. Bu yaklaşımda dosyalardan biri başarıyla yazılırken diğerinin başarısız olması, eksik batch verilerinin analitik sorgulara yansıması riskini oluşturuyordu.

Bu nedenle sistem, **staging ve commit tabanlı yeni bir yapıya** geçirilmiştir.

```mermaid
flowchart TD
    A["S3: _READY.json"] --> B["Lambda: Veri doğrulama"]
    B --> C["CSV → Parquet"]
    C --> D["S3: staging/"]
    D --> E["S3: processed_v2/"]
    E --> F{"İki dosya doğrulandı mı?"}
    F -->|Evet| G["COMMITTED manifest"]
    F -->|Hayır| H["Hata kaydı"]
    G --> I["Athena Safe Views"]
```

İki Parquet dosyası başarıyla oluşturulup doğrulandıktan sonra `control/commits/` altında bir JSON manifesti yazılır.

Athena üzerindeki `orders_safe` ve `order_items_safe` görünümleri, yeni mimaride yalnızca `COMMITTED` durumundaki batch'leri sorgular. İlk 14 batch ise eski tablolardan okunmaya devam eder.

Bu mekanizma, eksik batch'lerin analitik sonuçlarda görünmesini önlemeyi amaçlar. Ancak tam ACID transaction garantisi sağlamaz.



## 6. Ingestion Pipeline ve Veri Doğrulama

### 6.1. Veri İşleme Süreci

Projede veri işleme işlemleri, Python ile geliştirilen `instacart-ingestion-processor` adlı AWS Lambda fonksiyonu tarafından yürütülmektedir.

Amazon S3'e bir batch yüklendiğinde `_READY.json` dosyası Lambda'yı tetikler. Lambda, dosyaları doğrudan dönüştürmek yerine önce batch'in işlenmeye uygun olup olmadığını kontrol eder.

İşleme süreci şu aşamalardan oluşur:

1. **Batch kontrolü:** DynamoDB üzerinden batch'in daha önce işlenip işlenmediği denetlenir.
2. **Dosya doğrulama:** CSV dosyalarının varlığı, boyutları ve SHA-256 hash değerleri kontrol edilir.
3. **Veri doğrulama:** CSV içerikleri okunarak veri yapısı ve kayıtlar incelenir.
4. **Veri dönüşümü:** Doğrulanan veriler Parquet formatına dönüştürülür.
5. **İşlem sonucu:** Başarılı veya başarısız işlem bilgileri kaydedilir.

Bu yaklaşım sayesinde hatalı verilerin analitik katmana aktarılması ve aynı batch'in gereksiz yere tekrar işlenmesi önlenmeye çalışılır.

### 6.2. Veri Doğrulama Kontrolleri

Lambda, veriyi dönüştürmeden önce aşağıdaki kontrolleri gerçekleştirir:

| Kontrol | Açıklama |
|---|---|
| Dosya varlığı | `orders.csv` ve `order_items.csv` dosyalarının mevcut olması |
| Dosya boyutu | Gerçek dosya boyutunun manifest bilgisiyle eşleşmesi |
| SHA-256 | Dosyanın hash değerinin beklenen değerle eşleşmesi |
| Şema kontrolü | CSV kolonlarının beklenen veri yapısına uygun olması |
| Kayıt sayısı | Sipariş ve ürün satırı sayılarının manifest ile tutarlı olması |
| İlişkisel bütünlük | Ürün satırlarının geçerli bir siparişe ait olması |
| Tarih doğrulama | Sipariş tarihlerinin geçerli formatta olması |

Örneğin `order_items.csv` içerisinde bulunan bir `order_id`, `orders.csv` dosyasında karşılık bulamıyorsa bu kayıt **orphan record (ilişkisiz kayıt)** olarak değerlendirilir.

Bu kontroller, yalnızca dosyaların okunabilir olmasını değil, içeriklerinin de tutarlı olmasını sağlar.

### 6.3. CSV'den Parquet'e Dönüşüm

Doğrulama aşamasını geçen CSV verileri, Python veri işleme kütüphaneleri kullanılarak Parquet formatına dönüştürülür.

**Parquet**, sütun bazlı (columnar) bir dosya formatıdır. Analitik sorgularda yalnızca gerekli sütunların okunmasına olanak tanıdığı için CSV'ye göre daha verimli veri taraması sağlayabilir.

Bu dönüşümün başlıca avantajları:

- Veri tiplerinin korunması
- Sıkıştırılmış veri depolama
- Athena sorgularında daha az veri tarama potansiyeli
- Büyük veri kümelerinde analitik işlemlerin kolaylaştırılması

Siparişler ve sipariş ürünleri, ilişkisel yapılarını korumak amacıyla iki ayrı Parquet dosyasında saklanır.

### 6.4. Tekrarlı İşlemelerin Önlenmesi (Idempotency)

AWS S3 olayları bazı durumlarda birden fazla kez iletilebilir. Bu nedenle aynı batch için Lambda'nın tekrar çalışması mümkündür.

Projede bu sorunu önlemek amacıyla DynamoDB üzerinde `instacart-batch-state` tablosu kullanılmaktadır.

| Durum | Açıklama |
|---|---|
| `PROCESSING` | Batch işlenmek üzere alınmıştır. |
| `SUCCESS` | İşlem başarıyla tamamlanmıştır. |
| `FAILED` | İşleme sırasında hata oluşmuştur. |

Lambda, işleme başlamadan önce DynamoDB üzerinde koşullu kayıt işlemi gerçekleştirir. Böylece aynı batch'in eşzamanlı olarak birden fazla işlem tarafından sahiplenilmesi engellenir.

Daha önce başarıyla tamamlanmış bir batch tekrar tetiklendiğinde işlem atlanır.

Bu mekanizma hem gereksiz kaynak kullanımını azaltır hem de tekrar eden S3 olaylarına karşı koruma sağlar.

### 6.5. İşlem Kayıtları ve Hata Yönetimi

İşleme sırasında oluşan sonuçlar aşağıdaki servisler üzerinden izlenmektedir:

| Servis | Kullanım amacı |
|---|---|
| Amazon CloudWatch | Lambda çalışma logları ve hata ayrıntıları |
| Amazon DynamoDB | Batch durumları ve SUCCESS/ERROR olay kayıtları |
| Amazon SNS | Başarılı ve başarısız işlemler için e-posta bildirimleri |

Başarılı işlemlerde batch durumu `SUCCESS` olarak güncellenir. Hata oluştuğunda ise hata bilgisi kaydedilir ve bildirim gönderilmeye çalışılır.

Bununla birlikte Lambda'nın beklenmedik şekilde sonlanması durumunda `PROCESSING` durumunun takılı kalması mümkündür. Bu senaryo, sistemin ileride geliştirilmesi gereken noktalarından biridir.


### 6.6. Hata Senaryoları ve Recovery Sınırlamaları

Veri işleme sırasında beklenmedik hatalar oluşabileceğinden, sistemin farklı başarısızlık senaryolarındaki davranışı değerlendirilmiştir.

| Hata senaryosu | Sistemin davranışı |
|---|---|
| Eksik veya bozuk CSV | Doğrulama başarısız olur; batch yayımlanmaz. |
| Tekrarlanan S3 olayı | Daha önce tamamlanan batch tekrar işlenmez. |
| Parquet dosyalarından birinin yazılamaması | Commit oluşturulmaz; eksik batch safe view'lara dahil edilmez. |
| Lambda zaman aşımı | DynamoDB'de `PROCESSING` durumu kalabilir. |
| Commit sonrası bildirim hatası | Veri commit edilmiş olsa bile SNS bildirimi ulaşmayabilir. |

Mevcut tasarım veri bütünlüğünü korumaya yönelik kontroller içermekle birlikte otomatik recovery ve bildirimlerin garantili teslimi gibi özellikler henüz tam olarak geliştirilmemiştir.

Bu alanlar, sistemin ileride üretim ortamına daha uygun hâle getirilmesi için planlanan iyileştirmeler arasındadır.


## 7. Amazon Athena ve Analitik Veri Katmanı

### 7.1. Analitik Veri Katmanının Amacı

Projede işlenmiş e-ticaret verilerinin analiz edilmesi için **Amazon Athena** kullanılmaktadır.

Athena, Amazon S3 üzerinde saklanan verilerin SQL sorgularıyla analiz edilmesini sağlayan sunucusuz bir sorgulama servisidir. Böylece ayrı bir veritabanı sunucusu yönetmeden sipariş, müşteri, ürün ve gelir analizleri gerçekleştirilebilmektedir.

Verilerin tablo tanımları ve şema bilgileri **AWS Glue Data Catalog** üzerinde `instacart_db` veritabanı altında tutulmaktadır.

### 7.2. Athena Tablo Yapısı

Analitik veri katmanında sipariş verileri ile ürün ve kategori bilgileri ilişkisel olarak sorgulanmaktadır.

| Tablo / View | Açıklama |
|---|---|
| `orders` | İlk 14 batch'e ait sipariş verileri |
| `order_items` | İlk 14 batch'e ait sipariş-ürün ilişkileri |
| `orders_v2` | Yeni mimaride işlenen sipariş verileri |
| `order_items_v2` | Yeni mimaride işlenen sipariş-ürün verileri |
| `batch_commits` | Tamamlanan batch'lerin commit bilgileri |
| `orders_safe` | Analizde kullanılan güvenli sipariş görünümü |
| `order_items_safe` | Analizde kullanılan güvenli sipariş-ürün görünümü |
| `products` | Ürün bilgileri |
| `aisles` | Ürün alt kategorileri |
| `departments` | Ürün ana kategorileri |

Siparişler `order_id`, ürünler ise `product_id` alanları aracılığıyla ilişkilendirilmektedir. Böylece farklı tablolardaki bilgiler SQL JOIN işlemleriyle birleştirilebilmektedir.

### 7.3. Safe View Kullanımı

Analytics API doğrudan ham veri tablolarını sorgulamak yerine `orders_safe` ve `order_items_safe` görünümlerini kullanmaktadır.

Bu görünümler:

- İlk 14 batch'in mevcut verilerini korur.
- Yeni batch'leri yalnızca `COMMITTED` durumundaysa analize dahil eder.
- Eski ve yeni depolama yapısını ortak bir sorgulama katmanında birleştirir.

Böylece backend, her batch için farklı tablo seçmek zorunda kalmadan tutarlı bir veri kaynağı üzerinden sorgu çalıştırabilir.

### 7.4. Analitik Sorgular ve KPI Hesaplamaları

Athena üzerinde SQL sorguları kullanılarak dashboard'da gösterilen temel performans göstergeleri (KPI) ve analitik sonuçlar hesaplanmaktadır.

| Analitik metrik | Hesaplama mantığı |
|---|---|
| Total Orders | Toplam sipariş sayısı |
| Total Customers | Benzersiz müşteri sayısı |
| Total Items | Siparişlerdeki toplam ürün satırı |
| Estimated Revenue | Ürün fiyatları üzerinden hesaplanan tahmini gelir |
| Average Basket Size | Toplam ürün satırı / Toplam sipariş |
| Reorder Rate | Yeniden sipariş edilen ürün satırlarının oranı |

Örneğin ortalama sepet büyüklüğü aşağıdaki formülle hesaplanmaktadır:

**Average Basket Size = Total Items / Total Orders**

Gelir hesaplamalarında kullanılan fiyatlar sentetik olduğundan sonuçlar gerçek Instacart gelirini temsil etmemektedir.

### 7.5. Parametrik Analitik Sorgular

Dashboard'da kullanıcılar analiz sonuçlarını farklı parametrelere göre filtreleyebilmektedir.

Desteklenen başlıca filtreler:

- Başlangıç ve bitiş tarihi
- Departman (department)
- Ürün alt kategorisi (aisle)
- Yeniden sipariş durumu (reordered)
- Sonuç sayısı ve sıralama seçenekleri (ilgili endpoint'lerde)

Backend, kullanıcıdan gelen parametreleri doğrulayarak uygun Athena sorgularını oluşturur.

Bu yapı sayesinde aynı analitik endpoint, farklı filtre kombinasyonlarıyla kullanılabilmektedir.

### 7.6. Analitik Çıktılar

Athena sorguları aşağıdaki analizleri beslemektedir:

| Analiz | Açıklama |
|---|---|
| Overview | Genel sipariş, müşteri, ürün ve gelir KPI'ları |
| Revenue Trend | Tarihe göre tahmini gelir değişimi |
| Top Products | En fazla sipariş edilen ürünler |
| Department Analytics | Departman bazlı satış ve sipariş analizleri |
| Reorder Analysis | Tekrar sipariş davranışları |
| Shopping Patterns | Sepet ve alışveriş alışkanlıkları |
| Orders Trend | Siparişlerin zamana göre dağılımı |

Sorgu sonuçları Analytics Lambda tarafından işlenerek JSON formatında React dashboard'a iletilmektedir.



## 8. Serverless Analytics API

### 8.1. Backend Mimarisi

Projede, Amazon Athena üzerinde gerçekleştirilen analizlerin frontend'e sunulması için **Python tabanlı, sunucusuz (serverless) bir REST API** geliştirilmiştir.

Backend, AWS Lambda üzerinde container image olarak çalışmaktadır. API istekleri **Lambda Function URL** üzerinden alınmakta ve sonuçlar JSON formatında döndürülmektedir.

API'nin temel çalışma mantığı:

1. React dashboard'dan HTTP isteği alınır.
2. İstek parametreleri doğrulanır.
3. İlgili analitik sorgu oluşturulur.
4. Amazon Athena üzerinde sorgu çalıştırılır.
5. Sorgu sonucu JSON formatında frontend'e gönderilir.

Bu yaklaşım sayesinde sürekli çalışan bir backend sunucusuna ihtiyaç duyulmadan analitik servisler sağlanmaktadır.

### 8.2. API Endpoint Yapısı

Backend, farklı e-ticaret analizlerini gerçekleştiren endpoint'lerden oluşmaktadır.

| Endpoint | Görevi |
|---|---|
| `/api/health` | API sağlık kontrolü |
| `/api/overview` | Genel KPI değerleri |
| `/api/filters` | Departman, aisle ve tarih filtreleri |
| `/api/products` | Ürün bazlı analizler |
| `/api/revenue/trend` | Tahmini gelir trendi |
| `/api/departments/analytics` | Departman bazlı analizler |
| `/api/reorder/analysis` | Yeniden sipariş davranışları |
| `/api/shopping/patterns` | Alışveriş alışkanlıkları |

Backend ayrıca sipariş trendleri gibi dashboard analizlerini destekleyen sorgular da içermektedir.

### 8.3. Parametrik İstek Yönetimi

API, farklı filtre kombinasyonlarıyla analitik sorgular çalıştırabilecek şekilde tasarlanmıştır.

Başlıca parametreler:

| Parametre | Açıklama |
|---|---|
| `date_from` | Başlangıç tarihi |
| `date_to` | Bitiş tarihi |
| `department_id` | Departman filtresi |
| `aisle_id` | Alt kategori filtresi |
| `reordered` | Yeniden sipariş durumu |
| `max_rows` | Döndürülecek maksimum kayıt sayısı |

Parametrelerin geçerliliği backend tarafında kontrol edilmektedir. Geçersiz değerler için HTTP `400 Bad Request` yanıtı oluşturulabilmektedir.

Örneğin aşağıdaki istek, belirli bir departmana ait ürünlerin analiz edilmesini sağlar:

`GET /api/products?department_id=4&max_rows=10`

Parametrelerin kullanılabilirliği endpoint'in desteklediği filtrelere göre değişmektedir.

### 8.4. Backend Kod Organizasyonu

Backend, sorumlulukların ayrılması amacıyla modüler bir yapıda geliştirilmiştir.

| Bileşen | Görevi |
|---|---|
| `lambda_function.py` | Lambda giriş noktası ve genel hata yakalama |
| `router.py` | API yollarının ilgili fonksiyonlara yönlendirilmesi |
| `services/athena_service.py` | Athena sorgularının çalıştırılması ve sonuçların alınması |
| `queries/` | Analitik SQL sorgularının oluşturulması |
| `queries/common.py` | Ortak filtreleme ve sorgu bileşenleri |

Bu yapı sayesinde yeni bir analitik endpoint eklemek veya mevcut sorguları güncellemek daha kolay hâle getirilmiştir.

### 8.5. Docker ve AWS Deployment Süreci

Analytics Lambda, bağımlılıklarıyla birlikte **Docker container image** kullanılarak dağıtılmaktadır.

Deployment sürecinde AWS CodeBuild, Amazon ECR ve AWS Lambda servislerinden yararlanılmaktadır.

| Aşama | Açıklama |
|---|---|
| 1. Kaynak kod | Backend kodu Git üzerinde geliştirilir. |
| 2. Build | AWS CodeBuild, Docker image oluşturur. |
| 3. Registry | Oluşturulan image Amazon ECR'ye gönderilir. |
| 4. Deployment | AWS Lambda, yeni ECR image sürümüyle güncellenir. |
| 5. Test | Function URL üzerinden API endpoint'leri test edilir. |

ECR üzerinde `latest` etiketinin güncellenmesi, Lambda fonksiyonunun otomatik olarak yeni image'a geçmesini sağlamaz. Yeni sürümün Lambda'ya ayrıca dağıtılması gerekir.

Container yaklaşımı, Python bağımlılıklarının paketlenmesini ve çalışma ortamının tutarlı şekilde yönetilmesini kolaylaştırmaktadır.

### 8.6. API Erişimi ve Güvenlik

Frontend ile backend arasındaki iletişim **Lambda Function URL** üzerinden sağlanmaktadır.

Tarayıcıdan gönderilen isteklere izin vermek amacıyla Lambda Function URL üzerinde CORS yapılandırması uygulanmıştır.

Backend'in Athena ve S3 kaynaklarına erişimi ise IAM execution role izinleriyle yönetilmektedir.

Örneğin yeni commit tabanlı veri yapısına geçiş sırasında Analytics Lambda'nın `control/commits/` dosyalarını okuyabilmesi için ek `s3:GetObject` izni tanımlanmıştır.

Bu olay, analitik sorguların çalışabilmesi için yalnızca Athena izinlerinin değil, sorgulanan S3 kaynaklarına erişim izinlerinin de gerekli olduğunu göstermiştir.

### 8.7. API Testleri ve Karşılaşılan Sorunlar

Geliştirme sürecinde endpoint'ler HTTP yanıtları ve döndürülen veriler üzerinden test edilmiştir.

| Test / Sorun | Sonuç |
|---|---|
| API sağlık kontrolü | HTTP 200 |
| Analitik endpoint testleri | Başarılı |
| Geçersiz parametre | HTTP 400 |
| Yeni safe view erişimi | IAM izni düzenlenerek çözüldü |
| Lambda concurrency sınırı | HTTP 429 gözlemlendi |
| IAM düzeltmesi sonrası API | HTTP 200 |

Test sırasında karşılaşılan `429 ConcurrentInvocationLimitExceeded` hatası, AWS hesabının eşzamanlı Lambda çalışma kotasıyla ilişkilendirilmiştir.

Bu durum, özellikle birden fazla dashboard isteğinin aynı anda çalıştırıldığı senaryolarda concurrency yönetimi ve frontend istek optimizasyonunun önemini göstermiştir.

### 8.8. Değerlendirme

Geliştirilen Serverless Analytics API, Amazon Athena üzerindeki e-ticaret verilerini parametrik REST endpoint'leri aracılığıyla erişilebilir hâle getirmektedir.

**Lambda + Athena + Docker/ECR** yaklaşımı, ayrı bir sunucu altyapısı yönetmeden veri analitiği servislerinin geliştirilmesini ve dağıtılmasını sağlamıştır.

Bununla birlikte sorgu süreleri, eşzamanlı istek limitleri ve veri tarama maliyetleri sistemin performansı açısından izlenmesi gereken temel faktörlerdir.


## 9. Frontend Analytics Dashboard

### 9.1. Frontend Mimarisi

Projede analitik sonuçların kullanıcıya sunulması amacıyla **React, TypeScript ve Vite** kullanılarak web tabanlı bir dashboard geliştirilmiştir.

Frontend, Analytics Lambda tarafından sağlanan REST API endpoint'lerinden JSON formatında veri alır ve bu verileri KPI kartları, grafikler ve tablolar aracılığıyla görselleştirir.

Uygulama, analitik hesaplamaları tarayıcıda yeniden gerçekleştirmek yerine backend tarafından üretilen sonuçları kullanmaktadır.

### 9.2. Dashboard Bileşenleri

Dashboard, e-ticaret verilerinin farklı açılardan incelenebilmesi için çeşitli analitik bileşenlerden oluşmaktadır.

**Genel Performans Göstergeleri (KPI)**

| KPI | Açıklama |
|---|---|
| Total Orders | Toplam sipariş sayısı |
| Total Customers | Benzersiz müşteri sayısı |
| Total Items | Siparişlerdeki toplam ürün satırı |
| Estimated Revenue | Sentetik fiyatlara dayalı tahmini gelir |
| Average Basket Size | Sipariş başına ortalama ürün sayısı |
| Reorder Rate | Yeniden sipariş edilen ürünlerin oranı |

**Analitik Grafikler**

| Bileşen | Gösterilen analiz |
|---|---|
| Revenue Trend | Tarihe göre tahmini gelir değişimi |
| Orders Trend | Siparişlerin zamana göre değişimi |
| Top Products | En fazla sipariş edilen ürünler |
| Department Analytics | Departman bazlı performans |
| Reorder Analysis | Yeniden sipariş davranışları |
| Shopping Patterns | Sepet ve alışveriş alışkanlıkları |

Grafikler sayesinde kullanıcılar yalnızca toplam değerleri değil, verilerin zaman içindeki değişimini ve ürün grupları arasındaki farklılıkları da inceleyebilmektedir.

### 9.3. Dinamik Filtreleme Sistemi

Dashboard üzerinde kullanıcıların analitik sonuçları belirli koşullara göre inceleyebilmesi için filtreleme sistemi geliştirilmiştir.

| Filtre | Kullanım amacı |
|---|---|
| Tarih aralığı | Belirli bir dönemin analiz edilmesi |
| Department | Ürün ana kategorisinin seçilmesi |
| Aisle | Departmana bağlı alt kategorinin seçilmesi |
| Reordered | İlk kez veya tekrar sipariş edilen ürünlerin incelenmesi |

Filtre seçimleri API isteklerine parametre olarak aktarılır ve destekleyen analiz bileşenleri seçilen koşullara göre güncellenir.

**Performans iyileştirmesi:** Departman seçimine bağlı aisle listesinin tekrar tekrar sorgulanmasını azaltmak amacıyla frontend tarafında önbellekleme (cache) yaklaşımı uygulanmıştır.

### 9.4. API Entegrasyonu ve Veri Yönetimi

Frontend ile backend arasındaki iletişim HTTP istekleri üzerinden gerçekleştirilmektedir.

Uygulamanın temel veri akışı:

1. Kullanıcı dashboard'u açar veya filtre seçer.
2. Frontend ilgili API endpoint'ine istek gönderir.
3. Analytics Lambda sorgu sonucunu JSON olarak döndürür.
4. Frontend yanıtı işleyerek ilgili KPI, grafik veya tabloyu günceller.

Bu yapı, görselleştirme katmanının veri işleme altyapısından bağımsız olarak geliştirilmesini sağlamaktadır.

### 9.5. AWS S3 Üzerinde Yayınlama

Frontend uygulaması **Amazon S3 Static Website Hosting** kullanılarak yayımlanmıştır.

Dağıtım süreci:

1. React uygulaması Vite ile geliştirme ortamında hazırlanır.
2. `npm run build` komutuyla üretim dosyaları oluşturulur.
3. Oluşturulan `dist/` içeriği S3 web hosting bucket'ına yüklenir.
4. Kullanıcılar uygulamaya S3 website endpoint'i üzerinden erişir.

Bu yaklaşım sayesinde frontend için ayrıca bir web sunucusu yönetilmesine gerek kalmamaktadır.

**Teknik sınırlama:** S3 Static Website Hosting endpoint'leri doğrudan HTTPS sağlamaz. Üretim ortamında HTTPS ve daha kontrollü erişim için CloudFront gibi ek bir katman değerlendirilebilir.

### 9.6. Performans ve Kullanıcı Deneyimi

Geliştirme sürecinde frontend üzerinde bazı performans ve kullanıcı deneyimi sorunları gözlemlenmiştir.

| Konu | Uygulanan yaklaşım / Durum |
|---|---|
| Departman sonrası yavaş aisle yüklemesi | Frontend cache uygulandı |
| Tarih ve kategori filtreleri | Parametrik API entegrasyonu |
| Birden fazla eşzamanlı API isteği | Lambda concurrency sınırı gözlemlendi |
| HTTP 429 hatası | Geçici olarak gözlemlendi; kalıcı optimizasyon henüz tamamlanmadı |
| HTTP 500 hatası | Analytics Lambda IAM izni düzeltilerek giderildi |

Özellikle dashboard'un birden fazla analitik endpoint'e aynı anda istek göndermesi, düşük Lambda concurrency kotası altında performans sorunlarına neden olabilmektedir.

Bu nedenle merkezi API istek kuyruğu ve sorgu önbellekleme mekanizmalarının geliştirilmesi gelecekteki iyileştirmeler arasında değerlendirilmektedir.

### 9.7. Genel Değerlendirme

React tabanlı dashboard, AWS üzerinde işlenen e-ticaret verilerinin kullanıcı tarafından etkileşimli biçimde incelenmesini sağlamaktadır.

KPI kartları, analitik grafikler ve parametrik filtreler aracılığıyla sipariş, ürün, gelir ve müşteri davranışları tek bir arayüzde sunulmaktadır.

Frontend'in S3 üzerinde statik olarak yayımlanması ve analitik işlemlerin Lambda API üzerinden gerçekleştirilmesi, uygulamanın sunucusuz mimarisini tamamlamaktadır.
 

## 10. Monitoring, Security ve IAM

### 10.1. Sistem İzleme Mimarisi

Projede veri işleme süreçlerinin takip edilmesi ve olası hataların tespit edilmesi için **Amazon CloudWatch, Amazon DynamoDB ve Amazon SNS** servisleri kullanılmıştır.

Bu servisler farklı sorumluluklar üstlenmektedir:

| AWS Servisi | Kullanım Amacı |
|---|---|
| Amazon CloudWatch | Lambda çalışma logları, hata mesajları ve performans metrikleri |
| Amazon DynamoDB | Batch durumları ve önemli sistem olaylarının kaydedilmesi |
| Amazon SNS | Başarılı veya başarısız işlemlerin e-posta ile bildirilmesi |

Bu yapı sayesinde veri işleme sonuçları yalnızca Lambda loglarından değil, ayrı durum ve olay kayıtları üzerinden de takip edilebilmektedir.

### 10.2. DynamoDB ile Durum ve Olay Takibi

Projede iki ayrı DynamoDB tablosu kullanılmaktadır.

| Tablo | Görevi |
|---|---|
| `instacart-batch-state` | Batch'lerin işlenme durumunu takip eder. |
| `instacart-system-events` | Önemli SUCCESS ve ERROR olaylarını kayıt altına alır. |

`instacart-system-events` tablosunda her olay için benzersiz bir `event_id` oluşturulmaktadır.

Ayrıca `status-time-index` adlı Global Secondary Index (GSI) kullanılarak olaylar durum ve tarihe göre sorgulanabilecek şekilde düzenlenmiştir.

Bu yaklaşım, bütün CloudWatch loglarını DynamoDB'ye aktarmak yerine yalnızca önemli sistem olaylarının saklanmasını sağlar.

### 10.3. Amazon SNS ile E-posta Bildirimleri

Veri işleme sonuçlarının takip edilmesi için `instacart-ingestion-alerts` adlı SNS topic oluşturulmuştur.

Sistem iki temel bildirim üretmektedir:

- **SUCCESS:** Batch'in başarılı şekilde işlendiğini bildirir.
- **ERROR:** İşleme sırasında oluşan hatayı bildirir.

SNS topic'e birden fazla e-posta aboneliği tanımlanabilmektedir. Bildirim alabilmeleri için aboneliklerin onaylanmış (Confirmed) olması gerekmektedir.

Bu bildirimler, sisteme sürekli giriş yapılmadan batch işlemlerinin takip edilmesini kolaylaştırmaktadır.

### 10.4. CloudWatch ile Log ve Performans Takibi

AWS Lambda fonksiyonlarının çalışma kayıtları Amazon CloudWatch üzerinden incelenmektedir.

Özellikle aşağıdaki metrikler izleme ve hata analizi açısından önemlidir:

| Metrik | Açıklama |
|---|---|
| Invocations | Lambda çağrı sayısı |
| Duration | Fonksiyonun çalışma süresi |
| Errors | Hatalı tamamlanan Lambda çağrıları |
| Concurrent Executions | Aynı anda çalışan Lambda sayısı |
| Throttles | Eşzamanlı çalışma sınırı nedeniyle reddedilen çağrılar |

Geliştirme sürecinde CloudWatch logları kullanılarak Analytics Lambda'daki Athena erişim hataları tespit edilmiş ve giderilmiştir.

Ayrıca HTTP 429 hataları incelenerek Lambda concurrency sınırlarının uygulama performansına etkisi değerlendirilmiştir.

### 10.5. IAM ile Erişim Yönetimi

AWS servislerinin birbirleriyle iletişimi **AWS Identity and Access Management (IAM)** üzerinden yönetilmektedir.

Projede ingestion ve analytics fonksiyonları farklı görevler üstlendiği için ayrı IAM execution role'leri kullanılmaktadır.

| Bileşen | Gerekli Erişimler |
|---|---|
| Ingestion Lambda | S3 kaynak dosyalarını okuma, Parquet/commit dosyalarını yazma, DynamoDB durum ve olay işlemleri, SNS bildirimi |
| Analytics Lambda | Athena sorgularını çalıştırma, Glue katalog bilgilerine erişme, gerekli S3 veri ve sorgu çıktılarını okuma/yazma |
| CloudWatch | Lambda loglarının kaydedilmesi |

Erişim izinleri, servislerin yalnızca ihtiyaç duydukları işlemleri gerçekleştirebilmesi amacıyla tanımlanmıştır.

Örneğin Analytics Lambda'nın `processed_v2/` ve `control/commits/` dizinlerini okuyabilmesi için ilgili S3 kaynaklarına `s3:GetObject` izni eklenmiştir.

### 10.6. Karşılaşılan IAM Yetki Problemi

Yeni batch mimarisine geçildikten sonra Analytics Lambda isteklerinde HTTP 500 hatalarıyla karşılaşılmıştır.

CloudWatch logları incelendiğinde Athena sorgularının aşağıdaki nedenle başarısız olduğu görülmüştür:

`PERMISSION_DENIED: s3:GetObject`

Hatanın nedeni, Analytics Lambda execution role'ünün yeni oluşturulan `control/commits/` dosyalarını okumaya yetkili olmamasıydı.

İlgili IAM rolüne gerekli S3 okuma izinleri eklendikten sonra Analytics API istekleri yeniden **HTTP 200 OK** yanıtı vermeye başlamıştır.

Bu durum, veri mimarisi değişikliklerinde IAM politikalarının da yeni kaynaklara uygun şekilde güncellenmesi gerektiğini göstermiştir.

### 10.7. API Erişimi ve Güvenlik Sınırlamaları

Frontend, Analytics Lambda'ya Function URL üzerinden erişmektedir. Tarayıcı isteklerini desteklemek amacıyla CORS yapılandırması uygulanmıştır.

CORS, tarayıcı kaynaklı çapraz origin isteklerini kontrol eder; tek başına bir kimlik doğrulama veya yetkilendirme mekanizması değildir.

Mevcut S3 Static Website Hosting altyapısında HTTPS desteği bulunmadığından, üretim ortamında CloudFront ve uygun erişim kontrolleriyle güvenliğin artırılması değerlendirilebilir.

Ayrıca CloudWatch alarm kuralları, otomatik recovery ve bildirim tesliminin daha güvenilir hâle getirilmesi gelecekteki geliştirme alanları arasındadır.

### 10.8. Genel Değerlendirme

CloudWatch, DynamoDB ve SNS entegrasyonları sayesinde veri işleme süreçleri izlenebilir ve önemli olaylar kayıt altına alınabilir hâle getirilmiştir.

IAM rolleri ise ingestion ve analytics bileşenlerinin AWS kaynaklarına kontrollü erişmesini sağlamaktadır.

Bu altyapı, sistemdeki hataların tespit edilmesini kolaylaştırırken operasyonel güvenilirliğin artırılması için bir temel oluşturmaktadır.

11. **Performans, AWS Maliyetleri ve Sınırlamalar**  
12. **Sonuç ve Gelecek Geliştirmeler**
