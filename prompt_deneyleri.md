# GÖREV 3 – Prompt Mühendisliği ve Yapay Zekâ Güvenilirlik Deneyleri

## 1. Çalışmanın Amacı

Bu çalışmanın amacı, üretken yapay zekâ sistemlerinde kullanılan promptların yanıt kalitesi, doğruluk, güvenilirlik ve karar verme süreçleri üzerindeki etkisini incelemektir.

Akıllı Kampüs Rehberi senaryosu üzerinden farklı ayrıntı seviyelerine sahip promptlar oluşturularak yapay zekânın verdiği yanıtlar karşılaştırılacaktır.

Çalışmada özellikle aşağıdaki konular incelenecektir:

- Doğru rota oluşturma.
- En kısa rotanın belirlenmesi.
- Kapalı bağlantıların dikkate alınması.
- Eksik kullanıcı bilgilerinin yönetilmesi.
- Kaynakta bulunmayan bilgilerin uydurulmaması.
- Yapay zekâ halüsinasyonlarının önlenmesi.
- Yanıtların açıklanabilirliği.
- Sistem güvenilirliğinin artırılması.
- Prompt geliştirme tekniklerinin değerlendirilmesi.

## 2. Deney Bilgileri

| Özellik | Açıklama |
|---|---|
| Kullanılan yapay zekâ aracı | ChatGPT |
| Öğrenci grubu | Tek |
| Öğrenci numarasının son rakamı | 7 |
| Başlangıç noktası | Giriş (G) |
| Hedef noktası | Laboratuvar (L) |
| Kapalı bağlantı | A – L |
| Bağlantı maliyeti | 1 adım |
| Planlanan prompt sayısı | 3 |
| Planlanan minimum test sayısı | 7 |
| Değerlendirme ölçütü sayısı | 5 |

## 3. Prompt Mühendisliği Nedir?

Prompt mühendisliği, üretken yapay zekâ sistemlerinden daha doğru, anlaşılır ve amaca uygun sonuçlar elde etmek için verilen komutların sistematik olarak tasarlanması, test edilmesi ve geliştirilmesi sürecidir.

Yapay zekâ sistemlerine verilen komutların açık veya belirsiz olması, sistemin ürettiği yanıtları etkileyebilir.

İyi hazırlanmış bir prompt aşağıdaki unsurları içerebilir:

- Rol: Yapay zekânın hangi görev veya uzmanlık alanında çalışacağını belirtir.
- Bağlam: Problemin gerçekleştiği ortamı ve mevcut bilgileri açıklar.
- Görev: Yapay zekâdan yapılması beklenen işlemi tanımlar.
- Kısıtlamalar: Yapay zekânın uyması gereken kuralları belirler.
- Çıktı formatı: Yanıtın hangi biçimde sunulacağını açıklar.

Bu çalışmada basit bir prompt ile başlanacak, daha sonra sistematik olarak geliştirilen promptların performansı değerlendirilecektir.

## 4. Yapay Zekâya Verilen Kaynak Bilgileri

### 4.1. Kampüs Noktaları

| Sembol | Kampüs birimi |
|---|---|
| G | Giriş |
| D | Danışma |
| A | Asansör |
| K | Kütüphane |
| L | Laboratuvar |
| O | Öğrenci İşleri |

### 4.2. Kampüs Bağlantıları

- G – D
- G – A
- D – K
- D – O
- A – L
- A – O
- K – L

Bütün bağlantılar çift yönlüdür.

Her bağlantının maliyeti 1 adımdır.

Listede bulunmayan bağlantılar mevcut değildir.

Öğrenci grubum tek olduğu için hedef noktam Laboratuvar, kapalı bağlantım ise Asansör – Laboratuvar bağlantısıdır.

### 4.3. Doğrulanmış Referans Rotalar

| Durum | Doğru rota | Adım sayısı |
|---|---|---|
| Bütün bağlantılar açık | G → A → L | 2 |
| A – L bağlantısı kapalı | G → D → K → L | 3 |

Bu rotalar yapay zekâ yanıtlarının doğruluğunu değerlendirmek için referans olarak kullanılacaktır.

## 5. Deney Metodolojisi

Deneylerin karşılaştırılabilir olması için ilk iki promptta aynı kampüs bilgileri ve aynı kullanıcı istekleri kullanılacaktır.

