# 📖 README.md — OwO Tarzı Discord Ekonomi Botu

Aşağıdaki `README.md` dosyasını projenin kök dizinine kaydedin. Kurulumdan komut listesine kadar her şeyi kapsıyor.

---

```markdown
<div align="center">

# 💖 OwO Tarzı Discord Ekonomi Botu

**Python + discord.py ile yazılmış, tam özellikli, slash komutlu Discord ekonomi botu.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://python.org)
[![discord.py](https://img.shields.io/badge/discord.py-2.3%2B-5865F2?logo=discord&logoColor=white)](https://discordpy.readthedocs.io)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-success)]()

*Ekonomi • Kumar • Evcil Hayvan • Prestij • Rozetler • Mağaza • Seviye Sistemi*

</div>

---

## 📚 İçindekiler

- [✨ Özellikler](#-özellikler)
- [📋 Gereksinimler](#-gereksinimler)
- [🚀 Kurulum](#-kurulum)
  - [1. Discord Botu Oluşturma](#1-discord-botu-oluşturma)
  - [2. Projeyi İndirme](#2-projeyi-indirme)
  - [3. Bağımlılıkları Yükleme](#3-bağımlılıkları-yükleme)
  - [4. Yapılandırma](#4-yapılandırma)
  - [5. Botu Çalıştırma](#5-botu-çalıştırma)
- [🎮 Komut Listesi](#-komut-listesi)
- [📁 Proje Yapısı](#-proje-yapısı)
- [⚙️ Yapılandırma Detayları](#️-yapılandırma-detayları)
- [🐛 Sık Karşılaşılan Sorunlar](#-sık-karşılaşılan-sorunlar)
- [🎨 Özelleştirme](#-özelleştirme)
- [📜 Lisans](#-lisans)

---

## ✨ Özellikler

### 💰 Ekonomi Sistemi
- **Bakiye yönetimi** — kazan, harca, transfer et
- **Günlük ödül** — seri bonusları ile (7 gün = 2x, 30 gün = 3x)
- **Çalışma sistemi** — `/work` ile 30 dakikada bir para kazan
- **Soygun** — `/rob` ile risk alarak para çal
- **Dilenme** — `/beg` ile şansını dene

### 🎮 Oyunlar
- **Mines** — mayın tarlası, canlı çarpan, cashout butonlu
- **Slot makinesi** — 6 sembollü, jackpot 5x ödüllü
- **Yazı tura** — %50 kazanma şanslı klasik
- **Trivia** — 30 saniyede cevapla, para kazan
- **Zar atma** — 2-100 yüz arası

### ⭐ İlerleme Sistemi
- **Seviye & XP** — her aksiyonda XP kazan, tier atla
- **14+ Rozet** — otomatik tetiklenen başarımlar
- **Prestij** — endgame sıfırlama, kalıcı %10 bonus
- **Günlük görevler** — `/quests` ile görev takibi

### 🐾 Evcil Hayvanlar
- 14 farklı hayvan türü (Fare → Ejderha)
- Nadirlik sistemi (Yaygın → Efsanevi)
- Hayvan savaşları — güç bazlı savaş
- Özel pet satın alma

### 🛒 Mağaza
- Başlıklar (Acemi → Efsane)
- Lootbox — rastgele eşya
- XP boost — 2x kazanç
- Özel pet

### 🎭 Sosyal
- **Ship** — iki kişiyi shiple
- **8-ball** — sorularına cevap al

### 💎 Görsellik
- **12 renkli tema** (OwO pembe-merkezli)
- **Sayı formatlama** (1.5K, 2.3M, 1.2B)
- **İlerleme çubukları** (`████░░░░`)
- **Açılır menülü yardım**
- **Otomatik presence rotation** (30sn'de bir değişir)
- **Level-up bildirimleri**

---

## 📋 Gereksinimler

| Gereksinim | Minimum | Önerilen |
|:--|:--|:--|
| **Python** | 3.10 | 3.11+ |
| **discord.py** | 2.3 | 2.4+ |
| **İşletim Sistemi** | Windows / Linux / macOS | Linux (VPS) |
| **RAM** | 128 MB | 512 MB |
| **Discord Bot Token** | ✅ | ✅ |

---

## 🚀 Kurulum

### 1. Discord Botu Oluşturma

Botu çalıştırmak için önce Discord üzerinde bir **bot uygulaması** oluşturmanız gerekir.

1. [Discord Developer Portal](https://discord.com/developers/applications)'a gidin
2. Sağ üstte **"New Application"** butonuna tıklayın
3. Bota bir isim verin → **Create**
4. Sol menüden **"Bot"** sekmesine geçin → **"Add Bot"** → **"Yes, do it!"**
5. **Token**'ı kopyalayın (bir yere not edin — bir daha gösterilmez)
6. **"Privileged Gateway Intents"** bölümünde şunları **açın**:
   - ✅ **Message Content Intent** (zorunlu)
   - ✅ **Server Members Intent** (önerilir)
7. Sol menüden **"OAuth2" → "URL Generator"**:
   - **Scopes:** `bot`, `applications.commands`
   - **Bot Permissions:** `Send Messages`, `Embed Links`, `Use Slash Commands`, `Read Message History`
   - Oluşan URL'i kopyalayıp tarayıcıda açın ve botu sunucunuza ekleyin

### 2. Projeyi İndirme

```bash
# Git ile
git clone https://github.com/kullanici/owo-bot.git
cd owo-bot

