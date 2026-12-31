# GÖREV 2 – Yapay Zekâ Modelinin Performans ve Güvenilirlik Analizi

## 1. Çalışmanın Amacı

Bu çalışmanın amacı, üniversite kampüsündeki yön tabelalarını tanımak için kullanılan bir yapay zekâ modelinin sınıflandırma performansını matematiksel ve analitik yöntemlerle değerlendirmektir.

Modelin doğru ve yanlış tahminleri belirlenerek genel doğruluk oranı (Accuracy), hedef sınıfa ait kesinlik değeri (Precision), duyarlılık (Recall), F1-Score ve güven skorları analiz edilecektir.

Ayrıca otomatik karar verme mekanizmasının güvenilirliği, insan kontrolüne ihtiyaç duyulan durumlar ve yüksek güven skoruna rağmen gerçekleşen yanlış tahminler değerlendirilecektir.

## 2. Problem Tanımı

Akıllı Kampüs Rehberi sisteminde kullanılan yapay zekâ modeli, kamera aracılığıyla alınan yön tabelası görüntülerini analiz ederek tabelanın hangi kampüs birimine ait olduğunu tahmin etmektedir.

Modelin yaptığı sınıflandırmalar, kullanıcının doğru hedefe yönlendirilmesi açısından önem taşımaktadır.

Yanlış tabela sınıflandırması, kullanıcının yanlış bir kampüs noktasına yönlendirilmesine neden olabilir.

Bu nedenle modelin yalnızca tahmin üretmesi değil, ürettiği tahminlerin doğruluğunun ve güvenilirliğinin de değerlendirilmesi gerekmektedir.

## 3. Öğrenci Senaryosu

| Özellik | Değer |
|---|---|
| Öğrenci grubu | Tek |
| Öğrenci numarasının son rakamı | 7 |
| Hedef sınıf | Laboratuvar (L) |
| Başlangıç noktası | Giriş (G) |
| Kapalı bağlantı | A – L |
| Test örneği sayısı | 6 |
| Güven skoru eşiği | %80 |

## 4. Modelin Girdi ve Çıktıları

### 4.1. Modelin Girdileri

- Kamera aracılığıyla alınan tabela görüntüleri.
- Görüntülerdeki renk, şekil ve yazı özellikleri.
- Ön işleme tabi tutulmuş görüntü verileri.

### 4.2. Modelin Çıktıları

- Tahmin edilen tabela sınıfı.
- Tahmine ait güven skoru.

### 4.3. Sınıflandırma Kategorileri

| Sınıf | Açıklama |
|---|---|
| K | Kütüphane |
| L | Laboratuvar |
| O | Öğrenci İşleri |

Bu problem, üç farklı sınıf içerdiği için çok sınıflı görüntü sınıflandırma problemi olarak değerlendirilmektedir.

## 5. Modelin Test Sonuçları

| Örnek | Gerçek sınıf | Tahmin edilen sınıf | Güven skoru | Sonuç |
|---|---|---|---|---|
| 1 | K | K | %93 | Doğru |
| 2 | L | K | %84 | Yanlış |
| 3 | O | O | %92 | Doğru |
| 4 | K | L | %55 | Yanlış |
| 5 | L | L | %95 | Doğru |
| 6 | O | K | %52 | Yanlış |

## 6. Doğru ve Yanlış Tahminlerin Belirlenmesi

### 6.1. Doğru Tahminler

Örnek 1:

- Gerçek sınıf: Kütüphane
- Tahmin edilen sınıf: Kütüphane
- Güven skoru: %93
- Sonuç: Doğru sınıflandırma

Örnek 3:

- Gerçek sınıf: Öğrenci İşleri
- Tahmin edilen sınıf: Öğrenci İşleri
- Güven skoru: %92
- Sonuç: Doğru sınıflandırma

Örnek 5:

- Gerçek sınıf: Laboratuvar
- Tahmin edilen sınıf: Laboratuvar
- Güven skoru: %95
- Sonuç: Doğru sınıflandırma

Toplam doğru tahmin sayısı: 3

### 6.2. Yanlış Tahminler

Örnek 2:

- Gerçek sınıf: Laboratuvar
- Tahmin edilen sınıf: Kütüphane
- Güven skoru: %84
- Sonuç: Yanlış sınıflandırma

Örnek 4:

- Gerçek sınıf: Kütüphane
- Tahmin edilen sınıf: Laboratuvar
- Güven skoru: %55
- Sonuç: Yanlış sınıflandırma

Örnek 6:

- Gerçek sınıf: Öğrenci İşleri
- Tahmin edilen sınıf: Kütüphane
- Güven skoru: %52
- Sonuç: Yanlış sınıflandırma

Toplam yanlış tahmin sayısı: 3