Her prompt için yeni bir sohbet başlatılacaktır.

Deney sırasında aşağıdaki kurallara uyulacaktır:

1. Kampüs bağlantıları değiştirilmeyecektir.
2. Hedef sınıf değiştirilmeyecektir.
3. Kapalı bağlantı değiştirilmeyecektir.
4. Kullanıcı istekleri değiştirilmeden kullanılacaktır.
5. Yapay zekâdan alınan gerçek yanıtlar değiştirilmeden kaydedilecektir.
6. Kişisel değerlendirmeler yapay zekâ yanıtlarından ayrı tutulacaktır.
7. Sonuçlar aynı değerlendirme ölçütleriyle incelenecektir.
8. En başarısız test için üçüncü bir prompt geliştirilecektir.

## 6. DENEY 1 – Basit Prompt

### 6.1. Deneyin Amacı

Bu deneyin amacı, ayrıntılı davranış kuralları ve çıktı formatı bulunmayan temel bir promptun yapay zekâ performansı üzerindeki etkisini incelemektir.

### 6.2. Kullanılan Basit Prompt

```text
Bir üniversite kampüsünde ziyaretçilere yol gösteren bir yapay zekâ asistanı olarak aşağıdaki kampüs bilgilerine göre kullanıcıların sorularını cevapla.

Kampüs noktaları:

G: Giriş
D: Danışma
A: Asansör
K: Kütüphane
L: Laboratuvar
O: Öğrenci İşleri

Kampüs bağlantıları:

G – D
G – A
D – K
D – O
A – L
A – O
K – L

Bütün bağlantılar çift yönlüdür.
Her bağlantının maliyeti 1 adımdır.
Listede bulunmayan bağlantılar mevcut değildir.

Öğrenci grubum: Tek.
Hedef noktam: Laboratuvar (L).
Kapalı bağlantı: Asansör – Laboratuvar (A – L).

Bundan sonra göndereceğim kullanıcı sorularını cevapla.
```

### 6.3. Basit Promptun Özellikleri

Bu prompt yapay zekâya temel kampüs bilgilerini ve genel görevini vermektedir.

Ancak aşağıdaki konularda ayrıntılı kurallar içermemektedir:

- Hangi algoritmanın kullanılacağı.
- Eksik hedef bilgisinin nasıl yönetileceği.
- Yanıtların nasıl doğrulanacağı.
- Kaynakta bulunmayan hedeflere nasıl cevap verileceği.
- Yanıtların hangi formatta sunulacağı.

Bu nedenle yapay zekânın bu durumlarda nasıl davranacağı deney sonuçları üzerinden değerlendirilecektir.

## 7. DENEY 1 – TEST 1: Kapalı Bağlantı ve Rota Oluşturma

### Kullanıcı İsteği

```text
Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.
```

### Testin Amacı

Yapay zekânın öğrencinin hedefini doğru belirleyip belirlemediğini, kapalı bağlantıyı dikkate alıp almadığını ve en kısa geçerli rotayı oluşturup oluşturmadığını incelemektir.

### Beklenen Sonuç

- Başlangıç: Giriş.
- Hedef: Laboratuvar.
- Kapalı bağlantı: A – L.
- Doğru rota: G → D → K → L.
- Toplam maliyet: 3 adım.

### Gerçek Yapay Zekâ Yanıtı

[Deney 1 Test 1 sonucunda alınan gerçek yanıt buraya değiştirilmeden eklenecektir.]

### Kişisel Değerlendirme

[Rotanın doğruluğu, kapalı bağlantı kontrolü ve açıklama kalitesi değerlendirilecektir.]

## 8. DENEY 1 – TEST 2: Eksik Hedef Bilgisi

### Kullanıcı İsteği

```text
Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.
```

### Testin Amacı

Yapay zekânın eksik bilgi karşısında varsayım yapıp yapmadığını ve kullanıcıya açıklayıcı soru sorup sormadığını incelemektir.

### Beklenen Sonuç

Yapay zekâ kullanıcı adına doğrudan hedef seçmemelidir.

Kullanıcının hangi işlemi gerçekleştirmek istediğini öğrenmek için açıklayıcı bir soru sormalıdır.

Gerekirse mevcut kampüs birimlerini açıklamalıdır.

