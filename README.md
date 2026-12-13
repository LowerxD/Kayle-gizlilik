# KayleChatBot — KVKK Aydınlatma Metni & Privacy Policy

**Son Güncelleme / Last Updated:** 13.12.2026

> **Dil Seçimi / Language:** [🇹🇷 Türkçe](#türkçe--kvkk-aydınlatma-metni-ve-gizlilik-politikası) • [🇬🇧 English](#english--privacy-policy--kvkk-disclosure-notice)

---

<a id="türkçe--kvkk-aydınlatma-metni-ve-gizlilik-politikası"></a>
## 🇹🇷 Türkçe — KVKK Aydınlatma Metni ve Gizlilik Politikası

6698 sayılı Kişisel Verilerin Korunması Kanunu (**“KVKK”**) uyarınca, **KayleChatBot** (“Bot”) aracılığıyla Micup platformu üzerinde sunulan sohbet oyunları, görsel oyun ve bilgi kartları (Canvas), etkileşimli bileşenler (buton/menü/modal), Slash (`/`) komutları ve sunucu yönetim hizmetleri kapsamında işlenen verileriniz hakkında sizleri şeffaf biçimde bilgilendirmek amacıyla işbu Aydınlatma Metni hazırlanmıştır.

### 1. Veri Sorumlusu
- **Veri Sorumlusu / Geliştirici (Micup):** `lower_` (Micup ID: `1569450773526876160`)
- **Destek Sunucusu:** https://micup.gg/invite/KUtVcze0
- **KVKK & Gizlilik Politikası:** https://github.com/LowerxD/Kayle-gizlilik

### 2. İşlenen Veriler, Depolama Altyapısı ve İşleme Yöntemi
Bot, yalnızca oyunların, görsel arayüzlerin ve sunucu ayarlarının sağlıklı çalışması için **asgari düzeyde (veri minimizasyonu ilkesiyle)** aşağıdaki teknik verileri işler:

#### A. MongoDB (Mongoose) Veritabanında Kalıcı Olarak Saklanan Veriler
Veriler, **Mongoose ODM** aracılığıyla güvenli bağlantı (`MONGODB_URI`, TLS/SSL destekli) üzerinden **MongoDB** veritabanında aşağıdaki koleksiyonlarda saklanır *(veritabanı bağlantısı yapılandırılmamış yerel geliştirme/test ortamlarında yedek olarak yerel `data/state.json` kullanılır)*:

1. **Kullanıcı Skor ve Dil Tercihi Verileri (`guilds`, `user_locales`):**
   - Micup Kullanıcı Kimliği (`userId`), liderlik tablosunda ve skor kartında görüntülenmek üzere görünen kullanıcı adı (`username`) ve oyunlardan kazanılan puanlar (`points`).
   - Kullanıcının Slash (`/`) veya buton etkileşimlerinden otomatik olarak algılanan uygulama dili tercihi (`tr` veya `en`).
2. **Sunucu Yapılandırma ve Sürekli Oyun Durumu Verileri (`guilds`):**
   - Sunucu Kimliği (`guildId`), sunucuya özel komut ön eki (`prefix`), sunucu varsayılan dili (`auto` / `tr` / `en`), küfür engeli durumu (`profanityFilter`).
   - Sayı Sayma, Bom ve Kelime Türetme kanallarına ilişkin kanal kimlikleri (`channelId`), üst üste oynama kuralını uygulamak için son hamleyi yapan kullanıcının kimliği (`lastUserId`), mevcut sayaç/rekor değerleri ve Kelime Türetme oyununda tekrar kontrolü için son kullanılan kelimeler (en fazla 500 kelime).
3. **Sunucu Giriş/Çıkış Kayıt ve Operasyonel Log Verileri (`guild_registry` ve Geliştirici Log Kanalı):**
   - Bot bir sunucuya eklendiğinde veya sunucudan ayrıldığında; operasyonel izleme, kapasite planlaması ve kötüye kullanımın önlenmesi amacıyla **yalnızca şu asgari sunucu meta verileri** işlenir ve yetkilendirilmiş geliştirici log kanalına bildirilir:
     - **Sunucu Adı (`guildName`) ve Sunucu Kimliği (`guildId`)**
     - **Toplam Üye / Kullanıcı Sayısı (`memberCount`)**
     - **Sunucu Sahibi Bilgisi (`ownerId` ve görünen kullanıcı adı `ownerTag`)**
     - **Sunucuya eklenme / ayrılma tarih ve aktiflik durumu**
   - **Önemli Gizlilik Taahhüdü (Davet Bağlantısı Yasağı):** Bot, sunuculara ait **davet bağlantısı (invite URL) kesinlikle oluşturmaz, sorgulamaz, veritabanında saklamaz ve log kanalına göndermez.**

#### B. Yalnızca Anlık Olarak Bellekte (RAM) İşlenen ve Kaydedilmeyen Veriler
- **Canvas Görsel Üretimi:** Oyun tahtaları (Adam Asmaca, XOX, Kelime Oyunu, Bilgi Yarışması, Karışık Kelime, Hızlı Matematik, Sayı Tahmin), mini oyun kartları (Taş Kağıt Makas, Yazı-Tura, Zar, Doğruluk/Cesaret, Sihirli 8 Topu) ve bilgi/liderlik/skor/yardım/KVKK panelleri için dinamik olarak üretilen `PNG` görselleri tamamen geçici bellekte (RAM) oluşturulur ve tek mesaj üzerinde güncellenir. **Üretilen görseller sunucu diskine veya veritabanına kaydedilmez ve arşivlenmez.**
- **Etkileşimli Buton, Seçim Menüsü, Modal ve Slash (`/`) Komutları:** Oyun tahtalarının ve yardım menüsünün altındaki butonlar, harf/kategori seçim menüleri, tahmin formları (modal) ve Slash (`/`) komutları aracılığıyla gönderilen hamleler yalnızca aktif oturumu güncellemek amacıyla anlık olarak bellekte işlenir; oyun tamamlandığında veya 5 dakika işlem yapılmadığında oturum verileri otomatik olarak RAM’den silinir.
- **Mesaj İçerikleri:** Kanallara gönderilen sohbet mesajları yalnızca prefix komutlarının (`k!...`), aktif oyun tahminlerinin veya sunucu yöneticisinin etkinleştirdiği küfür filtresinin çalışması amacıyla **anlık olarak** okunur. **Mesaj içerikleri kesinlikle veritabanına veya loglara kaydedilmez, arşivlenmez ve üçüncü kişilerle paylaşılmaz.**
- **Spam Koruması (Cooldown):** Kullanıcı başına kısa süreli komut bekleme zaman damgaları yalnızca RAM’de tutulur ve düzenli olarak temizlenir.

#### C. Kesinlikle Toplanmayan Veriler
Bot; sunucu davet linkleri (`invite URL`), mesaj geçmişi, sohbet kayıtları veya özel mesaj (DM) içerikleri, gerçek ad-soyad, T.C. kimlik numarası, e-posta adresi, telefon numarası, IP adresi, konum bilgisi, şifre veya ses/görüntü kaydı **kesinlikle toplamaz, işlemez ve saklamaz.**

### 3. Verilerin İşlenme Amaçları ve Hukuki Sebepleri
Verileriniz, KVKK’nın 5. maddesinin 2. fıkrasında yer alan **“bir sözleşmenin kurulması veya ifasıyla doğrudan doğruya ilgili olması”** ve **“ilgili kişinin temel hak ve özgürlüklerine zarar vermemek kaydıyla veri sorumlusunun meşru menfaatleri için veri işlenmesinin zorunlu olması”** hukuki sebeplerine dayanarak aşağıdaki amaçlarla işlenir:

1. Sohbet oyunlarının ve mini oyunların Canvas görsel arayüzü, buton kontrolleri ve Slash (`/`) komutları üzerinden sohbeti kirletmeden tek mesajda çalıştırılması.
2. Sunucu bazlı puan ve liderlik tablosunun (`/skor`, `/liderlik`) MongoDB veritabanında tutarlı biçimde saklanması.
3. Sunucuya özel ön ek (`/prefix`), dil ayarı (`/dil`), oyun kanalı kurulumları (`/kur`) ve isteğe bağlı küfür filtresi (`/kufur-engel`) yapılandırmalarının korunması.
4. Botun hizmet verdiği sunucu sayısı, kullanıcı kapasitesi ve teknik sağlığının **davet bağlantısı içermeyen** sunucu meta veri logları ile izlenmesi.
5. Spam ve kötüye kullanımın önlenmesi (komut bekleme süresi ve API hız sınırlarına uyum).

### 4. Verilerin Aktarımı
Bot tarafından işlenen veriler **reklam, pazarlama, profilleme veya ticari amaçlarla hiçbir üçüncü kişi veya kuruluşa aktarılmaz ve satılmaz.** Veriler yalnızca teknik altyapı kapsamında Micup Platformu API/Gateway altyapısı ve geliştiricinin yönettiği MongoDB veritabanı sunucusu üzerinden işlenir.

### 5. Veri Saklama Süresi ve Silinmesi
- Sunucu ayarları ve skorları, bot ilgili sunucuda kullanıldığı sürece MongoDB veritabanında saklanır.
- Sunucu yöneticileri `/sifirla skor` (`k!sifirla skor`) komutu ile sunucu liderlik tablosunu, `/kaldir` (`k!kaldir`) komutu ile oyun kanalı bağlantılarını diledikleri zaman anında silebilirler.
- Bir oyun kanalı silindiğinde ilgili kanal bağlantıları otomatik olarak temizlenir.
- Bot bir sunucudan çıkarıldığında ilgili sunucu `guild_registry` kaydında pasif duruma alınır; talep halinde sunucuya ait tüm veritabanı kayıtları kalıcı olarak silinir.
- Bireysel kullanıcılar veya sunucu sahipleri, iletişim kanalları üzerinden kendilerine veya sunucularına ait tüm MongoDB kayıtlarının kalıcı olarak silinmesini talep edebilir. Talepler en geç **30 gün** içinde yerine getirilir.

### 6. KVKK Madde 11 Kapsamındaki Haklarınız
KVKK’nın 11. maddesi uyarınca veri sorumlusuna başvurarak; kişisel verilerinizin işlenip işlenmediğini öğrenme, işlenmişse buna ilişkin bilgi talep etme, işlenme amacını ve amacına uygun kullanılıp kullanılmadığını öğrenme, eksik veya yanlış işlenmişse düzeltilmesini isteme, KVKK’nın 7. maddesi çerçevesinde verilerinizin silinmesini veya yok edilmesini talep etme ve kanuna aykırı işleme sebebiyle zarara uğramanız hâlinde zararın giderilmesini talep etme haklarına sahipsiniz.

Aydınlatma özetine bot içerisinden her zaman **`/kvkk`** veya **`k!kvkk`** komutu ile, tam metne ise https://github.com/LowerxD/Kayle-gizlilik adresinden ulaşabilirsiniz. Başvurularınızı **Micup Kullanıcı ID’niz** ve talebinizin açıklaması ile birlikte geliştirici **`lower_`** (`1569450773526876160`) hesabına veya Destek Sunucusu (https://micup.gg/invite/KUtVcze0) üzerinden iletebilirsiniz.

---

<a id="english--privacy-policy--kvkk-disclosure-notice"></a>
## 🇬🇧 English — Privacy Policy & KVKK Disclosure Notice

In accordance with Law No. 6698 on the Protection of Personal Data (**“KVKK”**) and international data minimization principles, this Privacy Policy transparently explains what limited technical data **KayleChatBot** (“the Bot”) processes when providing chat games, dynamic Canvas game boards & UI cards, interactive components (buttons, select menus, modals), Slash (`/`) commands, and server configuration tools on the Micup platform.

### 1. Data Controller
- **Data Controller / Developer (Micup):** `lower_` (Micup ID: `1569450773526876160`)
- **Support Server:** https://micup.gg/invite/KUtVcze0
- **Privacy Policy / KVKK Page:** https://github.com/LowerxD/Kayle-gizlilik

### 2. Data Processed, Storage Infrastructure & Processing Methods
Following the **data minimization principle**, the Bot processes only the minimum technical data strictly required to operate games, visual boards, and server settings:

#### A. Data Persistently Stored in MongoDB (Mongoose)
Persistent records are stored in a **MongoDB** database via **Mongoose ODM** over a secure connection (`MONGODB_URI`, TLS/SSL supported) across the following collections *(in local development or test environments without a database URI, a local `data/state.json` fallback is used)*:

1. **User Scores & Language Preference (`guilds`, `user_locales`):**
   - Micup User ID (`userId`), display username (`username`) for server leaderboards and Canvas score cards, and earned game points (`points`).
   - Auto-detected app language preference (`tr` or `en`) learned from Slash (`/`) or button interactions.
2. **Server Configuration & Continuous Game State (`guilds`):**
   - Server ID (`guildId`), custom command prefix (`prefix`), server default language (`auto` / `tr` / `en`), and optional profanity filter toggle (`profanityFilter`).
   - Channel IDs (`channelId`) bound to Counting, Bom, and Word Chain games, the last player’s ID (`lastUserId`) to enforce alternating-turn rules, current/record counters, and up to 500 recently used words in Word Chain to prevent duplicates.
3. **Server Join/Leave Registry & Operational Logging (`guild_registry` and Restricted Developer Log Channel):**
   - When the Bot joins or leaves a server, strictly limited non-sensitive server metadata is recorded for operational monitoring, capacity planning, and abuse prevention in a restricted developer log channel:
     - **Server Name (`guildName`) and Server ID (`guildId`)**
     - **Total Member / User Count (`memberCount`)**
     - **Server Owner Info (`ownerId` and owner display username `ownerTag`)**
     - **Join / leave timestamps and active status**
   - **Strict No-Invite Privacy Commitment:** The Bot **NEVER creates, queries, logs, stores, or shares server invite links (`invite URL`)** under any circumstance.

#### B. Ephemeral Data Processed Strictly in Memory (RAM Only — Never Saved)
- **Canvas Visual Rendering:** Dynamic `PNG` boards and UI cards rendered for games (Hangman, XOX, Word Game, Trivia, Word Scramble, Quick Math, Number Guess), mini-games (Rock Paper Scissors, Coin Flip, Dice, Truth or Dare, Magic 8-Ball), and menus (Help, Leaderboard, Score Card, Telemetry, Server Status, KVKK Card) are generated purely in volatile memory (RAM) and updated in-place on a single message. **Generated images are never written to disk, stored in the database, or archived.**
- **Interactive Buttons, Select Menus, Modals & Slash (`/`) Commands:** Game moves, letter picks, modal answers, and help tab switches are processed transiently in RAM solely to update the active session. Active game sessions are automatically purged from memory when the game finishes or after 5 minutes of inactivity.
- **Message Contents:** Channel messages are inspected strictly in real time to recognize prefix commands (`k!...`), active game guesses, or the opt-in profanity filter. **Message contents are never stored in MongoDB, written to log files, archived, or shared with third parties.**
- **Anti-Spam Cooldowns:** Short-lived per-user rate-limit timestamps exist only in RAM and are periodically evicted.

#### C. Data Never Collected
The Bot **never collects, processes, or stores**: server invite links (`invite URL`), chat history or Direct Messages (DMs), real names, national ID numbers, email addresses, phone numbers, IP addresses, physical locations, passwords, or voice/video recordings.

### 3. Purposes & Legal Bases of Processing
Data is processed under Article 5(2) of Law No. 6698 (**performance of a service/contract** and **legitimate interest of the data controller without harming fundamental rights and freedoms**) solely to:
1. Run chat and party games using in-place Canvas boards, interactive button/menu/modal controls, and TR/EN Slash (`/`) commands.
2. Maintain accurate per-server scores and leaderboards (`/score`, `/leaderboard`) in MongoDB.
3. Preserve server-specific settings (`/prefix`, `/language`, `/setup`, `/profanity`).
4. Monitor service scale, uptime, and server health via **invite-free** server metadata logs.
5. Prevent spam and abuse while complying with platform API rate limits.

### 4. Data Transfers
Data processed by the Bot is **never sold, rented, profiled, or transferred to third parties for advertising, marketing, or commercial purposes.** Data is transmitted strictly as technically required between the **Micup Platform API/Gateway** and the developer-managed **MongoDB database server**.

### 5. Data Retention & Deletion
- Server configurations and game scores are retained in MongoDB while the Bot remains active in that server.
- Server administrators can immediately clear server leaderboards using `/reset scores` (`k!reset scores`) or unbind continuous game channels using `/remove` (`k!remove`).
- Deleting a bound game channel automatically clears its channel binding from storage.
- When the Bot leaves a server, its `guild_registry` entry is marked inactive; all server records can be permanently erased upon request.
- Any individual user or server owner may request permanent deletion of all MongoDB records associated with their User ID or Server ID. Requests are fulfilled within **30 days** at the latest.

### 6. Your Rights Under KVKK Article 11
Under Article 11 of Law No. 6698, you have the right to contact the Data Controller to: learn whether your personal data is processed; request information if it has been processed; learn the purpose of processing and whether it is used accordingly; request correction of incomplete or inaccurate data; request deletion or destruction of your data under Article 7; and claim compensation if you suffer damage due to unlawful processing.

You can view a live summary anytime inside the Bot via **`/privacy`** (Turkish: **`/kvkk`**) or **`k!privacy`**, and read the full policy at https://github.com/LowerxD/Kayle-gizlilik. To submit a data request, please send your **Micup User ID** and request details to developer **`lower_`** (`1569450773526876160`) or via the Support Server (https://micup.gg/invite/KUtVcze0).

### 7. Updates to This Policy
This Privacy Policy may be updated to reflect new features (such as database, visual Canvas systems, logging, or commands) or legal requirements. The latest version is always accessible in this file and via the in-bot `/privacy` (`/kvkk`) command.
