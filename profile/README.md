<p align="center">
  <a href="https://iranrouter.com/fa"><img src="./assets/banner.svg" alt="ایران روتر | IranRouter" width="100%"></a>
</p>

<p align="center">
  <a href="https://iranrouter.com/fa"><img alt="Website" src="https://img.shields.io/badge/iranrouter.com-27457f?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://iranrouter.com/fa/docs"><img alt="Docs" src="https://img.shields.io/badge/Docs-27457f?style=for-the-badge&logo=readthedocs&logoColor=white"></a>
  <a href="https://t.me/IranRouter"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"></a>
  <a href="https://x.com/IranRouter"><img alt="X" src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white"></a>
  <a href="https://instagram.com/IranRouter"><img alt="Instagram" src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white"></a>
  <a href="https://youtube.com/@IranRouter"><img alt="YouTube" src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white"></a>
  <a href="https://ble.ir/IranRouter"><img alt="Bale" src="https://img.shields.io/badge/Bale-00A79D?style=for-the-badge&logoColor=white"></a>
</p>

<div dir="rtl">

## ایران روتر چیست؟

ایران روتر درگاه API هوش مصنوعی برای ایران است. با **یک کلید** به GPT، Claude، Gemini، DeepSeek و بیش از ۵۷۰ مدل دیگر وصل شوید، کیف پولتان را با درگاه‌های ایرانی **به ریال** شارژ کنید و فقط به اندازهٔ مصرف بپردازید.

</div>

<table dir="rtl">
<tr>
<td width="50%" valign="top" align="right">
<img src="./assets/key.svg" width="56" alt=""><br>
<b>یک کلید، همهٔ مدل‌ها</b><br>
مدل‌های متن، کد، تصویر و صدا، همه پشت یک کلید <code>ir-</code>.
</td>
<td width="50%" valign="top" align="right">
<img src="./assets/wallet.svg" width="56" alt=""><br>
<b>پرداخت ریالی</b><br>
شارژ کیف پول با درگاه‌های ایرانی، بدون کارت ارزی، فقط به اندازهٔ مصرف.
</td>
</tr>
<tr>
<td width="50%" valign="top" align="right">
<img src="./assets/code.svg" width="56" alt=""><br>
<b>سازگار با OpenAI SDK</b><br>
فقط <code>base_url</code> را عوض کنید. Chat Completions، Responses و Anthropic Messages.
</td>
<td width="50%" valign="top" align="right">
<img src="./assets/shield.svg" width="56" alt=""><br>
<b>پایدار و شفاف</b><br>
استریم زنده، ابزار و تابع، و گزارش مدل، توکن و هزینهٔ هر درخواست در داشبورد.
</td>
</tr>
</table>

<div dir="rtl">

## شروع در یک دقیقه

کلید را از [iranrouter.com](https://iranrouter.com/fa) بگیرید و همان SDK همیشگی را به ایران روتر وصل کنید:

</div>

```python
from openai import OpenAI

client = OpenAI(api_key="ir-...", base_url="https://iranrouter.com/v1")
resp = client.chat.completions.create(
    model="deepseek/deepseek-v4-flash",
    messages=[{"role": "user", "content": "سلام! خودت را معرفی کن."}],
)
print(resp.choices[0].message.content)
```

<div dir="rtl">

- 📘 [مستندات و شروع سریع](https://iranrouter.com/fa/docs/quickstart)
- 🧠 [فهرست مدل‌ها](https://iranrouter.com/fa/models)
- 🧩 [نمونه‌کدها: Python، Node، Claude Code و n8n](https://github.com/IranRouter/examples)

> تنها سایت رسمی برند ایران روتر **iranrouter.com** است.

</div>

---

### English

**IranRouter** is an AI API gateway for Iran: one `ir-` key for GPT, Claude, Gemini, DeepSeek and 570+ other models. It is OpenAI-compatible (Chat Completions, Responses, and Anthropic Messages) and billed in Iranian rial from a wallet you top up through Iranian payment gateways.

[Website](https://iranrouter.com/en) · [Docs](https://iranrouter.com/en/docs) · [Examples](https://github.com/IranRouter/examples)
