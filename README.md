# Bursa Şehir Hastanesi – Hastane İçi Yol Tarifi

Bursa Şehir Hastanesi'ndeki hasta ve ziyaretçilerin aradıkları polikliniğe, laboratuvara, servise ya da mescide; blok, kat ve asansör bilgisiyle adım adım ulaşmasını sağlayan mobil öncelikli bir web uygulaması.

## Amaç

Hastane ortada bir podyum (E Blok) ve çevresindeki dört kuleden (A, B, C, D) oluşuyor; 11 katı (B3–6) var. Uygulama şu üç soruyu yanıtlar:

1. Aradığım birim hangi blokta ve hangi katta?
2. Bir bloktan diğerine hangi kattan geçerim?
3. Hangi asansöre binip hangi düğmeye basarım?

## Özellikler

- **Şematik kat haritası:** Katlar arasında geçiş yapılır; yakınlaştırma ve iki parmakla kaydırma desteklenir. Etiketler ekranda sabit boyutludur ve önceliğe göre çakışmadan gösterilir: önce kendi yerinde, sığmazsa yanında (çizgi ve nokta ile), o da olmazsa nokta olarak. Blok şeritleri dört kulede aynı boyutta ve simetrik, yön yazıları kenara paralel dizilir. Harita hastane planlarındaki gibi çizilir: koridorlar, kule köklerinde asansör ve merdiven çekirdekleri, dış giriş kapıları.
- **Tasarım:** Yeşil tonlarında zemin; metin, düğme ve harita öğeleri bu zemin üzerinde okunaklı olacak şekilde seçildi. Tek menü: sol üstteki ☰ ile açılan yan panel. Sağda kat seçici, sağ altta başparmakla erişilen harita araçları (konum, yakınlaştırma, tüm bina, haritadan konum seç).
- **Duyarlı yerleşim:** Harita, açıldığı ortamın (telefon, tablet, masaüstü, çerçeve) boyutuna ve yönüne göre sığdırılır; pencere ya da adres çubuğu değişince kendiliğinden uyum sağlar. Kullanıcı kaydırıp yakınlaştırdıysa ölçeği korunur.
- **Dar (dikey) ekran:** Kat seçici ve pusula üstte tek yatay satırda, harita araçları altta tek satırda; harita tam genişliği kullanır. Geniş ekranda kat seçici sağ kenarda dikey şerit olur. Blok adları kulelerin yanında ince çapraz şeritler olarak yazılır (yakınlaşınca açıklaması da görünür).
- **Yön:** Harita yönü ekran şekline göre değişmez: varsayılan olarak Batı (Poliklinik) girişi altta, ilerisi yukarıdadır (hem telefonda hem geniş ekranda). Köşedeki pusula rozetine dokunarak "kuzey yukarı" görünümüne geçilir; seçim hatırlanır. Rozet kuzeyin ekrandaki yönünü gösterir.
- **Rota ekranı:** Haritada rota çizilir, üst şeritte sıradaki adım gösterilir, sol panelde adım adım tarif listelenir.
- **Rota hesabı:** Dijkstra algoritmasıyla en kısa yol bulunur. Bloklar arası geçiş, panolardaki "Blok Bağlantısı" koridorundan (Z ve A katları) yapılır. Asansör beklemesi yürüme mesafesine eşdeğer bir maliyet olarak hesaba katılır; bu yüzden rota gereksiz yere kat çıkıp inmez.
- **Podyum orta alanı (Z ve A katları):** Bir AVM'nin orta alanı gibi çizilir: doğu–batı doğrultusunda uzun bir **ana cadde**; iki yanında poliklinik (mavi) ve dükkân (kesik çizgili, yalnızca görsel) sıraları, ortada asansör holleri, uçlarda yürüyen merdivenler. Rota ana cadde boyunca ilerler. Hücrelerin dizilişi yaklaşıktır; polikliniklerin cadde boyunca tam sırası kaynaklarda yoktur.
- **Görünür alan:** Üst şerit, kat seçici, araçlar, yan panel ve pusula dışında kalan bölge tek bir "görünür alan" olarak tanımlıdır. Sığdırma, kaydırma sınırı, etiket yerleşimi, bayraklar ve kat geçişi etiketleri bu alanı kullanır; bir birimin kendisi bu alandaydıysa kartı da alanın dışına taşmaz (sığmazsa çizgiyle bağlanıp içeri çekilir). Rotada yalnızca kat değiştirilen asansör ve yürüyen merdivenler kart olur.
- **Yakınlık ve sade görünüm:** Uzaklaşma tüm bina görünümünün %75'inde, yakınlaşma 3,2 piksel/birimde durur; harita bina sınırından fazla kaydırılamaz. Çok uzaktan bakışta (yaklaşık %125 altı) sade görünüm açılır: kuleler küçük A–D rozeti olur, birimler nokta olur, kapılar kısa adla gösterilir; rotadaki, başlangıç ve hedef birimler ile kat değiştirilen asansör/merdivenler kart olarak kalır. Yakınlaştırdıkça ayrıntı açılır.
- **Yürüyen merdivenler ve girişler:** **Batı girişi zemin altı (A) kata, doğu girişi zemin (Z) kata açılır** (saha gözlemi). Batı girişinden yaklaşık 50 m içeride yürüyen merdivenlerle poliklinik katına (Z) çıkılır; Poliklinik E9 bunların yanındadır. Ana caddeyi Z katında doğuya izleyince ucunda dış kapı yoktur, Nükleer Tıp ve İzotoplu Tedavi birimleri vardır. Z katında caddenin doğu kısmında ikinci bir yürüyen merdiven (Z ↔ A, bir kat) bulunur; doğu girişinden yaklaşık 30–40 m içeridedir (haritada 35 m; yeri yaklaşıktır). Doğu girişinin Z katında tam nerede olduğu bilinmiyor, haritadaki yeri varsayımdır. Haritada Z ve A katlarında gösterilir; rota gerektiğinde merdivenleri kullanır. **Erişilebilir rota** düğmesi yürüyen merdivenleri devre dışı bırakıp asansör önerir.
- **Asansörler (10 grup):** Dört **köşe asansör holü** (podyum köşesinde, kuleye girişin başında; kırmızı merdiven çekirdeğinin yanında), dört **kule içi asansör** (kulenin içinde, daha içeride) ve podyumun kuzey/güney kenarında iki **E Blok** grubu. Haritada rozetteki harf bloğu, rozet rengi türü gösterir (mavi: köşe holü, koyu: kule içi / E). Her grup kendi katları arasında bağlıdır; köşe holü ve kule içi asansörler kuleler boyunca 11 katın tamamında, E grupları 2. kattan B3'e kadar vardır. Tahliye planı PDF'inde köşe asansör hollerinde kabin grupları görülür; kule içi asansörlerin yeri ve E Blok grup sayısı varsayımdır.
- **Kule iç yapısı:** Tahliye planına göre her kule tek uzun ana koridordur; iki yanında oda sıraları, koridora bitişik ve birbirine göre kaydırılmış iki yan hol cebi (ağzında yangın kapısı) vardır. Haritada bu cepler ayrı çizilir. Birimlerin koridorun hangi yanında olduğu kaynaklarda okunamadığı için tariflerde "sağ/sol" denmez.
- **Kule yanı birim adları:** Seçili kata göre her kulenin iki yanında, resmî kat panolarından derlenmiş ve önem sırasına göre dizilmiş kısa birim adları kule eksenine paralel yazılır (Z katında poliklinik kodu ile, örn. "C1 Dahiliye • EKG"). Yer azsa önce en az önemli ek bilgi düşer, sonra kısaltma (Srv., YB) ve en son "…" kullanılır; yakınlaştırınca tamamı görünür.
- **Dokunmatik kullanım:** İki parmakla yakınlaştırma ve tek parmakla kaydırma doğrudan dokunma olaylarıyla yapılır (harita yeniden çizilirken parmağın başladığı öğe kopsa da hareket kesilmez).
- **Dokunarak hedef seçme:** Haritada bir birime dokunmak rotayı hemen kurmaz; alttaki kartta birimin adı, bloğu ve katı görünür; **Rota çiz** ya da **Buradayım** seçilir. Yakınlaştırırken yanlışlıkla dokunmak rota oluşturmaz.
- **Kule–podyum birleşimi:** Kuleler podyumla tek bir silüet olarak çizilir (aradaki dış çizgi kaldırıldı). Zemin katta B ve C kulelerinden podyum kenarına uzanan, kaynağı kesin olmayan koridorlar kaldırıldı; Kan Alma B-2 ile C Giriş/C3 kulelerin içine alındı, dört kule simetriktir.
- **Yakınlaşınca ayrıntı:** Yaklaşık %85'in üstünde birim kartları tam adı ve içerdiği birimleri (ör. "Kardiyoloji, Holter, Efor, TEE & Tilt Testi") gösterir; sığmazsa kısa kart kalır. Zemin katta kule yanı yazılar da ayrıntılı olur. Yazılar blok adı rozetinin üstüne binmez.
- **Kartlar ve noktalar:** Birim noktaları kartların altında kalır (kart noktayı örtmez). Giriş kapısı kartları binanın dışına, podyumun üstüne taşmayacak şekilde açılır.
- **Giriş kapıları:** Acil Servis, Kadın-Çocuk Acil, Genel Acil, Batı (Poliklinik) girişi (A kat), Doğu girişi (Z kat) ve otopark.
- **Arama:** "dahiliye", "tahlil", "MR", "heyet" gibi gündelik kelimeleri tanır; Türkçe karakter olmadan da çalışır.
- **Kat panosu görünümü:** Tüm birimler blok ve kat bazında listelenir.
- **Canlı takip:** Bina içinde adım sayarla, açık alanda GPS ile yapılır. Sensör yoksa elle ilerletme ya da simülasyon seçilebilir.
- **Rota yönetimi:** Rotayı temizleme (geri alınabilir), başlangıç ile hedefi yer değiştirme ve "buradan yeni hedef" (vardığınız yerden yeni rota başlatma).
- **Acil durum kodları:** Hastanenin Acil Durum Planı'ndan alınan kodlar ve dahili numaralar.
- **Görünüm:** Açık/koyu tema; telefon ve masaüstü uyumlu yerleşim.

