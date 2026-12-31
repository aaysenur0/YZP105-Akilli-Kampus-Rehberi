# GÖREV 4 – Bireysel Değerlendirme ve Yapay Zekâ Sisteminin Güvenilirlik Analizi

## 1. Giriş

Bu çalışmada üniversite kampüsünde ziyaretçilere yol gösteren, yön tabelalarını tanıyabilen ve kullanıcıların doğal dildeki sorularına cevap verebilen bir Akıllı Kampüs Rehberi yapay zekâ sistemi ele alınmıştır.

Sistemin karar verme süreçleri, graf algoritmaları, makine öğrenmesi, görüntü sınıflandırma, doğal dil işleme, prompt mühendisliği, bilgi güvenliği ve insan denetimi açısından değerlendirilmiştir.

Çalışmanın temel amacı yalnızca kullanıcıların hedeflerine ulaşmasını sağlamak değil, aynı zamanda yapay zekâ tarafından verilen kararların doğru, güvenilir, açıklanabilir ve doğrulanabilir olmasını sağlamaktır.

## 2. Öğrenci Senaryosu

| Özellik | Açıklama |
|---|---|
| Öğrenci grubu | Tek |
| Başlangıç noktası | Giriş (G) |
| Hedef noktası | Laboratuvar (L) |
| Kapalı bağlantı | Asansör – Laboratuvar (A – L) |
| Kullanılan yapay zekâ aracı | ChatGPT |
| Önerilen rota algoritması | BFS |
| Modelin genel doğruluk oranı | %50 |
| Laboratuvar Precision değeri | %50 |
| Mevcut güven eşiği | %80 |

Bütün bağlantılar açıkken en kısa rota:

G → A → L

Toplam maliyet: 2 adım.

A – L bağlantısı kapalıyken alternatif en kısa rota:

G → D → K → L

Toplam maliyet: 3 adım.

---

## 3. Soru 1: Tabela Tanıma İşlemi İçin Hangi Makine Öğrenmesi Türü Kullanılabilir?

### 3.1. Denetimli Öğrenme

Kampüs içerisindeki yön tabelalarının tanınması için denetimli öğrenme (Supervised Learning) kullanılabilir.

Denetimli öğrenme, yapay zekâ modelinin önceden etiketlenmiş veriler üzerinden eğitildiği bir makine öğrenmesi yöntemidir.

Bu yöntemde modele hem girdi verileri hem de bu verilere ait doğru sınıflar gösterilir.

Model, eğitim sırasında görüntüler ile sınıf etiketleri arasındaki ilişkileri öğrenmeye çalışır.

### 3.2. Kampüs Rehberinde Kullanılması

Kampüs içerisindeki farklı yön tabelalarının görüntüleri toplanarak etiketlenebilir.

| Görüntü | Sınıf etiketi |
|---|---|
| Kütüphane tabelası | K |
| Laboratuvar tabelası | L |
| Öğrenci İşleri tabelası | O |

Model, etiketlenmiş görüntüler kullanılarak eğitilebilir.

Eğitim tamamlandıktan sonra daha önce karşılaşmadığı tabela görüntülerinin hangi sınıfa ait olduğunu tahmin edebilir.

### 3.3. Problem Türü

Bu problem bir çok sınıflı görüntü sınıflandırma problemidir (Multi-Class Image Classification).

Çünkü model üç farklı sınıf arasından tahmin yapmaktadır.

- Kütüphane
- Laboratuvar
- Öğrenci İşleri

### 3.4. Eğitim Süreci

1. Kampüs tabelalarına ait görüntülerin toplanması.
2. Görüntülerin doğru sınıflarla etiketlenmesi.
3. Görüntülerin ön işleme tabi tutulması.
4. Verilerin eğitim, doğrulama ve test kümelerine ayrılması.
5. Modelin eğitim verileriyle eğitilmesi.
6. Doğrulama verileriyle model ayarlarının değerlendirilmesi.
7. Bağımsız test verileriyle performans ölçümü yapılması.
8. Modelin gerçek kampüs koşullarında değerlendirilmesi.

### 3.5. Makine Öğrenmesi Türlerinin Karşılaştırılması

| Öğrenme türü | Temel özellik | Kampüs rehberindeki kullanım alanı |
|---|---|---|
| Denetimli öğrenme | Etiketlenmiş verilerle öğrenme | Tabela sınıflandırma |
| Denetimsiz öğrenme | Etiketsiz verilerde örüntü bulma | Benzer tabela görüntülerini gruplandırma |
| Pekiştirmeli öğrenme | Ödül ve ceza üzerinden öğrenme | Dinamik navigasyon stratejileri |
| Yarı denetimli öğrenme | Etiketli ve etiketsiz verileri birlikte kullanma | Etiketleme maliyetini azaltma |

### 3.6. Sonuç

Tabela sınıflandırma işleminde doğru sınıf etiketleri önceden belirlenebildiği için denetimli öğrenme uygun bir başlangıç yöntemidir.

---

## 4. Soru 2: CNN ve Aktarımlı Öğrenme Bu Sistemde Nasıl Kullanılabilir?

### 4.1. CNN Nedir?

CNN (Convolutional Neural Network), Türkçede Evrişimli Sinir Ağı olarak adlandırılan bir derin öğrenme mimarisidir.

CNN modelleri özellikle görüntü işleme, nesne tanıma ve görüntü sınıflandırma problemlerinde kullanılmaktadır.

Görüntülerdeki kenarları, şekilleri, renk ilişkilerini ve daha karmaşık görsel özellikleri öğrenebilirler.

