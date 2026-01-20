# README
## عبور دادن ساده وی پی ان موجود از Cloudflare Worker

این مخزن یک آموزش کاملا ساده و عملی است برای زمانی که از قبل یک وی پی ان فعال دارید
و فقط میخواهید ترافیک آن از Cloudflare Worker عبور کند
بدون تغییر معماری
بدون سرور ایران
بدون پیچیدگی اضافی

این روش مناسب VLESS
VMess
Trojan
یا هر وی پی انی است که از WebSocket استفاده میکند


## ایده کلی

Client
Cloudflare Worker
VPN Server
Internet

در این روش
آی پی واقعی سرور مخفی میشود
ترافیک شبیه HTTPS عادی دیده میشود
راه اندازی کمتر از ده دقیقه زمان میبرد


## پیش نیازها

۱ یک وی پی ان فعال که WebSocket دارد
۲ یک دامنه روی Cloudflare
۳ اکانت Cloudflare با دسترسی Worker
۴ دسترسی به تنظیمات کلاینت وی پی ان


## مرحله اول آماده سازی وی پی ان موجود

روی سرور وی پی ان بررسی کن که WebSocket فعال باشد

نمونه تنظیمات روی سرور

Protocol
VLESS

Transport
WebSocket

Path
/ws

TLS
خاموش یا روشن مهم نیست


## مرحله دوم ساخت Cloudflare Worker

وارد Cloudflare Dashboard شو
Workers and Pages
Create Worker

کد زیر را کامل جایگزین کن

```js
export default {
  fetch(request) {
    if (request.headers.get("Upgrade") !== "websocket") {
      return new Response("OK")
    }

    const pair = new WebSocketPair()
    const client = pair[0]
    const server = pair[1]
    server.accept()

    const upstream = new WebSocket(
      "wss://YOUR_VPN_DOMAIN_OR_IP:PORT/PATH",
      {
        headers: {
          "User-Agent": "Mozilla/5.0"
        }
      }
    )

    upstream.onmessage = e => server.send(e.data)
    server.onmessage = e => upstream.send(e.data)

    upstream.onclose = () => server.close()
    server.onclose = () => upstream.close()

    return new Response(null, {
      status: 101,
      webSocket: client
    })
  }
}
```

به جای
YOUR_VPN_DOMAIN_OR_IP
آدرس سرور خودت را بگذار
PORT
پورت وی پی ان
PATH
مسیر WebSocket واقعی


## مرحله سوم انتشار Worker

Worker را Save و Publish کن

بعد از انتشار
یک آدرس شبیه این میگیری

yourname.workers.dev


## مرحله چهارم اتصال دامنه دلخواه

در تنظیمات Worker
Custom Domain اضافه کن

مثال
vpn.example.com

از این لحظه
vpn.example.com
مستقیما به Worker وصل است


## مرحله پنجم تنظیم کلاینت وی پی ان

در کلاینت V2Ray یا v2rayNG

Address
vpn.example.com

Port
443

Network
WebSocket

Path
هر چیزی دلخواه مثلا
/app

TLS
فعال

SNI
vpn.example.com

بقیه تنظیمات مثل UUID یا Password بدون تغییر باقی میماند


## نتیجه نهایی اتصال

مسیر واقعی ترافیک

Client
Cloudflare Worker
VPN Server
Internet

آی پی سرور واقعی دیده نمیشود
DPI فقط Cloudflare را میبیند
ترافیک شبیه HTTPS استاندارد است


## محدودیت ها

این روش فقط برای WebSocket کار میکند
WireGuard مستقیم قابل استفاده نیست
مصرف بسیار بالا روی Worker رایگان مناسب نیست
برای استفاده شخصی بهترین گزینه است


## نکات حرفه ای

میتوان چند Worker ساخت و چرخشی استفاده کرد
میتوان User Agent را تغییر داد
میتوان روی Worker احراز هویت اضافه کرد
میتوان دامنه شبیه سرویس های معروف انتخاب کرد


## جمع بندی

اگر یک وی پی ان فعال داری
و فقط میخواهی پشت Cloudflare پنهانش کنی
این ساده ترین و سریع ترین روش ممکن است

این فایل آماده قرار گرفتن مستقیم در GitHub است
