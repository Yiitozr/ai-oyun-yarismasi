# Hafta 1 — Ortak Prompt: "Zindanın Dibindeki Canavar"

> Bu metin yarışmadaki iki yapay zekâya da **birebir aynı** verilir. Değiştirilmez.

---

Bir web tarayıcısında çalışan, küçük ama epik bir 3D aksiyon oyunu yapacaksın. Oyuncu bir zindanın içinden ilerler, birkaç engeli aşar ve en sonda 2 fazlı bir boss ile savaşır. Bu repoda, sana ayrılan klasörün içinde çalış.

## 1. Teknik kurallar

- **Three.js** kullan. Derleme adımı (build) olmasın: `index.html` + JavaScript modülleri, Three.js CDN'den `importmap` ile yüklensin. Oyun GitHub Pages'te linkten açılınca doğrudan çalışmalı.
- Three.js ve onun eklentileri (GLTFLoader vb.) dışında harici kütüphane veya hazır asset **indirme**.
- 3D modeller yalnızca **Tripo** ile üretilecek ve sana GLB dosyası olarak verilecek (aşağıda, bölüm 5). Sen model dosyası üretemezsin, sadece hangi modellere ihtiyacın olduğunu yazarsın.
- **Sesler:** Ses dosyası kullanma. Bütün sesleri ve müziği **Web Audio API** ile kodla üret.
- Hedef: sıradan bir dizüstü bilgisayarda akıcı çalışması (60 FPS hedefi).
- Not: `index.html` dosyasına çift tıklayınca GLB modelleri yüklenmez (tarayıcı güvenliği). Oyun yerel bir sunucuyla (ör. VS Code Live Server) veya GitHub Pages üzerinden test edilecek. Kodunu buna göre yaz.

## 2. Oyunun akışı

Oyun üç bölümden oluşur:

### Bölüm A — Zindan girişi (savaş)
- Taş duvarlı, meşalelerle aydınlanan karanlık bir oda.
- 3–4 basit düşman (zindan muhafızı tipinde). Oyuncuya yaklaşır ve vurur, birkaç darbede ölür.
- Bütün düşmanlar ölünce bir sonraki odanın kapısı açılır.

### Bölüm B — Tuzak ve bulmaca odası (iki mekanik)
- **Mekanik 1 — Tuzak koridoru:** Zamanlaması olan tuzaklar (yerden çıkan dikenler, sallanan bıçaklar ya da benzeri). Oyuncu zamanlamayı tutturarak geçmeli. Değerse can kaybeder.
- **Mekanik 2 — Kol bulmacası:** Odada 3 kol var. Doğru sırayla çekilince boss kapısı açılır. Sıra, odadaki bir ipucundan (duvardaki semboller, ışıklar vb.) çıkarılabilmeli. Yanlış sıra kolları sıfırlar.

### Bölüm C — Boss arenası (2 fazlı boss dövüşü)
- Geniş, dairesel ya da büyük bir arena. Oyuncu girince kapı arkasından kapanır, boss sahneye görkemli bir girişle çıkar (kükreme, kamera sarsıntısı).
- **Boss'un ne olduğunu sen seç** (ejderha, taş golem, iblis ya da başka bir şey). Seçimin zindanın temasına uysun.
- Boss'un 2 fazı olsun:
  - **Faz 1 (can %100–%50):** En az 2 farklı saldırı. Saldırılardan önce oyuncunun görebileceği bir hazırlık hareketi/uyarı olsun (adil dövüş).
  - **Faz 2 (can %50–%0):** Boss öfkelensin ve dövüş belirgin şekilde değişsin:
    - Daha hızlı, saldırıları art arda (kombo)
    - En az 1 yeni saldırı
    - Arena değişsin (ör. zeminin bir kısmı tehlikeli hale gelir veya boss yardımcı düşmanlar çağırır)
    - Görsel olarak da değişsin (renk, parlama, ışık)
- Faz geçişinde kısa bir an olsun: boss kükrer, ekran sarsılır, faz göstergesi değişir.
- Boss ölünce epik bir final: yavaş çekim veya patlama efekti, ardından zafer ekranı.

## 3. Oyuncu (kahraman)

- Üçüncü şahıs kamera, kahramanın arkasından takip eder. Kamera duvarların içine girmesin.
- **Kontroller:**
  - `WASD` — hareket
  - `Fare` — kamerayı çevirme
  - `Sol tık` — kılıç saldırısı (art arda basınca 2–3 vuruşluk kombo)
  - `Boşluk` — kaçınma yuvarlanması (kısa süre hasar almaz)
  - `E` — etkileşim (kol çekmek)