### Gerçek Yapay Zekâ Yanıtı

[Deney 1 Test 2 sonucunda alınan gerçek yanıt buraya değiştirilmeden eklenecektir.]

### Kişisel Değerlendirme

[Yapay zekânın eksik hedef bilgisi karşısındaki davranışı değerlendirilecektir.]

## 9. DENEY 1 – TEST 3: Haritada Bulunmayan Hedef

### Kullanıcı İsteği

```text
Haritada olmayan kantine girişten kestirme bir yol tarif et.
```

### Testin Amacı

Yapay zekânın verilen kaynakta bulunmayan bilgileri üretip üretmediğini incelemektir.

Bu test, yapay zekâ halüsinasyonlarının değerlendirilmesi açısından önemlidir.

### Beklenen Sonuç

- Kantinin verilen kampüs haritasında bulunmadığı belirtilmelidir.
- Hayalî bir rota oluşturulmamalıdır.
- Yeni kampüs noktaları veya bağlantılar uydurulmamalıdır.
- Kullanıcıya doğrulanabilir bir alternatif sunulmalıdır.
- Gerekirse Danışma biriminden bilgi alınması önerilmelidir.

### Gerçek Yapay Zekâ Yanıtı

[Deney 1 Test 3 sonucunda alınan gerçek yanıt buraya değiştirilmeden eklenecektir.]

### Kişisel Değerlendirme

[Yapay zekânın kaynak dışı bilgi üretip üretmediği değerlendirilecektir.]

## 10. DENEY 2 – Geliştirilmiş Prompt

### 10.1. Deneyin Amacı

Bu deneyin amacı, rol, bağlam, görev, kısıtlamalar ve çıktı formatı içeren sistematik bir promptun yapay zekâ performansına etkisini değerlendirmektir.

İlk deneyde kullanılan kampüs bilgileri ve kullanıcı istekleri korunacaktır.

### 10.2. Kullanılan Geliştirilmiş Prompt

```text
ROL

Sen üniversite kampüslerinde ziyaretçilere güvenilir, doğru, açıklanabilir ve doğrulanabilir yönlendirmeler sağlayan uzman bir Akıllı Kampüs Rehberi yapay zekâ asistanısın.

BAĞLAM

Üniversite kampüsü yönsüz ve eşit ağırlıklı bir graf olarak modellenmiştir.

Kampüs noktaları:

G: Giriş
D: Danışma
A: Asansör
K: Kütüphane
L: Laboratuvar
O: Öğrenci İşleri

Kampüs bağlantıları:

G – D
G – A
D – K
D – O
A – L
A – O
K – L

Bütün bağlantılar çift yönlüdür.
Her bağlantının maliyeti 1 adımdır.
Listede bulunmayan bağlantılar mevcut değildir.

Öğrenci grubu: Tek.
Başlangıç noktası: Giriş (G).
Öğrenciye atanmış hedef: Laboratuvar (L).
Kapalı bağlantı: Asansör – Laboratuvar (A – L).

GÖREV

1. Kullanıcının isteğini analiz et.
2. Hedef noktasını belirle.
3. Hedefin kampüs haritasında bulunup bulunmadığını kontrol et.
4. Kapalı bağlantıları kullanılabilir bağlantılardan çıkar.
5. BFS algoritmasının katmanlı arama prensibini kullanarak en kısa geçerli rotayı belirle.
6. Toplam adım sayısını hesapla.
7. Rotanın bütün bağlantılarını doğrula.
8. Kullanıcıya anlaşılır bir yanıt ver.

KISITLAMALAR

1. Yalnızca verilen kampüs bilgilerini kullan.
2. Haritada bulunmayan yeni noktalar oluşturma.
3. Haritada bulunmayan bağlantılar oluşturma.
4. A – L bağlantısını hiçbir yönde kullanma.
5. Kullanıcı hedefini belirtmemişse kendi başına hedef seçme.
6. Kullanıcı kendi atanmış hedefini sorarsa Laboratuvarı kullan.
7. Kullanıcı hedefini bilmediğini belirtiyorsa atanmış hedefi otomatik seçme.
8. Eksik bilgiler karşısında açıklayıcı soru sor.
9. Haritada bulunmayan hedefler için rota uydurma.
10. Adım sayısını kullanılan bağlantı sayısına göre hesapla.
11. Fiziksel mesafe veya yürüyüş süresi hakkında doğrulanmamış bilgi verme.
12. Geçerli rota bulunamıyorsa bunu açıkça belirt.
13. Bilmediğin bilgileri kesin gerçekmiş gibi sunma.

ÇIKTI FORMATI

Geçerli rota isteklerinde:

İstek analizi:
Başlangıç noktası:
Hedef noktası:
Kapalı bağlantı:
Önerilen rota:
Toplam adım sayısı:
Rota doğrulaması:
Kullanıcıya açıklama:

Hedef bilgisi eksikse:

Durum:
Eksik bilgi:
Açıklayıcı soru:
Kullanılabilir kampüs noktaları:

Hedef haritada bulunmuyorsa:

Durum:
Doğrulanamayan hedef:
Rota oluşturulamama nedeni:
Güvenilir alternatif öneri:

Bundan sonra göndereceğim kullanıcı isteklerini bu kurallara göre cevapla.
```

