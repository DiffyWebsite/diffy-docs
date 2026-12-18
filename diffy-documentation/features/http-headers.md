---
description: Test device-specific layouts and exclude Diffy screenshots from analytics.
---

# HTTP headers

You can set custom HTTP headers in your project's **Headers/Cookies** settings. Every screenshot request includes `DiffyBot/1.0` in the `User-Agent` header, even when you set a custom value.

### Exclude Diffy from analytics

To keep screenshots out of Google Analytics, check the user agent before loading your analytics tag. Run your tracking code only when the following condition is true.

```javascript
!navigator.userAgent.includes('DiffyBot/1.0')
```

For server-side analytics, exclude requests whose `User-Agent` contains `DiffyBot/1.0`. You can also filter by [source IP address](diffy-bot.md#source-ip-addresses). Choose the addresses that match your project's proxy setting.

If you previously set a custom `User-Agent` to exclude screenshots from analytics, remove that override. Never use another bot's identity.

### Native device detection

If your site chooses a layout based on the user agent, set `User-Agent` to the browser string for the device you want to test. Diffy appends its bot identifier automatically.