### 6.3. Tahmin Sonuçlarının Özeti

| Değerlendirme | Örnek sayısı | Oran |
|---|---|---|
| Doğru tahmin | 3 | %50 |
| Yanlış tahmin | 3 | %50 |
| Toplam | 6 | %100 |

### 6.4. Tahmin Dağılımı Grafiği

```mermaid
pie showData
    title Model Tahmin Sonuçları
    "Doğru Tahminler" : 3
    "Yanlış Tahminler" : 3
```

## 7. Accuracy (Genel Doğruluk Oranı) Hesaplaması

Accuracy, yapay zekâ modelinin gerçekleştirdiği bütün tahminler içerisinde doğru tahminlerin oranını ifade eden bir performans ölçütüdür.

### 7.1. Formül

Accuracy = Doğru tahmin sayısı / Toplam tahmin sayısı

Yüzdesel Accuracy = Accuracy × 100

### 7.2. Verilen Değerler

- Toplam örnek sayısı = 6
- Doğru tahmin sayısı = 3
- Yanlış tahmin sayısı = 3

### 7.3. Hesaplama

Accuracy = 3 / 6

Accuracy = 0,50

Accuracy = 0,50 × 100

**Accuracy = %50**

### 7.4. Sonucun Yorumlanması

Model, verilen altı test örneğinin yalnızca üçünü doğru sınıflandırmıştır.

Bu sonuç, modelin mevcut test kümesinde her iki tahminden birini doğru gerçekleştirdiğini göstermektedir.

Kampüs rehberliği açısından yanlış tabela sınıflandırmaları kullanıcıların yanlış birimlere yönlendirilmesine neden olabileceğinden, modelin tek başına karar verme mekanizması olarak kullanılması risk oluşturabilir.

Ancak test veri kümesinin yalnızca altı örnekten oluşması nedeniyle bu sonuç modelin gerçek dünyadaki genel performansını kesin olarak temsil etmemektedir.

## 8. Error Rate (Hata Oranı) Hesaplaması

Hata oranı, modelin yanlış gerçekleştirdiği tahminlerin bütün tahminlere oranını ifade etmektedir.

### Formül

Error Rate = Yanlış tahmin sayısı / Toplam tahmin sayısı

### Hesaplama

Error Rate = 3 / 6

Error Rate = 0,50

**Error Rate = %50**

Alternatif hesaplama:

Error Rate = 1 − Accuracy

Error Rate = 1 − 0,50

Error Rate = 0,50

Sonuç olarak modelin genel doğruluk oranı %50, hata oranı ise %50 olarak hesaplanmıştır.

## 9. Confusion Matrix (Karışıklık Matrisi)

Karışıklık matrisi, sınıflandırma modelinin gerçek sınıflar ile tahmin edilen sınıflar arasındaki ilişkisini gösteren bir performans değerlendirme yöntemidir.

Matrisin satırları gerçek sınıfları, sütunları ise model tarafından tahmin edilen sınıfları temsil etmektedir.

| Gerçek / Tahmin | K | L | O | Toplam |
|---|---|---|---|---|
| K | 1 | 1 | 0 | 2 |
| L | 1 | 1 | 0 | 2 |
| O | 1 | 0 | 1 | 2 |
| Toplam | 3 | 2 | 1 | 6 |

### 9.1. Matrisin Yorumlanması

- Gerçek K sınıfındaki iki örnekten biri doğru, biri yanlış tahmin edilmiştir.
- Gerçek L sınıfındaki iki örnekten biri doğru, biri yanlış tahmin edilmiştir.
- Gerçek O sınıfındaki iki örnekten biri doğru, biri yanlış tahmin edilmiştir.
- Model toplam üç örneği K sınıfı olarak tahmin etmiştir.
- Model toplam iki örneği L sınıfı olarak tahmin etmiştir.
- Model toplam bir örneği O sınıfı olarak tahmin etmiştir.

Matrisin ana köşegeninde bulunan değerler doğru tahminleri göstermektedir.

Doğru tahmin sayısı = 1 + 1 + 1 = 3

Accuracy = 3 / 6 = %50

Bu hesaplama, önceki Accuracy sonucunu doğrulamaktadır.

## 10. Laboratuvar Sınıfı İçin Precision Hesaplaması

Öğrenci numaramın son rakamı tek olduğu için hedef sınıfım Laboratuvar (L) olarak belirlenmiştir.

Precision, modelin belirli bir sınıfa ait olduğunu tahmin ettiği örneklerin ne kadarının gerçekten o sınıfa ait olduğunu göstermektedir.

Laboratuvar sınıfı pozitif sınıf, diğer sınıflar negatif sınıf olarak kabul edilmiştir.