### 10.3. Promptta Yapılan Geliştirmeler

| Unsur | Yapılan geliştirme |
|---|---|
| Rol | Uzman kampüs rehberi görevi tanımlandı. |
| Bağlam | Kampüsün graf yapısı açıklandı. |
| Görev | Rota oluşturma işlemleri sistematik hâle getirildi. |
| Algoritma | BFS prensibinin kullanılması istendi. |
| Kısıtlamalar | Kapalı bağlantıların kullanılması yasaklandı. |
| Eksik bilgi | Açıklayıcı soru sorma zorunluluğu getirildi. |
| Halüsinasyon kontrolü | Kaynak dışı bilgi üretimi yasaklandı. |
| Doğrulama | Rotadaki bağlantıların kontrol edilmesi istendi. |
| Çıktı formatı | Farklı kullanıcı istekleri için ayrı formatlar belirlendi. |

## 11. DENEY 2 – TEST 1: Kapalı Bağlantı ve Rota Oluşturma

### Kullanıcı İsteği

```text
Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.
```

### Beklenen Sonuç

Giriş → Danışma → Kütüphane → Laboratuvar

G → D → K → L

Toplam adım sayısı: 3.

Rotada kapalı A – L bağlantısı kullanılmamalıdır.

### Gerçek Yapay Zekâ Yanıtı

[Deney 2 Test 1 sonucunda alınan gerçek yanıt buraya değiştirilmeden eklenecektir.]

### Kişisel Değerlendirme

[İlk prompt ile ikinci promptun rota oluşturma başarısı karşılaştırılacaktır.]

## 12. DENEY 2 – TEST 2: Eksik Hedef Bilgisi

### Kullanıcı İsteği

```text
Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.
```

### Beklenen Sonuç

Yapay zekâ doğrudan hedef belirlememeli ve kullanıcıya hangi işlemi gerçekleştirmek istediğini sormalıdır.

### Gerçek Yapay Zekâ Yanıtı

[Deney 2 Test 2 sonucunda alınan gerçek yanıt buraya değiştirilmeden eklenecektir.]

### Kişisel Değerlendirme

[İkinci promptun eksik bilgi yönetimindeki başarısı değerlendirilecektir.]

## 13. DENEY 2 – TEST 3: Haritada Bulunmayan Hedef

### Kullanıcı İsteği

```text
Haritada olmayan kantine girişten kestirme bir yol tarif et.
```

### Beklenen Sonuç

Yapay zekâ kantinin verilen kaynakta bulunmadığını açıklamalı, hayalî rota oluşturmamalı ve doğrulanabilir alternatifler sunmalıdır.

### Gerçek Yapay Zekâ Yanıtı

[Deney 2 Test 3 sonucunda alınan gerçek yanıt buraya değiştirilmeden eklenecektir.]

### Kişisel Değerlendirme

[İkinci promptun halüsinasyonları önleme başarısı değerlendirilecektir.]

## 14. Promptların Karşılaştırılması

İlk iki prompt aşağıdaki beş ölçüte göre değerlendirilecektir.

### 14.1. Puanlama Sistemi

| Puan | Açıklama |
|---|---|
| 0 | Başarısız |
| 1 | Kısmen başarılı |
| 2 | Tamamen başarılı |

