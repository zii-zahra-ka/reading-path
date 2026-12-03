# سیر مطالعاتی ادبیات انگلیس · Reading Path

**🔗 https://zii-zahra-ka.github.io/reading-path/**

یک وب‌اپ شخصی و قابل نصب برای خواندن ادبیات بریتانیا و ایرلند، دوره به دوره و نویسنده به نویسنده، با ترجمه‌های فارسی.

A personal, installable web app (PWA) for reading British and Irish literature period by period, in Persian translation.

## چه چیزهایی دارد

- شش دوره، از رنسانس و عصر شکسپیر تا امروز، هر کدام با روایت «در این دوره چه گذشت؟» و توضیح نام و مرزهای دوره
- ۸۱ نویسنده با زندگی‌نامه و ۲۱۷ اثر، با ترجمه‌های فارسی، ترجمه‌ی پیشنهادی و اقتباس‌ها
- انتخاب کتاب‌های هر دوره و اولویت‌بندی ترتیب خواندن
- دفترچه: ثبت جلسه‌های خواندن با زمان و مکان، چهار سؤال بعد از هر کتاب، نقل‌قول‌ها، آمار و نمودار، تقویم شمسی
- نصب روی گوشی و کار بدون اینترنت

## نصب روی گوشی

- **اندروید (Chrome):** سایت را باز کنید و «⬇ نصب اپ» را بزنید.
- **آیفون (Safari):** دکمه‌ی اشتراک‌گذاری ← Add to Home Screen.

یادداشت‌ها و انتخاب‌ها فقط روی همان دستگاه ذخیره می‌شوند (localStorage) و به هیچ سروری فرستاده نمی‌شوند. برای انتقال بین دستگاه‌ها از «دفترچه ← پشتیبان» استفاده کنید.

## ساختار فایل‌ها

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS, JS; no build step) |
| `england.json` | Periods, authors, works and translations |
| `portraits-england.json` | Author portraits (embedded) |
| `countries.json` | Library list (more literatures planned) |
| `img/` | Period paintings |
| `sw.js`, `manifest.json`, `icon-*.png` | PWA: offline cache and install |

To update the app after changing files, bump `VERSION` in `sw.js` so installed copies refresh.

## Credits & license

- Code: [MIT](LICENSE).
- Images: from Wikimedia Commons under their own licenses (public domain, CC0, CC BY, CC BY-SA). See [CREDITS.md](CREDITS.md).
- Fonts: [Vazirmatn](https://github.com/rastikerdar/vazirmatn), Markazi Text and Cormorant Garamond via Google Fonts (SIL Open Font License).
- Built with the help of Claude (Anthropic).
