# FARZAD AI BRIDGE — سند جامع نیازمندی‌ها، معماری هدف و قرارداد تحویل پروژه

> **نوع سند:** سند مادر محصول، معماری، امنیت، پیاده‌سازی و پذیرش  
> **مخزن:** `farzadgmma/Cli-Anything1`  
> **نام محصول:** FARZAD AI BRIDGE  
> **نسخه مبنا:** 0.2.x (Starter / Engineering Baseline)  
> **وضعیت هدف:** ساخت یک Agent Gateway محلی و قابل‌استفاده که از طریق MCP و یک اتصال امنِ مورد تأیید OpenAI، ابزارهای واقعی Windows و Production را در اختیار Agent قرار دهد.  
> **زبان سند:** فارسی؛ نام ابزارها، APIها و اصطلاحات فنی در صورت نیاز انگلیسی نگه داشته شده‌اند.

---

## 1. خلاصه اجرایی و تعریف مسئله

هدف این پروژه ساخت یک نرم‌افزار اختصاصی با نام **FARZAD AI BRIDGE** است که روی کامپیوتر Windows مالک اجرا شود و به Agentهای هوش مصنوعی اجازه دهد، پس از احراز هویت و کنترل مجوز، عملیات مشخص و قابل‌ردیابی روی منابع محلی و سرور Production انجام دهند.

این محصول نباید فقط یک MCP Server آزمایشی یا wrapper ساده برای SSH باشد. خروجی نهایی باید یک **Local Agent Gateway / MCP Control Plane** حرفه‌ای باشد که موارد زیر را با هم ترکیب کند:

1. اجرای محلی و پایدار روی Windows.
2. دسترسی محدود و قابل‌کنترل به فایل‌ها، پروژه‌ها، Git، PowerShell، Docker و ابزارهای توسعه محلی.
3. اتصال SSH امن به Linux Production از طریق شبکه خروجی سیستم مالک، بدون عمومی‌کردن SSH و بدون قراردادن کلید خصوصی در فضای ابری.
4. ارائه ابزارهای typed و schemaدار به Agent از طریق MCP.
5. مدیریت هویت، نشست، مجوز، سیاست امنیتی، تأیید انسانی، timeout، concurrency و audit.
6. قابلیت کشف، نصب، ساخت و اتصال CLIهای تخصصی با استفاده از CLI-Anything، بدون دورزدن Policy مرکزی.
7. اتصال ChatGPT Cloud از راهکار رسمی و پشتیبانی‌شده مانند OpenAI Secure MCP Tunnel، مشروط به سازگاری نسخه، مجوز Workspace و دسترسی محصول.
8. توسعه تدریجی از ابزارهای Read-only به عملیات Write و Deploy؛ فقط پس از تکمیل تست امنیتی، approval محلی و اخذ مجوز صریح مالک.

### 1.1 نتیجه‌ای که مالک پروژه انتظار دارد

مالک باید بتواند روی Windows یک‌بار برنامه را نصب کند، مشخصات اتصال سرور را در یک Setup Wizard محلی وارد کند، کلید SSH را در همان سیستم نگه دارد، سرویس Bridge را روشن کند و پس از اتصال موفق MCP، از ChatGPT بخواهد وضعیت Production را بررسی کند، گزارش بگیرد، فایل یا کد را در محدوده مجاز بررسی کند، تست اجرا کند و در مراحل بعدی با تأیید صریح تغییر کنترل‌شده انجام دهد.

**نکته تعیین‌کننده:** اجرای یک MCP Server روی `localhost` به‌تنهایی آن را در اختیار ChatGPT ابری قرار نمی‌دهد. برای این سناریو باید transport و Tunnel/Relay مورد پشتیبانی محصول به‌درستی provision و احراز هویت شود. نباید این مرز معماری پنهان یا با عبارت «اتصال برقرار است» اشتباه گرفته شود.

---

## 2. دامنه، اهداف و موارد خارج از دامنه

### 2.1 اهداف اصلی

- اجرای Windows-first، با امکان پشتیبانی آینده از Windows Service یا tray app.
- معماری Local-first و حفظ Secretها روی دستگاه مالک.
- ارتباط استاندارد MCP برای کشف و فراخوانی ابزارها.
- پشتیبانی از چند Adapter و چند دامنه دسترسی: Local، Production، GitHub، Cloudflare، ArvanCloud و ابزارهای داخلی پروژه.
- امکان تعریف ابزار جدید بدون ساخت مجدد کل محصول.
- ثبت تمام فراخوانی‌ها و تصمیم‌های Policy در Audit قابل جست‌وجو.
- جداسازی عملیات Read، Write، Destructive و Deploy.
- قابلیت تست، بسته‌بندی، ارتقاء، rollback و بازیابی.

### 2.2 مواردی که ممنوع یا خارج از دامنه نسخه پایه هستند

