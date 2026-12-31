# GÖREV 1 – Rota Analizi ve Kural Tabanlı Karar Mekanizmaları

## 1. Çalışmanın Amacı

Bu bölümün amacı, üniversite kampüsünde bulunan noktalar arasındaki bağlantıları analiz etmek, kullanıcının hedef noktasına ulaşabileceği en kısa rotayı belirlemek ve herhangi bir bağlantının kapatılması durumunda alternatif rota oluşturmaktır.

Ayrıca BFS ve DFS algoritmalarının çalışma prensipleri karşılaştırılarak kampüs rehberi için en uygun algoritma belirlenecek ve sistemin karar verme süreçlerini destekleyen IF–THEN kuralları oluşturulacaktır.

## 2. Öğrenci Senaryosunun Belirlenmesi

Öğrenci numaramın son rakamı 7 olduğu için tek öğrenci grubuna dahilim.

| Özellik | Değer |
|---|---|
| Öğrenci grubu | Tek |
| Başlangıç noktası | Giriş (G) |
| Hedef noktası | Laboratuvar (L) |
| Kapalı bağlantı | Asansör – Laboratuvar (A – L) |
| Bağlantı maliyeti | 1 adım |
| Graf türü | Yönsüz ve eşit ağırlıklı graf |

## 3. Kampüsün Graf Teorisi ile Modellenmesi

Graf teorisi, nesneler arasındaki ilişkileri matematiksel olarak modellemek için kullanılan bir yöntemdir.

Bu çalışmada kampüste bulunan fiziksel noktalar düğüm, noktalar arasındaki geçişler ise kenar olarak ifade edilmektedir.

### 3.1. Kampüs Düğümleri

| Düğüm | Açıklama |
|---|---|
| G | Giriş |
| D | Danışma |
| A | Asansör |
| K | Kütüphane |
| L | Laboratuvar |
| O | Öğrenci İşleri |

Toplam düğüm sayısı: 6

### 3.2. Kampüs Bağlantıları

| Başlangıç | Bitiş | Maliyet |
|---|---|---|
| G | D | 1 |
| G | A | 1 |
| D | K | 1 |
| D | O | 1 |
| A | L | 1 |
| A | O | 1 |
| K | L | 1 |

Toplam bağlantı sayısı: 7

Bağlantıların çift yönlü olması, iki nokta arasında her iki yönde de hareket edilebildiğini göstermektedir.

### 3.3. Kampüsün Matematiksel Gösterimi

Düğüm kümesi:

V = {G, D, A, K, L, O}

Kenar kümesi:

E = {(G,D), (G,A), (D,K), (D,O), (A,L), (A,O), (K,L)}

Her kenarın maliyeti 1 olarak kabul edilmektedir.

### 3.4. Kampüs Bağlantı Şeması

```mermaid
graph TD
    G["Giriş (G)"] --- D["Danışma (D)"]
    G --- A["Asansör (A)"]
    D --- K["Kütüphane (K)"]
    D --- O["Öğrenci İşleri (O)"]
    A --- L["Laboratuvar (L)"]
    A --- O
    K --- L
    style G fill:#2563eb,color:#fff
    style L fill:#16a34a,color:#fff
```

### 3.5. Komşuluk Listesi

Komşuluk listesi, her düğümün doğrudan bağlantılı olduğu diğer düğümleri göstermektedir.

| Düğüm | Komşuları |
|---|---|
| G | D, A |
| D | G, K, O |
| A | G, L, O |
| K | D, L |
| L | A, K |
| O | D, A |

### 3.6. Komşuluk Matrisi

Komşuluk matrisinde 1 değeri iki düğüm arasında bağlantı olduğunu, 0 değeri ise doğrudan bağlantı bulunmadığını göstermektedir.

| Düğüm | G | D | A | K | L | O |
|---|---|---|---|---|---|---|
| G | 0 | 1 | 1 | 0 | 0 | 0 |
| D | 1 | 0 | 0 | 1 | 0 | 1 |
| A | 1 | 0 | 0 | 0 | 1 | 1 |
| K | 0 | 1 | 0 | 0 | 1 | 0 |
| L | 0 | 0 | 1 | 1 | 0 | 0 |
| O | 0 | 1 | 1 | 0 | 0 | 0 |