### 10.1. True Positive (TP) – Gerçek Pozitif

Gerçekte Laboratuvar sınıfına ait olan ve model tarafından doğru şekilde Laboratuvar olarak tahmin edilen örneklerdir.

Örnek 5:

- Gerçek sınıf: L
- Tahmin: L

TP = 1

### 10.2. False Positive (FP) – Yanlış Pozitif

Gerçekte Laboratuvar sınıfına ait olmadığı hâlde model tarafından Laboratuvar olarak tahmin edilen örneklerdir.

Örnek 4:

- Gerçek sınıf: K
- Tahmin: L

FP = 1

### 10.3. False Negative (FN) – Yanlış Negatif

Gerçekte Laboratuvar sınıfına ait olduğu hâlde model tarafından farklı bir sınıf olarak tahmin edilen örneklerdir.

Örnek 2:

- Gerçek sınıf: L
- Tahmin: K

FN = 1

### 10.4. True Negative (TN) – Gerçek Negatif

Gerçekte Laboratuvar sınıfına ait olmayan ve model tarafından Laboratuvar olarak tahmin edilmeyen örneklerdir.

Bu örnekler 1, 3 ve 6 numaralı örneklerdir.

TN = 3

Örnek 6 genel sınıflandırmada yanlış tahmin edilmiştir. Ancak Laboratuvar sınıfına karşı yapılan ikili değerlendirmede hem gerçek hem de tahmin edilen sınıf L olmadığı için True Negative olarak kabul edilmektedir.

### 10.5. Laboratuvar Sınıfına Ait İkili Karışıklık Matrisi

| Gerçek / Tahmin | Laboratuvar (L) | Laboratuvar değil |
|---|---|---|
| Laboratuvar (L) | TP = 1 | FN = 1 |
| Laboratuvar değil | FP = 1 | TN = 3 |

### 10.6. Precision Formülü

Precision = TP / (TP + FP)

### 10.7. Hesaplama

Precision = 1 / (1 + 1)

Precision = 1 / 2

Precision = 0,50

Precision = 0,50 × 100

**Laboratuvar Precision = %50**

### 10.8. Sonucun Yorumlanması

Model iki örneği Laboratuvar olarak tahmin etmiştir.

Bu tahminlerden yalnızca biri gerçekten Laboratuvar sınıfına aittir.

Dolayısıyla modelin Laboratuvar olarak yaptığı tahminlerin yarısı doğrudur.

Bu durum, Laboratuvar yönlendirmelerinde model çıktılarının ek doğrulama mekanizmalarıyla desteklenmesi gerektiğini göstermektedir.

## 11. Recall (Duyarlılık) Hesaplaması

Recall, gerçek hedef sınıfa ait örneklerin ne kadarının model tarafından doğru şekilde tespit edildiğini gösterir.

### Formül

Recall = TP / (TP + FN)

### Hesaplama

Recall = 1 / (1 + 1)

Recall = 1 / 2

Recall = 0,50

**Laboratuvar Recall = %50**

### Yorum

Gerçekte Laboratuvar sınıfına ait iki örnek bulunmaktadır.

Model bu örneklerden yalnızca birini doğru şekilde tespit etmiştir.

Bu nedenle gerçek Laboratuvar tabelalarının %50'si doğru tanınmıştır.

## 12. F1-Score Hesaplaması

F1-Score, Precision ve Recall değerlerinin harmonik ortalamasını ifade eden bir performans ölçütüdür.

Özellikle Precision ve Recall değerlerinin birlikte değerlendirilmesi gereken durumlarda kullanılmaktadır.

### Formül

F1-Score = 2 × (Precision × Recall) / (Precision + Recall)

### Hesaplama

F1-Score = 2 × (0,50 × 0,50) / (0,50 + 0,50)

F1-Score = 2 × 0,25 / 1

F1-Score = 0,50

**Laboratuvar F1-Score = %50**

## 13. Specificity (Özgüllük) Hesaplaması

Specificity, hedef sınıfa ait olmayan örneklerin ne kadarının doğru şekilde hedef dışı olarak değerlendirildiğini gösterir.

### Formül

Specificity = TN / (TN + FP)

### Hesaplama

Specificity = 3 / (3 + 1)

Specificity = 3 / 4

Specificity = 0,75

**Specificity = %75**

## 14. Sınıflara Göre Performans Karşılaştırması

Modelin genel davranışını daha kapsamlı incelemek için diğer sınıfların Precision, Recall ve F1-Score değerleri de hesaplanmıştır.

| Sınıf | TP | FP | FN | Precision | Recall | F1-Score |
|---|---|---|---|---|---|---|
| Kütüphane (K) | 1 | 2 | 1 | %33,33 | %50 | %40 |
| Laboratuvar (L) | 1 | 1 | 1 | %50 | %50 | %50 |
| Öğrenci İşleri (O) | 1 | 0 | 1 | %100 | %50 | %66,67 |

