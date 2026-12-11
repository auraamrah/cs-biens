# Cordatus AI Hackathon 2026 — Ürün Planları: LiftAkış & PistAkış

Bu belge, **LiftAkış** (Oto Servis) ve **PistAkış** (Kayak Merkezi) ürün fikirlerinin iş modelini, kullanıcı akışını, Cordatus motor/VLM mimarisini, canlı demo senaryosunu ve vibe coding istem dizisini tek yerde toplar.

---

## Hızlı Karşılaştırma ve 17:00 Seçim Kriteri

| Kriter | 1. LiftAkış (Oto Servis) | 2. PistAkış (Kayak Merkezi) |
| --- | --- | --- |
| **Hedef Sektör** | Yetkili ve özel otomobil servisleri | Kayak merkezleri ve dağ otelleri |
| **Temel Kâr Kaynağı** | Boşta bekleyen ("ölü") lift saatini faturalanabilir ciroya çevirmek | Sezon içi kiralama/kafe ciro kaybını önlemek ve telesiyej duruşunu kısaltmak |
| **Tespit Modeli** | Araç + Kişi tespiti | Yalnız Kişi tespiti (`PEOPLENET`) |
| **Teknik Risk** | Orta | Düşük |
| **Özgünlük / B2B Ödeme Gücü** | Çok Yüksek / Çok Yüksek | Yüksek / Yüksek |
| **Örnek Ürün Mimarisi** | İş Sağlığı ve Güvenliği (aktif iş emri + iş sonu karnesi) + Eskalasyon | Okul Güvenliği (görevli atama + eskalasyon) + Site Güvenliği (saat penceresi) |

> **17:00 Eleme Kuralı:** Erişim açıldığında ilk 15 dakikada her iki projenin kameralarını **Kamera Kütüphanesi**'nde açıp senaryo döngülerini izleyin. Kişi/araç kutularının en temiz çizildiği ve olay anının en sık/net tekrarlandığı sahneyi ana proje olarak seçin; diğeri yedekte kalsın.

---

# 1. LiftAkış — Oto Servis Lift Verimliliği ve Ölü Süre Yönetimi

## 1.1. İşletme Nasıl Kâr Eder? (Birim Ekonomi)
Bir oto servis **parça ve işçilik saati** satar; en kısıtlı ve pahalı kaynağı ise **lift kapasitesidir**. Kira, ekipman amortismanı ve teknisyen maaşı lift çalışsa da boş dursa da sabit giderdir.
1. **Ek yatırım yapmadan ciro artışı:** Bir aracın işi bittiği, parça beklediği veya danışmana haber verilmediği için liftte teknisyensiz 30–40 dakika beklemesi, o gün o lifte 1–2 yeni aracın daha girememesi demektir. 6 liftli bir serviste lift başına günde sadece **1 ekstra araçlık ölü süreyi** geri kazanmak, ayda ~150 ekstra iş emri cirosu yaratır.
2. **Darboğazın gerçek sebebini görmek:** Atölye şefi gün sonunda kayıp sürenin yüzde kaçının *parça beklemeden*, yüzde kaçının *teslimat gecikmesinden* kaynaklandığını görerek doğru noktaya müdahale eder.
3. **Randevu iptalini azaltmak:** Müşteri kabulde bekleyen araç sayısı arttığında içerideki boşta lifti hızla boşaltmak müşteri memnuniyetini artırır.

## 1.2. Kullanıcı Ekranda Ne Yapar?
Atölye şefi ve servis danışmanı sadece pasif bir ekran izlemez. Bir liftte "araç var + teknisyen yok" süresi eşiği aştığında önüne düşen karar kartında somut bir aksiyon alır:
* **Teknisyen Yönlendir:** İşi bekleyen araca boşta teknisyen atar, ölü süre sayacı durur.
* **Parça Bekliyor (Parka Çek):** Araç lift işgal etmesin diye dışarı alınır, bekleme sebebi rapora işlenir.
* **Teslimata Alındı:** Müşteriye bilgi verilir, lift yeni araca açılır ve kurtarılan süre kaydedilir.

## 1.3. Ürün Planı (Eğitim 3 Şablonu)

