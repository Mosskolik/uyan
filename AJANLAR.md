# Yapay Zeka Ajan Ekibim 🤖🤖🤖

Bu klasörde, **API anahtarı gerektirmeyen**, birlikte çalışan üç yapay zeka ajanı var. Hepsi **Claude Code** içinde, kendi Claude hesabınla çalışır. Ek bir ücret ya da kurulum gerekmez.

| Ajan | Dosya | Ne yapar? | Ne yapamaz? |
|---|---|---|---|
| 🔍 **arastirmaci** | `.claude/agents/arastirmaci.md` | Dosyaları okur, internette arar, bulduklarını özetler | Dosya değiştiremez |
| ✍️ **yazar** | `.claude/agents/yazar.md` | Notlardan metin/belge/kod üretir, dosyaya yazar | İnternete çıkamaz |
| 🧐 **denetci** | `.claude/agents/denetci.md` | Yazılanı kontrol eder, sorunları listeler | Dosya değiştiremez |

Bunları yöneten **`/ekip`** komutu (`.claude/skills/ekip/SKILL.md`) ajanları sırayla çalıştırır:

```
görev ─► 🔍 araştırmacı ─► ✍️ yazar ─► 🧐 denetçi ─┬─► ONAY ─► sana rapor
                              ▲                    │
                              └── DÜZELTME (en fazla 2 tur)
```

## Nasıl kullanılır?

Bu depoyu Claude Code'da aç (claude.ai/code, masaüstü uygulaması ya da terminalde `claude`) ve şöyle yaz:

```
/ekip UYAN için README'ye "Sık Sorulan Sorular" bölümü ekle
```

```
/ekip uyan.py'deki alarm sesinin nasıl yükseldiğini açıklayan kısa bir belge yaz
```

Ajanları tek tek de çağırabilirsin:

```
arastirmaci ajanıyla MediaPipe'ın göz kırpma skorunun nasıl çalıştığını araştır
```

```
denetci ajanıyla uyan.py dosyasını kontrol et
```

`/agents` komutu yüklü tüm ajanları listeler.

## Kendi ajanını yapmak

`.claude/agents/` klasörüne yeni bir `.md` dosyası koyman yeterli. Şablon:

```markdown
---
name: cevirmen
description: Metinleri Türkçe ile İngilizce arasında çeviren ajan. Kullanıcı çeviri istediğinde kullan.
tools: Read, Write
---

Sen deneyimli bir çevirmensin. Anlamı koru, doğal bir dil kullan.
Teknik terimleri çevirme, parantez içinde açıkla.
Çıktın: yalnızca çeviri, sonunda emin olmadığın kelimelerin listesi.
```

**Alanlar:**
- **`name`**: Ajanın adı. Küçük harf kullan, Türkçe karakter ve boşluk kullanma (`cevirmen`, `kod-yazari`).
- **`description`**: Çok önemli. Claude, ajanı **ne zaman** kullanacağına buna bakarak karar verir. "... için kullan" diye bitir.
- **`tools`**: Ajanın kullanabileceği araçlar. Yazarsan yalnızca bunları kullanır; hiç yazmazsan hepsini kullanabilir. Sık kullanılanlar:
  - `Read`, `Grep`, `Glob`: dosya okuma ve arama
  - `Write`, `Edit`: dosya yazma ve değiştirme
  - `Bash`: komut çalıştırma
  - `WebSearch`, `WebFetch`: internette arama ve sayfa okuma
- **Alttaki metin**: Ajanın kişiliği ve kuralları (sistem talimatı). Ne kadar net yazarsan o kadar iyi çalışır.

**İyi bir ajan için ipuçları:**
1. **Tek iş, tek ajan.** "Her şeyi yapan" ajan yerine küçük, uzman ajanlar yap.
2. **En az yetki.** Denetleyen ajana `Write` verme; o zaman yanlışlıkla bir şeyi bozamaz.
3. **Çıktı biçimini belirt.** "Çıktın: ..." diye yaz. Böylece bir sonraki ajan çıktıyı kolayca kullanır.
4. **Uydurmayı yasakla.** "Emin değilsen söyle" kuralı hataları büyük ölçüde azaltır.

## Yeni bir ekip (iş akışı) yapmak

`.claude/skills/<ad>/SKILL.md` dosyası bir `/<ad>` komutu oluşturur. `ekip` dosyasını kopyalayıp adımları değiştirebilirsin. Örnek fikirler:
- `/haber`: araştırmacı → yazar (bülten yazar) → denetçi
- `/kod`: araştırmacı → yazar (kod yazar) → test ajanı (`Bash` ile testleri çalıştırır) → denetçi

> **Not:** Alt ajanlar başka alt ajan çağıramaz. Ajanlar arasındaki bilgiyi her zaman ana Claude (yönetici) taşır; skill dosyası da tam olarak bunu tarif eder.

## Tamamen çevrimdışı istersen

Bu ajanlar Claude hesabınla çalışır ve internet bağlantısı ister. İnternetsiz ve tamamen kendi bilgisayarında çalışan ajanlar istersen **Ollama** ile yerel bir model (ör. Llama, Qwen) kurup Python'la benzer bir ekip yazmak da mümkün. Bunun için bilgisayarının güçlü olması gerekir (en az 16 GB RAM önerilir).