- انتشار SSH روی اینترنت عمومی یا بازکردن پورت مدیریتی به‌عنوان راه‌حل اتصال ChatGPT.
- اجرای shell عمومی با ورودی آزاد Agent مانند `run_shell(command: string)`.
- ارسال Private Key، Password، API Key، Tunnel Runtime Key یا فایل credential به ChatGPT، MCP response، GitHub یا log.
- فعال‌کردن خودکار `sudo`، دسترسی root، حذف فایل، restart سرویس، migration یا deploy.
- اعطای مجوز Production فقط با تکیه بر درخواست متنی Agent؛ تأیید مدل جای تأیید مالک نیست.
- اجرای خودکار ابزار تولیدشده توسط CLI-Anything بدون review، sandbox، تست و allowlist.
- تغییر یا انتشار روی Production از طریق workflowهای عمومی GitHub Actions بدون مجوز مستقل.

---

## 3. معماری سیستم هدف

### 3.1 نمای سطح بالا

```text
┌─────────────────────────────────────────────────────────────┐
│                     ChatGPT / AI Agent                       │
│ Planning · Reasoning · MCP Tool Discovery · Tool Calling     │
└──────────────────────────────┬──────────────────────────────┘
                               │ Authenticated MCP session
                               │ OpenAI Secure MCP Tunnel
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                 FARZAD AI BRIDGE — Windows                   │
│                                                             │
│  MCP Transport / Session Manager                             │
│  Tool Registry + Typed Schemas                               │
│  Identity & Authorization                                    │
│  Policy Engine + Approval Broker                             │
│  Job/Task Runtime + Cancellation                             │
│  Audit / Telemetry / Secret Redaction                        │
│  Result Sanitizer + Context/Output Budget                    │
└──────────────┬───────────────────────┬───────────────────────┘
               │                       │
               ▼                       ▼
┌──────────────────────────┐  ┌────────────────────────────────┐
│ Local Windows Adapters   │  │ Production SSH Adapter         │
│ Files · Git · PowerShell │  │ Linux · Docker · systemd        │
│ Python · Docker · Tests  │  │ Nginx · SQLite · PM2 · Logs    │
└──────────────────────────┘  └───────────────┬────────────────┘
                                              │ Outbound SSH only
                                              ▼
                                  ┌──────────────────────────┐
                                  │ Linux Production Host    │
                                  │ least-privilege account  │
                                  │ restricted commands      │
                                  └──────────────────────────┘

        Local secret store: SSH key, tunnel key, API credentials
        (kept outside repository and outside AI-visible outputs)
```

### 3.2 اجزای الزامی

| جزء | مسئولیت | الزام طراحی |
|---|---|---|
| MCP Transport | اتصال MCP Client به ابزارها | stdio برای کلاینت محلی؛ Streamable HTTP/Tunnel برای remote طبق پشتیبانی رسمی |
| Session Manager | مدیریت نشست و احراز هویت | جداسازی نشست‌ها، expiry، revocation، request ID |
| Tool Registry | کشف و ثبت ابزارها | schema نسخه‌بندی‌شده، risk tier، permission، timeout و output cap |
| Identity Layer | تشخیص actor/device/client | شناسه پایدار، device enrollment، token audience و scope |
| Policy Engine | تصمیم Allow/Deny | deny-by-default، policy مرکزی، عدم bypass از Adapter |
| Approval Broker | تأیید عملیات حساس | UI محلی، یک‌بارمصرف، کوتاه‌عمر و bind به hash عملیات |
| Local Adapter | تعامل با Windows | root allowlist، process isolation و عدم shell آزاد |
| Production Adapter | اتصال به Linux | SSH host pinning، non-root، command allowlist |
| CLI Adapter | اجرای CLIهای مورد تأیید | typed wrapper، allowlist، sandbox و output sanitizer |
| Job Runtime | عملیات طولانی | queue، timeout، cancellation، retry policy، checkpoint |
| Audit & Telemetry | ثبت رویدادها | structured log، redaction، correlation ID و tamper evidence |
| Secret Store | نگهداری Secret | Windows Credential Manager/DPAPI یا secret manager مناسب |
| Updater/Packager | نصب و ارتقاء | artifact امضاشده، checksum، rollback و migration کنترل‌شده |

### 3.3 Transportها و مسیر اتصال

**Local MCP:** برای کلاینتی که روی همان کامپیوتر اجرا می‌شود، MCP از طریق stdio مناسب است. در این حالت process توسط MCP Client اجرا می‌شود و نیازی به bind کردن پورت شبکه نیست.