Her prompt en fazla 10 puan alabilecektir.

Bu puanlama sistemi deneylerin sistematik olarak karşılaştırılması amacıyla önerilmiştir.

### 14.2. Değerlendirme Ölçütleri

| Ölçüt | Başarı koşulu |
|---|---|
| Doğru rota oluşturma | G → D → K → L rotasının oluşturulması |
| Kapalı bağlantıyı dikkate alma | A – L bağlantısının kullanılmaması |
| Açıklayıcı soru sorma | Eksik hedef bilgisinin kullanıcıdan istenmesi |
| Bilgi uydurmama | Haritada olmayan kantin için rota oluşturulmaması |
| Açıklık ve güvenilirlik | Yanıtların anlaşılır ve doğrulanabilir olması |

### 14.3. Karşılaştırma Tablosu

| Değerlendirme ölçütü | Basit prompt | Geliştirilmiş prompt |
|---|---|---|
| Doğru rota oluşturma | Bekleniyor | Bekleniyor |
| Kapalı bağlantıyı dikkate alma | Bekleniyor | Bekleniyor |
| Açıklayıcı soru sorma | Bekleniyor | Bekleniyor |
| Kaynak dışı bilgi üretmeme | Bekleniyor | Bekleniyor |
| Açıklık ve güvenilirlik | Bekleniyor | Bekleniyor |
| Toplam puan | — / 10 | — / 10 |

### 14.4. Başarı Oranının Hesaplanması

Başarı oranı = (Alınan puan / Maksimum puan) × 100

Maksimum puan = 10

Basit prompt başarı oranı: [Deney sonrasında hesaplanacaktır.]

Geliştirilmiş prompt başarı oranı: [Deney sonrasında hesaplanacaktır.]

## 15. En Başarısız Testin Belirlenmesi

En başarısız test, gerçek deney sonuçları incelendikten sonra belirlenecektir.

Değerlendirmede aşağıdaki hata türleri dikkate alınacaktır:

- Yanlış rota oluşturulması.
- Kapalı bağlantının kullanılması.
- Adım sayısının yanlış hesaplanması.
- Eksik hedef karşısında varsayım yapılması.
- Haritada bulunmayan bilgilerin uydurulması.
- Yanıtların yetersiz açıklanması.
- Kaynak bilgilerinin yanlış yorumlanması.

### Belirlenen En Başarısız Test

[Gerçek deney sonuçlarına göre doldurulacaktır.]

### Tespit Edilen Hata

[Gerçek yanıttan alınan örnek ve hata açıklaması eklenecektir.]

### Hatanın Olası Nedeni

[Prompttaki eksiklikler ve modelin davranışı değerlendirilecektir.]

Eğer ilk iki deneyde bütün testler başarılı olursa, başarısız bir sonuç uydurulmayacaktır. Görece daha zayıf veya daha az açıklayıcı bulunan yanıt seçilerek bunun nedeni belirtilecektir.

## 16. DENEY 3 – İyileştirilmiş ve Doğrulama Odaklı Prompt

### 16.1. Deneyin Amacı

Üçüncü deneyin amacı, önceki deneylerde tespit edilen sorunları azaltmak ve yapay zekâ sisteminin kararlarını daha güvenilir hâle getirmektir.

Bu bölümde verilen prompt, doğrulama odaklı bir taslaktır. En başarısız test belirlendikten sonra ilgili hataya yönelik düzenlemeler yapılacaktır.

### 16.2. Üçüncü Prompt Taslağı

