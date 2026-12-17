# د Katabump سرور د اتومات نوي کولو وسیله

[پښتو لارښود](README.md) | [English guide](README_EN.md)

دا د **شمس الله سوبمن** له خوا ساتل شوی پښتو فورک دی. پروژه د Katabump سرور د نوي کولو لپاره د Playwright او Chrome DevTools Protocol (CDP) پر بنسټ اتوماتیکه وسیله ده. دا وسیله د Windows په محلي کمپیوټر او GitHub Actions کې کارول کېدای شي.

> **مهمه یادونه:** دا پروژه د اصلي `DsTansice/katabump` پروژې پر بنسټ جوړه شوې ده. اصلي لیکوالانو او د هغوی د جواز شرایطو ته درناوی وکړئ. دا فورک د پښتو ژبې د کارونې او سیمه‌ییزو کاروونکو د اسانتیا لپاره برابر شوی.

## ځانګړنې

- د Katabump حسابونو لپاره د سرور د نوي کولو اتومات بهیر
- د څو حسابونو ملاتړ
- په Windows کې محلي اجرا او په GitHub Actions کې ټاکلی مهالویش
- د اختیاري HTTP پراکسي ملاتړ
- اختیاري Telegram خبرتیاوې او د اجرا سکرین‌نیپونه
- د هر حساب د پایلې لپاره د سکرین‌نیپټ ساتل

## د GitHub Actions له لارې اجرا

1. دا زېرمتون خپل GitHub حساب ته **Fork** کړئ.
2. خپل فورک ته لاړ شئ او `Settings` → `Secrets and variables` → `Actions` خلاص کړئ.
3. د `USERS_JSON` په نوم نوی Repository Secret جوړ کړئ.
4. ارزښت یې د JSON لېست په بڼه ورکړئ:

   ```json
   [{"username":"your_email@example.com","password":"your_password"}]
   ```

   خپل اصلي حساب معلومات هېڅکله په کوډ، Issue، Pull Request یا عامه فایل کې مه لیکئ.

5. د اړتیا په صورت کې دا اختیاري Secretونه هم جوړ کړئ:
   - `HTTP_PROXY`: لکه `http://host:port` یا `http://username:password@host:port`
   - `TG_BOT_TOKEN`: د Telegram bot نښه
   - `TG_CHAT_ID`: د Telegram د کارن یا ډلې پېژندپاڼه
6. په `Actions` پاڼه کې workflow فعال کړئ. مهالویش یې هره ورځ په `00:00 UTC` دی، چې د کابل د وخت له مخې نږدې `04:30` کېږي.
7. د ازموینې لپاره `Run workflow` په لاس هم چلولای شئ.

د اجرا لاګونه د `Run Renew Script` په پړاو کې ښکاري. سکرین‌نیپونه د `screenshots` په نوم د Artifact په توګه ساتل کېږي.

## په Windows کې محلي اجرا

### اړتیاوې

- Node.js نسخه ۱۸ یا تر هغې لوړه
- Google Chrome
- PowerShell یا Command Prompt

### نصب

```bash
npm install
```

### د حسابونو تنظیم

`login.json.template` د `login.json` په نوم کاپي کړئ او خپل معلومات پکې ولیکئ:

```json
[
  {
    "username": "myemail@gmail.com",
    "password": "mypassword123"
  }
]
```

`login.json` په `.gitignore` کې شامل دی او GitHub ته نه پورته کېږي. بیا هم د حساب معلومات یوازې په خپل شخصي چاپېریال کې وساتئ.

### د Chrome مسیر

په `renew.js` کې دا ارزښتونه د خپل کمپیوټر له مخې وګورئ:

```javascript
const CHROME_PATH = "C:\\Program Files\\Google\\Chrome\\Application\\chrome.exe";
const USER_DATA_DIR = path.join(__dirname, 'ChromeData_Katabump');
const HEADLESS = false;
```

- `CHROME_PATH`: د Chrome د اجرا کېدونکي فایل مسیر.
- `USER_DATA_DIR`: د Chrome لنډمهاله معلومات، کوکي او د ننوتلو حالت پکې ساتل کېږي.
- `HEADLESS`: که `true` وي، Chrome په شالید کې اجرا کېږي؛ که `false` وي، کړکۍ ښکاره وي.

### اجرا

له پراکسي پرته:

```bash
node renew.js
```

له پراکسي سره:

```powershell
$env:HTTP_PROXY="http://user:pass@127.0.0.1:7890"
node renew.js
```

## د پروژې جوړښت

- `renew.js`: د Windows لپاره اصلي محلي سکریپټ.
- `action_renew.js`: د GitHub Actions او Linux چاپېریال لپاره سکریپټ.
- `.github/workflows/renew.yml`: د GitHub Actions مهالویش او اجرا.
- `login.json.template`: د محلي حسابونو بېلګه.
- `package.json`: د Node.js د پروژې معلومات او dependencies.

## د لیکوالۍ او نسبت معلومات

- د دې پښتو فورک ساتونکی او سیمه‌ییز لیکوال: **شمس الله سوبمن**
- د اصلي پروژې نسبت: `DsTansice/katabump`
- د فورک موخه: پښتو ژباړه، روښانه لارښود، او د افغان پښتنو کاروونکو لپاره اسانه کارونه.

## جواز

د اصلي زېرمتون جواز او شرایط وګورئ. د دې فورک د کارولو پر مهال د اصلي پروژې نسبت وساتئ او د خدماتو، حسابونو او امنیتي تګلارو درناوی وکړئ.