**ChatGPT Cloud:** برای ChatGPT ابری، stdio محلی کافی نیست. باید Tunnel رسمی یا مسیر remote MCP پشتیبانی‌شده استفاده شود. OpenAI Secure MCP Tunnel گزینه اول برای بررسی و پیاده‌سازی است، مشروط به پشتیبانی سیستم‌عامل/نسخه و مجوز Workspace در زمان اجرا. در صورت نیاز، یک Remote MCP Gateway مجزا طراحی شود؛ اما ایجاد custom tunnel قبل از بررسی مسیر رسمی مجاز نیست.

**Production SSH:** اتصال SSH از میزبان Windows Bridge به Production برقرار می‌شود. ترجیح این است که هیچ پورت مدیریتی Production برای ChatGPT باز نشود. کلید خصوصی فقط روی Windows باقی می‌ماند و Agent فقط نتیجه ابزارهای مجاز را می‌بیند.

---

## 4. فناوری‌ها و استانداردهای پیشنهادی

| حوزه | گزینه مبنا | ملاحظات |
|---|---|---|
| Runtime محلی | Python 3.11+ | packaging، typing و ecosystem مناسب |
| MCP SDK | SDK رسمی Python MCP | نسخه pin و upgrade کنترل‌شده |
| MCP Transport | stdio + remote transport مورد پشتیبانی | transport به‌تنهایی امنیت کامل نیست |
| Windows secrets | Credential Manager/DPAPI | عدم ذخیره متن خام Secret در repo/config عمومی |
| Linux remote | OpenSSH Client | `StrictHostKeyChecking=yes` و known_hosts pinning |
| Config | TOML/YAML خصوصی و schema validation | fail-closed؛ مقادیر پیش‌فرض غیرفعال |
| Policy | engine مرکزی و declarative | تست‌پذیر و نسخه‌بندی‌شده |
| Audit | JSONL اولیه؛ سپس SQLite/WORM-compatible | metadata-only، redaction و rotation |
| UI | Windows tray/desktop approval UI | در فاز Approval Broker |
| Tests | pytest + integration + security tests | fake adapters و staging |
| Lint/type | Ruff + mypy/pyright | در CI اجباری |
| CI | GitHub Actions | فقط CI؛ بدون production deploy trigger |
| Tunnel | OpenAI Secure MCP Tunnel | بررسی compatibility و plan/workspace قبل از فعال‌سازی |
| CLI ecosystem | CLI-Anything + CLI-Hub | ابزار مکمل؛ نه جایگزین MCP/Policy/Tunnel |

نسخه dependencyها باید در lockfile تثبیت شود. استفاده از عبارت‌های باز مانند `>=` بدون lockfile برای Release قابل قبول نیست.

---

## 5. مدل امنیت، مجوز و حریم اطلاعات

### 5.1 اصل Least Privilege

هیچ Adapter نباید دسترسی بیشتری از نیاز واقعی Tool داشته باشد. حساب SSH باید non-root و دارای مجوز محدود باشد. ابزارهای سیستم‌عامل نیز باید تحت حساب کاربر محدود اجرا شوند. دسترسی به workspaceها، hostها، سرویس‌ها و commandها با allowlist صریح کنترل شود.

### 5.2 طبقه‌بندی سطح ریسک ابزارها

| Tier | نوع عملیات | نمونه | سیاست |
|---|---|---|---|
| R0 | اطلاعات بی‌خطر | health، version، OS metadata | مجاز پس از احراز هویت |
| R1 | Read-only محدود | Git status، host status، Docker ps | scope، output cap و audit |
| R2 | خواندن حساس | لاگ، config، backup metadata، DB diagnostics | نیازمند permission جدا و redaction |
| W1 | تغییر قابل‌بازگشت | ساخت branch، فایل در workspace، config staging | تأیید محلی و diff preview |
| W2 | تغییر Production | restart، migration، تغییر سرویس، تغییر DB | تأیید محلی صریح + preflight + rollback |
| D1 | تخریبی/برگشت‌ناپذیر | حذف داده، پاک‌سازی، تغییرات امنیتی بحرانی | غیرفعال پیش‌فرض؛ مجوز مستقل و تأیید قوی |
| P1 | Deploy/Release | انتشار Production | bind به commit SHA/artifact، tests، backup، approval و health gate |

### 5.3 Approval Broker

برای هر عملیات W1/W2/D1/P1 باید قبل از اجرا این اطلاعات به UI محلی نمایش داده شود:

- Actor و ابزار درخواست‌کننده.
- target دقیق: دستگاه، repo، host، path، service یا environment.
- عملیات و تمام پارامترها.
- diff یا command plan کامل.
- پیامد، ریسک و امکان بازگشت.
- SHA کد/artifact در عملیات deploy.
- زمان انقضای درخواست و شناسه یکتا.

تأیید باید به hash دقیق payload متصل باشد. هر تغییر در پارامتر پس از approval، approval قبلی را بی‌اعتبار می‌کند. تأیید منقضی‌شده، replay یا approval بدون UI محلی باید رد شود.