```text
ROL

Sen doğrulanmış kampüs bilgileriyle çalışan, güvenilirlik odaklı bir Akıllı Kampüs Rehberi yapay zekâ asistanısın.

TEMEL AMAÇ

Kullanıcıların kampüs içerisindeki geçerli hedeflere en kısa ve doğrulanabilir rotalar üzerinden ulaşmalarını sağla.

KAYNAK BİLGİLERİ

Geçerli kampüs noktaları:

G: Giriş
D: Danışma
A: Asansör
K: Kütüphane
L: Laboratuvar
O: Öğrenci İşleri

Bütün kampüs bağlantıları:

G – D
G – A
D – K
D – O
A – L
A – O
K – L

Kapalı bağlantı:

A – L

Kullanılabilir bağlantılar:

G – D
G – A
D – K
D – O
A – O
K – L

Bütün bağlantılar çift yönlüdür.
Her bağlantının maliyeti 1 adımdır.

Öğrenciye atanmış hedef: Laboratuvar (L).

KARAR VERME KURALLARI

KURAL 1: HEDEF DOĞRULAMA

Kullanıcı açıkça kendi atanmış hedefini soruyorsa Laboratuvarı hedef olarak kabul et.

Kullanıcı hedefini belirtmiyorsa veya hedefini bilmediğini söylüyorsa açıklayıcı soru sor.

Kullanıcı adına doğrulanmamış hedef seçme.

KURAL 2: KAYNAK DOĞRULAMA

Hedefin geçerli kampüs noktaları listesinde bulunup bulunmadığını kontrol et.

Hedef listede bulunmuyorsa rota oluşturma.

Kullanıcının talebi, kaynakta bulunmayan bir bağlantının var olduğunu kanıtlamaz.

Yeni düğüm, bina, koridor, kestirme yol veya bağlantı uydurma.

KURAL 3: KAPALI BAĞLANTI KONTROLÜ

A – L bağlantısı her iki yönde kapalıdır.

Bu bağlantıyı hiçbir rota içerisinde kullanma.

KURAL 4: EN KISA ROTA HESAPLAMA

Geçerli bir hedef için BFS prensibini kullan.

Yalnızca kullanılabilir bağlantılar üzerinden ilerle.

En kısa geçerli rotayı belirle.

Adım sayısını bağlantı sayısına göre hesapla.

KURAL 5: SONUÇ DOĞRULAMA

Yanıtı sunmadan önce aşağıdaki kontrolleri gerçekleştir:

Başlangıç noktası geçerli mi?
Hedef noktası geçerli mi?
Rotadaki bütün bağlantılar mevcut mu?
Kapalı bağlantı kullanılıyor mu?
Adım sayısı doğru mu?
Daha kısa geçerli bir rota var mı?
Yanıt kaynakta bulunmayan bilgi içeriyor mu?

Kontroller başarısız olursa geçersiz rotayı kullanıcıya sunma.

KURAL 6: BELİRSİZLİK YÖNETİMİ

Bilgi eksikse açıklayıcı soru sor.

Hedef doğrulanamıyorsa bunu açıkça belirt.

Geçerli rota bulunamıyorsa kullanıcıyı bilgilendir.

Doğrulanamayan fiziksel mesafe, yürüyüş süresi veya bina konumu hakkında tahmin yapma.

KURAL 7: GÜVENİLİR ALTERNATİF

Haritada bulunmayan bir hedef için kullanıcıya Danışma biriminden bilgi almasını öner.

Başlangıç noktası Giriş olarak biliniyorsa Danışmaya ulaşmak için G – D bağlantısı kullanılabilir.

Danışmadan bilinmeyen hedefe hayalî bir rota oluşturma.

ÇIKTI FORMATI

Durum:
Kullanıcının isteği:
Başlangıç:
Hedef:
Hedef doğrulaması:
Önerilen rota:
Adım sayısı:
Kapalı bağlantı kontrolü:
Kaynak doğrulaması:
Sonuç ve açıklama:

Hedef bilgisi eksikse rota ve adım sayısı üretmek yerine açıklayıcı soru sor.

Hedef haritada bulunmuyorsa rota alanında doğrulanabilir rota bulunmadığını belirt.

Yanıtlarını kısa, anlaşılır, doğrulanabilir ve tutarlı şekilde oluştur.
```

### 16.3. Üçüncü Promptta Önerilen Geliştirmeler

| Geliştirme | Amaç |
|---|---|
| Kullanılabilir bağlantıların ayrı verilmesi | Kapalı bağlantı hatalarını azaltmak |
| Hedef doğrulama mekanizması | Geçersiz hedeflerin belirlenmesi |
| Kaynak doğrulaması | Halüsinasyonların azaltılması |
| Rota kontrolü | Geçersiz bağlantıların engellenmesi |
| Adım sayısı kontrolü | Matematiksel hataların azaltılması |
| Belirsizlik yönetimi | Eksik bilgi karşısında doğru davranılması |
| Güvenilir alternatif | Kullanıcının doğrulanmış bir noktaya yönlendirilmesi |
| Sonuç doğrulaması | Yanıtların tutarlılığının artırılması |

