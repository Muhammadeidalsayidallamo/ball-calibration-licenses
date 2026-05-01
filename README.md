# Ball Calibration Licenses Repository

> ⚠️ هذا ريبو خاص بالتراخيص — **لا تضيف فيه أكواد أخرى**

## كيفية الاستخدام

### إضافة ترخيص جديد:
1. افتح `admin-tool.html` في المتصفح
2. أدخل Machine ID الخاص بالمستخدم + نوع الاشتراك
3. اضغط "توليد المفتاح"
4. انسخ الـ JSON وأضفه في `licenses.json`
5. `git add licenses.json && git commit -m "Add license" && git push`

### إلغاء ترخيص:
في `licenses.json` غيّر `"active": true` إلى `"active": false` ثم push.

### هيكل الملف:
```json
{
  "MACHINE-ID-HERE": {
    "key": "XXXX-XXXX-XXXX-XXXX-XXXX",
    "expiry": "2026-12-31",
    "type": "monthly",
    "active": true
  }
}
```

## الباقات
| النوع | المدة | السعر |
|-------|-------|-------|
| weekly | 7 أيام | 50 جنيه |
| monthly | 30 يوم | 150 جنيه |
| yearly | 365 يوم | 750 جنيه |