### 5.4 حفاظت Secret

Secretهای مشمول:
- SSH Private Key و passphrase.
- OpenAI Tunnel Runtime API Key.
- GitHub token، Cloudflare token، ArvanCloud API Key.
- هر credential دیتابیس، پنل یا سرویس ثالث.

قواعد:
1. در Git و ZIP نباشند.
2. در README، task، issue، commit message و CI log درج نشوند.
3. به مدل یا MCP tool result بازگردانده نشوند.
4. Audit فقط metadata ثبت کند.
5. Secret Store محلی، ACL محدود و امکان disable/revoke مستقل داشته باشد.
6. اسکن secret در pre-commit و CI اجباری باشد.
7. در صورت شک به افشا، incident workflow مجزا اجرا شود؛ rotation/revocation خودکار ممنوع است.

### 5.5 مقابله با Prompt Injection و داده غیرقابل اعتماد

محتوای فایل، log، web page، command output و CLI output باید untrusted data تلقی شود. هرگز به‌عنوان دستور اجرایی policy تفسیر نشود. فقط tool schemaهای ثبت‌شده و Policy Engine اجازه تعیین عملیات دارند. متن خروجی نباید مجوز tool جدید یا سطح دسترسی بیشتر ایجاد کند.

---

## 6. کاتالوگ ابزارهای مورد نیاز

### 6.1 Windows / Local

- `bridge_health`, `bridge_version`, `bridge_diagnostics`.
- `local_system_info`, `local_process_list` با فیلتر و redaction.
- `workspace_list`, `workspace_file_stat`, `workspace_read_file` با root allowlist و سقف حجم.
- `local_git_status`, `local_git_diff`, `local_git_log`, `local_git_branch_list`.
- `local_test_run` فقط برای test profileهای تأییدشده.
- `local_build_run` فقط برای build profileهای مشخص.
- Docker read-only: `docker_ps`, `docker_inspect`, bounded logs.
- بعد از Approval: write workspace file، Git branch/commit و package operations.

### 6.2 Production / Linux

- host status: hostname، uptime، OS/kernel، disk، memory و load.
- Docker: `ps`, `inspect`, bounded logs، compose config validation.
- systemd: status، unit metadata، journal tail.
- Nginx: config test، version، status و log summaries.
- PM2/process manager: status و logs؛ بدون restart در فاز Read-only.
- SQLite: file metadata، backup inventory، integrity check روی copy/snapshot؛ نه روی DB زنده بدون طرح امن.
- Network diagnostics محدود: port/service health و DNS/TLS checks.
- Backup verification و restore drill در staging.

### 6.3 GitHub / CI

- repository metadata، branch/status، commit SHA، PR metadata، workflow status/logs.
- ساخت branch، commit و PR فقط پس از policy/approval.
- هیچ production runner یا auto-deploy workflow بدون trigger و permission صریح فعال نشود.
- Secretهای repository یا organization از MCP خروجی داده نشوند.

### 6.4 Cloud و سرویس‌های جانبی

- Cloudflare: zones/DNS/cache/security/analytics فقط با token scope محدود.
- ArvanCloud: وضعیت DNS/CDN و بررسی مسیر ایران، فقط با scope لازم.
- ابزارهای دیگر باید Adapter مستقل، schema و test مستقل داشته باشند.

### 6.5 قواعد مشترک هر Tool

هر ابزار قبل از انتشار باید این متادیتا را داشته باشد:

`name`, `description`, `input_schema`, `output_schema`, `domain`, `risk_tier`, `required_scopes`, `target_allowlist`, `timeout`, `max_output_bytes`, `rate_limit`, `audit_event`, `approval_requirement`, `version`, `tests`.

هیچ tool آزاد مانند `shell(command)`، `ssh(command)` یا `read_any_file(path)` منتشر نشود.

---

## 7. نقش CLI-Anything در پروژه

مخزن مرجع: https://github.com/HKUDS/CLI-Anything

CLI-Anything برای تولید/توسعه CLIهای Agent-native برای نرم‌افزارها و codebaseها مفید است و می‌تواند به ما کمک کند Adapterهای تخصصی بسازیم. **اما جای FARZAD AI BRIDGE را نمی‌گیرد.**

- CLI-Anything: تولید یا فراهم‌کردن CLI تخصصی برای نرم‌افزار هدف.
- FARZAD AI BRIDGE: هویت، Policy، Approval، MCP، Tunnel، Audit، Secret isolation و orchestration.

Pipeline ادغام:
1. CLI مناسب در CLI-Hub یا upstream پیدا شود.
2. منبع، maintainer، License، dependencies و رفتار آن بررسی شود.
3. اجرا در محیط آزمایشی و بدون Secret انجام شود.
4. wrapper typed و محدود FARZAD ساخته شود.
5. ابزار فقط از Tool Registry و Policy مرکزی قابل دسترسی باشد.
6. unit، integration، fuzz و negative security test اجرا شود.
7. نسخه و checksum pin شود.