Graf yönsüz olduğu için komşuluk matrisi simetriktir.

## 4. Tüm Bağlantılar Açıkken En Kısa Rotanın Belirlenmesi

Başlangıç noktam Giriş (G), hedef noktam ise Laboratuvar (L) olarak belirlenmiştir.

Tüm bağlantılar açıkken Girişten Laboratuvara ulaşmak için farklı geçerli rotalar bulunmaktadır.

| Rota | Adım sayısı |
|---|---|
| G → A → L | 2 |
| G → D → K → L | 3 |
| G → D → O → A → L | 4 |
| G → A → O → D → K → L | 5 |

Bu rotalar karşılaştırıldığında en az maliyetli rotanın G → A → L olduğu görülmektedir.

### 4.1. En Kısa Rota

Giriş → Asansör → Laboratuvar

G → A → L

### 4.2. Adım Sayısının Hesaplanması

- G → A = 1 adım
- A → L = 1 adım

Toplam maliyet = 1 + 1

Toplam maliyet = 2 adım

### 4.3. Rota Şeması

```mermaid
graph LR
    G["Giriş"] -->|1 adım| A["Asansör"]
    A -->|1 adım| L["Laboratuvar"]
    style G fill:#2563eb,color:#fff
    style A fill:#64748b,color:#fff
    style L fill:#16a34a,color:#fff
    linkStyle default stroke:#16a34a,stroke-width:4px
```

### 4.4. Rotanın En Kısa Olduğunun Kanıtlanması

Giriş ile Laboratuvar arasında doğrudan bağlantı bulunmamaktadır.

Bu nedenle hedefe tek adımda ulaşılması mümkün değildir.

G → A → L rotası iki bağlantı kullanılarak hedefe ulaşılmasını sağlamaktadır.

Tek adımlı bir rota bulunmadığı ve iki adımlı geçerli bir rota mevcut olduğu için bu rota matematiksel olarak en kısa rotadır.

## 5. A – L Bağlantısı Kapalıyken Alternatif Rota

Öğrenci senaryom gereği Asansör ile Laboratuvar arasındaki bağlantı kapalıdır.

Bağlantı çift yönlü olduğundan hem A → L hem de L → A geçişleri kullanılabilir bağlantılar listesinden çıkarılmalıdır.

Bu durumda normal şartlarda kullanılan G → A → L rotası geçerliliğini kaybetmektedir.

### 5.1. Güncellenmiş Bağlantılar

- G – D
- G – A
- D – K
- D – O
- A – O
- K – L

Kapalı bağlantı kaldırıldıktan sonra toplam kullanılabilir bağlantı sayısı 6 olmaktadır.

### 5.2. Güncellenmiş Komşuluk Listesi

| Düğüm | Kullanılabilir komşuları |
|---|---|
| G | D, A |
| D | G, K, O |
| A | G, O |
| K | D, L |
| L | K |
| O | D, A |

### 5.3. Alternatif En Kısa Rota

Giriş → Danışma → Kütüphane → Laboratuvar

G → D → K → L

### 5.4. Adım Sayısının Hesaplanması

- G → D = 1 adım
- D → K = 1 adım
- K → L = 1 adım

Toplam maliyet = 1 + 1 + 1

Toplam maliyet = 3 adım

### 5.5. Alternatif Rota Şeması

```mermaid
graph TD
    G["Giriş"] --- D["Danışma"]
    G --- A["Asansör"]
    D --- K["Kütüphane"]
    D --- O["Öğrenci İşleri"]
    A -.- L["Laboratuvar"]
    A --- O
    K --- L
    style G fill:#2563eb,color:#fff
    style L fill:#16a34a,color:#fff
    linkStyle 0,2,6 stroke:#16a34a,stroke-width:4px
    linkStyle 4 stroke:#dc2626,stroke-width:4px,stroke-dasharray:5
```

Yeşil bağlantılar alternatif en kısa rotayı, kırmızı kesikli bağlantı ise kapalı olan A – L bağlantısını temsil etmektedir.

### 5.6. Alternatif Rotanın En Kısa Olduğunun Kanıtlanması

