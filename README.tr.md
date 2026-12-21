# TaskWork

[English](README.md) · **Türkçe**

**Görevler, takvim ve ritüeller tek yerde.**

TaskWork; yapılacak işleri, zaman planını, alışkanlıkları ve günlük değerlendirmeyi
aynı kişisel yaşam panosunda birleştiren web ve mobil uygulamadır.

| Bağlantı | Kullanım |
| --- | --- |
| [Canlı web uygulaması](https://taskwork.mehmetfatihdogan.com.tr/) | Tarayıcıdan kullanma |
| [Tanıtım ve kullanım bilgisi](https://taskwork.mehmetfatihdogan.com.tr/bilgi) | Özellikler, ekranlar ve sık sorulan sorular |
| [App Store](https://apps.apple.com/app/id6817678838) | iPhone uygulaması |
| [Google Play](https://play.google.com/store/apps/details?id=com.mehmetfatihdogan.taskwork) | Android uygulaması |

![TaskWork: görev kartları, kategoriler ve günlük çalışma panosu](assets/pano-tr.webp)

## Özellikler

- **Görev panoları:** kategoriler, kartlar, alt görevler, etiketler, öncelik ve tarih; sürükle/bırak ile düzenleme.
- **Günlük akış:** Bugün, Gelen kutusu ve Tamamlanan görünümleri; arama ve filtreler.
- **Takvim:** etkinlikler ve görevleri aynı zaman planında görme; ICS içe/dışa aktarma ve yalnız sen istediğinde çalışan çift yönlü Google Calendar aktarımı.
- **Ritüeller:** alışkanlık sıklığı ve günlük tamamlama takibi.
- **Odak:** çalışma oturumları ve zamanlayıcı; arkadaşlarla yalnız haftalık odak toplamını karşılaştırma.
- **Günlük değerlendirme:** notlar, gün değerlendirmesi ve geçmiş kayıtları.
- **Ortak panolar:** kullanıcı adıyla kişi davet etme, kartları birlikte düzenleme, atama ve değişiklik geçmişini görme.
- **Cihazlar arasında kullanım:** üye olmadan başlama, isteğe bağlı hesap eşitlemesi; çevrimdışı çalışma, Türkçe/İngilizce ve açık/koyu tema.
- **Mobil:** Android ve iPhone/iPad uygulamaları, ana ekran widget'ı ve hatırlatıcı bildirimleri.
- **Verin sende:** JSON yedeği, görevler için CSV/Markdown, günlük için PDF ve takvim için ICS dışa aktarma.

<details>
<summary>Mobil günlük görünümü</summary>

<img src="assets/gunluk.png" alt="TaskWork mobil günlük değerlendirme ekranı" width="360">

</details>

## Teknoloji

| Katman | Teknoloji ve görevi |
| --- | --- |
| Web | React, TypeScript, Vite; ortak arayüz ve uygulama mantığı |
| Yerel veri | Tarayıcı/cihaz depolaması; çevrimdışı kayıt ve çalışma |
| Hesap ve eşitleme | Supabase Auth, PostgreSQL ve erişim politikaları |
| Mobil | Capacitor; aynı web çekirdeğinin Android/iOS paketlenmesi |
| Cihaz entegrasyonları | Yerel bildirim, takvim, paylaşım ve platform köprüleri |
| Otomatik kontroller | Vitest, TypeScript, Biome ve derleme kontrolleri |

## Mimari

```mermaid
flowchart LR
    Browser[Web tarayıcısı] --> Core[React / TypeScript uygulama çekirdeği]
    Mobile[Android / iOS - Capacitor] --> Core
    Core --> Local[(Cihazdaki yerel veri)]
    Core <-->|Hesapla isteğe bağlı eşitleme| Cloud[Supabase Auth / PostgreSQL]
    Mobile --> Native[Bildirim, takvim ve platform köprüleri]
```

Web ve mobil, aynı uygulama çekirdeğini kullanır. Mobilde platform özellikleri
ayrı köprülerle bağlanır. Yerel kayıt ve hesap eşitlemesi birlikte çalışır;
hesap/ortak pano erişimi sunucu tarafı politikalarıyla sınırlandırılır.

## Geliştirici

**Mehmet Fatih Doğan** — ürün ve arayüz tasarımı, uygulama mantığı, veri/eşitleme,
mobil entegrasyonlar, testler ve yayın akışı.

[Portfolyo ve iletişim](https://mehmetfatihdogan.com.tr/) · [GitHub](https://github.com/fatihdogann)

Bu depo ürün tanıtımı ve mimari özetini içerir. Görseller örnek kullanım verileri
gösterir; gizlilik ve kullanım koşulları canlı sitededir.