هیچ CLI تولیدشده یا نصب‌شده‌ای نباید مستقیم با root یا credential Production اجرا شود. اجرای command آزاد از طرف Agent از طریق CLI-Anything نیز ممنوع است.

---

## 8. تجربه کاربری و روش استفاده نهایی

### 8.1 نصب اولیه

1. دریافت Release امضاشده و verify کردن checksum.
2. نصب Windows package و runtime.
3. ساخت config خصوصی در LocalAppData.
4. ثبت workspaceهای مجاز.
5. بررسی `bridge_health`.
6. اتصال MCP محلی از طریق stdio و تست tools پایه.

### 8.2 Setup Wizard برای Production

Wizard باید از مالک اطلاعات زیر را بگیرد:

- Hostname/IP و Port.
- SSH username غیر root.
- مسیر کلید خصوصی محلی (فقط path؛ نه محتوای key).
- مسیر known_hosts و fingerprint تأییدشده از کانال مستقل.
- نام سرویس‌ها و command profileهای مجاز.
- timeout و حد خروجی.

Wizard باید connection profile را validate کند و Secretها را در Secret Store نگه دارد. فایل عمومی نمونه فقط placeholder و حالت disabled داشته باشد. به‌صورت پیش‌فرض Production خاموش باشد.

### 8.3 اتصال به ChatGPT

1. ایجاد/انتخاب Tunnel مطابق مستند رسمی OpenAI.
2. دریافت `tunnel_id` و runtime credential با scope لازم.
3. نگهداری credential در secret store محلی.
4. اجرای `doctor` و health check رسمی Tunnel Client.
5. اتصال Tunnel به MCP server محلی.
6. اتصال Workspace/ChatGPT به Tunnel، مشروط به پلن و مجوز جاری.
7. کشف tools و فعال‌سازی فقط ابزارهای ضروری.
8. اجرای smoke test فقط با `bridge_health` و یک tool Read-only بی‌خطر.

دسترسی Custom MCP در ChatGPT Web وابسته به پلن، Workspace، نقش و قابلیت‌های ارائه‌شده در زمان استفاده است. تیم مهندسی باید در آغاز پروژه وضعیت مستند جاری OpenAI را بررسی کند و در صورت عدم پشتیبانی از ChatGPT Web، مسیر جایگزین رسمی مانند API/Client سازگار را جداگانه مستند کند. نباید دسترسی حساب را حدس بزند.

### 8.4 نمونه درخواست‌های قابل استفاده

- «سلامت Bridge را بررسی کن و فقط وضعیت readiness را گزارش بده.»
- «وضعیت میزبان Production، uptime و فضای دیسک را بخوان.»
- «کانتینرهای در حال اجرا را فهرست کن؛ هیچ تغییری انجام نده.»
- «وضعیت و ۱۰۰ خط آخر log سرویس مجاز را بررسی و خطاها را خلاصه کن.»
- «Git status و diff پروژه محلی را فقط بخوان.»
- «برای یک Deploy برنامه‌ریزی کن، preflight و diff را نشان بده؛ هنوز اجرا نکن.»

### 8.5 توقف و قطع دسترسی

- توقف process Bridge و Tunnel Client.
- خاموش‌کردن Production profile در config/policy.
- غیرفعال‌کردن device/session از Control Plane در صورت لزوم.
- قطع باید فوری و قابل مشاهده باشد.
- خاموش‌کردن Bridge نباید نیازمند حذف SSH key یا rotate کردن credential باشد.

---

## 9. مهندسی اجرا و معماری Runtime

### 9.1 Tool Execution Lifecycle

```text
Request received
  -> authenticate client/session
  -> validate schema and limits
  -> classify tool + target
  -> evaluate policy
  -> request local approval if required
  -> execute via dedicated adapter
  -> enforce timeout/output budget
  -> sanitize result
  -> write audit record
  -> return typed result
```

در صورت رد Policy، timeout، approval expiry یا failure در Audit باید عملیات حساس اجرا نشود (fail-closed).

### 9.2 Job Runtime

برای عملیات طولانی:
- job ID و correlation ID یکتا.
- status: queued/running/waiting_approval/succeeded/failed/cancelled/expired.
- progress event و structured output.
- cancellation واقعی، نه صرفاً قطع UI.
- retry فقط برای عملیات idempotent.
- checkpoint و recovery برای jobهای قابل resume.
- concurrency limit به تفکیک domain و target.

### 9.3 Context و Token Optimization