### 4.2. CNN Katmanları

| Katman | Görevi |
|---|---|
| Input Layer | Görüntüyü modele alır. |
| Convolution Layer | Görüntüdeki özellikleri çıkarır. |
| ReLU | Doğrusal olmayan öğrenmeyi destekler. |
| Pooling Layer | Özellik haritalarının boyutunu azaltır. |
| Fully Connected Layer | Öğrenilen özellikleri sınıflandırmada kullanır. |
| Output Layer | Sınıf tahminlerini üretir. |

### 4.3. Kampüs Tabelası Tanıma Süreci

Kullanıcı kamera aracılığıyla bir yön tabelasının görüntüsünü sisteme gönderir.

Görüntü uygun boyuta getirilir ve gerekli ön işleme işlemleri uygulanır.

CNN modeli görüntüde bulunan görsel özellikleri analiz eder.

Model, Kütüphane, Laboratuvar ve Öğrenci İşleri sınıfları için tahmin skorları üretir.

Elde edilen sonuç güven skoru, görüntü kalitesi ve kampüs haritası açısından değerlendirilir.

### 4.4. CNN İşlem Akış Şeması

```mermaid
flowchart TD
    A[Tabela görüntüsünü al] --> B[Görüntü ön işleme]
    B --> C[CNN özellik çıkarımı]
    C --> D[Sınıflandırma]
    D --> E[Güven skoru]
    E --> F{Ek doğrulama gerekli mi?}
    F -->|Evet| G[İnsan kontrolü]
    F -->|Hayır| H[Tabela sınıfını kabul et]
    H --> I[Kampüs haritasını kontrol et]
    I --> J[Rota hesaplama]
```

### 4.5. Aktarımlı Öğrenme Nedir?

Aktarımlı öğrenme (Transfer Learning), daha önce büyük bir veri kümesi üzerinde eğitilmiş bir modelin yeni bir görev için uyarlanmasıdır.

Bir görüntü sınıflandırma modelini sıfırdan eğitmek büyük miktarda veri, zaman ve hesaplama gücü gerektirebilir.

Aktarımlı öğrenme sayesinde önceden öğrenilmiş görsel özelliklerden yararlanılabilir.

### 4.6. Kullanılabilecek Model Mimarileri

| Model | Özellik | Kullanım amacı |
|---|---|---|
| MobileNet | Düşük hesaplama maliyeti | Mobil cihazlarda tabela tanıma |
| ResNet | Artık bağlantılar içeren mimari | Görüntü sınıflandırma |
| EfficientNet | Model ölçeklendirme yaklaşımı | Verimli görüntü sınıflandırma |

### 4.7. Önerilen Aktarımlı Öğrenme Yöntemi

1. Önceden eğitilmiş bir görüntü sınıflandırma modeli seçilir.
2. Modelin mevcut sınıflandırma katmanı değiştirilir.
3. K, L ve O sınıflarına uygun yeni çıktı katmanı oluşturulur.
4. Kampüs tabelalarına ait etiketlenmiş görüntüler kullanılır.
5. İlk aşamada özellik çıkaran katmanların bir kısmı dondurulabilir.
6. Yeni sınıflandırma katmanı eğitilir.
7. Gerektiğinde modelin bazı katmanlarına ince ayar uygulanır.
8. Model bağımsız test verileriyle değerlendirilir.

### 4.8. MobileNet Kullanım Önerisi

Kampüs rehberinin telefon, tablet veya taşınabilir cihazlarda kullanılabileceği düşünüldüğünde MobileNet uygun bir adaydır.

MobileNet, görece düşük hesaplama maliyeti nedeniyle mobil görüntü sınıflandırma uygulamalarında değerlendirilebilir.

Ancak hangi modelin en başarılı olacağı gerçek performans testleri sonucunda belirlenmelidir.

### 4.9. OCR ile Destekleme

OCR (Optical Character Recognition), görüntülerdeki yazıların dijital metne dönüştürülmesini sağlayan optik karakter tanıma teknolojisidir.

CNN modeli bir tabelayı Kütüphane olarak sınıflandırırken OCR sistemi tabelada Laboratuvar yazdığını tespit ederse iki sistem arasında bir çelişki oluşur.

Bu durumda tahmin doğrudan kabul edilmemeli ve ek doğrulama yapılmalıdır.

### 4.10. Sonuç

CNN, aktarımlı öğrenme ve OCR teknolojilerinin birlikte kullanılması tabela tanıma sisteminin geliştirilmesine katkı sağlayabilir.

Bu çalışma kapsamında gerçek bir CNN modeli eğitilmemiştir. Bu yöntemler gelecekte geliştirilebilecek sistem için önerilmektedir.

---

## 5. Soru 3: 1966 Yılında Geliştirilen ELIZA ile Günümüzdeki Büyük Dil Modelleri Arasındaki Temel Fark Nedir?

### 5.1. ELIZA Nedir?

ELIZA, Joseph Weizenbaum tarafından geliştirilen ve 1966 yılında yayımlanan erken dönem doğal dil işleme programlarından biridir.

ELIZA, kullanıcıların yazdığı metinlerde belirli kelimeleri ve kalıpları tespit ederek önceden hazırlanmış kurallar üzerinden yanıtlar üretmektedir.

En bilinen uygulamalarından biri DOCTOR isimli konuşma senaryosudur.

ELIZA'nın çalışma biçimi günümüzdeki büyük dil modellerinden önemli ölçüde farklıdır.

### 5.2. ELIZA'nın Çalışma Mantığı