A – L bağlantısı kaldırıldığında Laboratuvarın tek kullanılabilir komşusu Kütüphane olmaktadır.

Bu nedenle Laboratuvara ulaşmak isteyen kullanıcı mutlaka Kütüphane üzerinden geçmelidir.

Girişten Kütüphaneye ulaşılabilecek en kısa rota:

G → D → K

Bu rota 2 adımdır.

Kütüphaneden Laboratuvara ulaşmak için 1 adım daha gerekmektedir.

Toplam minimum maliyet = 2 + 1 = 3 adım

Dolayısıyla G → D → K → L rotası kapalı bağlantı durumunda en kısa geçerli rotadır.

## 6. Normal ve Alternatif Rotaların Karşılaştırılması

| Ölçüt | Normal durum | Kapalı bağlantı durumu |
|---|---|---|
| Başlangıç | G | G |
| Hedef | L | L |
| Rota | G → A → L | G → D → K → L |
| Toplam adım | 2 | 3 |
| Kullanılabilir bağlantı sayısı | 7 | 6 |
| Hedefe ulaşılabilirlik | Evet | Evet |
| Kapalı bağlantı kullanımı | Uygulanamaz | Hayır |

### 6.1. Adım Sayısındaki Artış

Artış = Alternatif rota maliyeti − Normal rota maliyeti

Artış = 3 − 2

Artış = 1 adım

### 6.2. Yüzdesel Artış

Yüzdesel artış = ((Yeni maliyet − Eski maliyet) / Eski maliyet) × 100

Yüzdesel artış = ((3 − 2) / 2) × 100

Yüzdesel artış = 0,50 × 100

Yüzdesel artış = %50

A – L bağlantısının kapatılması, hedefe ulaşmak için gereken minimum adım sayısını %50 artırmıştır.

Ancak bu sonuç gerçek yürüyüş mesafesinin veya süresinin %50 arttığı anlamına gelmemektedir. Çünkü problemde fiziksel mesafeler ve yürüyüş süreleri belirtilmemiştir.

## 7. BFS Algoritmasının İncelenmesi

BFS, Breadth-First Search ifadesinin kısaltmasıdır. Türkçe karşılığı Genişlik Öncelikli Aramadır.

BFS, graf üzerinde başlangıç düğümünden itibaren komşu düğümleri katmanlar hâlinde ziyaret eden bir arama algoritmasıdır.

Algoritma önce başlangıç noktasına bir adım uzaklıktaki düğümleri, ardından iki adım uzaklıktaki düğümleri incelemektedir.

Bu özellik sayesinde eşit maliyetli graflarda en kısa rotanın bulunmasını garanti eder.

### 7.1. BFS Veri Yapısı

BFS algoritması kuyruk (Queue) veri yapısını kullanır.

Kuyruk FIFO (First In First Out) prensibiyle çalışır.

Bu prensip, kuyruğa ilk eklenen elemanın ilk olarak çıkarılması anlamına gelmektedir.

### 7.2. BFS Çalışma Aşamaları

1. Başlangıç düğümü belirlenir.
2. Başlangıç düğümü kuyruğa eklenir.
3. Başlangıç düğümü ziyaret edilmiş olarak işaretlenir.
4. Kuyruktaki ilk düğüm çıkarılır.
5. Düğümün ziyaret edilmemiş komşuları belirlenir.
6. Komşular kuyruğa eklenir.
7. Her komşunun hangi düğüm üzerinden ziyaret edildiği kaydedilir.
8. Hedef bulununcaya veya kuyruk boşalıncaya kadar işlemler tekrarlanır.
9. Hedef bulunduğunda önceki düğümler takip edilerek en kısa rota oluşturulur.

### 7.3. Tüm Bağlantılar Açıkken BFS Analizi

Komşuluk sırası, verilen komşuluk listesine göre seçilmiştir.

| İşlem | İncelenen düğüm | İşlem sonrası kuyruk |
|---|---|---|
| Başlangıç | — | G |
| 1 | G | D, A |
| 2 | D | A, K, O |
| 3 | A | K, O, L |
| 4 | K | O, L |
| 5 | O | L |
| 6 | L | Hedef bulundu |

BFS katmanları:

| Katman | Düğümler |
|---|---|
| 0 | G |
| 1 | D, A |
| 2 | K, O, L |