# Veya ZIP olarak indirdiyseniz
unzip owo-bot.zip
cd owo-bot
```

> **Yapı sıfırdan kuruyorsanız**, tüm dosyaları yukarıdaki [Proje Yapısı](#-proje-yapısı) bölümüne göre manuel oluşturun.

### 3. Bağımlılıkları Yükleme

**Önerilen: Sanal ortam kullanın** (izole Python kurulumu):

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux / macOS
python3 -m venv venv
source venv/bin/activate
```

Ardından gerekli kütüphaneleri yükleyin:

```bash
pip install -U discord.py python-dotenv
```

Veya `requirements.txt` varsa:

```bash
pip install -r requirements.txt
```

**`requirements.txt` içeriği:**
```txt
discord.py>=2.3.0
python-dotenv>=1.0.0
```

### 4. Yapılandırma

Projenin kök dizininde `.env` adında bir dosya oluşturun:

```bash
# Windows
echo DISCORD_TOKEN=BURAYA_TOKENINIZI_YAZIN > .env

# Linux / macOS
nano .env
```

**`.env` içeriği:**
```env
DISCORD_TOKEN=MTE4NjYxNTk0NDY1MjY3MTIzNA.Gxxxxx.xxxxxxxxxxxxxxxxxxxxxxxxxxx
```

> ⚠️ **Önemli:** `.env` dosyasını asla GitHub'a yüklemeyin! `.gitignore` dosyasına ekleyin:
> ```
> .env
> venv/
> __pycache__/
> users.json
> *.pyc
> ```