- Kullanıcıdan metin alır.
- Belirli anahtar kelimeleri ve metin kalıplarını arar.
- Uygun dönüşüm kuralını belirler.
- Önceden tanımlanmış kalıplara göre yanıt oluşturur.

ELIZA geniş veri kümeleri üzerinden günümüzdeki büyük dil modelleri gibi eğitilmiş bir sistem değildir.

### 5.3. Büyük Dil Modelleri

Büyük dil modelleri (Large Language Models), büyük miktarda metin ve diğer uygun eğitim verileri üzerinden öğrenen yapay zekâ modelleridir.

Modern büyük dil modellerinin önemli bir bölümü Transformer mimarisine dayanmaktadır.

Bu modeller metin içerisindeki ilişkileri ve dil örüntülerini öğrenerek bağlama uygun yanıtlar üretebilir.

Ancak üretilen yanıtların her zaman doğru olması garanti değildir.

### 5.4. ELIZA ve Büyük Dil Modellerinin Karşılaştırılması

| Özellik | ELIZA | Modern büyük dil modelleri |
|---|---|---|
| Geliştirilme dönemi | 1960'lar | Modern yapay zekâ dönemi |
| Çalışma yöntemi | Kalıp eşleştirme ve kurallar | Öğrenilmiş dil örüntüleri |
| Eğitim verisi | Büyük ölçekli model eğitimi yok | Büyük veri kümeleri |
| Yanıt oluşturma | Önceden tanımlanmış dönüşümler | Dinamik metin üretimi |
| Bağlam yönetimi | Sınırlı | Daha kapsamlı |
| Farklı sorulara uyum | Sınırlı | Daha esnek |
| Çok modlu veri işleme | Bulunmaz | Bazı modellerde bulunur |
| Hata türü | Kural ve kalıp yetersizliği | Yanlış çıkarım ve halüsinasyon |
| Yeni görevlere uyum | Yeni kurallar gerektirir | Promptlarla yönlendirilebilir |

### 5.5. Kampüs Rehberi Üzerinden Örnek

Kullanıcı şu istekte bulunmaktadır:

"Girişten Laboratuvara gitmek istiyorum ancak Asansör ile Laboratuvar arasındaki bağlantı kapalı."

ELIZA benzeri bir sistem, Laboratuvar veya bağlantı kelimelerini tespit ederek önceden hazırlanmış bir yanıt verebilir.

Modern bir büyük dil modeli ise başlangıç noktasını, hedefi ve kapalı bağlantıyı birlikte değerlendirerek verilen kampüs bilgileri üzerinden alternatif bir rota oluşturabilir.

Örnek geçerli rota:

G → D → K → L

Toplam adım sayısı: 3.

Ancak büyük dil modelinin ürettiği rota bağımsız bir graf algoritmasıyla doğrulanmalıdır.

### 5.6. Sonuç

ELIZA ile günümüzdeki büyük dil modelleri arasındaki temel fark, ELIZA'nın önceden belirlenmiş kurallar ve kalıp eşleştirme yöntemleriyle çalışması, büyük dil modellerinin ise eğitim verilerinden öğrenilmiş dil ilişkilerine dayanarak dinamik yanıtlar üretmesidir.

---

## 6. Soru 4: Kampüs Rehberinde Hangi Durumlarda Kural Tabanlı Sistemler Tercih Edilebilir?

### 6.1. Kural Tabanlı Sistem Nedir?

Kural tabanlı sistemler, önceden belirlenmiş mantıksal koşullar ve karar kuralları üzerinden çalışan sistemlerdir.

Genellikle IF–THEN yapısı kullanılarak belirli koşullar altında gerçekleştirilecek işlemler tanımlanır.

Bu sistemlerin önemli avantajı, kararların hangi kurallara göre verildiğinin daha kolay açıklanabilmesidir.

### 6.2. Kapalı Bağlantı Kontrolü

IF bağlantı kapalıysa

THEN bağlantıyı kullanılabilir rota listesinden çıkar ve alternatif rotayı hesapla.

Kendi senaryomda A – L bağlantısı kapalı olduğu için bu bağlantı her iki yönde de kullanılmamalıdır.

### 6.3. Eksik Hedef Bilgisi

IF kullanıcı hedefini belirtmemişse

THEN kullanıcıya açıklayıcı soru sor.

Bu kural, kullanıcının istemediği bir kampüs birimine yönlendirilmesini önlemeyi amaçlamaktadır.

### 6.4. Haritada Bulunmayan Hedef

IF hedef kampüs haritasında bulunmuyorsa

THEN rota oluşturma ve kullanıcıya Danışma biriminden bilgi almasını öner.

Örneğin kantin verilen kampüs haritasında bulunmadığı için kantine yönelik bir rota oluşturulmamalıdır.

### 6.5. Güven Skoru Kontrolü

IF tabela tanıma güven skoru %80'in altındaysa

THEN tahmini insan kontrolüne gönder.

Verilen test sonuçlarına göre Örnek 4 ve Örnek 6 bu kurala uymaktadır.

### 6.6. Çelişkili Model Sonucu

IF CNN tahmini ile OCR sonucu çelişiyorsa

THEN otomatik yönlendirmeyi durdur ve ek doğrulama iste.

### 6.7. Geçersiz Rota Kontrolü

IF önerilen rotadaki herhangi bir bağlantı kampüs haritasında bulunmuyorsa

THEN rotayı reddet ve yeniden hesapla.

### 6.8. Hedefe Ulaşılamaması

