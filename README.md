# YZP105 – Akıllı Kampüs Rehberi

## 1. Öğrenci Bilgileri

| Bilgi | Açıklama |
|---|---|
| Üniversite | Bartın Üniversitesi |
| Bölüm | Robotik ve Yapay Zekâ |
| Öğrenci | Ayşenur Aktürk |
| Öğrenci grubu | Tek |
| Öğrenci numarasının son rakamı | 7 |
| Kullanılan yapay zekâ aracı | ChatGPT |
| Başlangıç noktası | Giriş (G) |
| Hedef noktası | Laboratuvar (L) |
| Kapalı bağlantı | Asansör – Laboratuvar (A – L) |

## 2. Projenin Amacı

Bu projenin temel amacı, üniversite kampüsünde ziyaretçilere yol gösteren, yön tabelalarını tanıyan ve kullanıcıların sorularını cevaplayan bir yapay zekâ asistanının karar verme süreçlerini incelemektir.

Çalışma kapsamında yapay zekânın problem çözme yeteneği, algoritmik karar mekanizmaları, görüntü sınıflandırma performansı, prompt mühendisliği ve sistem güvenilirliği ayrıntılı olarak değerlendirilmektedir.

Tasarlanan sistemin yalnızca kullanıcı sorularına cevap vermesi değil, aynı zamanda doğru, güvenilir, açıklanabilir ve doğrulanabilir sonuçlar üretmesi amaçlanmaktadır.

## 3. Problem Tanımı

Üniversite kampüsüne ilk kez gelen öğrenciler ve ziyaretçiler, gitmek istedikleri birimlerin konumlarını bilmeyebilir. Ayrıca bazı bağlantıların geçici olarak kapatılması, kullanıcıların hedeflerine ulaşmasını zorlaştırabilir.

Akıllı Kampüs Rehberi, mevcut kampüs bağlantılarını değerlendirerek kullanıcıların hedeflerine en kısa geçerli rota üzerinden ulaşmalarını sağlamayı amaçlamaktadır.

Sistem ayrıca eksik hedef bilgilerini tespit etmeli, açıklayıcı sorular sormalı ve kampüs haritasında bulunmayan bilgileri uydurmamalıdır.

## 4. Kampüs Noktaları

| Sembol | Konum |
|---|---|
| G | Giriş |
| D | Danışma |
| A | Asansör |
| K | Kütüphane |
| L | Laboratuvar |
| O | Öğrenci İşleri |

## 5. Kampüs Bağlantıları

- G – D
- G – A
- D – K
- D – O
- A – L
- A – O
- K – L

Bütün bağlantılar çift yönlüdür ve her bağlantının maliyeti 1 adımdır. Listede bulunmayan bağlantılar mevcut değildir.

Öğrenci grubum tek olduğu için hedef noktam Laboratuvar (L), kapalı bağlantım ise A – L olarak belirlenmiştir.

## 6. Projenin Kapsamı

- Kampüsün graf veri yapısıyla modellenmesi.
- En kısa rota probleminin incelenmesi.
- Kapalı bağlantılar için alternatif rota oluşturulması.
- BFS ve DFS algoritmalarının karşılaştırılması.
- IF–THEN karar kurallarının geliştirilmesi.
- Tabela tanıma modelinin performansının değerlendirilmesi.
- Accuracy ve Precision değerlerinin hesaplanması.
- Güven skorlarının analiz edilmesi.
- İnsan kontrolü gerektiren durumların belirlenmesi.
- Basit ve gelişmiş promptların oluşturulması.
- Üç farklı prompt geliştirme aşamasının incelenmesi.
- Yapay zekâ halüsinasyonlarının değerlendirilmesi.
- Kişisel verilerin korunması.
- Güvenilir yapay zekâ sistemlerinin tasarlanması.

## 7. Kullanılan Yöntemler ve Teknolojiler

| Yöntem | Kullanım amacı |
|---|---|
| Graf teorisi | Kampüs noktaları arasındaki ilişkilerin modellenmesi |
| BFS | En kısa rotanın hesaplanması |
| DFS | Alternatif arama yönteminin değerlendirilmesi |
| IF–THEN | Kural tabanlı karar mekanizması |
| Accuracy | Modelin genel doğruluğunun ölçülmesi |
| Precision | Hedef sınıfın tahmin başarısının ölçülmesi |
| Recall | Gerçek hedef sınıfın tespit edilme başarısı |
| F1-Score | Precision ve Recall değerlerinin birlikte değerlendirilmesi |
| CNN | Görüntü tabanlı tabela tanıma |
| Transfer Learning | Önceden eğitilmiş modellerden yararlanma |
| Prompt Engineering | Yapay zekâ yanıtlarının iyileştirilmesi |
| Human-in-the-loop | İnsan denetiminin sağlanması |
| ChatGPT | Üretken yapay zekâ deneyleri |
| GitHub | Projenin belgelenmesi ve paylaşılması |