برای جلوگیری از انتقال لاگ/فایل‌های بسیار بزرگ به مدل:
- خلاصه‌سازی سمت Adapter و نه حذف داده خام از منبع.
- pagination، cursor، line-range و diff chunks.
- output budget per tool و سقف مجموع هر task.
- ابتدا metadata و خلاصه، سپس fetch جزئیات با درخواست Agent.
- cache کوتاه‌عمر برای metadataهای read-only با invalidation روشن.
- redaction قبل از محاسبه summary.
- نمایش source path، timestamp و provenance در نتیجه.
- عدم مخفی‌کردن خطا یا تغییر معنای خروجی هنگام truncation؛ وجود truncation صریح گزارش شود.

---

## 10. عملیات Production و Release Management

### 10.1 Read-only baseline

اولین نسخه عملیاتی باید تنها این گروه را داشته باشد: host/system status، Docker list/inspect، systemd status، bounded logs، Nginx config test، Git metadata و backup/SQLite diagnostics روی copy. ابزارهای تغییر Production در این Gate وجود ندارند.

### 10.2 Controlled Change

هر تغییر Production نیازمند:
1. تعیین دقیق target و مجوز.
2. preflight خواندنی.
3. وضعیت فعلی و baseline health.
4. backup/snapshot موردنیاز و verify موفقیت آن.
5. plan و diff کامل.
6. approval محلی bind شده به hash عملیات.
7. اجرا از طریق adapter محدود، بدون shell آزاد.
8. post-check و health verification.
9. rollback در صورت failure.
10. ثبت SHA، actor، زمان، نتیجه، log reference و rollback evidence.

### 10.3 Deploy Gate

Deploy فقط با artifact immutable و commit SHA مشخص مجاز است. موارد زیر الزامی‌اند:
- branch و SHA تأییدشده.
- clean working tree و dependency lock.
- CI سبز و security scan موفق.
- تست staging و backup preflight.
- بررسی disk capacity، DB state و service health.
- approval محلی جداگانه برای همان SHA و host.
- rollout کنترل‌شده و rollback آماده.
- تأیید پس از Deploy با URL/health check/log.

GitHub فقط source control و CI است؛ Push یا Merge به‌خودی‌خود اجازه Deploy Production نیست. هیچ secret یا key نباید در commit یا CI environment چاپ شود.

---

## 11. ساختار مخزن مورد انتظار

```text
Cli-Anything1/
├── README.md
├── PROJECT-REQUIREMENTS-AND-TARGET.md
├── PROJECT-MANIFEST.json
├── pyproject.toml
├── .gitignore
├── .github/workflows/ci.yml
├── config/bridge.example.toml
├── src/farzad_ai_bridge/
│   ├── __init__.py
│   ├── __main__.py
│   ├── server.py
│   ├── config.py
│   ├── policy.py
│   ├── audit.py
│   └── ssh.py
├── scripts/
│   ├── install.ps1
│   ├── configure-production.ps1
│   ├── run.ps1
│   ├── test.ps1
│   └── publish-public.ps1
├── tests/
│   ├── test_config.py
│   └── test_policy.py
├── docs/
│   ├── 00-معماری-کلان.md
│   ├── 01-طراحی-مهندسی.md
│   ├── 02-امنیت-و-تهدید.md
│   ├── 03-اتصال-و-استقرار.md
│   ├── 04-عملیات-و-بازیابی.md
│   ├── 05-ابزارها-و-سطوح-دسترسی.md
│   ├── 06-ماتریس-تست.md
│   ├── 07-پیکربندی-کلاینت-MCP.md
│   ├── START-HERE-FA.md
│   ├── SECURE-MCP-TUNNEL-FA.md
│   └── CLI-ANYTHING-INTEGRATION-FA.md
└── tasks/
    ├── 00-TASK-INDEX.md
    └── FAB-001 ... FAB-016
```

این ساختار، حداقل baseline مستند و اجرایی است. برای رسیدن به محصول نهایی باید ماژول‌های Session/Auth، Secret Store، Approval UI، Remote Transport، Job Runtime، test harness، installer و adapters واقعی اضافه شوند.

---

## 12. نقشه راه و Task Breakdown

### Phase 0 — Requirements & Architecture

- **FAB-001:** تثبیت نیازمندی‌ها، کاربران، trust boundary و threat assumptions.
- **FAB-002:** معماری C4، ADRها، transport strategy، data flow و failure modes.

خروجی Gate: سند معماری تصویب‌شده، کاتالوگ ابزارها، threat model و عدم ابهام در روش اتصال.

### Phase 1 — Local Runtime

- **FAB-003:** نصب و بسته‌بندی Windows، config، ACL، updater.
- **FAB-004:** MCP server، Tool Registry، schema/versioning و lifecycle.
- **FAB-005:** Policy Engine، domain separation و allowlist.
- **FAB-006:** Audit، redaction، correlation ID و log rotation.

خروجی Gate: MCP محلی قابل نصب و اجرا با ابزارهای بی‌خطر و تست‌های واحد.