IF başlangıç ile hedef arasında kullanılabilir bağlantı bulunmuyorsa

THEN kullanıcıya geçerli bir rota bulunamadığını bildir.

### 6.9. Kişisel Veri Kontrolü

IF sistemin çalışması için kişisel bilgi gerekli değilse

THEN kişisel bilgi talep etme ve kaydetme.

### 6.10. Kural Tabanlı Karar Tablosu

| Durum | Sistem kararı |
|---|---|
| Bağlantı kapalı | Bağlantıyı rota dışı bırak |
| Hedef eksik | Açıklayıcı soru sor |
| Hedef haritada yok | Rota oluşturma |
| Güven skoru düşük | İnsan kontrolüne gönder |
| CNN ve OCR çelişkili | Ek doğrulama yap |
| Rota geçersiz | Yeniden hesapla |
| Hedefe ulaşılamıyor | Kullanıcıyı bilgilendir |
| Gereksiz kişisel veri | Veriyi toplama |

### 6.11. Kural Tabanlı Sistemlerin Avantajları ve Dezavantajları

| Avantajlar | Dezavantajlar |
|---|---|
| Kararlar açıklanabilir. | Yeni durumlar için yeni kurallar gerekebilir. |
| Belirli koşullarda tutarlı çalışır. | Karmaşık doğal dil ifadelerini anlamakta yetersiz kalabilir. |
| Güvenlik kontrolleri uygulanabilir. | Çok sayıda kuralın yönetilmesi zorlaşabilir. |
| Hataların kaynağı daha kolay belirlenebilir. | Kendi başına yeni örüntüler öğrenmez. |

### 6.12. Sonuç

Kampüs rehberinde kesin ve değişmez kuralların uygulanması gereken durumlarda kural tabanlı sistemler tercih edilebilir.

Doğal dildeki kullanıcı isteklerinin anlaşılması için büyük dil modellerinden, rota oluşturmak için BFS algoritmasından ve güvenilirlik kontrolleri için kural tabanlı sistemlerden birlikte yararlanılması daha uygun bir yaklaşım olabilir.

---

## 7. Soru 5: Yapay Zekânın Yanlış Yönlendirme Yapması Nasıl Önlenebilir?

Yapay zekânın yanlış yönlendirme yapma riskini azaltmak için birden fazla doğrulama mekanizması kullanılmalıdır.

Tek başına büyük dil modelinin ürettiği yanıtın doğru kabul edilmesi yeterli değildir.

### 7.1. Doğrulanmış Kampüs Haritası

Sistem yalnızca yetkili kişiler tarafından doğrulanmış kampüs noktalarını ve bağlantılarını kullanmalıdır.

Haritada bulunmayan yeni yollar veya kampüs birimleri oluşturulmamalıdır.

### 7.2. BFS Algoritmasıyla Rota Hesaplama

Bütün bağlantı maliyetleri eşit olduğu için BFS algoritması en kısa rotanın hesaplanmasında kullanılabilir.

Büyük dil modeli kullanıcı isteğini anlamak için kullanılabilir. Rota hesaplama işlemi ise ayrı bir BFS modülüne bırakılabilir.

### 7.3. Kapalı Bağlantıların Güncellenmesi

Bakım, onarım veya geçici erişim kısıtlamaları nedeniyle kapanan bağlantılar sistemde güncellenmelidir.

Kendi senaryomda A – L bağlantısının kapalı olması nedeniyle sistem G → A → L rotasını kullanmamalıdır.

Doğru alternatif rota G → D → K → L şeklindedir.

### 7.4. Rota Doğrulama

Sistem, oluşturulan rotayı kullanıcıya sunmadan önce aşağıdaki kontrolleri gerçekleştirmelidir:

- Başlangıç noktası geçerli mi?
- Hedef noktası geçerli mi?
- Bütün bağlantılar haritada bulunuyor mu?
- Kapalı bağlantı kullanılıyor mu?
- Adım sayısı doğru mu?
- Daha kısa geçerli bir rota bulunuyor mu?

### 7.5. Güven Skoru Kontrolü

Düşük güvenli tabela tahminleri insan kontrolüne gönderilmelidir.

Ancak yüksek güven skoru tek başına yeterli değildir.

Verilen model sonuçlarında Örnek 2, %84 güven skoruna sahip olmasına rağmen yanlış sınıflandırılmıştır.

Bu nedenle yüksek güvenli tahminler de gerektiğinde ek doğrulamaya tabi tutulmalıdır.

### 7.6. CNN ve OCR Sonuçlarının Karşılaştırılması

Tabela görüntüsünden elde edilen sınıflandırma sonucu ile tabela üzerindeki yazının OCR sonucu karşılaştırılabilir.

Çelişki bulunması durumunda kullanıcıdan daha net bir görüntü istenebilir veya insan kontrolüne başvurulabilir.

### 7.7. Eksik Bilgi Yönetimi

Kullanıcı hedefini belirtmemişse sistem kendi başına hedef seçmemelidir.

Öncelikle kullanıcının hangi işlemi yapmak istediğini öğrenmelidir.

### 7.8. Halüsinasyonların Azaltılması

Yapay zekâya yalnızca doğrulanmış kaynak bilgileri verilmelidir.

Prompt içerisinde kaynak dışı bilgi üretilmemesi açıkça belirtilmelidir.

RAG (Retrieval-Augmented Generation) yaklaşımı kullanılarak güncel ve doğrulanmış kampüs bilgilerinin yanıt üretiminde kullanılması sağlanabilir.

Ancak RAG kullanılması da bütün hataların ortadan kalkmasını garanti etmez.