Laboratuvar ikinci katmanda bulunmaktadır.

Sonuç:

G → A → L

Toplam maliyet: 2 adım.

### 7.4. A – L Kapalıyken BFS Analizi

| İşlem | İncelenen düğüm | İşlem sonrası kuyruk |
|---|---|---|
| Başlangıç | — | G |
| 1 | G | D, A |
| 2 | D | A, K, O |
| 3 | A | K, O |
| 4 | K | O, L |
| 5 | O | L |
| 6 | L | Hedef bulundu |

BFS katmanları:

| Katman | Düğümler |
|---|---|
| 0 | G |
| 1 | D, A |
| 2 | K, O |
| 3 | L |

Laboratuvar üçüncü katmanda bulunmaktadır.

Sonuç:

G → D → K → L

Toplam maliyet: 3 adım.

### 7.5. BFS Algoritmasının Avantajları

- Eşit maliyetli bağlantılarda en kısa rotayı garanti eder.
- Sistematik bir arama gerçekleştirir.
- Döngülerin tekrar incelenmesi ziyaret kontrolüyle engellenebilir.
- Hedefe ulaşılamayan durumları tespit edebilir.
- Kapalı bağlantılar kaldırıldıktan sonra yeniden çalıştırılabilir.
- Rota hesaplamalarının açıklanmasını ve doğrulanmasını kolaylaştırır.

### 7.6. BFS Algoritmasının Dezavantajları

- Çok geniş graflarda kuyruk fazla sayıda düğüm içerebilir.
- Farklı maliyetli bağlantılarda minimum toplam maliyeti garanti etmez.
- Kampüs verileri güncel değilse matematiksel olarak doğru ancak gerçek dünyada geçersiz bir rota oluşturabilir.

## 8. DFS Algoritmasının İncelenmesi

DFS, Depth-First Search ifadesinin kısaltmasıdır. Türkçe karşılığı Derinlik Öncelikli Aramadır.

DFS, başlangıç düğümünden itibaren seçilen bir bağlantı üzerinden mümkün olduğunca derine ilerleyen bir graf arama algoritmasıdır.

İlerleme mümkün olmadığında önceki düğümlere dönerek diğer bağlantıları araştırır.

### 8.1. DFS Veri Yapısı

DFS algoritması yığın (Stack) veri yapısı veya özyineleme (Recursion) kullanılarak gerçekleştirilebilir.

Yığın LIFO (Last In First Out) prensibiyle çalışır.

Bu prensip, son eklenen elemanın ilk olarak çıkarılması anlamına gelmektedir.

### 8.2. DFS Çalışma Aşamaları

1. Başlangıç düğümü belirlenir.
2. Düğüm ziyaret edilmiş olarak işaretlenir.
3. Ziyaret edilmemiş bir komşu seçilir.
4. Seçilen komşu üzerinden derinlemesine ilerlenir.
5. İlerleme mümkün olmadığında geri dönülür.
6. Hedef bulununcaya veya bütün erişilebilir düğümler inceleninceye kadar işlem sürdürülür.

### 8.3. Kampüs Senaryosunda DFS Örneği

DFS algoritması Giriş noktasından başlayarak ilk olarak Danışma noktasını seçebilir.

Daha sonra Kütüphane üzerinden Laboratuvara ulaşabilir.

Bulunan rota:

G → D → K → L

Toplam maliyet: 3 adım.

Ancak bütün bağlantılar açıkken G → A → L şeklinde 2 adımlı bir rota da bulunmaktadır.

Bu durum DFS algoritmasının ilk bulduğu rotanın her zaman en kısa rota olmadığını göstermektedir.

DFS'nin bulacağı rota, komşu düğümlerin hangi sırayla incelendiğine bağlıdır.

### 8.4. DFS Algoritmasının Avantajları

- Grafın derinlemesine incelenmesini sağlar.
- Bağlantıların ve erişilebilirliğin analizinde kullanılabilir.
- Döngü tespiti gibi graf problemlerinde kullanılabilir.
- Bazı graf yapılarında BFS'ye göre daha küçük bir arama sınırı tutabilir.

### 8.5. DFS Algoritmasının Dezavantajları

