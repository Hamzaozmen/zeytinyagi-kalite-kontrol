# zeytinyagi-kalite-kontrol
1-Oksidasyon ve Zeytinyağı Kalitesi
Oksidasyon, zeytinyağının hava ve diğer çevresel etkenlerle etkileşime girerek zamanla yapısının bozulmasına neden olan bir süreçtir. Bu süreç yağın tat, koku ve besin kalitesini olumsuz etkileyebilir.

Zeytinyağının oksidasyona karşı dayanıklılığını değerlendirmek için kullanılan göstergelerden biri OOT (Oksidasyon Başlangıç Sıcaklığı) değeridir. Genel olarak OOT değerinin yüksek olması, yağın oksidasyona karşı daha dayanıklı olduğunu gösterir.

Bu nedenle OOT ölçümlerinin incelenmesi, zeytinyağı kalitesinin değerlendirilmesi ve üretim sürecindeki değişimlerin takip edilmesi açısından önemlidir.

2-Veri Seti
Çalışmada R programlama dilinin qcr paketinde bulunan oxidation veri seti kullanılmıştır.

Veri seti, 50 üretim partisine ait ölçümlerden oluşmaktadır. Her partiden 5 ölçüm alınmış ve toplam 250 gözlem elde edilmiştir.
- oot: Oksidasyon başlangıç sıcaklığı.
- sample: Üretim partisini gösteren numara.

 3. Kullanılan İstatistiksel Yöntemler
Zirai bilimlerde üretim ve kalite değerlendirmelerinde kullanılan istatistiksel yöntemlerden yararlanılarak veri seti analiz edilmiştir.

Çalışmada şu yöntemler uygulanmıştır:
- Tanımlayıcı İstatistikler: Ölçümlerin ortalama, standart sapma ve değişim aralıkları incelenmiştir.
- Kontrol Grafikleri (X̄ ve R): Üretim partilerinin ortalamaları ve ölçümlerdeki değişkenlik değerlendirilmiştir.
- Spearman Korelasyonu: Üretim sırası ile OOT değerleri arasındaki ilişki incelenmiştir.
- Welch t-Testi: İlk ve sonraki üretim partilerinin ortalamaları karşılaştırılmıştır.
- Shapiro-Wilk Testi: Ölçümlerin normal dağılıma uygunluğu incelenmiştir.

- ## 4. Genel Değerlendirme

Yapılan analizlerde, üretim ilerledikçe zeytinyağının oksidasyona karşı dayanıklılığında belirgin bir düşüş olduğu görülmüştür. Bu durum, üretim sürecinde incelenmesi gereken bir değişime işaret etmektedir.

Ancak önemli olan yalnızca bu değişimi tespit etmek değil, değişime neyin neden olduğunu da anlamaktır. Kullanılan ham madde, üretim koşulları veya farklı üretim uygulamaları bu durumun araştırılmasında değerlendirilebilir.

Bu nedenle elde edilen sonuçlar, üretim sürecinin daha ayrıntılı incelenmesi ve kaliteyi etkileyen faktörlerin belirlenmesi gerektiğini göstermektedir.