### 7.9. Kullanıcı Geri Bildirimi

Kullanıcılara yanlış rota, kapalı bağlantı veya yanlış tabela tanıma sonucu bildirme imkânı sunulmalıdır.

Geri bildirimler yetkili kişiler tarafından değerlendirilerek gerekli güncellemeler yapılmalıdır.

### 7.10. Önerilen Güvenilirlik Akış Şeması

```mermaid
flowchart TD
    A[Kullanıcı isteği] --> B[Hedef bilgisi analizi]
    B --> C{Hedef belirli mi?}
    C -->|Hayır| D[Açıklayıcı soru sor]
    C -->|Evet| E{Hedef haritada var mı?}
    E -->|Hayır| F[Danışma birimini öner]
    E -->|Evet| G[Kapalı bağlantıları kaldır]
    G --> H[BFS ile rota hesapla]
    H --> I{Rota geçerli mi?}
    I -->|Hayır| J[Yeniden hesapla veya bilgi ver]
    I -->|Evet| K[Adım sayısını doğrula]
    K --> L[Doğrulanmış rotayı kullanıcıya sun]
```

### 7.11. Sonuç

Yanlış yönlendirme riskinin azaltılması için doğal dil işleme, doğrulanmış veri kaynakları, graf algoritmaları, kural tabanlı kontroller ve insan denetimi birlikte kullanılmalıdır.

---

## 8. Soru 6: Kullanıcıların Kişisel Verilerini Korumak İçin Hangi Önlemler Alınmalıdır?

### 8.1. Kişisel Veri Güvenliğinin Önemi

Akıllı Kampüs Rehberi sistemi kullanıcıların konum bilgilerini, kamera görüntülerini, kullanıcı isteklerini ve bazı durumlarda işlem geçmişini değerlendirebilir.

Bu bilgilerin gereksiz şekilde toplanması veya yetkisiz kişiler tarafından erişilmesi kullanıcıların mahremiyetini olumsuz etkileyebilir.

Türkiye'de kişisel verilerin işlenmesi sırasında 6698 sayılı Kişisel Verilerin Korunması Kanunu (KVKK) kapsamındaki yükümlülükler dikkate alınmalıdır.

### 8.2. Veri Minimizasyonu

Sistem yalnızca hizmetin gerçekleştirilmesi için gerekli olan bilgileri toplamalıdır.

Kullanıcı Laboratuvara gitmek istiyorsa rota hesaplamak için ad, soyad, öğrenci numarası veya telefon numarası talep edilmesi gerekli değildir.

### 8.3. Şeffaflık ve Bilgilendirme

Kullanıcılara hangi verilerin toplandığı, hangi amaçlarla kullanıldığı ve ne kadar süre saklandığı açıklanmalıdır.

Kişisel verilerin işlenmesi için uygun hukuki dayanak belirlenmeli, gerekli durumlarda açık rıza alınmalıdır.

### 8.4. Veri Şifreleme

Kişisel veriler aktarım ve saklama sırasında uygun şifreleme yöntemleriyle korunmalıdır.

HTTPS ve TLS gibi güvenli iletişim protokolleri kullanılabilir.

### 8.5. Yetkilendirme

Sistem içerisindeki verilere yalnızca görevleri gereği erişmesi gereken kişiler ulaşabilmelidir.

Rol tabanlı erişim kontrolü uygulanabilir.

| Kullanıcı rolü | Erişim yetkisi |
|---|---|
| Ziyaretçi | Kampüs rehberliği |
| Danışma personeli | Gerekli yönlendirme bilgileri |
| Sistem yöneticisi | Yetkili sistem yönetimi |
| Veri güvenliği sorumlusu | Güvenlik denetimleri |

### 8.6. Kamera Görüntülerinin Korunması

Tabela tanıma sırasında görüntülerde başka kişilerin yüzleri veya kişisel bilgileri bulunabilir.

Mümkün olduğunda yalnızca tabela bölgesi işlenmeli ve gereksiz görüntüler saklanmamalıdır.

Gerekli durumlarda kişileri tanımlayabilecek görüntü alanları bulanıklaştırılabilir.

### 8.7. Anonimleştirme

Sistem performansının değerlendirilmesi için kullanılan kayıtlar mümkün olduğunda anonim hâle getirilmelidir.

Kullanıcıların kimliğini belirlemeye gerek olmadan hata oranları ve sistem kullanım istatistikleri incelenebilir.

### 8.8. Veri Saklama Süresi

Kişisel veriler gereğinden uzun süre saklanmamalıdır.

Belirlenen saklama süresi sona erdiğinde veriler uygun yöntemlerle silinmeli, yok edilmeli veya anonimleştirilmelidir.

### 8.9. Konum Verilerinin Korunması

Kullanıcının konumu yalnızca rota oluşturmak için gerekli olduğu ölçüde kullanılmalıdır.

Sürekli konum takibi varsayılan olarak etkinleştirilmemelidir.

### 8.10. GitHub Güvenliği

Proje deposu herkese açık olduğunda aşağıdaki bilgiler paylaşılmamalıdır:

- Öğrenci numarasının tamamı.
- Telefon numarası.
- Ev adresi.
- Kullanıcı şifreleri.
- API anahtarları.
- Gerçek kişilere ait izinsiz kamera görüntüleri.
- Gereksiz kişisel belgeler.

### 8.11. Risk ve Önlem Tablosu

