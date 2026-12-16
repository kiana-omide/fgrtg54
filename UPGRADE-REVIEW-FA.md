# گزارش بازبینی و ارتقای EMAD × VIVA StoreBot

## مبنای بررسی

- فایل ورودی: `EMAD-Viva-StoreBot-BACKUP-before-upgrade.zip`
- مشخصات مورد انتظار: `EMAD_VIVA_StoreBot_Master_Prompt.txt`
- پروژه از ZIP استخراج و روی همان ساختار اصلاح شد؛ نسخه اصلی ورودی دست‌نخورده باقی ماند.

## تغییرات کد

| مسیر | تغییر |
|---|---|
| `app/database/models.py` | افزودن `last_activity_at`، `ban_until`، متادیتای رسید و مدل `TrialHistory` |
| `app/database/migrations/versions/0003_customer_controls_and_trial_audit.py` | migration جدید بدون حذف ستون‌های قبلی؛ افزودن جدول تاریخچه تست و ایندکس‌ها |
| `app/database/repositories.py` | ثبت فعالیت، جست‌وجوی username، انقضای خودکار محدودیت زمان‌دار |
| `app/bot/middlewares/membership_gate.py` | جلوگیری از دسترسی بر اساس نتیجه مثبت cache قدیمی و ثبت فعالیت کاربر |
| `app/services/membership_service.py` | بررسی زنده `getChatMember` برای هر بار بررسی |
| `app/services/trial_service.py` | ریست فردی/سراسری به‌همراه تاریخچه حسابرسی |
| `app/services/order_service.py` | ثبت رویداد دریافت سرویس تست |
| `app/context.py`, `app/main.py`, `app/services/polling_lock.py` | اتصال سرویس تاریخچه تست و قفل advisory توکن در PostgreSQL برای جلوگیری از polling هم‌زمان |
| `app/bot/handlers/admin_ext.py` | ابزار مدیریت تاریخچه تست، ریست فردی/سراسری، جست‌وجوی username، نمایش اطلاعات بیشتر و محدودیت زمان‌دار با دلیل |
| `app/bot/handlers/wallet.py` | دلیل اجباری رد رسید، ثبت متادیتای رسید، کشف تکرار با unique index و جلوگیری از شارژ دوباره |
| `app/bot/handlers/customers.py` | حذف نمایش نام/شناسه گروه داخلی پنل در کارت خرید مشتری |
| `app/services/referral_service.py`, `app/database/repositories.py`, `app/bot/handlers/admin.py` | حفظ درصد کمیسیون snapshotشده؛ گزارش فروش با مرز روز/هفته/ماه تهران و تفکیک Stars/تومان، ناخالص/خالص |
| `app/config/settings.py`, `.env.example`, `app/main.py`, تست‌ها | هماهنگ‌سازی نام پیش‌فرض ربات با `viva_vpn_lbot` و seed امن/یک‌باره‌ی اطلاعات کارت از متغیرهای محیطی به تنظیمات DB، بدون overwrite تنظیم مدیر |
| `app/services/panel_auth.py`, `README-FA.md` | رفع ادعای تأییدنشده درباره احراز هویت و مستند کردن مانع اتصال واقعی |

## موارد تکمیل‌نشده یا مسدود

1. **EMAD واقعی:** وضعیت BLOCKED است. OpenAPI و docs پنل در دسترس نبود و کلید واقعی ارائه نشده است. routeهای فعلی adapter نباید سازگار با deployment شما فرض شوند.
2. **تمدید سرویس:** handler فعلی فقط پیام راهنما می‌دهد؛ route تمدید واقعی مشخص نیست.
3. **Broadcast:** ارسال متن ساده دارد، اما job/recipient پایدار و بازیابی پس از restart و ارسال رسانه/forward کامل نیست.
4. **کد تخفیف و هدیه:** پیاده‌سازی نشده است.
5. **Web App اختصاصی:** پیاده‌سازی نشده است؛ منوی native تلگرام جایگزین یک Web App رنگی کامل نیست.
6. **گزارش‌گیری و حسابداری:** برخی اجزا وجود دارند، اما همه گزارش‌ها/فیلترهای Master Prompt پیاده‌سازی کامل نشده‌اند.
7. **تست اجرایی:** `aiogram` و `aiosqlite` در محیط موجود نبودند و دسترسی شبکه برای نصب فراهم نشد؛ بنابراین pytest و تست یکپارچه PostgreSQL اجرا نشدند. migrationها برای PostgreSQL و SQLite به‌صورت offline SQL تولید شدند؛ سپس SQL مهاجرت SQLite از `0001` تا `head` روی دیتابیس آزمایشی اجرا شد و حفظ رکوردهای قدیمی مشتری/سفارش، جدول تاریخچه تست و unique index رسید بررسی و تأیید شد. این smoke test جای اجرای واقعی روی PostgreSQL را نمی‌گیرد. نتیجه compile ایستا: ۸۲ از ۸۲ فایل Python بدون خطای نحوی. تعداد تست‌های pytest پاس/شکست/اجرا‌نشده قابل اعلام نیست، چون اصلاً اجرا نشدند.

## مواردی که مدیر باید انجام دهد

- توکن BotFather، کلید API و اطلاعات PostgreSQL را فقط در Railway Variables تنظیم کند.
- ربات را در کانال VIVA ادمین کند.
- پیش از deploy از دیتابیس PostgreSQL backup بگیرد.
- نسخه دقیق EMAD/PasarGuard و OpenAPI همان deployment را فراهم کند تا adapter با route و auth واقعی تکمیل شود.
- تا تأیید پنل واقعی و اجرای تست‌های integration، فروش عمومی را خاموش نگه دارد.
