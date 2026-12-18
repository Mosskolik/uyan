# UYAN 😴➜⏰

Bilgisayarının kamerasıyla seni izler. **Gözlerin birkaç saniyeden uzun kapalı kalırsa ya da yüzün / başın 10 saniye kameradan kaybolursa veya öne düşerse** (yani uyuyakalırsan) **kulaklığından / hoparlöründen gittikçe yükselen bir alarm** çalar. Gözlerini 2 saniye açık tuttuğunda alarm kendiliğinden susar.

## Nasıl çalışır?

1. **Kamera:** Web kameran her kareyi okur (görüntü hiçbir yere gönderilmez, her şey bilgisayarında işlenir).
2. **Göz takibi:** Google MediaPipe yüz modeli yüzünde 478 nokta bulur. İki ölçüm birlikte kullanılır: göz kapakları arasındaki mesafe (*göz açıklığı*, EAR) ve modelin kendi *göz kırpma skoru*. Kırpma skoru gözlük parlamasından çok daha az etkilendiği için **gözlükle de** yanlış alarm vermez. Tek karelik hatalar (parlama, anlık titreme) sayaçları sıfırlamaz.
3. **Kalibrasyon:** Program açılınca "KALİBRASYON BAŞLIYOR" yazar ve kısa bir ses çıkar. Ardından ekranda **3-2-1 geri sayım** olur: bu sürede gözlüğün takılıyken, gözlerin açık düz kameraya bak. Sonunda **BAŞARILI** (yükselen ses) ya da **BAŞARISIZ + sebebi** (kalın ses) yazar; başarısızsa kendiliğinden tekrar dener. Kalibrasyon senin gözüne ve normal baş duruşuna göre eşikleri ayarlar.
4. **Alarm:** Gözler `--sure` saniye (varsayılan 3) kapalı kalırsa **veya yüzün `--yuz-yok` saniye (varsayılan 10) görünmezse ya da başın kalibrasyondaki duruşa göre 30°'den fazla öne/arkaya düşerse** alarm çalar. Ses, Windows/Mac'te **varsayılan ses çıkışından** çıkar, yani kulaklık takılıysa kulaklıktan. Ses %30'dan başlayıp ~10 saniyede en yükseğe çıkar, ekran kırmızı yanıp söner ve pencere öne gelir.
5. **Susma:** Gözlerini 2 saniye açık tut → alarm susar. Ya da ekrandaki **SUSTUR** düğmesine tıkla / **BOŞLUK** tuşuna bas. Programı kapatmak için sağ üstteki **KAPAT** düğmesine tıkla.

## Kurulum

### Seçenek A – Hazır .exe (Windows, Python gerekmez)
GitHub'da bu deponun **Actions** sekmesine gir → en son "Windows exe olustur" çalışmasına tıkla → en alttaki **UYAN-windows** dosyasını indir, zip'ten çıkar, `UYAN.exe`'ye çift tıkla.

> Windows "bilinmeyen yayıncı" uyarısı verirse **Ek bilgi → Yine de çalıştır** de.

