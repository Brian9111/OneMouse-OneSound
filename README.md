<p align="center">
  <img src="Assets/icon.png" width="96" alt="OneMouse OneSound Logo" />
</p>

<h1 align="center">OneMouse OneSound</h1>

<p align="center">
  <strong>Control two Windows PCs on your local network using one mouse, one keyboard, and low-latency synchronized audio — all from one clean window.</strong><br/>
  <strong>تحكم بجهازَي كمبيوتر على نفس الشبكة المحلية بماوس وكيبورد وصوت واحد بتأخير شبه معدوم — من نافذة واحدة عصرية وبسيطة.</strong>
</p>

<p align="center">
  <a href="#english">English</a> ·
  <a href="#العربية">العربية</a> ·
  <a href="#screenshots--الصور">Screenshots / الصور</a> ·
  <a href="#developer--المطور">Developer / المطور</a>
</p>

---

## Screenshots / الصور

<p align="center">
  <img src="1.png" alt="OneMouse OneSound UI Preview 1" width="820" />
</p>

<p align="center">
  <img src="2.png" alt="OneMouse OneSound UI Preview 2" width="820" />
</p>

---

<a name="english"></a>
## English

### Overview

**OneMouse OneSound** lets you seamlessly share a single mouse, keyboard, and real-time audio stream between two Windows 10/11 PCs on the same LAN. Just run the single portable `.exe` on both PCs, connect in one click, and choose whether you want to share **Mouse & Keyboard**, **Audio**, or **both**.

### Key Features

- **English / Arabic** switching.
- **Fast Auto-Discovery & 1-Click Connect:** Automatically finds the other PC on your LAN (`UDP 45110`), with a manual IP fallback.
- **Bidirectional Mouse & Keyboard (Optional Toggle):**
  - Works seamlessly in **both directions** between both PCs.
  - Pick which screen edge enters the second PC (**Left**, **Right**, **Top**, or **Bottom**).
  - Ultra-responsive **13-byte UDP** mouse delta streaming + `TCP NoDelay` for clicks and keys.
  - Optional **Hold Ctrl to cross edge** guard + instant **`Ctrl + Alt + Home`** emergency return shortcut.
- **Low-Latency Opus Audio (Optional Toggle):**
  - Real-time **48 kHz Stereo Opus** streaming (`RESTRICTED_LOWDELAY`) with packet-loss concealment (PLC).
  - 4 modes: **Follow Mouse** (hear whichever PC you're controlling, zero echo), **Send**, **Receive**, and **Two-Way**.
  - 3 latency profiles: **2.5 ms** (Ultra-Low LAN), **5 ms** (Balanced default), **10 ms** (Stable Wi-Fi).
  - Live audio level visualizer and built-in volume slider (`0%–100%`).
- **System Tray Status:** Live connected / disconnected tray icons with quick toggles.
- **100% Portable:** Single self-contained `.exe` (`.NET 10` & `libopus` included). To remove, simply exit from the tray and delete the `.exe`.

### Quick Start

1. Download **`OneMouseOneSound.exe`** from **Releases** and place it on both Windows PCs.
2. Run **`OneMouseOneSound.exe`** on both PCs (allow Private network access when Windows Firewall prompts).
3. On either PC, click **Connect** next to the discovered PC (or enter its local IP and click **Connect IP**).
4. Accept the pairing prompt on the other PC (trusted PCs are remembered automatically).
5. Toggle **Share Mouse & Keyboard** and/or **Share Audio** as you like!

### Network Ports

| Feature | Protocol & Port |
| --- | --- |
| LAN Auto-Discovery | `UDP 45110` |
| Control, Pairing & Keys/Clicks | `TCP 45111` |
| Fast Mouse Movement | `UDP 45112` |
| Opus Audio Stream | `UDP 45113` |

### Building from Source

Requires the **.NET 10 SDK** on Windows:

```powershell
dotnet test Tests/OneMouseOneSound.Tests.csproj -c Release
dotnet publish OneMouseOneSound.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publish
```

---

<a name="العربية"></a>
## العربية

### نظرة عامة

برنامج **OneMouse OneSound** يتيح لك التحكم بجهازَي كمبيوتر (Windows 10/11) على نفس الشبكة المحلية باستخدام **ماوس وكيبورد واحد** مع **بث صوت فوري بدون تأخير**، كل ذلك من خلال واجهة واحدة حديثة وسهلة الاستخدام. فقط شغّل الملف المحمول على الجهازين واتصل بضغطة زر.

### المميزات الرئيسية

- **العربية والإنجليزية**.
- **اكتشاف تلقائي وتوصيل سريع:** يكتشف الجهاز الثاني تلقائياً على نفس الشبكة (`UDP 45110`) مع خيار الاتصال عبر الـ IP يدوياً.
- **ربط الماوس والكيبورد بالاتجاهين (اختياري):**
  - يعمل على كلتا الجهتين بسلاسة تامة.
  - حدد جهة الجهاز الثاني بضغطة زر (**يمين / يسار / أعلى / أسفل**).
  - استجابة فورية لحركة الماوس عبر حزم **UDP خفيفة (13 بايت)** مع تحكم TCP فوري للأزرار والكيبورد.
  - خيار **يتطلب الضغط على Ctrl عند الحافة** + اختصار **`Ctrl + Alt + Home`** للرجوع الفوري إلى جهازك الأساسي.
- **ربط الصوت بتأخير منخفض Opus (اختياري):**
  - بث صوت فوري بجودة **48 kHz Stereo** ووضع `RESTRICTED_LOWDELAY` مع تعويض فقدان الحزم.
  - 4 أوضاع مرنة: **يتبع الماوس** (تسمع صوت الجهاز الذي تتحكم به تلقائياً بدون صدى)، **إرسال**، **استقبال**، أو **اتجاهين**.
  - 3 مستويات تأخير: **2.5 ms** (سلكي)، **5 ms** (افتراضي متوازن)، **10 ms** (واي فاي).
  - مؤشر حي لمستوى الصوت وشريط تحكم مدمج (`0%–100%`).
- **أيقونة حالة بجانب الساعة:** توضّح حالة الاتصال لحظياً مع قائمة تحكم سريعة.
- **نسخة محمولة بالكامل:** ملف `.exe` واحد فقط لا يحتاج تثبيت أي برامج إضافية، ولحذفه فقط أغلق البرنامج واحذف الملف.

### طريقة التشغيل السريعة

1. حمّل ملف **`OneMouseOneSound.exe`** من قسم **Releases** وضعه على كلا الجهازين.
2. شغّل البرنامج على الجهازين واسمح له عبر جدار الحماية (Private networks).
3. اضغط **اتصال** بجانب اسم الجهاز الظاهر تلقائياً (أو أدخل عنوان IP واضغط **اتصال عبر IP**).
4. اقبل طلب الاتصال على الجهاز الثاني في المرة الأولى (سيتم حفظه تلقائياً للمرات القادمة).
5. فعّل أو عطّل **ربط الماوس والكيبورد** و**ربط الصوت** حسب رغبتك!

---

<a name="developer--المطور"></a>
## Developer / المطور

Developed by **Nasser Al-harbi**

| Platform / المنصة | Link / الرابط |
| --- | --- |
| **TikTok** | https://www.tiktok.com/@brianksa |
| **X (Twitter)** | https://x.com/yyppv |
| **Tip Me / الدعم** | https://creators.sa/bri7 |

---
