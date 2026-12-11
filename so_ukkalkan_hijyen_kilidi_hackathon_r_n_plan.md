# Cordatus AI Hackathon 2026 — Ürün Planı: SoğukKalkan (Hijyen Kilidi)

Bu belge, gıda üretim tesisleri için **Hijyen Kilidi (HACCP Uyum) ve Soğuk Zincir Maliyet Koruması** odaklı **SoğukKalkan** ürününün iş modelini, kullanıcı akışını, Cordatus motor/VLM mimarisini, canlı demo senaryosunu ve vibe coding istem dizisini içerir.

## Hızlı Özet

| Kriter | SoğukKalkan (Gıda Fabrikası) |
| --- | --- |
| **Hedef Sektör** | Gıda ve içecek fabrikaları, endüstriyel catering tesisleri, soğuk zincir depoları |
| **Temel Kâr Kaynağı** | Parti imhasını, ağır HACCP denetim cezalarını ve soğuk depo enerji israfını önlemek |
| **Tespit Modeli** | Yalnız Kişi tespiti (`PEOPLENET`) |
| **Teknik Risk** | Düşük–Orta (kişi tespiti çok kararlı; ekipman/kapı teyidi olay tetiklemeli VLM ile) |
| **Özgünlük / B2B Ödeme Gücü** | Çok Yüksek / Çok Yüksek |
| **Örnek Ürün Mimarisi** | İş Sağlığı ve Güvenliği (aktif vardiya/parti oturumu + VLM donanım kontrolü + iş sonu karnesi) + Eskalasyon |

---

# SoğukKalkan — Gıda Tesisi HACCP Uyum ve Soğuk Zincir Asistanı

## 1. İşletme Nasıl Kâr Eder? (Birim Ekonomi)

Gıda üretiminde kârı korumanın yolu yalnızca daha fazla üretmek değil, **yüksek maliyetli fire, ceza ve enerji kayıplarını** sıfıra indirmektir:

1. **Parti imhası ve geri çağırma riskini önlemek:** Hijyen giriş kilidinde dezenfeksiyon adımını atlayan veya bone/önlük takmadan üretim hattına giren tek bir personel, tüm üretim partisinin kontamine olmasına ve yüz binlerce liralık ürünün imha edilmesine yol açabilir.
2. **Soğuk depo elektrik faturasını düşürmek:** Soğuk hava deposu kapısının yükleme/boşaltma sonrası aralık veya açık unutulması, kompresörlerin tam yükte çalışmasına, yüksek elektrik israfına ve soğuk zincirin kırılıp ürünlerin bozulmasına neden olur.
3. **Denetimlerde kanıtlı uyum (HACCP / ISO 22000):** Kalite güvence ekipleri denetim dönemlerinde kâğıt formlarla uğraşmak yerine vardiya ve parti bazlı, kanıt görüntülü otomatik uyum karnesi sunar; olası idari para cezalarının önüne geçer.

## 2. Kullanıcı Ekranda Ne Yapar?

Kalite güvence (QA) sorumlusu ve vardiya amiri yalnızca pasif bir alarm listesi izlemez; vardiya boyunca aktif bir kontrol döngüsü yürütür:

* **Vardiya / Parti Oturumu Aç & Kapat:** Üretim başladığında parti numarasıyla oturumu açar (üretim kapalıyken gereksiz VLM maliyeti oluşmaz).
* **Personel Uyarıldı:** Hijyen kilidinden 8 saniyeden hızlı geçen veya bone/önlük eksiği tespit edilen personel için açılan kartta uyarıyı iletip kaydı kapatır.
* **Kapı Kapatıldı:** Soğuk depo kapısı açık kaldığında gelen uyarıda saha görevlisini yönlendirip kapının kapandığını onaylar; soğutma kayıp sayacı durur.
* **Yanlış Alarm:** VLM'in yanıldığı durumları işaretleyerek vardiya HACCP uyum skorunun haksız yere düşmesini engeller ve sisteme geri bildirim verir.

## 3. Ürün Planı (Eğitim 3 Şablonu)

