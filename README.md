# Sentez · Sentetik Görüntü Üretici

Görsel kalite kontrol (hata tespiti) modelleri için **sentetik ürün fotoğrafı** üreten masaüstü uygulaması.
Ürünü hazır modelden seçin, **kendiniz çizin** ya da **kendi sağlam ürün fotoğrafınızı** yükleyin; hata
türlerini ve çekim koşullarını ayarlayın, tek tuşla yüzlerce **sağlam** ve **hatalı** görüntü üretin. Her hatalı
görüntünün yanında hatanın tam yerini gösteren **maske** de kaydedilir.

> Bu depo tanıtım amaçlıdır; kaynak kod özeldir. Canlı gösterim için iletişime geçebilirsiniz.

![Örnekler: her satırda bir sağlam ve üç hatalı görüntü; kırmızı çizgi hatanın maske sınırı](docs/ornekler/galeri.jpg)

*Her satırda bir sağlam ve üç hatalı görüntü. Kırmızı çizgi, uygulamanın hatayla birlikte kaydettiği maskenin
sınırıdır.*

**İçindekiler:** [Neden?](#neden) · [Öne çıkan özellikler](#öne-çıkan-özellikler) ·
[Kullanım adım adım](#kullanım-adım-adım) · [200 hazır model](#200-hazır-model) ·
[Gerçekçi hatalar](#hatalar-gerçekçi-ve-malzemeye-duyarlı) · [Işık, zemin, kamera](#işık-zemin-ve-kamera) ·
[Çıktı](#çıktı) · [Nasıl çalışıyor?](#nasıl-çalışıyor) · [Teknolojiler](#kullanılan-teknolojiler) ·
[Sınırlar](#sınırlar)

---

## Neden?

Görsel kalite kontrolde en zor kısım veridir. Hatalı ürün seyrek çıkar, her hata türünden yeterince örnek
toplamak aylar sürer, hatanın yerini tek tek çizmek (etiketlemek) yorucudur. Model çoğu zaman veri gelmeden
kurulmak, denenmek ve ayarlanmak zorunda kalır.

Sentez bu açığı kapatır:

- Modeli **gerçek veri gelmeden** kurup denemek, ön işleme ve eşik ayarlarını sınamak,
- Hatanın yerini bulma başarısını **piksel düzeyinde** ölçmek (maskeler hazır gelir),
- Az sayıdaki gerçek sağlam fotoğrafı **çoğaltmak** ve üstüne gerçekçi hata eklemek.

## Öne çıkan özellikler

| | |
|---|---|
| **Üç ürün kaynağı** | 200 hazır endüstriyel model, sürükle-bırak çizim aracı ya da kendi ürün fotoğrafınız. |
| **13 hata türü** | Çizik, leke, çatlak, renk sapması, toz / lif, ezik, kırışık, pas, kabarcık, kırık kenar, çapak, delik, eksik parça; her biri ayarlanabilir şiddetle. |
| **Hazır maske** | Her hatalı görüntü için hatanın piksel piksel yerini gösteren maske; bir görüntüde birden çok hata da olabilir. |
| **Malzemeye duyarlı hata** | Aynı çizik metalde parlak oluk, plastikte beyazlaşmış iz, kâğıtta lifleri kalkmış sürtünme olarak görünür. |
| **Gerçek ışık** | Ürünün kabartması ve kalınlığı vardır; ışık her görüntüde başka yönden gelir, hata bir görüntüde parlar, ötekinde gölgede kalır. |
| **Gerçekçi yap** | Tek düğmeyle bütün çekim ayarları "telefonla çekim" ya da "sabit istasyon kamerası" fotoğraflarına benzetilir. |
| **Çeşitlilik** | Tek ayarla her görüntüde aynı ürün ya da her seferinde farklı bir ürün (diş sayısı, delik yeri, ölçü, renk tonu). |
| **Tekrarlanabilir** | Bütün ayarlar küçük bir tarif dosyasında saklanır; aynı tarif aynı veri setini birebir yeniden üretir. |
| **Ekran kartı gerekmez** | Sıradan bir dizüstü bilgisayarda çalışır; arayüz ve komut satırı birlikte gelir. |

---

## Kullanım adım adım

Uygulama dört sekmeden oluşur; soldan sağa doldurulur.

### 1. Ürün

Ürün üç yerden gelebilir:

- **Hazır şablon:** önce kategori, sonra model seçilir. Renk, malzeme ve ürün çeşitliliği ayarlanabilir. Sağda
  birkaç örnek sağlam görüntü anında gösterilir.
- **Kendim çizeyim:** dikdörtgen, yuvarlak köşe, daire ve çokgen çizip taşınır, boyutlandırılır, çoğaltılır.
  İlk dolu şekil gövde, diğerleri parça olur; "delik" kipi delik açar. Sağda ürünün kabartmalı, ışıklı
  hâli canlı olarak önizlenir.
- **Kendi fotoğrafımdan:** ürün zeminden kendiliğinden ayrılır; aynı fotoğraftan farklı ışık ve açıda sağlam
  ve hatalı kopyalar üretilir.

![Ürün sekmesi: kategori ve model seçimi, örnek sağlam görüntüler](docs/ekran/1_urun_sablon.jpg)

![Kendim çizeyim: şekiller çizilir, sağda ürünün canlı önizlemesi](docs/ekran/2_urun_cizim.jpg)

### 2. Hata türleri

Hangi hatadan kaç görüntü olacağı, sağlam görüntü sayısı ve hata şiddeti aralığı seçilir. Düşük şiddet zor fark
edilen hata demektir. "Birden çok hatalı görüntü oranı" ile hatalı görüntülerin bir kısmına ana hataya ek olarak
1-5 hata daha konur.

![Hata türleri sekmesi: tür başına görüntü sayısı ve şiddet aralığı](docs/ekran/3_hatalar.jpg)

### 3. Çekim koşulları

Gerçek bir çekimdeki değişkenlik üç grupta ayarlanır: **ürün ve yerleşim** (konum, dönme, ölçek, kamera eğimi,
zemin), **ışık ve sensör** (ışık düzeni, yansıma, gölge, bulanıklık, gürültü), **kamera ve lens** (perspektif,
lens bükülmesi, köşe kararması, pozlama, hareket bulanıklığı, JPEG sıkıştırması). Sabit bir istasyon için hepsi
kısılır, telefonla çekilmiş gibi bir veri için açılır.

![Çekim koşulları sekmesi: yerleşim, ışık ve kamera ayarları](docs/ekran/4_cekim.jpg)

### 4. Önizle ve üret

**✨ Gerçekçi yap** düğmesi çekim ayarlarını seçilen çekim türüne göre tek seferde ayarlar ve aynı örneği önce /
sonra yan yana gösterir. Altta sağlam ve hatalı örnekler hatanın yeri çizilmiş olarak görünür; beğenince veri
seti tek tuşla klasöre ya da ZIP dosyasına üretilir.

![Önizle ve üret: gerçekçi yap, sağlam ve hatalı örnekler](docs/ekran/5_onizle.jpg)

---

## 200 hazır model

Sık denetlenen ürünler kategori kategori hazır gelir. Her modelin kendi rengi, malzemesi ve ölçüleri vardır;
parçaları (delik, diş, bilye, pin, renk bandı, baskı...) eksik parça hatası için ayrı tanımlıdır.

| Kategori | Modeller |
|---|---|
| Metal işleme (57) | somun, cıvata / vida başı, pul, flanş, zincir dişlisi, kasnak, rulman, segman, köşebent, delikli sac, menteşe, anahtar |
| Elektronik (37) | devre kartı, entegre (SOIC, DIP, QFP), konnektör / klemens, renk bantlı direnç, kondansatör, LED, cam sigorta, DIP anahtar |
| Plastik (32) | şişe kapağı, düğme, klavye tuşu, conta / O-ring, kutu kapağı, fan pervanesi, kablo bağı |
| Ambalaj (29) | ürün etiketi, koli, ilaç blisteri, içecek kutusu kapağı, kavanoz kapağı, pil |
| Gıda ve ilaç (17) | tablet, kapsül, bisküvi, çikolata |
| Diğer (28) | seramik karo, jeton, döküm gövde, zincir, ahşap panel, yay, kesim dişli |

![200 hazır modelin her biri bir kez](docs/ornekler/katalog.jpg)

**Çeşitlilik:** tek ayarla şablonun her görüntüde aynı ürün mü (0) yoksa farklı bir ürün mü (1) olacağı seçilir.
Yalnız sağlam görüntüyle öğrenen anomali modelleri için 0, genel hata tanıma modelleri için yüksek değer uygundur.
**Rastgele ürün** her görüntüde baştan yeni bir parça tasarlar: gövde biçimi, malzeme, renk, delik düzeni,
kabartmalar ve baskılar.

![Çeşitlilik 1.0: her satırda bir şablondan beş farklı ürün; son iki satır rastgele ürün](docs/ornekler/cesitlilik.jpg)

---

## Hatalar: gerçekçi ve malzemeye duyarlı

Türlerin çoğunun birkaç biçimi vardır: çizik tek, paralel demet, yay ya da kıl çizik; leke sıçrantı, su halkası,
sürtme ya da parmak izi; çatlak dallanan ya da yıldız; ezik yuvarlak, uzun ya da çukurcuk kümesi.

![Her satır bir hata türünün farklı biçimleri; son satır birden çok hatalı görüntüler](docs/ornekler/hatalar.jpg)

Uygulama hatanın düştüğü yerin malzemesini kestirir ve hatayı ona göre çizer:

| Hata | Metal | Plastik / boya | Kâğıt / karton |
|---|---|---|---|
| Çizik | ince, parlak çıplak metal oluğu | beyazlaşmış, parlaklığı sönmüş iz | lifleri kalkmış, dağınık kenarlı sürtünme |
| Çatlak | kıl inceliğinde koyu yarık | süt rengi gerilme çatlağı ve puslu hale | yırtık: açılan yarık, iki yanında kalkık lifler |
| Pas | koyu çekirdek, turuncu kabuk, oyuklar, soluk hale | değen paslı parçadan kalan leke | kâğıda işlemiş kahverengi leke |
| Kırık kenar | pürüzlü kırılma çizgisi, mat kırılma yüzeyi | beyazlaşmış kırılma yüzeyi | lifli açık şerit |
| Çapak | ince parlak çapak | yarı saydam kalıp taşması | dışa taşan lif püskülü |
| Delik | parlak çapaklı delik ağzı, görünen iç duvar | gölgeli iç duvar | lifli, içe kıvrık yırtık ağız |

Şekil hataları boya değil yüzey değişikliğidir: çizik oluk, ezik çukur, kırışık sırt, çatlak yarıktır. Bu yüzden
ışık yön değiştirince hata da gerçek fotoğraftaki gibi farklı görünür.

![Aynı hata türü üç farklı ışıkta: çizik, ezik, kırışık, çatlak](docs/ornekler/isik.jpg)

**Doğal yüzey izi:** gerçek sağlam parçalarda da çok hafif kıl çizikler ve tek tük toz bulunur. Bunlar sağlam
görüntülere de eklenir ama hata sayılmaz ve maskeye girmez; model gerçek sağlam parçadaki küçük izleri hata
sanmasın diye. En hafif hata bile bu izlerden belirgin tutulur.

---

## Işık, zemin ve kamera

**Gerçekçi yap:** "Telefonla çekim" paketinde açı, ışık düzeni, zemin, lens ve sıkıştırma her görüntüde değişir;
"Sabit istasyon kamerası" paketinde halka ışık, konveyör bant, az oynama ve hafif hareket bulanıklığı vardır.

![Aynı örnek: varsayılan ayarlar, telefonla çekim ve sabit istasyon paketi](docs/ornekler/gercekci.jpg)

**Işık düzenleri:** tek lamba, iki yandan iki lamba, halka ışık, kubbe / yumuşak ışık ya da her görüntüde başka
düzen. Her ışık kendi gölgesini düşürür; metal ve parlak plastik çevredeki ışık kutularını yansıtır.

![Satırlar: tek, çift, halka, kubbe ışık ve yansımasız tek ışık](docs/ornekler/isik_duzenleri.jpg)

**Zeminler:** koyu / açık düz, konveyör bant, metal tezgâh, ahşap masa, kumaş / keçe, karton, beton, kesim matı
ya da özel renk. "Karma" her görüntüde başka bir zemin seçer; model zemine değil ürüne bakmayı öğrenir.

![Zemin dokuları](docs/ornekler/zeminler.jpg)

**Kamera ve lens:** perspektif, lens bükülmesi, köşe kararması, pozlama, hareket bulanıklığı, renk saçağı,
telefonun keskinleştirme hâlesi ve JPEG bozulması. Görüntüyü büken adımlar hata maskesine de aynen uygulanır;
maske her zaman hatanın üstünde kalır.

---

## Çıktı

```
<ürün>/
  good/      sağlam görüntüler
  defect/    hata türüne göre klasörlerde hatalı görüntüler
  masks/     her hatalı görüntünün maskesi (beyaz = hata bölgesi, görüntüyle aynı boyut)
  meta.csv   her görüntünün sınıfı, hata türü ve şiddeti
  tarif.json bu veri setini birebir yeniden üreten ayarlar
```

Bu düzen, yalnız sağlam görüntüyle öğrenen anomali tespiti yöntemlerinin ve hata sınıflandırıcılarının yaygın
klasör yapısıyla uyumludur.

## Nasıl çalışıyor?

1. **Ürün:** ürün kendi koordinatında renk, saydamlık, yükseklik (kabartma) ve parlama katmanları olarak kurulur.
   Her parça (diş, delik, bileşen, baskı) ayrı tutulur; "eksik parça" hatası bir parçayı geri alarak üretilir.
   Malzeme dokusu (fırçalanmış metal, kâğıt, parlak plastik...) gürültü alanlarıyla verilir.
2. **Hata:** ürün katmanına uygulanır, böylece ürünle birlikte döner ve ölçeklenir. Her hata kendi maskesini
   üretir.
3. **Sahne:** yükseklik haritasından yüzeyin yönü hesaplanır ve ışık buna göre uygulanır. Ürün döndürülüp sahneye
   konur, yan duvarı ve gölgesi çizilir. Ardından gerçek bir çekimin sırasıyla kamera uygulanır: perspektif ve
   lens, köşe kararması, ışık ve beyaz dengesi, bulanıklık, pozlama, sensör gürültüsü, renk saçağı,
   keskinleştirme, JPEG.

Rastgelelik tek bir tohum sayısından gelir; bu yüzden aynı tarif her bilgisayarda aynı görüntüleri üretir.

## Kullanılan teknolojiler

- **Python**: bütün görüntü üretimi NumPy ve OpenCV ile, hazır bir görüntü üretme modeli kullanılmadan
- **Streamlit**: arayüz; masaüstünde tarayıcı gerekmeden kendi penceresinde açılır
- **Komut satırı**: arayüzün yaptığı her şey tarif dosyasıyla toplu olarak da yapılabilir

## Sınırlar

Sentetik görüntü gerçek fotoğrafın yerini tutmaz: bir modelin son değerlendirmesi gerçek ürün fotoğraflarıyla
yapılmalıdır. Sentez, gerçek veri azken modeli kurmayı, denemeyi ve ölçmeyi hızlandırmak içindir.

## Lisans

Tüm hakları saklıdır. Bu depodaki görseller ve metinler izinsiz kopyalanamaz ve kullanılamaz.