Boş `__init__.py` dosyalarını oluşturun (cog'ların yüklenmesi için):

```bash
# Linux / macOS
touch utils/__init__.py cogs/__init__.py

# Windows PowerShell
New-Item utils/__init__.py -ItemType File
New-Item cogs/__init__.py -ItemType File
```

### 5. Botu Çalıştırma

```bash
python bot.py
```

**Başarılı çıktı:**
```
✅ Slash komutları senkronize edildi.
✅ KawaiiKedi#1234 olarak giriş yapıldı.
```

İlk açılışta `users.json` otomatik oluşturulur. Slash komutları Discord'a **~1 dakika** içinde yayılır.

---

## 🎮 Komut Listesi

> **Not:** Tüm komutlar hem slash (`/komut`) hem de prefix (`owo komut`) olarak çalışır.

### 💖 Ekonomi

| Komut | Açıklama | Örnek |
|:--|:--|:--|
| `/cash [üye]` | Bakiye gösterir | `/cash @KawaiiKedi` |
| `/profile [üye]` | Detaylı profil kartı | `/profile` |
| `/daily` | Günlük ödül + seri | `/daily` |
| `/give <üye> <miktar>` | Para gönder | `/give @Ali 500` |
| `/lb` | Liderlik tablosu | `/lb` |

### 🎮 Oyunlar

| Komut | Açıklama | Örnek |
|:--|:--|:--|
| `/cf <miktar>` | Yazı tura | `/cf 100` |
| `/slot <miktar>` | Slot makinesi | `/slot 250` |
| `/roll [yüz]` | Zar at | `/roll 20` |
| `/mines <bahis> [mayın] [boyut]` | Mayın tarlası | `/mines 100 3 4` |
| `/trivia` | Bilgi yarışması | `/trivia` |

### 💼 Kazanç

| Komut | Açıklama | Cooldown |
|:--|:--|:--|
| `/work` | Çalış, para kazan | 30 dakika |
| `/beg` | Dilen | 5 dakika |
| `/rob <üye>` | Soygun | 1 saat |

### 🐾 Evcil Hayvanlar

| Komut | Açıklama |
|:--|:--|
| `/hunt` | Rastgele hayvan avla (15sn cooldown) |
| `/pet` | Hayvanlarını listele |
| `/battle <üye>` | Hayvan savaşı yap |

### 🛒 Ekonomi+

| Komut | Açıklama |
|:--|:--|
| `/shop` | Mağaza menüsü |
| `/title [isim]` | Başlık kuşan/göster |
| `/crate` | Eşya sandığı aç |
| `/inv` | Envanteri göster |

### 🎯 İlerleme

| Komut | Açıklama |
|:--|:--|
| `/quests` | Günlük görevler |
| `/badges [üye]` | Rozetleri göster |
| `/prestige` | Prestij yap (Seviye 25+) |
| `/stats` | Bot istatistikleri |

### 🎭 Sosyal

| Komut | Açıklama |
|:--|:--|
| `/ship [üye1] [üye2]` | İki kişiyi shiple |
| `/8ball <soru>` | 8-ball'e soru sor |

### 🛠️ Diğer

| Komut | Açıklama |
|:--|:--|
| `/help` | Yardım menüsü (kategorili) |
| `/avatar [üye]` | Avatar göster |
| `/ping` | Bot gecikmesi |

---

## 📁 Proje Yapısı

```
owo-bot/
├── bot.py                  # Ana bot dosyası — başlangıç + hata yakalama
├── .env                    # Token (GİZLİ — commit etmeyin!)
├── .gitignore              # Git için yoksayma listesi
├── requirements.txt        # Python bağımlılıkları
├── users.json              # Kullanıcı veritabanı (otomatik oluşur)
├── fix_users.py            # Eski veriyi onarma scripti (opsiyonel)
│
├── utils/                  # Yardımcı modüller
│   ├── __init__.py
│   ├── theme.py            # 🎨 Renk paleti + embed helper'ları
│   ├── database.py         # 🗄️ DataManager (tek veri kaynağı)
│   ├── levels.py           # ⭐ XP ve seviye sistemi
│   └── badges.py           # 🏅 Başarım/rozet sistemi
│
└── cogs/                   # Komut modülleri
    ├── __init__.py
    ├── economy.py          # 💰 /cash /profile /daily /give /cf /slot /roll /lb
    ├── fun.py              # 🎉 /help /avatar /ping
    ├── mines.py            # 💣 /mines (gelişmiş buton sistemi)
    ├── pets.py             # 🐾 /hunt /pet /battle
    ├── inventory.py        # 🎒 /crate /inv
    ├── shop.py             # 🛒 /shop /title
    ├── work.py             # 💼 /work /beg /rob
    ├── social.py           # 🎭 /ship /8ball /trivia
    ├── quests.py           # 🎯 /quests /badges /stats
    └── prestige.py         # 🌟 /prestige
```

---

## ⚙️ Yapılandırma Detayları

### Tema Renkleri (`utils/theme.py`)

```python
class Palette:
    PINK      = 0xFF69B4   # Ana renk
    GOLD      = 0xF1C40F   # Ödül / leaderboard
    SUCCESS   = 0x57F287   # Başarılı işlem
    DANGER    = 0xED4245   # Hata / kayıp
    # ... vb.
```

### Ekonomi Ayarları (`utils/database.py`)

```python
"balance": 1000,   # Yeni kullanıcı başlangıç bakiyesi
```

### Oyun Ayarları

| Ayar | Dosya | Değişken |
|:--|:--|:--|
| Günlük ödül | `cogs/economy.py` | `random.randint(500, 1500)` |
| Slot jackpot | `cogs/economy.py` | `mult = 5 if r[0] == "7️⃣" else 3` |
| Mines house edge | `cogs/mines.py` | `return m * 0.97` (%3) |
| Rob başarı oranı | `cogs/work.py` | `rate = 0.35` (%35) |
| Prestij gereksinimi | `cogs/prestige.py` | `PRESTIGE_REQ_LEVEL = 25` |

### Seviye Eğrisi (`utils/levels.py`)

```python
def xp_for_level(level):
    return int(100 * (level ** 1.5))
```

- Seviye 1: 100 XP
- Seviye 5: ~1.118 XP
- Seviye 10: ~3.162 XP
- Seviye 25: ~12.500 XP
- Seviye 50: ~35.355 XP

---

## 🐛 Sık Karşılaşılan Sorunlar

### ❌ `KeyError: 'xp'`

**Sebep:** Eski `users.json` yeni alanlara sahip değil.

**Çözüm:**
```bash
python fix_users.py
python bot.py
```
Veya `users.json`'ı silin — bot yeni şema ile oluşturur (mevcut veriler kaybolur).

### ❌ `PrivilegedIntentsRequired`

**Sebep:** Message Content Intent kapalı.

**Çözüm:**
1. [Developer Portal](https://discord.com/developers/applications) → Botunuz
2. **Bot** sekmesi → **Privileged Gateway Intents**
3. **Message Content Intent**'i açın
4. Botu yeniden başlatın

### ❌ Slash komutları görünmüyor

**Sebep:** Senkronizasyon henüz tamamlanmadı.

**Çözüm:**
1. Discord'u **Ctrl+R** ile yenileyin
2. 5-10 dakika bekleyin (global sync yavaş)
3. Test için sunucuya senkronize edin (`bot.py` içinde `setup_hook`'u değiştirin):

```python
await self.tree.sync(guild=discord.Object(id=SUNUCU_ID))
```

### ❌ `ModuleNotFoundError: No module named 'discord'`

**Sebep:** Sanal ortam aktif değil veya kütüphane yüklenmemiş.

**Çözüm:**
```bash
# Windows
venv\Scripts\activate
pip install discord.py python-dotenv

# Linux / macOS
source venv/bin/activate
pip install discord.py python-dotenv
```

### ❌ `discord.errors.LoginFailure: Improper token`

**Sebep:** `.env` içindeki token yanlış veya süresi geçmiş.

**Çözüm:**
1. Developer Portal'dan yeni token alın (**Reset Token**)
2. `.env` dosyasını güncelleyin
3. Botu yeniden başlatın

### ❌ Veriler kayboldu

**Sebep:** `users.json` silindi veya bozuldu.

**Çözüm:** Yedek alın! Düzenli olarak yedekleyin:
```bash
cp users.json users_backup_$(date +%Y%m%d).json
```
Bir cron job ile günlük yedek:
```bash
0 3 * * * cp /path/to/users.json /path/to/backups/users_$(date +\%Y\%m\%d).json
```

---

## 🎨 Özelleştirme

### Yeni Komut Ekleme

`cogs/` klasörüne yeni bir dosya oluşturun:

```python
# cogs/ornek.py
import discord
from discord.ext import commands
from utils.theme import ok, Palette
from utils.database import db

class Ornek(commands.Cog):
    def __init__(self, bot): self.bot = bot

    @commands.hybrid_command(name="selam", description="Selam verir.")
    async def selam(self, ctx):
        u = db.get(ctx.author.id)
        await ctx.send(embed=ok("Selam!", f"Bakiyen: {u['balance']}", ctx.author))

async def setup(bot):
    await bot.add_cog(Ornek(bot))
```

Bot otomatik olarak `cogs/ornek.py`'yi yükler.

### Renk Paletini Değiştirme

`utils/theme.py` içindeki `Palette` sınıfını düzenleyin:

```python
class Palette:
    PINK = 0x7289DA   # Örnek: Discord mavisi
    # ...
```

### Yeni Rozet Ekleme

`utils/badges.py` içindeki `BADGES` sözlüğüne ekleyin:

```python
BADGES = {
    # ...
    "rich_100k": ("💵", "Yüz Bin", "100K cowoncy topla",
                  lambda u: u["balance"] >= 100_000),
}
```

---

## 📜 Lisans

Bu proje **MIT License** altında dağıtılmaktadır. Detaylar için `LICENSE` dosyasına bakın.

```
MIT License

Copyright (c) 2025 [Adınız]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software...
```

---

## ⚠️ Yasal Uyarı

Bu bot **OwO Bot'un kopyası değildir**. OwO botundan **ilham alınmış**, tamamen bağımsız, açık kaynak bir ekonomi botudur. OwO Bot'un ticari markaları, logoları veya kodu kullanılmamıştır.

Discord [Kullanım Şartları](https://discord.com/terms) ve [Bot Politikaları](https://discord.com/developers/docs/policies-and-agreements/developer-terms-of-service)'na uygun olarak kullanılmalıdır. Selfbot otomasyonu **yapmayın** — hesap kısıtlamasına neden olur.

---

<div align="center">

**💖 Sevgiyle yapıldı**

⭐ Bu projeyi beğendiyseniz yıldız vermeyi unutmayın!

</div>
```

---

## 📌 Ek Öneriler (README'de yer vermediyseniz)

Projeye eklemeniz iyi olacak **küçük yardımcı dosyalar**:

### `.gitignore`
```
.env
venv/
__pycache__/
*.pyc
users.json
users_backup_*.json
.vscode/
.idea/
.DS_Store
```

### `requirements.txt`
```
discord.py>=2.3.0
python-dotenv>=1.0.0
```