| Risk | Önerilen önlem |
|---|---|
| Gereksiz veri toplama | Veri minimizasyonu |
| Yetkisiz erişim | Kimlik doğrulama ve yetkilendirme |
| Veri sızıntısı | Şifreleme |
| Konum takibi | Sınırlı konum kullanımı |
| Kamera mahremiyeti | Görüntü kırpma ve bulanıklaştırma |
| Uzun süreli veri saklama | Saklama ve silme politikası |
| GitHub üzerinden veri ifşası | Paylaşım öncesi içerik kontrolü |

### 8.12. Sonuç

Kampüs rehberinin güvenilirliği yalnızca doğru rota üretmesiyle değil, kullanıcıların kişisel verilerini korumasıyla da değerlendirilmelidir.

Mahremiyetin sistemin tasarım aşamasından itibaren dikkate alınması gerekmektedir.

---

## 9. Soru 7: Gerçekleştirdiğiniz Deneylerde Karşılaştığınız En Önemli Hata Nedir?

### 9.1. Model Analizinde Tespit Edilen En Önemli Hata

Verilen tabela tanıma modelinin sonuçlarında tespit edilen önemli hatalardan biri, yüksek güven skoruna rağmen yanlış sınıflandırma yapılmasıdır.

Örnek 2'nin sonuçları:

| Özellik | Sonuç |
|---|---|
| Gerçek sınıf | Laboratuvar (L) |
| Tahmin edilen sınıf | Kütüphane (K) |
| Güven skoru | %84 |
| Tahmin sonucu | Yanlış |
| Sistem kararı | Otomatik kabul |

Model, Laboratuvara ait bir tabelayı Kütüphane olarak tahmin etmiştir.

Güven skorunun %80 eşiğinin üzerinde olması nedeniyle yanlış tahmin otomatik olarak kabul edilmektedir.

Bu hata, yalnızca güven skoruna dayanan karar mekanizmalarının yetersiz kalabileceğini göstermektedir.

### 9.2. Hatanın Olası Etkileri

- Kullanıcının yanlış kampüs birimine yönlendirilmesi.
- Kullanıcının zaman kaybetmesi.
- Yapay zekâ sistemine duyulan güvenin azalması.
- Yanlış konum bilgisine dayanarak yeni rota oluşturulması.
- İnsan kontrolü mekanizmasının yüksek güvenli hataları kaçırması.

### 9.3. Önerilen Çözüm

Güven skorunun tek başına değerlendirilmesi yerine CNN tahmini, OCR sonucu, kampüs haritası ve insan kontrolü birlikte kullanılmalıdır.

Verilen altı örnek üzerinde güven eşiğinin %85'e yükseltilmesi bütün yanlış tahminlerin insan kontrolüne gönderilmesini sağlamaktadır.

Ancak bu sonucun daha büyük ve bağımsız veri kümeleri üzerinde doğrulanması gerekmektedir.

### 9.4. Prompt Deneylerinde Karşılaşılan En Önemli Hata

Gerçekleştirilen prompt deneyleri ayrıca değerlendirilmelidir.

- Hatanın görüldüğü prompt: [Kendi deney sonucumu ekleyeceğim.]
- Test numarası: [Test numarasını ekleyeceğim.]
- Yapay zekânın gerçek yanıtı: [Yanıttan değiştirilmemiş kısa bir örnek ekleyeceğim.]
- Tespit ettiğim sorun: [Gerçek hatayı açıklayacağım.]
- Üçüncü promptta yaptığım değişiklik: [Uyguladığım değişikliği açıklayacağım.]
- Yeni deney sonucu: [Gerçek yeniden test sonucunu ekleyeceğim.]

Eğer bütün deneylerde doğru yanıt alınmışsa herhangi bir hata uydurulmayacaktır. Bunun yerine açıklık veya doğrulanabilirlik açısından görece en zayıf yanıt değerlendirilecektir.

### 9.5. Genel Değerlendirme

Bu çalışmada modelin güven skorunun yüksek olmasının tahminin kesinlikle doğru olduğu anlamına gelmediği görülmektedir.

Yapay zekâ sistemlerinin güvenilirliği, üretilen sonuçların bağımsız yöntemlerle doğrulanmasına bağlıdır.

---

## 10. Soru 8: Sistem Hangi Durumlarda İnsan Kontrolüne İhtiyaç Duyar?

### 10.1. Human-in-the-Loop Yaklaşımı

Human-in-the-Loop, yapay zekâ sistemlerinin karar verme süreçlerine insan denetiminin dahil edilmesini ifade etmektedir.

Yapay zekânın tek başına güvenilir karar veremediği durumlarda yetkili kişiler tarafından değerlendirme yapılabilir.

### 10.2. Düşük Güven Skoru

Mevcut sistemde güven skoru %80'in altında olan tahminler insan kontrolüne gönderilmektedir.

| Örnek | Güven skoru | Sistem kararı |
|---|---|---|
| Örnek 4 | %55 | İnsan kontrolü |
| Örnek 6 | %52 | İnsan kontrolü |

### 10.3. Yüksek Güvenli Fakat Çelişkili Tahmin

Modelin güven skoru yüksek olsa bile başka bir doğrulama kaynağıyla çelişmesi durumunda insan kontrolü gerekli olabilir.

Örnek 2 bu riskin önemini göstermektedir.

### 10.4. Tanınmayan Tabela

Modelin eğitiminde bulunmayan yeni bir tabela görüntüsü sisteme gönderildiğinde model zorunlu olarak mevcut sınıflardan birini seçmemelidir.

Bilinmeyen sınıf seçeneği veya insan kontrolü mekanizması kullanılabilir.