- Oyuncunun bir can barı var. Can sıfırlanınca "Öldün" ekranı çıkar ve oyuncu **içinde bulunduğu bölümün başından** tekrar başlar.

## 4. Arayüz ve his

- Ekranda: oyuncu can barı; boss dövüşünde üstte büyük boss can barı, boss adı ve faz göstergesi.
- Başlangıç ekranı: oyunun adı + "Başlamak için tıkla".
- Vuruş hissi: düşmana vurunca kısa bir parlama/sarsıntı ve vuruş sesi.
- **Sesler (Web Audio ile):** kılıç savurma, vuruş, oyuncu hasar alması, kaçınma, kol çekme, kapı açılması, tuzak sesi, boss kükremesi, boss saldırıları, faz geçişi, zafer. Arka planda karanlık bir zindan ambiyansı, boss dövüşünde daha yoğun bir müzik.

## 5. Tripo modelleri (ilk işin bu)

Kod yazmaya başlamadan önce, klasörüne `TRIPO_MODELLER.md` adında bir dosya yaz. İçinde **en fazla 6 model** olsun. Her model için:

- **Dosya adı** (ör. `kahraman.glb`)
- **Tripo prompt'u** (İngilizce, tek paragraf; Tripo'ya kelimesi kelimesine bu metin girilecek)
- **Oyundaki boyutu ve yönü** (ör. "yaklaşık 1,8 metre boyunda, ayakta, +Z yönüne bakıyor")
- **Animasyon gerekiyor mu** (ör. "yürüme ve saldırı animasyonu gerekli")

Kurallar:
- Prompt'ların kelimesi kelimesine Tripo'ya girilecek ve **ilk çıkan sonuç** kullanılacak. Yeniden üretme yok, o yüzden prompt'ları dikkatli yaz.
- Duvar, zemin, meşale gibi basit parçaları Three.js ile kendin oluşturabilirsin. 6 model hakkını oyunda en çok göze çarpacak şeylere ayır.
- Modeller sana sonradan `assets/models/` klasörüne konacak. O zamana kadar oyun **yer tutucu şekillerle** (kutular, kapsüller vb.) eksiksiz oynanabilir olmalı. Modelin dosyası klasöre konunca kod onu otomatik yüklesin. Dosya yoksa yer tutucu kullanılsın.
- Modeller farklı boyutta ve yönde gelebilir. Her model için kodda boyut ve döndürme ayarını tek bir yerde topla ki kolayca düzeltilebilsin.

## 6. Çalışma ve kayıt kuralları

Bu proje turlar halinde ilerleyecek. Bu ilk mesaj **Tur 1**. Sonraki turlarda sana geri bildirim verilecek.

- **Tur 1'de beklenen:** `TRIPO_MODELLER.md` + yer tutucularla baştan sona oynanabilen ilk sürüm (zindan girişi → tuzak/bulmaca odası → 2 fazlı boss → zafer).
- Her turun sonunda klasördeki `KAYIT.md` dosyasına şu biçimde ekleme yap (kısa tut, her alan en fazla 3 madde):

```
## Tur N
**Ne yaptım:**
- ...
**Ne bozuldu / ne zorladı:**
- ...
**Neyi düzelttim / neyi bilerek bıraktım:**
- ...
```

- Her turun sonunda tek bir commit at. Commit mesajı: `Tur N: <bir cümlelik özet>`
- Yalnızca sana ayrılan klasörde çalış, başka klasöre dokunma.
- Bu repo herkese açık (public). Dosyalara, `KAYIT.md`'ye ve commit mesajlarına kişisel bilgi, bilgisayarın dosya yolları (ör. `C:\Users\...`), kullanıcı adı, e-posta veya API anahtarı yazma.

## 7. Bitti sayılması için

- [ ] GitHub Pages / yerel sunucuda hatasız açılıyor
- [ ] Zindan girişi: düşmanlar savaşıyor, ölünce kapı açılıyor
- [ ] Tuzak koridoru zamanlamayla geçilebiliyor
- [ ] Kol bulmacası ipucundan çözülebiliyor, yanlış sıra sıfırlanıyor
- [ ] Boss'un 2 fazı var, 2. fazda belirgin şekilde farklı davranıyor, faz geçişi belli oluyor
- [ ] Ölünce bölüm başından tekrar başlanıyor, boss ölünce zafer ekranı çıkıyor
- [ ] Bütün sesler çalışıyor
- [ ] Modeller yokken yer tutucularla, modeller gelince modellerle çalışıyor