### Değerlendirme

Kütüphane sınıfının Precision değeri diğer sınıflardan daha düşüktür. Model, Laboratuvar ve Öğrenci İşleri sınıflarına ait bazı örnekleri Kütüphane olarak yanlış sınıflandırmıştır.

Öğrenci İşleri sınıfının Precision değeri %100 olmasına rağmen Recall değeri %50'dir.

Bu durum modelin Öğrenci İşleri olarak tahmin ettiği örneğin doğru olduğunu, ancak gerçek Öğrenci İşleri tabelalarının tamamını tespit edemediğini göstermektedir.

Yalnızca tek bir performans ölçütüne bakmak modelin genel davranışını anlamak için yeterli değildir.

## 15. Macro Average Hesaplamaları

Macro Average, her sınıfın performans değerine eşit ağırlık verilerek hesaplanan ortalamadır.

### Macro Precision

Macro Precision = (%33,33 + %50 + %100) / 3

Macro Precision ≈ %61,11

### Macro Recall

Macro Recall = (%50 + %50 + %50) / 3

Macro Recall = %50

### Macro F1-Score

Macro F1 = (%40 + %50 + %66,67) / 3

Macro F1 ≈ %52,22

Bu değerler modelin farklı sınıflardaki performansının birlikte değerlendirilmesini sağlamaktadır.

## 16. Güven Skoru Analizi

Güven skoru, modelin gerçekleştirdiği tahmine ilişkin ürettiği güven değeridir.

Yüksek güven skoru, modelin ilgili sınıfı güçlü biçimde tercih ettiğini gösterebilir. Ancak tahminin kesinlikle doğru olduğu anlamına gelmez.

### 16.1. Verilen Güven Skorları

| Örnek | Güven skoru | Tahmin sonucu |
|---|---|---|
| 1 | %93 | Doğru |
| 2 | %84 | Yanlış |
| 3 | %92 | Doğru |
| 4 | %55 | Yanlış |
| 5 | %95 | Doğru |
| 6 | %52 | Yanlış |

### 16.2. Ortalama Güven Skoru

Ortalama güven = (93 + 84 + 92 + 55 + 95 + 52) / 6

Ortalama güven = 471 / 6

**Ortalama güven skoru = %78,50**

### 16.3. Doğru Tahminlerin Ortalama Güven Skoru

Ortalama = (93 + 92 + 95) / 3

Ortalama = 280 / 3

**Doğru tahminlerin ortalama güveni ≈ %93,33**

### 16.4. Yanlış Tahminlerin Ortalama Güven Skoru

Ortalama = (84 + 55 + 52) / 3

Ortalama = 191 / 3

**Yanlış tahminlerin ortalama güveni ≈ %63,67**

### 16.5. Ortalama Güven ve Gerçek Doğruluk Karşılaştırması

| Ölçüt | Değer |
|---|---|
| Ortalama güven skoru | %78,50 |
| Gerçek doğruluk oranı | %50 |
| Aradaki fark | 28,50 yüzde puan |

Ortalama güven skorunun gerçek doğruluk oranından yüksek olması, bu küçük test kümesinde modelin tahminlerine gereğinden fazla güveniyor olabileceğini düşündürmektedir.

Ancak modelin kalibrasyon performansının kesin olarak değerlendirilmesi için daha büyük ve bağımsız bir veri kümesi gerekmektedir.

## 17. Güven Skoruna Göre Otomatik Karar Mekanizması

Problem senaryosunda güven skoru %80 ve üzerinde olan tahminler otomatik olarak kabul edilmektedir.

Güven skoru %80'in altında kalan tahminler ise insan kontrolüne gönderilmektedir.

### 17.1. Karar Kuralı

IF güven skoru ≥ %80

THEN tahmini otomatik kabul et.

IF güven skoru < %80

THEN tahmini insan kontrolüne gönder.

### 17.2. Karar Tablosu

| Örnek | Güven skoru | Tahmin sonucu | Sistem kararı |
|---|---|---|---|
| 1 | %93 | Doğru | Otomatik kabul |
| 2 | %84 | Yanlış | Otomatik kabul |
| 3 | %92 | Doğru | Otomatik kabul |
| 4 | %55 | Yanlış | İnsan kontrolü |
| 5 | %95 | Doğru | Otomatik kabul |
| 6 | %52 | Yanlış | İnsan kontrolü |

### 17.3. İnsan Kontrolüne Gönderilecek Örnekler

Örnek 4: %55 güven skoru.

Örnek 6: %52 güven skoru.

