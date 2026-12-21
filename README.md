# zaman-pardaz-api

A small Windows desktop client (Python + Tkinter) that pulls **attendance / traffic records** from a
**Zaman Pardaz (زمان پرداز)** time-attendance server through its HTTP API and exports them to CSV.

> دریافت ترددهای پرسنل از نرم‌افزار حضور و غیاب زمان پرداز از طریق API و خروجی اکسل (CSV). [راهنمای فارسی پایین صفحه](#راهنمای-فارسی)

- Calls `GET /api/traffics/GetTraffics` with the `Authorization` key, date range and optional personnel code
- Fetches every page automatically (`page` / `pagecount`)
- Optional auto-refresh every N seconds
- Export to CSV (opens in Excel)
- Clear message when the API key is wrong, disabled or expired (`{"access":false}`)

## Download

Every push to `main` builds a single-file Windows EXE with GitHub Actions:
**Actions → Build Windows EXE → latest run → Artifacts → `ZamanPardazClient-Windows`**.

## Run from source

```bash
pip install requests
python zaman_pardaz_gui.py
```

Build the EXE yourself:

```bash
pip install requests pyinstaller
pyinstaller --onefile --windowed --name ZamanPardazClient zaman_pardaz_gui.py
```

## Usage

1. Protocol (`http`/`https`), server IP or domain, optional port.
2. The API security key from Zaman Pardaz (sent as the `Authorization` header).
3. Date range (`YYYY-MM-DD`), optional personnel code, page size.
4. **دریافت اطلاعات تردد** to fetch, **خروجی اکسل (CSV)** to save.

## Security notes

- **ذخیره تنظیمات** writes `config.json` next to the program, **including the API key in plain text**.
  Keep that folder private and never commit `config.json`.
- "Ignore SSL errors" is on by default for self-signed certificates on local servers;
  turn it off when the server has a valid certificate.

---

## راهنمای فارسی

این برنامه ترددهای ثبت‌شده در نرم‌افزار حضور و غیاب **زمان پرداز** را از طریق API دریافت می‌کند و خروجی CSV (قابل باز شدن در اکسل) می‌دهد.

۱. نسخه‌ی EXE را از بخش **Actions** همین ریپو (آخرین اجرای Build Windows EXE، قسمت Artifacts) دریافت کنید، یا با `python zaman_pardaz_gui.py` اجرا کنید.
۲. آدرس سرور زمان پرداز، پورت و کلید امنیتی API را وارد کنید.
۳. بازه‌ی تاریخ و در صورت نیاز کد پرسنلی را بدهید و «دریافت اطلاعات تردد» را بزنید.
۴. با «خروجی اکسل (CSV)» گزارش را ذخیره کنید. گزینه‌ی دریافت خودکار، ترددها را هر چند ثانیه یک‌بار به‌روز می‌کند.

توجه: فایل `config.json` کلید API را بدون رمزنگاری نگه می‌دارد؛ آن را در اختیار دیگران قرار ندهید.

پشتیبانی شبکه و نرم‌افزارهای سازمانی: [hermitweb.ir/services/network-support](https://hermitweb.ir/services/network-support/)

## License

MIT © HermitWeb