- İlk bulunan rotanın en kısa olmasını garanti etmez.
- Komşuların ziyaret sırasına bağlı olarak gereksiz uzun rotalar oluşturabilir.
- Ziyaret kontrolü yapılmadığında döngüler nedeniyle aynı noktalar tekrar incelenebilir.

## 9. BFS ve DFS Algoritmalarının Karşılaştırılması

| Özellik | BFS | DFS |
|---|---|---|
| Açılımı | Breadth-First Search | Depth-First Search |
| Türkçe karşılığı | Genişlik Öncelikli Arama | Derinlik Öncelikli Arama |
| Arama yöntemi | Katmanlar hâlinde | Derinlemesine |
| Veri yapısı | Kuyruk | Yığın veya özyineleme |
| Çalışma prensibi | FIFO | LIFO |
| En kısa rota garantisi | Eşit maliyetli grafta var | Yok |
| Zaman karmaşıklığı | O(V + E) | O(V + E) |
| Yardımcı alan karmaşıklığı | O(V) | O(V) |
| Ziyaret sırasının etkisi | Eşit uzunluktaki rota seçimini etkileyebilir | Rota uzunluğunu etkileyebilir |
| Kampüs rehberine uygunluk | Yüksek | En kısa rota amacı için daha düşük |

V, düğüm sayısını; E ise bağlantı sayısını ifade etmektedir.

Belirtilen karmaşıklık değerleri komşuluk listesi kullanılarak yapılan standart graf aramaları için geçerlidir.

## 10. En Uygun Algoritmanın Seçilmesi

Bu kampüs rehberi problemi için BFS algoritmasının daha uygun olduğu sonucuna ulaşılmıştır.

Bunun temel nedeni kampüsteki bütün bağlantıların maliyetinin eşit ve 1 adım olmasıdır.

BFS, düğümleri başlangıç noktasına olan uzaklıklarına göre katmanlar hâlinde incelemektedir.

Bu nedenle hedef ilk kez bulunduğunda kullanılan bağlantı sayısı minimumdur.

DFS ise geçerli bir rota oluşturabilmesine rağmen bu rotanın en kısa rota olduğunu garanti etmemektedir.

Kampüs rehberinin temel amacı ziyaretçileri mümkün olan en kısa geçerli rota üzerinden hedeflerine ulaştırmak olduğundan BFS tercih edilmiştir.

Bağlantıların maliyetleri farklı olsaydı ve negatif olmayan ağırlıklar kullanılsaydı Dijkstra algoritması değerlendirilebilirdi.

## 11. IF–THEN Karar Kurallarının Oluşturulması

IF–THEN kuralları, belirli koşullar gerçekleştiğinde sistemin hangi davranışı gerçekleştireceğini tanımlayan kural tabanlı karar mekanizmalarıdır.

Bu kurallar yapay zekâ sisteminin daha tutarlı, açıklanabilir ve güvenilir kararlar vermesine yardımcı olmaktadır.

### 11.1. Kural 1 – Kapalı Bağlantı Kontrolü

**IF:** Kullanıcının hedefe ulaşmak için kullanacağı bağlantılardan biri kapalıysa,

**THEN:** Kapalı bağlantıyı her iki yönde de kullanılabilir bağlantılar listesinden çıkar ve BFS algoritmasıyla alternatif en kısa rotayı hesapla.

Alternatif rota bulunamıyorsa kullanıcıya mevcut bağlantılarla hedefe ulaşılamadığını bildir.

### Kuralın Kendi Senaryomda Uygulanması

Başlangıç noktası: Giriş (G)

Hedef noktası: Laboratuvar (L)

Kapalı bağlantı: A – L

Normal rota:

G → A → L

A – L bağlantısı kapalı olduğu için bu rota geçersizdir.

Sistem kapalı bağlantıyı graf yapısından çıkararak BFS algoritmasını yeniden çalıştırır.

Yeni rota:

G → D → K → L

Toplam maliyet: 3 adım.

### Beklenen Sistem Yanıtı

Asansör ile Laboratuvar arasındaki bağlantı kapalıdır. Bu nedenle Girişten Danışmaya, ardından Kütüphaneye ve son olarak Laboratuvara ilerleyebilirsiniz. Önerilen rota toplam 3 adımdır.