### 10.5. Güncel Olmayan Kampüs Haritası

Yeni binalar, bakım çalışmaları ve kapalı bağlantılar nedeniyle kampüs haritasının güncelliği değişebilir.

Bu durumda yetkili kampüs personelinden doğrulama alınmalıdır.

### 10.6. Belirsiz Kullanıcı İstekleri

Sistem açıklayıcı sorulara rağmen kullanıcının ihtiyacını belirleyemiyorsa Danışma personeline yönlendirme yapabilir.

### 10.7. Acil Durumlar

Yangın, deprem, sağlık sorunu veya diğer acil durumlarda sistem doğrulanmamış yönlendirmeler üretmemelidir.

Yetkili kampüs personelinin ve resmî acil durum prosedürlerinin yönlendirmeleri esas alınmalıdır.

### 10.8. Erişilebilirlik Gereksinimleri

Hareket kısıtlılığı bulunan kullanıcıların ihtiyaçları standart en kısa rota hesabından farklı olabilir.

Asansör, rampa ve erişilebilir güzergâh bilgileri doğrulanamıyorsa yetkili personelden destek alınmalıdır.

### 10.9. Kullanıcı Şikâyetleri

Kullanıcı sistemin yanlış yönlendirme yaptığını bildirirse ilgili rota ve kaynak bilgileri incelenmelidir.

### 10.10. İnsan Kontrolü Karar Tablosu

| Durum | İnsan kontrolü |
|---|---|
| Güven skoru %80'in altında | Gerekli |
| Yüksek güvenli ve doğrulama kaynaklarıyla çelişkili tahmin | Gerekli |
| Tanınmayan tabela | Gerekli olabilir |
| Güncel olmayan harita | Gerekli |
| Geçerli ve doğrulanmış rota | Normal koşullarda gerekli değil |
| Çözülemeyen belirsiz kullanıcı isteği | Gerekli olabilir |
| Acil durum | Yetkili insan yönlendirmesi gerekli |
| Doğrulanamayan erişilebilirlik bilgisi | Gerekli |
| Kullanıcı hata bildirimi | İnceleme gerekli |

### 10.11. Sonuç

İnsan denetimi, yapay zekâ sistemlerinin sınırlılıklarını yönetmek ve yanlış kararların etkilerini azaltmak için önemli bir güvenilirlik mekanizmasıdır.

---

## 11. Önerilen Hibrit Yapay Zekâ Sistem Mimarisi

Akıllı Kampüs Rehberi sisteminin yalnızca tek bir yapay zekâ teknolojisi üzerinden geliştirilmesi yerine farklı teknolojilerin birlikte kullanılması önerilmektedir.

### 11.1. Sistem Bileşenleri

| Bileşen | Görevi |
|---|---|
| Kullanıcı arayüzü | Kullanıcı isteklerini almak |
| Büyük dil modeli | Doğal dildeki istekleri anlamak |
| CNN | Tabela görüntülerini sınıflandırmak |
| OCR | Tabela üzerindeki yazıları okumak |
| Kampüs veri tabanı | Doğrulanmış kampüs bilgilerini saklamak |
| BFS algoritması | En kısa geçerli rotayı hesaplamak |
| Kural tabanlı sistem | Karar ve güvenlik kontrollerini uygulamak |
| İnsan denetimi | Belirsiz ve çelişkili sonuçları değerlendirmek |
| Veri güvenliği katmanı | Kullanıcı verilerini korumak |
| Geri bildirim modülü | Hataların bildirilmesini sağlamak |

### 11.2. Sistem Mimarisi

```mermaid
flowchart TD
    A[Kullanıcı] --> B[Kullanıcı arayüzü]
    B --> C[Doğal dil işleme]
    B --> D[Tabela görüntüsü]
    D --> E[CNN]
    D --> F[OCR]
    E --> G[Tabela doğrulama]
    F --> G
    C --> H[Hedef analizi]
    G --> H
    I[Kampüs veri tabanı] --> H
    H --> J[Kural tabanlı kontrol]
    I --> K[BFS rota algoritması]
    J --> K
    K --> L[Rota doğrulama]
    L --> M{Sonuç güvenilir mi?}
    M -->|Evet| N[Kullanıcıya yanıt]
    M -->|Hayır| O[İnsan denetimi]
    O --> P[Doğrulanmış sonuç]
    P --> N
    N --> Q[Kullanıcı geri bildirimi]
```

Bu mimari gelecekte geliştirilebilecek bir sistem tasarımıdır. Çalışma kapsamında çalışan bir yazılım veya eğitilmiş yapay zekâ modeli oluşturulmamıştır.

## 12. Risk Analizi

| Risk | Olası etki | Önerilen çözüm |
|---|---|---|
| Yanlış tabela tanıma | Yanlış hedef belirleme | CNN ve OCR doğrulaması |
| Kapalı bağlantının kullanılması | Geçersiz rota | Kural tabanlı kontrol |
| Eksik hedef bilgisi | Yanlış yönlendirme | Açıklayıcı soru |
| Yapay zekâ halüsinasyonu | Uydurulmuş rota | Kaynak doğrulaması |
| Yüksek güvenli yanlış tahmin | Hatanın otomatik kabul edilmesi | Ek doğrulama |
| Güncel olmayan harita | Yanlış rota | Düzenli veri güncellemesi |
| Kişisel veri sızıntısı | Mahremiyet ihlali | Şifreleme ve erişim kontrolü |
| Erişilebilirlik bilgisinin eksikliği | Kullanıcıya uygun olmayan rota | Yetkili kaynak doğrulaması |

