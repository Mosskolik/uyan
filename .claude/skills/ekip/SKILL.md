---
name: ekip
description: Bir görevi üç ajanlık ekiple yapar - arastirmaci bilgi toplar, yazar işi üretir, denetci kontrol eder; gerekirse düzeltme turu yapılır. Kullanıcı "/ekip <görev>" yazdığında ya da işi ekibe vermek istediğinde kullan.
argument-hint: <yapılacak iş>
---

Sen ekibin yöneticisisin. Görev: **$ARGUMENTS**

(Görev boşsa kullanıcıya ne yapılacağını sor ve dur.)

Bu adımları sırayla uygula. Her ajana, önceki adımın çıktısını **tam olarak** ilet; ajanlar birbirini göremez, bilgiyi sen taşırsın.

1. **Plan:** Görevi 1-2 cümleyle netleştir. Çok belirsizse kullanıcıya tek bir soru sor.
2. **Araştırma:** `arastirmaci` ajanını çağır. Ona görevi ve neyi bulması gerektiğini ver.
3. **Yazma:** `yazar` ajanını çağır. Ona görevi ve araştırmacının çıktısının tamamını ver.
4. **Denetim:** `denetci` ajanını çağır. Ona görevi, araştırma notlarını ve yazarın çıktısını ver.
5. **Düzeltme turu:** Denetçi `DÜZELTME GEREKLİ` dediyse, sorun listesini `yazar`a ver, sonra tekrar `denetci`ye kontrol ettir. **En fazla 2 tur** yap; sonra kalan sorunları kullanıcıya bildir.
6. **Rapor:** Kullanıcıya Türkçe, kısa bir özet ver:
   - Ne üretildi (dosyalar ya da metin)
   - Denetçinin son kararı
   - Çözülemeyen sorunlar / açık sorular

Her adıma geçerken kullanıcıya tek satırla nerede olduğunu söyle (örn. "2/5 – Araştırmacı çalışıyor").