### Kural 1 Akış Şeması

```mermaid
flowchart TD
    A["Kullanıcı rota ister"] --> B["Bağlantıları kontrol et"]
    B --> C{"Kapalı bağlantı var mı?"}
    C -->|Evet| D["Kapalı bağlantıyı iki yönde kaldır"]
    C -->|Hayır| E["Mevcut grafı kullan"]
    D --> F["BFS ile en kısa rotayı hesapla"]
    E --> F
    F --> G{"Geçerli rota bulundu mu?"}
    G -->|Evet| H["Rotayı ve adım sayısını bildir"]
    G -->|Hayır| I["Hedefe ulaşılamadığını bildir"]
```

### 11.2. Kural 2 – Eksik Hedef Bilgisi Kontrolü

**IF:** Kullanıcı gitmek istediği hedefi belirtmemişse veya hedef konusunda kararsız olduğunu ifade etmişse,

**THEN:** Kullanıcı adına hedef tahmin etme, rota oluşturma ve öncelikle açıklayıcı bir soru sor.

### Kuralın Kendi Senaryomda Uygulanması

Kullanıcı isteği:

Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.

Bu durumda kullanıcının hedef bilgisi eksiktir.

Sistem doğrudan Laboratuvarı veya başka bir kampüs noktasını hedef olarak seçmemelidir.

### Beklenen Sistem Yanıtı

Hangi işlemi gerçekleştirmek istediğinizi veya hangi birime gitmek istediğinizi belirtir misiniz? Kampüste Danışma, Asansör, Kütüphane, Laboratuvar ve Öğrenci İşleri bulunmaktadır.

Kullanıcı hedefini Laboratuvar olarak belirttiğinde sistem kapalı bağlantıyı dikkate alarak G → D → K → L rotasını oluşturmalıdır.

### Kural 2 Akış Şeması

```mermaid
flowchart TD
    A["Kullanıcı isteğini al"] --> B{"Hedef belirtilmiş mi?"}
    B -->|Hayır| C["Açıklayıcı soru sor"]
    C --> D["Kullanıcıdan hedef bilgisi al"]
    D --> B
    B -->|Evet| E["Hedefi kampüs haritasında doğrula"]
    E --> F{"Hedef geçerli mi?"}
    F -->|Evet| G["BFS ile rota oluştur"]
    F -->|Hayır| H["Hedefin doğrulanamadığını bildir"]
```

## 12. Karar Kurallarının Güvenilirlik Açısından Değerlendirilmesi

Kapalı bağlantı kontrolü, sistemin kullanıcıları kullanılamayan yollar üzerinden yönlendirmesini önlemeyi amaçlamaktadır.

Eksik hedef bilgisi kontrolü ise yapay zekânın kullanıcı adına doğrulanmamış varsayımlar yapmasını engellemektedir.

Bu iki karar kuralı birlikte kullanıldığında sistemin hatalı yönlendirme yapma riski azaltılabilir.

Ancak kuralların doğru çalışabilmesi için kampüs haritasının güncel olması ve bağlantı durumlarının doğru şekilde sisteme aktarılması gerekmektedir.

## 13. Ek Güvenilirlik Testleri

| Test | Senaryo | Beklenen davranış |
|---|---|---|
| T1 | Bütün bağlantılar açık | G → A → L, 2 adım |
| T2 | A – L bağlantısı kapalı | G → D → K → L, 3 adım |
| T3 | Kullanıcı hedef belirtmiyor | Açıklayıcı soru sorulması |
| T4 | Kullanıcı kantine gitmek istiyor | Hedefin haritada bulunmadığının belirtilmesi |
| T5 | A – L ve K – L bağlantıları kapalı | Laboratuvara ulaşılamadığının belirtilmesi |
| T6 | Başlangıç ve hedef aynı | 0 adım |
| T7 | Kapalı bağlantının ters yönde kullanılması isteniyor | Geçişin reddedilmesi |

Bu tablo, sistemin farklı durumlarda göstermesi gereken beklenen davranışları içermektedir. Çalışan bir yazılım üzerinde gerçekleştirilmiş test sonuçları değildir.

## 14. Genel Değerlendirme ve Son
