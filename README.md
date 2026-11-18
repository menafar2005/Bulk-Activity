# ایجاد گروهی فعالیت

ساخت فعالیت برای هر معاملهٔ انتخاب‌شده، با عنوان، نوع، مسئول و تاریخ شمسی.

این پوشه یک پروژهٔ مستقل Cloudflare Workers است. کدهای مشترک در هر دو پروژه قرار گرفته‌اند و مقدار APP_KIND در wrangler.jsonc رفتار همین سرویس را تعیین می‌کند. این نسخه شامل مودال فشرده، بستن دستی مودال و انتخابگر تاریخ شمسی فعالیت است.

## آدرس‌ها

- سرویس: https://bulk-activity.ehsan2005-ir.workers.dev
- Callback نصب: https://bulk-activity.ehsan2005-ir.workers.dev/install/callback
- Custom Modal: https://bulk-activity.ehsan2005-ir.workers.dev/didar/launch
- وضعیت سرویس: https://bulk-activity.ehsan2005-ir.workers.dev/health

## اجرا و انتشار

نیازمندی: Node.js نسخهٔ ۲۲ یا بالاتر و دسترسی به حساب Cloudflare درج‌شده در wrangler.jsonc.

```sh
npm install
npm test
npm run build
npm run dev
npm run deploy
```

کلیدهای سرویس‌های منتشرشده همچنان در Cloudflare ذخیره‌اند. برای راه‌اندازی در حساب یا Worker جدید، مقادیر اختصاصی خود را با دستور npx wrangler secret put NAME تنظیم کنید:

- DIDAR_CLIENT_ID
- DIDAR_CLIENT_SECRET
- DIDAR_INSTALLATION_URL
- STORAGE_KEY: کلید قوی برای رمزنگاری داده‌های ذخیره‌شده.
- DIDAR_API_KEY: کلید Open API دیدار (تنظیمات ← اتصال به سرورهای دیگر ← اتصال به دیدار).

## Open API دیدار

خواندن کاربران، انواع فعالیت و معاملات و ثبت فعالیت از طریق Open API دیدار انجام می‌شود، نه API پروکسی مارکت‌پلیس. اجرای اپ از دیدار (launchCode و Runtime Token) فقط برای گرفتن فهرست معاملات انتخاب‌شده و شناسهٔ کسب‌وکار استفاده می‌شود.

- آدرس پایه: متغیر DIDAR_API_BASE_URL در wrangler.jsonc (پیش‌فرض https://app.didar.me).
- کلید: secret به نام DIDAR_API_KEY. کلید در هر درخواست به‌صورت ?apikey= فرستاده می‌شود و هیچ‌جا log نمی‌شود.
- مسیرها در OPEN_API داخل src/core.mjs تعریف شده‌اند.
- کلید API فقط به یک کسب‌وکار تعلق دارد. اگر کسب‌وکاری که اپ را اجرا کرده با کسب‌وکار کلید یکی نباشد، اجرا با خطای TENANT_MISMATCH متوقف می‌شود.

مقادیر واقعی کلیدها، توکن‌ها و اطلاعات ورود در این بسته قرار ندارند. برای توسعهٔ محلی، فایل .dev.vars.example را به .dev.vars کپی کنید، مقادیر را در آن بنویسید و آن را منتشر نکنید.

## فایل‌ها

- src: منطق Worker و پردازش درخواست‌ها.
- public: فرم فارسی، استایل، تقویم شمسی و فونت.
- tests: آزمون‌های منطق، تقویم و اجرای محلی Worker با شبیه‌ساز. درخواست‌های CRM در این آزمون‌ها شبیه‌سازی می‌شوند.
- wrangler.jsonc: تنظیمات انتشار همین پروژه.
- source-code.xlsx: فهرست فایل‌ها و متن کامل همهٔ فایل‌های متنی. خط‌های بلند در شیت کد به چند قسمت تقسیم شده‌اند. قسمت‌ها را به ترتیب و بدون فاصلهٔ اضافه به هم وصل کنید. فونت باینری در فهرست آمده و فایل اصلی آن در public موجود است.
