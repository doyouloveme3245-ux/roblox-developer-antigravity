# Roblox Developer Skill for Antigravity | v3.0.0

Bu paket, Antigravity'nin her tür Roblox projesinde genel amaçlı bir Roblox geliştiricisi gibi çalışmasına yardımcı olur. Teknik skill talimatları İngilizce, kullanıcıyla iletişim dili varsayılan olarak Türkçedir.

## Kurulum

1. Depodaki `roblox-developer-antigravity-skill-v3.0.0.tar.xz` dosyasını indir.
2. Arşivi çıkart. Windows'ta 7-Zip ile açabilirsin.
3. Çıkartılan `roblox-developer-github/` klasörünün içindeki `.agents/` klasörünü Antigravity çalışma alanının ana dizinine kopyala.
4. Antigravity çalışma alanını yeniden aç veya skill listesini yenile.
5. Roblox ile ilgili bir görev verirken `roblox-developer` skill'ini kullanmasını iste.

Kurulumdan sonra proje yapısı şu şekilde görünmelidir:

```text
<your-project>/
└── .agents/
    └── skills/
        └── roblox-developer/
            ├── SKILL.md
            ├── references/
            ├── starter-kits/
            └── templates/
```

Skill otomatik algılanmazsa Antigravity'nin Customizations / Skills bölümünü ve güncel dokümantasyonu kontrol et: https://antigravity.google/docs/skills

## v3.0.0 içeriği

- Genel Roblox geliştirme için ana skill talimatları.
- Proje mimarisi, Luau, ağ güvenliği, veri kalıcılığı, UI, oyun mekaniği, Studio iş akışı, hata ayıklama, test ve performans referansları.
- Tekrar kullanılabilir Luau şablonları.
- Server-authoritative Shop başlangıç kiti.
- Türkçe kurulum ve sürüm belgeleri.

## Örnek mağaza kitini kurma

`.agents/skills/roblox-developer/starter-kits/ServerAuthoritativeShop/README.md` dosyasındaki nesne hiyerarşisini Roblox Studio'da oluştur. Kaynak dosyaları README'de belirtilen Script, LocalScript veya ModuleScript nesnelerine yerleştir. Örnek sistem, test amaçlı geçici Cash verir ve katalogda tanımlı bir Tool'un satın alınmasını sunucu tarafında doğrular.

## Önemli sınırlamalar

- Şablonlar her projeye doğrudan yapıştırılacak evrensel kodlar değildir. Antigravity önce mevcut projeyi incelemeli ve kodu projeye uyarlamalıdır.
- Örnek mağaza para verisini kaydetmez ve Robux / MarketplaceService satın alma sistemi değildir.
- Örnek DataStore modülü session-locking veya tam bir profil yönetimi çözümü değildir. Değerli envanter, takas veya eşzamanlı sunucu oturumları için tek başına kullanılmamalıdır.
- Skill, Antigravity'ye Roblox Studio bağlantısı kazandırmaz. Studio MCP veya başka harici araçların ayrıca kurulmuş ve yetkilendirilmiş olması gerekir.
- Canlı oyunu yayımlamak, canlı veriyi silmek veya geri alınması zor değişiklikler yapmak için kullanıcı onayı gerekir.
- Kod incelemesi, gerçek Studio playtest'inin yerini tutmaz.

## Dil

Skill'in teknik yönergeleri İngilizcedir. Kullanıcıyla iletişim varsayılan olarak Türkçedir.