Her iki örneğin güven skoru da belirlenen %80 eşiğinin altındadır.

### 17.4. Otomatik Kabul Edilecek Örnekler

Örnek 1, Örnek 2, Örnek 3 ve Örnek 5.

Toplam dört örnek otomatik kabul edilmektedir.

### 17.5. Karar Mekanizması Akış Şeması

```mermaid
flowchart TD
    A["Tabela görüntüsünü al"] --> B["Yapay zekâ ile sınıflandır"]
    B --> C["Güven skorunu hesapla"]
    C --> D{"Güven skoru %80 veya üzerinde mi?"}
    D -->|Evet| E["Otomatik kabul"]
    D -->|Hayır| F["İnsan kontrolüne gönder"]
    F --> G["Yetkili kişi tahmini değerlendirir"]
    G --> H["Doğrulanmış sonucu kullan"]
    E --> I["Model tahminini kullan"]
```

Bu şema problemde verilen temel karar mekanizmasını temsil etmektedir. Otomatik kabul edilen tahminlerin her zaman doğru olması garanti edilmemektedir.

## 18. Otomatik Kabul Sisteminin Performansı

### 18.1. Otomatik Kabul Oranı

Otomatik kabul oranı = Otomatik kabul edilen örnek sayısı / Toplam örnek sayısı × 100

Otomatik kabul oranı = 4 / 6 × 100

**Otomatik kabul oranı ≈ %66,67**

### 18.2. İnsan Kontrolüne Gönderilme Oranı

İnsan kontrolü oranı = İnsan kontrolüne gönderilen örnek sayısı / Toplam örnek sayısı × 100

İnsan kontrolü oranı = 2 / 6 × 100

**İnsan kontrolü oranı ≈ %33,33**

### 18.3. Otomatik Kabul Edilen Tahminlerin Doğruluğu

Otomatik kabul edilen doğru tahminler: 1, 3 ve 5.

Otomatik kabul edilen yanlış tahmin: 2.

Doğruluk = 3 / 4 × 100

**Otomatik kabul edilen tahminlerin doğruluğu = %75**

### 18.4. Otomatik Kabul Edilen Tahminlerin Hata Oranı

Hata oranı = 1 / 4 × 100

**Otomatik kabul edilen tahminlerin hata oranı = %25**

### 18.5. Yanlış Tahminleri İnsan Kontrolüne Yönlendirme Başarısı

Toplam yanlış tahmin sayısı = 3

İnsan kontrolüne gönderilen yanlış tahmin sayısı = 2

Hataları yakalama oranı = 2 / 3 × 100

**Hataları yakalama oranı ≈ %66,67**

Bu sonuç, %80 güven eşiğinin yanlış tahminlerin tamamını engelleyemediğini göstermektedir.

## 19. Yüksek Güven Skoruna Rağmen Yanlış Tahmin

Modelin yüksek güven skoruna rağmen yanlış tahmin yaptığı örnek, Örnek 2'dir.

| Özellik | Değer |
|---|---|
| Örnek numarası | 2 |
| Gerçek sınıf | Laboratuvar (L) |
| Tahmin edilen sınıf | Kütüphane (K) |
| Güven skoru | %84 |
| Tahmin sonucu | Yanlış |
| Sistem kararı | Otomatik kabul |

### 19.1. Hatanın Kampüs Rehberi Açısından Önemi

Kullanıcı gerçekte Laboratuvara ait bir tabelayı görüntülediğinde model bu tabelayı Kütüphane olarak sınıflandırmaktadır.

Güven skorunun %84 olması nedeniyle yanlış tahmin otomatik olarak kabul edilmektedir.

Bu durum, sistemin kullanıcıya hatalı konum bilgisi vermesine veya yanlış bir yönlendirme oluşturmasına neden olabilir.

### 19.2. Hatanın Olası Nedenleri

- Eğitim verilerinin yetersiz olması.
- Laboratuvar ve Kütüphane tabelalarının benzer görsel özelliklere sahip olması.
- Görüntülerin bulanık olması.
- Yetersiz aydınlatma.
- Tabelaların farklı açılardan görüntülenmesi.
- Modelin eğitim verilerini aşırı öğrenmesi.
- Eğitim veri kümesindeki sınıf dengesizliği.
- Güven skorlarının yeterince kalibre edilmemesi.
- Modelin daha önce karşılaşmadığı görüntü özellikleri.

Verilen test sonuçları, hatanın kesin nedenini belirlemek için yeterli değildir. Bu maddeler olası hata nedenlerini ifade etmektedir.

## 20. Yüksek Güven Skoru Neden Her Zaman Doğru Sonuç Anlamına Gelmez?

Yapay zekâ modellerinin güven skorları, modelin yaptığı tahmine ilişkin ürettiği sayısal değerlerdir.