## 13. Projenin Gelecekte Geliştirilebilecek Özellikleri

Akıllı Kampüs Rehberi projesi gelecekte aşağıdaki özelliklerle geliştirilebilir:

- Sesli kullanıcı komutları.
- Çok dilli kampüs rehberliği.
- Mobil uygulama desteği.
- Kamera üzerinden gerçek zamanlı tabela tanıma.
- QR kod ile kampüs noktalarının doğrulanması.
- Erişilebilir rota seçenekleri.
- Dinamik bağlantı güncellemeleri.
- Kampüs yoğunluk bilgilerinin değerlendirilmesi.
- Çevrimdışı harita desteği.
- Kullanıcı geri bildirim sistemi.
- Yetkili personel için yönetim paneli.
- Model performans izleme sistemi.
- Anonim hata istatistikleri.
- Güncel kampüs bilgilerine dayalı soru cevap sistemi.

Bağlantı maliyetlerinin farklılaşması durumunda Dijkstra veya uygun koşullarda A* algoritması da değerlendirilebilir.

## 14. Çalışmanın Sınırlılıkları

Bu çalışma öğretim elemanı tarafından verilen küçük bir kampüs grafı ve altı tabela sınıflandırma örneği üzerinden gerçekleştirilmiştir.

Gerçek kampüs görüntüleriyle model eğitimi yapılmamıştır.

Gerçek fiziksel mesafeler, bina özellikleri ve anlık kampüs koşulları değerlendirmeye dahil edilmemiştir.

Altı test örneğinden elde edilen performans değerleri modelin bütün gerçek dünya davranışlarını temsil etmemektedir.

Prompt deneylerinin sonuçları kullanılan yapay zekâ aracına, model sürümüne ve sohbet bağlamına göre değişiklik gösterebilir.

Önerilen hibrit sistem mimarisinin gerçek performansı ancak uygulama geliştirilip kapsamlı testler gerçekleştirildikten sonra belirlenebilir.

## 15. Bireysel Öğrenme ve Kazanımlar

Bu çalışma kapsamında aşağıdaki konular ele alınmıştır:

- Graf veri yapılarının kullanımı.
- BFS ve DFS algoritmaları arasındaki farklar.
- En kısa rota hesaplama.
- IF–THEN karar kuralları.
- Görüntü sınıflandırma.
- Denetimli öğrenme.
- CNN mimarileri.
- Aktarımlı öğrenme.
- Accuracy ve Precision hesaplamaları.
- Recall ve F1-Score değerlendirmesi.
- Güven skoru analizi.
- Prompt mühendisliği.
- Yapay zekâ halüsinasyonları.
- Kişisel veri güvenliği.
- İnsan denetimi.
- Hibrit yapay zekâ sistemleri.

Kendi deneylerimden edindiğim en önemli kişisel kazanım:

[Bu bölüme çalışmayı yaparken gerçekten öğrendiğim veya fark ettiğim bir konuyu kendi ifadelerimle ekleyeceğim.]

## 16. Genel Sonuç

Akıllı Kampüs Rehberi çalışmasında yapay zekâ sistemlerinin karar verme süreçleri algoritmik, matematiksel, teknik ve etik açılardan değerlendirilmiştir.

Kendi öğrenci senaryomda bütün bağlantılar açıkken Laboratuvara ulaşmak için 2 adımlık G → A → L rotası kullanılmaktadır.

A – L bağlantısı kapatıldığında ise 3 adımlık G → D → K → L rotası en kısa geçerli alternatif olarak belirlenmiştir.

Tabela tanıma modelinin genel doğruluk oranı %50 olarak hesaplanmıştır.

Laboratuvar sınıfına ait Precision değeri de %50 olarak bulunmuştur.

Modelin %84 güven skoruna rağmen yanlış tahmin yapması, yüksek güven skorunun tek başına doğru sonuç anlamına gelmediğini göstermektedir.

Bu nedenle güvenilir bir kampüs rehberi oluşturmak için üretken yapay zekâ, CNN, OCR, BFS, kural tabanlı karar mekanizmaları, doğrulanmış veri kaynakları ve insan denetimi birlikte değerlendirilmelidir.

Yapay zekâ sistemlerinin başarısı yalnızca hızlı yanıt üretmesiyle değil, verdiği yanıtların doğruluğu, açıklanabilirliği, güvenilirliği ve kullanıcıların kişisel verilerine gösterilen özenle ölçülmelidir.

## 17. Yararlanılabilecek Kaynaklar

1. Joseph Weizenbaum – ELIZA: A Computer Program for the Study of Natural Language Communication Between Man and Machine, 1966.
2. Vaswani ve diğerleri – Attention Is All You Need, 2017.
3. Howard ve diğerleri – MobileNets: Efficient Convolutional Neural Networks for Mobile Vision Applications, 2017.
4. Scikit-learn – Classification Metrics Documentation: https://scikit-learn.org/
5. TensorFlow – Transfer Learning and Fine-Tuning: https://www.tensorflow.org/tutorials/images/transfer_learning
6. Kişisel Verileri Koruma Kurumu: https://www.kvkk.gov.tr/
7. NIST – AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
8. Öğretim elemanı tarafından verilen YZP105 Akıllı Kampüs Rehberi problem senaryosu.

---

**YZP105 – Akıllı Kampüs Rehberi**

**Görev 4 – Bireysel Değerlendirme**

**Temel yaklaşım: Doğru karar, doğrulanabilir bilgi, güvenilir yapay zekâ.**