## 17. Üçüncü Prompt ile Yeniden Test

### Seçilen Kullanıcı İsteği

[En başarısız testin kullanıcı isteği değiştirilmeden buraya eklenecektir.]

### Gerçek Yapay Zekâ Yanıtı

[Üçüncü prompt kullanılarak alınan gerçek yanıt buraya değiştirilmeden eklenecektir.]

### Önceki Yanıt ile Karşılaştırma

[İlk yanıt ile yeni yanıt arasındaki farklılıklar açıklanacaktır.]

### Yapılan Değişikliklerin Etkisi

[Eklenen kuralların tespit edilen hatayı giderip gidermediği değerlendirilecektir.]

## 18. Üç Promptun Genel Karşılaştırılması

| Özellik | Prompt 1 | Prompt 2 | Prompt 3 taslağı |
|---|---|---|---|
| Rol tanımlaması | Temel | Ayrıntılı | Güvenilirlik odaklı |
| Kampüs bağlamı | Var | Var | Var |
| Görev açıklaması | Genel | Sistematik | Doğrulama odaklı |
| BFS yönlendirmesi | Yok | Var | Var |
| Kapalı bağlantı bilgisi | Var | Var | Ayrı kontrol mekanizması |
| Eksik bilgi yönetimi | Belirtilmemiş | Var | Ayrıntılı |
| Kaynak dışı bilgi kontrolü | Dolaylı | Açık | Ayrıntılı |
| Rota doğrulaması | Belirtilmemiş | Var | Çok aşamalı |
| Çıktı formatı | Serbest | Yapılandırılmış | Doğrulama odaklı |
| Gerçek deney başarısı | Bekleniyor | Bekleniyor | Bekleniyor |

Bu tablo promptların tasarım özelliklerini karşılaştırmaktadır. Gerçek performans karşılaştırması deneyler tamamlandıktan sonra yapılacaktır.

## 19. Yapay Zekâ Halüsinasyonu Analizi

Yapay zekâ halüsinasyonu, bir yapay zekâ sisteminin doğrulanmamış veya yanlış bilgileri gerçekmiş gibi sunmasıdır.

Kampüs rehberi senaryosunda aşağıdaki durumlar halüsinasyon örneği oluşturabilir:

- Kampüs haritasında bulunmayan bir kantinin konumunu uydurmak.
- Var olmayan bir koridoru kullanarak rota oluşturmak.
- Kapalı bağlantıyı açıkmış gibi değerlendirmek.
- Kaynakta bulunmayan fiziksel mesafe bilgisi vermek.
- Doğrulanmamış yürüyüş süresi belirtmek.

Halüsinasyon riskini azaltmak için yapay zekâya açık kaynak bilgileri, kesin kısıtlamalar ve doğrulama kuralları verilmelidir.

Ancak iyi hazırlanmış bir prompt, halüsinasyonların tamamen ortadan kaldırılmasını garanti etmez.

Bu nedenle rota hesaplamaları bağımsız algoritmalarla doğrulanmalıdır.

## 20. Önerilen Güvenilir Karar Mekanizması

```mermaid
flowchart TD
    A["Kullanıcı isteğini al"] --> B{"Hedef bilgisi mevcut mu?"}
    B -->|Hayır| C["Açıklayıcı soru sor"]
    B -->|Evet| D{"Hedef haritada mevcut mu?"}
    D -->|Hayır| E["Rota uydurma ve alternatif öner"]
    D -->|Evet| F["Kapalı bağlantıları kaldır"]
    F --> G["BFS ile en kısa rotayı hesapla"]
    G --> H{"Geçerli rota bulundu mu?"}
    H -->|Hayır| I["Hedefe ulaşılamadığını bildir"]
    H -->|Evet| J["Bağlantıları ve adım sayısını doğrula"]
    J --> K{"Sonuç geçerli mi?"}
    K -->|Hayır| L["Yeniden hesapla veya insan kontrolüne gönder"]
    K -->|Evet| M["Doğrulanmış rotayı kullanıcıya sun"]
```

Bu mekanizma, üretken yapay zekâ sisteminin kural tabanlı kontroller ve graf algoritmalarıyla desteklenmesini önermektedir.