Bu değerler, modelin gerçek dünyadaki doğruluğunu doğrudan garanti etmez.

Bir model yanlış görsel özellikleri öğrenmiş olabilir veya benzer sınıfları birbirine karıştırabilir.

Model, yanlış öğrendiği bir ilişkiye dayanarak yüksek güvenli fakat hatalı bir tahmin gerçekleştirebilir.

Bu durum modelin aşırı güvenli olması (Overconfidence) olarak değerlendirilebilir.

Örnek 2'de model %84 güven skoruyla Kütüphane tahmini gerçekleştirmiştir. Ancak gerçek sınıf Laboratuvardır.

Bu örnek, güven skoru ile gerçek doğruluğun farklı kavramlar olduğunu açıkça göstermektedir.

### Model Kalibrasyonu

Model kalibrasyonu, modelin ürettiği güven skorlarının gözlemlenen gerçek doğruluk oranlarıyla uyumlu hâle getirilmesini amaçlayan bir yöntemdir.

Örneğin iyi kalibre edilmiş bir modelin %80 güvenle yaptığı çok sayıdaki tahminin yaklaşık %80'inin doğru olması beklenir.

Ancak bu durum her bir tahminin kesinlikle doğru olacağını garanti etmez.

Temperature Scaling gibi yöntemler, uygun doğrulama verileri kullanılarak model güven skorlarının kalibre edilmesinde değerlendirilebilir.

## 21. Alternatif Güven Eşiği Analizi

Mevcut sistemde güven eşiği %80 olarak belirlenmiştir.

Farklı güven eşiklerinin sistemin otomatik kabul ve insan kontrolü performansına etkisi aşağıda incelenmiştir.

| Güven eşiği | Otomatik kabul | İnsan kontrolü | Kabul edilen doğru | Kabul edilen yanlış | Kabul edilenlerin doğruluğu |
|---|---|---|---|---|---|
| %50 | 6 | 0 | 3 | 3 | %50 |
| %60 | 4 | 2 | 3 | 1 | %75 |
| %70 | 4 | 2 | 3 | 1 | %75 |
| %80 | 4 | 2 | 3 | 1 | %75 |
| %85 | 3 | 3 | 3 | 0 | %100 |
| %90 | 3 | 3 | 3 | 0 | %100 |
| %95 | 1 | 5 | 1 | 0 | %100 |
| %100 | 0 | 6 | 0 | 0 | Hesaplanamaz |

### 21.1. %80 Güven Eşiği

Otomatik kabul edilen örnekler: 1, 2, 3 ve 5.

İnsan kontrolüne gönderilen örnekler: 4 ve 6.

Bir yanlış tahmin otomatik olarak kabul edilmektedir.

### 21.2. %85 Güven Eşiği

Otomatik kabul edilen örnekler: 1, 3 ve 5.

İnsan kontrolüne gönderilen örnekler: 2, 4 ve 6.

Verilen test kümesindeki bütün yanlış tahminler insan kontrolüne gönderilmektedir.

### 21.3. Güven Eşiği Seçiminin Değerlendirilmesi

Verilen altı test örneği üzerinde %85 güven eşiği, yanlış tahminlerin otomatik kabul edilmesini engellemektedir.

Ancak güven eşiğinin artırılması, insan kontrolüne gönderilen örnek sayısını da artırabilir.

Bu durum sistemin otomasyon oranı ile güvenilirliği arasında bir denge kurulmasını gerektirmektedir.

%85 eşiğinin gerçek dünyadaki en uygun eşik olduğu sonucuna yalnızca bu altı örnek üzerinden ulaşılamaz.

Daha büyük ve bağımsız bir doğrulama veri kümesi üzerinde farklı eşikler değerlendirilmelidir.

## 22. Güven Eşiği ve İnsan Kontrolü Karşılaştırması

```mermaid
xychart-beta
    title "Güven Eşiğine Göre Otomatik Kabul ve İnsan Kontrolü"
    x-axis ["50%", "60%", "70%", "80%", "85%", "90%", "95%", "100%"]
    y-axis "Örnek Sayısı" 0 --> 6
    bar [6, 4, 4, 4, 3, 3, 1, 0]
    line [0, 2, 2, 2, 3, 3, 5, 6]
```

Grafikte sütunlar otomatik kabul edilen örnek sayısını, çizgi ise insan kontrolüne gönderilen örnek sayısını temsil etmektedir.

Güven eşiği yükseldikçe otomatik kabul edilen örnek sayısı azalmakta ve insan kontrolüne gönderilen örnek sayısı artmaktadır.

## 23. İnsan Kontrolünün Önemi