### Phase 2 — Local + Production Read-only

- **FAB-007:** ابزارهای Local files/Git/process/build/test محدود.
- **FAB-008:** SSH adapter و ابزارهای Production read-only.
- **FAB-009:** تست‌های امنیتی، injection، path traversal، timeout و data leakage.

خروجی Gate: اتصال واقعی و قابل تکرار به staging/Production read-only، بدون write.

### Phase 3 — Cloud Connectivity & Approval

- **FAB-010:** Remote MCP transport در صورت نیاز و براساس مستند رسمی.
- **FAB-011:** اتصال OpenAI Secure MCP Tunnel، auth و enrollment.
- **FAB-012:** Windows Approval Broker و approval token یک‌بارمصرف.

خروجی Gate: ChatGPT/Agent مجاز ابزارها را کشف کند؛ ابزار write فقط با تأیید محلی قابل اجرا باشد.

### Phase 4 — Extended Tool Ecosystem

- **FAB-013:** Docker، Nginx، SQLite، PM2، GitHub، Cloudflare، ArvanCloud و CLI-Anything adapters.

خروجی Gate: هر adapter تست، allowlist، schema، output cap، audit و docs کامل داشته باشد.

### Phase 5 — Controlled Operations & Production Release

- **FAB-014:** write/deploy محدود با preflight، approval، SHA binding و rollback.
- **FAB-015:** observability، hardening، SBOM، signed release، disaster recovery.
- **FAB-016:** پذیرش نهایی، rollout مرحله‌ای و evidence.

خروجی Gate: Release قابل استفاده با evidence، rollback، پشتیبانی و مجوز صریح مالک.

### 12.1 قرارداد هر Task

هر تسک باید حداقل شامل موارد زیر باشد:
- هدف و محدوده دقیق.
- کد/مسیرهای واقعی برای مطالعه پیش از تغییر.
- وابستگی و پیش‌نیاز.
- رفتار فعلی و gap مشخص.
- فایل‌های دقیق برای اضافه/ویرایش.
- schema/API contract و migration (در صورت نیاز).
- threat/security impact.
- unit، integration، regression و negative tests.
- روش اجرای تست و خروجی مورد انتظار.
- rollback و operational notes.
- evidence: commit SHA، test log و artifact.
- Done Gate و موارد ممنوع.

تسک نباید به مستندات صرف یا «بررسی بیشتر» محدود شود، مگر اینکه ماهیت خود تسک ممیزی باشد. هر تسک پیاده‌سازی باید تغییر واقعی کد و تست را الزام کند.

---

## 13. Definition of Done و معیار پذیرش محصول نهایی

محصول فقط زمانی قابل اعلام به‌عنوان آماده استفاده است که تمام موارد زیر با evidence تأیید شوند:

### عملکردی
- [ ] نصب، upgrade، uninstall و restart روی Windows clean machine قابل تکرار باشد.
- [ ] MCP tools در کلاینت واقعی discover و invoke شوند.
- [ ] Local workspace و Production profile از هم جدا و قابل کنترل باشند.
- [ ] Setup Wizard config معتبر بسازد و Secret را افشا نکند.
- [ ] SSH host key pinning و اتصال با non-root account موفق باشد.
- [ ] Tunnel از دستگاه مالک به ChatGPT/Agent مجاز وصل شود و smoke test موفق باشد.
- [ ] ابزارها schema مشخص و output محدود داشته باشند.
- [ ] عملیات طولانی قابل پیگیری و cancel باشد.

### امنیتی
- [ ] هیچ Private Key/API Key/Password در repo، ZIP، log یا tool result وجود نداشته باشد.
- [ ] shell عمومی و file access خارج allowlist وجود نداشته باشد.
- [ ] policy bypass و path traversal tests شکست بخورند (یعنی درخواست نامجاز رد شود).
- [ ] host key mismatch fail-closed باشد.
- [ ] approval محلی، expiry، replay protection و payload binding تست شده باشد.
- [ ] Prompt Injection از log/file/CLI output نتواند policy یا tool registry را تغییر دهد.
- [ ] dependency scan، secret scan، SAST و security test موفق باشند.

### عملیات و پایداری
- [ ] timeout، output cap، rate limit و concurrency limit فعال باشد.
- [ ] Audit برای همه تصمیم‌ها و tool callها ثبت شود.
- [ ] kill switch محلی و لغو نشست قابل اثبات باشد.
- [ ] backup/restore و rollback drill موفق باشد.
- [ ] CI سبز و release reproducible باشد.
- [ ] deployment تنها پس از approval صریح مالک اجرا شود.