| Bölüm | Detay |
| --- | --- |
| **Ürün adı** | SoğukKalkan |
| **Kullanıcı** | Kalite güvence (QA) sorumlusu ve vardiya amiri (masaüstü / tablet) |
| **Problem** | Personelin hijyen kilidinden dezenfeksiyon yapmadan hızlı geçmesi, bone/önlük eksikliği ve soğuk depo kapısının açık unutulması ancak ürün bozulduğunda veya denetimde fark ediliyor |
| **Kim öder** | Gıda/içecek fabrikaları, et/süt işleme tesisleri ve endüstriyel catering firmaları |
| **Kameralar** | `gida-fabrikasi-hijyen-girisi-01` (hijyen kilidi süresi ve ekipman), `gida-fabrikasi-soguk-depo-01` (soğuk depo kapı ve giriş-çıkış), `gida-fabrikasi-paketleme-01` (hat akışı) — açılışta döngü saniyeleri not edilir |
| **Motor** | Yalnız kişi tespiti (`PEOPLENET`); `hijyen_alani` (ROI Filtreleme + `tracker_id`), `hijyen_cikis` (Çizgi Geçişi), `soguk_depo_kapi` (ROI Filtreleme) |
| **Karar** | 1) Aktif vardiya açıkken `hijyen_alani` içinde **8 saniyeden az** kalıp `hijyen_cikis` çizgisini geçen kişi "Hızlı Geçiş (Eksik Dezenfeksiyon)" ihlali açar *(demo/deneme: 4 sn)*. <br>2) `soguk_depo_kapi` bölgesinde son insan hareketinden **2 dk** sonra kapı kontrolü tetiklenir *(demo/deneme: 15 sn)*. |
| **Görüntüye soru (VLM)** | 1) Hızlı geçiş veya hijyen çıkışında tek kare (kamera başına en fazla 15 sn'de bir): *"Kişi bone ve hijyen önlüğü giymiş mi? EVET veya HAYIR ile başla, eksik varsa adlandır."* <br>2) Soğuk depoda hareket bitince tek kare: *"Soğuk depo kapısı tamamen kapalı mı? EVET veya HAYIR ile başla."* |
| **Ekran** | Vardiya/parti aç-kapat kutusu, canlı **Vardiya HACCP Uyum Skoru (%0–100)**, soğuk depo açık kalma süre sayacı, kanıt görüntülü ihlal kartları ve **"Personel Uyarıldı" / "Kapı Kapatıldı" / "Yanlış Alarm"** düğmeleri |
| **Bildirim ve rapor** | 2 dk içinde kapatılmayan soğuk depo kapısı veya kritik hijyen ihlali tesis müdürüne taşınır *(demo/deneme: 30 sn)*. Vardiya bitince parti bazlı, denetime hazır **HACCP Uyum Karnesi** oluşur. |
| **Demo akışı** | 1. Yeni vardiya/parti oturumu açılır; uyum skoru %100'dür. 2. Hijyen girişinde kişi hızlı geçince (veya VLM ekipman eksiği yakalayınca) uyum skoru düşer ve kanıt görüntülü kart ekrana düşer. 3. Soğuk depo uyarısı 30 sn onaylanmazsa tesis müdürüne eskalasyon olur; QA sorumlusu **"Personel Uyarıldı"** ile kapatıp vardiya HACCP karnesini gösterir. |
| **Sonraya kalanlar** | IoT soğuk depo sıcaklık sensörü entegrasyonu, kartlı geçiş turnike kilidi (ihlalde kapıyı açmama), ERP parti/lot takibi |

## 4. Teknik Mimari Notları (`user_probe.py` ve Sınırlar)

* **Kare bütçesi (`INTERVAL = 24`):** Hazır kameralar 24 fps olduğundan saniyede 1 çağrı (`INTERVAL = 24`) hem hijyen süresini saniye hassasiyetinde ölçmek hem de ~41 ms kare bütçesini korumak için idealdir.
* **Kalış süresi hesabı:** `hijyen_alani` bölgesine giren her `tracker_id` için `ilk_gorulme_zamani` sözlükte tutulur. Aynı `tracker_id`, `hijyen_cikis` çizgisini geçtiğinde `simdi - ilk_gorulme_zamani < 8` (deneme: 4 sn) ise olay tetiklenir.
* **VLM arka plan thread'i:** `queue.Queue(maxsize=4)` + `put_nowait` kullanılır; `frame` doğrudan thread'e verilmez, `cv2.imencode(".jpg", ...)` ile JPEG baytları gönderilir. Vardiya kapalıyken VLM kuyruğuna iş atılmaz (kota dostu).
* **Hata koruması:** `user_probe.py` içinde tüm sözlük okumaları `.get()` ile yapılır ve blok `try/except` içine alınır; böylece arka arkaya 10 hata kuralına takılıp motor durmaz.

## 5. Vibe Coding İstem Dizisi (Eğitim 7 Formatı)

### Adım 0 — Plan Onayı
```
Önce yalnız adım adım bir iş planı çıkar, kod yazma. Her adımın sonunda neyi kontrol edeceğimi yaz. Ben onaylayınca ilk adımla başla.

Ürün: SoğukKalkan — gıda fabrikası kalite güvence (QA) sorumlusu için HACCP hijyen kilidi ve soğuk depo takip paneli.
Kameralar: gida-fabrikasi-hijyen-girisi-01 (panelde "hijyen_alani" bölgesi ve "hijyen_cikis" çizgisi), gida-fabrikasi-soguk-depo-01 ("soguk_depo_kapi" bölgesi).
Kurallar:
1) Sitede bir "Vardiya / Parti" oturumu açıldığında kurallar çalışsın; kapalıyken VLM sorusu sorulmasın.
2) hijyen_alani içinde 8 saniyeden az (deneme için 4 saniye) kalıp hijyen_cikis çizgisini geçen kişi için "Hızlı Geçiş (Eksik Dezenfeksiyon)" ihlali açılsın ve arka planda VLM'e "Kişi bone ve hijyen önlüğü giymiş mi? EVET veya HAYIR ile başla, eksik varsa adlandır" diye sorulsun.
3) soguk_depo_kapi bölgesinde hareket bittikten 2 dakika (deneme için 15 saniye) sonra VLM'e "Soğuk depo kapısı tamamen kapalı mı? EVET veya HAYIR ile başla" diye sorulsun; HAYIR ise "Soğuk Depo Kapısı Açık" kartı açılsın.
Ekran: Vardiya aç/kapat formu, canlı Vardiya HACCP Uyum Skoru (%0-100), kanıt görüntülü ihlal kartları ("Personel Uyarıldı", "Kapı Kapatıldı", "Yanlış Alarm" düğmeleri). 30 saniye içinde kapatılmayan kart kırmızı olup "Tesis Müdürüne Taşındı" yazsın. Vardiya kapanınca HACCP Uyum Karnesi çıksın.
```

### Adım 1 — Ekran İskeleti
```
Planın ilk adımını yap: Ana sayfada üstte Vardiya/Parti aç-kapat kutusu ve canlı HACCP Uyum Skoru (%100), ortada Hijyen Girişi ve Soğuk Depo canlı durum kartları, sağda Aktif İhlaller listesi ve altta Vardiya Sonu HACCP Karnesi alanı olsun. Şimdilik sahte verilerle çalışsın.
```

### Adım 2 — Gerçek Motor Verisi
```
Sahte sayıları kaldır. gida-fabrikasi-hijyen-girisi-01 kamerasındaki "hijyen_alani" kişi sayısını, "hijyen_cikis" geçiş sayacını ve gida-fabrikasi-soguk-depo-01 kamerasındaki "soguk_depo_kapi" kişi sayısını canlı olarak ekrana bağla. user_probe.py içinde INTERVAL = 24 kullan.
```

### Adım 3 — Karar Kuralları, VLM ve Eskalasyon
```
Vardiya açıkken çalışan iki kuralı ekle: hijyen_alani içinde 4 saniyeden az kalıp hijyen_cikis çizgisini geçenler için ihlal + VLM bone/önlük kontrolü (arka plan thread, kuyruk maxsize=4); soguk_depo_kapi bölgesinde hareket bittikten 15 saniye sonra VLM kapı kontrolü. Her ihlal HACCP uyum skorunu düşürsün; "Yanlış Alarm" işaretlenirse skor geri düzelsin. 30 saniye onaylanmayan kart "Tesis Müdürüne Taşındı" olsun.
```

### Adım 4 — Sağlamlaştırma ve Vardiya Karnesi
```
Vardiya kapatıldığında toplam geçiş, ihlal sayısı, yanlış alarm sayısı, soğuk depo açık kalma süresi ve nihai HACCP Uyum Skorunu gösteren karne sayfasını oluştur. Kameradan görüntü gelmezse "Kamera bağlantısı yok" yazsın; user_probe.py hataları try/except ile yakalayıp motoru durdurmasın.
```

---

## Teslim Öncesi Kontrol Listesi (12 Aralık, 11:45 Hedefi)

* [ ] **Eşikler kontrol edildi mi?** Deneme için küçültülen süreler (4 sn / 15 sn / 30 sn) gerçek değerlere veya sunumda açıkça belirtilen demo ayarlarına getirildi.
* [ ] **Gizli bilgi kontrolü:** Ajana *"Depoda parola, anahtar veya token var mı? Varsa çıkar"* denildi (`.env` ve `ayarlar.py` `.gitignore` içinde).
* [ ] **Dört çıktı depoda:** `README.md`, `OZET.md`, `sunum.pdf` ve `user_probe.py` dahil tüm kod GitLab'da.
* [ ] **Yedek ekran kaydı:** Olay anını, VLM teyidini ve HACCP uyum skorunun değişimini gösteren 45 saniyelik ekran kaydı hazır.