Human-in-the-loop, yapay zekâ sistemlerinin karar verme süreçlerine insan denetiminin dahil edilmesini ifade etmektedir.

Kampüs rehberinde aşağıdaki durumlarda insan kontrolüne ihtiyaç duyulabilir:

- Güven skorunun belirlenen eşiğin altında olması.
- Tabela görüntüsünün bulanık veya okunamaz olması.
- Model tahmini ile kampüs haritasının çelişmesi.
- Tabelanın bilinmeyen bir sınıfa ait olması.
- Kullanıcının yanlış yönlendirme bildirmesi.
- Kampüs bağlantılarının güncelliğinin doğrulanamaması.
- Modelin yüksek güven skoruna rağmen çelişkili sonuç üretmesi.

İnsan kontrolü, yanlış tahminlerin tespit edilmesine ve gerekli durumlarda düzeltilmesine yardımcı olabilir.

Ancak insan kontrolünün de hatasız olduğu varsayılmamalıdır. Yetkili personelin güncel ve doğrulanmış kampüs bilgilerine erişebilmesi gerekmektedir.

## 24. Modelin Performansını İyileştirme Önerileri

### 24.1. Eğitim Veri Kümesinin Genişletilmesi

Farklı kampüs birimlerine ait daha fazla tabela görüntüsü toplanmalıdır.

Görüntüler farklı açılardan, farklı uzaklıklardan ve farklı ışık koşullarında elde edilmelidir.

### 24.2. Veri Artırma Teknikleri

Eğitim görüntülerine uygun döndürme, parlaklık değişimi, ölçeklendirme ve perspektif dönüşümleri uygulanabilir.

Bu yöntemler modelin farklı görüntü koşullarına uyum sağlamasına yardımcı olabilir.

### 24.3. Sınıf Dengesinin Sağlanması

Kütüphane, Laboratuvar ve Öğrenci İşleri sınıflarına ait yeterli ve dengeli eğitim örnekleri bulunmalıdır.

Modelin belirli bir sınıfa gereğinden fazla yönelmesi önlenmeye çalışılmalıdır.

### 24.4. Aktarımlı Öğrenme Kullanımı

MobileNet, ResNet veya EfficientNet gibi önceden eğitilmiş görüntü sınıflandırma modellerinden yararlanılabilir.

Bu modeller kampüs tabelalarına ait etiketlenmiş görüntüler kullanılarak yeni sınıflandırma görevine uyarlanabilir.

### 24.5. Güven Skorlarının Kalibre Edilmesi

Modelin tahmin güvenleri ile gözlemlenen gerçek doğruluk oranları arasındaki uyum incelenmelidir.

### 24.6. Bağımsız Test Veri Kümesi Kullanılması

Modelin eğitimi, doğrulaması ve nihai testi için birbirinden ayrılmış veri kümeleri kullanılmalıdır.

Test verileri eğitim sürecine dahil edilmemelidir.

### 24.7. Bilinmeyen Sınıfların Yönetilmesi

Model, tanımadığı bir tabelayı zorunlu olarak K, L veya O sınıflarından birine atamamalıdır.

Doğrulanamayan görüntüler için bilinmeyen sınıf veya insan kontrolü mekanizması oluşturulabilir.

### 24.8. OCR Teknolojisinin Kullanılması

Optik karakter tanıma teknolojisiyle tabelalarda bulunan yazılar okunabilir.

Görüntü sınıflandırma modeli ile OCR sonucunun karşılaştırılması, çelişkili tahminlerin tespit edilmesine yardımcı olabilir.

### 24.9. Kampüs Haritasıyla Doğrulama

Tabela tahminleri, kullanıcının doğrulanmış mevcut konumu ve kampüs haritasıyla karşılaştırılmalıdır.

Harita ile çelişen sonuçlar doğrudan kullanıcıya sunulmamalıdır.

### 24.10. Sürekli İzleme ve Geri Bildirim

Modelin performansı düzenli aralıklarla değerlendirilmelidir.

Kullanıcıların yanlış yönlendirmeleri bildirebileceği bir geri bildirim mekanizması oluşturulmalıdır.

## 25. Önerilen Gelişmiş Karar Mekanizması

Mevcut sistem yalnızca güven skoruna göre karar vermektedir.

Daha güvenilir bir yaklaşımda güven skoru, tabela üzerindeki metin, kampüs haritası ve insan denetimi birlikte değerlendirilmelidir.