| Bölüm | Detay |
| --- | --- |
| **Ürün adı** | LiftAkış |
| **Kullanıcı** | Atölye şefi ve servis danışmanı (masaüstü / tablet) |
| **Problem** | Araçlar liftte teknisyensiz bekledikçe servis faturalanabilir lift saatini kaybediyor; şef hangi liftin neden tıkandığını ancak gün sonunda fark ediyor |
| **Kim öder** | Yetkili otomobil servisleri ve çok şubeli bakım zincirleri |
| **Kameralar** | `oto-servis-lift-alani-01` (lift doluluk ve ölü bekleme), `oto-servis-musteri-kabul-01` (giriş sırası), `oto-servis-lastik-bolumu-01` (ek istasyon) |
| **Motor** | Kişi ve araç tespiti; `lift_1`, `lift_2` (ROI Filtreleme), `kabul_giris` (Çizgi Geçişi) |
| **Karar** | Aktif iş emri açıkken `lift_1` bölgesinde `araç >= 1` ve `kişi == 0` durumu **10 dk**'dan uzun sürerse "Ölü Lift Süresi" kartı açılır ve saatlik işçilik ücreti üzerinden anlık TL kaybı sayar *(demo/deneme: 15 sn)*. Teknisyen gelince veya araç çıkınca kart kapanır. İş emri kapalıyken kural susar. |
| **Görüntüye soru (VLM)** | Yalnız ölü süre eşiği aşıldığında, tek kare (kamera başına en fazla 60 sn'de bir): *"Araç lift üzerinde havada mı yoksa yere indirilmiş teslimata hazır mı? HAVADA veya YERDE ile başla, bir cümle açıkla."* |
| **Ekran** | İş emri aç/kapat (araç, teknisyen, lift), canlı lift kartları (Aktif / Ölü Bekleme / Boş), günlük kurtarılan saat & TL kayıp göstergesi, 3 aksiyon düğmesi + VLM için "Yanlış Alarm" kapatma |
| **Bildirim ve rapor** | 3 dk içinde aksiyon alınmayan ölü lift kartı servis müdürüne taşınır *(deneme: 30 sn)*. İş kapanınca ve gün sonunda lift doluluk oranı ve kayıp sebepleri dağılım karnesi oluşur. |
| **Demo akışı** | 1. İş emri başlatılır; kamerada araç liftteyken teknisyen uzaklaşınca "Ölü Bekleme" kartı, TL kayıp sayacı ve VLM teyidi ekrana düşer. 2. Aksiyon alınmazsa 30 sn sonra servis müdürüne eskalasyon olur. 3. Şef **"Teslimata Alındı"** butonuna basar; kart kapanır ve gün sonu verimlilik karnesi güncellenir. |
| **Sonraya kalanlar** | Plaka tanıma ile otomatik iş emri açma, ERP/yedek parça deposu entegrasyonu, şubeler arası kıyaslama |

## 1.4. Teknik Mimari Notları (`user_probe.py` ve Sınırlar)
* **`INTERVAL = 24`:** Hazır kameralar 24 fps olduğundan saniyede 1 kez `process()` çalıştırmak yeterlidir (~41 ms kare bütçesini korur).
* **Bölge analitiği:** `metadata.get("frame_analytics", {}).get("roi_count", {})` ve nesne bazlı `obj_analytics.roi_status` üzerinden `lift_1` bölgesindeki `car` ve `person` sayıları ayrı ayrı sayılır.
* **VLM Thread:** `queue.Queue(maxsize=4)` + `put_nowait` ile arka plan thread'inden çağrılır; `frame` doğrudan thread'e verilmez, `cv2.imencode(".jpg", ...)` ile JPEG baytları gönderilir.
* **Motordan ürüne aktarım (Yol B):** Karar olayları sınırlı kuyruk üzerinden ürünün kendi servisine (`POST /events`) gönderilir.

## 1.5. Vibe Coding İstem Dizisi (Eğitim 7 Formatı)

### Adım 0 — Plan Onayı
```text
Önce yalnız adım adım bir iş planı çıkar, kod yazma. Her adımın sonunda neyi kontrol edeceğimi yaz. Ben onaylayınca ilk adımla başla.

Ürün: LiftAkış — oto servis atölye şefi ve danışmanı için lift verimlilik ve ölü süre yönetim ekranı.
Kameralar: oto-servis-lift-alani-01 (panelde "lift_1" ve "lift_2" bölgeleri), oto-servis-musteri-kabul-01 ("kabul_giris" çizgisi).
Kural: Bir liftte aktif iş emri açıkken bölgede en az 1 araç var ve 0 kişi (teknisyen) varsa ölü bekleme süresi başlasın. Süre 10 dakikayı geçerse (denemek için şimdilik 15 saniye kullan) ekranda "Ölü Lift Süresi" karar kartı çıksın, saatlik 1500 TL işçilik ücreti üzerinden anlık TL kaybı saysın ve arka planda VLM'e "Araç lift üzerinde havada mı yoksa yere indirilmiş teslimata hazır mı? HAVADA veya YERDE ile başla" diye sorsun.
Ekran: İş emri aç/kapat formu, canlı lift durum kartları, anlık TL kayıp sayacı, kartta "Teknisyen Yönlendir", "Parça Bekliyor (Parka Çek)", "Teslimata Alındı" ve "Yanlış Alarm" düğmeleri. 30 saniye içinde işlem yapılmazsa kart kırmızı olup "Servis Müdürüne Taşındı" yazsın. Gün sonu kayıp sebepleri raporu olsun.
```

### Adım 1 — Ekran İskeleti
```text
Planın ilk adımını yap: Ana sayfada üstte günlük kurtarılan süre ve anlık TL kayıp özeti, ortada lift_1 ve lift_2 için canlı durum kartları ve "İş Emri Aç / Kapat" formu, altta gün sonu rapor alanı olsun. Şimdilik sahte verilerle çalışsın.
```

### Adım 2 — Gerçek Motor Verisi
```text
Sahte sayıları kaldır. oto-servis-lift-alani-01 kamerasındaki "lift_1" bölgesinde o an kaç araç ve kaç kişi olduğunu canlı olarak karta bağla. user_probe.py içinde INTERVAL = 24 kullan ve kamera görüntüsü takılmasın.
```

### Adım 3 — Karar Kuralı, VLM ve Eskalasyon
```text
İş emri açıkken lift_1 bölgesinde araç >= 1 ve kişi == 0 durumu 15 saniyeyi geçerse "Ölü Lift Süresi" kartı açılsın, TL kaybı artsın ve VLM'e arka plan thread'inden (kuyruk maxsize=4) aracın HAVADA mı YERDE mi olduğu sorulsun. Karta "Teknisyen Yönlendir", "Parça Bekliyor", "Teslimata Alındı" ve "Yanlış Alarm" düğmelerini ekle. 30 saniye içinde basılmazsa kart "Servis Müdürüne Taşındı" olsun.
```

### Adım 4 — Sağlamlaştırma ve Rapor
```text
Kapatılan her kararın sebebini ve kurtarılan süreyi gün sonu raporuna işle. Kameradan görüntü gelmezse "Kamera bağlantısı yok" yazsın, user_probe.py içinde tüm hatalar try/except ile yakalanıp motoru durdurmasın.
```

---

# 2. PistAkış — Kayak Merkezi Kiralama Ciro Kurtarma ve Telesiyej Duruş Önleme

## 2.1. İşletme Nasıl Kâr Eder? (Birim Ekonomi)
Kayak merkezlerinin sezonu kısadır; yüksek sezon hafta sonları neredeyse tüm yılın kârını belirler.
1. **Kiralama ve kafe cirosunu kurtarmak:** Hafta sonu kayak kiralama ve telesiyej biniş kuyruğu uzadığında misafirler ekipman kiralamaktan vazgeçer veya kafeye uğramadan tesisten erken ayrılır. Ek personel almadan yoğunluğa göre ek kiralama masası açmak veya personeli sakin alandan yoğun alana kaydırmak doğrudan sezon cirosunu büyütür.
2. **Telesiyej duruş süresini kısaltmak:** Biniş noktasında veya pistte yaşanan düşmeler geç fark edildiğinde telesiyej durur ve saatlik taşıma kapasitesi düşer. Hızlı devriye müdahalesi tesisin akışını kesintisiz tutar.
3. **Gece güvenliği (saat penceresi):** Pist kapandıktan sonra alana izinsiz giren kişileri anında yakalayarak kaza ve hukuki sorumluluk riskini azaltır.

## 2.2. Kullanıcı Ekranda Ne Yapar?
İki net kullanıcı rolü vardır:
* **Tesis Operasyon Müdürü (Panel):** Kiralama, telesiyej ve kafe yoğunluğunu tek ekranda görür. Kiralama kuyruğu eşiği aştığında çıkan öneride **"Ek Kiralama Masası Açtım"** butonuna basar; kuyruk eriyince kapatır.
* **Pist Devriyesi (Telefon / Mobil Görünüm):** Pistte hareketsizlik + VLM düşme teyidi veya akşam kapalı saat ihlali geldiğinde **"Üstlendim — Müdahale Ediliyor"** ya da **"Yanlış Alarm"** butonuna basar; 2 dk (demo: 30 sn) içinde onaylanmazsa olay baş devriyeye taşınır.

## 2.3. Ürün Planı (Eğitim 3 Şablonu)

| Bölüm | Detay |
| --- | --- |
| **Ürün adı** | PistAkış |
| **Kullanıcı** | Tesis operasyon müdürü (panel) ve pist devriyesi (mobil görünüm) |
| **Problem** | Hafta sonu kiralama ve telesiyej kuyrukları misafir kaybına yol açıyor; pistteki düşmeler geç fark edilince telesiyej duruyor ve akşam pist kapandıktan sonra izinsiz girişler gözden kaçıyor |
| **Kim öder** | Kayak merkezleri ve dağ oteli işletmecileri |
| **Kameralar** | `kayak-merkezi-kayak-kiralama-01` (kiralama kuyruğu), `kayak-merkezi-telesiyej-binisi-01` (biniş yoğunluğu), `kayak-merkezi-pist-01` (düşme / kapalı saat), `kayak-merkezi-kafe-terasi-01` (kafe yoğunluğu) |
| **Motor** | Yalnız kişi tespiti (`PEOPLENET` — en düşük teknik risk); `kiralama_kuyruk`, `telesiyej_kuyruk`, `pist_alani` (ROI Filtreleme + `tracker_id`) |
| **Karar** | **Gündüz:** `kiralama_kuyruk` bölgesinde **8+ kişi** **3 dk**'dan uzun kalırsa müdüre *"Ek kiralama masası aç"* kartı çıkar *(deneme: 3 kişi, 10 sn)*. `pist_alani` içinde aynı `tracker_id` **45 sn** hareketsiz kalırsa VLM düşme teyidi tetiklenir *(deneme: 15 sn)*. **Pist kapalı saatte** (siteden ayarlanabilir) `pist_alani` içinde 1 kişi görünürse susturulamaz *"Kritik"* alarm üretilir. |
| **Görüntüye soru (VLM)** | Pistte hareketsizlik eşiği aşılınca (kamera başına en fazla 30 sn'de bir): *"Görüntüde karda düşmüş veya yardım bekleyen bir kayakçı var mı? EVET veya HAYIR ile başla, bir cümle açıkla."* |
| **Ekran** | Canlı bölge doluluk çubukları (Kiralama / Telesiyej / Kafe), pist kapalı saat penceresi ayarı, müdür için **"Ek Masa Açtım"**, devriye için **"Üstlendim" / "Yanlış Alarm"** düğmeleri |
| **Bildirim ve rapor** | Onaylanmayan pist/kapalı saat olayı 2 dk sonra baş devriyeye eskalasyon olur *(deneme: 30 sn)*. Gün sonu saatlik bölge yoğunluğu ve ortalama devriye müdahale süresi raporu. |
| **Demo akışı** | 1. Kiralama kamerasında yoğunluk eşiği geçilince müdüre "Ek masa aç" önerisi düşer, "Açtım" ile kayıt düşer. 2. Pistte hareketsizlik + VLM teyidi devriyeye düşer; onaylanmazsa 30 sn sonra baş devriyeye taşınır. 3. Kapalı saat penceresi "şimdi"yi kapsayacak şekilde açılır ve akşam izinsiz giriş kuralı kanıtlanır. |
| **Sonraya kalanlar** | Misafirler için QR canlı bekleme süresi ekranı, skipass turnike verisi entegrasyonu, hava durumu/rüzgâr sensörü bağlantısı |

## 2.4. Teknik Mimari Notları (`user_probe.py` ve Sınırlar)
* **Tek model avantajı:** Yalnızca `PEOPLENET` (kişi tespiti) çalıştığı için 25 GB GPU belleğini çok rahat kullanır ve 3–4 kamerada yüksek kararlılıkla çalışır.
* **Hareketsizlik tespiti:** `tracker_id` bazlı merkez koordinat (`(x_min + x_max)/2`, `(y_min + y_max)/2`) değişimi küçük bir eşikten azsa geçen süre sayılır; süre dolunca arka plan thread'inden VLM çağrılır.
* **Saat penceresi:** Gündüz/kapalı saat kuralı ürün servisinde (veya panel ayarında) tutulur; böylece demoda tek tıkla "kapalı saat" moduna geçilip test edilebilir.

## 2.5. Vibe Coding İstem Dizisi (Eğitim 7 Formatı)

### Adım 0 — Plan Onayı
```text
Önce yalnız adım adım bir iş planı çıkar, kod yazma. Her adımın sonunda neyi kontrol edeceğimi yaz. Ben onaylayınca ilk adımla başla.

Ürün: PistAkış — kayak merkezi operasyon müdürü ve pist devriyesi için yoğunluk, düşme ve kapalı saat yönetim paneli.
Kameralar: kayak-merkezi-kayak-kiralama-01 ("kiralama_kuyruk" bölgesi), kayak-merkezi-telesiyej-binisi-01 ("telesiyej_kuyruk" bölgesi), kayak-merkezi-pist-01 ("pist_alani" bölgesi).
Kurallar:
1) kiralama_kuyruk bölgesinde 8+ kişi 3 dakikadan uzun kalırsa (deneme için 3 kişi, 10 saniye) müdür ekranında "Ek Kiralama Masası Aç" öneri kartı çıksın.
2) pist_alani içinde aynı tracker_id 45 saniye (deneme için 15 saniye) hareketsiz kalırsa arka planda VLM'e "Karda düşmüş veya yardım bekleyen bir kayakçı var mı? EVET veya HAYIR ile başla" diye sorulsun; EVET ise devriye ekranına kart düşsün.
3) Siteden ayarlanabilen "Pist Kapalı Saatleri" içinde pist_alani bölgesinde kişi görünürse doğrudan Kritik alarm çıksın.
Ekran: Canlı bölge doluluk kartları, kapalı saat ayarı, müdür için "Ek Masa Açtım", devriye için "Üstlendim" ve "Yanlış Alarm" düğmeleri. 30 saniye onaylanmayan pist olayı "Baş Devriyeye Taşındı" olsun. Gün sonu yoğunluk ve müdahale süresi raporu bulunsun.
```

### Adım 1 — Ekran İskeleti
```text
Planın ilk adımını yap: Ana sayfada Kiralama, Telesiyej ve Pist için canlı doluluk kartları, üstte "Pist Kapalı Saatleri" ayar kutusu, sağda Aktif Kararlar/Olaylar listesi ve altta gün sonu rapor alanı olsun. Şimdilik sahte verilerle çalışsın.
```

### Adım 2 — Gerçek Motor Verisi
```text
Sahte sayıları kaldır. kiralama_kuyruk, telesiyej_kuyruk ve pist_alani bölgelerindeki anlık kişi sayılarını canlı olarak ekrana bağla. user_probe.py içinde INTERVAL = 24 kullan.
```

### Adım 3 — Karar Kuralları, VLM ve Eskalasyon
```text
Üç kuralı ekle: kiralama kuyruğu önerisi ("Ek Masa Açtım" düğmesiyle), pistte 15 sn hareketsizlik sonrası VLM teyidi (kuyruk maxsize=4) ve kapalı saat kritik alarmı. Devriye kartlarına "Üstlendim" ve "Yanlış Alarm" ekle; 30 sn içinde onaylanmazsa "Baş Devriyeye Taşındı" olarak güncellensin.
```

### Adım 4 — Sağlamlaştırma ve Rapor
```text
Kapatılan olayların ortalama müdahale süresini ve saatlik bölge yoğunluğunu gün sonu raporuna ekle. Kamera bağlantısı koparsa ekranda "Kamera bağlantısı yok" yazsın, user_probe.py hataları yakalayıp motoru durdurmasın.
```

---

## Teslim Öncesi Ortak Kontrol Listesi (12 Aralık, 11:45 Hedefi)
- [ ] **Eşikler geri alındı mı?** Deneme için küçültülen süreler (15 sn / 30 sn) gerçek değerlere veya sunumda açıkça belirtilen demo ayarlarına getirildi.
- [ ] **Gizli bilgi kontrolü:** Ajana *"Depoda parola, anahtar veya token var mı? Varsa çıkar"* denildi (`.env` ve `ayarlar.py` `.gitignore` içinde).
- [ ] **Dört çıktı depoda:** `README.md` (kameralar, bölge adları, çalıştırma), `OZET.md` (tek sayfalık ürün özeti), `sunum.pdf` (3 dk anlatım + demo) ve `user_probe.py` dahil tüm kod.
- [ ] **Yedek ekran kaydı:** Canlı demo aksarsa diye olay anını ve ürün tepkisini gösteren 45 saniyelik ekran kaydı hazır.