## 8. Projenin Temel Bulguları

| Değerlendirme | Sonuç |
|---|---|
| Normal rota | G → A → L |
| Normal rota maliyeti | 2 adım |
| Alternatif rota | G → D → K → L |
| Alternatif rota maliyeti | 3 adım |
| Adım maliyetindeki artış | %50 |
| En uygun algoritma | BFS |
| Modelin Accuracy değeri | %50 |
| Laboratuvar Precision değeri | %50 |
| Laboratuvar Recall değeri | %50 |
| Laboratuvar F1-Score değeri | %50 |
| Güven skoru eşiği | %80 |
| İnsan kontrolüne gönderilen örnekler | Örnek 4 ve Örnek 6 |
| Yüksek güvenli yanlış tahmin | Örnek 2 (%84) |

## 9. Önerilen Sistem Mimarisi

Akıllı Kampüs Rehberi için farklı yapay zekâ teknolojilerinin ve klasik algoritmaların birlikte kullanıldığı hibrit bir sistem önerilmektedir.

Sistemin çalışma aşamaları:

1. Kullanıcıdan soru veya tabela görüntüsü alınır.
2. Kullanıcının isteği analiz edilir.
3. Hedef noktasının geçerliliği kontrol edilir.
4. Kapalı bağlantılar belirlenir.
5. BFS algoritmasıyla en kısa rota hesaplanır.
6. Tabela görüntüleri CNN modeliyle sınıflandırılır.
7. Modelin güven skoru değerlendirilir.
8. Sonuçlar kampüs haritası ve karar kurallarıyla doğrulanır.
9. Belirsiz veya riskli sonuçlar insan kontrolüne gönderilir.
10. Kullanıcıya anlaşılır ve doğrulanabilir bir yanıt sunulur.

## 10. GitHub Depo İçeriği

| Dosya | Açıklama |
|---|---|
| README.md | Projenin amacı, kapsamı ve genel tanıtımı |
| rota_ve_kurallar.md | En kısa rota hesaplamaları, BFS ve DFS karşılaştırması, IF–THEN karar kuralları |
| model_analizi.md | Accuracy, Precision, güven skoru ve model performans analizleri |
| prompt_deneyleri.md | Prompt geliştirme aşamaları, gerçek yapay zekâ yanıtları ve karşılaştırmalar |
| bireysel_degerlendirme.md | Teorik sorular, güvenilirlik analizi ve bireysel değerlendirmeler |
| kanitlar/ | Yapay zekâ deneylerine ait ekran görüntüleri |

## 11. Projenin Güvenilirlik İlkeleri

- Kaynakta bulunmayan bilgiler üretilmemelidir.
- Kapalı bağlantılar rota hesaplamasında kullanılmamalıdır.
- Eksik hedef bilgisi karşısında açıklayıcı sorular sorulmalıdır.
- Yüksek güven skorları kesin doğruluk olarak değerlendirilmemelidir.
- Yapay zekâ çıktıları doğrulanmalıdır.
- Gerekli durumlarda insan denetimine başvurulmalıdır.
- Kullanıcıların kişisel verileri korunmalıdır.
- Gerçek deney sonuçları değiştirilmeden kaydedilmelidir.

## 12. Çalışmanın Sınırlılıkları

Bu proje teorik analiz, matematiksel hesaplamalar, algoritmik değerlendirmeler ve üretken yapay zekâ deneylerinden oluşmaktadır.

Gerçek bir yapay zekâ modeli eğitilmesi veya çalışan bir yazılım arayüzü geliştirilmesi projenin zorunlu kapsamına dahil değildir.

Tabela tanıma modelinin performansı yalnızca verilen altı test örneği üzerinden değerlendirilmektedir. Bu nedenle elde edilen sonuçlar daha büyük veri kümelerine doğrudan genellenmemelidir.

Prompt deneylerine ilişkin kesin başarı değerlendirmeleri, gerçek yapay zekâ çıktıları elde edildikten sonra yapılacaktır.

## 13. Genel Sonuç

Bu proje, yapay zekâ sistemlerinin yalnızca cevap üretme yeteneğine sahip olmasının yeterli olmadığını göstermeyi amaçlamaktadır.

Güvenilir bir kampüs rehberi oluşturmak için doğal dil işleme, graf algoritmaları, görüntü sınıflandırma, kural tabanlı karar mekanizmaları ve insan denetiminin birlikte kullanılması gerekmektedir.

Yapay zekânın ürettiği sonuçların doğrulanabilir olması, kullanıcı güvenliği ve sistemin sürdürülebilirliği açısından büyük önem taşımaktadır.

---

**YZP105 – Akıllı Kampüs Rehberi**

Bartın Üniversitesi | Robotik ve Yapay Zekâ