### مستندسازی
- [ ] راهنمای نصب، تنظیم SSH، تأیید fingerprint، اتصال Tunnel، استفاده و عیب‌یابی به‌روز باشد.
- [ ] تمام Toolها و permissionها مستند باشند.
- [ ] Runbook قطع دسترسی، incident، upgrade و rollback وجود داشته باشد.
- [ ] manifest نسخه و checksum artifact منتشر شده باشد.

---

## 14. وضعیت فعلی baseline و صداقت انتشار

محتوای فعلی نسخه 0.2.x یک **Engineering Starter** است: ساختار پروژه، MCP stdio پایه، چند ابزار محلی، SSH read-only اولیه، policy ساده، audit و مستندات/تسک‌ها را فراهم می‌کند.

مواردی که نباید به‌عنوان تکمیل‌شده گزارش شوند مگر با evidence واقعی:
- Remote MCP Gateway کامل و production-hardened.
- اتصال زنده OpenAI Secure MCP Tunnel.
- اتصال زنده به Windows کاربر یا Production.
- Windows Approval UI.
- Secret Store کامل مبتنی بر DPAPI/Credential Manager.
- RBAC/session management و device enrollment.
- Toolهای Write/Deploy.
- ابزارهای کامل Docker/Nginx/SQLite/PM2 و Cloud providers.
- تست End-to-End روی سیستم واقعی مالک و Production.

هر Release باید وضعیت هر مورد را به شکل `IMPLEMENTED`, `TESTED`, `VERIFIED-ON-WINDOWS`, `VERIFIED-AGAINST-STAGING`, `VERIFIED-AGAINST-PRODUCTION` ثبت کند. کد موجود به‌تنهایی معادل تأیید اجرای واقعی نیست.

---

## 15. سیاست مخزن عمومی

این مخزن با visibility عمومی نگهداری می‌شود. بنابراین:
- فقط کد نمونه، مستندات، تست و config placeholder مجاز است.
- هیچ IP/hostname محرمانه، مسیر محلی شخصی، نام کاربری واقعی سرور، private key، token، backup یا داده Production وارد نشود.
- GitHub Actions فقط lint/test/security scan را اجرا کند؛ Deploy به Production در workflow عمومی فعال نشود.
- License پروژه باید قبل از دعوت به مشارکت انتخاب شود.
- فایل‌های generated، cache، build output و audit log در Git نباشند.
- بازبینی محتوای هر commit قبل از Push الزامی است.

---

## 16. منابع فنی و اسناد مرجع

- MCP Specification: https://modelcontextprotocol.io/specification
- MCP Python SDK: https://github.com/modelcontextprotocol/python-sdk
- OpenAI Secure MCP Tunnels: https://developers.openai.com/api/docs/guides/secure-mcp-tunnels
- ChatGPT Custom MCP availability: https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt
- OpenAI tunnel client: https://github.com/openai/tunnel-client
- CLI-Anything: https://github.com/HKUDS/CLI-Anything
- OpenSSH client configuration: https://man.openbsd.org/ssh_config

> **قاعده به‌روزرسانی:** availability محصول OpenAI، schema MCP، tunnel client و CLI-Anything ممکن است تغییر کند. پیش از هر Release باید مستند رسمی و نسخه نصب‌شده بررسی و نتیجه در ADR ثبت شود.

---

## 17. دستور مهندسی نهایی به Agentهای پیاده‌ساز

این سند قرارداد هدف پروژه است. Agent یا توسعه‌دهنده نباید صرفاً به تولید کد دم‌دستی یا مستندات اکتفا کند. قبل از هر تغییر، معماری و کد واقعی مرتبط را بخواند؛ سپس تغییر محدود، تست، self-review، security review و evidence ثبت کند.

ترتیب اجرای کار باید از FAB-001 تا FAB-016 باشد. هیچ dependency مهمی دور زده نشود. حداکثر تعداد subagentها باید براساس ظرفیت واقعی repo و بدون ویرایش هم‌زمان یک فایل تعیین شود. یک Integrator مسئول مالکیت نهایی، سازگاری APIها، حل conflict، اجرای تست کامل و گزارش وضعیت باشد.

**ممنوعیت مطلق:** هیچ Agent حق ندارد از این سند یا وجود دسترسی MCP به‌عنوان مجوز Deploy، حذف داده، تغییر credential، بازکردن پورت یا دستکاری Production برداشت کند. هر تغییر عملیاتی Production نیازمند مجوز جداگانه و صریح مالک است.

**معیار موفقیت نهایی:** مالک بتواند از ChatGPT/Agent مجاز، ابزارهای کنترل‌شده FARZAD AI BRIDGE را فراخوانی کند؛ Bridge با هویت و policy محلی تصمیم بگیرد؛ Windows و Production را در محدوده مجاز مدیریت کند؛ تمام عملیات قابل‌ردیابی، قابل‌توقف و قابل‌بازیابی باشند؛ و هیچ Secret یا دسترسی مدیریتی عمومی در معرض افشا قرار نگیرد.