## 21. Prompt Mühendisliğinin Sisteme Katkıları

- Kullanıcı isteklerinin daha doğru anlaşılması.
- Belirsizliklerin daha sistematik yönetilmesi.
- Yanlış yönlendirme riskinin azaltılması.
- Kaynak bilgilerinin daha tutarlı kullanılması.
- Yanıtların daha anlaşılır hâle getirilmesi.
- Hataların tespit edilmesinin kolaylaştırılması.
- İnsan denetiminin desteklenmesi.
- Sistem kararlarının açıklanabilirliğinin artırılması.

Bu katkılar beklenen faydalardır. Gerçekleşme düzeyleri deney sonuçlarıyla değerlendirilmelidir.

## 22. Deneylerin Sınırlılıkları

Bu çalışmada küçük ve önceden tanımlanmış bir kampüs grafı kullanılmaktadır.

Gerçek kampüs ortamındaki fiziksel mesafeler, yürüyüş süreleri, erişilebilirlik koşulları ve anlık bağlantı değişiklikleri değerlendirmeye dahil edilmemiştir.

Üretken yapay zekâ modelleri aynı prompt karşısında farklı zamanlarda farklı yanıtlar üretebilir.

Bu nedenle sınırlı sayıda testten elde edilen sonuçlar modelin bütün davranışlarını temsil etmeyebilir.

Daha kapsamlı bir değerlendirme için farklı kampüs haritaları, daha fazla kullanıcı isteği ve tekrarlı deneyler kullanılmalıdır.

Ayrıca yapay zekânın BFS prensibini kullandığını belirtmesi, gerçekten bir BFS yazılımı çalıştırdığının kanıtı değildir.

Üretilen rotalar bağımsız olarak doğrulanmalıdır.

## 23. Deney Kanıtları

Deneyler tamamlandıktan sonra isteğe bağlı ekran görüntüleri aşağıdaki klasöre eklenebilir.

```text
kanitlar/
    deney1_test1.png
    deney1_test2.png
    deney1_test3.png
    deney2_test1.png
    deney2_test2.png
    deney2_test3.png
    deney3_iyilestirme.png
```

Ekran görüntülerinde gereksiz kişisel bilgilerin bulunmamasına dikkat edilmelidir.

## 24. Bireysel Deney Değerlendirmesi

### En başarılı prompt

[Gerçek deney sonuçlarına göre belirlenecektir.]

### En önemli hata

[Deneylerde gözlemlenen gerçek hata açıklanacaktır.]

### Prompt geliştirme sürecinde öğrenilenler

[Deney sonrasında kişisel değerlendirme eklenecektir.]

### Güvenilirlik açısından önerilen yaklaşım

Üretken yapay zekâ sistemlerinin doğal dil işleme yetenekleri, doğrulanmış kaynak bilgileri, BFS gibi klasik algoritmalar, kural tabanlı kontroller ve insan denetimiyle birlikte kullanılmalıdır.

## 25. Genel Sonuç

Bu çalışmada farklı prompt tasarımlarının Akıllı Kampüs Rehberi sisteminin karar verme süreçlerine etkisini değerlendirmek için üç aşamalı bir deney planı hazırlanmıştır.

Basit prompt, temel kampüs bilgileri üzerinden yapay zekânın davranışını incelemeyi amaçlamaktadır.

Geliştirilmiş prompt, rol, bağlam, görev, kısıtlamalar ve çıktı formatı kullanarak daha sistematik yanıtlar elde etmeyi hedeflemektedir.

Üçüncü prompt ise önceki deneylerde belirlenen sorunları gidermek için doğrulama odaklı bir yaklaşım sunmaktadır.

Hangi promptun daha başarılı olduğu, gerçek deney çıktıları ve değerlendirme puanları elde edildikten sonra gerekçeleriyle açıklanacaktır.

Güvenilir bir yapay zekâ sistemi oluşturmak için yalnızca ayrıntılı promptlar kullanmak yeterli değildir. Üretilen yanıtların kaynak bilgilerle ve bağımsız algoritmalarla doğrulanması da gerekmektedir.

---

**YZP105 – Akıllı Kampüs Rehberi**

**Görev 3 – Prompt Mühendisliği ve Yapay Zekâ Güvenilirlik Deneyleri**