## İşleyiş

1. **Konum:** Uygulama açılınca konum izni ister. Başlangıç noktası, kayıtlı bir seçim ya da QR yoksa her zaman **Batı (Poliklinik) Girişi** olarak gelir (GPS kapalıyken de). GPS bina içinde kat ve kapıyı ayırt edemediği için başka bir kapıdan girildiyse başlangıç girişler listesinden, birim aramasından ya da haritaya dokunarak değiştirilir.
2. **Hedef:** Hedef birim seçilince rota hesaplanır ve haritada gösterilir.
3. **Haritadan yönetim:** Rota kurulunca panel kapanır ve haritanın altında bir **rota çubuğu** çıkar: başlangıç → hedef, süre, mesafe, katlar ve duruma göre değişen tek ana düğme (Yol tarifini başlat / Yürüdüm, +10 m ilerle / Kata vardım / Durdur / Başa al). Hedefi değiştirmek için çubuğun yazısına, adım listesi için "Adımlar"a dokunulur. Panele girmek gerekmez.
4. **Yürüyüş:** "Yol tarifini başlat" ile konum yürüdükçe ilerler. Asansör ya da yürüyen merdiven adımında, kata varınca **Vardım** düğmesine dokunulur. Telefonda hareket sensörü yoksa ya da izin verilmemişse uygulama elle ilerleme moduna geçer: harita üstündeki "Yürüdüm, +10 m ilerle" düğmesiyle rota ilerletilir (Brave'de site ayarlarından "Hareket sensörleri" izni açılırsa otomatik ilerler).
5. **Yeni hedef:** Hedefe varıldıktan sonra yeni bir hedef seçilirse rota bulunduğunuz yerden başlar.

### QR ile otomatik başlangıç

Bağlantının sonuna `#bas-<nokta-kimliği>` eklenirse başlangıç noktası otomatik seçilir. Girişlere bu bağlantıların QR kodu asılabilir.

| Giriş | Bağlantı eki |
|---|---|
| Acil Servis Girişi | `#bas-d-acil` |
| Batı (Poliklinik) Girişi | `#bas-d-bati` |
| Kadın-Çocuk Acil Girişi | `#bas-d-amb-c` |
| Genel Acil Girişi | `#bas-d-amb-b` |
| Otopark B2 / B3 (E Blok güney asansörleri) | `#bas-h-es-b2` / `#bas-h-es-b3` |

### Hastane konumu (isteğe bağlı)

Hastanedeyken durum satırındaki "Hastane olarak kaydet" düğmesine dokunulursa, o cihaz bir sonraki ziyarette "Hastanedesiniz" bilgisini kendiliğinden gösterir. Konum yalnızca o cihazın tarayıcısında saklanır.

## Teknik yapı

Tek dosyalık, sunucusuz bir uygulamadır: tüm kod `index.html` içindedir.

- **Arayüz:** HTML, derlenmiş Tailwind CSS (dosyaya gömülü) ve saf JavaScript.
- **Harita:** SVG ile çizilir.
- **Dış bağımlılıklar:** Yalnızca Font Awesome 6.5.1 (cdnjs) ve Inter yazı tipi (Google Fonts).
- **Veri katmanı:** Birimler, asansörler ve koridorlar kod içinde graf olarak tanımlıdır. Düğümler `addN`, kenarlar `addE`, kapılar `addDoor` ile eklenir; kenar ağırlıkları metredir.
- **Tarayıcıda saklananlar:** Son rota 3 saat, kampüs konumu kalıcı olarak `localStorage`'da tutulur.

```
├── index.html   # uygulamanın tamamı
└── README.md
```

## Çalıştırma ve yayınlama

- **Yerelde:** `index.html` dosyasını tarayıcıda açmak yeterli. Konum ve hareket sensörleri için `https` ya da `localhost` gerekir, örneğin `npx serve .` ile.
- **GitHub Pages:** Settings → Pages → "Deploy from a branch" → `main` / root. Uygulama `https://<kullanıcı>.github.io/<depo>/` adresinde yayınlanır.

## Veri kaynakları ve sınırlamalar

- **Kaynaklar:**
  - hastane içi kat panoları ve asansör bilgilendirme levhaları (fotoğraflar),
  - Bursa Şehir Hastanesi Acil Durum Planı'ndaki (Rev.1, 2022) anahtar planlar,
  - dış cephe hava fotoğrafları,
  - hastanenin resmi web sitesi.
- **Harita şematiktir:** Mesafeler yaklaşıktır (±%30). Bina doğu-batı doğrultusunda uzundur; telefona dikine sığması için harita döndürülmüştür: doğu yukarıda, batı (poliklinik girişi) aşağıda, güney (ön cephe/acil) sağda, kuzey solda.
- **Doğrulanmamış bilgiler:** Doğu girişinin Z katındaki tam yeri, ambulans girişlerinin hangi acile açıldığı ve bazı birimlerin blok içindeki yerleri tahmindir. Uygulamada "(?)" ya da "doğrulayın" notuyla işaretlidir.
- **Bilginin güncelliği:** Birim yerleri değişebilir. Güncel bilgi için hastanedeki yönlendirme tabelaları esas alınmalıdır.
- **Acil durumlar:** Yangın gibi acil durumlarda asansör kullanılmaz ve uygulamadaki asansörlü rota geçersizdir; kaçış tabelalarını izleyin.