### Seçenek B – Python ile (Windows / Mac / Linux)
1. [Python 3.10–3.12](https://www.python.org/downloads/) kur (Windows'ta kurulumda **"Add Python to PATH"** kutusunu işaretle).
2. Bu klasörde:
   - **Windows:** `baslat.bat` dosyasına çift tıkla.
   - **Mac / Linux:** terminalde `./baslat.sh`
   
   İlk açılışta gerekli paketler otomatik kurulur (birkaç dakika sürebilir).

Kendin exe üretmek istersen Windows'ta `exe_yap.bat`'a çift tıkla → `dist\UYAN.exe`.

## Ayarlar

```bash
python uyan.py --sure 5            # 5 saniye göz kapalı kalınca çal
python uyan.py --yuz-yok 20        # yüz 20 sn görünmezse çal (varsayılan 10)
python uyan.py --yuz-yok 0         # yüz kaybolunca alarmı kapat
python uyan.py --bas-acisi 40      # baş 40° düşünce 'baş düştü' say (varsayılan 30, 0 = kapalı)
python uyan.py --ses alarm.mp3     # kendi alarm sesini (mp3/wav/ogg) kullan
python uyan.py --ses-seviyesi 0.6  # en yüksek ses seviyesi (0-1)
python uyan.py --uyanik-sure 3     # alarmın susması için 3 sn gözler açık
python uyan.py --kamera 1          # ikinci kamerayı kullan
python uyan.py --haar              # MediaPipe çalışmazsa basit yedek yöntem
python uyan.py --esik 0.22         # göz kapalı eşiğini elle ver (verilmezse kalibrasyondan hesaplanır)
python uyan.py --pencere-yok       # kamera penceresini gösterme (çıkmak için Ctrl+C)
```
> `--esik` yalnızca göz açıklığı (EAR) ölçümünü etkiler. Normal modda alarm kararını büyük ölçüde modelin göz kırpma skoru verdiği için etkisi sınırlıdır; en çok `--haar` modunda işe yarar.
>
> `--pencere-yok` ile düğmeler ve tuşlar çalışmaz; alarmı yalnızca gözlerini açık tutarak susturabilirsin.

Exe için de aynı: `UYAN.exe --sure 5 --yuz-yok 15`

| Tuş | İşlev |
|---|---|
| **KAPAT** düğmesi (sağ üst) / `q` / `ESC` | Çıkış |
| **SUSTUR** düğmesi (alarm çalarken) | Alarmı sustur (5 sn tekrar çalmaz) |
| `BOŞLUK` | Alarmı sustur (5 sn tekrar çalmaz) |
| `c` | Yeniden kalibre et |

## İpuçları
- Yüzüne iyi ışık gelsin; karanlıkta kamera gözlerini göremez.
- Kamera yüzünü önden görsün; çok aşağıdan/yandan açılar hassasiyeti düşürür.
- **Gözlük:** Kalibrasyonu mutlaka gözlüğün takılıyken yap. Parlamayı azaltmak için ekran parlaklığını biraz düşür ya da ışığı yandan değil önden al. Gözlüğü taktıysan/çıkardıysan `c` ile yeniden kalibre et.
- Yanlış alarm çok oluyorsa `--sure` değerini artır; geç algılıyorsa `--esik 0.22` gibi daha yüksek bir eşik dene.
- Bilgisayarın uyku moduna geçmesin (Güç ayarlarından "Ekranı kapatma / Uyku: Hiçbir zaman").
- Masadan kalkacaksan programı kapat; yüzün görünmezse 10 sn sonra alarm çalar.
- Program internete bağlanmaz ve Claude kullanmaz (sadece ilk açılışta, exe paketinde değilse, yüz modelini bir kez indirir).
- Ses seviyesini sistemde de açık tut; program sistem sesini aşamaz.

## Sık Sorulan Sorular

### Kamera açılmıyor, ne yapmalıyım?
Program `HATA: Kamera acilamadi` yazıp kapanıyorsa kamerayı başka bir uygulama kullanıyor olabilir ya da kamera izni verilmemiş olabilir. O uygulamayı kapat, kamera iznini aç ve tekrar dene. Birden fazla kameran varsa `--kamera 1` (sonra `2`...) dene. Pencere açılıp görüntü hiç gelmiyorsa program hata vermeden bekler ve donmuş görünür; bu durumda `q` / `ESC` / **KAPAT** çalışmaz. Programı terminalde `Ctrl+C` ile ya da terminal penceresini kapatarak durdur, sonra başka bir kamera numarasıyla yeniden başlat.

### Gözlükle çalışır mı?
Evet. Neden yanlış alarm vermediğini yukarıdaki **Nasıl çalışır?** bölümünün 2. maddesinde, gözlükle kalibrasyonu da **İpuçları** bölümündeki **Gözlük** maddesinde bulabilirsin.

### Çok fazla yanlış alarm veriyor, ne yapayım?
Önce sebebine bak: alarm çalınca terminale `GOZLER KAPALI`, `YUZ GORUNMUYOR` ya da `BAS DUSTU` yazar. Gözler yüzünden çalıyorsa `--sure` değerini artır. Yüz kaybolunca çalıyorsa `--yuz-yok` değerini artır ya da `0` yapıp kapat. Başını eğerek çalışıyorsan `--bas-acisi` değerini artır ya da `0` yap. Oturuşunu ya da ışığı değiştirdiysen `c` ile yeniden kalibre et.

### Alarmı duymuyorum.
Ses, Windows/Mac'te sistemin varsayılan ses çıkışından gelir; sistem sesinin açık olduğundan ve doğru çıkışın seçili olduğundan emin ol. `--ses-seviyesi` ile düşük bir değer verdiysen yükselt (en fazla `1`). Terminalde `pygame ile ses acilamadi` uyarısı görüyorsan program yedek bip sesine geçmiştir; `--ses` ile verdiğin dosya açılamazsa da aynısı olur. Bu durumda Mac/Linux'ta kalibrasyon sesleri çalmaz, alarm da yalnızca terminal zili olarak çıkar.

### Görüntüm kaydediliyor ya da bir yere gönderiliyor mu?
Hayır. Görüntü yalnızca bilgisayarında işlenir, hiçbir yere kaydedilmez ve gönderilmez. Programın internete tek çıkışı, ilk açılışta yüz modelini (`face_landmarker.task`, ~4 MB) bir kez indirip program klasörüne kaydetmektir. Hazır exe paketinde bu dosya zaten `UYAN.exe`'nin yanında gelir.

### İnternet yoksa ya da MediaPipe hata verirse ne olur?
Program kapanmaz: terminale `MediaPipe kullanilamadi` yazar ve kendiliğinden basit yedek yönteme geçer. Bu yöntem daha az hassastır; kalibrasyon ve baş düşme kontrolü yoktur, sabit bir eşik kullanır. İnternet yüzünden olduysa, internete bağlıyken programı bir kez aç; model iner ve sonraki açılışlarda internet gerekmez. Yedek yöntemi elle seçmek için `--haar` kullan.

### İlk kurulum yarıda kaldı, şimdi program açılmıyor.
`baslat.bat` / `baslat.sh`, program klasöründe `.venv` klasörü varsa kurulumu atlar. Kurulum yarıda kalsa bile bu klasör oluşmuş olabilir, bu yüzden eksik paketler bir daha kurulmaz. Program klasöründeki `.venv` klasörünü sil (Mac/Linux'ta gizli klasördür) ve `baslat`'ı yeniden çalıştır; kurulum baştan yapılır.

### Kalibrasyon sürekli BAŞARISIZ oluyor.
Ekranda sebebi yazar; ona göre düzelt:
- **Yüz yeterince görünmedi:** yüzüne daha çok ışık ver, kameraya önden bak.
- **Gözler kapalı göründü:** geri sayım boyunca gözlerini iyice açık tut.
- **Çok hareket ettin:** geri sayım bitene kadar başını sabit tut.

### Karanlık odada kullanabilir miyim?
Pek değil. Program ışığa göre kendini ayarlamaz; karanlıkta kamera yüzünü bulamaz. Kalibrasyon **Yüz yeterince görünmedi** diye başarısız olur, izleme sırasında da yüzün görünmediği için `--yuz-yok` süresi (varsayılan 10 sn) dolunca alarm çalar.

### Gözlerimi açtım ama alarm susmuyor.
Alarmın kendiliğinden susması için yüzün görünmeli, başın kalibrasyondaki duruşuna yakın olmalı ve gözlerin `--uyanik-sure` (varsayılan 2) saniye açık kalmalı. Başın hâlâ öne/arkaya düşük sayılıyorsa alarm susmaz. Hemen susturmak için **SUSTUR** düğmesine tıkla ya da **BOŞLUK** tuşuna bas (alarm 5 sn susar; sebep sürerse yeniden çalar); duruşunu değiştirdiysen `c` ile yeniden kalibre et.

> ⚠️ Bu program sadece bir yardımcıdır; araç kullanırken ya da güvenliğin uyanık kalmana bağlıyken buna güvenme.

## Yapay zeka ajan ekibi

Bu depoda Claude Code ile çalışan üç ajanlık bir ekip de var (araştırmacı, yazar, denetçi). Kullanımı ve kendi ajanını yapma rehberi: [AJANLAR.md](AJANLAR.md)