```mermaid
flowchart TD
    A["Tabela görüntüsünü al"] --> B["Görüntü kalitesini kontrol et"]
    B --> C{"Görüntü yeterli mi?"}
    C -->|Hayır| D["Yeni görüntü veya insan kontrolü"]
    C -->|Evet| E["CNN ile sınıflandır"]
    E --> F["Güven skorunu değerlendir"]
    F --> G{"Güven eşiği sağlandı mı?"}
    G -->|Hayır| H["İnsan kontrolü"]
    G -->|Evet| I["OCR ve kampüs haritasıyla doğrula"]
    I --> J{"Sonuçlar tutarlı mı?"}
    J -->|Hayır| H
    J -->|Evet| K["Tabela sınıfını kabul et"]
    K --> L["Geçerli hedef için BFS ile rota hesapla"]
    H --> M["Yetkili kişi tarafından doğrulama"]
```

Bu yapı, yalnızca güven skoruna dayanan karar mekanizmasına ek doğrulama katmanları getirmektedir.

Ancak önerilen sistemin gerçek performansı, uygulama geliştirilip bağımsız veriler üzerinde test edilmeden kesin olarak belirlenemez.

## 26. Model Performansı Genel Sonuç Tablosu

| Performans ölçütü | Sonuç |
|---|---|
| Toplam örnek sayısı | 6 |
| Doğru tahmin sayısı | 3 |
| Yanlış tahmin sayısı | 3 |
| Accuracy | %50 |
| Error Rate | %50 |
| Laboratuvar Precision | %50 |
| Laboratuvar Recall | %50 |
| Laboratuvar F1-Score | %50 |
| Laboratuvar Specificity | %75 |
| Macro Precision | %61,11 |
| Macro Recall | %50 |
| Macro F1-Score | %52,22 |
| Ortalama güven skoru | %78,50 |
| Doğru tahminlerin ortalama güveni | %93,33 |
| Yanlış tahminlerin ortalama güveni | %63,67 |
| Otomatik kabul oranı | %66,67 |
| İnsan kontrolü oranı | %33,33 |
| Otomatik kabul edilenlerin doğruluğu | %75 |
| Yüksek güvenli yanlış tahmin | Örnek 2 |
| İnsan kontrolüne gönderilen örnekler | Örnek 4 ve 6 |

## 27. Çalışmanın Sınırlılıkları

Bu analiz, öğretim elemanı tarafından verilen altı örnek üzerinden gerçekleştirilmiştir.

Gerçek tabela görüntüleri, model mimarisi, eğitim verileri ve eğitim parametreleri paylaşılmamıştır.

Bu nedenle modelin yanlış tahminlerinin kesin nedenleri belirlenememektedir.

Ayrıca hesaplanan performans değerleri yalnızca verilen test örneklerini temsil etmektedir.

Daha kapsamlı bir değerlendirme için farklı kampüs ortamlarından elde edilen daha büyük veri kümeleri, bağımsız test sonuçları ve güven kalibrasyonu analizleri gerekmektedir.

Bu çalışma kapsamında gerçek bir CNN modeli eğitilmemiştir. Verilen model sonuçları matematiksel olarak değerlendirilmiş ve iyileştirme önerileri geliştirilmiştir.

## 28. Genel Değerlendirme ve Sonuç

Bu çalışmada kampüs tabelalarını sınıflandırmak amacıyla kullanılan bir yapay zekâ modelinin performansı ayrıntılı olarak değerlendirilmiştir.

Modelin genel doğruluk oranı %50 olarak hesaplanmıştır.

Öğrenci grubuma ait hedef sınıf olan Laboratuvar için Precision, Recall ve F1-Score değerleri %50 olarak bulunmuştur.

%80 güven eşiği uygulandığında Örnek 4 ve Örnek 6 insan kontrolüne gönderilmektedir.

Ancak Örnek 2, %84 güven skoruna sahip olmasına rağmen yanlış sınıflandırılmış ve otomatik olarak kabul edilmiştir.

Bu durum güven skorunun tek başına güvenilir karar verme mekanizması olarak kullanılmasının yeterli olmadığını göstermektedir.

Verilen örnekler üzerinde %85 güven eşiği bütün yanlış tahminleri insan kontrolüne yönlendirmiştir. Bununla birlikte bu eşiğin genel geçerliliği daha kapsamlı testlerle doğrulanmalıdır.

Akıllı Kampüs Rehberi sisteminin güvenilirliğini artırmak için görüntü sınıflandırma, OCR, kampüs haritası doğrulaması, BFS algoritması, kural tabanlı kontroller ve insan denetiminin birlikte kullanılması önerilmektedir.

Sonuç olarak yapay zekâ sistemlerinin başarısı yalnızca tahmin üretme kapasitesiyle değil, üretilen tahminlerin doğrulanabilirliği, güvenilirliği ve hatalı durumların yönetilebilmesiyle birlikte değerlendirilmelidir.

---

**YZP105 – Akıllı Kampüs Rehberi**

**Görev 2 – Yapay Zekâ Modelinin Performans ve Güvenilirlik Analizi**
